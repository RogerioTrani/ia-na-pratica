# Pare de resumir o arquivo antes de mandar

_2026-12-29 · noticia_

O Google publicou, entre setembro e novembro de 2026, a família Gemini 4 de modelos, Argon, Carbon, Neon e Hydrogen, e lançou em 15 de dezembro o Gemini Decision 2, apresentado como um modelo de decisão. A notícia se apoia num teste específico, o GraphWalks, que na variante BFS (busca em largura) usa textos de 256 mil a 1 milhão de tokens e é medido por F1: o Gemini 4 Neon marca 95,2% de F1 nessa prova, contra 80,1% do GPT-6.2 Sol e 66,8% do Claude Opus 5.5. Depois de ler esta apostila você entende o que cada número mede e onde essa família perde, e consegue rodar na sua própria pilha de documentos o teste de duas perguntas. Você também sai sabendo por onde começar: quais portas de entrada existem, o que muda no código para usar o modelo de decisão e o que conferir antes de confiar num benchmark publicado pelo próprio fabricante.

## O fato

Entre setembro e dezembro de 2026 o Google empilhou anúncios em torno da família Gemini 4: o Argon abriu a série, o Carbon veio em outubro como o próximo modelo de fronteira e foi listado como disponível em novembro, o Neon e o Hydrogen chegaram em novembro, e em dezembro entraram o Helium, que assumiu o topo da página de modelos do Google DeepMind, e o Titanium, voltado a defesa cibernética de fronteira. No dia 15 de dezembro de 2026 o Google publicou também o Gemini Decision 2, um modelo voltado a decisões em escala, disponível no mesmo dia via Gemini Decisions API no Google AI Studio e em prévia pública no Gemini for business.

O ponto que sustenta a mudança é a natureza do teste em que o Neon se destaca, e não um recorde. A página de modelos mostra o Gemini 4 Neon com 95,2% de F1 no GraphWalks 256k a 1M na variante BFS (busca em largura), abaixo dos 96,2% do Gemini 4 Carbon na mesma prova. Entre os modelos de outros fornecedores nessa tabela, o GPT-6.2 Sol marca 80,1% e o Claude Opus 5.5 fica em 66,8%.

A consequência prática é concreta: O hábito de resumir um arquivo antes de mandá-lo para a IA nasceu de uma limitação de espaço. Quando o documento inteiro cabe na conversa e o modelo consegue percorrer o texto de ponta a ponta, essa etapa deixa de ser obrigatória e passa a ser apenas mais uma escolha, agora com custo informado.

Fonte: Página de modelos do Google DeepMind e anúncio oficial do Gemini Decision 2 no blog do Google.

Fonte: <https://deepmind.google/models/gemini>

## Por que isso importa: o resumo deixa de ser obrigatório

Token é a unidade de texto que o modelo processa de uma vez. Toda conversa com um modelo de linguagem tem um limite de tokens que cabem na janela de contexto, e durante anos esse limite foi apertado o bastante para obrigar um passo intermediário: antes de mandar um contrato, uma planilha ou um conjunto de atas, a pessoa resumia, cortava ou escolhia trechos. O resumo era uma concessão ao espaço, não uma decisão editorial.

Quando a janela cresce para a casa do milhão de tokens, a concessão perde a razão de existir. Manda-se a pilha inteira e pergunta-se depois. O efeito colateral do resumo antigo era exatamente o que ele prometia economizar: o trecho cortado não chega ao modelo, e portanto não pode voltar na resposta. Um número que estava num rodapé de página sumido do resumo não aparece em lugar nenhum, por melhor que seja a pergunta.

Com esse fôlego, o que pesa deixa de ser o tamanho do arquivo e passa a ser a organização da pilha. Um modelo que percorre centenas de páginas precisa de âncoras para saber onde está cada informação: nome de arquivo, título interno, data. A pilha bem nomeada vira o mapa que o modelo usa para caminhar. Uma pilha bagunçada, com arquivos sem título e sem data, continua difícil mesmo com contexto longo, porque o modelo acha o trecho mas não sabe a que documento ele pertence.

O segundo efeito é de custo e arquitetura. Se o documento cabe na requisição, boa parte das pipeline de pré-processamento, chunking, resumo em cascata, recorte manual, vira opcional. Isso não significa abandonar essas técnicas: significa que elas passam a ser escolha de desempenho e preço, e não exigência do modelo.

Fonte: <https://deepmind.google/models/gemini>

## Gemini 4: Argon, Carbon, Neon, Hydrogen

A série leva nome de elemento químico, e a ordem de chegada aparece na lista de anúncios da página do Google DeepMind. Entender essa ordem importa porque os números de benchmark são sempre por modelo: uma tabela é do Neon, outra é do Hydrogen, outra é do Carbon, e misturar as linhas gera afirmação errada sobre o produto errado.

- Setembro e outubro de 2026: O Google anuncia o Gemini 4 Argon, descrito como a nova era de inteligência de fronteira, com anúncios derivados para robótica e para o desenvolvimento responsável do modelo. O Argon é o modelo incluído nos planos Google AI Pro e Ultra.
- Outubro de 2026: Anúncio do Gemini 4 Carbon, apresentado como o próximo modelo de fronteira da série.
- Novembro de 2026: A lista registra que o Gemini 4 Carbon está disponível e traz os anúncios do Gemini 4 Neon e do Gemini 4 Hydrogen.
- Dezembro de 2026: no dia 15 é publicado o Gemini Decision 2, apresentado como o mais recente modelo de decisão do Google.
- Cada modelo tem sua própria página de metodologia de avaliação, o que permite conferir como um número foi medido antes de usá-lo numa decisão de produto.

Fonte: <https://deepmind.google/models/gemini>

## GraphWalks: o teste que percorre o arquivo inteiro

O GraphWalks é um teste de longo contexto; a variante publicada usa busca em largura (BFS), de 256 mil a 1 milhão de tokens, medida por F1. Para responder certo, o modelo precisa localizar no arquivo os nós alcançáveis à profundidade pedida, sem pular trechos no meio do caminho. É o comportamento que se quer quando a pergunta real é em qual documento deste lote está aquela cláusula, ou o que liga o documento A ao documento C.

A sigla BFS significa busca em largura, o percurso clássico nível por nível: o modelo explora primeiro todos os vizinhos de um ponto antes de avançar uma camada. É uma forma exigente de caminhar porque pune o modelo que para de procurar cedo demais. A faixa de tamanho testada vai de 256 mil a 1 milhão de tokens.

Os resultados publicados na página do Google DeepMind colocam a família no topo da tabela em que ela aparece, e a distância é grande o suficiente para mudar a conversa sobre arquitetura, não só sobre modelo.

Importa ler esses números com o recorte no lugar: cada valor é uma comparação dentro da tabela de um modelo específico, com os rivais que aquela tabela lista, nas avaliações do próprio Google. O 95,2% do Neon e o 96,2% do Carbon vêm de tabelas diferentes, mas da prova de mesmo nome: GraphWalks 256k a 1M, BFS (F1).

- Tabela do Gemini 4 Neon, GraphWalks 256k a 1M, BFS (F1): Neon 95,2%, GPT-6.2 Sol 80,1%, Claude Opus 5.5 66,8%.
- Tabela do Gemini Helium, mesma prova: Helium 86,8%, Claude Sonnet 5.5 77,9%, GPT-6.1 Terra 76,0%, Gemini Hydrogen 58,5%.
- Tabela do Gemini 4 Carbon, mesma prova: Carbon 96,2%, Gemini 4 Argon 84,2%, GPT-6 71,8%, Claude Opus 5.5 66,8%, Claude Fable 5.1 65,0%.
- Memória em vídeo longo, tabela do Neon, LVBench: Neon 89,0%, GPT-6.2 Sol 87,6%, Claude Opus 5.5 83,7%.

Fonte: <https://deepmind.google/models/gemini>

## Índices gerais e onde o Neon fica atrás

Índice geral de capacidade agrega várias provas num número só, o que é útil para ordenar modelos e inútil para justificar uma decisão de projeto. Os dois índices que aparecem nas tabelas da página do Google são o AA Index e o Vals Index, cada um medido em versão própria. Antes de comparar um índice com outro, repare na versão: AA Index v5.0.1 e AA Index v5.1 não são a mesma régua, e o número de um não se compara ao do outro.

A leitura honesta dessas tabelas inclui as linhas em que a família perde. No Neon, são três provas em que o Claude Opus 5.5 ou o GPT-6.2 Sol ficam à frente, sempre por margem pequena. Isso não invalida o resultado de longo contexto; ele só diz que o ganho não é uniforme em todas as tarefas.

Para quem escolhe modelo por trabalho, a consequência é direta: usar o número da prova que parece com o seu caso, e não o índice geral. Se o seu problema é percorrer arquivo grande, a linha relevante é a do GraphWalks. Se é terminal, é o Terminal-Bench. Se é leitura de gráfico, é o Chartography.

- AA Index v5.1, tabela do Helium: Helium 55 pontos, Claude Sonnet 5.5 52, Gemini Hydrogen 50, GPT-6.1 Terra 47.
- AA Index v5.0.1, tabela do Neon: Neon 61 pontos, Claude Opus 5.5 59, GPT-6.2 Sol 57.
- Vals Index v2.2, tabela do Neon: Neon 70,9%, Claude Opus 5.5 70,1%, GPT-6.2 Sol 66,1%.
- Onde o Neon perde por pouco, Terminal-Bench 4.1 (cheating adjusted): Neon 65,2% contra 65,8% do Claude Opus 5.5; o GPT-6.2 Sol marca 61,5%.
- Onde o Neon perde por pouco, FrontierCode 2.0 (Main score): Neon 46,2% contra 47,3% do Claude Opus 5.5; o GPT-6.2 Sol marca 43,8%.
- Onde o Neon perde por pouco, Chartography: Neon 73,5% contra 75,1% do GPT-6.2 Sol; o Claude Opus 5.5 marca 66,3%.
- Onde o Helium perde, Terminal-Bench 4.1 (cheating adjusted): Helium 60,0% contra 63,9% do Claude Sonnet 5.5; o Hydrogen marca 59,7% e o GPT-6.1 Terra, 53,3%.
- Tabela do Carbon, para referência de um modelo anterior da geração Gemini 4: AA Index v5.0 com 59 pontos do Carbon, contra 58 do Claude Opus 5.5, 57 do GPT-6 e 50 do Argon.

Fonte: <https://deepmind.google/models/gemini>

## As tabelas de código: onde quem programa deve olhar

Código é a tabela que mais mexe com quem constrói produto, e também a mais sensível ao método de medição. SWE-sweep, por exemplo, aparece com sufixos diferentes conforme a prova: provider harness costuma ser a estrutura de agente do próprio fornecedor do modelo, e mini-SWE harness é uma estrutura de agente mínima, mais simples. Os dois números de um mesmo modelo podem divergir muito, e comparar provider harness de um modelo com mini-SWE de outro é erro comum.

CursorBench 4.1 mede o agente programando dentro do editor, cenário próximo do uso real de quem escreve código com IA no dia a dia. Antigravity CLI é a linha de comando da plataforma de agentes do Google, e aí vale ler a tabela com atenção: nessa linha existem células vazias nos concorrentes, sinal de que o valor não foi publicado, não de que o concorrente marcou zero.

As provas de segurança de software, CWE-Bench v2, SEC-bench Pro, WebExploitBench v1.2, interessam a quem usa modelo para achar falha em código, e também são o exemplo mais claro de lacuna: em pelo menos duas linhas da tabela do Neon o concorrente aparece sem número.

- SWE-sweep, provider harness, tabela do Neon: Neon 39,0%, Claude Opus 5.5 10,1%, GPT-6.2 Sol 8,3%.
- Mini-SWE harness, tabela do Neon: Neon 12,8%, GPT-6.2 Sol 11,6%, Claude Opus 5.5 3,6%.
- SWE-sweep mini-SWE, tabela do Helium: Helium 9,1%, GPT-6.1 Terra 6,2%, Claude Sonnet 5.5 6,1%, Gemini Hydrogen 5,3%.
- Antigravity CLI, tabela do Helium: Helium 18,9% contra 13,5% do Gemini Hydrogen; a tabela não traz valor para GPT-6.1 Terra e Claude Sonnet 5.5.
- CursorBench 4.1, tabela do Neon: Neon 65,4% contra 58,1% do Claude Opus 5.5; o GPT-6.2 Sol aparece sem número.
- CWE-Bench v2, tabela do Neon: Neon 70,7%, Claude Opus 5.5 67,1%, GPT-6.2 Sol 66,0%.
- SEC-bench Pro, tabela do Neon: Neon 90,5%, GPT-6.2 Sol 88,3%, Claude Opus 5.5 sem número. WebExploitBench v1.2: Neon 51,3%, Claude Opus 5.5 37,1%, GPT-6.2 Sol sem número.

Fonte: <https://deepmind.google/models/gemini>

## Agente, vídeo e matemática: os testes que simulam trabalho

Uma parte importante dessas tabelas não mede pergunta e resposta, mede agente trabalhando: tocar uma tarefa em vários passos, mexer numa planilha, assistir a um vídeo longo e responder sobre ele, repetir a mesma automação com o mesmo resultado. É o formato mais próximo de uso em produção, e por isso o mais útil para decidir.

Pass^5, que aparece no AutomationBench v1.5, é a variante mais exigente desse tipo de teste: a tarefa precisa ser acertada cinco vezes seguidas para contar como acerto. Um número alto nessa linha fala de consistência, não de inteligência em prova única. Cheating adjusted, que aparece no Terminal-Bench 4.1, significa outra coisa: o resultado é recalculado depois de descartar execuções em que o modelo trapaceou, por exemplo lendo a resposta de um lugar que não deveria. É um ajuste de higiene de medição, e comparar um valor cheating adjusted com um valor bruto é erro de leitura.

Vending-Bench 2 usa outra métrica: O saldo em dólares de uma simulação de operação, e ali o número alto significa decisão melhor ao longo de muitas rodadas, não acerto numa pergunta. OSWorld-2.1 mede uso de computador num subconjunto offline, e é uma das linhas em que o Hydrogen fica atrás do Claude Sonnet 5.5.

- AutomationBench v1.5 (Pass^5), tabela do Helium: Helium 52,0%, Gemini Hydrogen 44,0%, Claude Sonnet 5.5 35,0%, GPT-6.1 Terra 24,0%.
- Agents' Last Exam v1.1 (ALE Claw), tabela do Helium: Helium 74,3%, Claude Sonnet 5.5 68,8%, Gemini Hydrogen 67,3%, GPT-6.1 Terra 65,0%.
- Agents' Last Exam v1.1, tabela do Neon: Neon 75,8%, GPT-6.2 Sol 73,0%, Claude Opus 5.5 71,6%.
- Video-MME-v2 (Group score), de compreensão de vídeo, tabela do Helium: Helium 64,6%, Gemini Hydrogen 64,1%, GPT-6.1 Terra 56,7%, Claude Sonnet 5.5 49,0%.
- LVBench, memória em vídeo longo, tabela do Neon: Neon 89,0%, GPT-6.2 Sol 87,6%, Claude Opus 5.5 83,7%.
- HLE-Diamond, bateria de perguntas de especialista: 64,7% do Helium contra 58,8% do Hydrogen, 53,3% do Sonnet 5.5 e 47,3% do Terra; na tabela do Neon, 71,3% contra 67,9% do Opus 5.5 e 64,0% do GPT-6.2 Sol.
- RiemannBench, matemática, tabela do Neon: Neon 84,0%, Claude Opus 5.5 80,0%, GPT-6.2 Sol 80,0%.
- MKA Climb WSR, compreensão multimodal: Helium 53,8% contra 53,4% do Hydrogen, 52,0% do Sonnet 5.5 e 43,8% do Terra; na tabela do Neon, 56,5% contra 53,0% do Opus 5.5 e 52,7% do GPT-6.2 Sol.
- Terminal-Bench Science, tabela do Helium: Helium 61,0% (native harness) contra 59,9% do Sonnet 5.5, 58,3% do Terra e 52,9% do Hydrogen; na tabela do Neon, 70,5% contra 68,0% do GPT-6.2 Sol e 63,3% do Opus 5.5.
- Vending-Bench 2, saldo em caixa, tabela do Hydrogen: Hydrogen $14.549, Claude Sonnet 5.5 $11.165, GPT-6.1 Terra $9.107. OSWorld-2.1 (subconjunto offline): Hydrogen 77,6% contra 83,9% do Sonnet 5.5 e 74,2% do Terra.

Fonte: <https://deepmind.google/models/gemini>

## Gemini Decision 2: o modelo que decide em escala

Um modelo de decisão não escreve texto. Ele recebe a sua entrada, texto, imagem, áudio, vídeo ou PDF, junto com perguntas fixas e devolve, num único passo, uma probabilidade para cada opção. É outro desenho de modelo: em vez de gerar palavra por palavra, ele pontua. Isso o torna rápido e barato para tarefas de classificação, checagem e roteamento, que hoje costumam ser feitas com um modelo generativo escrendo uma justificativa que ninguém lê.

O Google lançou o Gemini Decision 2 no dia 15 de dezembro de 2026, disponível no mesmo dia pela Gemini Decisions API no Google AI Studio e em prévia pública no Gemini for business, via Gemini Decisions API no Google Cloud. O anúncio afirma que o modelo é fronteira no índice de decisões da Artificial Analysis, com alta de 13 pontos em relação à versão anterior e empate na primeira posição com 79 pontos, e que roda mais rápido que o Gemini Decision 1, com latência de ponta a ponta da API entre 120 e 170 ms. As melhorias apresentadas vêm das avaliações do próprio Google.

O anúncio descreve cinco áreas com o maior salto prático: avaliação de documentos e transcrições longas, com dezenas de checagens de conformidade e de rubrica sobre contratos, PDFs e históricos de agente em até 256 mil tokens numa única requisição; julgamento de imagem e vídeo, incluindo verificar o estado da tela antes de clicar; tarefas complexas e intensivas em conhecimento, com referência a provas como AA-Omniscience-Decision e MMLU-Pro; roteamento de agente e escolha de ferramenta, decidindo quando chamar uma ferramenta, mandar a consulta para um modelo Gemini mais rápido ou escalar para um raciocínio mais fundo; e ranqueamento no contexto, para reordenar documentos ou produtos numa única chamada.

Também faz parte do contexto o volume: O anúncio diz que, desde o lançamento da Gemini Decisions API no mês anterior, equipes do Google e desenvolvedores externos avaliaram mais de 30 bilhões de decisões pela API. Usos internos citados: o YouTube avalia sinais de qualidade de conteúdo para o sistema de recomendação, e a equipe de recuperação do Google Shopping converte uma instrução longa com mais de dez preferências de qualidade numa única decisão sobre se uma oferta é boa para o comprador. Nos exemplos publicados, o modelo percorre 100 acordos em PDF em menos de 1 segundo e marca 97 assinados e 3 sem assinatura, e avalia 10 checagens de sim e não em paralelo num vídeo, fechando 2.330 decisões em 9,7 segundos.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/>

## O exemplo oficial: três perguntas numa chamada só

O bloco abaixo é o exemplo publicado pelo Google no anúncio do Gemini Decision 2: uma única chamada avalia um vídeo com três tipos de pergunta diferentes. Ele vale como material de leitura porque mostra exatamente o que muda num modelo de decisão em relação a um modelo generativo.

O primeiro tipo é o noul, a pergunta de sim ou não, que devolve uma probabilidade. O segundo é o choice, a escolha entre opções fixas declaradas no próprio pedido, e o terceiro é o score, a nota numa rubrica cujos níveis também são escritos por você. Cada um retorna um campo diferente, e no caso do score a resposta traz também a confiança associada.

Repare na estrutura: O input é uma lista, e dentro dela vem o endereço do arquivo, o tipo de mídia e a resolução. As perguntas formam um dicionário em que a chave é o nome que você der àquela checagem. Para adaptar ao seu caso, você troca o arquivo, troca as perguntas e mantém o desenho: uma entrada, muitas perguntas, uma passada.

Exemplo de leitura do resultado: Se a sua checagem de sim e não devolve uma probabilidade baixa e a sua rubrica devolve nota intermediária com confiança baixa, o comportamento esperado é encaminhar para revisão humana em vez de automatizar a decisão. O score sozinho não diz se o item está bom; ele diz com que força o modelo associa aquele item àquele nível da rubrica.

```
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})

result = client.decisions.create(
    model="gemini-decision-2",
    input=[
        {
            "type": "video",
            "uri": "https://storage.googleapis.com/generativeai-downloads/videos/ForBiggerBlazes.mp4",
            "mime_type": "video/mp4",
            "resolution": "low",
        },
    ],
    questions={
        "has_fire": {
            "type": "noul",
            "instructions": "Does the video show fire or flames?",
        },
        "format": {
            "type": "choice",
            "instructions": "Classify the video format.",
            "criteria": {
                "advertisement": "Product ad or commercial.",
                "tutorial": "How-to guide or walkthrough.",
                "news": "News report or interview.",
            },
        },
        "action_intensity": {
            "type": "score",
            "instructions": "Rate the visual action intensity of the clip.",
            "criteria": [
                "Calm scene with minimal motion.",
                "Moderate movement or cuts.",
                "Fast-paced action with dramatic effects.",
            ],
        },
    },
)

print("has_fire:", round(result.answers["has_fire"].noul, 2))
print("format:", result.answers["format"].choice)

intensity = result.answers["action_intensity"]
print(f"intensity={intensity.score:.2f} confidence={intensity.confidence:.2f}")
```

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/>

## Preço, cobrança e migração

O desenho da cobrança é o que mais pesa para quem automatiza, e o do Gemini Decision 2 é incomum: a entrada compartilhada é cobrada uma vez por requisição, não importa quantas questões você avalie contra ela, e não há cobrança por token de saída nem por raciocínio variável. Numa tarefa de checagem em que a mesma entrada recebe dez perguntas, o preço é o de uma entrada e dez decisões.

- Preço publicado: $0,10 por 1M de tokens de entrada e $0 por tokens de saída.
- Nível sem custo: Há tier gratuito no Google AI Studio para prototipagem, o que permite testar antes de comprometer orçamento.
- Regra de cobrança: A entrada compartilhada é cobrada uma vez por requisição, independentemente de quantas questões sejam avaliadas, sem cobrança por tokens de saída nem por thinking variável.
- Para quem já usa a versão anterior do modelo de decisão: atualize o identificador do modelo no código pelo nome que aparece na tela e siga o guia de migração publicado com o anúncio.
- Primeiro contato: Chave de API no Google AI Studio, teste no Decisions API Playground e leitura dos guias de Python, JavaScript e REST na documentação da Decisions API.
- Empresas: Prévia pública no Gemini for business, usando a Gemini Decisions API no Google Cloud. Prévia pública não é disponibilidade geral.
- Ecossistema listado no anúncio: Funciona com OpenRouter, LangChain, Vercel, LiteLLM, Pydantic AI, Pipecat, LiveKit e OpenCode, além dos SDKs google-genai.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/>

## Onde você já pode usar

A página do Google DeepMind lista sete portas de entrada para o Gemini, e elas se distinguem também pelo tipo de uso: algumas são produtos prontos para uso, outras são ambientes de desenvolvimento e duas exigem instalar um programa na sua máquina.

- Uso direto: Try in Gemini e AI Mode, para conversar e perguntar sem configurar nada.
- Para construir: Google AI Studio, descrito como o caminho mais rápido do prompt à produção, e Gemini API, para começar a desenvolver com os modelos.
- Ambiente com download: Google Antigravity, a plataforma de desenvolvimento orientada a agentes, e Android Studio, o IDE oficial para desenvolvimento de apps Android. Nestas duas é preciso instalar.
- Para empresa: Gemini platform, voltada a construir, publicar e governar agentes e apps prontos para produção.
- Assinatura: O Gemini 4 Argon está incluído nos planos Google AI Pro e Ultra.
- Programas com seleção: Cientistas acadêmicos e independentes podem solicitar o nível máximo de uso no Google Antigravity sem custo por 6 meses, sujeito a elegibilidade, capacidade e seleção; defensores de cibersegurança podem se candidatar ao Fairwind Program.

Fonte: <https://deepmind.google/models/gemini>

## Prova de quem usa

Os depoimentos publicados na página do Google vêm das empresas que testaram, cada uma com a sua medição, no seu material e com o seu método. Isso os torna úteis como sinal de direção e inúteis como promessa: nenhum deles é resultado independente, e vários são explicitamente apresentados como avaliações iniciais ou internas.

Leia cada um com o dono colado no número. Um ganho de 14% na avaliação de uma empresa de gestão de conteúdo não é um ganho de 14% no seu caso, e um resultado em dados sintéticos ainda não é resultado em dados reais de produção.

- A Box mede 14% de melhoria de acerto do Argon sobre o Gemini 3.1 Pro na avaliação da própria empresa, com destaque para ligar evidência entre o conjunto de documentos, inclusive detalhes embutidos em figuras.
- A Cartwheel relata corte de quase 100 vezes no tempo de execução e redução de 90% no uso de tokens ao transformar vídeo comum em cena 3D pronta para física, nos benchmarks da empresa.
- A Kepler afirma que, nos benchmarks internos de análise financeira, o modelo chegou aos modelos de referência montados por analista em mais de 99% dos números.
- A MinutaIA conta que, em um dos testes, o modelo superou o gabarito do especialista humano ao trazer um detalhe juridicamente relevante que havia passado despercebido.
- A Quadrillion descreve o Argon rodando as avaliações internas de pesquisa em 1,5 vez mais velocidade que modelos pares, a um quarto do custo por tarefa. A afirmação de que o Neon é o primeiro modelo que se esforça sem um humano observando é do chief scientist da empresa e não vem com número.
- A Ambience Healthcare relata maior recall e maior especificidade de código ICD-10 entre os modelos avaliados em mais de 200 prontuários longitudinais sintéticos, e informa que a validação em prontuários reais ainda está em curso.
- A Deloitte descreve conclusão bem-sucedida em 100% das tarefas de longa duração nas avaliações iniciais da empresa; a LexisNexis, a Quora, a Amplitude, a Axiom Bio e a Roboflow também publicam resultados de avaliações próprias, iniciais ou internas.

Fonte: <https://deepmind.google/models/gemini>

## Os números

![F1 na busca BFS do GraphWalks, no trecho de 256 mil a 1 milhão de tokens](figuras/13-os-numeros.png)

_F1 na busca BFS do GraphWalks, no trecho de 256 mil a 1 milhão de tokens_

Cada número abaixo vem de uma tabela específica ou do anúncio oficial, e o que está escrito ao lado dele é o que ele sustenta e o que ele não sustenta.

- Até 1 milhão de tokens: O tamanho de documento que a prova GraphWalks cobre no trecho de 256 mil a 1 milhão. Não diz quantos arquivos cabem numa conversa nem qual é o limite de cada superfície de uso.
- 95,2%: acerto do Gemini 4 Neon na busca BFS do GraphWalks, comparado a 80,1% do GPT-6.2 Sol e 66,8% do Claude Opus 5.5 na mesma linha. É F1, medida que combina acerto e completude do caminho, não porcentagem de arquivos bem lidos.
- 55 pontos: o AA Index v5.1 do Gemini Helium, contra 52 do Claude Sonnet 5.5, 50 do Hydrogen e 47 do GPT-6.1 Terra. Índice agregado, versão específica: não comparável ao AA Index v5.0.1.
- 13 pontos: a alta apontada pelo anúncio do Gemini Decision 2 no índice de decisões da Artificial Analysis.
- 120 a 170 ms: a latência de ponta a ponta da API informada no anúncio. É o tempo da chamada de decisão, não o tempo de uma conversa inteira com um documento de 1 milhão de tokens.
- $0,10 por 1M de tokens de entrada e $0 na saída: o preço publicado do Gemini Decision 2, com cobrança da entrada uma vez por requisição. Não é preço dos modelos generativos da família.
- Mais de 30 bilhões: O volume de decisões avaliadas pela API desde o lançamento da Gemini Decisions API, no mês anterior ao anúncio. Dado do próprio Google, sem auditoria externa.
- 14% e mais de 99%: ganho do Argon sobre o Gemini 3.1 Pro na avaliação da Box e a taxa em que o modelo chegou ao referencial de analista nos benchmarks internos da Kepler. Cada um vale para o conjunto de dados da empresa que mediu.
- Quase 100 vezes e 90%: A redução de tempo de execução e de uso de tokens relatada pela Cartwheel nos benchmarks internos dela.
- 2.330 decisões em 9,7 segundos e 100 PDFs em menos de 1 segundo: os exemplos de escala publicados no anúncio do Google, com 97 documentos assinados e 3 sem assinatura detectados.

Fonte: <https://deepmind.google/models/gemini>

## O que muda para você

Imagine que você tem uma pasta com contratos, atas e relatórios de um trimestre e precisa responder a perguntas de conformidade sobre ela. O movimento antigo era reduzir cada arquivo a um resumo, colar os resumos e torcer para o trecho relevante ter sobrevivido ao corte. Com contexto desse tamanho, o movimento passa a ser mandar os arquivos inteiros e gastar o seu esforço em nomear e datar a pilha, porque é isso que o modelo usa como mapa.

O teste que decide se você ainda precisa resumir leva dez minutos e usa duas perguntas sobre a mesma remessa. Repita com a versão resumida dos arquivos e compare. Se a resposta cair, o resumo estava cortando informação de que você dependia. Se não cair, o resumo continua sendo uma boa escolha de custo e velocidade, agora feita de propósito, não por obrigação.

Para quem automatiza checagens, a mudança é de arquitetura. Perguntas fixas sobre uma entrada grande, contrato, transcrição, vídeo, tela de um app, deixam de precisar de um modelo generativo escreendo análise. Viram uma chamada de decisão, com probabilidade por opção e custo de entrada pago uma vez por requisição.

As duas perguntas do teste, aplicadas à mesma conversa com os arquivos inteiros: em qual arquivo está cada uma dessas informações, e o que liga o documento A ao documento C. Registre a resposta da primeira antes de abrir os arquivos: é ela que mostra se o modelo está de fato ancorando cada dado num documento, ou apenas reconstruindo uma resposta plausível.

- Pergunta 1, ancora: "em qual arquivo está cada uma dessas informações", o resultado esperado é cada dado apontado para um arquivo que você reconhece, sem palpite.
- Pergunta 2, travessia: "o que liga o documento A ao documento C", o resultado esperado é uma relação sustentada em trechos que existem nos dois arquivos, não uma inferência genérica.
- Comparação: Refazer as duas perguntas com a versão resumida dos mesmos arquivos. O trecho que o resumo cortou não volta sozinho na resposta.

Fonte: <https://deepmind.google/models/gemini>

## O que fazer hoje

A sequência abaixo serve para dois públicos: quem usa documento com IA todo dia e quem mantém uma esteira automatizada. Faça na ordem, porque o passo 3 só faz sentido depois do resultado do passo 2.

1. Reúna a próxima remessa de documentos inteiros numa conversa só, sem resumir nada, e confirme que o interface aceita o lote inteiro sem cortar arquivo no meio. O resultado esperado é a pilha completa carregada, com todos os nomes visíveis.
2. Faça as duas perguntas de teste: Em qual arquivo está cada informação escolhida e o que liga o documento A ao documento C. O resultado esperado é resposta ancorada em arquivo identificável e relação sustentada em trechos reais.
3. Repita as duas perguntas sobre a versão resumida da mesma pilha e compare lado a lado. O resultado esperado é você ver com os próprios olhos o que se perde ao cortar, e poder decidir por comparação em vez de hábito.
4. Se a IA tropeçar, ajuste a pilha antes de trocar de modelo: dê título e data a cada arquivo e renomeie o que está genérico. O resultado esperado é a mesma pergunta, refeita, acertando sem mudar de modelo.
5. Para automatizar checagens, abra o Google AI Studio, pegue a chave de API e teste suas perguntas no Decisions API Playground antes de escrever código. O resultado esperado é ver as probabilidades retornando para as suas rubricas, no nível gratuito de prototipagem.
6. Se você já chama a versão anterior do modelo de decisão, atualize o identificador do modelo no código pelo nome que aparece na tela e siga o guia de migração. O resultado esperado é a mesma chamada respondendo com latência e preço do novo modelo.
7. Antes de confiar em qualquer número desta apostila para escolher modelo, abra a página de metodologia da prova específica e confira o recorte. O resultado esperado é você sabendo em que tabela, contra quem e com qual ajuste o número foi medido.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/>

## O que conferir antes de confiar

Quase toda tabela desta apostila é avaliação do próprio Google, publicadas na página de modelos, com metodologia declarada modelo por modelo. Isso não anula o resultado, mas obriga a ler o método antes de usar o número numa decisão de produto ou de contrato.

- Fato e origem: Os resultados de benchmark vêm das avaliações do Google, cada modelo com sua página de metodologia. O que não está publicado ali é hipótese, não dado.
- Célula vazia não é zero: Várias linhas deixam o concorrente sem número, como o GPT-6.2 Sol no CursorBench 4.1 e no WebExploitBench v1.2, e o Claude Opus 5.5 no SEC-bench Pro. Ausência de valor publicado não é desempenho nulo.
- Recorte é obrigatório: Cada número pertence à tabela de um modelo, contra os rivais que aquela tabela lista, numa versão específica de índice. AA Index v5.0, v5.0.1 e v5.1 são réguas diferentes.
- Depoimento de empresa é avaliação dela: Os casos citados vêm de avaliações iniciais ou internas de quem testa, inclusive as comparações de custo e velocidade, e um deles afirma que a validação em dados reais ainda está em curso.
- Estado de lançamento: O Gemini Decision 2 para empresas está em prévia pública, não em disponibilidade geral. Prévia pode mudar de termos, limite e preço.
- O anúncio avisa que os resumos automáticos da página foram gerados por IA do Google e que IA generativa é experimental. Leia o texto do próprio post antes de citar um trecho resumido.
- Segurança: A página do Google afirma que o modelo foi projetado para recusar pedidos nocivos preservando pesquisa científica legítima de duplo uso, conforme o Frontier Safety Framework, e que é o modelo mais resiliente da empresa contra injeção indireta de prompt, sem listar concorrente na comparação. Entre as medidas ativas estão o monitoramento do chain-of-thought e das ações do modelo, com interrupção da execução quando necessário, e o isolamento e selamento dos ambientes sandbox antes de treinamentos e avaliações de alto risco.
- Compromisso informado: A própria página declara que as salvaguardas de fronteira serão reforçadas antes da disponibilidade ampla. Se o seu caso depende de comportamento de segurança estável, trate o estado atual como provisório.
- Uso de modelo de decisão onde ele não se aplica: um modelo de decisão devolve probabilidade para perguntas fixas, e não escreve análise. Automatizar uma checagem e automatizar uma decisão final são coisas diferentes, e a segunda continua pedindo revisão humana onde o erro custa caro.

Fonte: <https://deepmind.google/models/evals-methodology>

## Glossário

- Token: A unidade de texto que o modelo processa de uma vez.
- Janela de contexto: A quantidade máxima de tokens que cabe numa conversa, incluindo o arquivo enviado e a resposta.
- Contexto longo: Regime em que o modelo trabalha sobre um documento inteiro, na casa das centenas de milhares de tokens, sem recorte prévio.
- GraphWalks: Teste de longo contexto que coloca um grafo grande no texto e pede para percorrer suas ligações. No modo BFS, a resposta são os nós a certa profundidade do ponto de partida.
- BFS: Busca em largura, percurso que explora todos os vizinhos de um ponto antes de avançar para a camada seguinte.
- F1: Medida que combina quantos nós certos o modelo achou com quantos nós errados ele reportou.
- AA Index e Vals Index: Índices agregados de capacidade geral, publicados em versões específicas que não são comparáveis entre si.
- Cheating adjusted: Resultado recalculado depois de descartar execuções em que o modelo obteve a resposta por caminho indevido.
- Pass^5: Variante de teste em que a tarefa precisa ser acertada cinco vezes seguidas para contar como acerto.
- Provider harness e mini-SWE harness: Duas estruturas de agente usadas para rodar o teste: a do próprio fornecedor do modelo e a mini-SWE, um agente mais simples.
- Modelo de decisão: Modelo que recebe entrada e perguntas fixas e devolve probabilidade por opção, num único passo, sem gerar texto.
- Rubric scoring: Avaliação contra uma régua de níveis escrita por você, em vez de resposta aberta.
- Injeção indireta de prompt: Golpe que esconde uma instrução dentro do arquivo que a IA vai ler.
- Chain-of-thought: O raciocínio escrito do modelo, que o Google diz monitorar como parte das mitigações de desalinhamento.
- Duplo uso: Pesquisa científica legítima que também tem aplicação potencialmente nociva.
- Frontier Safety Framework: O conjunto de regras de segurança que o Google declara seguir para modelos de fronteira.
- Sandbox: Ambiente isolado de execução; o Google informa isolá-lo e selá-lo antes de treino e avaliação de alto risco.
- Prévia pública: Estágio de acesso controlado antes da disponibilidade geral.
- Tokens de saída: Tokens gerados pelo modelo na resposta, cobrados à parte na maioria dos modelos generativos e zerados no Gemini Decision 2.

## Para onde ir depois

Depois de rodar o teste na sua pilha, o próximo passo útil é sair do número agregado e entrar na metodologia da prova que parece com o seu caso, e depois transformar uma checagem sua, repetitiva e de pergunta fixa, em primeira chamada de decisão.

Para praticar: Escolha uma esteira que você já faz à mão, escreva dez perguntas de sim e não sobre ela e teste contra uma entrada só. É o menor caminho para descobrir se o modelo de decisão serve ao seu problema antes de mexer em produção.

- Página de modelos do Google DeepMind, com as tabelas e as datas de anúncio: https://deepmind.google/models/gemini
- Metodologia de avaliação: vem na página de cada tabela, Neon, Hydrogen e Carbon.
- Metodologia do Gemini 4 Neon: Https://deepmind.google/models/evals-methodology/gemini-4-neon
- Metodologia do Gemini 4 Hydrogen: Https://deepmind.google/models/evals-methodology/gemini-4-hydrogen
- Metodologia do Gemini 4 Carbon: Https://deepmind.google/models/evals-methodology/gemini-4-carbon
- Anúncio oficial do Gemini Decision 2, com preço, exemplos e guia de migração: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- Início do Google DeepMind, com as novidades de dezembro e os demais modelos publicados: https://deepmind.google/

Fonte: <https://deepmind.google/models/gemini>

## Além do vídeo

- A home do Google DeepMind lista entre os modelos mais recentes, além do Gemini, Lyria 4, Nano Banana 3, Gemini Audio, Genie 4, Gemini Robotics e Gemini Omni 1.2 Flash, com o Helium no topo.
- Entre as novidades de dezembro na home do Google DeepMind também aparecem Gemini Live 1 e Gemini Live Duplex 1, um fundo do Google.org para cientistas validarem ideias geradas por IA, EmbeddingGemma para biomedicina e AlphaFold Kinome.
- Argon tem anúncio próprio para robótica e um post dedicado ao desenvolvimento responsável e seguro do modelo, ambos de outubro de 2026.
- Na tabela do Carbon aparecem provas que o vídeo não citou: FrontierSWE 2 com 61,2%, Blueprint-Bench 2 com 58,6% de similaridade, ExploitGym com 54,8%, OSWorld-2.1 offline com 81,5% e Vending-Bench 2 com saldo de $16.484.
- Na tabela do Neon, o AutomationBench marca 56,3% contra 42,5% do Opus 5.5 e 41,3% do GPT-6.2 Sol, e o Terminal-Bench-Science 0.1 marca 70,5%.
- O anúncio do Decision 2 cita casos de uso que não entraram no vídeo: o Call Router classificando áudio de suporte entre Billing, IT, Shipping e Sales sem etapa separada de transcrição, e times de engenharia usando imagem e vídeo para graduar severidade de incidente e cortar alarme falso.
- A página do Google descreve, para as equipes que adotaram o Decision 2 no Early Access Program, checagens de política e triagem em paralelo sobre conversas, e-mails, fotos de celular e PDFs de várias páginas, com pontes de confiança dispensando revisão manual nos casos óbvios.
- A comparação do Neon com o Carbon citada em depoimento vem das avaliações iniciais da própria Glean, e o topo do leaderboard do Medical Index vem das avaliações internas da Micro1, dois recortes que o vídeo não detalhou.
- Duas portas de entrada listadas na página aparecem com opção de download: Google Antigravity e Android Studio.
