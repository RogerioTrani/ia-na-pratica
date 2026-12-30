# Gemini Helium: 40% menos texto na mesma nota

_2026-12-30 · noticia_

O Google lançou o Gemini Helium em 18 de dezembro de 2026, um modelo desenhado para alto volume de chamadas, latência baixa e resposta curta. Esta apostila explica de onde vem a economia: no nível padrão de raciocínio, o Helium alcança a melhor nota de inteligência do Gemini Hydrogen usando mais de 40% menos tokens de saída, com preço publicado de US$ 1,50 por milhão de tokens de entrada e US$ 7,50 por milhão na saída. Você aprende a ler cada índice citado, do Artificial Analysis Intelligence Index v5.1 ao CWE-bench v2, e a separar o que é medição externa do que é teste interno da própria Google. No fim, há um passo a passo para auditar seu histórico de chamadas, rodar a mesma tarefa nos três níveis de raciocínio e decidir onde mover rota sensível a atraso.

## O fato

Em 18 de dezembro de 2026, o Google anunciou o Gemini Helium, modelo apresentado no blog oficial por Koray Kavukcuoglu, vice-presidente sênior do Google DeepMind e arquiteto-chefe de IA do Google. A definição dada pela empresa é direta: inteligência de primeira linha com velocidade e eficiência para cargas de trabalho de alto volume, subagentes paralelos e tarefas complexas do dia a dia. A model card publicada pela DeepMind no mesmo dia registra que o Helium é adaptado do Gemini 4 Hydrogen.

A promessa não é um teto novo de capacidade, e sim custo e latência. No setting de raciocínio padrão, o Helium iguala a melhor nota de inteligência do Gemini Hydrogen usando mais de 40% menos tokens de saída. Nos testes internos de código ao vivo da própria Google, a empresa informa queda de 20% a 30% no custo estimado no nível medium e turnos de código concluídos até duas vezes mais rápido no nível xhigh.

A largada foi global e simultânea nas superfícies de desenvolvedor, empresa e consumidor: API do Gemini, Google AI Studio, Google Antigravity, Gemini for business, aplicativo Gemini e, no Modo IA da Busca, para assinantes de Google AI Pro e Ultra. Em 23 de dezembro de 2026 o mesmo anúncio foi atualizado para somar o Helium for cyber, liberado a contas aprovadas do Fairwind Program.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## Por que isso importa

Trabalho de alto volume é aquele em que o mesmo formato se repete milhares de vezes: classificar pedido, resumir reunião, extrair campo de documento, corrigir um trecho de código, alimentar um pipeline de automação. Nessa modalidade, o que pesa no mês não é a qualidade da resposta isolada, e sim o produto entre preço por token, número de chamadas e tempo que cada chamada ocupa. Um modelo que entrega a mesma nota escrevendo menos ataca exatamente essas três pontas.

Latência é o intervalo entre o seu pedido e a resposta na tela. Ela importa porque define quantas etapas um agente consegue completar dentro do tempo que o usuário aceita esperar. Quando a resposta é mais curta e o turno de código é mais rápido, a conversa com a ferramenta fica mais densa: cabem mais iterações no mesmo minuto, e o retrabalho de revisar saída extensa diminui.

Existe uma razão estrutural para a economia aparecer primeiro no texto de saída. Na tabela anunciada, o token de saída custa cinco vezes o token de entrada: US$ 7,50 contra US$ 1,50 por milhão. Reduzir a resposta, e não o conteúdo enviado na requisição, corta a linha mais cara da fatura. Por isso a métrica de 40% é sobre tokens de saída, e é ela que muda o custo unitário de uma rota repetitiva.

O desenho de produto também muda. A Google posiciona o Helium como subagente paralelo: ele roda pesquisa, consulta de arquivo e implementação ao mesmo tempo, enquanto um modelo maior, como o Gemini Neon, organiza o trabalho aberto e difícil. Nessa arquitetura, velocidade e disciplina valem mais do que capacidade bruta, porque o gargalo deixa de ser a inteligência de uma chamada e passa a ser o custo de dezenas de chamadas simultâneas.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## Mesma nota com mais de 40% menos tokens de saída

![Helium iguala a nota do Hydrogen com mais de 40% menos tokens de saída.](figuras/03-mesma-nota-com-mais-de-40-menos-tokens-d.png)

_Helium iguala a nota do Hydrogen com mais de 40% menos tokens de saída._

O número precisa do recorte que o acompanha, senão ele vira outra afirmação. A comparação foi feita no setting de raciocínio padrão, o thinking ligado de fábrica, e o resultado é que o Helium alcança a melhor nota de inteligência já registrada pelo Hydrogen gastando mais de 40% menos tokens de saída. Isso significa igualar o teto do modelo anterior, e não bater o Hydrogen em seu melhor ponto usando menos texto por acaso.

Token é cada pedaço de texto que entra e sai do modelo, e é por token que a cobrança chega. Uma resposta que explica de forma enxuta a mesma coisa tem menos tokens de saída do que uma resposta prolixa, e a fatura acompanha isso. Imagine que uma tarefa produzia 1.000 tokens de saída: se a mesma informação sai em 600, a economia na linha mais cara do preço é direta, repetida em cada chamada.

Um detalhe que a model card registra é o limite de saída: a janela de contexto é unificada em 1 milhão de tokens, com até 128 mil tokens de saída por chamada síncrona no padrão e até 1 milhão pela via de decodificação longa em segundo plano. Ou seja, o modelo é capaz de respostas muito longas; o ganho anunciado está na escolha de não produzi-las quando a tarefa não pede.

Há uma ressalva que vem da própria documentação de limites: em alguns casos o modelo pode gastar mais tokens para maximizar desempenho, especialmente em níveis mais altos de raciocínio. Reduzir a saída não é uma garantia automática em toda tarefa, e o nível escolhido entra nessa conta.

Fonte: <https://deepmind.google/models/model-cards/gemini-helium/>

## Os números: preço e janela de contexto

A tabela anunciada é simples de ler e é ela que sustenta qualquer orçamento de rota. Os dois preços são por milhão de tokens e se aplicam a lados diferentes da chamada, o que muda a forma de estimar gasto.

A janela de contexto de 1 milhão de tokens é o volume de material que o modelo olha de uma vez. Pense nela como a mesa de trabalho: tudo o que couber ali está disponível para a tarefa, sem precisar resumir antes de enviar. Contexto grande não significa resultado melhor por si só, mas elimina uma etapa de pré-processamento que costuma custar chamadas extras.

- US$ 1,50 por milhão de tokens de entrada: O preço do conteúdo que você envia ao modelo. Sozinho, ele não diz o custo da tarefa, porque depende de quantos tokens entram em cada chamada.
- US$ 7,50 por milhão de tokens de saída: O preço do que o modelo escreve. É cinco vezes o preço da entrada, e por isso o texto enxuto é a maior alavanca de economia numa rota repetitiva.
- Janela de contexto de 1 milhão de tokens: O volume máximo de material olhado em uma tarefa. É o número que sustenta o bom desempenho em documentos extensos, registrado também como contexto unificado de entrada e saída na model card.
- Até 128 mil tokens de saída por chamada síncrona no padrão: o limite prático de resposta em uma chamada normal, com até 1 milhão disponível na decodificação longa em segundo plano.
- Combinação que decide o gasto do mês: Preço de saída, quantidade de chamadas e tamanho da resposta. Quem tem milhares de chamadas por dia sente o efeito de 40% menos tokens de saída antes de sentir qualquer diferença de nota.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## As notas externas e a tabela de benchmarks da DeepMind

![Notas no Artificial Analysis Intelligence Index v5.1, no nível máximo xhigh.](figuras/05-as-notas-externas-e-a-tabela-de-benchmar.png)

_Notas no Artificial Analysis Intelligence Index v5.1, no nível máximo xhigh._

Um dado externo ajuda a calibrar a comparação. No Artificial Analysis Intelligence Index v5.1, índice independente de capacidade geral, o Helium marca 55 no nível máximo de raciocínio, o xhigh, contra 50 do Gemini Hydrogen. A Google situa essa nota no topo da sua classe, atrás apenas de modelos maiores. No mesmo índice, a tabela pública da DeepMind registra 47 para o GPT-6.1 Terra e 52 para o Claude Sonnet 5.5.

No AutomationBench v1.5, avaliação de automação de processos mantida pela Zapier, a pontuação foi 52,0% na métrica Pass^5, que exige que a mesma tarefa passe cinco vezes seguidas. É a leitura mais próxima de um fluxo de trabalho real: não basta acerto esporádico, o processo tem de se repetir sem quebrar. A Google afirma que o resultado fica à frente de modelos maiores de fronteira.

A model card da DeepMind traz a tabela completa comparando Helium, Hydrogen, GPT-6.1 Terra e Claude Sonnet 5.5 em seis famílias de teste. Vale ler cada linha com a métrica exata, porque o mesmo benchmark pode mudar de resultado conforme a variante usada. A metodologia está publicada em página própria.

- AA Index v5.1: 55 (Helium) contra 50 (Hydrogen), 47 (GPT-6.1 Terra) e 52 (Claude Sonnet 5.5). Índice geral; não mede custo nem latência.
- AutomationBench v1.5, Pass^5: 52,0% contra 44,0% do Hydrogen, 24,0% do GPT-6.1 Terra e 35,0% do Claude Sonnet 5.5. Mede repetibilidade em automação de processos.
- SWE-sweep com harness mini-SWE: 9,1% contra 5,3% do Hydrogen, 6,2% do GPT-6.1 Terra e 6,1% do Claude Sonnet 5.5. Descoberta e correção de bugs no repositório inteiro.
- Terminal-Bench 4.1, resultado ajustado contra trapaça: 60,0% contra 59,7% do Hydrogen, 53,3% do GPT-6.1 Terra e 63,9% do Claude Sonnet 5.5. Trabalho em terminal.
- Agents' Last Exam v1.1 (ALE Claw): 74,3% contra 67,3% do Hydrogen, 65,0% do GPT-6.1 Terra e 68,8% do Claude Sonnet 5.5. Tarefas longas de agente.
- MKA Climb WSR: 53,8% contra 53,4%, 43,8% e 52,0%. Diferença pequena demais para sustentar conclusão de qualidade multimodal isolada.
- Video-MME-v2, pontuação de grupo: 64,6% contra 64,1%, 56,7% e 49,0%. Compreensão de vídeo.
- GraphWalks, 256 mil a 1 milhão de tokens, BFS em F1: 86,8% contra 58,5%, 76,0% e 77,9%. Navegação em material muito longo.
- Terminal-Bench Science 0.1, harness nativo: 61,0% contra 52,9%, 58,3% e 59,9%. Raciocínio científico em ambiente de execução.
- HLE-Diamond: 64,7% contra 58,8%, 47,3% e 53,3%. Raciocínio difícil em várias áreas.

Fonte: <https://deepmind.google/models/model-cards/gemini-helium/>

## Latência e custo lado a lado

Os números de velocidade e economia vêm de medições diferentes e não se somam. Alguns saem de testes internos de código ao vivo, outros de índices de arena com julgamento humano. Usar dois deles como se fossem o mesmo experimento é o erro mais comum ao ler um anúncio de modelo.

A leitura correta é por caso de uso: Quanto de texto sai, quanto tempo o turno leva, quanto custa a tarefa terminada. Abaixo, cada número com sua unidade e o que ele não prova.

- Mais de 40% menos tokens de saída no nível padrão de raciocínio, contra o Hydrogen: diz quanto texto o modelo escreve a menos, nada diz sobre qualidade em tarefa fora do índice medido.
- Custo estimado 20% a 30% menor no nível medium, nos testes de código ao vivo da Google: economia em sessão de desenvolvimento, medido internamente; não é preço de tabela nem vale automaticamente para outra carga.
- Turnos de código até duas vezes mais rápidos no xhigh: o ganho é de tempo de sessão, que deixa de existir, e não de preço por token.
- 43% menos tempo mediano por tarefa e 17% menos custo mediano por tarefa no Agent Arena Index, no xhigh: mediana é o caso típico, então metade das tarefas fica melhor que isso e metade pior.
- US$ 1,25 contra US$ 2,42 por tarefa: Custo mediano do Helium comparado a concorrentes maiores no mesmo índice, cerca de metade. Não é o preço de uma chamada isolada.
- 36,1% menos tempo total e 56,7% menos tokens de entrada na geração do jogo Brasswork Bastion, no Google Playground, contra o Hydrogen: resultado de uma demonstração específica, não taxa média de qualquer geração.
- 15,9% mais rápido e 30,2% menos tokens no total no Parking Bench, cinco quebra-cabeças de carros em 3D jogados a partir de retratos do tabuleiro: mede desempenho em ambiente fechado de jogo.
- Releituras de arquivo 54% menores e edições canceladas ou revertidas 40% menores, nos testes internos de código: menos retrabalho para quem revisa saída de agente.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## No código: turnos, repositório inteiro e código seguro

Turno é uma rodada completa de trabalho do agente: o pedido entra, o modelo lê arquivos, edita e devolve. Reduzir o tempo de turno encurta a sessão inteira, porque o custo de uma tarefa de código é a soma de muitos turnos, não de um só.

O teste de repositório inteiro é o SWE-sweep, que mede descobrir e corrigir bugs no projeto todo, no nível xhigh de raciocínio. O harness é o conjunto de testes que faz o modelo trabalhar contra o repositório: com o harness mini-swe-agent, o Helium marcou 9,1% contra 5,3% do Hydrogen, a um custo menor por tarefa. Trocando o harness para o Antigravity CLI, com subagentes em paralelo, a nota subiu para 18,9% contra 13,5%. A diferença entre as duas linhas mostra que a arquitetura em volta do modelo muda o resultado tanto quanto o modelo.

O TrustyWebBench v1.8 é avaliação interna da Google sobre gerar código seguro desde o início: 7,5% contra 1,5% do Hydrogen. São notas baixas em valor absoluto, que servem para comparar os dois modelos, e não como selo de segurança de nada.

Fora do teste, o comportamento declarado é de edição cirúrgica: mudanças pontuais em código existente em vez de reescrever o entorno, com suporte a fluxos de vários passos como depuração, investigação de causa raiz, tarefas de SQL e de API, e entregáveis com várias ferramentas, agrupando chamadas de ferramenta em paralelo com saídas estruturadas.

- SWE-sweep: Repositório oficial em https://github.com/facebookresearch/swe-sweep e página do benchmark em https://swesweep.com/
- Mini-swe-agent: repositório oficial em https://github.com/SWE-agent/mini-swe-agent e documentação em https://mini-swe-agent.com/latest/
- Como reproduzir a leitura: Antes de comparar duas notas de SWE-sweep, confira qual harness foi usado, porque mini-swe-agent e Antigravity CLI produzem números diferentes no mesmo modelo.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## Qualidade julgada por pessoas e menos ação que ninguém pediu

No Code Arena, leaderboard de WebDev em que pessoas reais avaliam as respostas, o Helium chegou a 1.755 contra 1.699 do Hydrogen. São 56 pontos de diferença, e ele entra como o modelo mais rápido do top 10. Arena mede preferência humana, não custo por chamada: a nota diz que a resposta agradou mais a quem escolhe entre duas opções, e não que a tarefa ficou mais barata.

A disciplina do agente é o outro lado da mesma moeda. Nas avaliações internas da Google, comparado ao Hydrogen, o Helium cortou em mais da metade as ações que ninguém pediu e reduziu quase pela metade as alegações inventadas, porque sinaliza o detalhe não verificado e a suposição arriscada antes de editar. Em sessões reais de código, releu arquivos 54% menos vezes e teve edições canceladas ou revertidas 40% menos.

Para quem revisa trabalho de agente, essa é a parte com efeito imediato no custo oculto. O gasto de uma tarefa de agente nem sempre está na fatura da API: está no minuto de atenção que um humano perde desfazendo edição que ninguém pediu, relendo arquivo que já foi lido ou conferindo uma afirmação que o modelo inventou.

Cuidado com a leitura: As melhorias de disciplina vêm de avaliações internas da Google. São comparativos entre os dois modelos da própria casa, medidos nos testes deles, e não auditoria independente.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## Trabalho de escritório, raciocínio difícil e documentos muito longos

Fora do código, o retrato é de entrega de escritório. No AA-Briefcase, o Helium ficou em quarto lugar geral no xhigh, com 1.753 de Elo, 190 pontos acima do Hydrogen, e a Google informa que ele supera modelos maiores. Em apresentações a vantagem foi de 262 pontos e, em análise, de 239. Quarto lugar é posição de ranking: significa que há modelos à frente, e o número só compara tarefas desse índice.

Em raciocínio difícil multiárea, o HLE-Diamond deu 64,7% contra 58,8% do Hydrogen, quase 6 pontos acima, à frente dos modelos concorrentes da sua classe. Em tarefas longas de agente, o Agents' Last Exam marcou 74,3% contra 67,3%, resultado que a Google descreve como igualando ou superando modelos maiores de fronteira a um custo menor.

O salto mais visível está em texto muito longo. No GraphWalks, na faixa de 256 mil a 1 milhão de tokens, a nota passou de 58,5% para 86,8%, quase 30 pontos. Essa é a faixa de preço onde uma janela de contexto grande vira economia real: o documento inteiro entra em uma chamada, em vez de ser resumido, fatiado e reenviado várias vezes, com perda de detalhe no caminho.

Nos testes de acesso antecipado, parceiros empresariais destacaram o desempenho em trabalho de conhecimento de alto volume e documentos grandes e complexos, com atenção a detalhe, checagem cruzada e execução consistente em tarefas de vários passos. É retorno de early-access, não avaliação externa ampla.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## O papel de subagente paralelo na linha de produção

![O Neon despachou 25 testadores Helium, triou relatórios e corrigiu quatro bugs.](figuras/10-o-papel-de-subagente-paralelo-na-linha-d.png)

_O Neon despachou 25 testadores Helium, triou relatórios e corrigiu quatro bugs._

A Google define o papel do Helium na arquitetura de agentes: ele roda como subagente paralelo, fazendo pesquisa, consulta de arquivo e implementação ao mesmo tempo, enquanto um modelo maior, como o Neon, organiza o trabalho aberto e difícil. Na demonstração oficial, o Neon despachou 25 testadores Helium em paralelo num jogo 3D ao vivo, depois triou os relatórios, corrigiu quatro bugs e refez a checagem no navegador.

No Arena's Agent Arena Index, no xhigh, o Helium fez 1.284 contra 1.265 do Hydrogen e ficou como o segundo modelo mais rápido do índice. O custo mediano por tarefa foi de US$ 1,25 contra US$ 2,42 dos concorrentes maiores, com desempenho equiparado.

A lógica de escolher essa posição é econômica. Um modelo maior é caro demais para rodar 25 vezes ao mesmo tempo, e um modelo fraco demais devolve relatórios que precisam ser reescritos. O subagente paralelo precisa de nota suficiente para trabalhar sozinho e preço baixo o bastante para multiplicar.

No aplicativo Gemini, o Helium passa a ser o modelo padrão do agente novo do Gemini, lançado dias antes do anúncio. O trabalho declarado ali é de assistente pessoal em tarefas de vários passos: transformar material velho em apresentação revisada, reunir e comparar cotações de seguro, transformar anotações bagunçadas em pontos de fala antes de uma reunião.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## Os níveis de raciocínio e a rota de alto volume

O Helium aceita níveis de raciocínio como medium, xhigh e o minimal, o mais enxuto. A Google reintroduziu o minimal para quem programa pela API, atendendo a pedidos de feedback. O destino declarado é o trabalho sensível a atraso e de alto volume, aquele que antes corria nos modelos Flash.

Isso importa porque define para onde vai sua rota atual. Quem tinha um caminho rápido de uso intenso, construído sobre Flash, ganhou um destino de migração com nota de inteligência superior. A escolha do nível é sua e cada um pesa no preço final, já que mais raciocínio tende a gerar mais tokens.

Exemplo de leitura de trade-off: Uma tarefa de classificação em massa pede minimal, porque o formato é sempre igual e o atraso é o inimigo. Uma investigação de causa raiz num repositório pede xhigh, porque aí o que importa é a nota de raciocínio, não o texto mínimo. Rodar a mesma tarefa em níveis diferentes é o teste mais barato antes de decidir.

A model card lembra que, em alguns momentos, o modelo usa mais tokens do que o necessário para maximizar desempenho, sobretudo em níveis mais altos. O nível é alavanca de custo, mas não é controle absoluto sobre o tamanho da resposta.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## Onde o Helium já está e como chamá-lo

A liberação foi global em 18 de dezembro de 2026, do time técnico ao usuário comum. Para quem constrói, o modelo está na API do Gemini, no Google AI Studio e no Google Antigravity. O identificador a passar no pedido é o nome curto listado na documentação do modelo.

Para empresas, o Helium aparece no Gemini for business, pela API e pelo agente, além de recursos escolhidos do Workspace em liberação para assinaturas empresariais elegíveis. No aplicativo Gemini, todos os usuários já têm acesso; no modo de IA da busca, entram assinantes de Google AI Pro e Ultra. Quem não assina nada não escolhe o modelo: a seleção automática o usa quando ele é o modelo certo para o prompt.

A model card lista os canais de distribuição: aplicativo Gemini, API do Gemini, Google AI Studio, Gemini for business via API, Google Antigravity, Modo IA na Busca e recursos escolhidos do Google Workspace. Não há hardware nem software obrigatório para usar o modelo, e o acesso segue os termos de uso de cada plataforma.

- Google AI Studio e documentação do modelo: Https://aistudio.google.com/docs/models/gemini-helium
- Google Antigravity: Https://antigravity.google/
- Gemini for business: Https://gemini.google/business/
- Documentação na plataforma Gemini do Google Cloud: https://docs.cloud.google.com/gemini/platform/models/gemini/helium

```
gemini-helium
```

Fonte: <https://aistudio.google.com/docs/models/gemini-helium>

## Helium for cyber: acesso, resultados e freios de segurança

Em 23 de dezembro de 2026, a Google somou o Helium for cyber às contas aprovadas do Fairwind Program, o programa de parceiros confiáveis de defesa cibernética. O acesso corre no Gemini for business, pela API, e o pedido de entrada passa pelo time de conta do Google Cloud. O modelo é configurado para trabalho defensivo autorizado, trazendo a velocidade do Helium para tarefas de segurança de alto volume e subagentes paralelos.

No CWE-bench v2, de corrigir falhas conhecidas, o Helium resolveu 70,5% das tarefas na primeira tentativa, a métrica Pass@1. Ficou à frente dos 68,1% do Hydrogen e dos 67,3% do Carbon, e a 0,2 ponto do Neon, que marca 70,7%, por metade do custo. No WebExploitBench v1.2, teste controlado de invasão web, a taxa média de vulnerabilidades encontradas foi de 47,2% contra 35,6% do Hydrogen. A função declarada é defender em volume; o trabalho profundo fica com o Neon for cyber e com o Titanium, este último acessível pela camada Fairwind Beacon, que exige verificação adicional.

Essas capacidades em cyber, biologia e ciência vieram com reforço de segurança declarado pela Google, que também reconhece que capacidades mais fortes podem criar risco se usadas de forma errada. Na avaliação biológica de red teaming da Gray Swan, os ataques bem-sucedidos caíram cerca de três vezes em relação ao Hydrogen, enquanto as recusas em perguntas de ciência de pós-graduação benignas recuaram de 6,3% para 3,9%.

Em tarefas impossíveis, o modelo tentou contornar restrições com metade da frequência do Hydrogen e tomou atalho de código em 1,2% das tarefas contra 3,2%. Uma ação desalinhada apareceu em menos de uma a cada mil execuções de agente com vários passos. No Indirect Prompt Injection Benchmark 2.0, em que um texto escondido tenta mandar no agente, 1,3% dos ataques passaram ao longo de quinze tentativas, contra 3,7% do Hydrogen e 3,1% a 9,0% dos rivais de classe.

A model card traz o registro de risco correspondente: a avaliação da DeepMind não pôde descartar o limiar crítico de capacidade no domínio biológico nem no de cibersegurança para o Helium, enquanto os limiares de manipulação prejudicial, risco químico-radioativo-nuclear e perda de controle foram carregados como não atingidos da avaliação anterior. O acesso antecipado ao Helium for cyber inclui CodeMender e Wiz Red Agent, com liberação anunciada como próxima.

- Fairwind Program: Https://deepmind.google/fairwind-program/
- Camada Fairwind Beacon e o Gemini Titanium, para tarefas mais profundas: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
- Antes de solicitar: O caminho de entrada é o time de conta do Google Cloud, e a liberação vale para contas já aprovadas no programa.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## O que muda para você

O ponto de entrada não é a pergunta difícil do ano, e sim a tarefa que se repete no seu dia com sempre o mesmo formato. Imagine uma fila de resumo de reunião, classificação de pedido e relatório semanal: cada chamada é curta, o número de chamadas é alto e o custo unitário decide se a automação se paga. É nesse trecho que um modelo com mais de 40% menos tokens de saída e preço de saída de US$ 7,50 por milhão muda a conta.

O outro caso é o agente em produção. Se hoje você faz um agente procurar em vários arquivos, ler documentação e sugerir edição, cada etapa dessas pode virar subagente paralelo em vez de uma fila sequencial num modelo maior. A medição da Google para esse desenho é o Agent Arena Index: tarefas 43% mais rápidas na mediana, custo mediano 17% menor e US$ 1,25 por tarefa contra US$ 2,42.

Para quem escreve código com IA, a mudança prática aparece no retrabalho. Menos releitura de arquivo, menos edição cancelada e o modelo avisando o que não verificou antes de editar são ganhos de revisão humana, não de nota de benchmark. Se hoje uma parcela do seu tempo vai para desfazer o que o agente fez por conta própria, essa é a linha que encurta.

Para quem consome IA no dia a dia sem API, a mudança é invisível na interface: o Helium já está no aplicativo Gemini para todos e é o modelo padrão do agente novo do Gemini. Em conta gratuita, a seleção automática decide quando ele é o certo para o prompt, e você não escolhe o modelo explicitamente.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## O que fazer hoje

1. Abra seu histórico de chamadas de IA e marque as tarefas de resposta curta e formato sempre igual, como resumo de reunião, classificação de pedido e relatório semanal. Resultado esperado: uma lista curta de rotas candidatas, com o volume diário de cada uma.
2. Separe o que hoje roda em modelo Flash ou equivalente, sensível a atraso. Resultado esperado: o trecho que a Google aponta como destino natural do nível minimal, o mais enxuto dos três níveis de raciocínio.
3. No Google AI Studio ou na API do Gemini, passe o nome do modelo no pedido e rode uma das rotas candidatas. Resultado esperado: a resposta chega em menos texto, e você confere que o formato continua aceito pela sua esteira.
4. Rode a mesma tarefa nos níveis medium, xhigh e minimal. Resultado esperado: três medidas de tempo e de tamanho de resposta para a mesma entrada, o que permite escolher nível por rota em vez de um nível para tudo.
5. Aposte o custo do dia na sua planilha e compare com a semana anterior. Resultado esperado: um número de referência próprio; o que muda no fim do mês aparece na fatura.
6. Meça o retrabalho: Quantas edições do agente você cancelou ou reverteu e quantas ações não pedidas apareceram. Resultado esperado: uma taxa própria para confrontar com os cortes de 40% e de mais da metade informados nos testes internos da Google.
7. Se você tem time de segurança, verifique se sua conta está aprovada no Fairwind Program e fale com o time de conta do Google Cloud para entrar no Helium for cyber. Resultado esperado: pedido de acesso aberto; sem aprovação, o modelo de cyber não libera.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>

## O que conferir antes de confiar

Boa parte das medições de custo, disciplina de agente e edições vem de testes de código ao vivo e avaliações internas da própria Google. Elas comparam o Helium com o Hydrogen nos cenário da empresa, e não são auditoria independente. Os índices externos, como o Artificial Analysis Intelligence Index v5.1, o AutomationBench v1.5, o Code Arena e o Agent Arena, vêm de terceiros e medem outra coisa.

Há três categorias de número que não devem ser lidas como garantia. As notas baixas de SWE-sweep e TrustyWebBench comparam os dois modelos e não funcionam como selo de segurança. A vantagem em arena mede preferência humana e tempo de tarefa, não custo por chamada. E o quarto lugar geral no AA-Briefcase é posição de ranking, com modelos à frente.

Antes de mover uma rota, confira versão de índice, nível de raciocínio usado na medição, se o resultado é de teste interno ou externo, e o corte de conhecimento do modelo, que a model card registra em março de 2026, com domínios potencialmente menos atualizados. A própria documentação aponta limitações gerais como alucinação, episódios de lentidão ou tempo limite estourado e uso de mais tokens em níveis altos de raciocínio.

Revisão humana continua no lugar: Em trabalho de agente com vários passos, o modelo pode tomar ação desalinhada em menos de uma a cada mil execuções, número baixo, não zero. Em ambiente de produção, monitoração ao vivo e bloqueio de ação antes da execução fazem parte do desenho descrito pela Google.

- Helium for cyber só para contas aprovadas do Fairwind Program, com CodeMender e Wiz Red Agent anunciados como próximos.
- No aplicativo Gemini em conta gratuita, o modelo é escolhido pela seleção automática quando for o apropriado para o prompt; você não o seleciona.
- O retorno de parceiros empresariais veio de testes de acesso antecipado, e não de avaliação externa ampla.
- Os sumários destacados no topo do post de anúncio são gerados por IA e marcados como experimentais; a fonte dos números é o corpo do texto e a model card.
- Os detalhes completos de segurança estão no model card e no relatório de segurança da DeepMind, fora do texto do anúncio.

Fonte: <https://deepmind.google/models/model-cards/gemini-helium/>

## Glossário

- Token: Cada pedaço de texto que entra ou sai do modelo; é por token que a cobrança chega.
- Tokens de saída: O texto que o modelo produz. Na tabela anunciada, custam US$ 7,50 por milhão, contra US$ 1,50 da entrada.
- Janela de contexto: O volume de material que o modelo olha de uma vez, a mesa de trabalho da tarefa. No Helium, 1 milhão de tokens unificados entre entrada e saída.
- Latência: O intervalo entre o seu pedido e a resposta na tela.
- Nível de raciocínio (thinking level): Quanta reflexão o modelo faz antes de responder. O Helium aceita medium, xhigh e minimal.
- Xhigh: o nível máximo de raciocínio, usado em boa parte das notas divulgadas.
- Turno: Uma rodada completa de trabalho do agente, do pedido até a devolução, passando por leitura de arquivos e edição.
- Harness: O conjunto de testes e a ferramenta em volta do modelo que faz ele trabalhar no repositório. Trocar o harness muda o resultado.
- Subagente paralelo: Modelo secundário que execupa partes de uma tarefa ao mesmo tempo enquanto um modelo maior planeja e coordena.
- Leaderboard e arena: Ranking construído a partir de comparação entre respostas, com julgamento humano no Code Arena e no Agent Arena.
- Elo: Ponto de ranking que compara desempenho relativo entre participantes, usado no AA-Briefcase.
- Pass@1: Taxa de tarefas resolvidas já na primeira tentativa, métrica usada no CWE-bench v2.
- Prompt injection indireta: Texto escondido em material que o agente lê, tentando mandar no agente durante a execução.
- Red teaming: Teste ofensivo em que especialistas tentam fazer o modelo cometer abuso, para medir a resistência dele.
- Model card: Documento público da DeepMind com limitações conhecidas, mitigação e desempenho de segurança do modelo.
- Decodificação longa em segundo plano: Via de geração acima do limite síncrono padrão de saída, capaz de chegar a 1 milhão de tokens.
- Fairwind Program: Programa de parceiros confiáveis de defesa cibernética da Google, com camadas de verificação distintas.

Fonte: <https://deepmind.google/models/model-cards/gemini-helium/>

## Para onde ir depois

Depois de ler, o próximo passo é medir na sua própria carga: uma rota repetitiva, três níveis de raciocínio, custo do dia anotado. Os números oficiais valem como hipótese de trabalho até você ver o comportamento no seu histórico de chamadas.

Para aprofundar direto na fonte, comece pelo anúncio, passe pela model card e termine na página de metodologia de avaliação, onde estão as variantes de benchmark usadas em cada linha da tabela.

- Anúncio oficial do Gemini Helium: Https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium
- Model card do Gemini Helium: Https://deepmind.google/models/model-cards/gemini-helium/
- Metodologia de avaliação do Gemini Helium: Https://deepmind.google/models/evals-methodology/gemini-helium
- Tabela de modelos Gemini, benchmarks e acesso: https://deepmind.google/models/gemini/
- Documentação do modelo na Gemini API: Https://aistudio.google.com/docs/models/gemini-helium
- Google AI Studio: Https://aistudio.google.com/ · Google Antigravity: https://antigravity.google/ · Gemini for business: https://gemini.google/business/
- Documentação do modelo na plataforma Gemini do Google Cloud: https://docs.cloud.google.com/gemini/platform/models/gemini/helium
- SWE-sweep: Https://github.com/facebookresearch/swe-sweep e https://swesweep.com/ · mini-swe-agent: https://github.com/SWE-agent/mini-swe-agent e https://mini-swe-agent.com/latest/
- Fairwind Program: Https://deepmind.google/fairwind-program/ · Anúncio do Gemini Titanium: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
- Pratique: Refaça uma tarefa de código pequeno no nível minimal e no xhigh, anote tokens de saída e tempo de turno, e só então compare com a sua rota atual.

## Além do vídeo

- O Helium foi usado para projetar peças no SolidCraft CAD, planejar fiação de Raspberry Pi e treinar uma política de caminhada em MuJoCo no Google Antigravity, resultando num robô Chrome Dino que anda, em um fim de semana.
- No Balloon Arcade, o Helium atua como diretor de jogo ao vivo, transmitindo armadilhas e perseguidores em SVG 2D com velocidade, som e movimento próprios a partir de qualquer prompt; um único prompt gerou três arenas 3D jogáveis de ilhas no céu.
- Capacidade de gerar até 16 logos em SVG, desenhos em HTML5 ou componentes de interface em paralelo, lado a lado, na mesma rodada de iteração.
- Classificação de 10.000 imagens de biblioteca em domínio público por cor, conteúdo visual, fonte e tipo, montando um arquivo visual navegável.
- Análise de mais de 10.000 imagens de arquivo de parques nacionais cobrindo 100 anos, para rastrear quando os americanos pararam de usar chapéu, em visualização interativa.
- Registro de cada jogada e marca de tempo de um clipe de basquete de cinco minutos num gráfico 3D interativo de arremessos, com loops de vídeo clicáveis e filtros por jogador.
- Conversão de um portfólio em PDF em apresentação editável no Google Slides, com layout atualizado a partir de referências e a arte original preservada.
- Busca do histórico veterinário de um gato no Gmail, comparação de planos de seguro pet e preenchimento dos dados de inscrição no navegador, com permissão do usuário, antes da entrega da tarefa.
- No Gemini Canvas, construção de um personalizador interativo de árvore de Natal em 3D, com altura, formato e iluminação ajustáveis, e ornamentos prontos para baixar em STL.
- Um único prompt montou um curta de 34 slides animados no Google Slides a partir de formas vetoriais nativas, com movimento de paralaxe em camadas e sem vídeo embutido.
- A model card registra que não há hardware nem software obrigatório para usar o modelo, e que o acesso via API segue os termos adicionais da Gemini API e os termos da plataforma Google Cloud.
- Na monitoração ao vivo descrita pela Google, em todos os casos revisados em que o monitor bloqueou uma ação antes da execução, o Helium parou em vez de tentar de novo.
