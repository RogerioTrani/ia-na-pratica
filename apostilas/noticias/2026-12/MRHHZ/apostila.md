# Você descreve, o Claude monta as engrenagens sem motor

_2026-12-23 · noticia_

A Anthropic lançou em 21 de dezembro de 2026 o Claude Opus 5.6 e o Claude Sonnet 5.6, e junto veio o Claude 3D Builds, um novo tipo de artefato em que você descreve um objeto em texto e o Claude monta a peça com engrenagens e partes móveis dentro da conversa. Nesta apostila você entende o que mudou nos dois modelos, o que é o 3D Builds, como habilitar e pedir o primeiro desenho, o que os números de benchmark realmente provam e o que não provam. Você também sai sabendo onde cada modelo está disponível, quanto custa na API, como exportar o arquivo em STL, 3MF ou STEP e o que conferir antes de mandar imprimir. No fim há os passos para o primeiro teste, as armadilhas que mais-customizam esse tipo de projeto e um glossário para os termos técnicos.

## O fato

![Opus 5.5 e Sonnet 5.5 em setembro; Opus 5.6 e Sonnet 5.6 em 21 de dezembro de 2026.](figuras/01-o-fato.png)

_Opus 5.5 e Sonnet 5.5 em setembro; Opus 5.6 e Sonnet 5.6 em 21 de dezembro de 2026._

A Anthropic anunciou em 21 de dezembro de 2026 o Claude Opus 5.6 e o Claude Sonnet 5.6, dois modelos sucessores diretos do Opus 5.5 e do Sonnet 5.5, que chegaram antes: o Opus 5.5 em 22 de setembro de 2026 e o Sonnet 5.5 em 28 de setembro de 2026. Na mesma leva de lançamento, a empresa trouxe o Claude 3D Builds, um novo tipo de artefato que cria e refina modelos tridimensionais a partir de instruções em texto.

A Anthropic descreve os dois modelos como mais inteligentes para programação, análise e trabalho de design, com salvaguardas reforçadas em áreas de alto risco. O Opus 5.6 sai pelo mesmo preço do Opus 5.5, e o Sonnet 5.6 mantém o mesmo preço por token do Sonnet 5.5. No plano Free do claude.ai, o Sonnet 5.6 passou a ser o modelo padrão.

Tudo o que segue vem da página oficial do anúncio, da documentação oficial do Claude 3D Builds e da cobertura da imprensa especializada sobre o lançamento.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Por que isso importa

Os modelos de linguagem sempre foram bons em texto e código, e mais fracos em tudo que tem forma, posição e encaixe no mundo físico. Ler um gráfico denso, entender como uma peça entra em outra, olhar um diagrama e dizer por que ele não fecha: essas tarefas exigem algo diferente de saber escrever bem. É exatamente essa faixa de capacidade que a Anthropic diz ter melhorado no Opus 5.6 e no Sonnet 5.6.

A empresa atribui o avanço a duas capacidades concretas: visão computacional, que é a parte que lê e interpreta imagens, e percepção espacial, que é entender como as peças se relacionam no espaço. Segundo a Anthropic, essas duas capacidades também sustentam simulações, animações e interfaces de sites e aplicativos, ou seja, o ganho não serve só para imprimir peças: ele aparece em qualquer tarefa em que o modelo precisa olhar uma tela, um chart ou um desenho e raciocinar sobre a posição das coisas nele.

O Claude 3D Builds é a consequência mais visível desse pacote. Ele transforma o modelo em algo que desenha: você escreve o que quer, ele devolve a peça montada, com partes móveis, e dá para refinar e exportar. É o tipo de resultado que até pouco tempo exigia programa de modelagem 3D e conhecimento de mecânica, e agora começa por uma frase digitada numa conversa.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## O que é o Claude 3D Builds

O Claude 3D Builds é um artefato dentro da conversa, não um programa separado. Você descreve o objeto em texto, o Claude monta a peça na própria conversa, com engrenagens e partes móveis, e vai refinando conforme o que você pede. Depois dá para editar, compartilhar e exportar o arquivo para fabricação ou impressão em 3D. A ferramenta também aceita projetos mais elaborados, com componentes mecânicos.

O lançamento está em beta para os planos Pro, Max e Ultra, e funciona na web, no aplicativo de desktop e nos aplicativos para iOS e Android. No iPhone, iPad ou Safari, a documentação pede iOS ou Safari 26.2 ou posterior. O endereço direto para abrir a ferramenta é https://claude.ai/new/3d-builds.

Um ponto que o guia oficial destaca: Cada desenho consome mais da sua cota de uso do que um chat típico. Isso importa porque peças 3D geram vários ciclos de ajuste na conversa, e cada pedido de correção volta a consumir limite. Quem está perto do teto do plano deve esperar gastar mais rápido do que num uso comum.

Fonte: <https://support.claude.com/en/articles/19151300>

## Os arquivos que saem de lá: STL, 3MF e STEP

Exportar é entregar o desenho, não fabricar a peça. A documentação do 3D Builds lista três formatos, e cada um tem um papel diferente. Saber escolher evita o erro clássico de pedir o formato errado para o que você pretende fazer.

O STL carrega a geometria da peça, a forma em si. O 3MF serve para impressão e leva junto configurações e cores. O STEP é o formato de CAD, usado em trabalho de engenharia. A documentação registra duas limitações do STEP: ele não preserva o histórico paramétrico, ou seja, não guarda a sequência de operações que criou a peça, e algumas malhas não podem ser exportadas nesse formato.

Nenhum desses formatos transforma um arquivo bom em uma peça que funciona. A simulação mostra o movimento na tela; ela não mede resistência de material, folga real de impressão nem se a peça aguenta o peso que você vai colocar nela. Essa distância entre desenho e objeto físico é a parte que exige revisão humana.

- STL: Geometria da peça.
- 3MF: impressão, com configurações e cores.
- STEP: CAD; não preserva o histórico paramétrico e algumas malhas não podem ser exportadas nesse formato.

Fonte: <https://support.claude.com/en/articles/19151300>

## Visão computacional e percepção espacial: por que as engrenagens batem

Uma peça com engrenagens só se move na simulação se o modelo entender que o dente de uma roda precisa entrar no vão do dente da outra, com a distância e o tamanho certos. Não basta descrever o desenho: é preciso calcular o encaixe. É isso que a Anthropic chama de percepção espacial, e é o que a visão computacional ajuda a checar, porque o modelo olha o que gerou e compara com o que foi pedido.

A empresa liga essas duas capacidades a um conjunto de usos: simulações, animações, interfaces de sites e aplicativos, leitura de gráficos e documentos densos e produção de modelos 3D. O mesmo progresso que melhora uma peça com engrenagens melhora a leitura de um painel cheio de números, por exemplo.

Uma distinção que vale a pena ficar clara: O Opus 5.6 não é um modelo de imagem ou de vídeo. Ele não foi treinado para gerar mídia diretamente; quando apresenta uma imagem ou um vídeo, faz isso escrevendo um software que produz o arquivo final. Ou seja, o resultado visual vem de código, não de um gerador de mídia nativo. Isso muda a expectativa: o modelo escreve o programa que monta o visual, em vez de gerar uma imagem pronta que você pede e recebe.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## O unicórnio da demonstração e o que ele não prova

A demonstração oficial mostra um unicórnio alado montado em engrenagens, sem motor: as pernas e as asas se mexem quando você empurra o brinquedo. Ele não se move sozinho, porque não há fonte de energia dentro dele; o movimento vem do empurrão transmitido pela mecânica de engrenagens. O projeto foi desenhado para ser compatível com uma impressora 3D doméstica.

Esse unicórnio específico foi projetado com o Claude 3D Builds e o Fable 5.2, não com o Opus 5.6 nem com o Sonnet 5.6. Vale separar as coisas: a demonstração mostra o que o artefato faz e o que a linha de modelos entrega; ela não é um teste do 5.6.

E o que ela não prova: É uma demonstração de projeto feita pelo próprio fabricante. Não há impressão nem validação física independente por trás do vídeo. Um movimento correto na simulação mostra que a lógica das engrenagens faz sentido; não mostra que a peça impressa vai girar no seu equipamento com o seu filamento e a sua calibração.

Fonte: <https://claude.com/resources/articles/claude-3d-builds>

## Os números

![BenchCAD 2.1 (com ferramentas): Opus 5.6 91,4%, Fable 5.2 83,5%, Opus 5.5 65,3%.](figuras/07-os-numeros.png)

_BenchCAD 2.1 (com ferramentas): Opus 5.6 91,4%, Fable 5.2 83,5%, Opus 5.5 65,3%._

Todos os resultados abaixo são da própria Anthropic e, salvo indicação, foram obtidos na configuração de esforço mais alta de cada modelo. Benchmark é uma prova padronizada: mede uma faixa de capacidade, não o desempenho geral do modelo no seu uso.

- BenchCAD 2.1 (com ferramentas), raciocínio visual: Opus 5.6 faz 91,4%, contra 65,3% do Opus 5.5 e 83,5% do Fable 5.2. Na tabela do outro grupo, o Sonnet 5.6 marca 82,0%, contra 60,9% do Sonnet 5.5 e 73,1% do GPT-6.2 Sol. É o número ligado à faixa de peças e desenho técnico; não é taxa universal de sucesso de fabricação.
- FrontierCode 2.0 Main, programação agêntica: Opus 5.6 faz 57,6% (Xhigh effort), contra 47,3% do Opus 5.5, 50,2% do Fable 5.2, 44,1% do GPT-6.3 Astra e 46,2% do Gemini 4 Neon. O Sonnet 5.6 faz 52,1%, contra 42,2% do Sonnet 5.5.
- Terminal-Bench 4.1: Opus 5.6 faz 73,0%, contra 69,2% do Opus 5.5. O Sonnet 5.6 faz 67,9% e fica abaixo do Sonnet 5.5, que marca 68,8%: neste teste específico a versão nova não avançou.
- Terminal-Bench-Science 0.1: Opus 5.6 faz 79,3%, contra 58,7% do Opus 5.5. O Sonnet 5.6 faz 74,9%, contra 59,9% do Sonnet 5.5.
- Harvey LAB 2.0, trabalho jurídico, medido em Elo: Opus 5.6 marca 2219, contra 2031 do Opus 5.5 e 2132 do Fable 5.2. O Sonnet 5.6 marca 2109, contra 2029 do Sonnet 5.5.
- AA Intelligence Index v5.1, índice geral de inteligência: Opus 5.6 faz 65, contra 55 do Opus 5.5. O Sonnet 5.6 faz 59, que fica abaixo do GPT-6.3 Astra (61) e empata com o Gemini 4 Neon (59).
- AutomationBench 1.5, fluxos de trabalho automatizados: Opus 5.6 faz 63,0%, atrás do Gemini 4 Neon, que marca 71,0%. O Sonnet 5.6 faz 50,0%, contra 35,0% do Sonnet 5.5.
- HealthBench Professional (AA, raw): Opus 5.6 faz 76,7%, contra 71,4% do Opus 5.5. O Sonnet 5.6 faz 76,1%, contra 70,8% do Sonnet 5.5.
- RoboDojo Sim: Opus 5.6 faz 82,2%, contra 39,4% do Opus 5.5; o Sonnet 5.6 faz 59,6%, contra 37,6% do Sonnet 5.5. A própria Anthropic anota que todos os scores vêm de execuções feitas pela empresa.
- CVE Rediscovery, cibersegurança: Opus 5.6 marca 91,2% e o Sonnet 5.6, 85,6%. Essa avaliação interna foi rodada com as salvaguardas de cyber e bio desligadas, então não descreve o comportamento do produto com as proteções ativas.
- Bench interno de computational materials science: Opus 5.6 faz 56,6, contra 46,3 do Opus 5.5; o Sonnet 5.6 faz 45,5, contra 41,2 do Sonnet 5.5. Por ser interno, não há como comparar com concorrentes.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Onde os modelos estão e quanto custam

Os dois modelos estão nas superfícies pagas do Claude e na Claude Platform, além das plataformas parceiras AWS, Google Cloud e Microsoft Foundry. O Sonnet 5.6 é o modelo padrão no plano Free. A atenção aqui é não confundir as coisas: o anúncio dos modelos não significa que o artefato 3D Builds esteja disponível em todos os provedores ou planos; o 3D Builds é beta para Pro, Max e Ultra.

Para quem paga, a Anthropic ampliou temporariamente os limites de uso em até duas vezes. A janela vale para contas elegíveis Pro, Max, Ultra, Team e Enterprise por assento, criadas antes de 21 de dezembro de 2026 às 10h do Pacífico, e vai até 3 de janeiro de 2027 às 16h do Pacífico, que são 21h em horário de Brasília. Isso oferece mais margem por um período, para um recorte de contas, sem tráfego ilimitado nem redução de preço.

Na API, o Opus 5.6 custa US$ 4 por milhão de tokens de entrada e US$ 20 por milhão de tokens de saída. O Sonnet 5.6 custa US$ 2 e US$ 10, respectivamente, e a Anthropic afirma que ele custa metade por token do Opus 5.6 no trabalho do dia a dia. São preços por uso de API, não mensalidade de assinatura, e não servem de orçamento fechado para um projeto 3D: o custo depende de quantos ciclos de conversa você faz.

- Opus 5.6 na API: US$ 4 por milhão de tokens de entrada e US$ 20 por milhão de tokens de saída.
- Sonnet 5.6 na API: US$ 2 por milhão de tokens de entrada e US$ 10 por milhão de tokens de saída.
- Superfícies: Claude, Claude Platform, AWS, Google Cloud e Microsoft Foundry.
- Plano Free no claude.ai: Sonnet 5.6 como modelo padrão.
- Limites ampliados em até duas vezes para contas elegíveis Pro, Max, Ultra, Team e Enterprise por assento, de 21 de dezembro de 2026 até 3 de janeiro de 2027 às 16h do Pacífico.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Salvaguardas adicionais para usos de alto risco

O lançamento veio acompanhado de salvaguardas adicionais para usos de alto risco. A Anthropic diz que segurou o lançamento geral do Opus 5.6 para reforçar algumas dessas proteções, à luz das capacidades do modelo, e descreve as salvaguardas como conservadoras neste momento. A empresa reconhece que elas podem impedir trabalho valioso de alguns usuários e diz que pretende estreitá-las aos poucos, conforme reduz os bloqueios indevidos.

Na prática, isso significa que alguns pedidos podem não ser atendidos como você esperava, e a própria empresa trata o filtro como mais rígido hoje do que ela quer que ele seja no futuro. Para quem usa o modelo em trabalho técnico, o ponto prático é simples: se uma solicitação legítima for recusada, o comportamento esperado é ajustar a formulação do pedido ou falar com a empresa, não contornar a proteção.

A empresa também relata que, na auditoria comportamental automatizada, o Opus 5.6 e o Sonnet 5.6 igualaram ou melhoraram os modelos recentes na maior parte das medidas de comportamento desalinhado, e publicou a série completa de testes de segurança pré-lançamento no System Card dos dois modelos. Atualizou a constituição do Claude, o documento que descreve a visão da empresa sobre o comportamento dos modelos. Vale registrar que essa auditoria é automatizada e feita pela própria Anthropic.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## O que a Unity mostrou em Montreal

Antes do lançamento, a Unity Technologies, empresa dos motores de jogos, entrou entre os primeiros testadores do Opus 5.6. Quem conta é Maxime Plantady, principal engenheiro de IA da empresa: ele descreve uma demonstração interativa do próprio escritório em Montreal e dos arredores, feita a partir de uma versão preliminar do modelo.

Segundo o relato, o modelo cruzou informações de várias fontes e fez ajustes sucessivos até a cena rodar ao vivo, em tempo real. É um exemplo útil para entender o tipo de tarefa que a capacidade visual e espacial melhora: montar uma cena interativa exige ler material de origens diferentes e corrigir a representação até ela bater com o que se vê.

O recorte importa. Trata-se de um depoimento de teste preliminar, feito antes do lançamento, e não de uma validação física independente nem de um benchmark reproduzido por terceiros. Serve como indicação de capacidade, não como prova.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Testes que a Anthropic mostrou na prática

Além dos benchmarks, a empresa descreveu testes próprios que dão ideia do que mudou no comportamento do Opus 5.6. No primeiro, pediu-se aos modelos que construíssem um computador virtual capaz de rodar um sistema operacional Linux dentro de uma aba do navegador, com dez minutos de prazo. O Opus 5.5 disse que o tempo não era suficiente e não concluiu a tarefa. O Opus 5.6 conseguiu entregar uma versão funcional, ainda que lenta, em três de cinco tentativas. Com o prazo ampliado para 12 horas, os dois modelos conseguiram, mas o computador do Opus 5.6 subiu em 35 segundos, contra dois minutos do Opus 5.5.

No segundo teste, os dois modelos deveriam projetar uma placa de circuito que servia também de motor elétrico, escolhendo peças, desenhando o circuito, distribuindo a placa e se adaptando quando a especificação mudou. A placa do Opus 5.6 passou em todos os checks da empresa em três de cinco tentativas, falhando um check nas outras duas; a do Opus 5.5 tinha conexões faltando e nunca passou em tudo.

A própria Anthropic anota as limitações desse exemplo: as placas foram simuladas e não construídas na realidade, o vídeo é acelerado e mostra a execução de nota intermediária de cada modelo, as mensagens depois da primeira foram escritas para o vídeo e as revisões de design foram automatizadas. É um teste de engenharia em simulation, não um lote fabricado e medido.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Opus ou Sonnet: qual serve para o que você faz

A Anthropic apresenta o Opus 5.6 como a opção mais avançada para trabalhos complexos, com destaque para programação, análise e atividades profissionais nas áreas jurídica e de saúde. O Sonnet 5.6 é posicionado para tarefas frequentes e repetitivas, como conferência de planilhas, análise de documentos e organização de caixas de entrada de e-mail, com a empresa relatando que testes iniciais acharam suas respostas mais claras e fáceis de acompanhar em conversas cotidianas.

Na prática, a escolha é sobre custo e profundidade. O Opus 5.6 custa o dobro por token em entrada e em saída na API e marca mais nos benchmarks de raciocínio visual, robótica e pesquisa científica. O Sonnet 5.6 entrega metade do preço por token e ainda assim fica acima do antecessor na maior parte das medidas, com exceções como o Terminal-Bench 4.1.

Há um detalhe de custo que a empresa sinaliza: no Claude Code, o Sonnet 5.6 gasta cerca de 10% a mais no nível padrão, porque puxa mais ferramentas para o contexto para ser mais minucioso. Para quem quer controlar gasto, baixar o nível de esforço do Sonnet 5.6 reduz o custo e ainda produz resultados superiores aos do Sonnet 5.5, segundo a Anthropic.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## O que muda para você

Imagine que você quer um suporte de mesa com uma tampa que gira sobre engrenagens. Antes dessa leva de modelos, o caminho era modelar no computador, calcular folgas e testar encaixes à mão, ou contratar alguém que soubesse fazer. Com o Claude 3D Builds, o caminho começa você escrever o que quer e o Claude devolver a peça montada na conversa, com as partes móveis já acopladas.

O ganho de tempo está na iteração. Você pede uma medida maior, muda o ângulo de uma peça, pede mais folga entre o dente e o vão, e vai corrigindo na conversa até o movimento sair como você quer. Só então exporta o arquivo. O modelo faz o papel de quem desenha e calcula o encaixe; você continua sendo quem decide o projeto e quem responde pela peça física.

O que não muda é a responsabilidade. A simulação mostra movimento na tela, mas a peça impressa depende do material, da calibração da impressora e da montagem. Um objeto decorativo de estante é um bom primeiro teste justamente porque errar nele não custa caro nem coloca ninguém em risco.

Fonte: <https://support.claude.com/en/articles/19151300>

## O que fazer hoje

Os passos abaixo seguem a documentação oficial do Claude 3D Builds. Eles funcionam melhor se você começar com um objeto simples e decorativo.

1. Confirme o plano: O 3D Builds está em beta para Pro, Max e Ultra. Resultado esperado: sua conta tem acesso à ferramenta; no plano Free, o que você tem é o Sonnet 5.6 como modelo padrão de conversa.
2. Abra as configurações da conta e vá em Settings > Capabilities. Resultado esperado: você chega à lista de capacidades do Claude.
3. Habilite a execução de código e a criação de arquivos, listada como Cloud code execution and file creation (ou Create and edit files, conforme o layout). Resultado esperado: as opções ficam ativas e o Claude pode gerar arquivos.
4. Abra a ferramenta em https://claude.ai/new/3d-builds ou, na web e no desktop, por Your library ou Artifacts > + > 3D Builds. Resultado esperado: o espaço de trabalho 3D abre na conversa.
5. Se você estiver no iPhone, iPad ou Safari, confira se está em iOS ou Safari 26.2 ou posterior. Resultado esperado: a ferramenta abre sem exigir atualização de sistema.
6. Descreva um objeto simples e decorativo, como um brinquedo de estante, e peça ao Claude 3D Builds para montar a peça com partes móveis. Resultado esperado: a peça aparece montada na conversa, com engrenagens e movimento.
7. Peça ajustes de medida e de encaixe na própria conversa, um por vez, até o movimento sair certo. Resultado esperado: cada correção aparece no artefato e você consegue ver o efeito antes de seguir.
8. Exporte o arquivo no formato adequado: STL para geometria, 3MF para impressão com configurações e cores, STEP para CAD. Resultado esperado: você tem o desenho em mãos, ciente de que STEP não preserva o histórico paramétrico e que algumas malhas não podem ser exportadas nesse formato.
9. Antes de mandar imprimir, confira dimensões, material, montagem e adequação do arquivo. Resultado esperado: você só vai para a impressora depois de revisar o projeto, porque exportar não fabrica a peça.

Fonte: <https://support.claude.com/en/articles/19151300>

## O que conferir antes de confiar

Os números de benchmark são da Anthropic. Todos os resultados da tabela vêm da empresa, os scores de RoboDojo Sim são de execuções próprias, o de computational materials science é um benchmark interno e o de CVE Rediscovery foi rodado com as salvaguardas de cyber e bio desligadas. Salvo indicação, as notas foram obtidas no esforço mais alto de cada modelo, o que não descreve o desempenho no uso padrão do dia a dia.

Outro ponto é custo: Os valores dos gráficos de capacidade por custo são estimativas da própria Anthropic, feitas a partir da contagem de tokens da Artificial Analysis. E há casos em que a versão nova não ganhou: no Terminal-Bench 4.1, o Sonnet 5.6 (67,9%) fica abaixo do Sonnet 5.5 (68,8%), e no AutomationBench 1.5 o Opus 5.6 (63,0%) fica atrás do Gemini 4 Neon (71,0%). Benchmark é recorte, não veredicto geral.

Na parte de fabricação, a simulação e o ensaio de resistência são estimativas, não certificação. O fabricante recomenda revisão por pessoa qualificada quando uma falha puder ferir alguém. Um movimento correto na tela não basta para dizer que a peça impressa vai funcionar: dimensões, material, montagem e adequação do arquivo precisam ser conferidos por quem vai usar o objeto.

Por fim, o recorte do plano: O 3D Builds é beta para Pro, Max e Ultra, e cada desenho consome mais da cota do que um chat típico. Quem depende do plano gratuito tem o Sonnet 5.6 como padrão de conversa, não acesso ao artefato 3D.

Fonte: <https://support.claude.com/en/articles/19151300>

## Glossário

- Artefato: Item criado dentro da conversa, como um documento ou aqui uma peça 3D, que fica separado do texto e pode ser editado e exportado.
- Visão computacional: A capacidade do modelo de ler e interpretar imagens, gráficos e documentos visuais.
- Percepção espacial: A capacidade de entender como as partes de um objeto se relacionam no espaço e como uma peça encaixa na outra.
- Benchmark: Prova padronizada que mede uma faixa de capacidade do modelo; o resultado vale para aquele teste, não para o uso geral.
- BenchCAD 2.1 (with tools): O benchmark de raciocínio visual que a Anthropic usou para comparar os modelos em tarefas de peças e desenho técnico com ferramentas.
- Esfuerzo (effort): Nível de processamento que você pede ao modelo; quanto maior, mais thorough o trabalho e, em regra, mais caro. As notas da Anthropic são, salvo indicação, no esforço mais alto.
- Token: Unidade em que o texto é medido e cobrado; os preços da API são por milhão de tokens.
- Elo: Pontuação relativa usada em avaliações comparativas, como o Harvey LAB 2.0 para trabalho jurídico.
- STL: Formato de arquivo que carrega a geometria de uma peça 3D.
- 3MF: formato de arquivo voltado à impressão 3D, que leva configurações e cores.
- STEP: Formato de CAD para peças; não preserva o histórico paramétrico e algumas malhas não podem ser exportadas nele.
- Salvaguarda: Proteção que a empresa coloca no modelo para limitar usos de alto risco; na maioria dos casos, certos pedidos são redirecionados para um modelo anterior.
- System Card: Documento em que a Anthropic publica a série de testes de segurança e alinhamento feitos antes do lançamento.
- Constituição do Claude: Documento da empresa que descreve a visão sobre o comportamento dos modelos.
- Beta: Versão liberada para um grupo limitado de usuários, ainda sem cobertura total de recursos e planos.

## Para onde ir depois

O próximo passo natural é fazer o primeiro objeto e tratá-lo como um exercício de medição, não de impressão. Escolha algo decorativo e sem função crítica e trabalhe a descrição até sair a peça que você pediu.

Depois, use os mesmos modelos em tarefas que você já tem. Peça a leitura de um gráfico denso ou de um documento comprimid com o Opus 5.6 e compare com uma conferência de planilha no Sonnet 5.6, para sentir na prática onde cada um se paga melhor e como o consumo de limite se comporta.

O que praticar: Descrever medidas e restrições de encaixe de forma explícita nos pedidos, pedir um ajuste por vez em vez de tudo de uma vez, e conferir dimensões e materiais antes de exportar. Quando o objeto puder ferir alguém, chame alguém qualificado para revisar antes de fabricar.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Além do vídeo

- Em uma auditoria de 540 páginas de documentos empresariais, o Sonnet 5.6 identificou 94% dos erros inseridos, contra 65% do Sonnet 5.5.
- Em outro teste, o Sonnet 5.6 corrigiu 34% mais problemas de design do que a versão anterior ao comparar uma interface de aplicativo com seu projeto visual original.
- Em um teste de interação com o computador, os modelos precisaram resolver um quebra-cabeça usando mouse e teclado sem acesso à imagem de referência: o Opus 5.6 concluiu em cinco tentativas e o Opus 5.5 não concluiu nenhuma.
- Os dois modelos estão em expansão no Claude Duet, o agente proativo da Anthropic para o trabalho diário.
- No Claude Code, o Sonnet 5.6 custa cerca de 10% mais no nível padrão porque puxa mais ferramentas para o contexto; baixar o nível de esforço reduz o custo e ainda supera o Sonnet 5.5.
- Nos gráficos de capacidade por custo, o Opus 5.6 no esforço máximo (65 no AA Intelligence Index v5.1) empata com o melhor score do GPT-6.3 Astra (61) por cerca de um terço do custo, e no benchmark interno de materials science faz 46 no esforço médio, acima dos 33 do Opus 5.5, por cerca de dois terços do custo por tarefa.
- Os custos usados nesses gráficos são estimativas da Anthropic a partir da contagem de tokens da Artificial Analysis.
