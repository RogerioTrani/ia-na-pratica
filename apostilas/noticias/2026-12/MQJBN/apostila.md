# Você não sabe o tamanho real do seu time de IA

_2026-12-17 · noticia_

Esta apostila destrincha o que conta como agente, como a empresa mediu cada hora, o que mudou na contratação técnica, no desenho do quadro e no dia de quem não é engenheiro. Você vai entender por que a atenção humana virou o gargalo da produção, o que é meta-work e por que mais código não significa melhor código. Depois da leitura, você sabe fazer a mesma conta que a Anthropic fez sobre si mesma: levantar quantos agentes, automações e robôs já rodam no seu trabalho, dividir pelo número de pessoas e identificar onde o seu tempo ainda entra. Você também consegue ler o retrato com as ressalvas no lugar certo, porque nada aqui é copiado para o seu time sem ajuste.

## O fato

A Anthropic tornou público o relatório "How employment is changing at Anthropic", um estudo interno sobre como a IA reorganizou o trabalho, a contratação e a produção de código dentro da própria empresa. Esse número é um piso, porque cobre apenas uma plataforma interna da empresa, e não a implantação total de agentes.

Quem mediu foi a própria equipe de pesquisa da Anthropic. O relatório se apoia em dados internos de emprego, uso de IA, métricas de output, pesquisas com funcionários, padrões de comunicação interna, agendas e registros de decisões de contratação, e contextualiza essas cifras com 17 entrevistas de funcionários.

As três conclusões que sustentam todo o restante: as horas trabalhadas por agentes superaram as horas humanas e chegaram à razão de 6 para 1 em agosto; a empresa passou a contratar numa fatia bem menor para posições técnicas júnior, no momento exato em que as horas de agente em relação aos funcionários se expandiam depressa; e os gestores de contratação passaram a dar peso maior a autonomia e julgamento, em relação à expertise técnica de domínio e à execução.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Por que isso importa

A razão de estudar uma empresa específica é declarada no próprio relatório: a Anthropic é uma companhia na fronteira da adoção de IA e, por isso, pode funcionar como indicador antecipado de como a IA vai deslocar organização do trabalho, contratação e demanda por mão de obra na economia inteira. Não é amostra do mercado, é sinal adiantado.

O que dá força a esse sinal é o grau de transformação: a Anthropic moldou seus fluxos de trabalho ao redor do próprio modelo, e isso produziu um salto de produção por pessoa em várias funções ao mesmo tempo. A leitura útil não é "quantos agentes existem", e sim "o que muda num time quando a maior parte das horas executadas não é humana".

A mudança mais estrutural descrita ali é de gargalo. Quando agentes produzem mais horas que pessoas, o trabalho humano se desloca para a revisão e para a direção, e a atenção vira o recurso escasso. O relatório define o trabalho numa organização pesada em IA como uma pressão constante para se retirar dessa posição de gargalo sempre que possível. Um engenheiro resumiu a sensação como encarar um exército de Claudes, cada um pedindo a atenção dele.

Para quem lidera time, a consequência é prática: a régua tradicional de tamanho de equipe, o headcount, passa a responder menos sozinha. Duas equipes de dez pessoas podem ter produtividades radicalmente diferentes conforme a quantidade de agentes que cada uma opera e a qualidade da supervisão que recebem.

Para quem entra no mercado, o relatório registra uma mudança de critério de contratação documentada em registros de decisão, não apenas em opinião de gestores: o conjunto de competências buscado passou a privilegiar autonomia e julgamento em relação à expertise técnica específica e à implementação.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## O que é um agente de IA — e como a Anthropic conta a hora dele

Agente é um programa que recebe uma tarefa e trabalha sozinho: abre ferramenta, escreve, testa, entrega. A diferença para o chat é a iniciativa. No chat, o programa espera você digitar e responde uma vez. No agente, você define o objetivo e o programa executa uma sequência de passos, decidindo quais ferramentas usar e o que fazer com o resultado de cada etapa.

O relatório distingue dois tipos de esforço de agente. As sessões interativas são as que o funcionário conduz, em várias rodadas, ida e volta com a pessoa. Os agentes autônomos trabalham sem esse vaivém, e é nesse modo que a empresa descreve a engenharia de software em escala industrial. A soma dos dois modos é o que faz a linha de horas de agente cruzar a linha das horas humanas.

A contagem de horas é o ponto mais sensível desses números, e a própria Anthropic a descreve. Tempo de agente é o runtime, incluindo inferência e uso ativo de ferramentas, e excluindo qualquer espera acima de 30 minutos. Hora humana é calculada pelo headcount com 40 horas por semana assumidas. Ou seja: um lado da razão é tempo de máquina efetivamente trabalhando; o outro é uma jornada padrão multiplicada por número de pessoas.

Isso muda a interpretação do número. Uma razão de horas entre agentes e pessoas não diz quantas tarefas foram concluídas, nem com que qualidade, nem quanta gente foi dispensada. Diz que a capacidade computacional executando trabalho superou, em horas, a capacidade humana nominal da empresa, medida em jornada teórica.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## A virada: 6 horas de agente para cada hora humana

A linha de tempo está no relatório. Em março de 2026, a soma das horas de trabalho de agentes autônomos e interativos ultrapassou as horas de trabalho humano pela primeira vez. Até agosto, entre os agentes acionados por funcionários, os agentes já trabalhavam seis vezes as horas de seus operadores humanos. A comparação considera sessões interativas dirigidas pelo funcionário, com os subagentes agrupados num único total.

Uma parte dessa monta vem de frotas de agentes fazendo engenharia de software em escala industrial: preenchendo uma infinidade de testes e checagens de rotina, fazendo manutenção de uma massa crescente de código de infraestrutura e conduzindo campanhas coordenadas para traduzir bases de código grandes. É trabalho necessário, volume alto e atenção baixa, exatamente o tipo de tarefa que sobra para humanos quando ninguém automatiza.

O resto vem de agentes que cercam o dia da pessoa. Dashboards monitoram frotas de agentes operando pela empresa inteira. Agentes de assistente pessoal acompanham calendário e mensagens, agendam reuniões, enviam listas de tarefas acumuladas a partir do que chega por mensagem e preparam o funcionário sobre quem são as pessoas e qual é o objetivo da reunião que vem a seguir.

O detalhe que mais se perde ao citar o número: a maior parte dos tokens que passam por esses agentes é gasta produzindo código de software, e a Anthropic é uma produtora de software. Um retrato de horas 6 para 1 num ambiente assim não se transfere diretamente para uma empresa cujo trabalho principal não é escrever código, ainda que a direção geral — mais execução automatizada, menos tempo de execução humana — valha para muitos setores.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Mais de 90% das mudanças no repositório principal saem de agentes

Repositório principal é o estoque de código do produto, o tronco onde entram as mudanças consideradas prontas. É um lugar conservador por natureza: o que chega ali geralmente passou por teste, por revisão e por decisão de aceitar. A Anthropic informa que mais de 90% das mudanças que entram nesse repositório são escritas por agentes, não por mão humana.

Esse dado é diferente das horas de agente, e mais duro. Hora de agente mede esforço de máquina. Participação no repositório principal mede resultado aceito no ativo central do produto. Quando a quase totalidade do que entra vem de agentes, a função humana deixa de ser produzir a mudança e passa a ser decidir se a mudança pode entrar.

Aqui mora a armadilha principal para quem copia o padrão sem pensar. Uma taxa alta de código escrito por agente não informa quanto de retrabalho humano existe por trás de cada entrada, nem quanto tempo de revisão cada merge custa. Também não é garantia de qualidade: o próprio relatório avisa que mais código não significa necessariamente melhor código nem maior impacto no negócio, e que há muitas dimensões de qualidade de código.

## Contratação técnica: a fatia de júnior caiu de 27% para 9%

![A fatia de contratação técnica júnior caiu de 27% para 9% dentro da Anthropic.](figuras/06-contratacao-tecnica-a-fatia-de-junior-ca.png)

_A fatia de contratação técnica júnior caiu de 27% para 9% dentro da Anthropic._

Dentro da Anthropic, a conversa sobre queda da demanda por funcionários técnicos júnior apareceu nas funções técnicas centrais em janeiro de 2026. O relato é que os times que mais dependiam do Claude no próprio trabalho constataram que escrever código e encontrar bugs podia ser cada vez mais transferido para a ferramenta. Um trecho do relatório descreve o salto de desempenho dos engenheiros de performance como o que chamou atenção de todos, mudando praticamente da noite para o dia o que se procurava nos candidatos.

Em abril, equipes de engenharia e pesquisa já haviam deixado de enfatizar a contratação para posições técnicas de banda mais baixa. Na pesquisa feita no mesmo mês, a maioria dos gestores descreveu estar contratando por um conjunto diferente de competências por causa da IA, e cerca de um terço dos gestores de machine learning e um quinto dos gestores de engenharia de software relataram contratar menos por causa da IA.

Os dois números que medem esse movimento vêm de lugares diferentes e vale manter separados. A participação de funcionários júnior nos departamentos técnicos caiu de 21% para 14% desde o início de 2025. A proporção das contratações técnicas que foi para júnior caiu de 27% para 9% — mais depressa que a participação no quadro, porque ela registra a decisão no momento da contratação, enquanto o quadro é a média de quem já estava dentro. Os anúncios de vaga para júnior caíram de forma particularmente acentuada desde dezembro de 2025.

O que não se conclui daí: não há qualquer afirmação de corte total de vagas técnicas. A empresa continuou crescendo e a contratação técnica seguiu aumentando em termos absolutos; o que mudou foi a composição, com menos entrada em bandas iniciais e mais contratação em funções de negócio.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## A nova composição do quadro

A participação dos departamentos técnicos no quadro total da Anthropic caiu de 61% para 56% no último ano. A explicação do relatório é dupla, e as duas partes importam. Uma é a expansão natural de funções de negócio conforme a empresa escala: contratação intensiva em vendas, finanças e recrutamento superou o ritmo da contratação técnica. Outra parte pode refletir ferramentas de código permitindo que funcionários não técnicos construam software por conta própria.

Há também um dado de eficiência de mão de obra no conjunto: aos cinco anos de empresa, a Anthropic tira entre 2 e 4 vezes mais receita por funcionário do que Meta e Google tiravam quando atravessaram seus próprios picos de crescimento rápido. A empresa também contratou menos por dólar de receita que uma geração anterior de grandes empresas de tecnologia.

O movimento mais interessante é o de dentro dos departamentos técnicos. A fatia de funcionários que não programa ativamente — definida como quem não fez nenhum commit nos 30 dias anteriores — caiu quase pela metade no ano até abril de 2026. Parte disso vem de menos não engenheiros no meio: a razão de engenheiros para gerentes de produto está em torno de 17 para 1 e subiu desde 2025.

Mas parte vem de uma mudança de comportamento: o número de commits feitos por gestores dobrou. O relatório descreve que os papéis de supervisão e coordenação nos times técnicos passaram a envolver construir e entregar código. Ser chefe de time, ali, deixou de ser só coordenar pessoas e passou a incluir escrever no repositório.

Leia a combinação: menos gente apenas administrando, menos não técnicos dentro do time técnico e uma fatia muito menor de entradas júnior. O perfil que resta é de gente sênior que programa, revisa e dirige agentes ao mesmo tempo.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## A fila de quem programa deixou de ser única

![Sessões de código de não técnicos: 2/mês em ago/2025 e 90/mês em mai/2026.](figuras/08-a-fila-de-quem-programa-deixou-de-ser-un.png)

_Sessões de código de não técnicos: 2/mês em ago/2025 e 90/mês em mai/2026._

As sessões de agente com foco em código feitas por funcionários não técnicos saltaram de 2 por mês em agosto de 2025 para 90 em maio de 2026. O recorte da amostra é importante: considera funcionários identificados como não técnicos por não terem nenhum commit de código na linha de base, excluindo contratados novos.

O relatório traz o caso de um representante de vendas que projetou um painel e um fluxo de trabalho sob medida para a própria rotina. Ele descreve que uma construção daquela natureza estava fora da alçada dele, principalmente pela interface e por conectar todas as ferramentas e MCPs, e que levou o projeto adiante em provavelmente três a quatro horas, só iterando.

O que isso muda na prática é o critério de quem produz ferramenta. Quando uma tarefa técnica dependia de saber a linguagem, a fila tinha uma porta só: quem estudou engenharia. Quando a execução passa por um agente que itera com o pedido da pessoa, a competência decisiva se desloca para descrever o problema com precisão e reconhecer quando o resultado está errado. É por isso que a porta que se abriu para não programadores é também a porta por onde entra gente de produto, vendas, jurídico e financeiro.

Exemplo: imagine um analista de contratos que precisa juntar informação dispersa em planilhas e e-mails toda semana. Sem agente, a saída é pedir uma開発 feature ao time de engenharia e esperar na fila. Com agente, a mesma pessoa descreve o resultado, recebe a primeira versão, aponta o que está errado e refina em rodadas sucessivas, em horas e não em meses. O risco simétrico está na próxima seção: alguém precisa ler o que saiu dali.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Atenção humana é o gargalo, e o meta-work cresceu

Acelerar a execução empurra o gargalo para a revisão, e o relatório mostra isso em duas direções. Numa conversa de várias rodadas, os agentes Claude passam cerca de 80% do tempo ociosos, esperando o próximo input humano: a máquina só anda quando a pessoa decide o passo seguinte. Já a quantidade de texto produzido é grande demais para ser lida: a saída das sessões interativas do Claude toma mais da metade da semana de trabalho de um funcionário só para ser lida, e isso vale mesmo nos grupos não técnicos. A conta da leitura usa 0,75 palavra por token e 250 palavras lidas por minuto.

Ou seja: o agente depende da pessoa para continuar e, ao mesmo tempo, produz mais do que a pessoa consegue conferir. É uma tesoura. O relatório registra a expressão dessa pressão na descrição de um engenheiro diante de um exército de Claudes, cada um pedindo a atenção dele.

A resposta que os funcionários encontraram tem nome no relatório: meta-work, o trabalho de fazer o trabalho automatizado funcionar. As pessoas constroem ferramentas de visibilidade e monitoram pipelines de agentes, em vez de produzir o entregável diretamente. Essa fatia passou de 10% para 22% das sessões interativas de Claude do funcionário médio entre o outono de 2025 e a primavera de 2026.

Outro instrumento do mesmo movimento são as instruções fixas escritas para os agentes: havia algumas centenas em julho de 2025 e chegaram a 8.500 um ano depois. São instruções que deixam de ser conversa de uma sessão e passam a ser ativo reutilizável do time. A implicação para quem organiza trabalho é direta: documentar como o agente deve operar deixou de ser detalhe de uso individual e virou peça de infraestrutura, na mesma categoria que um teste ou um script de implantação.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Redistribuição interna e o administrativo que não acompanhou

A reorganização não passou só por contratar diferente: passou por mover quem já estava. Funcionários com pelo menos um ano de casa tiveram 50% mais probabilidade de mudar de departamento por mês em 2026 do que em 2025, e times inteiros foram realocados conforme entregaram seu trabalho a agentes. A Anthropic respondeu às mudanças montando um sistema de alerta precoce para rastrear cargos em risco de disrupção e priorizando a realocação interna conforme os papéis evoluem.

Um caso bem documentado é o de um time de design de produto responsável por escrever conteúdos como as saudações exibidas na interface: frases de boas-vindas para quem usa o produto de madrugada, por exemplo. Na primavera de 2026, o time desenvolveu um grafo de contexto que orientava os agentes a escrever conteúdo de produto convincente. O gerente descreveu o resultado como ter escalado o time por fora, e isso abriu a pergunta sobre o que sobrava para os redatores humanos. O time rodou para prompting de agente e passou a escrever evals e prompts, no movimento que o relatório resume dizendo que redatores que usavam linguagem para dirigir comportamento humano agora a usam para dirigir comportamento do Claude.

No administrativo, o padrão é diferente e instructivo: essa foi a área em que a contratação não acelerou, mesmo com a empresa crescendo rápido. A combinação de assistentes de agente, revisão automatizada e terceirização do atendimento por tickets manteve a Anthropic com pouca função clerical. Uma das pessoas entrevistadas descreve que já se passou do ponto em que a IA tira o trabalho de entrada do administrativo, e o movimento foi subir para tarefas mais estratégicas de apoio à liderança.

A lição para quem monta time: os cortes e as migrações não aconteceram na mesma intensidade em todas as funções. A substituição foi maior onde a saída é digital e verificável, como código e conteúdo padronizado, e a realocação foi a resposta dominante onde a pessoa já estava dentro da empresa.

Exemplo: imagine um time de sete pessoas que hoje gasta metade da semana juntando informação para uma decisão de orçamento. Se dois agentes passam a montar esse material, as pessoas não somem: ou viram donas do processo que alimenta o agente, ou são realocadas para a análise que depende de julgamento. O desenho da mudança é uma escolha organizacional, e não uma consequência automática da ferramenta.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Produtividade: o que subiu e como o estudo tenta separar o efeito do Claude

O relatório mede output ao longo do tempo para várias funções com resultado mensurável, e o crescimento aparece em todas as que acompanham a difusão da ferramenta. Os commits de código por engenheiro cresceram mais rápido que qualquer outra métrica, chegando a 5 vezes a velocidade de seis meses atrás. Cientistas de dados passaram a consultar mais a massa crescente de dados da empresa, pedindo a agentes métricas em tempo real para dashboards e decisores. Entre não técnicos, advogados processaram mais contratos, o contas a pagar despachou mais faturas e vendedores fecharam mais negócios.

Para testar se isso é efeito da IA e não do momento da empresa, o estudo compara funcionários que adotaram ferramentas de código com agentes a funcionários que ainda não adotaram, trabalhando no mesmo mês e, portanto, expostos a um contexto de negócio parecido. A amostra acompanhou 192 engenheiros ao longo do tempo na adoção de agentes de código, contra 74 engenheiros que não adotaram agentes no período estudado. Nos meses seguintes à adoção, a quantidade de código que os engenheiros adicionam sobe de forma acentuada, e, seguindo a mesma pessoa, a produção cresceu no momento em que ela adotou novas ferramentas.

O próprio relatório expõe os limites dessa comparação, e eles são grandes. A adoção de ferramenta não é aleatória: se funcionários prestes a conduzir um projeto grande se equipam para ele, isso viesa a estimativa. De fato, quem adotou o primeiro agente totalmente autônomo já estava em trajetória fortemente ascendente de output em relação a quem não adotou. No mesmo período a empresa teve crescimento explosivo do negócio, e o relatório observa que é mais fácil fechar negócios quando se vende um modelo forte. Parte do padrão observado em vendas pode vir de representantes com mais oportunidades escolhendo a automação.

E há a questão da qualidade. Mais código não significa necessariamente melhor código nem impacto no negócio, e erros de IA podem ser mais difíceis de identificar que erros humanos. Para procurar esse tipo de problema, o estudo compara código do mesmo funcionário, no mesmo mês, no mesmo diretório, escrito por agente em vez de escrito diretamente pela pessoa. Nesse recorte, não foi encontrada diferença nas taxas de linhas de código depois removidas ou revertidas. É um resultado específico: duas métricas de retrabalho, num ambiente específico, e não um atestado geral de qualidade.

A capacidade ampliada também muda o que se pede. Depois do lançamento de um modelo novo, a fatia de tarefas acima do percentil 90 de dificuldade para o modelo antigo sobe cerca de 30%, passando de 10% para 13% de todas as tarefas, e se mantém elevada nas semanas seguintes. A ponta fácil das tarefas, ao contrário, muda pouco após os lançamentos. Modelos melhores não deixam de receber trabalho simples: passam a receber trabalho que antes nem seria tentado.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## A percepção de quem está lá dentro

Os números de opinião são de uma pesquisa interna de abril de 2026. Na amostra, 27% dos funcionários descreveram ganhos de produtividade com as ferramentas Claude e 20% descreveram a mudança do papel de fazer o trabalho para o de gerenciar Claudes, que é o nome que a equipe dá aos seus agentes. Os dois vêm juntos e contam a mesma história: a maioria não relatou ganho, e uma em cada cinco pessoas contou ter trocado de função dentro do próprio dia.

Outra pergunta acompanha a sensação de estar num processo desenhado para extrair o máximo de produtividade. A concordância com a afirmação sobre processos que tornam a pessoa o mais produtiva possível foi de 44% no fim de 2024 para 58% em novembro de 2025. Em abril de 2026, 75% responderam sim — mas a pergunta havia sido enfraquecida com a remoção da expressão "as possible", o que impede comparar 75% com 44% e 58% como se fosse a mesma régua.

Na comparação de expectativas, funcionários da Anthropic esperam que a IA consiga fazer 75% do trabalho deles até 2030, contra 28% entre outros americanos. Os dois grupos não vivem a mesma rotina: um trabalha cercado por agentes todos os dias e o outro responde sobre a economia em geral. A diferença mede exposição à ferramenta tanto quanto mede previsão.

O ensino aqui é de método, e vale para qualquer pesquisa que você ler: um número de pesquisa de opinião só significa alguma coisa junto com a data, o texto exato da pergunta e a amostra. Quando a pergunta muda de redação, a curva quebra, e a comparação entre dois momentos deixa de existir.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Os números

Cada número abaixo vem com o que ele mede e com o limite de leitura. O valor isolado é a parte fácil; o que ele não autoriza concluir é o que se perde quando o número circula sozinho.

- É um piso, porque considera só uma plataforma interna da empresa.
- Mais de 8 agentes por humano: a razão entre as duas contagens. Não é razão de produtividade nem indicação de substituição de vagas.
- 6 para 1: horas de agentes acionados por funcionários contra horas humanas em agosto. Do lado humano, headcount vezes 40 horas por semana assumidas; do lado do agente, runtime de inferência e uso ativo de ferramenta, sem esperas acima de 30 minutos.
- Março de 2026: mês em que a soma das horas de agentes autônomos e interativos ultrapassou as horas de trabalho humano pela primeira vez.
- Mais de 90%: fatia das mudanças que entram no repositório principal da Anthropic escrita por agentes, e não por mão humana.
- 5 vezes: a velocidade atual dos commits de código por engenheiro em relação à de seis meses atrás. É volume por pessoa, não qualidade nem impacto comercial.
- 27% para 9%: fatia das contratações técnicas que foi para posições júnior, a queda mais rápida que a do quadro.
- 21% para 14%: participação de funcionários júnior nos departamentos técnicos desde o início de 2025.
- Dezembro de 2025: marco a partir do qual os anúncios de vaga para júnior caíram de forma particularmente acentuada.
- 61% para 56%: participação dos departamentos técnicos no quadro total no último ano. Parte da queda é expansão natural de funções de negócio, não só IA.
- 17 para 1: razão entre engenheiros e gerentes de produto, com aumento desde 2025.
- Quase pela metade: quanto caiu, no ano até abril de 2026, a fatia de funcionários técnicos que não programa ativamente, medida por ausência de commit nos 30 dias anteriores.
- Dobrou: o número de commits feitos por gestores dentro dos departamentos técnicos.
- 2 por mês para 90: sessões de agente com foco em código feitas por funcionários não técnicos, de agosto de 2025 a maio de 2026. Exclui contratados novos e considera quem não tinha commit na linha de base.
- Cerca de 80%: tempo que os agentes Claude passam ociosos, esperando input humano, em sessões interativas de várias rodadas.
- Mais da metade da semana de trabalho: o tempo necessário só para ler a saída das sessões interativas do Claude, mesmo em grupos não técnicos. Usa 0,75 palavra por token e 250 palavras lidas por minuto.
- 10% para 22%: fatia de meta-work nas sessões interativas de Claude do funcionário médio, do outono de 2025 à primavera de 2026.
- Algumas centenas para 8.500: instruções fixas escritas para agentes, de julho de 2025 a um ano depois.
- 10% para 13%: fatia de tarefas acima do percentil 90 de dificuldade para o modelo anterior depois do lançamento de um modelo novo, alta de cerca de 30% que se mantém elevada nas semanas seguintes.
- 192 e 74: engenheiros acompanhados na adoção de agentes de código e engenheiros que não adotaram no período. É o desenho que compara gente no mesmo mês e mesmo contexto de negócio.
- 50%: aumento da probabilidade mensal de mudança de departamento, em 2026 contra 2025, entre funcionários com pelo menos um ano de casa.
- 2 a 4 vezes: receita por funcionário da Anthropic aos cinco anos de empresa frente a Meta e Google em seus próprios picos de crescimento rápido.
- 20% e 27%: na pesquisa de abril de 2026, a fatia que descreveu ter mudado de fazer o trabalho para gerenciar Claudes e a fatia que relatou ganho de produtividade com as ferramentas.
- 75% contra 28%: quanto a IA conseguiria fazer do próprio trabalho até 2030, na expectativa dos funcionários da Anthropic e na de outros americanos.
- Um terço dos gestores de machine learning e um quinto dos de engenharia de software relataram contratar menos por causa da IA, na pesquisa de abril.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## O que muda para você

Para quem lidera time, a mudança é de objeto de gestão. O relatório descreve um ambiente em que a saída automatizada excede o que uma pessoa consegue ler e em que o agente fica a maior parte do tempo esperando o próximo input. Nessa configuração, o trabalho do líder deixa de ser distribuir tarefas e passa a ser definir o que é uma tarefa bem descrita, decidir o que entra em revisão humana e desenhar o pipeline que ele supervisiona. O número de gente no time passa a explicar menos sobre a capacidade do time do que a quantidade de agentes em operação e a qualidade da supervisão sobre eles.

Para quem está começando, o recado é duro e específico: na Anthropic, a porta de entrada técnica estreitou de forma mensurável, e o critério declarado pelos gestores migrou para autonomia e julgamento. A leitura útil não é desistir de entrar, e sim não competir na rota que a ferramenta absorve, que é executar pedido bem especificado. A rota que sobra é a de quem especifica, revisa e assume a decisão, o que exige entender o sistema inteiro e não só uma peça dele.

Para quem não programa, a porta abriu de verdade: a curva de sessões de código por não técnicos é o dado mais direto a favor disso. O limite também é claro. Se alguém do time de vendas consegue montar um painel próprio em três a quatro horas, alguém precisa saber se o painel está certo, e a conta de leitura da saída de um agente passa da metade da semana em grupos não técnicos. Produção barata empurra o custo para a conferência.

Imagine que você trabalha num time que hoje entrega um relatório semanal feito à mão, com três pessoas gastando metade do dia nele. Esse movimento se aplica em três passos: alguém escreve uma instrução fixa que o agente reutiliza toda semana, o volume entregue aumenta sem aumentar gente, e o tempo das três pessoas se desloca para conferir número e decidir o que fazer com ele. Se ninguém reclama explicitamente a parte da conferência, o relatório cresce e o erro cresce junto.

Para quem já é engenheiro, o deslocamento de papel vem com número: 20% dos funcionários contaram ter saído de executar para gerenciar Claudes, os commits de gestores dobrou e a fatia de quem não programa dentro do time técnico caiu quase pela metade no ano até abril de 2026. As duas coisas acontecem ao mesmo tempo: supervisionar agente virou função formal e, ainda assim, quem supervisiona escreve mais código por pessoa do que escrevia antes.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## O que fazer hoje

A sequência abaixo reproduz o exercício que a própria Anthropic fez sobre si mesma: olhar para o próprio trabalho e contar o que já não é humano.

1. Abra uma folha ou um documento vazio e liste todos os agentes, automações e robôs que já rodam no seu trabalho, inclusive os que ninguém chama formalmente de agente: rotina que gera relatório sozinha, assistente que responde ticket, script que roda de madrugada. Resultado esperado: uma lista com nome e função de cada um, e não a sensação de que "tem alguma coisa rodando".
2. Divida a contagem pelo número de pessoas do seu time ou da sua área e anote a razão. É o mesmo cálculo que a Anthropic fez sobre si mesma, na escala que você consegue enxergar. Resultado esperado: um número, por exemplo "três digitais por pessoa", que passa a ser sua referência de tamanho de time.
3. Ao lado de cada item da lista, escreva se ele executa de verdade ou só sugere, e quem confere a saída. Resultado esperado: a separação entre trabalho automatizado e trabalho assistido, que é o que o inventário mostra em vez do número bruto de ferramentas.
4. Marque no seu calendário onde o seu tempo entra hoje: definir a tarefa, revisar a entrega e dar o próximo input. Resultado esperado: a constatação de que seu horário é consumido por esses três atos, e não pela execução, junto com a informação de qual deles ocupa mais espaço.
5. Escolha uma tarefa que se repete e escreva para ela uma instrução fixa, reutilizável, guardada num lugar onde o agente a use. É o instrumento que na Anthropic saiu de algumas centenas para 8.500 em um ano. Resultado esperado: uma tarefa que roda sem que você reescreva o pedido toda vez.
6. Registre por escrito o que, na sua área, é correção de bug e o que é dívida técnica ou problema de sistema. Os segundos pedem reunião e decisão humana, e é aí que a conferência final continua sendo sua. Resultado esperado: um critério que impede a conta de horas de agente virar motivo para tirar gente da revisão.
7. Leia o relatório na fonte oficial antes de aplicar qualquer número da apostila a uma decisão de equipe. Resultado esperado: você conhecendo o recorte de cada cifra, inclusive o que foi medido em funçãoções específicas e em janelas específicas.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## O que conferir antes de copiar esse retrato

A ressalva mais importante está no próprio relatório, e ela vem da empresa: são dados internos de uma companhia que moldou seus fluxos de trabalho ao redor do próprio modelo. Isso não invalida nada do que foi medido ali; invalida a transferência automática para o seu time.

- Adoção não é aleatória: quem está prestes a liderar um projeto grande se equipa para ele, e isso viesa a estimativa de efeito da ferramenta. Confira se o salto de produção veio do agente ou do projeto que já estava em curso.
- Quem adotou o primeiro agente autônomo já vinha em curva forte de alta em relação a quem não adotou. Não leia a diferença entre os dois grupos como se a adoção tivesse criado tudo.
- A empresa cresceu de forma explosiva no mesmo período, e o relatório reconhece que é mais fácil fechar negócios quando se vende um modelo forte. Em vendas, parte do padrão pode vir de representantes com mais oportunidades escolhendo automatizar.
- Não use a razão de oito agentes por humano como se fosse o total da empresa, e muito menos como média de mercado.
- A razão de 6 para 1 compara runtime de agente com 40 horas por semana assumidas por pessoa, descartando esperas acima de 30 minutos. São unidades diferentes e a comparação é nominal do lado humano.
- Mais código não significa melhor código nem impacto no negócio. O estudo não achou diferença nas taxas de linhas removidas ou revertidas no recorte que mediu, e isso não é selo de qualidade: há muitas dimensões de qualidade de código, e erros de IA podem ser mais difíceis de identificar que erros humanos.
- Caçar bug passou a expor problemas organizacionais, sistêmicos e de dívida técnica que exigem reunião, decisão e governança humanas. Onde a correção revela isso, o ganho de horas de agente não elimina o custo.
- A queda da participação técnica no quadro tem componente de expansão natural das funções de negócio quando a empresa escala. Não atribua tudo à IA.
- Números de pesquisa interna dependem do texto da pergunta. A alta de 44% para 58% não é comparável aos 75% de abril de 2026 porque a pergunta perdeu a expressão "as possible".
- Apesar do aumento da confiabilidade dos agentes e do investimento em ferramentas de supervisão, o relatório mantém a confiança e a responsabilização humanas como críticas. Fato medido é produção; hipótese é que a ausência de retrabalho visível signifique qualidade.
- A rotação do time de redação para prompting e evals "escalou o time por fora" e deixou no ar a pergunta sobre o que sobra para os redatores humanos. Escalar por fora não responde o que se perde de competência.
- O caso da Anthropic é avançado demais para ser sua linha de base. Use-o como sinal adiantado do que pode vir, e não como meta de proporção entre agentes e pessoas.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Glossário

- Agente de IA: programa que recebe uma tarefa e executa sozinho uma sequência de passos, abrindo ferramenta, escrevendo, testando e entregando, sem depender de uma digitação por rodada.
- Sessão interativa: conversa de várias rodadas entre uma pessoa e o agente, em que o agente espera input humano para avançar.
- Agente autônomo: agente que trabalha sem o vaivém da pessoa, usado no relatório para grandes volumes de engenharia de software.
- Subagente: agente auxiliar convocado por outro agente; na contagem de horas do relatório, os subagentes são agrupados no total da sessão.
- Runtime: tempo efetivo em que o agente está executando, contando inferência e uso ativo de ferramenta, sem as esperas acima de 30 minutos.
- Token: unidade de texto que o modelo processa; o relatório converte tokens em palavras a razão de 0,75 palavra por token.
- Repositório principal: estoque de código do produto, tronco onde entram as mudanças aceitas depois de teste e revisão.
- Commit: registro de uma mudança de código enviada ao repositório; no relatório, é a marca de que a pessoa efetivamente programou.
- Merge: ato de aceitar uma mudança no repositório principal.
- Meta-work: trabalho de fazer o trabalho automatizado funcionar, como construir ferramentas de visibilidade e monitorar pipelines de agentes.
- Pipeline de agentes: sequência organizada de tarefas que os agentes executam, com pontos de entrada, saída e verificação.
- Telemetria de sessões: registro automático do que acontece dentro das sessões de agente, usado como fonte dos dados de horas.
- Instrução fixa: instrução escrita e guardada para ser reutilizada pelo agente em toda execução de uma tarefa.
- Eval: teste estruturado que mede como o modelo ou o agente se comporta numa tarefa, usado para comparar versões.
- Claude: nome dos modelos e agentes da Anthropic; no relatório, "gerenciar Claudes" significa supervisionar os agentes.
- MCP: mecanismo de conexão entre o agente e ferramentas externas; aparece no relato do funcionário que integrou suas ferramentas num painel próprio.
- Headcount: número de pessoas no quadro; no cálculo de horas humanas, é multiplicado por 40 horas por semana assumidas.
- Banda técnica: nível de senioridade de uma posição técnica; "bandas mais baixas" são os cargos de entrada.
- Realocação interna: mover um funcionário para outro departamento em vez de substituí-lo; foi a resposta prioritária da empresa conforme os papéis mudaram.
- Grafo de contexto: estrutura que organiza informação sobre o produto para orientar o agente a escrever conteúdo adequado.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Para onde ir depois

- Leia "How employment is changing at Anthropic" na íntegra em https://www.anthropic.com/research/employment-at-anthropic e confira cada cifra no contexto da figura em que ela aparece.
- Repita o inventário de agentes daqui a três meses, com o mesmo critério de contagem, e compare as duas razões. Uma série de dois pontos já diz mais que uma foto.
- Meça suas horas de agente pela régua do relatório: runtime de inferência e uso ativo de ferramenta, descartando esperas acima de 30 minutos, contra 40 horas por semana por pessoa.
- Pilotize o deslocamento de papel numa pessoa antes de estender a equipe inteira: escolha alguém disposto a passar uma parte da semana definindo tarefa, revisando entrega e dando o próximo input, e veja onde o tempo sobra e onde ele some.
- Escreva a política de revisão da sua área enquanto o volume ainda é administrável: o que exige conferência humana, quem confere e o que pode entrar sozinho, sabendo que erro de IA tende a ser mais difícil de achar que erro humano.
- Reveja a descrição das vagas de entrada da sua área e registre, tarefa por tarefa, o que já é delegável a agente e o que exige julgamento, antes de qualquer corte de banda.
- Acompanhe o que acontece no seu time com as três medidas que o relatório usa como eixo: horas de agente, composição do quadro e fatia de meta-work no tempo das pessoas.
- Pratique a leitura de números de adoção: para cada métrica que circular no seu trabalho, anote de imediato o recorte, a janela e o que ficou de fora.

Fonte: <https://www.anthropic.com/research/employment-at-anthropic>

## Além do vídeo

- O relatório descreve agentes corrigindo bugs de forma autônoma e atuando em conjunto para atacar grandes projetos de engenharia.
- Representantes de vendas da Anthropic começaram a adotar agentes de IA de forma constante a partir de setembro do ano anterior.
- Um gerente financeiro construiu um agente de revisão de pedidos de compra, para localizar as tarefas que consomem muitas horas e liberar a equipe para o resto.
- Uma assistente executiva montou um agente pessoal de agenda e triagem de e-mail e reposicionou o próprio trabalho em tarefas de apoio à liderança.
- O relatório afirma que as medidas da empresa levantam perguntas difíceis sobre exatamente quais devem ser seus compromissos com o impacto da IA no emprego.
- Na comparação de código do mesmo funcionário, no mesmo mês e no mesmo diretório, escrito por agente contra escrito pela pessoa, não houve diferença nas taxas de linhas removidas ou revertidas.
