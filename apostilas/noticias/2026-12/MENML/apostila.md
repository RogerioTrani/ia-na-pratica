# O que o filtro do Opus 5.6 corta nos pedidos de matemática

_2026-12-30 · noticia_

A Anthropic lançou o Claude Opus 5.6 e o Claude Sonnet 5.6 na segunda-feira, 21 de dezembro de 2026, e junto com mais inteligência vieram salvaguardas automáticas que já derrubam pedidos de matemática de pesquisa. Esta apostila explica o que os testes públicos mediram, como funciona o desvio para um modelo anterior (o fallback), por que a criptografia está no centro dessa decisão e o que o 5.6 entrega em contexto, visão e código. Você vai encontrar os números do anúncio com a condição de cada medição, o preço por milhão de tokens e por tarefa, onde o modelo está disponível e como chamá-lo pela API. Ao terminar, sabe dizer se uma recusa veio do filtro ou do modelo, montar um teste A/B entre 5.5 e 5.6 em cerca de 15 minutos e revalidar custo e comportamento antes de trocar a versão que serve o seu trabalho.

## O fato

A Anthropic lançou na segunda-feira, 21 de dezembro de 2026, o Claude Opus 5.6, apresentado por ela como o modelo mais inteligente da linha Opus no Claude, o assistente de IA usado para escrever, analisar e programar. O Claude Sonnet 5.6 saiu no mesmo anúncio, como o modelo voltado ao trabalho de todo dia, e virou o novo padrão do plano gratuito em claude.ai.

Desde a estreia, pesquisadores de universidades diferentes relatam pedidos de matemática recusados pelo filtro automático. A Anthropic confirma as proteções automáticas nos dois modelos do lançamento. Não se trata de o modelo ficar fora do ar: os dois seguem disponíveis, e o corte está no tipo de pergunta, não no acesso.

O assunto apareceu no X, a rede onde esses pesquisadores publicam, e ganhou número em 22 de dezembro, quando o MathArena publicou os testes com o Opus 5.6 no esforço máximo: o modelo recusou 45 de 96 problemas de matemática de nível de pesquisa. A cobertura do The Verge resume a reclamação de quem trabalha com demonstração: as novas salvaguardas estão tornando o Opus 5.6 e o Sonnet 5.6 inúteis para algumas linhas de pesquisa.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Por que isso importa

Um modelo de linguagem dejó de ser curiosidade e passou a ser ferramenta de trabalho: ele recebe o problema, o código, o relatório e a planilha de gente que depende da resposta para avançar. Quando uma proteção decide antes da resposta, o efeito não é uma opinião a menos, é uma etapa de trabalho que some. Quem planeja uma tarefa de horas conta com uma capacidade que pode não estar lá na hora.

A distinção entre bloquear o acesso e bloquear a pergunta muda o diagnóstico. Se o modelo está no ar e mesmo assim recusa, o problema não é cota, não é plano e não é capacidade bruta: é uma camada de segurança que inspecionou o pedido e decidiu o caminho. Errar esse diagnóstico custa caro, porque a pessoa troca de ferramenta ou de fornecedor quando a causa está no filtro.

O segundo ponto é de medição. Um número de benchmark só conta a história inteira quando você sabe em que condição ele foi medido. No caso deste lançamento, a mesma linha de problemas aparece com resultado alto no documento de segurança da Anthropic, medido com ferramentas e sem salvaguardas, e com resultado bem menor no teste público, com as salvaguardas ligadas e recusa valendo zero. Ler os dois lados é o que permite prever o comportamento real da ferramenta que você usa.

Fonte: <https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now>

## Os testes do MathArena: 45 de 96 problemas recusados

![O Opus 5.6 no esforço máximo recusou 45 dos 96 problemas de matemática de nível de pesquis](figuras/03-os-testes-do-matharena-45-de-96-problema.png)

_O Opus 5.6 no esforço máximo recusou 45 dos 96 problemas de matemática de nível de pesquis_

O MathArena é um benchmark público de matemática montado sobre a ideia de usar problemas recorrentes de competições e questões novas de pesquisa, em vez de um banco fixo de exercícios antigos. Isso importa por um motivo simples: quando a questão é nova, o modelo não pode acertar porque já a viu no treino. O teste mede o que ele resolve ali, e não o que ele memorizou.

Em 22 de dezembro, o MathArena publicou os testes com o Opus 5.6 no esforço máximo. O modelo recusou 45 de 96 problemas de matemática de nível de pesquisa. No conjunto de novembro foram 22 recusas em 49 problemas; no de outubro, 23 em 47. Como recusa vale zero no placar, a acurácia caiu para 55,10% no conjunto de novembro e 51,06% no de outubro.

O contraste vem do system card da própria Anthropic: nesse documento, o modelo fez 96,4% nos 49 problemas de novembro, medido com ferramentas e sem salvaguardas. São os mesmos problemas de novembro em condições diferentes. O 96,4% descreve a capacidade do modelo quando a proteção não interfere; o 55,10% descreve o que o teste público viu com a proteção no caminho. Nenhum dos dois números diz que o modelo sabe resolver a sua questão específica, e nenhum dos dois é garantia para o seu pedido no app.

Para quem usa IA em pesquisa, a leitura útil é esta: a queda não veio de um modelo burro. Veio de pedidos que não chegaram ao modelo que teria条件 de respondê-los.

Fonte: <https://matharena.ai/>

## A reação dos matemáticos

Álvaro Lozano-Robledo, professor de matemática na Universidade de Connecticut, classificou as restrições como censura de pesquisa. O problema que disparou o comentário era matemática pura, sem uso conhecido em criptografia, exatamente o tipo de questão que ninguém apontaria como risco operacional.

Para parte da pesquisa, matemáticos dizem que os dois modelos ficaram inúteis. O peso dessa frase está no perfil de quem a pronuncia: são pessoas que usam o modelo como instrumento de trabalho diário, publicando os casos na rede onde a área se comunica.

A Anthropic reconhece o atrito no anúncio. Diz que, no momento, as salvaguardas são conservadoras, que sabe que isso pode impedir alguns usuários de fazer trabalho valioso, e que prefere começar rígido e reduzir falsos positivos com o tempo a correr o risco de ver os modelos usados para causar dano. A empresa também afirma esperar refinar essas proteções conforme aprender mais.

Fica claro, então, de onde vem a restrição: não é uma reclamação isolada nem um comportamento aleatório. A restrição vem de uma decisão de segurança da Anthropic, aplicada por filtro automático sobre os modelos, e documentada no anúncio e no system card do lançamento.

Fonte: <https://casrai.org/news/claude-opus-5-6-mathematics-refusals-2026>

## Como o filtro age: o pedido cai para a versão antiga

![Fluxo do fallback: quando uma salvaguarda sinaliza o pedido, o Claude pode recorrer a um m](figuras/05-como-o-filtro-age-o-pedido-cai-para-a-ve.png)

_Fluxo do fallback: quando uma salvaguarda sinaliza o pedido, o Claude pode recorrer a um m_

O filtro muda o caminho da resposta. A proteção cobre biologia, cibersegurança, uma parte da pesquisa em IA e criptografia. Na maioria dos casos, o pedido vai para um modelo anterior, menos potente que a linha 5.6. Esse redirecionamento tem nome: fallback. A página oficial do Opus confirma o mecanismo: quando uma salvaguarda sinaliza um pedido, o Claude pode recorrer a um modelo Opus anterior para responder.

O system card de 21 de dezembro mede o efeito desse desvio. O modelo mais antigo respondeu a 15,2% dos pedidos no Terminal-Bench 4.1 e a 6,1% no Terminal-Bench-Science. Em termos práticos: em uma fatia pequena mas relevante das tarefas, quem devolve a resposta não é o modelo que você escolheu, e sim o antecessor.

A mesma medição mostra o outro lado da proteção. Numa auditoria deliberada de uso abusivo, ligar o fallback mudou o placar: a fatia de transcrições com ajuda séria para ciberataque foi de 0% para 7,3%. O modelo antigo é menos capaz e também é menos protegido. Desviar o pedido reduz um risco e abre outro, e é por isso que o fallback é uma decisão de segurança, não um detalhe de roteamento.

Os dois modelos seguem no ar, então o corte está no tipo de pergunta, não no acesso. Consequência para quem trabalha com isso: a mesma tarefa pode ter duas respostas diferentes no mesmo dia, e comparar versões lado a lado passa a ser parte do método de trabalho, não preciosismo.

Fonte: <https://www.alekseialeinikov.com/en/blog/topics/ai/claude-opus-5-6-vs-sonnet-5-6-benchmarks-pricing-fallback>

## O que a proteção cobre, e por que a matemática entra nela

A lista oficial de áreas protegidas tem quatro itens: biologia, cibersegurança, uma fatia estreita da pesquisa em IA e criptografia. A página do anúncio deixa um recorte importante dessa terceira área: é pré-treinamento de modelos de linguagem, não a programação do dia a dia nem o machine learning comum. Quem escreve, refatora e treina um modelo simples continua fora da faixa.

A página oficial do Opus é mais explícita sobre o alcance e explica a reclamação dos matemáticos. Entre as descobertas de segurança do 5.6 está a cobertura ampliada para biologia, criptografia e pesquisa de pré-treinamento de LLM, e a empresa escreve que, por começar com salvaguardas mais amplas conforme os modelos ficam mais capazes, algum trabalho será afetado, incluindo parte da pesquisa em biologia e a maior parte da pesquisa em criptografia, teoria dos números, teoria da complexidade e algoritmos quânticos.

Leia essa lista com atenção: Teoria dos números e teoria da complexidade são matemática. Um problema de matemática pura, sem aplicação declarada, entra na mesma faixa porque a fronteira entre a questão inocente e a questão que quebra um esquema de chave pública é difícil de traçar automaticamente. É aí que o filtro erra para o lado conservador, como a própria Anthropic admite.

Há também três peças que mudam o cálculo de quem usa o modelo em empresa. A Anthropic segurou o lançamento geral do Opus 5.6 para reforçar algumas dessas proteções, à luz da capacidade do modelo. Times que trabalham com cibersegurança ou ciências da vida podem se inscrever nos programas de verificação da empresa para obter salvaguardas ajustadas, mas as de criptografia continuam valendo. E os visuais que o Claude produz por código nos produtos da Anthropic também estão sujeitos à Política de Uso.

Fonte: <https://www.anthropic.com/claude/opus>

## A razão do filtro: proteger a criptografia da internet

A criptografia está no centro da decisão. Ela é o código que tranca o acesso a banco, senha e mensagem: uma transformação matemática que só reverte quem tem a chave certa. Boa parte dessa segurança repousa na dificuldade prática de certos problemas aritméticos, e é esse chão matemático que a pesquisa ataca quando tenta encontrar atalhos.

A Anthropic diz que descobertas feitas com a IA podem comprometer essa proteção. Por isso há filtros automáticos, e a pesquisa matemática legítima também é atingida. A recusa encerra a resposta antes de qualquer saída ou no meio dela.

A preocupação tem lastro público. A Anthropic divulgou uma declaração conjunta com a OpenAI sobre avanços recentes em criptografia, incluindo fraquezas que pesquisadores das duas empresas encontraram separadamente ao testar modelos ainda não lançados, e as duas apoiam o pedido do governo dos Estados Unidos para avançar rápido em direção a padrões pós-quânticos. Uma fraqueza encontrada em modelo não lançado é exatamente o tipo de resultado que faz uma empresa apertar a proteção antes de liberar capacidade.

Um bloqueio numa questão de matemática pura não é prova de que a questão explore uma fraqueza real. Ele é sinal de que o filtro está escolhendo a faixa larga, aceita pela própria empresa, em vez de arriscar deixar passar o caso difícil de identificar.

Fonte: <https://www.anthropic.com/news>

## O que o Opus 5.6 entrega: contexto, visão e código

A descrição oficial chama o Opus 5.6 de um Opus mais minucioso para programação complexa e trabalho profissional. A janela de contexto chega a 1 milhão de tokens, e a resposta pode ter até 128 mil. Token é a unidade de texto que o modelo segura de uma vez, somando documento, código e histórico. Contexto grande significa poder jogar uma base de código inteira, um processo ou um conjunto longo de arquivos na mesma conversa, sem quebrar o raciocínio no meio.

Na visão, o salto aparece no trabalho de engenharia: ler gráficos densos e montar modelos 3D. A página oficial descreve o 5.6 como o Opus mais forte para simulações físicas e engenharia, desenvolvimento 3D, explicadores animados e criação de vídeo, e diz que ele entende melhor gráficos e diagramas embutidos em documentos, o que muda o trabalho em finanças e direito, onde a empresa afirma que o modelo lê mais dos documentos de origem antes de responder do que o Opus 5.5.

Um detalhe que evita expectativa errada: Imagens e vídeos não vêm de um gerador nativo. Eles saem do software que o modelo escreve. A Anthropic explica que cada vídeo é construído em código, e não por um modelo separado de geração de vídeo, o que permite atualizar um número, um rótulo ou uma cena e renderizar de novo. É uma troca diferente da de um gerador de vídeo: você ganha controle e reprodutibilidade, e trabalha com artefato que compila.

O comportamento agêntico é o outro lado do anúncio. A descrição oficial diz que o 5.6 trabalha por horas com pouca direção em tarefas complexas, de auditar bases de código grandes a rastrear uma queda até a causa raiz, e que ele opera sites e aplicativos de desktop lendo a tela e usando mouse e teclado.

- Máquina virtual no navegador: Pediram ao Opus 5.6 e ao 5.5 para construir um computador virtual capaz de rodar um desktop Linux dentro de uma aba do navegador, em 10 minutos. O 5.5 respondeu que o tempo não era suficiente e não concluiu; o 5.6 construiu uma máquina funcional, ainda que lenta, em três de cinco tentativas.
- Com o limite aumentado para 12 horas, os dois modelos concluíram a tarefa, mas a máquina virtual do 5.6 iniciou em 35 segundos, contra dois minutos no caso do 5.5.
- Placa que é motor: Cada modelo recebeu desenhos, regras e feedback para escolher componentes, projetar o circuito e montar o layout de uma placa que também funciona como motor elétrico, e refazer o trabalho quando a especificação mudou. A placa do 5.6 passou em todas as verificações em três de cinco tentativas (faltou só uma verificação nas outras duas); a do 5.5 ficou sem conexões essenciais e nunca passou em todas.
- Cibersegurança para clientes verificados: No programa de verificação cibernética da Anthropic, o 5.6 ficou no nível ou acima do Claude Mythos 5.2 em encontrar vulnerabilidades de software, e em alguns casos achou bugs novos em código que o Mythos 5.2 já havia revisado. As placas citadas acima foram simuladas e não chegaram a ser construídas.

Fonte: <https://www.anthropic.com/claude/opus>

## Os números do anúncio

Cada número abaixo carrega a condição em que foi medido. Antes de citar qualquer um deles numa decisão, confira o esforço do modelo, se as salvaguardas estavam ligadas e se o conjunto de problemas é o seu.

- 21 de dezembro de 2026: data do lançamento do Opus 5.6 e do Sonnet 5.6 e também do anúncio das proteções.
- 45 de 96: recusas do Opus 5.6 no esforço máximo nos problemas de nível de pesquisa publicados pelo MathArena em 22 de dezembro. Recusa vale zero no placar.
- 22 em 49 e 23 em 47: recusas nos conjuntos de novembro e de outubro do MathArena, respectivamente.
- 55,10% e 51,06%: acurácia resultante nesses mesmos dois conjuntos, depois de pontuar as recusas como zero. Medem o efeito do filtro no teste público, não a capacidade do modelo.
- 96,4%: acurácia do modelo nos 49 problemas de novembro no system card da Anthropic, medido com ferramentas e sem salvaguardas. Comparável ao 55,10% apenas no conjunto de problemas.
- 15,2% e 6,1%: fatia dos pedidos respondidos pelo modelo mais antigo depois do desvio, no Terminal-Bench 4.1 e no Terminal-Bench-Science.
- 0% para 7,3%: fatia de transcrições com ajuda séria para ciberataque quando o fallback foi ligado, na auditoria deliberada de uso abusivo.
- 1 milhão de tokens e 128 mil tokens: janela de contexto e tamanho máximo de resposta do Opus 5.6.
- 6 versões do Opus lançadas em 2026: 4.6, 4.7, 4.8, 5, 5.5 e 5.6, segundo a página oficial.
- US$ 4 e US$ 20 por milhão de tokens de entrada e saída, US$ 0,20 por milhão na leitura de cache, US$ 8 e US$ 40 no modo rápido, com até 2,5 vezes mais velocidade.
- 57,6% no FrontierCode 2.0 Main no esforço Xhigh, contra 47,3% do Opus 5.5; 73,0% no Terminal-Bench 4.1, contra 69,2%; 79,3% no Terminal-Bench-Science 0.1, contra 58,7%.
- 91,4% no BenchCAD 2.1 com ferramentas, contra 65,3% do 5.5, e 65 no AA Intelligence Index v5.1, contra 55. Salvo indicação em contrário, as notas são no esforço mais alto informado de cada modelo.
- 2219 de Elo no Harvey LAB 2.0 (trabalho legal), contra 2031 do 5.5; 63,0% no AutomationBench 1.5 (fluxos de negócio), contra 27,0%; 76,7% no HealthBench Professional, contra 71,4%.
- 82,2% no RoboDojo Sim, contra 39,4%, em execuções próprias da Anthropic, com diferenças de método e configuração descritas no system card; 91,2% no CVE Rediscovery, contra 81,2%, numa avaliação interna com as salvaguardas de ciber e bio desligadas.
- 56,6 contra 46,3 no benchmark interno de ciência computacional de materiais. No esforço Médio, o 5.6 marca 46 contra 33 do 5.5 por cerca de dois terços do custo por tarefa.
- Sonnet 5.6: 52,1% no FrontierCode 2.0 Main no esforço Xhigh, contra 42,2% do Sonnet 5.5, e 82,0% no BenchCAD 2.1, contra 60,9%. No Terminal-Bench 4.1, porém, são 67,9% contra 68,8% do 5.5: nem toda régua sobe.

Fonte: <https://www.anthropic.com/claude/opus>

## Quanto custa rodar o 5.6 e o Sonnet 5.6

![Tabela de preços de entrada e saída do Opus 5.6, do Sonnet 5.6 e do Opus 5.6 no modo rápid](figuras/10-quanto-custa-rodar-o-5-6-e-o-sonnet-5-6.png)

_Tabela de preços de entrada e saída do Opus 5.6, do Sonnet 5.6 e do Opus 5.6 no modo rápid_

O preço coloca o Opus 5.6 exatamente na faixa do 5.5: 4 dólares por milhão de tokens na entrada e 20 na saída, com leitura de cache a 0,20 por milhão. O Sonnet 5.6 fica em 2 na entrada e 10 na saída, também sem mudança de preço por token em relação ao 5.5. Trocar de versão não encarece o token, mas isso não é o mesmo que dizer que a tarefa ficou pelo mesmo preço.

No modo rápido, o Opus 5.6 custa 8 dólares por milhão de tokens na entrada e 40 na saída, com até 2,5 vezes mais velocidade. Por ora esse modo roda no Google Cloud, nas variações gerenciada pela Anthropic e gerenciada pelo Google, e a Anthropic diz que chega à Claude Platform. Para cargas que precisam rodar nos Estados Unidos, a inferência restrita aos EUA está disponível a 1,1 vez o preço de entrada e saída.

O ponto cego do preço por token é o consumo por tarefa. Nos gráficos de capacidade contra custo do anúncio, o Sonnet 5.6 no esforço Médio pontua 47% contra 15% do 5.5, mas a um custo maior por execução: 0,59 dólar contra 0,37 dólar; no esforço Baixo ele marca 42% por 0,48 dólar. A própria Anthropic explica o efeito: para ser mais minucioso na programação, o Sonnet 5.6 puxa mais ferramentas para o contexto e custa cerca de 10% mais nos níveis padrão no Claude Code. No Opus 5.6, o esforço Médio marca 56% contra 31% do 5.5 num custo por execução igual ou menor.

Ou seja: O número que aparece na sua fatura é preço por token vezes a quantidade de tokens que o modelo decide gastar, e um modelo mais cuidadoso pode gastar mais mesmo com o preço unitário congelado. Regra prática sustentada pelo anúncio: baixar o esforço é a alavanca de custo que continua acima do modelo anterior, e comparar as duas versões exige conta por tarefa, não por token.

- Até 3 de janeiro, para clientes em planos pagos elegíveis, a Anthropic aumentou os limites de uso em até 2 vezes no período de fim de ano.

Fonte: <https://www.anthropic.com/claude/opus>

## Onde o modelo está e como chamá-lo

No app, o Opus 5.6 entra nos planos Pro, Max, Ultra e Team, e nas empresas que ativaram o acesso. A Anthropic também oferece o modelo na AWS, no Google Cloud e no Microsoft Foundry. O Sonnet 5.6, feito para o trabalho de todo dia, aparece nos apps do Claude até no plano gratuito, onde virou o modelo padrão. O acesso é largo, e o filtro acompanha cada pedido.

Quem usa o Claude por programa chama o 5.6 pelo identificador que está na tela. Na Claude Platform, os identificadores do lançamento são claude-opus-5-6 e claude-sonnet-5-6, pelos mesmos preços de token dos modelos 5.5. A documentação do modelo na plataforma é a referência para conferir identificador, contexto e disponibilidade antes de apontar um serviço de produção para a versão nova.

- No ambiente corporativo, os dois modelos vêm desligados por padrão e um administrador ativa em Organization settings > Models. Em 5 de janeiro, o acesso e os padrões de Enterprise são atualizados conforme as configurações vigentes, se o administrador não optarem por sair antes.
- Duas mudanças de comportamento valem teste antes de subir para produção: nos dois modelos, saídas estruturadas não garantem mais correspondência com o esquema e resumos de raciocínio deixam de ser transmitidos em fluxo. No Sonnet 5.6, o raciocínio agora está sempre ligado.
- Retenção de dados: O Opus 5.6 está disponível com Zero Data Retention para clientes empresariais elegíveis na Claude Platform ou por plataformas de nuvem com relação com a Anthropic ou seus parceiros. Para clientes autoatendidos da Claude Platform, há retenção: os dados ficam guardados 30 dias pela Anthropic ou pelo provedor de nuvem e depois são apagados, salvo casos limitados.

```
claude-opus-5-6
```

Fonte: <https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6>

## As 6 trocas do Opus em 2026

A política de salvaguardas chega sobre um ciclo rápido de trocas. A página oficial da Anthropic lista 6 versões do Opus lançadas em 2026, e a proteção nova apareceu no último anúncio do ano. Para quem mantém um fluxo de trabalho montado em cima de um modelo, isso significa que a ferramenta que serve o seu time muda várias vezes por ano, com descrença de comportamento junto.

- 5 de fevereiro: Opus 4.6, descrito como o modelo mais capaz da empresa até aquele momento, com novo nível de confiabilidade e precisão em programação, agentes e fluxos empresariais.
- 16 de abril: Opus 4.7, com desempenho mais forte em programação, visão e tarefas complexas em várias etapas.
- 28 de maio: Opus 4.8, mais consistente e autônomo para continuar trabalhando em tarefas longas.
- 24 de julho: Opus 5, anunciado como salto de capacidade na faixa Opus, com programação mais forte, agentes mais capazes e trabalho profissional mais preciso.
- 22 de setembro: Opus 5.5, posicionado no nível do Claude Fable 5.1 na maior parte do trabalho e com custo de execução 40% menor que o do Opus 5.
- 21 de dezembro: Opus 5.6, dia do anúncio das proteções ampliadas em biologia, criptografia e pré-treinamento de LLM.

Fonte: <https://www.anthropic.com/claude/opus>

## A cobrança por provas formais

O tema não parou no Claude. Em 2026, a conversa sobre provas formais foi para o Lean e a biblioteca Mathlib. Prova formal é uma demonstração escrita em uma linguagem que a máquina consegue verificar passo a passo: em vez de confiar no resumo de um autor, o verificador percorre cada linha. O Lean é o assistente de prova que faz essa conferência, e o Mathlib é a biblioteca de resultados já formalizados que evita refazer o caminho de baixo.

O assunto vem deixando o terreno da promessa. A cobrança por provas formais ganhou força, com matemáticos questionando OpenAI e Anthropic em seminários acadêmicos. No repositório de matemática da OpenAI, nem todos os manuscritos têm formalização em Lean.

Essa cobrança muda o padrão de prova que se aceita de uma empresa de IA: um resultado que só aparece em gráfico de benchmark é uma afirmação sobre um teste; uma demonstração formalizada é um artefato que outra pessoa pode abrir e conferir peça por peça. É por isso que a área empurra os anúncios na direção do Lean.

Para quem usa IA no trabalho, o ponto é outro, e mais imediato. A restrição que afeta a sua tarefa hoje não veio de uma norma externa nem de uma decisão judicial: vem de uma decisão de segurança da Anthropic, aplicada por filtro automático sobre os modelos. Isso significa que ela muda quando a empresa decide mudar, e que conferir o comportamento do seu fluxo a cada lançamento é o que protege a sua rotina.

Fonte: <https://www.cbg.ime.unicamp.br/GeometrIALab/en/blog/digest-november-2026/>

## O que muda para você

Imagine que a sua tarefa mais valiosa no Claude é analisar um conjunto de dados e escrever a camada de acesso ao banco que vai consumi-lo. Esse trabalho fica fora da faixa protegida: a cobertura de pesquisa em IA alcança o pré-treinamento de modelos de linguagem, não a programação nem o machine learning do dia a dia. Agora imagine que a tarefa é uma demonstração sobre inteiros, ou um exercício de teoria dos números que você usa para treinar um algoritmo. Aí você entra na lista de áreas afetadas, e a resposta pode vir de um modelo anterior ou não vir.

O que muda é o método. Escolher o modelo deixa de bastar: é preciso registrar qual versão respondeu e o que ela respondeu, com data. Um time que compara duas versões sem registrar a data e o resultado não consegue separar três coisas diferentes, o filtro que bloqueou, o modelo antigo que atendeu no lugar e o ganho real de capacidade.

O custo também muda de endereço. O preço por token do Opus 5.6 é o mesmo do 5.5, mas o Sonnet 5.6 gasta cerca de 10% mais nos níveis padrão do Claude Code porque puxa mais ferramentas para o contexto. Se o seu orçamento é por tarefa, a conta nova é: preço por token vezes tokens consumidos, medido no seu esforço escolhido, e não o número da tabela.

E muda a conversa com a área de segurança da sua empresa. Times de cibersegurança e ciências da vida podem pedir ajuste de salvaguarda nos programas de verificação da Anthropic, mas as proteções de criptografia continuam valendo mesmo para quem é aceito. Quem trabalha com criptografia aplicada tem de tratar o filtro como parte do ambiente, e não como ruído temporário.

## O que fazer hoje

O teste abaixo não exige instalar nada e separa as duas causas que hoje se confundem: proteção e capacidade.

1. Escolha a tarefa mais importante que você roda hoje no Claude, a que mais pesa no seu resultado, não a mais fácil de reproduzir. Resultado esperado: uma única tarefa, com entrada fixa, que você pode colar de novo exatamente igual.
2. Rode essa tarefa duas vezes: Uma no Opus 5.5, outra no Opus 5.6. Resultado esperado: duas respostas completas para a mesma entrada, no mesmo nível de esforço, sem reformular o pedido entre uma e outra.
3. Salve as duas respostas com a data, lado a lado. Resultado esperado: um par de arquivos ou uma linha de planilha por teste, com versão do modelo, data e texto, que você possa reler daqui a duas semanas.
4. Compare o resultado. Se vierem diferentes, a mudança é da proteção; se vierem iguais, a diferença está no modelo. Resultado esperado: uma resposta escrita para a sua tarefa, que é o que a comparação entre o teste público com salvaguardas e o system card sem salvaguardas faz em escala.
5. Se aparecer uma recusa, registre o texto exato do pedido e a data, e rode a mesma tarefa no Sonnet 5.6. Como as proteções cobrem os dois modelos, o objetivo é confirmar se o corte veio da faixa de biologia, cibersegurança, pré-treinamento de IA ou criptografia, e não de um problema pontual de instabilidade.
6. Se você é administrador de Enterprise, confirme em Organization settings > Models se os novos modelos estão ativados antes de 5 de janeiro, quando acesso e padrões são atualizados conforme a configuração vigente. Resultado esperado: o time já na versão desejada, sem mudança de padrão no meio do ciclo.
7. Se você chama o modelo por programa, atualize o identificador para claude-opus-5-6 e repita o teste pela API, conferindo também as saídas estruturadas e o streaming de resumo de raciocínio, que mudaram no lançamento.

## O que conferir

Três erros se repetem quando alguém tenta decidir com os números deste lançamento: tratar número de benchmark como promessa, esquecer em que condição ele foi medido e assumir que a proteção de hoje é a proteção do mês que vem.

- Confundação de condições: O 96,4% do system card foi medido com ferramentas e sem salvaguardas, e o 55,10% do MathArena, com salvaguardas e recusa valendo zero. Comparar os dois sem dizer isso transforma diferença de configuração em diferença de inteligência.
- Esforço importa: Salvo indicação em contrário, as notas da Anthropic são no esforço mais alto informado de cada modelo. Se você roda no Médio ou no Baixo, o número publicado não é o seu resultado, no FrontierCode 2.0, o Opus 5.6 marca 57,6% no Xhigh e 56% no Médio.
- Algumas notas são internas ou próprias: O CVE Rediscovery foi rodado com as salvaguardas de ciber e bio desligadas, o RoboDojo Sim vem de execuções da própria Anthropic com diferenças de método, e a ciência computacional de materiais é benchmark interno. Esses números não são reproduzíveis por fora.
- Recusa é um resultado, não um erro de rede: uma queda de placar pode vir só de o modelo ter parado de responder. Antes de concluir que a capacidade caiu, conte quantas recusas entraram na média.
- A resposta pode vir de outro modelo: Com o fallback, o modelo anterior respondeu a 15,2% dos pedidos no Terminal-Bench 4.1 e a 6,1% no Terminal-Bench-Science. Avalie qualidade e origem juntos.
- O fallback tem custo de segurança: Na auditoria de uso abusivo, ligar o desvio levou a ajuda séria para ciberataque de 0% para 7,3%. Menos proteção não é só mais liberdade, é outra exposição.
- Programa de verificação não abre tudo: Times de cibersegurança e ciências da vida podem obter salvaguardas ajustadas, mas as proteções de criptografia continuam valendo.
- Mudanças funcionais do lançamento: Saídas estruturadas deixam de garantir correspondência com o esquema, resumos de raciocínio não são mais transmitidos em fluxo nos dois modelos, e no Sonnet 5.6 o raciocínio está sempre ligado. Teste esses três pontos em integração que depende de formato.
- Custo por tarefa não é preço por token: O Sonnet 5.6 custa cerca de 10% mais nos níveis padrão do Claude Code e, no esforço Médio, 0,59 dólar por execução contra 0,37 do 5.5. Refaça a conta no esforço que você realmente usa.
- Estado provisório: A Anthropic afirma que as salvaguardas são conservadoras hoje, que podem impedir trabalho valioso e que espera refiná-las. Trate o comportamento de recusa como variável e repita o teste a cada anúncio.
- Depoimentos são avaliações das empresas envolvidas, nos testes da Anthropic e dos próprios clientes, e as placas citadas no anúncio foram simuladas, sem construção física. Reproduza no seu material antes de decidir.
- Retenção: Zero Data Retention só está disponível para clientes empresariais elegíveis; no autoatendimento da Claude Platform os dados ficam 30 dias com a Anthropic ou o provedor de nuvem antes de serem apagados, com exceções limitadas.

Fonte: <https://www.anthropic.com/system-cards>

## Glossário

- Token: Unidade de texto que o modelo segura de uma vez, somando documento, código e histórico.
- Janela de contexto: Volume máximo de tokens que o modelo recebe e mantém de uma só vez; no Opus 5.6 chega a 1 milhão, com resposta de até 128 mil tokens.
- Salvaguarda (filtro automático): Proteção que inspeciona o pedido antes da resposta e decide se o modelo responde, recusa ou muda de caminho.
- Fallback: Desvio de um pedido sinalizado por salvaguarda para um modelo anterior, menos potente que a linha 5.6.
- System card: Documento de segurança publicado com o lançamento, que traz testes, resultados e as decisões de proteção do modelo.
- Benchmark: Conjunto de tarefas e problemas usado para comparar modelos com pontuação; o MathArena é o benchmark de matemática citado aqui.
- Esforço (effort): nível de reflexão pedido ao modelo.
- Recusa: Quando o modelo não responde. No placar do MathArena, recusa conta como zero.
- Criptografia: O código que tranca o acesso a banco, senha e mensagem, baseado na dificuldade prática de certos problemas matemáticos.
- Teoria dos números e teoria da complexidade: ramos da matemática citados nominalmente na lista de trabalhos afetados pelas salvaguardas.
- Pré-treinamento de LLM: Etapa em que o modelo aprende a partir de grande volume de texto; é uma fatia estreita da pesquisa em IA, e não a programação comum, que a proteção alcança.
- Leitura de cache: Consulta a uma parte do contexto já guardada, cobrada a US$ 0,20 por milhão de tokens no Opus 5.6.
- Modo rápido: Variante do Opus 5.6 que roda em até 2,5 vezes mais velocidade, com preço próprio de US$ 8 e US$ 40 por milhão de tokens.
- ZDR (Zero Data Retention): Arranjo sem retenção de dados para clientes empresariais elegíveis; fora dele, a retenção é de 30 dias.
- Prova formal: Demonstração escrita em linguagem verificável por máquina, no caso, o Lean, com a biblioteca Mathlib de resultados já formalizados.
- Elo: Escala de pontuação usada no Harvey LAB 2.0, em que número maior indica melhor desempenho relativo.

## Para onde ir depois

- Leia o system card do Claude Opus 5.6 e do Sonnet 5.6, publicado em dezembro de 2026, para ver as medições de segurança por trás do filtro em https://www.anthropic.com/system-cards.
- Confirme identificador, contexto, preço e disponibilidade na documentação do modelo em https://platform.claude.com/docs/en/models/opus-5-6/overview e, para o Sonnet 5.6, em https://platform.claude.com/docs/en/models/sonnet-5-6/overview.
- Acompanhe as publicações do MathArena em https://matharena.ai/, que traz o modelo novo no dia seguinte ao lançamento e monta conjuntos mensais de problemas.
- Leia a cobertura das recusas em matemática em https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now e a página do anúncio em https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6.
- Pratique a parte de visão que não depende de permissão: peça ao 5.6 ler um gráfico denso e montar um modelo 3D, depois pedir um explicador animado, sabendo que o vídeo sairá do código que ele escreve e poderá ser re-renderizado ao mudar um número ou rótulo.
- Se o seu time trabalha com cibersegurança ou ciências da vida, avalie os programas de verificação da Anthropic para obter salvaguardas ajustadas, contando que as de criptografia continuam valendo.
- Se você tem conta Enterprise, revise Organization settings > Models antes de 5 de janeiro e registre a configuração atual, para não descobrir a mudança de padrão depois dela.
- Refaça o teste A/B da seção anterior a cada anúncio da linha Opus: com 6 versões do modelo em 2026, a comparação datada é o único histórico que separa proteção de capacidade.
- Para acompanhar o debate de provas formais em Lean e Mathlib, use o digest mensal em https://www.cbg.ime.unicamp.br/GeometrIALab/en/blog/digest-november-2026/.

## Além do vídeo

- Claude Duet: Os dois modelos estão chegando ao agente proativo da Anthropic para o trabalho de todo dia.
- Claude 3D Builds: Novo tipo de artefato em que o Claude cria e refina modelos 3D a partir de instruções do usuário, beneficiando-se das habilidades espaciais melhoradas.
- A Anthropic atualizou a constituição do Claude, o documento que descreve o caráter e o comportamento esperados dos modelos.
- Na auditoria automatizada de comportamento, Opus 5.6 e Sonnet 5.6 igualaram ou melhoraram os modelos recentes da empresa na maioria das medidas de comportamento desalinhado.
- Box: Em redigir relatórios a partir de dados, o Opus 5.6 marcou 90,6% nas avaliações da empresa, contra 86,9% do Opus 5.5; numa tarefa de orçamento de ensaio clínico, ele apresentou a estimativa esperada e depois mostrou como outra leitura da política de reembolso mudaria o total.
- Klarna: Nove investigações passadas de produção foram reprocessadas às cegas em depuração e análise de causa raiz; no esforço Médio o 5.6 superou o 5.5 nas nove, com cerca de um terço das afirmações falsas ou sem suporte, e nunca contradisse uma conclusão central.
- IGent: na tarefa de construir um runtime WebAssembly completo do zero, enquanto outros modelos testados paravam em cerca de 200 vezes de ganho, o Opus 5.6 fez um assembler JIT completo e chegou a 2.000 vezes, mantendo ritmo por 24 horas a partir de um único prompt.
- SketchPro: Na conferência de plantas de construção em busca de erros, o Opus 5.6 encontra 36% dos problemas conhecidos, contra 19% do 5.5; em comparação às cegas do mesmo estádio entre quatro modelos, o time de arquitetos escolheu o projeto do 5.6.
- AlphaSense: Em 50 perguntas de finanças, o Opus 5.6 leu 2,6 vez mais documentos e achou fontes mais recentes com cerca da metade das chamadas de modelo.
- Ode: O depoimento é de escolher o Opus 5.6 no lugar do 5.5 em design de interface 10 vezes em 10, com espaçamento melhor aplicado e menos marcas visuais típicas de IA.
- Diode: Em exemplos de projeto de PCB, o limite de capacidade subiu principalmente em layout e roteamento, com avaliação de que o modelo viraria padrão.
- Unity: Nos primeiros testes, o Opus 5.6 construiu mundos 3D interativos com mais coesão que o 5.5, incluindo uma demo imersiva em tempo real do escritório de Montreal, com interiores correspondentes às fachadas quase tijolo por tijolo.
