# OpenSauce: o robô herda habilidade em vez de treinar

_2026-12-20 · reportagem_

O OpenSauce é uma plataforma open source que tira o conhecimento de um robô de dentro dos pesos do modelo e o devolve como skill: um pacote de instruções explícitas que um agente de código adapta a outro robô, sem demonstrações novas e sem retreino. Esta apostila desmonta a arquitetura em três peças, skill de tarefa, MCP de ambiente e agente de código —, explica como a destilação transforma experiência de laboratório em pacote transferível e detalha as condições do teste: skills congeladas, contexto novo para o agente e nenhuma ajuda de quem escreveu a skill. Você vai saber ler os números da comparação, 93,3% contra 41,1% em simulação, 89,4% contra 30,0% da simulação para o robô real, 94,4% contra 30,0% entre dois robôs reais, 0,88 dólar contra 192 dólares de custo de adaptação —, entendendo em qual teste cada um vale e o que eles não provam. No fim, você tem os caminhos oficiais (paper, Skill Hub, página do projeto, licença Apache 2.0), um exercício para fazer hoje no seu assistente de IA e as armadilhas que precisam ser conferidas antes de confiar nos resultados.

## O contexto

Quem implementa e depura uma tarefa em um braço robótico acumula um conhecimento que quase nunca sai daquela máquina: a ordem certa dos movimentos, a condição em que cada estratégia se aplica, os modos de falha que aparecem no meio do caminho e as correções que resolvem. No caminho clássico, esse conhecimento é gravado dentro dos pesos de uma rede neural, e peso é específico daquele corpo, daquela câmera e daquela cena. Por isso, levar o robô para um hardware diferente, uma câmera diferente ou um cenário diferente costuma exigir dados novos e retreino completo.

É desse incômodo que parte o trabalho descrito no paper "From My Robot to Yours: Turning Local Experience into Transferable Robot Skills" (arXiv 2612.17072), submetido em 10 de dezembro de 2026 e revisado no dia 11. A pergunta dos autores é direta: será que agentes de código conseguem destilar a experiência local de quem construiu a tarefa em skills explícitas, que outro agente consegue adaptar a um robô diferente sem dado novo e sem retreino?

A resposta que o paper apresenta é uma troca de eixo: em vez de transferir pesos, transfere-se skill. O nome disso é OpenSauce, lançado como plataforma e framework de código aberto, com licença Apache 2.0, avaliado em transferência sim-to-sim, sim-to-real e real-to-real sobre oito plataformas de simulação e dois corpos de robô reais.

Isso importa porque muda o que uma equipe paga quando muda de robô. Se a experiência fica presa no código de um laboratório ou nos pesos de um modelo, cada nova plataforma cobra de novo em demonstrações coletadas e horas de GPU. Se a experiência vira texto e código legíveis, ela vira ativo que se copia, se revisa e se testa.

Fonte: <https://arxiv.org/abs/2612.17072>

## O que é o OpenSauce

O OpenSauce é uma plataforma open source de skills de robô, feita por pesquisadores de robótica, que separa duas coisas que costumam ficar misturadas: a skill de tarefa, que não depende da plataforma, e o MCP de ambiente, que depende. A skill guarda a estratégia, o que fazer, quando fazer, o que dá errado e como consertar. O MCP guarda a parte ligada à plataforma, sensores, interfaces de controle, calibração e limites daquele robô ou simulador.

Com essa separação, quem quer levar uma tarefa para outro robô não reescreve a estratégia: mantém a skill e troca apenas o MCP, que explica ao agente como operar a nova plataforma. Skill, aqui, é um pacote de instruções de comportamento, uma receita entregue ao robô para que ele execute uma tarefa. A graça é que essa receita não fica presa a um robô só.

O trabalho se apresenta como framework e plataforma de compartilhamento: além do método, existe um lugar para publicar e baixar skills. É por isso que o anúncio prefere a expressão "skills transferíveis" a "modelo melhor": a proposta é que a experiência fique legível e portátil, em vez de escondida dentro de pesos.

Fonte: <https://huggingface.co/papers/2612.17072>

## As três peças: skill de tarefa, MCP de ambiente e agente de código

![O agente de código encaixa a skill de tarefa no MCP de ambiente de cada robô.](figuras/03-as-tres-pecas-skill-de-tarefa-mcp-de-amb.png)

_O agente de código encaixa a skill de tarefa no MCP de ambiente de cada robô._

A arquitetura funciona como um encaixe de três peças. Entender cada uma é o que permite ler os números depois, porque cada resultado do paper mede uma transferência entre peças, e não um robô genérico ficando mais inteligente.

A skill de tarefa é agnóstica em relação à plataforma: carrega a estratégia, as condições em que ela se aplica, os modos de falha conhecidos com suas correções e código de referência. O MCP de ambiente é o oposto, totalmente ligado à plataforma: descreve sensores, interfaces de controle, calibração e limites daquele robô ou simulador específico. O agente de código é quem pega as duas peças e as combina em um programa para o robô que está na frente.

O ponto didático aqui é a direção da informação. Em um sistema baseado em aprendizado, o conhecimento do robô mora dentro da rede e só sai por novos dados. No OpenSauce, o conhecimento mora em texto e código explícitos, e a parte que muda de robô para robô fica isolada no MCP. Quando a estratégia está escrita, ela pode ser lida, revisada e copiada antes de qualquer execução.

- Skill de tarefa: Estratégia independente de plataforma, condições de aplicabilidade, modos de falha e correções, além de código de referência.
- MCP de ambiente: Interface presa à plataforma, que diz ao agente como operar aquele robô ou simulador, sensores, controle, calibração e limites.
- Agente de código: Combina skill e MCP do robô de destino para gerar o programa que roda naquele corpo específico.
- Consequência prática: Trocar de robô significa trocar o MCP, mantendo a skill que já foi destilada.

Fonte: <https://huggingface.co/papers/2612.17072>

## A destilação: como a experiência de um robô vira pacote

Destilação, neste contexto, é o processo que pega a experiência vivida pelo robô durante a implementação e a depuração de uma tarefa e a transforma em instruções explícitas, separadas do peso do modelo. Peso é o conhecimento gravado dentro da rede neural: ele existe, mas não é legível nem portátil. A skill sai do robô que viveu a tarefa e vira um pacote que se passa adiante.

A destilação captura mais do que a sequência de ações bem-sucedidas. O paper descreve a experiência de desenvolvimento como a ordem das ações, quando uma estratégia se aplica, os modos de falha e as correções, exatamente as coisas que hoje ficam espalhadas em commits de um laboratório ou congeladas dentro de pesos.

Esse processo amplifica o efeito das escolhas, e isso é conhecido de quem treina modelo: as mesmas escolhas que aparecem no treino afetam custo e transferência na destilação. O paper cita três delas, a hora de parar, o aprendizado conjunto entre tarefas (junto ou separado) e a ordem dos exemplos, incluindo a ordenação do mais difícil para o mais fácil.

Para quem trabalha com IA além da robótica, a destilação é o movimento transferível: transformar o que você aprendeu ajustando um assistente em instruções escritas, que sobrevivem à troca de modelo. A skill é o artefato; o modelo que a executa é substituível.

Fonte: <https://arxiv.org/abs/2612.17072>

## Como o teste foi montado

Os números do OpenSauce vêm dentro de uma condição que precisa ser conhecida antes de qualquer conclusão. As skills foram testadas congeladas: o pacote não foi ajustado durante a avaliação. O agente que as usou tinha um contexto novo, e não recebeu nenhuma ajuda de quem criou a skill. Em outras palavras, o pacote precisou funcionar sozinho.

O desenho cobre três cenários de transferência, sim-to-sim, sim-to-real e real-to-real, sobre oito plataformas de simulação e dois corpos de robô reais. Isso é o que dá alguma amplitude aos resultados: não é um robô só, nem um simulador só.

O comparativo importa tanto quanto o número. Em sim-to-sim, sim-to-real e real-to-real, a referência é desenvolver cada robô do zero, sem a skill. Na comparação de plataforma e de cena, a referência são modelos representacionais de visão-linguagem-ação e de ação por modelo de mundo, treinados para cada caso. São duas perguntas diferentes, e os números não se misturam.

- Skills congeladas: O pacote não foi editado durante o teste.
- Contexto novo para o agente: Quem recebeu a skill não estava no loop de criação.
- Zero ajuda dos autores da skill: A documentação do pacote tinha de bastar.
- Escopo da avaliação: Oito plataformas de simulação e dois corpos de robô reais, em sim-to-sim, sim-to-real e real-to-real.

Fonte: <https://huggingface.co/papers/2612.17072>

## Sucesso médio na transferência: os três saltos

A métrica principal é sucesso médio de teste: a fração média de tarefas executadas com êxito nos testes de cada cenário. Ela é comparada, sempre, ao mesmo agente desenvolvendo a tarefa do zero, na mesma plataforma.

O primeiro salto é o mais amplo em escopo e é todo em simulação. O segundo atravessa o abismo mais caro da robótica, o sim-to-real, onde o que funciona no simulador costuma quebrar no robô físico por diferença de câmera, ruído de sensor, calibração e limites mecânicos. O terceiro é o mais exigente do ponto de vista prático, porque fala de dois corpos reais diferentes.

Leia cada número com o recorte dele: São médias de teste nos conjuntos avaliados pelo paper, sob skills congeladas. Um salto de 30,0% para 89,4% não significa que 89,4% de qualquer tarefa real vai funcionar; significa que, nos testes desse tipo de transferência, a skill mudou muito a régua em relação a começar do zero.

- Sim-to-sim: Sucesso médio de teste vai de 41,1% (do zero) para 93,3% (com skills), no conjunto de oito plataformas de simulação, é o teste mais amplo em quantidade de ambientes.
- Sim-to-real: Vai de 30,0% para 89,4%, mede a travessia do simulador para o robô físico, onde calibração, sensor e limites costumam derrubar a estratégia aprendida em ambiente virtual.
- Real-to-real: Vai de 30,0% para 94,4%, entre dois corpos de robô reais, é o número mais próximo do caso de uso de levar o trabalho de um robô do laboratório para outro.
- Os três são comparações contra desenvolver do zero, com skills congeladas e agente em contexto novo; não são comparações com um operador humano nem com um robô ajustado sob medida para a tarefa.

Fonte: <https://arxiv.org/abs/2612.17072>

## Tempo e tokens: o que cai quando a skill chega pronta

Sucesso não é a única coisa que muda. Contra desenvolver cada robô do zero, as skills reduzem o tempo de adaptação em 33,5% a 46,5% e o uso de tokens em 29,8% a 47,7%. Tempo de adaptação é o esforço de relógio entre receber a tarefa e vê-la rodar na nova plataforma; token é o pedacinho de texto que o modelo lê e produz, e é a unidade pela qual se cobra o uso de modelo.

Por que isso é a parte mais parecida com o seu dia a dia: menos token significa menos chamada de modelo para chegar ao mesmo resultado, e menos tempo de adaptação significa que a experiência da equipe não precisa ser reconstruída a cada troca. Quando a estratégia está escrita, o agente gasta esforço ajustando a interface com a plataforma, e não redescobrindo a tarefa.

Os dois números vêm como faixa, não como ponto único, porque variam conforme o caso avaliado dentro da comparação com o desenvolvimento do zero. Trate a faixa como ordem de grandeza do ganho, não como promessa fixa para o seu projeto, o seu resultado depende da qualidade da skill, do MCP do destino e do modelo escolhido para adaptar.

Fonte: <https://arxiv.org/abs/2612.17072>

## O custo: 0,88 dólar contra 192 dólares

![Skill do RoboDojo para o RoboSuite: 0,88 dólar de API contra 192 dólares dos modelos.](figuras/08-o-custo-0-88-dolar-contra-192-dolares.png)

_Skill do RoboDojo para o RoboSuite: 0,88 dólar de API contra 192 dólares dos modelos._

O custo é onde a diferença aparece no bolso. Na transferência de uma skill do RoboDojo para o RoboSuite, duas plataformas de simulação diferentes —, o OpenSauce fechou com 100% de sucesso médio gastando 0,88 dólar de API. Os modelos comparados chegaram a 192 dólares para fazer o trabalho correspondente. A diferença é de mais de 100 vezes.

O detalhe que sustenta a comparação: Do lado do OpenSauce não houve demonstrações nem treino em GPU. Houve uma skill destilada, o MCP da plataforma de destino e um agente de código adaptando as duas peças. Do outro lado, havia modelos treinados especificamente para aquele caso, com coleta de dados e compute.

Duas leituras honestas desse número. Primeira: 0,88 dólar é custo de API de adaptação naquele par de plataformas, não o custo de criar a skill original nem o custo de operar o robô depois. Segunda: custo baixo só vale se vier com resultado; é por isso que a comparação de sucesso na mesma troca de plataforma aparece na próxima seção.

- Custo de API por adaptação, na troca de plataforma RoboDojo → RoboSuite: 0,88 dólar no OpenSauce contra 192 dólares nos modelos comparados, mais de 100 vezes menos.
- O lado de 0,88 dólar não usou demonstrações nem treino de GPU.
- O número de custo não inclui o trabalho de destilar a skill pela primeira vez.

Fonte: <https://huggingface.co/papers/2612.17072>

## Contra os modelos treinados: 100% contra no máximo 61,3%

O segundo eixo de comparação coloca o OpenSauce contra modelos representacionais de visão-linguagem-ação e de ação por modelo de mundo, categorias de modelo que aprendem a agir a partir de imagem e instrução, ou que constroem um modelo do que acontece no ambiente para planejar a ação. Na troca entre plataformas, o OpenSauce fecha com 100% de sucesso médio, enquanto os modelos comparados param em no máximo 61,3%, no melhor caso. Os nomes dessa outra margem são π0.5 e FastWAM, treinados com 3.000 demonstrações e até 406 horas de GPU cada caso.

O recorte é específico e ele importa: 100% é o sucesso médio daquela transferência de plataforma, o mesmo cenário em que se mediram os 0,88 dólares contra 192 dólares. Não é a média geral de todas as tarefas em todos os ambientes do trabalho, a média geral mais ampla do conjunto de oito simuladores é outra, os 93,3% sim-to-sim.

A segunda batalha é a robustez. Sob perturbações de cena, medidas no LIBERO-Plus, um conjunto que avalia a execução quando o cenário muda, com variações introduzidas no ambiente de teste —, o OpenSauce registrou 83,3% de sucesso médio contra no máximo 70,7% dos modelos comparados. Perturbação é o teste que mais se parece com o mundo real, porque lá a cena nunca é exatamente a do treinamento.

Lendo os dois juntos: Modelos treinados por caso ganham potência dentro da condição em que foram treinados; a skill explícita ganha quando a condição muda de plataforma ou de cena, justamente porque quem reescreve a ligação com o ambiente é um agente, e não um retreino.

- Transferência entre plataformas: 100% (OpenSauce) contra no máximo 61,3% (π0.5 e FastWAM), com 3.000 demonstrações e até 406 horas de GPU no lado dos modelos treinados.
- Perturbações de cena, no LIBERO-Plus: 83,3% contra no máximo 70,7% dos modelos comparados.
- Nos dois casos, o lado do OpenSauce não usou demonstrações nem treino de GPU.

Fonte: <https://huggingface.co/papers/2612.17072>

## Modelo aberto barato na adaptação: custo 73,9% menor

Há uma economiza adicional na etapa de adaptação. A lógica proposta é dividir o trabalho: destilar com um modelo forte e adaptar com um modelo barato. Testando essa divisão, o modelo de peso aberto DeepSeek V4.1 Flash reduziu o custo de adaptação em 73,9% em relação ao modelo forte, com sucesso de 83,6% contra 90,9%.

O trade-off está posto na mesa, e ele é pequeno mas não é zero: o sucesso recua 7,3 pontos percentuais nesse par de testes. "Peso aberto" quer dizer que os pesos do modelo são publicados para baixar e rodar, o que normalmente abre espaço para custo menor de chamada ou execução local, em vez de depender apenas de API paga.

Para planejar orçamento, a leitura correta é: a destilação é o momento caro e raro, feito uma vez por skill; a adaptação é o momento repetido, feito a cada robô novo. Concentrar inteligência na primeira e gastar pouco na segunda é o que faz o custo total cair, porque é a etapa repetida que multiplica a despesa.

Fonte: <https://huggingface.co/papers/2612.17072>

## Como funciona na prática

Imagine que sua equipe passou semanas fazendo um robô executar uma tarefa em um simulador. Nesse processo, alguém descobriu a ordem certa dos passos, em que condição uma pegada alternativa funciona, quais falhas aparecem quando a peça escorrega e qual correção resolve cada uma delas. No modelo tradicional, esse saber fica em dois lugares: no código daquele projeto e nos pesos do modelo treinado para aquele ambiente.

No fluxo do OpenSauce, a experiência passa por três movimentos. Primeiro, a destilação transforma essa experiência em skill de tarefa: estratégia, condições de aplicabilidade, modos de falha com correção e código de referência, tudo explícito. Segundo, o MCP da plataforma de destino entra em cena com o que é ligado à máquina: sensores, interface de controle, calibração e limites. Terceiro, um agente de código combina as duas peças e produz o programa do robô que está na frente, sem coletar demonstração nova e sem treinar GPU.

O caso concreto publicado é exatamente esse caminho: uma skill levada do RoboDojo para o RoboSuite chegou a 100% de sucesso médio por 0,88 dólar de API, sem demonstrações nem treino. Na outra margem da comparação, π0.5 e FastWAM, treinados para o caso com 3.000 demonstrações e até 406 horas de GPU, chegaram a no máximo 61,3% de sucesso médio na mesma troca de plataforma.

O loop completo está demonstrado na página do projeto, baixar uma skill pronta, adaptar e reproduzir, e os vídeos mostram robôs montando um coração de tangram e desenhando um retrato em grupo. Repare no que é transferido: a estratégia da tarefa, escrita; e o que é reescrito pelo agente a cada plataforma: a conversa com o robô.

- Skill destilada no ambiente de origem fica congelada e é publicada no Skill Hub, que aceita subir, baixar e reproduzir skills.
- O ambiente novo entra só pelo MCP de ambiente dele, com sensores, controle, calibração e limites.
- O agente de código gera o programa do robô de destino combinando as duas peças, sem dado novo e sem retreino.
- No caso publicado, o resultado foi 100% de sucesso médio na transferência entre plataformas, por 0,88 dólar de API.

Fonte: <https://huggingface.co/papers/2612.17072>

## Linha do tempo

A cronologia é curta e ajuda a entender o estado do anúncio: o paper é recente, o código e o hub foram publicados junto, e a avaliação cobre simulação e robô real no mesmo trabalho.

- 10 de dezembro de 2026, versão v1 do paper arXiv:2612.17072 é submetida, na categoria de Robótica (cs.RO).
- 11 de dezembro de 2026, versão v2 é publicada, a revisão que está no ar; é também a data de publicação registrada na página do paper no Hugging Face.
- Junto do paper, lançamento do OpenSauce como plataforma open source de skills de robô, com Skill Hub e página do projeto, sob licença Apache 2.0.
- 14 de dezembro de 2026, o paper entra na página de papers do Hugging Face, onde aparece como paper do dia na segunda posição e recebe 78 upvotes.

Fonte: <https://arxiv.org/abs/2612.17072>

## Quem ganha e quem perde

Ganha primeiro quem já tem robô e experiência acumulada: a equipe que implementou e depurou uma tarefa consegue colocar esse saber em um pacote legível em vez de deixá-lo preso em um repositório interno ou em pesos. Ganha também quem muda de plataforma com frequência, simulador novo, corpo novo, câmera nova, porque hoje cada mudança cobra dados e GPU.

Ganha quem tem orçamento apertado. Uma adaptação por 0,88 dólar de API, sem demonstrações e sem treino em GPU, abre a porta para teste de hipótese em robótica que antes exigia campanha de coleta. E a variação com modelo de peso aberto na adaptação, com custo 73,9% menor, aponta para um padrão de trabalho: destilar uma vez com o modelo caro, adaptar muitas vezes com o barato.

Fica em desvantagem, dentro dessa comparação, o caminho de treino por caso. Não porque modelo treinado seja ruim, os modelos comparados foram treinados exatamente para o cenário avaliado —, mas porque o custo da comparação foi pago em 3.000 demonstrações e até 406 horas de GPU para chegar a no máximo 61,3% na troca de plataforma e no máximo 70,7% sob perturbação de cena, contra 100% e 83,3% do OpenSauce.

Ninguém ganha do lado dos pesos, e o paper não diz isso. Os próprios autores apresentam o resultado como sinal de que skills explícitas são complemento promissor aos pesos do modelo. Complemento é a palavra: a skill não apaga a necessidade de modelo forte para destilar, e o próprio teste mostra que a qualidade da adaptação ainda depende do modelo usado.

Fonte: <https://arxiv.org/abs/2612.17072>

## O que ainda não se sabe

Antes de montar uma pipeline em cima desses números, separe o que é medição do que é interpretação. A afirmação mais forte do trabalho é que os resultados sugerem que skills explícitas complementam os pesos do modelo, os autores falam em sinal, não em prova. Ler "skills substituem retreino" seria passar do ponto do que foi demonstrado.

Outro ponto vivo: A destilação ainda é sensível às escolhas que a comunidade de treino de modelo já conhece. A hora de parar, o aprendizado conjunto entre tarefas e a ordem dos exemplos afetam o custo e a transferência da destilação. Isso significa que duas equipes destilando a mesma experiência podem chegar a pacotes de qualidade diferente, e não há regra publicada que garanta o melhor resultado.

E há o trade-off do modelo barato, que não é grátis: a adaptação com modelo de peso aberto derruba o custo em 73,9%, mas o sucesso cai de 90,9% para 83,6%. Se a sua tarefa tolera 7,3 pontos percentuais a menos, a troca compensa; se cada falha custa um hardware, é decisão de projeto, não padrão.

Por fim, o convite à verificação é parte do anúncio: o código é aberto, as skills estão em um hub público e os autores pedem que a comunidade experimente uma skill no próprio robô e reporte o resultado, tratando reproduções que falham como contribuição legítima. Ou seja, o estado atual é de plataforma recém-liberada, onde a validação independente ainda está acontecendo.

- Confira em qual comparação você está: 41,1% para 93,3%, 30,0% para 89,4% e 30,0% para 94,4% são contra desenvolver do zero; 100% contra 61,3% e 83,3% contra 70,7% são contra modelos treinados por caso.
- Não compare médias de cenários diferentes: Os 100% da troca de plataforma não são os 93,3% do conjunto de oito simuladores.
- Skills foram testadas congeladas, em contexto novo para o agente e sem ajuda dos autores; se a sua equipe edita a skill durante o teste, o resultado não é o mesmo experimento.
- Os cenários avaliados são oito plataformas de simulação e dois corpos de robô reais, não um catálogo de robôs comerciais.
- Os 0,88 dólares medem custo de API de adaptação, não o custo total de produzir a skill nem de operar o robô.
- A queda de 90,9% para 83,6% no modelo barato é fato medido; dizer que o modelo aberto é sempre suficiente é hipótese.
- Tratar skill como substituto dos pesos é interpretação sua, não conclusão do paper: os autores descrevem complemento.
- Revisão humana continua no circuito: A skill é texto e código, então ela se revisa, se versiona e se testa como qualquer artefato de software antes de ir para uma máquina física.

Fonte: <https://arxiv.org/abs/2612.17072>

## Ferramenta: levar o paper para dentro do seu agente

A página do paper no Hugging Face oferece um caminho para colocar o texto direto no contexto de um agente: o comando hf papers read, que recebe o identificador do arXiv. Ele depende do CLI do Hugging Face atualizado, que se instala pelo script oficial.

Dois cuidados antes de rodar. Primeiro, o instalador baixa um script remoto e o entrega ao shell, padrão comum em documentação de ferramenta, mas que exige confiar no endereço de origem e é melhor feito no seu ambiente de trabalho, não como root e não dentro de um diretório com código que você não controla. Segundo, confirme a versão do CLI antes de esperar que o subcomando papers exista na sua máquina.

O ganho é prático: Com o texto do paper no contexto, você compara a tabela de resultados com o seu caso em vez de trabalhar de memória, e cita o identificador certo quando algo não reproduzir.

- Instale ou atualize o CLI do Hugging Face e confirme que o comando existe chamando hf com o subcomando de papers.
- Resultado esperado: O texto do arXiv:2612.17072 aparece no terminal, pronto para ir ao contexto do seu agente.

```
curl -LsSf https://hf.co/cli/install.sh | bash
```

Fonte: <https://huggingface.co/papers/2612.17072>

## O que você pode fazer

Nada aqui exige robô. Os primeiros passos servem para você julgar o anúncio com os próprios olhos, lendo o que foi medido em vez de repetir o número; o último é o exercício que leva a lógica da destilação para a sua rotina de IA hoje.

1. Abra o abstract no arXiv e localize os três saltos de sucesso médio (41,1% para 93,3%, 30,0% para 89,4% e 30,0% para 94,4%), confirmando ao lado de cada um a comparação com desenvolver do zero. Resultado esperado: você consegue dizer em voz alta qual cenário cada número mede, sem consultar a página.
2. Abra a página do paper no Hugging Face e leia o bloco de resultados-chave, que traz as condições do teste, skills congeladas, contexto novo do agente, nenhuma ajuda dos autores, e o par RoboDojo → RoboSuite com os 0,88 dólares de API. Resultado esperado: você tem as condições do experimento anotadas junto dos números.
3. Rode o comando abaixo para levar o texto do paper ao seu agente. Resultado esperado: o conteúdo de arXiv:2612.17072 aparece no terminal e pode ser usado como contexto de consulta.
4. Visite o Skill Hub e a página do projeto para ver o loop de baixar, adaptar e reproduzir uma skill, e confirme a licença Apache 2.0 antes de qualquer uso em produto. Resultado esperado: você sabe onde está o código e sob que licença ele é distribuído.
5. Faça o exercício da destilação no seu assistente de IA: pegue uma tarefa que você já resolve no assistente de sempre, rode a mesma coisa em um modelo novo sem levar as suas instruções junto e compare as duas respostas. Resultado esperado: a distância entre elas mostra o que estava preso no primeiro modelo e revela quais das suas instruções merecem virar um pacote escrito, separado do modelo.

```
hf papers read 2612.17072
```

Fonte: <https://arxiv.org/abs/2612.17072>

## Glossário

- Skill de tarefa: Pacote de instruções explícitas de comportamento, estratégia, condições de aplicação, modos de falha, correções e código de referência, que não depende da plataforma.
- Peso do modelo: O conhecimento gravado dentro da rede neural depois do treino é eficaz, mas não é legível nem portátil.
- Destilação: Processo que transforma a experiência vivida na implementação e na depuração de uma tarefa em instruções explícitas, separadas do peso do modelo.
- MCP de ambiente: Interface presa à plataforma, que diz ao agente como operar aquele robô ou simulador, sensores, controle, calibração e limites.
- Agente de código: Modelo que escreve e ajusta programa; no OpenSauce, combina a skill com o MCP do destino e gera o código que roda no robô.
- Embodiment (corpo do robô): O hardware físico com suas juntas, câmera e limites; um mesmo corpo vale para duas tarefas diferentes, e dois corpos diferentes exigem dois MCP.
- Sim-to-sim, sim-to-real, real-to-real: Os três tipos de transferência avaliados, de um simulador para outro, do simulador para o robô físico e de um robô real para outro robô real.
- Sucesso médio de teste: Fração média de tarefas concluídas com êxito nos testes de um cenário, comparada a uma linha de base definida no experimento.
- Token: Pedacinho de texto que o modelo lê e produz; é a unidade que aparece na conta de API.
- Modelo de visão-linguagem-ação (VLA) e modelo de ação por modelo de mundo: categorias de modelo comparadas ao OpenSauce, que aprendem a agir a partir de imagem e instrução ou de um modelo do ambiente.
- Demonstração: Exemplo gravado de uma tarefa sendo executada, usado para treinar modelos; o lado do OpenSauce nos testes não usou nenhuma.
- Hora de GPU: Unidade de tempo de computação acelerada usada no treino; no comparativo, até 406 horas de GPU por caso.
- Modelo de peso aberto: Modelo cujos pesos são publicados para baixar e rodar, como o DeepSeek V4.1 Flash usado na adaptação.
- Skill congelada: Skill usada exatamente como foi destilada, sem ajuste durante o teste.
- Apache 2.0: Licença de código aberto, permissiva, sob a qual o OpenSauce é publicado.

Fonte: <https://huggingface.co/papers/2612.17072>

## Para onde ir depois

O assunto não morre no anúncio. Depois de ler os números com o recorte de cada um, o próximo movimento é ver o artefato funcionando e depois testar a lógica no seu próprio trabalho com IA.

- Leia o paper completo no arXiv: Https://arxiv.org/abs/2612.17072
- Abra a página do paper no Hugging Face, onde estão o resumo da arquitetura, os resultados-chave e o convite para testar no seu robô: https://huggingface.co/papers/2612.17072
- Entre no Skill Hub para subir, baixar e reproduzir skills de robô: https://robot-opensauce.com/
- Consulte a página do projeto, que reúne os detalhes para começar e o loop completo de baixar e adaptar: https://robot-opensauce.github.io/
- Participe do canal de discussão do projeto: https://discord.gg/BPsNSDj6Ja
- Pratique: Escolha uma tarefa que você já resolve no seu assistente de IA e escreva a skill dela, estratégia, quando a estratégia se aplica, o que costuma falhar e como corrigir, antes de testar no modelo novo.
- Pratique também a comparação: Rodando a mesma tarefa com e sem as suas instruções escritas, meça a diferença e anote quais partes da sua receita são independentes de modelo. Isso é o equivalente, no seu dia, à separação entre skill e MCP.

Fonte: <https://robot-opensauce.github.io/>

## Além do vídeo

- Horários exatos de submissão: V1 em 10 de dezembro de 2026 às 16:48:52 UTC (11.715 KB) e v2 em 11 de dezembro de 2026 às 17:12:20 UTC (11.926 KB).
- O paper está classificado na categoria cs.RO (Computer Science > Robotics) e tem DOI oficial 10.48550/arXiv.2612.17072.
- A lista de trabalhos parecidos reunidos pelo bot da página do Hugging Face: Alignment Drives Reuse, EvoTER, EmbodiedEvo, World In-Context Learning for Agentic Robot Manipulation, ACE-CaP-0, HexaShell e RESET.
- Na página do Hugging Face, o paper apareceu como #2 Paper of the day, com 78 upvotes, e tem 1 coleção incluindo-o, sem modelo, dataset ou space vinculados.
- O arXiv oferece o texto em PDF, em HTML experimental e em fonte TeX, além de ferramentas bibliográficas associadas.
- A página do paper explica como vincular a referência em README de modelo, dataset ou space no Hugging Face, citando arxiv.org/abs/2612.17072.
- Os vídeos do projeto citados na página, robôs montando um coração de tangram e desenhando um retrato em grupo, não entraram no vídeo.
