# DeepSeek escreve o código do chip chinês

_2026-12-20 · reportagem_

A DeepSeek publicou o update 1214 do V4.1 Flash e afirma ter treinado essa versão em aceleradores Huawei Ascend 950DT junto com GPUs da Nvidia, usando o próprio modelo para escrever kernels do chip que rodam cerca de 3,57 vezes mais rápido que os da versão de outubro. A atualização já está no app de chat, no site e na API, com o mesmo nome e o mesmo preço, e o modelo agora opera o computador sozinho: lê a janela, decide onde clicar, o que digitar e quando rolar. Esta apostila explica o que é um kernel, por que o embargo aos chips Blackwell empurra a China para o hardware doméstico, o que cada número de hardware e de benchmark significa e o que é medição interna da empresa. Você vai aprender onde conferir a chave Computer use no DeepSeek Harness, quais sistemas operacionais são aceitos, como fica a tabela de preços por milhão de tokens no horário de pico e fora dele, e como baixar os pesos sob licença MIT para medir o resultado na sua própria máquina. No fim, há um roteiro de passos para testar hoje, os riscos de permissions em automação e o glossário dos termos que aparecem na história.

## O contexto

A DeepSeek atualizou o V4.1 Flash para a versão 1214 e afirma que essa edição foi treinada em aceleradores Huawei Ascend 950DT, junto com GPUs da Nvidia. A novidade não é só a nota de lançamento: segundo a empresa, o modelo aprendeu a escrever kernels, os programas que fazem a matemática de um modelo rodar dentro de um chip específico, e que os kernels escritos para o Ascend rodam cerca de 3,57 vezes mais rápido que os da versão anterior, a 1017, de outubro.

O pano de fundo é comercial, não técnico. Os chips Blackwell da Nvidia, incluindo o GB300, não podem ser vendidos na China. Um laboratório chinês tem hoje três caminhos: treinar com Nvidia antigo, treinar com hardware da Nvidia fora do país ou treinar em chip doméstico. A DeepSeek escolheu o terceiro caminho e mostrou números da casa.

A atualização também traz uso do computador: o modelo olha a janela de um aplicativo e decide onde clicar, o que digitar e quando rolar, enquanto o app de agente executa a ação e devolve o resultado. E a empresa declarou estar construindo em direção ao autotreinamento recursivo, o RSI, a ideia de que a IA ajuda a fabricar a ferramenta que vai treiná-la.

Depois de ler esta apostila, você sabe o que cada número significa e contra o que ele foi medido, onde conferir a chave de uso do computador, quais sistemas são aceitos, quanto custa chamar o modelo pela API no horário de pico e fora dele, e como baixar os pesos abertos para testar no seu próprio hardware.

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## A atualização 1214: já está no ar, com o mesmo nome e o mesmo preço

A DeepSeek não abriu espaço para teste nem criou nome novo. O update 1214 já vive no app de chat, no site e na API, com o mesmo preço de antes, e a nota oficial de 14 de dezembro de 2026 diz que as chamadas de API não mudam. Na prática, nada do seu código precisa ser reescrito para receber a versão nova: é o tipo de atualização que entra em produção sem janela de migração.

Por trás dele está o mesmo modelo mixture-of-experts lançado em setembro, com 552 bilhões de parâmetros pela contagem da empresa. Mixture-of-experts significa que o modelo é organizado em vários grupos de pesos, os especialistas, e que para cada palavra gerada só uma parte dele é ativada. É assim que um modelo desse tamanho consegue ter preço de chamada baixo: você paga pelo trecho que trabalhou, não pelo inteiro.

Para quem usa via API, o nome que você chama está na tela: deepseek-flash. Os identificadores de edição importam para ler os resultados: 1214 é a versão nova e 1017 é a de outubro. É entre esses dois números que a empresa compara todos os ganhos que aparecem nesta apostila, e é essa comparação que responde à pergunta 'isso serve para mim amanhã?'.

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## O que é um kernel e por que ele é o gargalo

Kernel é o programinha que faz a matemática do modelo rodar dentro de um chip específico. Um modelo de IA, visto de longe, é álgebra: multiplicações de matrizes, somas, funções de ativação, moving de dados entre memória e unidade de conta. Quem traduz isso em instruções que aquele silício executa bem é o kernel.

A Nvidia tem anos desse trabalho acumulado em volta do CUDA, a sua plataforma de software. Esse acervo pesa mais que o silício isolado: quase toda biblioteca de IA já sai pronta e ajustada para uma GPU Nvidia. O Ascend 950DT é o acelerador novo da Huawei, o chip que roda o treino e a resposta, e como ele tem poucos kernels prontos, quase tudo ainda precisa ser escrito à mão, por engenheiro, em ciclos lentos de tentativa e medição.

Aí está o sentido do número de 3,57 vezes. Se o modelo escreve kernels que rodam 3,57 vezes mais rápido que os da versão anterior, o custo de produzir esse código desaba: cada rodada de ajuste nesse chip custa menos tempo de máquina e menos hora de especialista. É um caminho concreto para afunilar a diferença de software que separa o Ascend do ecossistema CUDA.

O segundo ponto é mais sutil e importa para quem trabalha com infraestrutura: o resultado sugere que o modelo pode ser ajustado para o very chip em que ele foi treinado. Em vez de uma ferramenta genérica escrevendo código para um hardware que não conhece por dentro, a IA que roda no chip passa a escrever o código do próprio chip.

## O exame de kernel: Internal-Ascend-Kernel-Bench

Esse resultado não saiu do nada nem veio de um ranking público. A DeepSeek montou um exame próprio, o Internal-Ascend-Kernel-Bench, que mede se o modelo escreve kernels complexos para o acelerador. A empresa diz ter criado medições internas exatamente para quantificar quanto o modelo contribui com o próprio treino.

A leitura dos números abaixo precisa manter o recorte: todos foram medidos no mesmo exame interno, comparando a versão nova com a versão de outubro e com o modelo maior da linha. Isso torna a comparação válida dentro da casa da DeepSeek e inútil como promessa para o seu projeto, onde o hardware, as tarefas e a métrica são outros.

- 65,3% das tarefas do exame passaram de primeira na versão 1214. A métrica é acerto na primeira tentativa, o que mede usabilidade no dia a dia, não a qualidade máxima que o código poderia atingir com retrabalho.
- A versão 1017, de outubro, fez 50,0% no mesmo exame, o que dá a referência de quanto o novo treino mudou o comportamento da versão anterior dentro da mesma prova.
- O V4-Pro, que é maior, ficou em 6,7%. É o dado mais contraintuitivo da história: tamanho de modelo não traz de graça a habilidade de escrever kernel para um chip específico; treino voltado para essa habilidade traz.
- Os kernels escritos pela versão nova rodam cerca de 3,57 vezes mais rápido que os escritos pela versão de outubro. A DeepSeek mede isso como a velocidade média dos kernels que cada versão escreveu, ou seja, é uma comparação entre duas gerações do próprio modelo, não uma medição contra código escrito por engenheiros humanos.

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## Por que o chip chinês: Blackwell vetado na China

A razão é comercial, não técnica. Os chips Blackwell da Nvidia, incluindo o GB300, não podem ser vendidos na China. Um laboratório de lá treina com Nvidia antigo, com hardware da Nvidia fora do país, ou com chip doméstico. Essa restrição não é um detalhe de rodapé do anúncio: ela explica por que a DeepSeek gastou esforço de engenharia num acelerador que ainda está um degrau abaixo do topo de linha.

O histórico ajuda a medir o tamanho da mudança. O treino do V3, versão anterior, rodou em 2.048 H800 da Nvidia, um chip já limitado para exportação, mas ainda Nvidia. Agora o Ascend entra no treino de uma versão que, pelos números divulgados, trabalha melhor no próprio Ascend. Aí o chip doméstico deixou de ser só plano B.

Para quem acompanha de fora, a consequência é dupla. Se o gargalo de hardware pode ser atacado por software escrito pela própria IA, a restrição comercial perde parte da força. E o mercado de aceleradores alternativos ganha um argumento difícil de ignorar: um modelo que produz o código necessário para ele rodar.

## Os números do hardware

O hardware ainda está um degrau abaixo, e a DeepSeek mostra os números em vez de esconder. As três medidas abaixo descrevem o topo de linha do Ascend 950DT e com que elas foram comparadas. Nenhuma delas, isolada, diz quanto o chip rende numa tarefa real.

- 144GB de memória de alta largura no 950DT, contra 288GB do GB300, da Nvidia: é metade. Memória define quanto do modelo e do contexto cabe no chip sem trocar dados com fora; com metade, modelos grandes exigem mais particionamento ou mais chips.
- 4 TB/s de largura de banda de memória. É a velocidade com que o chip lê e escreve na própria memória. Em geração de resposta, onde a conta é pequena e o movimento de dados é grande, essa medida costuma pesar mais que o pico de aritmética.
- 2 PFLOPS de conta em FP4, o que é perto de 13% do pico denso em FP4 do GB300. FP4 é um formato de número bem grosso, que economiza conta ao aceitar mais erro em cada valor. O número não diz quantos tokens por segundo você vai obter: throughput depende de software, de paralelismo e de quanto do modelo cabe na memória.
- Comparável: o 950DT é descrito como acelerador para decodagem, a geração de resposta, e para treino, não só para uma das duas etapas.

## Os benchmarks públicos: onde passa e onde fica atrás

![No SWE-sweep, o 1214 marca 13,1 e deixa GPT 6.2 Sol e Claude Opus 5.5 para trás.](figuras/07-os-benchmarks-publicos-onde-passa-e-onde.png)

_No SWE-sweep, o 1214 marca 13,1 e deixa GPT 6.2 Sol e Claude Opus 5.5 para trás._

Nos cinco benchmarks públicos que a DeepSeek listou, o 1214 passa o 1017 em todos. Contra os rivais, o retrato é mais seletivo: o SWE-sweep é o único dos cinco em que ele deixa todos os quatro concorrentes para trás. Os números abaixo vêm da tabela do lançamento; cada um vale apenas dentro do teste em que foi medido e comparado aos demais modelos daquela mesma linha.

- SWE-sweep, teste de agente que resolve problema de código: 13,1 do 1214, contra 11,6 do GPT 6.2 Sol, 10,1 do Claude Opus 5.5, 4,9 da versão 1017, 3,9 do MiniMax M4 e 2,9 do Kimi K3.1 Pro. É o ponto forte da versão nova e o único em que ela lidera sozinho.
- Terminal-Bench 4.1, que mede o agente resolvendo tarefa direto no terminal: 61,1, contra 39,2 da versão 1017. Nessa prova, o Kimi K3.1 Pro ainda marca 68,2, o Claude Opus 5.5 66,4, o GPT 6.2 Sol 61,5 e o MiniMax M4 56,6.
- THU-ResearchMath, conjunto de 65 problemas de pesquisa da Universidade Tsinghua: 65,7, contra 42,7 da versão 1017, o salto mais largo da lista. Mas nessa prova os dois rivais fechados seguem acima de 80: 86,2 do GPT 6.2 Sol e 81,3 do Claude Opus 5.5.
- OSWorld V2.1: 83,3, contra 74,9 da versão 1017. Os valores marcados com asterisco na tabela correspondem ao subconjunto offline do teste, caso do 1214, do 1017, do GPT 6.2 Sol (75,5) e do Claude Opus 5.5 (87,2); MiniMax M4 (80,0) e Kimi K3.1 Pro (79,6) aparecem sem a marca, ou seja, não são a mesma medição.
- Os dois saltos mais largos, em agente e em matemática, apontam para onde foi o treino: executar tarefas de vários passos e resolver problemas longos, e não simplesmente responder mais bonito.
- A empresa afirma que o modelo fica em paridade com modelos de código aberto várias vezes maiores que ele. É afirmação da DeepSeek, não medição independente.

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## Uso do computador: como funciona

Agora o modelo mexe no computador sozinho. Ele olha a janela de um app e decide onde clicar, o que digitar ou quando rolar. O agente executa a ação, captura o resultado e devolve para o modelo decidir o próximo passo. É um ciclo de percepção e ação, não um formulário preenchido por script fixo: se a tela mudou, a decisão muda junto.

O app de agente da empresa, o DeepSeek Harness, é o que carrega a ação e devolve o resultado. O recurso também roda no Codex e no OpenCode. No caso do Codex, o guia da DeepSeek diz que ele já tem uso do computador e funciona com o modelo deepseek-flash. Claude Code e Cursor não têm uso do computador próprio: eles entram por servidor MCP, o padrão que conecta ferramentas aos apps de IA, usando o servidor que vem no DeepSeek Harness.

A DeepSeek diz que o agente roda tarefas longas em segundo plano, desde que receba permissão e instrução clara. As duas condições são parte do recurso, não enfeite: sem a permissão concedida, a ação não acontece; sem instrução clara, o agente fica decidindo sozinho sobre um objetivo mal definido, e é aí que automação em tela causa estrago.

Antes de ativar, entenda o desenho de segurança. O sistema pede macOS 14 ou superior, ou Windows 11 x64 nativo; Linux dentro do Windows não serve. A chave fica em Plugins, dentro das configurações do plugin embutido, e pode ser desligada por ali quando você não está usando.

Fonte: <https://api-docs.deepseek.com/guides/computer_use/>

## Onde ligar o uso do computador

1. Baixe ou atualize o DeepSeek Harness na página oficial de download. Resultado esperado: o app instalado, com a versão 0.3.0-rc.3 ou superior, porque é a partir dela que o uso do computador já vem ligado.
2. Confira o sistema antes de qualquer teste: macOS 14 ou superior, ou Windows 11 x64 nativo. Resultado esperado: a opção disponível no app. Linux rodando dentro do Windows não é aceito, então não insista nesse caminho.
3. Abra "Plugins" na barra lateral e localize a chave "Computer use" em "Built-in plugin settings". Resultado esperado: a chave visível e marcada como ligada, já que ela vem ligada a partir da versão 0.3.0-rc.3.
4. Conceda permissão só ao que a tarefa precisa, uma tela ou um app por vez. Resultado esperado: o agente executa a ação dentro do escopo autorizado e devolve o resultado para a próxima decisão, sem acesso a tudo que está aberto na sua máquina.
5. Se a ideia é usar dentro do Codex, siga o guia de integração do Codex com a API da DeepSeek. Resultado esperado: o Codex operando com uso do computador e chamando o modelo deepseek-flash.
6. Se a ideia é usar no Cursor ou no Claude Code, suba o servidor MCP que vem no DeepSeek Harness. Resultado esperado: os dois apps enxergando a ferramenta de uso do computador via MCP, já que nenhum deles tem o recurso próprio.

Fonte: <https://api-docs.deepseek.com/guides/computer_use/>

## Autoaprimoramento: o que é RSI e o que foi dito

A DeepSeek soltou uma frase que muda o tamanho da história: diz estar construindo em direção ao autotreinamento recursivo, o RSI. Traduzindo: a IA ajuda a fabricar a ferramenta que vai treiná-la, e cada versão melhora a seguinte. O caso mais claro no anúncio é o kernel, porque escrever kernel é hoje trabalho humano e caro.

Por isso a empresa criou exame interno, para medir quanto o modelo contribui com o próprio treino, como no teste de kernel. Uma medição assim não cabe num benchmark de mercado: ela precisa perguntar se o modelo melhorou a infraestrutura que produz a próxima versão. A DeepSeek afirma que a versão nova é mais forte justamente nas habilidades de que precisa para o próprio treino, entre elas desenvolvimento de kernel e design de framework.

Vale separar fato de projeção. A declaração é de direção, construída em direção a algo, e não a entrega de um sistema que se refaz sozinho. O que está medido, nos números divulgados, é desempenho em tarefas de kernel e em benchmarks de agente. Se um dia houver um sistema que treina a si mesmo sem intervenção, ele vai aparecer como outro anúncio.

## Quanto custa e o que está aberto

O preço está igual ao de antes da atualização, o que torna o teste barato: chamar a versão nova não muda a sua conta no fim do mês. A tabela trabalha com horário de pico e fora de pico, e a diferença é de exatamente metade, o que importa se você pode agendar lotes de processamento para fora do horário caro. Na conta por milhão de tokens, usar fora do pico corta o custo de entrada e de saída pela metade.

Os pesos completos estão na Hugging Face sob licença MIT, que deixa qualquer pessoa baixar, rodar e mexer no modelo. Isso muda a relação com os números publicados: dá para medir o resultado no seu hardware, sem depender da tabela da empresa, e conferir no seu caso o que os benchmarks só sugerem no deles.

- Nome na API: deepseek-flash.
- No horário de pico: US$ 0,30 por milhão de tokens de entrada e US$ 1,20 por milhão de saída.
- Fora do pico, os dois caem pela metade: US$ 0,15 de entrada e US$ 0,60 de saída por milhão, ou seja, o preço a partir do qual a linha é anunciada.
- O horário de pico vai das 01h às 04h e das 06h às 10h UTC, de segunda a sexta. Fora dessas janelas vale a tabela mais barata.
- O preço é por milhão de tokens e depende de entrada e saída: uma tarefa que manda muito contexto e recebe resposta curta pesa na entrada; uma que gera texto longo pesa na saída.

```
https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
```

Fonte: <https://api-docs.deepseek.com/quick_start/pricing>

## Como funciona na prática

Imagine que você mantém uma rotina de terminal que precisa verificar se um serviço respondeu e registrar a saída. No Terminal-Bench 4.1, o tipo de prova em que a versão nova subiu de 39,2 para 61,1, o agente resolve tarefas justamente numa tela de comando: ele decide o passo, executa, lê o resultado e escolhe o próximo. É o cenário em que a melhoria aparece com mais força.

Imagine agora a mesma tarefa com uso do computador. Você abre o painel do serviço numa janela e dá uma instrução clara, passo a passo, com escopo pequeno: ler o status, copiar o resultado para um arquivo e parar. O modelo olha a janela, decide onde clicar e o que digitar; o DeepSeek Harness executa cada ação e devolve o resultado para a decisão seguinte. Como a tarefa é longa e repetitiva, ela pode rodar em segundo plano, porque você deu permissão e instrução clara, as duas condições que o recurso exige.

O exemplo que não funciona é o oposto: uma instrução vaga, do tipo resolva isso para mim, com a sessão inteira autorizada e várias abas abertas. Aí o agente decide sozinho sobre um objetivo mal definido, com acesso maior do que a tarefa precisava. A regra prática é simples: quanto menor o escopo da permissão e mais explícita a sequência de passos, mais previsível o resultado.

Exemplo: para conferir o ganho de kernel na sua máquina, a rota é baixar os pesos abertos sob licença MIT e rodar uma carga parecida com a sua, medindo tempo por tarefa. O número de 3,57 vezes foi medido no exame interno da DeepSeek, no Ascend; ele não se transporta para o seu hardware por declaração.

## Linha do tempo

![A base de 552 bilhões em setembro, a 1017 em outubro e a 1214 em 14 de dezembro de 2026.](figuras/13-linha-do-tempo.png)

_A base de 552 bilhões em setembro, a 1017 em outubro e a 1214 em 14 de dezembro de 2026._

As datas ajudam a entender por que os números são comparados sempre entre duas edições de um mesmo modelo, e não entre modelos diferentes.

- Setembro de 2026: a DeepSeek lança o modelo mixture-of-experts de 552 bilhões de parâmetros que segue sendo a base do V4.1 Flash.
- Treino do V3, versão anterior, sem data divulgada: rodou em 2.048 H800 da Nvidia.
- Outubro de 2026: circula a versão 1017 do V4.1 Flash, que fica como referência de comparação em todos os resultados divulgados.
- 14 de dezembro de 2026: nota oficial publica o update 1214 no app de chat, no site e na API, com o mesmo nome e o mesmo preço, e informa as medições de kernel e de uso do computador.

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## Quem ganha e quem perde

Ganham os laboratórios chineses que precisam treinar sem acesso ao topo de linha da Nvidia: ter um modelo que escreve os kernels do acelerador doméstico reduz o custo de tornar esse chip utilizável. A restrição de venda continua valendo, mas o gargalo deixa de ser parede, porque passa a ser atacado por software.

Ganham os usuários da API e quem trabalha com open source. O preço está travado e o nome da chamada não mudou, então o teste é gratuito em termos de retrabalho; e os pesos sob licença MIT permitem rodar, auditar e modificar fora da infraestrutura da empresa.

Fica sob pressão o argumento de que a vantagem de um ecossistema é só o silício. O acervo de kernels em volta do CUDA segue sendo a referência, e a diferença ainda não foi apagada, mas passou a existir um caminho automatizado para encurtá-la, o que muda o cálculo de quem aposta em acelerador alternativo.

Nos benchmarks públicos, os rivais fechados seguem na frente onde a tarefa exige raciocínio longo: na prova de matemática de pesquisa, os dois fechados listados permanecem acima de 80, contra 65,7 da versão nova, e no Terminal-Bench 4.1 o Kimi K3.1 Pro ainda marca 68,2 contra 61,1. Quem precisa de matemática de nível de pesquisa ou do agente mais forte em terminal não trocou de lado com essa atualização.

## O que ainda não se sabe

O que a empresa não detalhou pesa tanto quanto o que ela mostrou, e é bom tratar cada número desta apostila com o recorte dele na mão. Os resultados de kernel vêm de exame interno, definido e medido por quem tem interesse no resultado, sem que a DeepSeek tenha aberto o volume de treino em cada tipo de chip, quais GPUs da Nvidia entraram nem em que etapa o Ascend trabalhou.

Some a isso o custo e o risco operacional. Rodar os pesos de um modelo de 552 bilhões de parâmetros exige infraestrutura adequada, e o preço baixo da API não se traduz automaticamente em custo baixo na sua máquina. E uso do computador é a superfície de risco mais sensível do pacote: o agente executa ações reais numa tela real.

- Fato divulgado pela empresa: os 3,57x de velocidade de kernel e os 65,3% de acerto de primeira, ambos do Internal-Ascend-Kernel-Bench. São números internos, não verificação independente.
- Fato com ressalva de medição: no OSWorld V2.1 os valores marcados com asterisco vêm do subconjunto offline do teste, então comparar um número com asterisco contra um sem asterisco é comparar medições diferentes.
- Em aberto: quanto treino rodou em cada tipo de chip, quais GPUs da Nvidia foram usadas e em que etapa o Ascend participou. Sem isso, não dá para saber se o chip doméstico sustentou a parte principal do treino.
- Afirmação da empresa, não medida independente: a paridade com modelos abertos várias vezes maiores.
- Risco de permissão: liberar a sessão inteira para o agente dá a ele alcance sobre tudo que está aberto na máquina. Autorize só o escopo da tarefa e acompanhe as primeiras execuções.
- Regra de uso humano: tarefa longa em segundo plano exige instrução clara e permissão concedida. Sem uma sequência explícita de passos, o agente decide sozinho, e decisão em tela tem consequência real.
- Custo: os preços de US$ 0,30 e US$ 1,20 por milhão valem no horário de pico, das 01h às 04h e das 06h às 10h UTC, de segunda a sexta. Fora dessas janelas, US$ 0,15 e US$ 0,60. Agende lotes para fora do pico antes de concluir que o modelo é caro.
- Pré-requisito que costuma pegar de surpresa: Windows 11 precisa ser x64 nativo; Linux dentro do Windows não serve.

Fonte: <https://api-docs.deepseek.com/guides/computer_use/>

## O que você pode fazer hoje

Se você mantém automação em navegador ou rotina de terminal, essa atualização já serve para testar hoje, porque nome e preço não mudaram. Os passos abaixo montam um teste pequeno, com custo previsível e escopo controlado.

1. Abra o DeepSeek Harness e confira a chave "Computer use" em "Plugins", dentro de "Built-in plugin settings". Resultado esperado: a chave visível, ligada desde a versão 0.3.0-rc.3, pronta para o primeiro teste.
2. Dê permissão só ao que a tarefa precisa, uma janela ou um app por vez. Resultado esperado: o agente atuando dentro do escopo autorizado, sem alcançar o resto da sessão.
3. Escreva a instrução passo a passo, em tarefas curtas. Resultado esperado: o agente executando e devolvendo o resultado de cada passo, em vez de improvisar por conta própria o próprio passo a passo.
4. Chame a API usando o nome deepseek-flash e registre o custo por tarefa. Resultado esperado: nenhuma mudança no seu código de integração e uma conta igual à de antes, com US$ 0,30 de entrada e US$ 1,20 de saída por milhão no pico.
5. Agende uma carga repetitiva para fora do pico, das 01h às 04h e das 06h às 10h UTC de segunda a sexta. Resultado esperado: o mesmo trabalho por metade do preço, US$ 0,15 de entrada e US$ 0,60 de saída por milhão.
6. Baixe os pesos sob licença MIT e rode uma tarefa parecida com a sua no seu hardware. Resultado esperado: um número local, obtido sem depender da tabela da empresa.
7. Compare a versão 1214 com a 1017 na sua própria carga, e anote em que teste a diferença apareceu. Resultado esperado: uma medição com recorte, que diz em que tarefa vale trocar e em qual não vale.

Fonte: <https://api-docs.deepseek.com/quick_start/pricing>

## Glossário

- Kernel: o programinha que faz a matemática de um modelo rodar dentro de um chip específico.
- Acelerador: o chip que roda o treino e a resposta de um modelo de IA.
- Mixture-of-experts: arquitetura em que o modelo é dividido em grupos de pesos e só parte deles é ativada para cada palavra gerada.
- Parâmetro: cada número ajustável dos pesos do modelo; a contagem da empresa para o V4.1 Flash é 552 bilhões.
- CUDA: a plataforma de software da Nvidia, em volta da qual se acumula o acervo de kernels que torna a GPU fácil de usar.
- Decodagem: a etapa de geração da resposta, em que o modelo produz token por token.
- Memória de alta largura: o tipo de memória usada em aceleradores, medida em gigabytes, que determina quanto cabe perto do chip.
- Largura de banda de memória: a velocidade com que o chip move dados entre ele e a própria memória, medida em TB/s.
- FP4: formato de número bem grosso, que economiza conta ao aceitar mais erro em cada valor.
- PFLOPS: unidade de capacidade de cálculo por segundo; no anúncio, 2 PFLOPS em FP4 no topo de linha do 950DT.
- Pico denso: o valor de referência de capacidade usado para comparar chips, contra o qual os 13% do 950DT foram medidos.
- MCP (Model Context Protocol): padrão que conecta ferramentas externas aos apps de IA; é por ele que Claude Code e Cursor usam o recurso.
- Agente: o programa que executa as ações decididas pelo modelo e devolve o resultado para a próxima decisão.
- Segundo plano: modo em que a tarefa longa continua rodando enquanto você faz outra coisa.
- RSI (autotreinamento recursivo): a ideia de que o modelo ajuda a construir a ferramenta que vai treinar a versão seguinte.
- Token: a unidade de texto cobrada na API; o preço é anunciado por milhão.
- Pesos: os números treinados do modelo; abertos neste caso, disponíveis para baixar.
- Licença MIT: licença que deixa qualquer pessoa baixar, rodar e mexer no modelo.
- Benchmark de primeira tentativa: métrica que conta quantas tarefas passam sem retrabalho, não a qualidade máxima do resultado.

## Para onde ir depois

O caminho depois de ler é sair da comparação alheia e entrar na sua: primeiro o app, depois a API, depois os pesos na sua máquina.

- Leia a nota oficial do lançamento 1214 para conferir nome, disponibilidade no app, no site e na API, e os benchmarks reportados: https://api-docs.deepseek.com/news/news261214/
- Siga o guia oficial de uso do computador para montar a permissão certa antes do primeiro teste: https://api-docs.deepseek.com/guides/computer_use/
- Baixe ou atualize o DeepSeek Harness na página oficial: https://www.deepseek.com/en/harness/
- Configure o Codex com a API da DeepSeek pelo guia de integração: https://api-docs.deepseek.com/quick_start/agent_integrations/codex/
- Confira a tabela de preços da API antes de calcular o seu teste: https://api-docs.deepseek.com/quick_start/pricing/
- Baixe os pesos do DeepSeek-V4.1-Flash-1214 sob licença MIT: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- Consulte o padrão MCP para entender como Claude Code e Cursor se conectam às ferramentas: https://modelcontextprotocol.io
- Pratique primeiro no OpenCode, que também roda o recurso: https://opencode.ai, e no Cursor: https://cursor.com
- Pratique em um roteiro curto: pegue uma tarefa de terminal que você faz à mão hoje, escreva os passos em ordem, autorize só o escopo necessário e cronometre o resultado para comparar com a sua versão anterior.

## Além do vídeo

- A observação de que os modelos frontier mais populares já tinham uso do computador, ou seja, a DeepSeek entrou num recurso existente em vez de inaugurá-lo.
- A linha Terminal-Bench Science da tabela pública de benchmarks, que aparece no anúncio mas não foi usada em nenhuma seção por não ter leitura limpa por modelo.
- A afirmação da empresa de que a versão nova é mais forte nas habilidades de que precisa para o próprio treino, citadas como desenvolvimento de kernel e design de framework, ficou apenas como contexto na seção de RSI.
- A menção de que o ganho de kernel sugere o modelo ajustado ao chip em que foi treinado, registrada na seção de kernel em vez de virar seção própria.
- As manchetes relacionadas da página sobre ferramentas abertas para programar no Ascend e sobre o roadmap de aceleradores da Huawei.
- A repercussão pública em rede social sobre a aposta chinesa em RSI, deixada de fora porque autor de post não funciona como fonte.
- A ponderação de que os 3,57x vêm de uma média calculada sobre tarefas do exame interno, tratada apenas como ressalva na seção de cuidados.
- O detalhe de que a nota oficial informa que as chamadas de API não mudam, que apareceu na seção da atualização mas não tem cena correspondente no vídeo.
