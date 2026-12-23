# Troque raio-X, laudo e diretriz por uma pergunta só

_2026-12-23 · noticia_

O Google DeepMind lançou em 17 de dezembro de 2026 o EmbeddingGemma for Biomedicine, um modelo aberto de embedding multimodal que coloca imagem médica, texto clínico e expressão gênica de célula única no mesmo espaço de busca. Esta apostila explica o que é um modelo de embedding, como as peças do modelo se encaixam e por que a arquitetura foi feita para rodar dentro da infraestrutura do hospital, sem o dado sensível sair da rede. Você vai aprender a ler os números publicados no model card com o recorte de cada teste, a usar o truncamento de dimensões para encolher o índice vetorial e a montar uma busca unificada sobre laudo, exame e diretriz. No fim, sai com um passo a passo para testar o modelo hoje, uma lista do que conferir antes de confiar nos resultados e o limite que o próprio Google escreve sobre uso clínico.

## O fato

O Google DeepMind anunciou em 17 de dezembro de 2026 o EmbeddingGemma for Biomedicine, um modelo aberto e leve de embedding multimodal especializado para quem desenvolve IA em saúde. Ele é a versão biomédica do EmbeddingGemma 2 e traz a mesma arquitetura compacta pensada para rodar em aparelho, adaptada a dados de clínica.

A função central é uma só: Colocar imagem médica, texto clínico e perfis de expressão gênica de célula única num mesmo espaço de embedding. Na prática, isso permite buscar, classificar e agrupar exames de imagem, notas do médico, diretrizes e dados de laboratório dentro de um único índice, em vez de manter um sistema separado para cada tipo de arquivo.

O Google posiciona o modelo como alternativa privada e local a serviços em nuvem. Ele roda em workstation local, em servidor de hospital, completamente offline, e também na nuvem. A consequência direta é que o dado do paciente pode continuar dentro do firewall da instituição enquanto a busca funciona.

O lançamento veio acompanhado de downloads abertos, demos interativos, documentação e suporte pronto nos frameworks mais usados, o que coloca o modelo na categoria de coisa para testar agora, e não de anúncio para esperar.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## O que é um modelo de embedding e por que ele decide a qualidade da busca

Um modelo de embedding transforma cada documento numa assinatura numérica: uma lista longa de números que representa o conteúdo daquele documento. Documentos com sentido parecido ficam com assinaturas parecidas. Quando alguém digita uma pergunta, o mesmo modelo converte a pergunta em assinatura e a busca procura as assinaturas mais próximas. É assim que uma consulta em linguagem simples encontra o parágrafo certo dentro de milhares de páginas.

Isso muda o jogo em relação à busca por palavra-chave. A busca tradicional só acha o termo escrito; a busca por embedding acha a ideia. Uma pergunta sobre nódulo suspeito numa mamografia pode alcançar um laudo que usa outra formulação, porque as duas assinaturas estão próximas no espaço numérico.

O efeito colateral é que a qualidade da resposta depende inteiramente da qualidade da assinatura. Se o modelo não conhece a abreviatura de um laudo ou o nome de uma lesão, a busca devolve algo plausível e errado, silenciosamente. Por isso um modelo de embedding treinado no domínio certo vale mais, num acervo médico, do que um modelo maior e genérico.

Essa assinatura também é o que viabiliza RAG, o retrieval-augmented generation: antes de responder, o sistema recupera os trechos relevantes do acervo e entrega aqueles trechos ao modelo de linguagem como base da resposta. O EmbeddingGemma for Biomedicine é a camada de recuperação desse arranjo.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## Por que o modelo de uso geral erra na saúde

O Google descreve o problema de origem: Modelos de embedding de propósito geral são treinados sobretudo em texto da web e em fotos do dia a dia. Eles nunca viram, em quantidade, um laudo de radiologia com abreviaturas de serviço, uma lâmina de patologia ou um perfil de expressão gênica. Resultado: muitas vezes não capturam aspectos importantes da imagem médica e das notas clínicas, incluindo terminologia médica e abreviatura clínica.

Num acervo de consumo, errar a terminologia custa um resultado menos relevante. Num acervo clínico, custa o trecho errado de uma diretriz. Os detalhes que o modelo geral despreza são justamente os que mandam na saúde: o nome exato da lesão, a lateralidade, a sigla do protocolo, o valor de referência.

O segundo motivo do erro é regulatório, não técnico. Requisitos rígidos de privacidade fazem com que dados sensíveis de paciente muitas vezes precisem ficar dentro do firewall do hospital ou num aparelho local. Isso cria demanda por alternativas privadas e on-premises que funcionem ao lado dos modelos hospedados em nuvem, e não no lugar deles.

O EmbeddingGemma for Biomedicine ataca os dois pontos: treino em modalidades clínicas e peso pequeno o bastante para rodar onde o dado já está. É essa combinação, e não o tamanho, que explica a escolha de um modelo de 270 milhões de parâmetros para uma tarefa que muitos resolveriam com um modelo dez vezes maior.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## Como o modelo é montado: duas peças e um checkpoint

![Encoder de texto: 270 milhões de parâmetros; com imagem: 440 milhões.](figuras/04-como-o-modelo-e-montado-duas-pecas-e-um-.png)

_Encoder de texto: 270 milhões de parâmetros; com imagem: 440 milhões._

O modelo é construído sobre a arquitetura do Gemma 4 e vem em peças separadas, o que o Google chama de design modular. O encoder de texto tem 270 milhões de parâmetros. O encoder de texto e imagem tem 440 milhões. Os dois projetam no mesmo espaço de 768 dimensões.

Carregar só o que o trabalho precisa é o ponto desse desenho. Um acervo de laudos e notas clínicas não precisa de vision, e um serviço que compara exames não precisa pagar o custo de carregar o encoder completo de imagem se a tarefa for só texto. Menos parâmetros carregados significa menos memória, menos latência e um servidor mais barato por consulta.

Os dois encoders vêm num checkpoint unificado de 740 milhões de parâmetros, que mantém também o encoder de áudio de 300 milhões herdado do EmbeddingGemma 2. O motivo declarado é compatibilidade de tooling: quem já tem ferramenta montada em cima da linha EmbeddingGemma não precisa reconstruí-la para adotar a versão biomédica.

O que o espaço compartilhado de 768 dimensões entrega é comparabilidade entre modalidades que antes não conversavam: uma mamografia passa a ser comparável a um parágrafo de laudo, porque os dois viram assinaturas no mesmo espaço. É isso que permite uma consulta só atravessar imagem, nota e diretriz.

Imagine um acervo em que cada mamografia, cada laudo associado e cada seção de diretriz recebem assinaturas no mesmo espaço. Uma pergunta sobre padrão de calcificação devolve a imagem, o parágrafo do laudo e o trecho da diretriz, porque os três foram medidos com a mesma régua.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## A janela de contexto de 8.192 tokens: o fim do fatiamento

![A janela de contexto lê 8.192 tokens de uma vez, o bastante para o documento inteiro.](figuras/05-a-janela-de-contexto-de-8-192-tokens-o-f.png)

_A janela de contexto lê 8.192 tokens de uma vez, o bastante para o documento inteiro._

Token é cada pedaço de texto ou de imagem que o modelo lê de uma vez. A janela de contexto é o limite do que cabe nessa leitura. Aqui ela é de 8.192 tokens, e o Google a apresenta como suficiente para embutir, numa única passada, um laudo de radiologia completo, um resumo de paciente em FHIR com vários recursos, uma seção inteira de diretriz clínica ou uma mamografia de screening de quatro vistas.

FHIR é o padrão de troca de dados clínicos; um resumo de paciente nesse formato reúne em documento um histórico que costuma vir espalhado em tabelas. Uma mamografia de screening de quatro vistas é um único exame com quatro imagens, e o blog afirma que a janela acomoda isso preservando a proporção nativa das imagens em resoluções variáveis.

Por que isso importa tanto na obra: Quando a janela é pequena, o pipeline precisa cortar o documento em pedaços antes de indexar. Cada corte é uma decisão que pode separar o sujeito do predicado, a condição da dosagem, ou a legenda da imagem. Fatiar mal é a causa mais comum de busca que devolve trecho tecnicamente relevante e clinicamente inútil.

Com 8.192 tokens, o documento entra inteiro e a comparação acontece com contexto completo. Menos fatiamento também significa menos vetores no índice, o que reduz armazenamento e número de acertos a ordenar em cada consulta.

Na prática, o ganho é de operação: Ninguém precisa escrever nem manter a regra de corte do documento antes de indexar.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## Os números e o que cada um significa

Os valores abaixo vêm do anúncio do Google e do model card citado nele. Todos são números da casa: medidos pelo próprio Google DeepMind, nos testes que a equipe escolheu, sem auditoria externa descrita na fonte. Isso não anula o resultado, mas obriga a ler cada um com o recorte junto, comparando sempre com aquilo que o teste comparou.

- 17 de dezembro de 2026 é a data do anúncio no blog do Google e o dia a partir do qual os pesos ficaram disponíveis.
- 270 milhões de parâmetros é o tamanho do encoder de texto, a peça para quem indexa só nota clínica, laudo e diretriz.
- 440 milhões de parâmetros é o encoder de texto e imagem, a peça para quem precisa comparar exame com descrição escrita.
- 768 dimensões é o espaço de saída compartilhado dos dois encoders; é o que torna uma imagem comparável a um texto.
- 740 milhões de parâmetros é o checkpoint unificado, que inclui o encoder de áudio de 300 milhões herdado do EmbeddingGemma 2.
- 8.192 tokens é a janela de contexto, o volume lido numa passada só, dimensionado para caber um laudo completo ou uma mamografia de quatro vistas.
- Cerca de 550 MB de memória de pesos é o consumo com uso só em texto; com texto e imagem, sobe para 880 MB. São números do modelo carregado, medidos por modalidade.
- Abaixo de 200 MB é por onde começam as versões comprimidas para o aparelho, via LiteRT-LM. É esse número que leva o modelo ao celular.
- 32 de 33 benchmarks biomédicos primários é em quantos testes o modelo supera as baselines no model card, cobrindo radiologia, dermatologia, oftalmologia, histopatologia, notas clínicas e transcriptômica.
- 26 de 27 tarefas de imagem e texto clínico é o placar contra o MedSigLIP, modelo que tem quase o dobro do tamanho ativo de imagem e texto.
- 6 benchmarks de linear-probe de célula única é em quantos o modelo fica à frente de modelos especializados como scFoundation e Geneformer, em todos os seis.
- 10 benchmarks clínicos e multimodais de RAG é o conjunto em que recuperar com este modelo melhorou o MedGemma 2 26B A4B em relação a responder sem recuperar nada.
- 95,0% de acurácia é o resultado do MedGemma 2 no benchmark sintético de pergunta e resposta sobre prontuário longitudinal, usando apenas os cinco primeiros registros recuperados pela busca.
- 97,4% é o teto do mesmo teste, obtido quando todos os registros relevantes são entregues diretamente ao modelo.
- Até 3x menos armazenamento no índice vetorial é a redução obtida ao truncar a embedding de 768 para 512 ou 256 dimensões, com perda mínima de qualidade, segundo o Google.
- 245 diretrizes clínicas de acesso aberto é o acervo que o demo Clinical Guideline Search percorre.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## Como ler um resultado publicado pela própria equipe

Tudo o que aparece em números acima vem do model card do EmbeddingGemma for Biomedicine, a ficha técnica do modelo, publicada pelo próprio Google DeepMind, junto com o anúncio. Model card é o documento em que a equipe descreve para que o modelo serve, como foi avaliado, em quais conjuntos de dados e com que protocolo. É o ponto de partida obrigatório de qualquer avaliação séria, e o blog remete para as métricas e protocolos completos nele.

Leia esses resultados como capacidade de base, não como verificação independente. Eles dizem que, nos testes que a casa escolheu e nas baselines que a casa comparou, o modelo ficou na frente. Não dizem que o modelo supera alternativas em qualquer acervo, em qualquer idioma ou em qualquer tarefa clínica.

Há três recortes que precisam viajar junto com cada número. O 32 de 33 vale para os benchmarks biomédicos primários do model card e para as baselines usadas neles. O 26 de 27 é uma comparação direta com o MedSigLIP em tarefas de imagem e texto clínico. O 95,0% contra 97,4% é um benchmark sintético de pergunta e resposta sobre prontuário longitudinal, medindo o MedGemma 2 26B A4B com e sem a recuperação.

Ela diz que, nesse teste, uma camada de recuperação bem ajustada chega perto do cenário ideal, o que é a justificativa de arquitetura para montar RAG com este modelo.

O teste que vale é o seu, no seu acervo. Replique a comparação com documentos reais da sua instituição, com a sua terminologia, antes de tratar qualquer um desses números como expectativa de desempenho no seu caso.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## Índice vetorial até 3x menor com Matryoshka Representation Learning

O modelo usa Matryoshka Representation Learning, um treino que faz os primeiros números da assinatura carregarem a informação mais valiosa. Isso permite truncar: pegar a embedding de 768 dimensões e descartar os valores do fim, ficando com 512 ou 256, sem re-treinar nada e sem gerar novas assinaturas.

O ganho é direto sobre o índice vetorial, o arquivo onde a busca procura, que guarda uma assinatura por documento e cresce na razão do tamanho do acervo. Cortando a dimensão, o armazenamento cai em até 3x, com perda mínima de qualidade, segundo o Google. Menos bytes por vetor também significa mais vetores cabendo na memória e varredura mais rápida em cada consulta.

O raciocínio por trás da perda mínima: Se a informação principal está concentrada nas primeiras posições, o resto é refinamento. Em acervos grandes, pagar 768 dimensões por um ganho pequeno pode não compensar; em acervos pequenos e tarefas de precisão, compensa.

A armadilha é truncar por padrão, sem medir. A redução de 3x é uma troca, não um benefício grátis, e o tamanho certo da troca depende do seu acervo e da sua pergunta.

A sequência de obra recomendada pelo padrão do anúncio: valide com a assinatura cheia de 768 dimensões, meça a qualidade da recuperação e só baixe a dimensão quando o acervo crescer e o custo do índice virar problema real.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## Roda offline, dentro do hospital

O ponto que resolve a privacidade é o tamanho. Com cerca de 550 MB de memória de pesos só em texto e 880 MB com texto e imagem, o modelo cabe num servidor comum. As versões comprimidas para o aparelho começam abaixo de 200 MB via LiteRT-LM, o que leva a mesma busca para o celular.

O Google afirma que o modelo roda em workstation local, em servidor de hospital, completamente offline, e também na nuvem. Isso inverte a premissa habitual de que busca semântica de qualidade exige serviço externo: aqui, embutir, indexar e buscar acontece dentro da rede da instituição, sem mandar dado de paciente para servidor de terceiros.

Esse arranjo é o que torna viável o par RAG local com modelos abertos. Combinado ao MedGemma 2, o EmbeddingGemma for Biomedicine funciona como camada de recuperação verificável: cada registro de prontuário, cada diretriz e cada exame recuperado permanece rastreável até o documento de origem, e a resposta pode ser conferida no trecho que a sustentou.

O anúncio cita desenvolvedores de ecossistema construindo em cima disso, como a Crane AI Labs, em Uganda, que usa o modelo para recuperação offline no aparelho, permitindo que agentes comunitários de saúde busquem diretrizes clínicas nacionais, notas de referência e imagens clínicas sem conexão com a internet.

Para quem decide infraestrutura, a leitura é esta: o requisito de privacidade deixa de ser um impedimento para busca semântica e passa a ser um critério de escolha de variante e de formato de implantação.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## Os demos oficiais e o que cada um ensina

O Google publicou demos interativos para mostrar busca, recuperação e classificação locais na prática. Eles não são produtos: o blog avisa que as demonstrações têm propósito ilustrativo e não representam soluções finalizadas ou aprovadas. Ainda assim, são o jeito mais rápido de entender o comportamento da busca antes de escrever uma linha de integração.

O padrão que se repete nos quatro é o rastro de origem. A resposta vem com o trecho exato do documento de onde ela saiu, destacado. É esse detalhe, e não a interface, que faz de um sistema de recuperação algo auditável.

Um ponto de atenção ao explorar: Os acervos dos demos são públicos e ilustrativos. O comportamento da busca num acervo organizado de diretrizes de acesso aberto não garante o mesmo comportamento num acervo interno de notas clínicas com abreviaturas locais.

- CXR Classification: Demo ilustrativo de classificação de raio-X de tórax, que casa imagens a perguntas de texto com ajuste de limiar em tempo real, ou treina um classificador leve no próprio navegador sobre as assinaturas do modelo.
- Similar Case Search: Busca em acervos de raio-X de tórax, mamografia de quatro vistas e dermatologia com várias fotos, por imagem ou por texto clínico, colocando casos parecidos visual e clinicamente lado a lado.
- Clinical Guideline Search: Recuperação semântica de passagens dentro de 245 diretrizes clínicas de acesso aberto, com perguntas clínicas prontas e o parágrafo correspondente destacado no texto integral da diretriz.
- Digital Pathology: Detecção de tecido atípico e treino de um classificador de recortes direto no navegador, sobre uma imagem inteira de lâmina de histopatologia.
- HAI-DEF Demos Hub: Agregador com aplicações interativas e implementações de referência do ecossistema de modelos abertos do HAI-DEF.
- Biosafety Docs RAG: Demo offline no celular que combina o EmbeddingGemma for Biomedicine com o MedGemma 2 E4B no Google AI Edge Gallery, disponível para Android e iOS.

Fonte: <https://deepmind.google/models/gemma/embeddinggemma-biomed/>

## Onde baixar e com o que já roda

O modelo está disponível desde 17 de dezembro de 2026 no Hugging Face, na plataforma Gemini e no Kaggle, sempre sob os termos do HAI-DEF. As variantes para rodar no aparelho ficam no LiteRT Community, no Hugging Face. A página do DeepMind acrescenta o acesso via Google AI Edge ao lado desses caminhos de download e deploy.

A parte que costuma decidir um piloto é o suporte de ferramenta, e aqui ele vem pronto. O Google lista suporte out of the box em Hugging Face Transformers, Sentence Transformers, LiteRT-LM, vLLM, SGLang, MLX, llama.cpp e Ollama. Isso dispensa adaptação de camada de inferência para a maioria dos times.

No site de desenvolvedores do HAI-DEF ficam o model card, a documentação, amostras de código e os notebooks de quickstart e de ajuste fino, que servem tanto para começar quanto para adaptar o modelo a um caso de uso específico. A licença e as regras de uso vêm antes da integração: são os termos do HAI-DEF e a política de uso proibido, os dois documentos que delimitam o que pode ser construído.

- Downloads: Hugging Face, plataforma Gemini e Kaggle, sob os HAI-DEF Terms of Use.
- Modelos on-device: LiteRT Community no Hugging Face, com compressed formats abaixo de 200 MB via LiteRT-LM.
- Frameworks com suporte pronto: Hugging Face Transformers, Sentence Transformers, LiteRT-LM, vLLM, SGLang, MLX, llama.cpp e Ollama.
- Material de estudo: Model card, documentação, amostras de código e notebooks de quickstart e fine-tuning no site de desenvolvedores HAI-DEF.
- Regras: HAI-DEF Terms of Use e política de uso proibido.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## O que muda para você

Imagine que você precisa responder a uma dúvida do trabalho que hoje exige abrir três lugares: o sistema de imagem, o prontuário com os laudos e o portal de diretrizes. Cada lugar tem um buscador próprio, um vocabulário próprio e uma resposta parcial. Somar as três e decidir é trabalho manual seu, e é aí que o caso se perde ou se resolve.

Com uma busca unificada sobre um índice vetorial, a mesma pergunta vira uma consulta só. Como imagem, nota e diretriz foram projetadas no mesmo espaço de 768 dimensões, a consulta devolve os três tipos de resultado de uma vez, cada um apontando para o documento de origem. O ganho está em saber de onde a resposta veio e poder abrir o parágrafo que a produziu.

A janela de 8.192 tokens entra aqui de forma concreta. Sem ela, seu pipeline precisaria decidir onde cortar o laudo antes de indexar, e a resposta sairia do meio de um parágrafo sem a condição que o precedia. Com ela, o documento entra inteiro e o trecho recuperado carrega o contexto que o torna interpretável.

O truncamento por Matryoshka muda a conta de infraestrutura do mesmo projeto. Se hoje o índice de um acervo grande é o item caro da operação, reduzir a dimensão depois de validar a qualidade é o caminho para manter o serviço viável conforme o acervo cresce.

Para quem trabalha longe de servidor, a mudança é de lugar: com versões abaixo de 200 MB via LiteRT-LM, a mesma busca funciona no celular, sem conexão, como no caso de agentes de saúde em campo citado pelo Google. E, em todos esses cenários, o resultado continua preliminar. A busca entrega o trecho; a decisão clínica continua humana.

Fonte: <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>

## O que fazer hoje

Estes passos montam o teste mínimo: Primeiro o inventário, depois a demonstração pública, em seguida o piloto no seu acervo e por fim as regras de uso. Nenhum deles exige servidor próprio para começar.

1. Faça o inventário dos três lugares onde você hoje abre uma busca para responder a uma mesma dúvida do trabalho. Anote, para cada um, quem é o dono do acervo, em que formato o documento está e qual o volume aproximado. Resultado esperado: uma lista curta que mostra exatamente o que a busca unificada precisa alcançar.
2. Escolha uma pergunta que você respondeu manualmente nos últimos dias e faça a mesma consulta nos três lugares. Resultado esperado: três respostas parciais e a percepção do que faltou em cada uma para fechar a dúvida.
3. Abra o demo Clinical Guideline Search e rode perguntas clínicas prontas sobre as 245 diretrizes de acesso aberto. Resultado esperado: a pergunta casa com o trecho exato do documento, destacado dentro do texto integral, e você vê o formato de resposta que quer reproduzir.
4. Baixe o modelo pelo caminho compatível com seu ambiente: Hugging Face, plataforma Gemini ou Kaggle para servidor e workstation; LiteRT Community para rodar no aparelho. Resultado esperado: você tem os pesos e confirma se o consumo de memória casa com a máquina, comparando os cerca de 550 MB só em texto com os 880 MB de texto e imagem.
5. Jogue os documentos dos três lugares num índice vetorial e rode a mesma pergunta, agora numa consulta só. Resultado esperado: a consulta devolve imagem, nota e diretriz juntas, cada resultado apontando o documento de origem.
6. Valide a qualidade da recuperação com a assinatura cheia de 768 dimensões e só depois teste o truncamento para 512 ou 256. Resultado esperado: você mede no seu acervo a economia de até 3x no índice e o tamanho real da perda de qualidade.
7. Leia os HAI-DEF Terms of Use e a política de uso proibido antes de qualquer implantação com dado real. Resultado esperado: você sabe onde o uso é permitido e onde precisa de autorização adicional.
8. Feche o circuito com revisão humana: Registre que toda resposta é preliminar e confirme cada resultado no trecho de origem antes de usá-lo. Resultado esperado: nenhuma resposta da busca chega a uma decisão sem verificação independente.

Fonte: <https://deepmind.google/models/gemma/embeddinggemma-biomed/>

## O que conferir antes de confiar

O Google escreve o limite por extenso, e ele faz parte do produto. Os modelos são apresentados como ponto de partida, que pede validação, adaptação ou modificação significativa pelo desenvolvedor para o caso de uso específico. Não são ferramenta de decisão clínica.

Some a isso o fato de todos os números citados virem do model card da própria equipe. A distância entre capacidade de base medida em benchmark e segurança numa aplicação médica real é sua responsabilidade fechar, com dados seus.

- Fato: Os resultados de 32 de 33 benchmarks biomédicos primários, 26 de 27 tarefas contra o MedSigLIP, os seis linear-probes de célula única e os dez benchmarks de RAG vêm do model card publicado pelo Google DeepMind.
- Fato: O Google afirma que as saídas não devem informar diagnóstico, decisão de manejo do paciente, recomendação de tratamento nem qualquer outra aplicação de prática clínica direta, incluindo saúde mental e comportamental.
- Fato: Os benchmarks destacam capacidade de base e não implicam que o modelo seja seguro para uso em qualquer aplicação médica específica.
- Fato: O Google declara que saídas imprecisas além das demonstradas são possíveis e que toda saída deve ser tratada como preliminar, exigindo verificação independente, correlação clínica e investigação adicional por métodos estabelecidos de pesquisa e desenvolvimento.
- Fato: Os modelos foram treinados e avaliados numa mistura de conjuntos de dados públicos e privados anonimizados.
- Fato: Os demos oficiais são ilustrativos e não representam produtos finalizados ou aprovados.
- Fato: O uso é regido pelos HAI-DEF Terms of Use e pela política de uso proibido, e a página da família Gemma avisa que modelos como o Gemma podem gerar conteúdo impreciso ou ofensivo e não devem ser usados para aconselhamento médico, legal ou financeiro.
- Armadilha de obra: Truncar a dimensão para 512 ou 256 reduz o índice mas é troca, não ganho grátis. Meça a qualidade da recuperação com 768 antes de reduzir.
- Armadilha de obra: Uma embedding de 8.192 tokens só protege o contexto se o documento couber inteiro. Acima disso, a regra de corte volta a ser sua.
- Requisito: Os números de memória citados são do modelo carregado e mudam com a modalidade em uso, cerca de 550 MB só em texto e 880 MB com texto e imagem. Projete o servidor pelo caso real, não pelo melhor número.
- Hipótese a testar, não fato: Desempenho em acervo clínico brasileiro, com terminologia e abreviaturas locais. Nada na ficha técnica mede isso.

Fonte: <https://deepmind.google/models/gemma/embeddinggemma-biomed/>

## Glossário

- Embedding: Assinatura numérica que representa o conteúdo de um documento; quanto parecidas as assinaturas, parecidos os conteúdos.
- Modelo de embedding: Modelo treinado para produzir essas assinaturas, usado como base de busca semântica, classificação e agrupamento.
- Dimensão: Cada posição da assinatura numérica. O modelo projam em 768 dimensões, e é possível ficar só com as 512 ou 256 primeiras.
- Encoder: Peça do modelo que lê um tipo de entrada. Aqui há um de texto e um de texto e imagem, além do de áudio herdado.
- Parâmetro: Um número ajustável dentro do modelo; em conjunto, definem o tamanho e o custo de rodar a peça.
- Checkpoint unificado: Arquivo que reúne mais de um encoder no mesmo pacote, permitindo carregar o conjunto em vez de peças separadas.
- Janela de contexto: Quantidade de texto e imagem que o modelo consegue processar numa única passada, aqui 8.192 tokens.
- Token: Pedaço de texto ou de imagem que o modelo lê como unidade.
- FHIR: Padrão de troca de dados clínicos usado para montar resumos de paciente com vários recursos.
- Índice vetorial: Arquivo onde a busca procura, guardando uma assinatura por documento indexado.
- RAG: Retrieval-augmented generation, gerar resposta depois de recuperar trechos do acervo e entregá-los ao modelo como base.
- Agentic RAG: Fluxo em que um agente decide o que recuperar, quantas rodadas de busca fazer e quando considerar a resposta sustentada.
- Model card: Ficha técnica do modelo, com propósito, protocolo de avaliação e resultados publicados pela equipe que o treinou.
- Benchmark: Teste padronizado usado para comparar modelos no mesmo tipo de tarefa.
- Linear-probe: Avaliação que congela o modelo e treina só uma camada simples por cima, para medir quanto a assinatura já carrega de informação útil.
- Célula única: Dado de expressão gênica medido uma célula por vez, usado em transcriptômica.
- Matryoshka Representation Learning: Treino que concentra a informação mais importante nas posições iniciais da assinatura, permitindo truncar dimensões.
- LiteRT-LM: Runtime do Google para rodar modelos comprimidos em aparelho e dispositivos de borda.
- HAI-DEF: Iniciativa do Google para modelos abertos em saúde e ciências da vida, cujos termos de uso regem este modelo.
- On-premises: Sistema que roda na infraestrutura da própria instituição, em vez de num serviço externo.

Fonte: <https://deepmind.google/models/gemma/embeddinggemma-biomed/>

## Para onde ir depois

Depois do primeiro teste, o trabalho se divide em três frentes: estudar a documentação técnica publicada, experimentar os demos que você ainda não abriu e documentar os resultados do acervo que você já tem, porque é esse registro que sustenta qualquer decisão de implantação.

- Abra o model card, a documentação, as amostras de código e os notebooks de quickstart e fine-tuning no site de desenvolvedores HAI-DEF, acessível pela página do modelo.
- Experimente os demos que você ainda não usou: CXR Classification, Similar Case Search, Digital Pathology e o HAI-DEF Demos Hub.
- Instale o Google AI Edge Gallery no celular, Android ou iOS, e rode o Biosafety Docs RAG para ver busca e recuperação offline com MedGemma 2 E4B.
- Compare no seu acervo as três dimensões de saída, 768, 512 e 256, e registre a diferença de qualidade de recuperação e de tamanho de índice.
- Leia os HAI-DEF Terms of Use e a política de uso proibido antes de escalar qualquer piloto com dado real.
- Pratique o movimento de maior valor: Montar você mesmo uma busca unificada sobre um acervo pequeno, com modelo aberto, pesos pequenos e execução offline, dentro da sua própria infraestrutura.
- Refaça a comparação central depois de um mês de uso: a mesma pergunta, a busca unificada e os três lugares que você usava antes, para medir o que a consulta única deixou de fora.

Fonte: <https://deepmind.google/models/gemma/embeddinggemma-biomed/>

## Além do vídeo

- A janela de 8.192 tokens preserva a proporção nativa das imagens em resoluções variadas, segundo o blog.
- No conjunto de testes de RAG, o Google informa ganho também em tarefas de imagem médica, incluindo oftalmologia e dermatologia.
- O LiteRT-LM aparece entre as ferramentas com suporte out of the box, além dos frameworks citados no vídeo.
- Os notebooks do site HAI-DEF cobrem tanto quickstart quanto fine-tuning, ou seja, adaptação do modelo depois de começar.
- A página do DeepMind lista acesso via Google AI Edge ao lado dos downloads de Hugging Face, Kaggle e deploy na plataforma Gemini.
- Existe um HAI-DEF Demos Hub com implementações de referência do ecossistema de modelos abertos, além dos quatro demos temáticos.
- O Google descreve a camada de recuperação como verificável: cada registro de prontuário, diretriz ou exame anterior permanece rastreável até o documento de origem.
