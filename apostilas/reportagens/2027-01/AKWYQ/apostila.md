# Claude Opus 5.6 iguala freelancer em 127 de 240 projetos

_2027-01-02 · reportagem_

O Claude Opus 5.6, lançado pela Anthropic em 21 de dezembro de 2026, igualou ou superou o freelancer humano em 127 de 240 projetos pagos, cerca de 53% do total. Esta apostila explica como o teste Remote Labor Index foi montado, onde o modelo ficou abaixo do nível profissional e quanto custa usá-lo na API. Você vai entender as salvaguardas que podem redirecionar pedidos legítimos, a diferença entre o Opus 5.6 e o Sonnet 5.6 e os usos práticos em vídeo por código, projetos 3D e conferência de documentos. Você também vai saber montar um orçamento que conta o tempo de revisar a IA e cobrar pelo projeto pronto.

## O contexto

A Anthropic publicou o Claude Opus 5.6 e o Claude Sonnet 5.6 em 21 de dezembro de 2026. Os dois modelos foram apresentados como mais inteligentes para código, análise e design, com proteções reforçadas em áreas de alto risco. O Opus 5.6 é descrito pela empresa como uma melhora substancial sobre o Opus 5.5, pelo mesmo preço. O lançamento chamou atenção menos pelos testes de laboratório e mais por um resultado em trabalho real: no placar do Remote Labor Index, o Opus 5.6 ficou igual ou melhor que o freelancer humano em 127 de 240 projetos que clientes pagaram de verdade.

A maioria dos testes de IA mede respostas a perguntas ou tarefas montadas para avaliação. O Remote Labor Index mede outra coisa: quanto do trabalho pago, daquele que alguém contrata e espera receber pronto, a IA consegue entregar sozinha. Cada projeto do teste tem um pedido real, arquivos reais e uma entrega humana que foi paga. Quando um modelo passa a competir com essa entrega, a discussão deixa de ser sobre demonstrações e passa a ser sobre contratos, prazos e preço de serviço.

O salto fica claro na sequência de resultados. No lançamento do teste, a melhor IA avaliada chegava a 2,5% dos projetos no nível profissional. O Opus 5.5, a versão anterior, chegou a 21%. O Opus 5.6 alcançou cerca de 53%. Em pouco mais de um ciclo de versões, a fatia de trabalho pago que a IA entrega no nível de um profissional saiu de quase nada para pouco mais da metade. A outra metade, porém, continua exigindo gente que saiba conferir e corrigir, e é essa parte que define como usar o modelo sem queimar um cliente.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## O modelo e o preço na API

O Claude Opus 5.6 aceita texto e imagem na entrada e gera texto na saída. A janela de contexto, que é o quanto ele consegue ler de uma vez numa conversa, chega a 1 milhão de tokens. Tokens são pedaços de palavras que formam o texto; na equivalência da Artificial Analysis, 1 milhão de tokens dá cerca de 1.500 páginas A4 em fonte Arial 12. Na prática, você pode colocar um acervo inteiro de documentos, plantas e imagens numa única conversa, sem cortar os arquivos em pedaços.

O modelo é proprietário: Os pesos, os arquivos que guardam o que ele aprendeu, não estão disponíveis para download. Você acessa o Opus 5.6 pela API da Anthropic ou pelos produtos da empresa, e não roda uma cópia na sua máquina. A Anthropic não divulgou o tamanho nem a contagem de parâmetros do modelo, segundo a Artificial Analysis.

Na API, o preço é de US$ 4 por milhão de tokens de entrada e US$ 20 por milhão de tokens de saída, o mesmo do Opus 5.5. Tokens de entrada são o que você envia (pedido, arquivos, histórico); tokens de saída são o que o modelo escreve de volta, incluindo o raciocínio interno. A taxa combinada calculada pela Artificial Analysis é de US$ 2,94 por milhão de tokens. Como a saída custa cinco vezes mais que a entrada, um modelo que escreve muito encarece a conta mesmo com o preço por token parado, e o Opus 5.6 escreve bastante, como você verá na seção de cuidados.

Fonte: <https://artificialanalysis.ai/models/claude-opus-5-6>

## O teste com 240 projetos pagos

![Projetos em que o Opus 5.6 igualou ou superou o freelancer humano, dos 240 pagos.](figuras/03-o-teste-com-240-projetos-pagos.png)

_Projetos em que o Opus 5.6 igualou ou superou o freelancer humano, dos 240 pagos._

O Remote Labor Index, da Scale, foi criado para medir quanto do trabalho remunerado a IA consegue fazer sozinha. Foram reunidos 240 projetos reais que clientes pagaram a freelancers humanos, em áreas como design de produto, arquitetura, jogos e análise de dados. A IA recebeu exatamente o mesmo pedido e os mesmos arquivos que o freelancer recebeu. Depois, pessoas compararam as duas entregas, uma a uma, e julgaram se a entrega da IA estava no nível da entrega humana ou abaixo dela.

O resultado do Opus 5.6 foi de 127 projetos igual ou melhor que o freelancer, cerca de 53% do total. Os projetos não eram tarefas rápidas: na mediana, o freelancer levava cerca de 11 horas e meia por projeto. Mediana é o valor do meio: metade dos projetos levou até esse tempo e a outra metade levou mais.

O conjunto inteiro soma mais de 6 mil horas de trabalho humano, em projetos que receberam mais de 140 mil dólares dos clientes, segundo o artigo do índice. Esses números dão a escala do que foi testado: não é um exercício de sala de aula, é uma carteira de serviços reais com preço real.

Fonte: <https://labs.scale.com/leaderboard/rli>

## Onde a IA ficou abaixo

Nos outros 113 projetos, cerca de 47% do total, o resultado do Opus 5.6 ficou abaixo do nível profissional. Esse número é o mais importante para quem vai usar o modelo em trabalho pago: se você repassar a entrega da IA sem conferir, quase metade dos seus clientes pode receber um trabalho insatisfatório. A conferência entra como etapa do processo: abrir o que a IA entregou, checar cada parte contra o pedido original e corrigir o que não bate. Esse tempo também entra na conta do projeto.

Há também tarefas em que o Opus 5.6 ficou pior que a versão anterior. Num teste independente que compara documentos, slides e planilhas feitos por IA, a nota dele caiu de 1866 para 1766 em relação ao Opus 5.5, e ele ficou atrás do Sonnet 5.6, lançado no mesmo dia. Para apresentações e relatórios, vale testar o Sonnet e comparar antes de decidir: o resultado pode ser melhor e ainda gastar menos tokens.

A leitura prática é escolher o modelo por tipo de tarefa. Visuais, plantas, sites, código e animações são o terreno forte do Opus 5.6. Documentos de escritório pedem comparação com o Sonnet 5.6. Um número agregado de 53% não diz qual será o resultado no seu projeto específico; ele diz que a revisão humana continua sendo parte do serviço, em qualquer área.

Fonte: <https://labs.scale.com/leaderboard/rli>

## Os números dos benchmarks

Benchmarks são testes padronizados que dão uma nota comparável entre modelos. A tabela do anúncio da Anthropic compara o Opus 5.6 e o Sonnet 5.6 com as versões anteriores e com concorrentes, quase sempre na configuração de esforço mais alta de cada modelo. Esforço é o quanto o modelo pensa antes de responder: níveis mais altos gastam mais tokens e tempo, e rendem notas melhores. Comparar notas sem olhar o esforço e o custo por tarefa leva a conclusões erradas.

Os itens abaixo trazem cada nota com o teste a que ela pertence. Onde a própria Anthropic avisa que a medição tem condição especial, a condição vai junto, porque ela muda o que o número permite concluir.

- Artificial Analysis Intelligence Index v5.1.1: o Opus 5.6 no esforço máximo marca 65 e fica em primeiro entre 77 modelos da página; o Opus 5.5 marcava 55 no máximo. Por esforço, o Opus 5.6 marca 65 (max), 62 (xhigh), 61 (high), 59 (medium) e 59 (low).
- No esforço Medium do mesmo índice (v5.1), o Opus 5.6 marca 59 contra 45 do Opus 5.5, com custo por tarefa menor; o Sonnet 5.6 marca 49 contra 28 do Sonnet 5.5, também mais barato por tarefa.
- FrontierCode 2.0 Main, código em repositórios reais: Opus 5.6 com 57,6% no esforço Xhigh, contra 47,3% do Opus 5.5 e 44,1% do GPT-6.3 Astra. O Sonnet 5.6 marca 52,1% (Xhigh) contra 42,2% do Sonnet 5.5.
- Terminal-Bench 4.1, uso de terminal e código: Opus 5.6 com 73,0%, contra 69,2% do Opus 5.5, 67,3% do GPT-6.3 Astra e 65,2% do Gemini 4 Neon.
- Terminal-Bench-Science 0.1, pesquisa científica em terminal: Opus 5.6 com 79,3%, contra 58,7% do Opus 5.5 e 78,9% do GPT-6.3 Astra. O Sonnet 5.6 marca 74,9% contra 59,9% do Sonnet 5.5.
- AutomationBench 1.5, fluxos de trabalho de negócios: Opus 5.6 com 63,0% contra 27,0% do Opus 5.5, mas atrás do Gemini 4 Neon, que marca 71,0%. O Sonnet 5.6 fica em 50,0%.
- BenchCAD 2.1 com ferramentas, raciocínio visual: Opus 5.6 com 91,4% contra 65,3% do Opus 5.5. É um dos maiores saltos da tabela.
- Harvey LAB 2.0, trabalho jurídico medido em Elo (sistema de pontuação de partidas, como no xadrez): Opus 5.6 com 2219 contra 2031 do Opus 5.5 e 1996 do GPT-6.3 Astra.
- HealthBench Professional (AA, raw), saúde: Opus 5.6 com 76,7% contra 71,4% do Opus 5.5 e 72,0% do GPT-6.3 Astra.
- RoboDojo Sim, robótica simulada: Opus 5.6 com 82,2% contra 39,4% do Opus 5.5. Todas as notas são de execuções da própria Anthropic, com diferenças de metodologia entre modelos descritas no system card.
- CVE Rediscovery, cibersegurança: Opus 5.6 com 91,2% contra 81,2% do Opus 5.5. É uma avaliação interna feita com as salvaguardas de cibersegurança e biologia desligadas, então não reflete o comportamento do modelo no uso normal.
- Ciência computacional de materiais: 56,6 contra 46,3 do Opus 5.5, num benchmark interno da Anthropic.
- Terminal-Bench 4.1 para o Sonnet: o Sonnet 5.6 marca 67,9% contra 68,8% do Sonnet 5.5, ou seja, ficou levemente atrás da versão anterior nesse teste específico.
- Custo por desempenho: No esforço High, o Opus 5.6 iguala a melhor pontuação do GPT-6.3 Astra no Intelligence Index (61) por cerca de um terço do custo, segundo a Anthropic.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Os testes práticos da Anthropic

Para mostrar o que as notas significam fora dos benchmarks, a Anthropic pediu ao Opus 5.6 e ao Opus 5.5 que construíssem um computador virtual capaz de rodar um sistema Linux dentro de uma aba do navegador, com 10 minutos de prazo. O Opus 5.5 respondeu que o tempo não era suficiente e não completou. O Opus 5.6 construiu um computador funcional, embora lento, em 3 de 5 tentativas. Com o prazo ampliado para 12 horas, os dois modelos conseguiram, mas o computador do Opus 5.6 iniciava em 35 segundos, contra 2 minutos do anterior.

No teste de engenharia física, os dois modelos receberam desenhos, regras e feedback para projetar uma placa de circuito que também funciona como motor elétrico, e tiveram que se adaptar quando as especificações mudaram no meio do caminho. A placa do Opus 5.6 passou em todas as verificações em 3 de 5 tentativas; nas outras duas, faltou apenas uma verificação. A do Opus 5.5 tinha conexões faltando e nunca passou em tudo. As placas foram simuladas e não construídas na realidade; as mensagens após a primeira foram escritas para o vídeo de demonstração e as revisões de projeto foram automatizadas.

Na área de segurança, clientes do Cyber Verification Program, o programa de verificação da Anthropic, relataram que o Opus 5.6 ficou no mesmo nível ou acima do Claude Mythos 5.2 para encontrar vulnerabilidades de software, e em alguns casos achou bugs novos em código que o Mythos 5.2 já tinha checado. Esse acesso é restrito a clientes aprovados do programa, não ao público geral.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Sonnet 5.6 e o que muda no claude.ai

O Claude Sonnet 5.6 foi lançado junto com o Opus e tem o mesmo preço por token do Sonnet 5.5. Em tarefas que não exigem o nível do Opus, ele custa metade por token, o que o torna a escolha padrão para volume alto de trabalho. A Anthropic o descreve como mais confiável em trabalho de grande volume, e testadores iniciais acharam as respostas dele mais claras e fáceis de ler que as do Sonnet 5.5. No claude.ai, ele passou a ser o modelo padrão do plano gratuito.

Há uma pegadinha de custo no Claude Code, a ferramenta de programação da empresa: no nível de esforço padrão, o Sonnet 5.6 custa cerca de 10% mais que o 5.5, porque puxa mais ferramentas para o contexto e gera mais tokens. Para uso sensível a custo, baixar o esforço para Low reduz a conta e ainda entrega resultado melhor que o Sonnet 5.5. No FrontierCode, por exemplo, o esforço Medium do Sonnet 5.6 marca 47% por US$ 0,59 por execução, contra 15% por US$ 0,37 do 5.5; no Low, marca 42% por US$ 0,48.

Os dois modelos estão sendo liberados no Claude Duet, o agente proativo da empresa para trabalho do dia a dia. As habilidades espaciais melhoradas alimentam o Claude 3D Builds, um novo tipo de artefato em que o Claude cria e refina modelos 3D a partir de instruções. Para o período de festas, a Anthropic aumentou os limites de uso em até 2x para clientes de planos pagos elegíveis, de 21 de dezembro a 3 de janeiro.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Salvaguardas: o que pode ser bloqueado

A Anthropic segurou a liberação geral do Opus 5.6 para reforçar proteções, em vista das capacidades do modelo. As salvaguardas cobrem biologia, cibersegurança, criptografia e uma fatia estreita de pesquisa em IA, especificamente pré-treino de LLM, e não programação do dia a dia nem machine learning comum. Em boa parte dos casos, o pedido flagged não é simplesmente recusado: ele é redirecionado para um modelo anterior, que responde com menos capacidade.

A empresa admite que as salvaguardas atuais são conservadoras e podem impedir usuários de fazer trabalho valioso. A posição declarada é começar restrito demais e afrouxar conforme os falsos positivos forem reduzidos, em vez de arriscar uso indevido. Um dos primeiros testadores, citado no anúncio, relatou mais falsos positivos. Se o seu trabalho toca nessas áreas, um pedido legítimo pode receber a resposta de um modelo mais fraco sem aviso claro de que isso aconteceu.

Na auditoria automatizada de comportamento, o Opus 5.6 e o Sonnet 5.6 igualaram ou melhoraram os modelos recentes da empresa na maioria das medidas de comportamento desalinhado. Os testes completos de segurança e alinhamento estão no system card dos dois modelos, e a Anthropic também atualizou a constituição do Claude, o documento que descreve a visão da empresa para o comportamento dos modelos.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Vídeo e animação feitos por código

O Opus 5.6 não é um modelo de imagem ou vídeo: quando ele produz uma animação, faz isso escrevendo software que gera as imagens, e não gerando pixels diretamente. Essa diferença muda o fluxo de trabalho. Num vídeo gerado por IA de imagem, trocar uma palavra ou um detalhe exige gerar tudo de novo, e o resultado pode sair diferente. Num vídeo feito por código, você troca só aquele trecho e o resto permanece idêntico.

O custo dessa abordagem é tempo. A própria Anthropic mostrou uma animação de 10 segundos de um dinossauro andando numa floresta que levou 32 horas de trabalho, com cerca de 40 comentários no meio do caminho apontando o que melhorar. Em outro teste, uma animação de 10 segundos levou 34 minutos e custou cerca de 4 dólares. O primeiro resultado dificilmente sai pronto; a iteração faz parte do processo.

Exemplo: Uma imobiliária precisa do mesmo vídeo de apresentação para 50 imóveis, mudando só a foto, o preço e o bairro. Com o vídeo montado em código, você constrói a estrutura uma vez e troca os dados de cada imóvel, entregando os 50 sem regenerar nada. O mesmo raciocínio vale para vídeos de produto de um e-commerce, em que a marca e a identidade visual são fixas e só o link, as fotos e as especificações mudam.

## Da planta ao orçamento e ao modelo 3D

Num teste de orçamento de obra, receberam o modelo 12 páginas de desenho da reforma de um prédio antigo da Filadélfia, junto com o pedido de proposta. Ele devolveu uma página com o prédio em 3D de um lado e a planilha do orçamento do outro: clicar numa linha da planilha acende a parte correspondente do prédio. Os avaliadores conferiram 31 itens entre quantidades, portas e janelas, e o modelo acertou os 31 nas 5 vezes que o teste foi feito. O Opus 5.5, no mesmo teste, errou a leitura de algumas medidas e entregou resultados errados.

Uma frase do pedido fez diferença: pedir que o modelo aponte também o que não bate nos desenhos recebidos. Assim ele não só calcula o que você pediu, mas confere a qualidade dos arquivos que você entregou, apontando inconsistências na planta antes de virarem erro de orçamento. Para quem vive de orçamento, como empreiteiros, pintores e instaladores, isso ataca dois problemas caros: a demora de uma semana para responder e o orçamento errado que vira trabalho de graça. O preço de cada item continua sendo de quem conhece a obra.

O 3D Builds leva o mesmo raciocínio a objetos físicos: você descreve um objeto ou manda um desenho e recebe o projeto para construir ou imprimir em 3D. Num caso relatado, um rascunho de sapateira feito no papel virou um banco reforçado depois que o modelo perguntou se alguém sentaria nela para calçar o sapato; vieram junto teste de peso, sugestão de fixação na parede para não tombar, lista de compras, medida de cada corte e montagem passo a passo. Para tudo que é físico, use o modelo para chegar mais rápido ao projeto e revise tudo antes de construir.

```
Me fala também o que nos desenhos não bate
```

## Conferência de documentos e pesquisa com dados públicos

Num teste com gabarito, juntaram o orçamento, o pedido, a entrega e a nota fiscal da mesma compra e plantaram 7 erros, como garantia menor que a combinada e número de pedido trocado. O Opus 5.6 achou os 7 em 28 segundos e recalculou o total: a nota cobrava quase 4% a mais. Tão útil quanto achar os erros foi o que ele não fez: havia dois números que só pareciam errados, e o modelo explicou por que estavam certos. Empresas que pagam dezenas de notas por mês, como condomínios, restaurantes e construtoras, podem usar essa conferência cruzada como auditoria; quem vende pode conferir a própria proposta antes de enviar.

A pesquisa com dados públicos é outro uso de fôlego. A Receita Federal publica de graça a base de CNPJ, com data de abertura, atividade, endereço e situação da empresa. Com o modelo lendo essa base, dá para responder perguntas como quantas barbearias abriram e quantas fecharam em cada bairro de uma cidade nos últimos 5 anos; num teste com Belo Horizonte, a resposta veio com um artefato interativo mostrando bairro a bairro. Quem vai abrir um negócio físico ou comprar uma franquia paga caro para não errar o ponto, e esse tipo de análise pode virar consultoria.

Nos dois casos, o pedido que funciona tem a mesma estrutura: mostrar o conteúdo em vez de só descrever, dizer o que conta como resultado correto e pedir que o modelo procure erros no que você mandou. Essa estrutura vale para qualquer tarefa de conferência, não só para notas fiscais.

## Como funciona na prática

![O fluxo prático: enviar o material, receber a primeira versão, revisar e corrigir.](figuras/12-como-funciona-na-pratica.png)

_O fluxo prático: enviar o material, receber a primeira versão, revisar e corrigir._

Imagine que você trabalha com análise de dados, uma das áreas do Remote Labor Index, e um cliente manda o pedido com os arquivos. Você envia ao Opus 5.6 exatamente esse material: o pedido original, as planilhas, as imagens. O modelo devolve a primeira versão da entrega. Pelo resultado do teste, há pouco mais de metade de chance de ela já estar no nível profissional, e o restante exige correção; como você não sabe em qual metade o seu projeto caiu, a revisão acontece sempre.

A revisão é abrir a entrega e checar cada parte contra o pedido: os números fecham, os gráficos respondem ao que foi perguntado, o formato é o combinado. O que não bate, você corrige, porque escolheu uma área que entende. Só depois disso a entrega vai ao cliente.

Na hora de cobrar, o cálculo muda de base. Na mediana do teste, o freelancer humano levava cerca de 11 horas e meia por projeto; com a IA fazendo a primeira versão, o seu tempo passa a ser o de pedir, revisar e corrigir. Quem cobra por hora tende a receber menos quando a entrega fica mais rápida. Quem cobra pelo projeto pronto fica com essa diferença, e por isso o orçamento precisa embutir o tempo de revisão como etapa do trabalho, não como imprevisto.

Fonte: <https://labs.scale.com/leaderboard/rli>

## Linha do tempo

- No lançamento do Remote Labor Index, a melhor IA avaliada chegava a 2,5% dos projetos no nível profissional.
- Com o Claude Opus 5.5, o índice chegou a 21% dos projetos no nível profissional.
- 21 de dezembro de 2026: a Anthropic publica o Claude Opus 5.6 e o Claude Sonnet 5.6; no placar do Remote Labor Index, o Opus 5.6 marca 127 de 240 projetos, cerca de 53%.
- 21 de dezembro de 2026 a 3 de janeiro: limites de uso aumentados em até 2x para clientes de planos pagos elegíveis.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Quem ganha e quem perde

Quem cobra pelo projeto pronto e domina a área do trabalho fica com a diferença de produtividade: a primeira versão sai em uma fração do tempo humano, e o valor pago pelo resultado entregue permanece. Esse profissional precisa saber revisar, porque é a revisão que separa a entrega boa dos 113 casos que ficaram abaixo do nível profissional no teste.

Quem cobra por hora tende a receber menos à medida que a entrega fica mais rápida, e quem repassa a saída da IA sem conferir arrisca entregar trabalho insatisfatório a quase metade dos clientes. A escolha da área importa: é no campo que você já entende minimamente que você percebe o erro e consegue corrigir.

Usuários do plano gratuito do claude.ai ganham o Sonnet 5.6 como modelo padrão, com capacidade próxima da fronteira sem pagar. Do outro lado, profissionais cujas tarefas tocam biologia, cibersegurança, criptografia ou pré-treino de LLM podem ter pedidos legítimos redirecionados para modelos anteriores enquanto as salvaguardas estiverem conservadoras.

Fonte: <https://labs.scale.com/leaderboard/rli>

## O que ainda não se sabe

- O resultado de 53% é agregado: ele não diz em qual metade cai o seu projeto, por isso a revisão humana entra antes de qualquer entrega ao cliente.
- A mediana de cerca de 11 horas e meia não é média: metade dos projetos levou mais que isso, e multiplicar a mediana pelo número de projetos não dá o total de horas.
- O Opus 5.6 é lento por tarefa: na Artificial Analysis, leva 27,3 minutos por tarefa do Intelligence Index, contra mediana de 8,3 minutos de modelos comparáveis, com 139,73 segundos até o primeiro token e velocidade de saída de 122 tokens por segundo.
- Ele também é verboso: Cerca de 200 mil tokens de saída por tarefa do índice, contra mediana de 57 mil. Como a saída custa US$ 20 por milhão de tokens, a conta cresce com o tamanho da resposta.
- O custo médio de US$ 11,54 por tarefa medido pela Artificial Analysis vale para as tarefas do Intelligence Index, não para o seu projeto; o seu custo depende dos arquivos enviados e do tamanho da resposta.
- As notas do RoboDojo Sim são de execuções da própria Anthropic, com metodologia diferente entre modelos; o CVE Rediscovery foi medido com salvaguardas de cibersegurança e biologia desligadas; o teste de materiais é um benchmark interno. Nenhum dos três descreve o comportamento no uso normal por si só.
- No teste da placa que vira motor, as placas foram simuladas e nunca construídas, as mensagens após a primeira foram escritas para o vídeo e as revisões foram automatizadas; para projetos físicos, revise tudo antes de construir.
- As salvaguardas são conservadoras e podem redirecionar trabalho legítimo para um modelo anterior; um testador inicial relatou mais falsos positivos.
- A Anthropic não divulgou o tamanho nem a contagem de parâmetros do Opus 5.6, segundo a Artificial Analysis.
- Em documentos, slides e planilhas, um teste independente apontou queda de 1866 para 1766 em relação ao Opus 5.5, com o Sonnet 5.6 na frente; compare os dois modelos antes de fixar o Opus para tudo.

Fonte: <https://artificialanalysis.ai/models/claude-opus-5-6>

## O que você pode fazer

1. Escolha uma área de trabalho que você já entende minimamente; é nela que você vai perceber o que está errado na entrega da IA e conseguir corrigir.
2. Envie ao Opus 5.6 o conteúdo visual em vez de só descrever: print, foto, rabisco, planta ou vídeo do que você quer, junto com o pedido; o modelo melhorou justamente na leitura de imagens.
3. Diga no pedido como o trabalho será avaliado, o que conta como resultado certo para você; o modelo consegue conferir o próprio trabalho quando sabe o critério.
4. Acrescente ao final do pedido a frase abaixo, para o modelo procurar erros também no conteúdo que você enviou; o resultado esperado é uma lista do que não bate, além da entrega.
5. Peça a primeira versão e revise cada parte contra o pedido original antes de entregar; espere corrigir, porque 113 dos 240 projetos do teste ficaram abaixo do nível profissional.
6. Coloque no orçamento o tempo de pedir, revisar e corrigir, e cobre pelo projeto pronto; assim a rapidez da IA vira margem sua, não desconto do cliente.
7. Para apresentações e relatórios, rode a mesma tarefa no Sonnet 5.6 e compare com o Opus antes de decidir; no teste de documentos o Sonnet ficou na frente e custa metade por token.
8. Se quiser acompanhar de perto, trabalhe numa cópia dos arquivos e escreva no pedido em que momento o modelo deve parar e mostrar ou perguntar como seguir.
9. Para móveis e peças do 3D Builds, use o projeto gerado como ponto de partida e revise medidas e estrutura antes de construir ou imprimir.
10. Aproveite os limites de uso em até 2x dos planos pagos elegíveis, válidos de 21 de dezembro a 3 de janeiro, para testar tarefas suas de verdade nesse período.

```
Me fala também o que está errado e o que não bate aqui.
```

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Glossário

- Token: Pedaço de palavra que o modelo usa para ler e escrever; o preço da API é contado por milhão de tokens.
- Janela de contexto: Quantidade máxima de material que o modelo consegue considerar de uma vez; a do Opus 5.6 é de 1 milhão de tokens.
- Tokens de entrada e saída: entrada é o que você envia (pedido, arquivos, histórico); saída é o que o modelo escreve de volta, e custa mais caro.
- API: Interface pela qual programas chamam o modelo diretamente, pagando por uso, sem passar pelo chat.
- Modelo proprietário: Modelo cujos pesos não são públicos; você usa o serviço da empresa, não uma cópia local.
- Pesos: Os arquivos numéricos que guardam o que o modelo aprendeu no treinamento.
- Mediana: O valor do meio de uma lista ordenada; metade dos itens fica abaixo dele e metade acima.
- Benchmark: Teste padronizado que dá nota comparável entre modelos em uma tarefa específica.
- Elo: Sistema de pontuação por confrontos, como no xadrez; usado no teste jurídico Harvey LAB.
- Nível de esforço: Configuração de quanto o modelo pensa antes de responder; mais esforço custa mais tokens e tempo.
- Salvaguardas: Proteções que recusam ou redirecionam pedidos em áreas de risco, como biologia e cibersegurança.
- Agente: Modo de uso em que o modelo executa uma sequência de ações com ferramentas, em vez de só responder texto.
- LLM: Grande modelo de linguagem, o tipo de modelo de IA que gera texto a partir de texto e imagem.
- Prompt: O pedido que você escreve para o modelo, incluindo instruções e material.
- System card: Documento técnico em que a empresa publica os testes de segurança e capacidade de um modelo.

## Para onde ir depois

- Pegue um projeto pequeno de uma área que você domina, peça a primeira versão ao Opus 5.6 e cronometre o tempo de revisão; esse número é a base do seu novo orçamento.
- Rode a mesma tarefa de documento ou apresentação no Sonnet 5.6 e compare qualidade e custo com o Opus antes de padronizar.
- Acompanhe o placar do Remote Labor Index em https://labs.scale.com/leaderboard/rli para ver como os próximos modelos evoluem nos 240 projetos.
- Leia o anúncio oficial em https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 e o system card dos modelos para entender as salvaguardas que afetam a sua área.
- Se o seu trabalho envolve plantas, notas ou relatórios, monte um pedido com material visual, critério de avaliação e checagem de erros, e reutilize essa estrutura nas próximas tarefas.

Fonte: <https://labs.scale.com/leaderboard/rli>

## Além do vídeo

- Num teste de quebra-cabeça de 144 peças montado com o mouse, o Opus 5.6 completou as 5 tentativas, entre 13 e 17 minutos cada; o Opus 5.5 não terminou nenhuma.
- Uma recriação de Manhattan para pedalar no navegador usou mais de 100 agentes trabalhando juntos, com um agente ciclista criado só para testar; uma dupla recebeu a instrução 'deixe mais rápido' e a espera para começar a pedalar caiu de 48 segundos para menos de 20.
- Um professor de Wharton deixou o Opus 5.6 rodando uma noite: o modelo baixou 245 GB de registros públicos do Reino Unido e cruzou 8,7 milhões de empresários com 11 milhões de empresas; a conclusão foi que o fundador pesa mais no começo do negócio e sua marca permanece depois da saída.
- A Stripe usou o modelo numa ferramenta interna e o carregamento caiu de 4,5 segundos para 1,3 segundo.
- Num sistema que levava 4 segundos para converter um texto, o Opus 5.6 derrubou o tempo para 0,03 segundo e acertou a causa nas 5 tentativas; o Opus 5.5 acertou em 2.
- Um app de assinatura de marmita desenhado à mão, com 3 telas e regras escritas no canto, virou protótipo funcionando em 55 segundos, com as regras do desenho respeitadas; ainda faltavam banco de dados, login e segurança.
- Num laudo de eletrônica, o modelo mediu 21 pontos de uma placa, desconfiou de uma leitura de 1,99 volts, mediu de novo e obteve 3,27 volts, captando o erro da medição.
- Um pedido de site de padaria com cardápio e encomenda voltou com 5 variações de design e um botão para alternar entre elas.
- Um professor transformou a transcrição de uma conversa em voz alta numa plataforma que conversa com cada aluno sobre o projeto toda semana e, antes da aula, resume onde os 72 alunos da turma travaram.
- Jogos feitos só com código rodam direto no navegador: um de surf ficou pronto em uma hora; outro, de snowboard, é controlado pela webcam com a inclinação do corpo.
- Uma animação explicando o caminho de um pagamento do celular até a conta da loja saiu em 2 minutos, com 11 passos e botões de pausar e voltar.
- Uma empresa de impressão 3D desenhou um apito dentro do modelo, imprimiu na mesma tarde e o apito funcionou.
