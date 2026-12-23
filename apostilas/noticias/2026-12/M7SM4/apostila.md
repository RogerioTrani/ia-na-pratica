# Seu número de tendência no AI insights nunca foi exato

_2026-12-23 · noticia_

O Google descreveu o CAILOPE, o método que descoberto sozinho os temas das buscas do Google Shopping sem converter nenhuma busca em vetor. Este material explica por que o caminho antigo, vetores e agrupamento geométrico, perde detalhe e quebra quando a privacidade aperta, como as três operações de texto puro montam a árvore de categorias, e onde exatamente o ruído é somado às contagens antes de virar tendência no painel. Você vai saber ler o que o relatório AI insights mostra e o que ele não mostra, entender o que significa cada número do anúncio e usar os temas de nível mais alto para decidir sortimento, preço e estoque sem expor quem pesquisou.

## O fato

Em 22 de dezembro de 2026, o Google Research e o Google Shopping publicaram a descrição de um método próprio de descoberta de temas em buscas de compras. O nome é CAILOPE, a sigla de Conversational Architecture for LLM-Led Iterative Organization and Partitioning Engine. A assinatura do texto é de Alexander Knop, pesquisador sênior do Google Research, e Aymane Lotfi, engenheiro de software do Google Shopping.

O método é um framework de descoberta de temas sem embeddings (embedding-free): ele trabalha inteiramente no domínio do texto discreto, usando modelos de linguagem (LLMs), e vem acoplado a garantias formais de privacidade diferencial. Na prática, ele troca a contagem exata das buscas por categorias protegidas antes de o número chegar ao painel do lojista.

O resultado já roda no recurso AI insights do Google Merchant Center, cobrindo centenas de categorias de varejo e milhões de buscas comerciais. É esse relatório que o vendedor lê quando quer saber o que o consumidor está procurando nesta temporada.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Por que isso importa

As pessoas compram no Google mais de 1 bilhão de vezes por dia, buscando produtos que resolvem problemas reais do cotidiano. Para lojistas e vendedores, entender as tendências agregadas de busca e de consultas é o que permite antecipar demanda, desenhar catálogos melhores e atender melhor o cliente. Essa informação define se o estoque acompanha o que já existe ou o que está chegando.

O que o Google quer que você enxerga nas buscas não é o nome do produto, e sim o contexto por trás dele. Estar se preparando para uma maratona, mobiliar um apartamento pequeno ou comprar roupa para um casamento de verão são situações que mudam o sortimento inteiro, mesmo quando as palavras buscadas parecem remotas entre si.

E há o outro lado da moeda. As experiências de compra com IA compartilham mais contexto do usuário do que a busca comum compartilhava, e o próprio Google afirma que isso nunca tornou tão importante salvaguardar a privacidade. Ou seja: o relatório existe para mostrar tendência, e a proteção existe para que tendência não vire identificação de pessoa. O CAILOPE é a engenharia que tenta fazer as duas coisas ao mesmo tempo.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Como era antes: o corte de frequência que comia o volume

Historicamente, os sistemas de análise usavam limiares rígidos de k-anonimato sobre as strings de busca cruas para evitar vazamento de dados (leakage). A ideia é simples: só entra no relatório a frase que se repete igual muitas vezes. Se poucos usuários digitaram aquela sequência exata de palavras, ela é removida antes de virar estatística.

Esse corte funciona bem para busca curta, de palavra-chave solta, e a própria fonte reconhece isso. O problema aparece na consulta longa, que é justamente onde mora a intenção: raramente duas pessoas digitam a mesma frase longa de forma literal. Resultado, os limiares brutos filtravam uma fração grande do volume de busca, e o relatório nascia furado.

O segundo limite é de leitura. Relatórios brutos por palavra-chave não agrupam consultas semanticamente relacionadas em categorias de intenção acionáveis de alto nível. "Tênis de trilha" e "resolução para joelho ao correr" podem ser a mesma necessidade, mas aparecem como linhas separadas e sem nome. Era esse duplo problema, volume perdido e leitura impossível, que o novo framework resolve.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## O desvio com perda: por que vetor apagou detalhe

Durante décadas, a descoberta não supervisionada de temas em textos seguiu um roteiro padrão: mapear os documentos em vetores contínuos usando métodos que vão de TF-IDF e Word2Vec a encoders modernos de Transformer, e depois fazer agrupamento geométrico nesse espaço com k-means, Gaussian Mixture Models ou (H)DBSCAN. Por fim, gerava-se um rótulo legível para o centróide do grupo, frequentemente com um modelo de linguagem nas arquiteturas híbridas recentes.

O Google chama esse caminho de desvio com perda, "the lossy detour", e aponta o primeiro gargalo: comprimir um texto rico e de várias faces num único ponto do espaço vetorial descarta as sutilezas relacionais. Pior, "inverter" um centróide geométrico de volta para uma descrição textual coerente é ruidoso e costuma产出 rótulos vagos ou artificiais. O rótulo que você lê no painel é uma tradução aproximada de um ponto numérico.

O segundo gargalo é a cegueira a temas emergentes. Modelos de embedding fixos dependem de representações aprendidas em um pré-treinamento offline. Quando surgem produtos novos, tendências virais, bibliotecas recém-lançadas ou picos sazonais repentinos, as distâncias estáticas não conseguem agrupá-los com limpeza, e eles caem em baldes genéricos, sem nome próprio. Para quem decide sortimento, isso significa que a novidade chega ao relatório disfarcada de tudo.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## O precipício de utilidade da privacidade diferencial

Privacidade diferencial é a garantia matemática de que o relatório não entrega quem pesquisou. Ela se sustenta numa propriedade demonstrável do mecanismo e, no agrupamento geométrico, cobra caro.

Implementar privacidade diferencial em agrupamento geométrico, como o DP k-means, exige perturbar os centróides dos grupos com ruído contínuo. Quando o orçamento de privacidade aperta, ou seja, quando epsilon, que mede quanto de privacidade você compra, cai, os centros dos grupos se degradam rapidamente e as fronteiras entre um tema e outro colapsam em incoerência. O Google chama isso de precipício de utilidade (utility cliff): você não perde um pouco de precisão, você perde a leitura.

Imagine que um catálogo tem grupos "roupa de casamento" e "roupa de festa". Com ruído contínuo nos centróides e orçamento apertado, os dois centros podem se tocar e formar um grupo único sem nome claro. O relatório continua aparecendo, mas agora ele não diz nada acionável. É esse colapso, e não a simples perda de detalhe, que motivou sair do espaço vetorial.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Como funciona o CAILOPE: três operações de texto puro

Inspirado em outras tentativas de usar modelos de linguagem diretamente, como o TopicGPT, o algoritmo do Google evita o espaço vetorial contínuo por completo. Em vez de projetar texto em pontos geométricos, ele conduz toda a descoberta da hierarquia por operações discretas e recursivas feitas pelo próprio modelo de linguagem. São três primitivas atômicas que se repetem.

Na Abstraction (abstração, ou redução de dimensionalidade), cada documento ou consulta vai para uma representação semântica comprimida: palavras-chave centrais, requisitos físicos do produto ou pistas de situação. Na Synthesis (síntese, ou proposta de esquema), o modelo de linguagem recebe um conjunto agregado dessas abstrações e propõe uma taxonomia candidata, a árvore de categorias T. Na Assignment (atribuição, ou classificação discriminativa), o modelo encaixa cada item nesse esquema; o que não cabe é enviado para o bucket de fallback "Uncovered".

Aplicando as três primitivas de forma recursiva, o algoritmo constrói uma árvore de tópicos interpretável, de cima para baixo, sem calcular nenhuma distância vetorial. É a lógica Categoria → Subcategoria → Intenção específica, com particionamento recursivo de L1 → L2 → L3. O mérito do desenho é que a árvore que nasce é legível por gente: quem lê vê categorias, não coordenadas.

Com essa abordagem, o método se solta dos primeiros protótipos do próprio Google, o Urania, que usavam modelos de linguagem para extrair facetas ou orientar os embeddings, mas permaneciam presos ao agrupamento geométrico vetorial. O CAILOPE não tem mais essa amarração: o texto entra como texto e sai como categoria.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Onde o ruído entra na contagem

![Dois passos: ruído NZ(0, σ²) somado a cada contagem de palavra e o limiar privado τ.](figuras/07-onde-o-ruido-entra-na-contagem.png)

_Dois passos: ruído NZ(0, σ²) somado a cada contagem de palavra e o limiar privado τ._

A proteção começa antes de a árvore existir, e é aqui que o número que você vê no painel deixa de ser contagem exata. O algoritmo agrega as palavras semânticas extraídas das buscas em um histograma de frequência discreta. Em vez de publicar todas as palavras, ele aplica uma seleção de partição privada.

O procedimento tem duas etapas. Primeiro, ruído discreto retirado de uma distribuição gaussiana discreta NZ(0, σ²) é somado a cada contagem de palavra. Depois, um limiar privado τ é aplicado: só as palavras cuja contagem ruidosa ultrapassa τ são retidas. Palavras raras, sensíveis ou que identificam uma pessoa são suprimidas com garantia matemática demonstrável, antes de a taxonomia nascer.

No exemplo ilustrativo que o Google mostra, "running" e "arch support" ficam, porque são高频 e sustentam a categoria, enquanto um termo único de usuário é suprimido. O ponto prático é este: qualquer tema que você não vê no painel pode ter sido cortado nessa etapa, e a sua ausência não prova ausência de demanda.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## O atalho: classificar não gasta privacidade

A parte mais esperta do desenho. Sob privacidade diferencial, qualquer computação feita puramente sobre a saída de um mecanismo já privado é automaticamente privada, sem custo adicional. Isso é a propriedade de pós-processamento.

Como a taxonomia T é gerada exclusivamente a partir do conjunto de palavras já protegidas pelo ruído e pelo limiar, o esquema da árvore inteira é comprovadamente privado. E, por consequência, a etapa seguinte, classificar centenas de milhões de consultas de usuários dentro desse esquema público e seguro, consome orçamento de privacidade zero.

Troque a leitura: O custo da proteção inteiro fica na hora de escolher as palavras, não depois. É por isso que o método pode escalar para o volume inteiro sem pagar privacidade a cada consulta classificada, e é também o motivo de a árvore nascer já protegida, em vez de precisar ser sanitizada consulta por consulta.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Quando a privacidade aperta, o método afina em vez de quebrar

Enquanto o agrupamento geométrico privado sofre precipícios de utilidade quando o ruído entra nos centróides, o algoritmo novo degrada de forma graciosa. Sob parâmetros de privacidade mais apertados, sigma maior, mais ruído, o mecanismo de limiar simplesmente entrega um conjunto menor de palavras de alta confiança.

O modelo de linguagem então sintetiza uma taxonomia um pouco mais grossa, de nível mais alto, feita de temas bem sustentados. O Google mantém 100% de coerência semântica nesse processo, com menos detalhe. A troca é explícita e honesta: mais proteção, menos granularidade.

Para quem usa o relatório, isso tem uma consequência de leitura. Se o painel estiver mostrando categorias amplas e pouco específicas, a explicação pode ser exatamente essa: o orçamento de privacidade do momento deixou passar menos palavras, então a árvore ficou no nível alto. A curva continua confiável; ela apenas não desce em detalhe.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Os rótulos: o porquê da compra, não o nome do produto

Para que a árvore sirva para decidir sortimento, o Google escreveu instruções, os prompts, que emulam um especialista sênior em taxonomia e estratégia de consumo. A primeira é o "porquê" acima do "o quê": as categorias precisam descrever necessidades situacionais ou eventos de vida, como "Dressing for a Wedding" (vestir-se para um casamento) ou "Starting a Fitness Routine" (começar uma rotina de treino), e não substantivos de produto como "Sneakers" ou "Boots", nem etapas do jornada de busca como "Comparing Prices".

A segunda é o paralelismo gramatical: Os prompts impõem frases paralelas no gerúndio entre categorias irmãs, como "Planning Competitive Events & Tournaments" ou "Outfitting a home gym". Isso parece detalhe estético, mas é o que torna a árvore comparável: se um irmão está no infinitivo e outro no substantivo, a leitura lado a lado engana.

A terceira são os fallbacks determinísticos. As cestas obrigatórias "Unknown", para termos puros de produto sem contexto situacional, e "Other" garantem exclusividade mútua e exaustividade coletiva, sem forçar alucinações. Traduzindo: nem tudo precisa caber numa categoria bonita, e o sistema é desenhado para não inventar categoria quando não há contexto.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Escala de produção: auditor automático, classificadores destilados e SMAPE

Colocar o framework para gerar as percepções de desempenho de IA no Google Merchant Center exigiu resolver desafios de sistema e de aprendizado de máquina em mais de cem categorias de produto. Três decisões resolvem essa parte.

Primeiro, qualidade e confiança. Antes de taxonomias geradas por IA serem expostas aos vendedores, elas precisam passar por verificações rigorosas de segurança de marca, jurídico e conformidade com políticas. O Google implementou um auditor automático baseado em modelo de linguagem que varre todos os nós gerados da taxonomia e remove qualquer nó marcado como duvidoso ou em violação, antes de ir ao ar.

Segundo, custo. Depois que o esquema privado existe, classificar centenas de milhões de consultas de busca nessa estrutura é um desafio operacional: rodar inferência de modelo de linguagem em todo o volume é inviável por computação e latência. A solução é treinar classificadores destilados, versões leves do modelo, para rotular o volume inteiro. É uma abordagem híbrida, que junta a profundidade semântica e a proteção de privacidade das taxonomias sintetizadas por LLM com a baixa latência e o custo de computação que a produção exige.

Terceiro, medição. Como o objetivo do produto é dar inteligência de intenção em nível macro, e não rótulos de consulta individual, o Google avalia o desempenho com o SMAPE, o erro percentual médio absoluto simétrico, sobre as distribuições agregadas de temas. A escolha da métrica é coerente com o produto: ela mede a fidelidade da distribuição de tendência que aparece na tela, não a taxa de acerto busca por busca.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Os números

Cada número abaixo vem da documentação oficial e diz uma coisa específica. Vale ler o que cada um não permite concluir, porque o tamanho de um dado raramente é a informação inteira.

- Mais de 1 bilhão de compras por dia no Google: é o volume de gente buscando e comprando produtos na plataforma. Significa que o relatório que você lê é feito sobre uma amostra agregada de um fluxo enorme, não sobre um censo.
- Centenas de categorias de varejo e milhões de buscas comerciais: é a cobertura do recurso AI insights do Google Merchant Center, onde o framework está implantado. Indica a amplitude do catálogo coberto; não indica que qualquer categoria específica tenha granularidade fina.
- Mais de cem categorias de produto: É a escala sobre a qual o deploy exigiu resolver desafios de sistema e de aprendizado de máquina. Confirma que a taxonomia foi construída por domínio de varejo, e não como um experimento único.
- Centenas de milhões de consultas de busca: É o volume classificado dentro da taxonomia já protegida. É esse número que mostra por que inferência de LLM consulta por consulta é inviável e por que existem os classificadores destilados.
- 100% de coerência semântica: é o que o Google mantém quando o ruído aumenta e a taxonomia fica mais grossa. Significa que a árvore continua fazendo sentido em níveis mais altos; não significa que ela continue trazendo o mesmo nível de detalhe.
- 22 de dezembro de 2026: é a data de publicação da descrição do método pelo Google Research, assinada por Alexander Knop e Aymane Lotfi. Serve para situar a informação no tempo e conferir se o que você lê é a versão mais atual.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## O que muda para você

O produto entrega intenção de grupo, não comportamento de uma pessoa. O relatório serve para ler a curva da categoria, decidir o que montar de sortimento, onde ajustar preço e o que antecipar em estoque. Ele não serve para afirmar que um cliente específico fez aquela busca, e cada rótulo que aparece passou antes pelo ruído e pelo corte.

Exemplo: Um lojista de calçados abre o AI insights e vê "Starting a Fitness Routine" subindo entre os temas de nível alto, com "running" e "arch support" entre as palavras que passaram pelo limiar. A leitura correta é que uma demanda situacional de começo de rotina está ganhando tração no agregado, o que sustenta montar um conjunto de treino com tênis e resolvedor de arco, comunicar em termos de rotina e antecipar estoque desses itens. A leitura errada seria concluir que um cliente conhecido começou a treinar, ou que uma busca específica dele apareceu no relatório.

Imagine agora que um tema muito específico, de nicho, sumiu do painel. Como a palavra rara é suprimida antes de a taxonomia nascer, o desaparecimento pode ser efeito do ruído e do limiar, não prova de que a demanda secou. Por isso o número que sobra no painel é o número que aguentou proteção, e é nele que dá para planejar sem expor quem pesquisou.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## O que fazer hoje

O caminho abaixo segue a lógica da árvore: Ler de cima para baixo e tratar o nível alto como decisão. Nenhuma etapa exige abrir a caixa-preta do método.

1. Abra o AI insights no Google Merchant Center e identifique os temas de nível mais alto da sua categoria. Resultado esperado: você tem a lista de categorias que aguentaram o ruído e o limiar, a camada que o produto entrega como inteligência macro de intenção.
2. Descarte, na sua leitura, os substantivos de produto e as etapas da jornada de busca. As categorias válidas descrevem necessidade situacional ou evento de vida, não "Sneakers" nem "Comparing Prices". Resultado esperado: sobram rótulos que dizem o porquê da compra e que podem virar decisão de sortimento.
3. Separe o que caiu em "Unknown" e "Other" e trate esse volume como sinal de contexto ausente, não como tema. Resultado esperado: você entende que parte do tráfego é termo puro de produto, sem situacão, e não força essa parcela em categoria inventada.
4. Escolha uma categoria-irmã que subiu e defina a ação dela: sortimento, comunicação e reposição. Resultado esperado: cada tema de nível alto vira uma decisão escrita, com produto, mensagem e estoque amarrados a ele.
5. Trate o resto como direção, não como número, e reavalie antes de comprometer compra pesada. Resultado esperado: você planeja com a camada que aguenta proteção e não transforma categoria agregada em afirmação sobre pessoa.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## O que conferir

Antes de transformar tendência em decisão de compra, vale separar o que o painel mostra do que é leitura sua sobre ele.

- Confirme o recorte do número: O AI insights cobre centenas de categorias de varejo e milhões de buscas comerciais, e o deploy envolveu mais de cem categorias de produto. Amplitude de cobertura não é sinônimo de granularidade dentro da sua categoria.
- Lembre-se de que a contagem exibida passou por ruído gaussiano discreto e por limiar. Um tema ausente do painel pode ter sido suprimido por ser raro, sensível ou identificador, sem que a demanda tenha desaparecido.
- Entenda o efeito do orçamento de privacidade: com sigma maior, o limiar deixa passar menos palavras e a árvore fica mais grossa. Se a sua leitura estiver ampla e pouco específica, a causa pode ser esse ajuste, e não o mercado.
- Não use o relatório para afirmar comportamento individual. O objetivo do produto é inteligência de intenção em nível macro, e a avaliação é feita por SMAPE sobre distribuições agregadas de temas.
- Nó de taxonomia é resultado de geração por modelo de linguagem, ainda que passe por auditor automático que poda nós duvidosos ou em violação às políticas do Merchant Center antes de ir ao ar. Se alguma categoria parecer fora do seu contexto, ela é uma saída de sistema a ser conferida, não uma verdade.
- A lista completa de limitações dos embeddings não está disponível integralmente no texto da fonte, que termina cortado no meio da seção sobre o desvio com perda. Use, então, as três gargalos que a fonte declara: perda de sutileza semântica, cegueira a temas emergentes e precipício de utilidade da privacidade diferencial.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Glossário

- CAILOPE: Conversational Architecture for LLM-Led Iterative Organization and Partitioning Engine, o framework embedding-free do Google que descobre temas direto no texto discreto com modelos de linguagem.
- Descoberta de temas não supervisionada: Encontrar os assuntos que aparecem num corpus de texto sem que ninguém tenha rotulado os documentos antes.
- Embedding: Representação numérica, um ponto em espaço vetorial, que resume o sentido de um texto para que textos parecidos fiquem perto.
- Embedding-free: Método que trabalha só com texto discreto, sem projetar nada em vetor contínuo.
- TF-IDF, Word2Vec e encoders de Transformer: métodos clássicos e modernos para mapear texto em vetores contínuos.
- K-means, Gaussian Mixture Models e (H)DBSCAN: algoritmos de agrupamento geométrico usados no espaço vetorial.
- K-anonimato: regra antiga de privacidade que só publicava a string de busca se ela aparecesse muitas vezes, evitando que um registro identificasse uma pessoa.
- Leakage: Vazamento, o risco de o relatório revelar informação sobre um usuário específico.
- Privacidade diferencial (DP): Garantia matemática de que publicar resultados não entrega quem参与了 a busca.
- Epsilon: Medida do orçamento de privacidade; valor menor significa privacidade mais apertada.
- Sigma (σ):量 do ruído aplicado; sigma maior significa mais ruído e mais proteção.
- Distribuição gaussiana discreta NZ(0, σ²): A fonte de ruído somado a cada contagem de palavra no histograma.
- Histograma de frequência: Tabela que conta quantas vezes cada palavra aparece.
- Limiar τ (tau): O corte que decide quais palavras, depois de ruidosas, seguem adiante para a taxonomia.
- Seleção de partição privada: O procedimento de somar ruído e aplicar o limiar antes de publicar qualquer palavra.
- Propriedade de pós-processamento: Regra da privacidade diferencial que torna qualquer cálculo feito sobre uma saída já privada automaticamente privado, sem custo extra de orçamento.
- Taxonomia (T): A árvore de categorias proposta pelo modelo a partir das abstrações protegidas.
- Abstraction, Synthesis e Assignment: As três operações do método, que comprimem cada busca em unidades semânticas, propõem a árvore e encaixam cada item nela.
- Uncovered: Bucket de fallback que recebe o que não cabe na taxonomia.
- Bucket genérico: Grupo amplo e sem nome que absorve temas emergentes quando o agrupamento vetorial é fixo.
- Precipício de utilidade (utility cliff): Colapso rápido da qualidade de agrupamentos geométricos privados quando o orçamento de privacidade aperta.
- Prompts: Instruções escritas dadas ao modelo de linguagem para orientar o que ele deve gerar.
- Classificador destilado: Versão leve de um modelo, treinada a partir de um modelo maior, usada para rotular grandes volumes com pouca latência e custo.
- SMAPE: Symmetric Mean Absolute Percentage Error, erro percentual médio absoluto simétrico, métrica aplicada às distribuições agregadas de temas.
- Merchant Center: Plataforma do Google onde o recurso AI insights entrega os temas aos vendedores.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Para onde ir depois

A descrição do método no Google Research é a fonte primária e traz links rápidos para o artigo de 2026, o artigo de 2025 e o Google Merchant Center. Ler os dois artigos na ordem resolve a dúvidas de evolução do método, do protótipo ligado a agrupamento vetorial até o framework atual.

Na semana seguinte, reaplique o mesmo procedimento de leitura na sua segunda categoria mais importante, comparando os temas de nível alto com o que você já planejou para o estoque. Se quiser aprofundar o conceito geral, estude os termos do glossário em duas frentes: a dos métodos antigos (TF-IDF, Word2Vec, k-means, k-anonimato) e a dos mecanismos novos (gaussiana discreta, limiar, pós-processamento de DP). É nessa dobra que se entende por que trocar vetor por texto protege sem quebrar a leitura.

- Ler a descrição do método no blog do Google Research, com os links rápidos para o artigo de 2026, o artigo de 2025 e o Google Merchant Center.
- Repetir a leitura de temas de nível alto na sua segunda categoria mais importante e comparar com o planejamento de estoque já feito.
- Estudar os métodos antigos do glossário e, na sequência, os mecanismos de privacidade do novo método, na ordem em que aparecem na árvore de decisões.

Fonte: <https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/>

## Além do vídeo

- O Google cita, como contexto de uso, o que o consumidor busca: "preparing for a marathon", "furnishing a small apartment" ou "shopping for a summer wedding" como exemplos de contexto que ajudam negócios de todos os tamanhos a antecipar demanda e desenhar catálogos.
- Entre as categorias proibidas nos rótulos estão etapas da jornada de busca, como "Comparing Prices", além de substantivos de produto.
- Os exemplos de paralelismo gramatical entre categorias irmãs são "Planning Competitive Events & Tournaments" e "Outfitting a home gym".
- As contribuições e os coautores do trabalho estão registrados: é uma colaboração entre Google Research e Google Shopping.
- A publicação é etiquetada nas áreas de Machine Intelligence, Natural Language Processing, Responsible AI e Security, Privacy and Abuse Prevention.
- O Google fecha afirmando que a descoberta não supervisionada de temas não exige mais o desvio pelo espaço vetorial contínuo, com hierarquias interpretáveis, melhor detecção de tendências emergentes e privacidade diferencial matematicamente consistente.
