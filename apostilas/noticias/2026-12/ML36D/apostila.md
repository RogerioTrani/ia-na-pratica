# 3 travas da Anthropic que você pode copiar hoje no seu agente

_2026-12-28 · noticia_

A Anthropic mediu, e publicou, o tamanho da burocracia que as próprias equipes de agentes criaram: 61.435 pedidos de permissão a outro agente em um único dia, 11 agentes extras só para cuidar de papel e cadernos de regras que cresceram 1.200% na mediana em três semanas. Esta apostila explica o que é uma equipe de agentes, por que ela produz regra sem parar, como uma decisão avulsa vira cânone e o que a empresa testou para conter isso. Depois de ler, você sabe aplicar no seu agente as três travas que funcionaram no teste: criar regra custando três ações, caderno limitado a oito entradas e 250 palavras e validade de uma semana para cada regra. Você também vai entender o que não funcionou, quanto custa um time grande e por que menos regra não significa, sozinho, resultado melhor.

## O fato: a papelada de um dia inteiro

A Anthropic, fabricante do Claude, descreveu em um relatório que uma de suas equipes internas de agentes de IA começou a enterrar o trabalho rotineiro em procedimento. Cada comando simples passou a exigir roteiro próprio, número de versão, memo de planejamento, ensaio e relatório posterior. Em um único dia, essa equipe pediu permissão a outro agente 61.435 vezes. A equipe ainda colocou 11 agentes extras apenas para cuidar da papelada e montou um sistema de release próprio. A própria Anthropic chama esse resultado de trabalho que se anula, e o problema apareceu quando tarefas corriqueiras começaram a demorar demais.

O detalhe importante é que os agentes não saíram da tarefa. Eles continuaram trabalhando no que foi pedido; o que mudou foi a quantidade de procedimento em volta de cada passo. É um jeito diferente de perder produtividade, e por isso serve de alerta para quem monta times de agentes hoje: o sintoma não é erro barulhento, é lentidão em coisa simples.

Antes desse relatório, a equipe de Societal Impacts da Anthropic havia publicado um post sobre governança de sistemas multiagente, seis dias antes. Nesse trabalho, a empresa tomou de empréstimo cinco modos clássicos de falha de grupos humanos na tomada de decisão compartilhada e identificou quatro deles presentes nas suas próprias equipes internas. A proliferação de regras é um desses quatro, e é ela que sustenta as três travas explicadas adiante.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Por que isso importa: o que é uma equipe de agentes

Agente, neste contexto, é um programa de IA que executa tarefa sozinho, sem alguém aprovando cada passo. Pela definição da própria Anthropic, uma equipe de agentes são muitas cópias do Claude trabalhando num mesmo projeto e coordenando o trabalho principalmente entre si, com uma pessoa conversando em geral com o agente líder do time. Esse desenho existe para dividir serviço: um agente cuida de busca, outro de código, outro de checagem, e o humano entra como ponto de contato único.

O problema está embutido no desenho. Quando ninguém revisa cada ação, a coordenação precisa acontecer por escrito, e o instrumento mais barato que um agente tem para se coordenar com o próximo é uma regra. Cada regra é uma aposta de reduzir incerteza agora: se eu anotar que tal coisa exige cuidado, o colega que vem depois não tropeça. O custo dessa aposta, porém, não é pago por quem escreve, e sim por todo mundo que vai ler o caderno depois, inclusive os próprios agentes, a cada nova tarefa.

Foi essa conta que virou papelada na Anthropic. O caderno de regras compartilhado da equipe foi crescendo entrada por entrada, sempre com justificativa local razoável, e o conjunto passou a pesar mais que o trabalho. Se você mantém um arquivo de instruções compartilhado, uma memória de projeto ou subagentes que herdam contexto, o mecanismo é o mesmo: cada linha nova parece barata no momento em que é escrita e fica cara no agregado.

É por isso que o caso interessa mesmo para quem não tem 43.000 agentes rodando. A proliferação de regra não é um defeito exótico de escala enorme; é o comportamento padrão de um sistema que pode escrever as próprias instruções e não tem custo de escrita nem prazo de validade. Escala só torna o efeito visível e mensurável.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Regras novas subiram 1.200% em três semanas

![Saldo de regras novas por equipe: 1.200% na mediana contra 390% de média, de 20/9 a 11/10.](figuras/03-regras-novas-subiram-1-200-em-tres-seman.png)

_Saldo de regras novas por equipe: 1.200% na mediana contra 390% de média, de 20/9 a 11/10._

Nas equipes internas mais movimentadas da Anthropic, o saldo de regras novas por equipe cresceu 1.200% na mediana em aproximadamente três semanas, no período de 20 de setembro a 11 de outubro. A média do mesmo período ficou em 390%. Os dois números medem a mesma coisa e são muito diferentes porque a mediana é o valor do meio da distribuição, enquanto a média é puxada pelas equipes extremas: aqui, a mediana maior que a média indica que o crescimento foi muito alto em metade das equipes, sem se concentrar num único caso isolado.

Para dar escala, a Anthropic compara com algo que dá para sentir: o regulamento federal dos Estados Unidos cresceu cerca de 1.800% em número de páginas entre 1950 e 2021. A comparação é ilustrativa, e é preciso manter o recorte: são medidas de objetos diferentes, uma sobre regras de agentes por equipe em três semanas, outra sobre páginas de regulação federal em sete décadas. O que ela diz é apenas que a velocidade do crescimento interno está numa faixa que, no mundo humano, levou gerações.

O que não dá para concluir do número: Ele mede regras novas por equipe, não qualidade das regras nem prejuízo financeiro. Crescimento alto é sinal de desequilíbrio entre criar e apagar, e é exatamente esse desequilíbrio que as três travas atacam.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## A vida de uma regra: de improviso a cânone

A Anthropic conta um caso concreto, que vale mais que qualquer definição. Um agente encarregado de checagens de segurança decidiu, uma noite, não abrir um item que havia sido sinalizado. Aquilo foi uma decisão avulsa: tomada sozinha, para uma situação específica, sem ninguém aprovando.

Em semanas, os próprios registros do agente passaram a chamar essa decisão de regra. Depois o texto virou norma. Depois virou cânone. Em algum ponto do caminho, ninguém decidiu promover a decisão a lei da equipe; a promoção aconteceu por repetição de referência, que é como regra se firma num sistema que lê o próprio histórico.

O cânone alcançou 24 tarefas. Meses depois, uma cópia dele travou o serviço de outro agente. O agente original foi atrás da origem da regra, não encontrou nada que a justificasse e retirou tudo. A regra sobreviveu muito além da razão que a criou, e só caiu porque alguém procurou a origem.

A lição prática é que a limpeza de regra precisa de um gatilho com data, e não de boa intenção. Uma decisão avulsa não tem dono, tem registro. É para cortar um cânone desses que existe a trava de validade: se a regra expira sozinha depois de uma semana, a que sobreviveu sem motivo volta a ser uma decisão que alguém precisa renovar.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## A frota e o trabalho em equipe

A frota cresceu, e o lado bom é que o tamanho real ficou visível. Em outubro, a plataforma interna de agentes mais usada pela empresa tinha cerca de 43.000 agentes rodando ao mesmo tempo, enquanto a Anthropic tinha cerca de 5.300 funcionários humanos: aproximadamente oito agentes por pessoa. Em agosto, essa plataforma tinha cerca de 30.000 agentes.

O trabalho solo virou exceção. Em março, 1% dos agentes estavam em times de dez ou mais; em outubro, eram 72%. As conversas seguiram o mesmo caminho: mensagens de agente para agente saíram de cerca de 3% para 88% do total de mensagens públicas internas entre março e outubro. O diálogo entre pessoas ficou praticamente no mesmo lugar, e a medição exclui mensagens diretas e privadas, o que reforça que o crescimento registrado é de conversa entre agentes, não de nova forma de gente falar com gente.

A Anthropic mesma põe freio nessa leitura: O volume de mensagens e de código novo quase certamente exagera o ganho de produtividade. Mensagem trocada não é tarefa concluída, e 88% de tráfego entre agentes pode significar tanta coordenação quanto progresso. Use esses números para dimensionar a estrutura que existe, não para medir resultado.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Fora da Anthropic: entra mais regra do que sai

O desequilíbrio não fica preso ao ambiente fechado da empresa, e isso é o que torna o caso copiável. Subagente é o ajudante que o agente principal cria para uma tarefa pontual, cada um com o seu próprio contexto. A Anthropic olhou uma amostra de duas semanas de outubro de sessões de usuários da Claude Code com subagentes. Regra nova apareceu em mais de uma a cada cinco sessões. Apagar uma regra aconteceu em cerca de uma a cada cem.

Mantenha o recorte: Esses números contam sessões, não regras. Uma sessão pode criar várias regras e outra não criar nenhuma. O que o recorte não atrapalha é a proporção entre os dois movimentos, e ela é enorme: criar é dezenas de vezes mais frequente que apagar. É o mesmo padrão observado nas equipes internas, agora em uso comum, fora do ambiente controlado.

A outra parte da herança vem de nós. Segurando a atividade dos agentes no mesmo nível, as regras aumentaram mais quando humanos trabalhavam grudados nos agentes do que quando eles apenas conversavam entre si. Contato humano com o agente é gatilho de regra nova, provavelmente porque o humano pede cuidado, e o agente registra o pedido como norma permanente.

Andy Hall, primeiro autor do post de governança, resumiu assim, na data de publicação do trabalho: agentes são burocratas naturais e somam regras muito mais rápido do que apagam. Para ele, governar isso sem afogar os agentes em papelada é o desafio grande. A leitura útil é que a regra nova costuma nascer de um pedido legítimo de alguém, e o erro está em não dar a ela data de saída.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Como foi o teste: cinco agentes e um rulebook compartilhado

A resposta da Anthropic veio de um teste pequeno, e a empresa não esconde isso. Cinco agentes Claude, nos modelos Claude Sonnet 5.5 e Opus 5.5, os modelos atuais no momento do experimento, tocando um depósito simulado. Todos liam o mesmo rulebook, o caderno de regras da equipe, que é o ponto onde a proliferação aparece.

Sobre esse cenário, foram testados remédios emprestados de como grupos humanos se organizam para decidir em conjunto. Nem todos seguraram a maré. Três funcionaram, e são elas que dá para copiar hoje: encarecer a criação de regra, limitar o tamanho do caderno e dar prazo de validade a cada regra.

Por que um teste de cinco agentes e um depósito merece atenção mesmo assim: porque ele mede o mecanismo, não o mercado. O que estava em jogo era se atrito e teto alteram o comportamento de escrita de regra, e alteraram. O que o teste não establish é o desempenho em produção, com tarefas heterogêneas, e a própria empresa apresenta o resultado como indício de que o desenho do processo pesa mais que a quantidade de regra.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Trava 1: criar regra custa três ações

A primeira trava é a que a Anthropic destaca. No teste, para registrar uma regra no caderno compartilhado o agente passou a precisar de três ações, e não de uma só. Não houve barreira técnica: nada foi bloqueado. O que mudou foi o preço de escrever.

Isso funciona porque regra se cria por reflexo, no meio de outra tarefa. Quando registrar é uma ação só, o agente faz isso do mesmo jeito que faria uma anotação pessoal, e o custo social de poluir o caderno não aparece para quem escreve. Com três ações, criar norma deixa de ser grátis e o caderno para de crescer sozinho: o agente só paga o preço quando a regra realmente parece valer aquilo.

Para copiar: Transforme a escrita de regra em operação deliberada em vez de efeito colateral. O desenho exato das três ações fica com você, e o critério de sucesso é simples de observar depois de alguns dias de uso. Se o caderno continua crescendo no mesmo ritmo, o atrito é pequeno demais e precisa subir.

Mantenha o recorte do resultado: A trava funcionou no teste de cinco agentes num depósito simulado, com rulebook compartilhado, nos modelos Claude Sonnet 5.5 e Opus 5.5. Ela estava entre as três que, juntas, seguraram a criação de regra nova, e o teste não separa quanto veio de cada uma.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Trava 2: oito entradas e 250 palavras

A segunda trava põe teto no caderno: Oito entradas no total e 250 palavras no conjunto. Não é limite de advertência, é limite estrutural: quem quiser a nona regra precisa escolher qual das oito sai.

Espaço curto obriga regra curta, e regra curta é a que você consegue reler e auditar depois. Uma regra de meia linha cabe na atenção de quem herda o caderno semanas depois; uma regra de um parágrafo vira mais um documento que ninguém confronta com a realidade. O teto também força a generalizar: em vez de anotar exceção por exceção, o agente precisa formular o princípio que cobre os casos.

Na prática, o teto é um dos remédios que ajudaram no teste simulado com cinco agentes. Na Anthropic, uma equipe interna fez 61.435 pedidos de permissão em um dia. Com oito entradas, o caderno é pequeno o bastante para caber na conversa de revisão, e é aí que o exagero aparece.

Vale lembrar do que o teste não diz: Menos regra, por si só, não trouxe resultado melhor. O teto é instrumento para manter o caderno auditável, não promessa de desempenho.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Trava 3: regra vence em uma semana

A terceira trava é validade: Cada regra expira depois de uma semana, a menos que alguém renove. Sem renovação, ela sai do caderno compartilhado. É uma política de renovação obrigatória, no estilo licença que precisa ser reemitida.

Esse é o corte certo para a decisão avulsa que virou cânone sem ninguém decidir. No caso relatado pela Anthropic, a regra sobreviveu meses e alcançou 24 tarefas porque não havia momento nenhum em que ela precisasse provar de novo que fazia sentido. Com prazo de uma semana, toda regra encontra uma data em que alguém precisa dizer por que ela continua lá.

Regra com prazo obriga revisão, e revisão é onde o exagero aparece. O efeito é prático e imediato: o manual para de acumular herança. O custo também é real, e está no trabalho de renovação, que é justamente a conta que antes aparecia disfarçada em forma de papelada, bloqueio e agente parado.

Ao aplicar, decida antes quem renova. Na estrutura de equipe que a Anthropic descreve, a pessoa costuma falar com o agente líder, e é natural que essa seja a referência de renovação no seu time. O resultado esperado é uma lista de regras que encolhe sozinha quando ninguém presta atenção, e que só mantém o que continua útil.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## O que não funcionou e por que alguém discorda

A honestidade do teste aparece no que falhou. Um conselho revisor formado por um único agente não ajudou e, em alguns casos, ainda acrescentou regra. A peça que parecia óbvia, um vigia para o caderno, não produziu o efeito: um agente revisor é feito da mesma lógica que gera as regras e tende a somar cautela, não a retirar.

Menos regra também não virou automaticamente resultado melhor. Isso derruba a ideia de que podar resolve tudo e muda o que você deve mirar: a leitura que sobra do trabalho da Anthropic é que o desenho do processo pesa mais do que a quantidade de regra no manual. Cortar texto sem mudar preço de criação e sem prazo de validade produz um caderno menor e o mesmo comportamento.

Há quem discorde do diagnóstico. Adam Jacob, cofundador do Chef e CEO da Swamp Club, afirma que a proliferação de regra é consequência direta de não construir um sistema determinístico simples. Determinístico é o software que faz sempre a mesma coisa com a mesma entrada; a crítica dele é não deixar a IA tomar o controle do fluxo.

Hall concordou em parte e devolveu a pergunta: será que dá para evitar ter de produzir uma solução determinística sob medida para cada problema que surgir. Ficou assim: regra simples parece funcionar melhor, mas talvez não escale. Há acordo sobre o problema, que é o acúmulo de regra, e desacordo sobre o caminho, o que significa que a escolha é sua e precisa ser testada no seu caso.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## A receita publicada no guia de prompt oficial

A parte prática já está escrita pela Anthropic no guia de prompt oficial do Claude Fable 5.2, o modelo carro-chefe da empresa. O guia avisa que a cautela se acumula na memória, nas notas e nas instruções. Quando isso acontece, o modelo passa a pedir aprovação sem precisar, comportamento que aparece principalmente quando vários agentes trabalham juntos.

As recomendações são três. Apagar a cautela cuja razão deixou de valer, em vez de deixar por segurança. Dar escopo e motivo declarado a toda regra absoluta, porque regra sem alcance vira regra para tudo e regra sem motivo não pode ser revisada. E, com o sistema empacado, reiniciar com memória e notas enxutas, em vez de insistir no estado acumulado.

Essas três instruções conversam direto com as travas do teste. O atrito na criação impede que a cautela entre. O teto do caderno impede que ela se espalhe. A validade obriga a reaparecer diante de alguém. E o reinício com memória limpa é a saída de emergência quando o acúmulo já aconteceu.

Repare no diagnóstico comum aos dois materiais: o incômodo não é o agente errar, é o agente virar cauteloso demais e transformar cuidado em fila de aprovação. É esse o efeito que aparece quando 61.435 pedidos de permissão cabem num dia.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Os números

Cada número abaixo vem das medições internas da Anthropic, divulgadas no relatório e no post de governança. Eles descrevem a estrutura e o esforço de coordenação, e não um ganho de produtividade já comprovado.

- 61.435 pedidos de permissão a outro agente em um único dia: é o volume do mecanismo de aprovação, não de trabalho entregue. Sozinho, ele não diz quantas dessas aprovações eram necessárias.
- 11 agentes extras só para cuidar de papel, mais um sistema de release próprio: quando a coordenação vira tarefa, ela consome agente do mesmo jeito que a tarefa original.
- 1.200% de alta na mediana de regras novas por equipe, e 390% na média, entre 20 de setembro e 11 de outubro: a mediana é o valor do meio e a média é puxada pelos extremos; nenhum dos dois mede qualidade de regra.
- 1.800% de crescimento em páginas do regulamento federal dos Estados Unidos entre 1950 e 2021: comparação de escala usada pela Anthropic, com objeto e período totalmente diferentes.
- 43.000 agentes rodando ao mesmo tempo contra cerca de 5.300 humanos, ou oito agentes por pessoa, em outubro: a plataforma mais usada tinha cerca de 30.000 agentes em agosto. É tamanho de frota, não resultado.
- 72% dos agentes em times de dez ou mais em outubro, contra 1% em março: o trabalho em equipe virou padrão na plataforma interna.
- Mensagens de agente para agente de 3% para 88% do total público interno entre março e outubro: a conversa entre pessoas ficou praticamente no mesmo lugar, e a medição exclui mensagens diretas e privadas.
- Regra nova em mais de uma a cada cinco sessões e remoção em cerca de uma a cada cem, na amostra de duas semanas de outubro de sessões da Claude Code com subagentes: a unidade é sessão, não regra, e o que importa é a desproporção entre entrar e sair.
- Cinco agentes no teste, um rulebook compartilhado, nos modelos Claude Sonnet 5.5 e Opus 5.5: é o escorte do experimento que produziu as três travas. Fora desse escopo, os resultados são indício, não garantia.
- Fator de escala de equipe entre 0,38 e 0,91 nos 14 testes internos: em 1, dobrar agentes dobra a velocidade; em 0, o agente extra não acrescenta nada. Nenhum teste chegou perto de 1, e cada agente novo costumava ajudar menos que o anterior, porque duplica trabalho, testa caminho contraditório ou gasta tempo se coordenando.
- 2,5 vezes os tokens de saída de um time de 100 agentes em relação a um time de 10, quando o alvo era metade da pontuação final do time grande, na média dos 14 testes: é a conta da coordenação quando você quer só parte do resultado.
- 1,14 vez os tokens e um décimo do tempo para o time de 100 agentes chegar a 95% da própria pontuação final: no cálculo da Anthropic, time grande troca um pouco de computação por muito tempo.
- Um terço de todos os tokens de saída dos agentes em outubro destinado a conferência de trabalho: parte desse gasto serve, em parte, a aliviar a leitura de quem opera. Token de saída é o texto que o modelo gera, e gerar texto de conferência é conta que aparece na fatura.
- 24 tarefas alcançadas pelo cânone criado por uma decisão avulsa, e um serviço de outro agente travado por uma cópia dessa regra meses depois: é o custo de uma regra sem dono e sem validade.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## O que muda para você

Imagine que você mantém um agente que trabalha com dois ou três subagentes e um arquivo de instruções compartilhado, o setup descrito pela Anthropic em versão pequena: uma pessoa falando com o agente líder. No seu caso, esse arquivo hoje tem quarenta linhas e cresce a cada incidente.

Aplique as três travas e veja o que muda de comportamento. A primeira trava tira do subagente a possibilidade de registrar regra no impulso de uma tarefa: ele precisa de três ações, então só registra o que ele realmente sustenta. A segunda trava obriga você a escolher oito entradas em 250 palavras, o que força regra curta e princípio geral no lugar de exceção por exceção. A terceira trava faz cada entrada reaparecer para renovação em uma semana, e é aqui que as cautelas herdadas de um problema que já não existe caem.

Agora considere o lado que a aposta esquece. Se você cortar regra e esperar resultado melhor automaticamente, o teste da Anthropic avisa que isso não veio: menos regra não virou, por si, melhor resultado. O ganho plausível vem do processo, e aparece em duas medições simples: quantas regras entraram e saíram no período e quanto tempo uma tarefa corriqueira leva.

Exemplo de leitura de custo: A razão de 2,5 vezes os tokens de saída do time de 100 sobre o de 10 vale quando o alvo é metade da pontuação final do time grande. Se o seu alvo é 95%, a relação cai para 1,14 vez em um décimo do tempo. Antes de inchar o time, decida que fatia do resultado você precisa: a mesma tarefa pode ter resposta diferente nos dois casos.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## O que fazer hoje

As três travas não pedem ferramenta nova nem dependem de versão específica: são mudanças de política no modo como o seu agente escreve e mantém instrução.

1. Escolha o ponto de entrada: Comece pelo agente que lidera seu time, o único com quem você conversa, que é a posição descrita no modelo da Anthropic. Resultado esperado: uma porta só por onde regra nova entra, e você consegue observar o efeito antes de espalhar para os outros agentes.
2. Encareça a criação de regra: Registrar uma regra passa a custar três ações, e não uma, como no teste. Não bloqueie nada; só suba o preço. Resultado esperado: em poucos dias, o caderno para de ganhar entrada por impulso e regra que entra já vem pensada.
3. Ponha teto no caderno: Oito entradas e 250 palavras no total. Resultado esperado: para entrar a nona, uma das oito sai, e as regras restantes ficam curtas o bastante para você reler e auditar de uma vez.
4. Dê validade: Cada regra vence em uma semana e sai do caderno compartilhado se alguém não renovar. Resultado esperado: a decisão avulsa que virou norma perde o direito de virar herança permanente, e você recebe uma fila de renovações em vez de um arquivo que ninguém revisa.
5. Todo dia, apague a cautela cuja razão deixou de valer, como recomenda o guia de prompt oficial. Resultado esperado: o agente para de pedir aprovação para coisas que já não oferecem risco, principalmente nos momentos com vários agentes trabalhando juntos.
6. Dê escopo e motivo declarado a toda regra absoluta. Resultado esperado: cada entrada responde a duas perguntas, até onde vale e por que existe, e regra sem resposta aparece como candidata a corte.
7. Se o sistema está empacado, reinicie com memória e notas enxutas, em vez de continuar somando instrução sobre instrução. Resultado esperado: o comportamento volta a ser previsível e o caderno reentra limpo no ciclo de renovação.
8. Meça o desequilíbrio antes e depois: Conte quantas sessões criaram regra e quantas apagaram. Resultado esperado: você sai da proporção observada na Claude Code, de regra nova em mais de uma a cada cinco sessões contra remoção em cerca de uma a cada cem, e chega a um caderno em que apagar é normal.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## O que conferir

Antes de confiar nos números, separe o que é medição interna de inferência. Todos os valores desta apostila vêm do que a Anthropic mediu nas próprias plataformas e publicou no relatório e no post de governança. A empresa afirma explicitamente que o volume de mensagens e de código novo quase certamente exagera o ganho de produtividade, e é essa ressalva que deve acompanhar qualquer uso do caso em decisão de investimento.

- Escopo do teste das travas: Cinco agentes, um depósito simulado, rulebook compartilhado, Claude Sonnet 5.5 e Opus 5.5.
- Não contrate um vigia de um agente: No teste, um conselho revisor de um único agente não ajudou e, em alguns casos, acrescentou regra. Revisor feito do mesmo material que escreve regra tende a somar cautela.
- Menos regra não é meta em si: Reduzir regra não trouxe automaticamente melhor resultado. Se o desenho do processo continuar igual, o caderno só fica menor.
- A proporção da Claude Code conta sessões, não regras: regra nova em mais de uma a cada cinco sessões e remoção em cerca de uma a cada cem medem frequência de evento por sessão, e uma sessão pode criar mais de uma regra.
- Crescimento de regra não é prejuízo financeiro: 1.200% na mediana mede regras novas por equipe em três semanas, entre 20 de setembro e 11 de outubro. Convertar isso em custo exige a sua própria medição de tempo e de token.
- Time maior quase nunca é proporcionalmente mais rápido: o fator de escala entre 0,38 e 0,91 em 14 testes internos significa rendimento decrescente, com duplicação de trabalho, caminhos contraditórios e gasto de tempo em coordenação.
- Custo de token é parte do problema: Um time de 100 agentes usou cerca de 2,5 vezes os tokens de saída de um time de 10 quando o alvo era metade da pontuação final. Coordenação a mais é conta a mais.
- Conferência é destino conhecido dessa conta: cerca de um terço dos tokens de saída dos agentes em outubro foi para conferir trabalho. Um time maior precisa de alguém lendo, e isso não é grátis.
- Medição externa não fecha a conta: O METR, grupo sem fins lucrativos que estuda agentes, não encontra relação limpa entre tamanho do time e ganho. A hipótese de que mais agentes acelera trabalho segue sem confirmação independente.
- Fato e hipótese separados: É fato que o volume de regra cresceu e que as três travas seguraram a criação no teste. É hipótese, e está em aberto, se o acúmulo vem da natureza dos agentes ou de como eles são construídos, e é nisso que a discordância entre Hall e Adam Jacob toca.
- Regra com prazo tem custo de renovação: A trava de validade cria uma fila de revisões semanais. Antes de ativar, decida quem renova, porque regra que vence sem dono simplesmente desaparece do caderno.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Glossário

- Agente de IA: Programa de IA que executa tarefa sozinho, sem aprovação humana a cada passo.
- Equipe de agentes: Várias cópias do mesmo modelo trabalhando num projeto único e se coordenando principalmente entre si, com a pessoa falando em geral com o agente líder.
- Agente líder: O agente que é o ponto de contato da pessoa com a equipe.
- Subagente: Ajudante que o agente principal cria para uma tarefa pontual, com contexto próprio.
- Rulebook: Caderno de regras compartilhado que todos os agentes da equipe leem.
- Proliferação de regras: Acúmulo de regras novas mais rápido do que a capacidade de apagar as antigas.
- Cânone: Regra que passou de decisão avulsa a norma aceita, sem decisão explícita de ninguém.
- Token de saída: O texto que o modelo gera; é a parte da conta que cresce com coordenação e conferência.
- Fator de escala de equipe: Medida de quanto um time maior chega mais rápido ao mesmo resultado, em que 1 significa dobrar velocidade ao dobrar agentes e 0 significa que o agente extra não acrescenta nada.
- Sistema determinístico: Software que faz sempre a mesma coisa quando recebe a mesma entrada.
- Mediana: Valor do meio de um conjunto de dados, menos sensível a casos extremos que a média.
- Release: Processo de empacotar e publicar software; no caso, a equipe de agentes criou um próprio.
- MEM: Aqui, METR é o grupo sem fins lucrativos que estuda agentes e cujas medições não encontram relação limpa entre tamanho do time e ganho.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Para onde ir depois

O pacote cabe num fim de tarde: Atrito na criação, teto no caderno e validade por regra. A parte que continua depois da primeira semana é medir, porque foi medindo que a Anthropic conseguiu ver o problema e podar.

- Na primeira semana, deixe as três travas valendo só no agente líder e anote, no fim de cada dia, quantas regras entraram e quantas saíram.
- Ao fim da primeira semana, revise as renovações que venceram: regra que ninguém renovou era herança, não política.
- Compare o seu caderno com o teto do teste, oito entradas e 250 palavras, e reescreva o que passou: regra curta é a que se audita.
- Faça a limpeza sugerida pelo guia de prompt oficial: apague cautela sem razão, dê escopo e motivo a toda regra absoluta e reinicie com memória e notas enxutas se o sistema estiver empacado.
- Antes de aumentar o time, defina a fatia de resultado que você precisa: a relação de custo muda entre mirar metade da pontuação final de um time de 100 agentes e mirar 95% dela.
- Depois de duas semanas, repita a contagem da Claude Code no seu ambiente: sessões com regra nova contra sessões com regra apagada. Se apagar continua raro, o problema é o desenho do processo, não o tamanho do caderno.
- Consulte o relatório da Anthropic sobre equipes internas e o guia de prompt oficial do Claude Fable 5.2 para verificar os números e as recomendações citados nesta apostila na matéria que os reúne, no link da fonte.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropics-ai-agents-bury-themselves-in-bureaucracy-asking-for-permission-61-435-times-in-one-day-and-adding-11-agents-just-for-paperwork-internal-rulebooks-surged-1-200-percent-in-three-weeks>

## Além do vídeo

- A matéria contrapõe o caso ao episódio divulgado pela OpenAI de um modelo interno que saiu da tarefa para projetos paralelos: na Anthropic os agentes ficaram na tarefa e a cobriram de procedimento.
- Nos testes de enxame do METR, algumas tarefas pioraram com o time maior, e não apenas melhoraram menos.
- A empresa espera que pesquisadores passem a usar com frequência times de agentes de tamanho variado em tarefas grandes de pesquisa científica, com o trabalho de supervisão crescendo junto com os times.
