# Você peneira contratos sem abrir um por um

_2026-12-25 · noticia_

O Google lançou o Gemini Decision 2 em 15 de dezembro de 2026: um modelo de decisão que lê texto, imagem, áudio, vídeo e PDF e devolve a probabilidade de cada opção que você definiu, pergunta por pergunta, em uma passada só. Esta apostila explica o que separa um modelo de decisão de um generativo, o que significam os 79 pontos no Artificial Analysis Decision Index e os 120 a 170 milissegundos de latência, e até onde esses números valem. Você vai entender como a entrada de até 256 mil tokens é cobrada uma vez só, ler o código oficial da API e reconhecer o que a ferramenta faz e o que continua sendo decisão humana. No fim, dá para montar cinco perguntas de sim ou não sobre uma triagem sua, rodar no Decisions API Playground e migrar uma chamada que já usava o Gemini Decision 1.

## O fato

A Google lançou o Gemini Decision 2 no dia 15 de dezembro de 2026. É um modelo de decisão: recebe uma entrada multimodal, texto, imagem, áudio, vídeo ou PDF, junto com as perguntas que você escreve, e devolve a probabilidade de cada opção que você mesmo definiu. A pontuação vem por pergunta, sobre a mesma entrada; o modelo não entrega uma nota única para todo o conteúdo avaliado.

O anúncio coloca o Gemini Decision 2 no topo do Artificial Analysis Decision Index, empatado na primeira posição, com 79 pontos, 13 acima do Gemini Decision 1. A latência de ponta a ponta reportada pela Google cai para 120 a 170 milissegundos, com mais contexto multimodal, e o preço segue o da versão anterior: US$ 0,10 por 1 milhão de tokens de entrada e US$ 0 por tokens de saída.

O acesso está aberto no Google AI Studio, via Gemini Decisions API, e em prévia pública no Gemini for business, pelo Google Cloud, para times enterprise. A Decisions API, lançada em 11 de novembro de 2026, já recebeu mais de 30 bilhões de decisões de equipes da Google e de desenvolvedores externos.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## Por que isso importa

Quem automatiza triagem hoje tem dois caminhos caros. O primeiro é treinar um classificador próprio para cada rótulo que precisa separar, trabalho de dados, de ajuste e de manutenção que cresce conforme a lista de perguntas. O segundo é chamar um modelo generativo e pedir que ele responda; aí cada resposta sai escrita palavra por palavra, com o custo e o tempo dessa escrita, mesmo quando tudo o que você queria era um sim ou não.

Um modelo de decisão corta exatamente essa parte. Em vez de gerar texto, ele pega a sua entrada, olha as opções fixas que você deu e devolve probabilidades em uma passada só. As primitivas servem para escolhas delimitadas: selecionar ferramenta, checar regra de política, rotear uma consulta para o modelo certo, dar nota de contexto sobre um arquivo. O rótulo já existe antes da chamada, então não há texto para ler, interpretar e validar.

O efeito prático aparece no custo e no tempo. Sem token de saída cobrado, a conta fica previsível: o que pesa é o tamanho da entrada, e a entrada compartilhada é cobrada uma vez só por requisição, não uma vez por pergunta. Isso muda a matemática de uma tarefa que é, por natureza, repetitiva, cem contratos, mil chamadas de suporte, um dia inteiro de vídeo.

Importa também o fato de a entrada ser multimodal nativa. Áudio entra direto da gravação, sem etapa separada de transcrição, e imagem e vídeo entram sem OCR prévio. Uma triagem que antes exigia três ferramentas passa a ser uma chamada com várias perguntas.

Há um limite que faz parte do desenho: Quem define as opções é você. O modelo mede a chance de cada alternativa que você escreveu; ele não inventa alternativas e não explica a escolha. A regra de uso é clara, e ela está na seção sobre onde a ferramenta para.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/>

## O que é um modelo de decisão

Um modelo generativo produz texto token por token: para responder, ele escreve a resposta. Um modelo de decisão não escreve. Ele recebe a entrada e o conjunto de opções, faz uma única passada de computação e devolve a chance de cada opção. A diferença é de arquitetura e de custo: uma coisa gera conteúdo, a outra mede probabilidade.

As perguntas entram em três formatos, e cada um serve a um tipo de checagem. O noul responde sim ou não: estima a probabilidade de uma condição, com critério opcional descrevendo o que conta como verdadeiro e como falso. O choice escolhe entre opções fechadas, devolvendo a vencedora e a probabilidade normalizada de cada candidata. O score dá nota contra uma rubrica ordenada, começando em 0, e retorna uma pontuação contínua mais a probabilidade de cada nível.

Toda resposta carrega uma pontuação de confiança de 0 a 1. Isso é o que permite escrever lógica em cima: caso ambíguo vai para um fallback ou para revisão humana, caso claro sai da fila automática. O valor está no que você faz com a faixa em que a nota cai, e não na nota em si.

Sobre volume de perguntas, cada anúncio traz o seu recorte. O post do Gemini Decision 2 descreve centenas de perguntas de sim ou não, escolha múltipla e rubrica rodando contra uma mesma entrada em milissegundos. O anúncio da Decisions API, de 11 de novembro de 2026, documenta até 1.000 perguntas independentes sobre uma entrada multimodal de até 256 mil tokens, no Gemini Decision 1, e informa latência quase plana de 1 a 100 perguntas por requisição em contextos de até 16 mil tokens. Não confunda: o número de 1.000 perguntas é do announcement da API, medido na primeira versão.

Uma comparação ajuda a fixar. Perguntar a um modelo generativo "este contrato está assinado?" é pedir um parágrafo em que a resposta está enterrada. Perguntar a um modelo de decisão é entregar as duas opções, assinado e não assinado, e receber a chance de cada uma, sem nada para ler.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## Os números

Cada número abaixo vem de um lugar diferente: anúncio, índice, demonstração ou produto interno da Google. Ler a régua junto com o valor evita concluir o que ele não mede.

- 79 pontos no Artificial Analysis Decision Index: é a pontuação de um índice específico de qualidade de decisão, não um percentual de acerto. O topo está empatado, então não é liderança isolada.
- 13 pontos acima do Gemini Decision 1: diferença medida no mesmo índice, pela régua daquele índice.
- 120 a 170 milissegundos de latência de ponta a ponta: é a latência da API reportada pela Google, não um prazo garantido para cada arquivo nem a duração dos lotes das demonstrações.
- 256 mil tokens por requisição: limite da entrada compartilhada. Não são 256 mil palavras, e não é um número fixo de arquivos, depende de quanto token cada modais gasta.
- Mais de 30 bilhões de decisões: Total computado pela API desde a estreia, no mês anterior, somando equipes da Google e desenvolvedores externos. Não são requisições, e não é uso isolado do Decision 2.
- US$ 0,10 por 1 milhão de tokens de entrada e US$ 0 por tokens de saída: valores em dólar americano, iguais ao preço de entrada do Gemini Decision 1.
- 100 PDFs escaneados em menos de 1 segundo, com 97 assinados e 3 sem assinatura: resultado exibido na demonstração da Google, não uma taxa de precisão.
- 2.330 decisões em 9,7 segundos, com 10 de 10 carros vermelhos: dez checagens de sim ou não em paralelo sobre o mesmo clipe. Não são 2.330 carros, e 10 de 10 não é taxa geral de acerto.
- De 2 a 255 opções no tipo choice, confidence de 0 a 1 e até 1.000 perguntas independentes: especificações do anúncio da Decisions API, de 11 de novembro de 2026, para o Gemini Decision 1.
- 150 a 250 milissegundos de latência de ponta a ponta, com mediana de 50 a 100 milissegundos de computação do modelo em contextos de até 16 mil tokens: o desempenho do Gemini Decision 1, contra os 120 a 170 milissegundos do Decision 2.
- Até 40% de redução de latência no Gemini Notebook e paleta de mais de 200 emojis no CC: números publicados pela Google sobre produtos internos dela, no anúncio de 11 de novembro de 2026.
- Quase 5 vezes mais barato que o Gemini 3.5 Flash-Lite via Interactions API: comparação de custo do anúncio do Decision 1, feita sobre o conjunto compartilhado de benchmarks usado pela própria Google.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## A demonstração: 100 contratos em menos de 1 segundo

O post da Google mostra o Gemini Decision 2 lendo 100 PDFs de contrato em menos de 1 segundo. O resultado marcado na tela é 97 contratos assinados e 3 sem a assinatura do fornecedor, com o modelo entrando em cada arquivo sinalizado e destacando o vazio onde a assinatura deveria estar.

Essa demonstração ensina que o ganho está em mudar o ponto de partida, não em ler mais rápido. O trabalho manual seria abrir cem arquivos um por um para achar três, a manhã inteira de quem faz conferência de assinatura. Com a checagem automática, a pessoa começa pelos três que têm problema, e o restante fica marcado como já olhado.

Faça a conta no seu próprio caso antes de esperar esse número. Um contrato de dez páginas e um PDF escaneado de 200 páginas gastam quantidades muito diferentes de token, e o limite de 256 mil tokens vale por requisição, sobre a entrada compartilhada. A demonstração usa os arquivos que a Google escolheu para ela.

E o que o número não diz importa tanto quanto o que ele diz: 97 e 3 são os resultados exibidos na demonstração, não uma taxa de precisão do modelo. A demo sinaliza a ausência da assinatura do fornecedor no arquivo; ela não comprova validade jurídica do contrato e não mede o tempo total do fluxo de revisão, que continua tendo gente no fim da fila.

- Entrada: 100 PDFs de contrato enviados juntos como entrada multimodal.
- Pergunta: A assinatura do fornecedor está no arquivo.
- Saída: 97 marcados como assinados, 3 marcados como sem assinatura, com o vazio destacado dentro do arquivo sinalizado.
- Tempo exibido: Menos de 1 segundo para o lote.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## A checagem em vídeo e o áudio de atendimento

Na segunda demonstração, dez checagens de sim ou não sobre o mesmo clipe rodaram em paralelo e somaram 2.330 decisões em 9,7 segundos. A contagem final veio 10 de 10: os dez que passaram na checagem de carro vermelho eram, de fato, carros vermelhos. Ninguém precisou assistir ao clipe quadro a quadro, a pergunta sobre o vídeo foi respondida como pergunta sobre o vídeo.

Há um detalhe de leitura aí: 2.330 decisões são as respostas computadas ao longo das checagens paralelas, não 2.330 objetos no clipe, e o 10 de 10 vale para aquela contagem da demonstração. Não é taxa geral de acerto em vídeo.

O terceiro caso mostrado é o de um roteador de chamadas: o áudio de atendimento entra direto e é classificado entre Billing, IT, Shipping e Sales em uma única passada, com o encaminhamento decidido sem uma etapa separada de transcrição antes. É o exemplo mais limpo do ganho estrutural, a gravação não vira texto para depois virar etiqueta; ela já entra na conta como áudio.

Por fim, o post descreve quatro cenários multimodais avaliados ao mesmo tempo, misturando perguntas de sim ou não, escolhas entre quatro opções e checagens de rubrica em paralelo, com a saída disparando chamadas de ferramenta a jusante. Esse é o desenho de agente: a decisão vira chave de controle, não texto para alguém ler.

Imagine que sua equipe recebe prints e vídeos curtos de INCIDENTE em campo. Em vez de alguém abrir cada arquivo, você escreve cinco checagens de sim ou não sobre a mesma entrada e uma rubrica de gravidade. O que volta é um conjunto de pontuações por arquivo, e a prioridade sai ordenada.

- Dez checagens de sim ou no sobre o mesmo clipe, em paralelo.
- 2.330 decisões computadas em 9,7 segundos.
- Contagem final 10 de 10 entre os que passaram na checagem de carro vermelho.
- Áudio de atendimento classificado entre Billing, IT, Shipping e Sales sem transcrição prévia.
- Quatro cenários multimodais com sim ou não, escolha entre quatro opções e rubrica, disparando chamadas de ferramenta.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## As cinco áreas que a Google destaca

O anúncio descreve onde o ganho aparece na prática, e faz isso dentro das avaliações internas da empresa, a expressão usada é "across our evaluations". As cinco áreas abaixo são as que a Google aponta como os maiores saltos sobre a versão anterior. Elas servem como mapa do que testar primeiro na sua operação, não como resultado verificável por fora.

- Avaliação de documentos e transcrições em contexto longo: a Google diz que dá para rodar dezenas de checagens de conformidade e de rubrica sobre contratos, PDFs e históricos de agente em várias voltas, com até 256 mil tokens em uma requisição.
- Julgamento de imagem e vídeo: O post aponta grounding visual mais forte e compreensão de vídeo melhor, permitindo que um agente verifique o estado da tela antes de clicar e pontue frames diretamente.
- Tarefas complexas e intensivas em conhecimento: notas maiores em benchmarks como AA-Omniscience-Decision e MMLU-Pro sustentam, segundo a Google, a correção rápida de conteúdo técnico e o roteamento de consultas complexas.
- Roteamento agêntico e escolha de ferramenta: julgamento melhor sobre quando chamar uma ferramenta, quando mandar a consulta para um modelo Gemini mais rápido e quando escalar para um raciocínio mais profundo.
- Ranking e recuperação dentro do contexto: A acurácia de ranking permite que pipelines de busca e RAG reordenem documentos ou produtos candidatos em uma única requisição.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## Quem já usa dentro do Google

A Google descreve times internos substituindo classificadores próprios e checagens generativas mais lentas pela Decisions API em sistemas de produção. Nos dois anúncios, todos os números abaixo são publicados pela própria Google sobre os produtos dela, leia como intenção de arquitetura, não como resultado independente.

No YouTube, a API avalia sinais de qualidade de conteúdo em escala para o sistema de recomendação. A justificativa é a da calibração: probabilidades calibradas dão sinais de qualidade mais rápidos e precisos do que chamadas a modelos generativos. No Google Shopping, o time de retrieval usa a API para preferir ofertas confiáveis e com preço competitivo em vez de listagens com frete alto ou preço total maior, uma instrução longa, com mais de 10 preferências de qualidade, vira uma decisão só: esta oferta é boa para quem compra?

No anúncio de 11 de novembro, que apresenta a API com o Gemini Decision 1, aparecem outros quatro usos: o Gemini Notebook como roteador em tempo real, classificando intenção em milissegundos e servindo consultas do dia a dia com até 40% menos latência, enquanto guarda os modelos de raciocínio profundo para o que é complexo; o Stitch usando a API para gerar wireframes jogáveis de um fluxo de produto e aplicar edições por voz ou toque; o CC, do Google Labs, escolhendo a reação certa numa paleta de mais de 200 emojis; e o Google Search usando a Decisions API como camada de segurança contra comportamento adversário em ferramentas MCP.

- YouTube: Sinal de qualidade de conteúdo para recomendação, em escala.
- Google Shopping: Escolha de oferta preferindo confiabilidade e preço competitivo.
- Gemini Notebook: Roteamento de consulta para a faixa de modelo e de raciocínio certa.
- Stitch: Wireframes jogáveis e edição rápida do fluxo.
- CC: Escolha de reação emoji entre mais de 200 opções.
- Google Search: Detecção de comportamento adversário em ferramentas MCP.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/>

## O que muda para você

A mudança concreta é de posição no fluxo. Você sai do lugar de quem abre cada arquivo e passa para o de quem escreve as perguntas. Uma triagem que se repete toda semana, e-mail que entra, proposta recebida, print de suporte, é o primeiro lugar onde isso aparece, porque já tem critérios definidos na cabeça de quem faz.

Imagine que sua equipe recebe propostas comerciais. Em vez de pedir a um modelo generativo que "resuma e avalie", você escreve checagens fechadas: a proposta tem CNPJ válido? O prazo é de até 30 dias? Há valor total explícito? Cada uma volta com probabilidade, e a rubrica de completude vem junto na mesma chamada, sobre a mesma entrada. O que sai é uma fila ordenada por risco, não um texto para reler.

Fora do Google, o post relata os primeiros times do Early Access Program usando o modelo em fluxo de produção. Há equipes rodando checagens paralelas de política e triagem ao mesmo tempo sobre threads de chat, e-mails, fotos de celular e PDFs de várias páginas, com pontuações de confiança mais estáveis limpando os casos claramente incompatíveis e reduzindo revisão manual de acompanhamento. Há operações dando nota de chamadas de cliente direto da gravação, obtendo checagem de qualidade, sinalização de conformidade e roteamento em uma etapa, sem montar um sistema separado de transcrição. E há times de engenharia inspecionando imagem e vídeo para classificar gravidade de incidente e cortar alarme falso. São relatos da própria Google sobre o programa dela, o que faz deles um bom cardápio de casos parecidos com o seu, não um benchmark.

O ponto de atenção é o que você recebe de volta. Pontuação das opções que você definiu não é parecer. Quem escreve o critério precisa saber o que está pedindo: se a pergunta for vaga, a probabilidade vem vaga, e ela vai parecer precisa.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## Acesso, preço e a conta de tokens

A chave sai no Google AI Studio, que tem nível sem custo para protótipo. A página de chaves pede login do Google. Os guias oficiais de Python, JavaScript e REST estão na documentação da Decisions API, e o Decisions API Playground serve para experimentar perguntas antes de escrever código, também com login do Google. Para times enterprise, o Gemini Decision 2 aparece em prévia pública no Gemini for business, via Gemini Decisions API no Google Cloud; prévia pública não é disponibilidade geral.

A lógica de cobrança é o que torna o modelo barato em lote. Você paga US$ 0,10 por 1 milhão de tokens de entrada e US$ 0 por tokens de saída. A entrada compartilhada é cobrada uma vez por requisição, não importa quantas perguntas você avalie sobre ela, e cada pergunta soma apenas os próprios tokens de instrução e de critérios. Não há cobrança de token de saída, não há conta variável de thinking token e não há custo separado de transcrição de áudio ou de OCR.

Isso tem uma consequência de design: Concentre perguntas na mesma entrada. Dez checagens sobre um contrato em uma única requisição consomem o contrato uma vez. As mesmas dez checagens em dez requisições pagam o contrato dez vezes. Quem trata a API como chat perde a vantagem de preço que é a razão de ela existir.

O controle fino sobre multimodal vem da resolução: ajustar a resolução em entrada de imagem e vídeo altera o nível de detalhe visual e o tanto de token gasto. Comece baixo quando a pergunta é sobre presença ou ausência, e suba quando ela depende de um detalhe pequeno.

- Gemini Decision 2: US$ 0,10 por 1 milhão de tokens de entrada e US$ 0 por tokens de saída, com nível sem custo no Google AI Studio para protótipo.
- Cobrança da entrada: Uma vez por requisição, independentemente do número de perguntas.
- Custo por pergunta: Só os tokens da instrução e dos critérios daquela pergunta.
- Sem cobrança separada: Token de saída, thinking token variável, transcrição de áudio e OCR.
- Preço do Gemini Decision 1: O mesmo de entrada, US$ 0,10 por 1 milhão de tokens, com API no-cost tier no Google AI Studio.
- Integrações anunciadas: OpenRouter, LangChain, Vercel, LiteLLM, Pydantic AI, Pipecat, LiveKit e OpenCode, além dos SDKs google-genai.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## O código: uma chamada com vídeo e três tipos de pergunta

O bloco abaixo é o exemplo publicado no anúncio do Gemini Decision 2. Ele mostra o formato inteiro de uma chamada: o identificador do modelo na API é gemini-decision-2, a criação passa por client.decisions.create, com a biblioteca google-genai e api_version "v1beta". É assim que a versão nova entra no seu código.

A entrada é um vídeo com mime_type e resolução declarados. As perguntas vêm num dicionário em que cada chave é o nome que você vai ler na resposta: has_fire é uma checagem noul, format é uma escolha entre três opções com a descrição de cada uma, action_intensity é uma rubrica ordenada de três níveis. Uma chamada, três tipos de pergunta, um vídeo lido uma vez.

Na leitura do retorno, cada pergunta tem o seu campo: noul devolve a probabilidade, choice devolve a opção vencedora, score devolve a pontuação junto com a confiança. O exemplo imprime os três arredondados, o que já mostra o padrão de uso: você decide a faixa de confiança que aceita e o que fazer quando a resposta cai fora dela.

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

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## Juntar imagem e texto na mesma entrada

O segundo bloco é o exemplo publicado no anúncio da Decisions API, de 11 de novembro de 2026, e por isso traz model="gemini-decision-1". Ele vale pela estrutura que ensina: a lista de entrada aceita mais de um modais na mesma requisição, aqui uma imagem JPEG e um bloco de texto que dá o contexto da checagem. Para o Gemini Decision 2, o identificador é gemini-decision-2, como no bloco da seção anterior.

Essa é a forma de combinar evidências sem montar um pipeline antes do modelo: o anúncio descreve parear uma gravação de chamada com metadados da conta, ou um PDF escaneado de sinistro com as fotos do dano. A anotação em texto curto faz o papel de moldura, e as perguntas são avaliadas contra os dois juntos.

As três perguntas do exemplo também mostram a escala de compromisso que você desenha: uma checagem simples de presença, uma escolha entre três ações possíveis, cada uma descrita com o cenário em que cabe, e uma rubrica de gravidade em três níveis. É o esqueleto de qualquer triagem que decide o que fazer depois, não só o que é.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/>

## Migrar do Gemini Decision 1

Quem já tem chamadas no ar com a versão anterior não reescreve a integração. O caminho indicado no anúncio é trocar o identificador do modelo e seguir o guia de migração, os dois passos, não só o primeiro. O guia oficial de migração e calibração fica na documentação da Decisions API.

1. Abra o projeto e localize o identificador do modelo na chamada: hoje aparece gemini-decision-1, dentro de client.decisions.create. Você termina o passo sabendo exatamente quantos pontos de troca existem no seu código.
2. Troque o identificador para gemini-decision-2, mantendo a biblioteca google-genai e o api_version "v1beta". A mesma chamada passa a rodar no modelo novo, sem mudança no formato das perguntas.
3. Percorra o guia oficial de migração e calibração antes de levar a troca para produção. Você sai com a versão nova entrando pelo caminho que a Google aponta para quem já usava a anterior.
4. Confira onde a latência importa no seu fluxo: o anúncio coloca o Decision 2 em 120 a 170 milissegundos de ponta a ponta, contra 150 a 250 milissegundos do Decision 1, com o preço de entrada igual. O resultado esperado é saber se a sua folga de tempo e a sua conta mudam, antes de mexer em qualquer outra peça da integração.

Fonte: <https://aistudio.google.com/docs/decisions-api#calibration-migration>

## Onde a ferramenta para

O limite é estrutural, não de versão. O modelo pontua as opções que você definiu na pergunta e devolve probabilidade: ele não escreve texto e não dá opinião. Isso define o lugar dele no fluxo, e errar esse lugar é o modo mais comum de se machucar com a ferramenta.

- Use para priorizar revisão e encaminhar caso, não como parecer sobre um contrato. A decisão continua sendo sua, e o que sai da mesa é a leitura repetitiva de cada arquivo, não o julgamento sobre ele.
- O retorno é pontuação, não fila. Fila e filtro automático dependem de uma integração que você monta, e essa peça é reaproveitada em todo arquivo que entra.
- As perguntas são sempre de um conjunto fechado. Uma checagem do tipo noul admite sim ou não; o choice aceita de 2 a 255 opções; o score ordena níveis a partir de 0. Um rótulo fora dessas formas não cabe no formato documentado.
- O critério é responsabilidade sua. O modelo mede a chance de cada opção descrita; se a descrição da opção é ambígua, a probabilidade vem ambígua e com cara de número confiável.
- Confira a pontuação de confiança de 0 a 1 antes de automatizar. Ela existe justamente para o caso ambíguo ir para fallback ou para revisão humana, em vez de entrar na decisão automática.
- O limite de 256 mil tokens é por requisição e se aplica à entrada compartilhada. Não é cota mensal e não garante que todo o seu acervo caiba em uma chamada.
- Cinco perguntas de sim ou não é um ponto de partida prático para uma triagem semanal, não um teto do produto: o anúncio da Decisions API documenta até 1.000 perguntas independentes sobre uma mesma entrada.
- O Gemini for business está em prévia pública, não em disponibilidade geral. Para contrato de produção com SLA, trate essa faixa como acesso em avaliação.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## O que conferir antes de confiar

Quase todo número deste lançamento foi publicado pela Google, sobre os testes e os produtos da Google. Isso não invalida nada, é o dado disponível, mas muda o peso que cada um recebe quando vira decisão de orçamento ou de arquitetura.

- Os 79 pontos e o avanço de 13 pontos vêm do Artificial Analysis Decision Index, e os ganhos de acurácia são apresentados nas avaliações internas da Google, sem concorrente nomeado no topo, que está empatado.
- As marcas de 100 PDFs em menos de 1 segundo e 2.330 decisões em 9,7 segundos são demonstrações publicadas no post da Google, com os arquivos e o clipe escolhidos por ela. Antes de prometer esse tempo, rode a sua própria amostra.
- Os casos fora do Google vêm do Early Access Program, relatados pela própria empresa, e descrevem fluxos de clientes que participaram do programa.
- As informações sobre a Decisions API constam do anúncio da Google de 11 de novembro de 2026.
- A comparação de custo quase 5 vezes menor do Gemini Decision 1 com o Gemini 3.5 Flash-Lite usa o conjunto compartilhado de benchmarks do anúncio, também de avaliação interna.
- O próprio post informa que os resumos do artigo foram gerados por IA da Google e marca a IA generativa como experimental: confirme na documentação oficial o comportamento que você vai usar, não no resumo.
- Token não é palavra. Texto, imagem, áudio e vídeo entram na mesma conta, e a resolução escolhida em imagem e vídeo muda o consumo. Meça a sua entrada antes de projetar custo.
- Página de chaves e Playground exigem login do Google. O nível sem custo existe para protótipo, o que não equivale a cota gratuita de produção.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2>

## Glossário

- Modelo de decisão: Modelo que recebe a entrada e as opções fixas da pergunta e devolve probabilidade para cada opção, sem escrever resposta.
- Modelo generativo: Modelo que produz texto token por token, escrevendo a resposta em vez de medir opções.
- Token: Pedacinho de texto, imagem ou áudio que entra na conta de consumo do modelo. Não equivale a palavra.
- Forward pass (passada única): Uma execução do modelo sobre a entrada, sem geração sequencial de resposta.
- Noul: tipo de pergunta de sim ou não, que estima a probabilidade de a condição valer.
- Choice: tipo de pergunta de escolha múltipla entre opções fechadas, que devolve a vencedora e a probabilidade de cada candidata.
- Score: tipo de pergunta de rubrica ordenada, começando em 0, que devolve pontuação contínua e probabilidade por nível.
- Rubrica: Critério de nota pré-definido, com os níveis ordenados que você mesmo descreve.
- Confidence score (pontuação de confiança): Valor de 0 a 1 que acompanha a resposta e indica o quanto ela é segura.
- Calibração: Grau em que a probabilidade devolvida corresponde ao que se confirma na prática; erro de calibração baixo significa nota que dá para usar como número.
- Latência de ponta a ponta: Tempo total da chamada, do envio à resposta, incluindo rede e fila da API, não só o cálculo do modelo.
- Roteamento agêntico: Decisão de qual caminho um agente segue, chamar ferramenta, usar modelo mais rápido ou escalar para raciocínio mais profundo.
- RAG: Arquitetura que recupera documentos antes de responder; o modelo de decisão entra reordenando os candidatos.
- Prévia pública (public preview): Acesso aberto para teste antes da disponibilidade geral, sem status de versão final.
- Decisions API: A interface do Gemini API que expõe o modelo de decisão, criada pela Google para escolhas fechadas.
- Artificial Analysis Decision Index: Índice de qualidade de decisão de IAs publicado pelo Artificial Analysis.

Fonte: <https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/>

## O que fazer hoje

Uma tarde basta para sair com uma checagem rodando sobre material seu. A ordem abaixo vai da pergunta ao código, e cada passo diz o que você deve ver no fim dele.

1. Escolha uma triagem que você já faz toda semana: e-mail que entra, proposta recebida, print de suporte. Resultado esperado: um tipo de arquivo e um critério claro, que é o que a API vai receber.
2. Escreva cinco perguntas de sim ou não, cada uma com o critério em uma linha. Resultado esperado: perguntas com opção fechada, sem espaço para o modelo inventar resposta. São cinco perguntas como ponto de partida, não como limite do produto.
3. Abra o Decisions API Playground com a sua conta do Google e rode as perguntas sobre um exemplo fictício ou já autorizado. Resultado esperado: a pontuação das opções que você definiu, e não um parecer pronto.
4. Compare a pontuação com a sua leitura: Pegue dez casos cujo resultado você já sabe e veja onde a nota concorda e onde cai na faixa ambígua. Resultado esperado: o corte de confiança em que o caso pode ir direto e o em que vai para revisão humana.
5. Pegue a chave de API no Google AI Studio, na página de chaves, com login do Google. Resultado esperado: uma chave sua e a confirmação do nível sem custo, que serve para protótipo.
6. Monte a primeira chamada com o bloco oficial, trocando o conteúdo da entrada pelo seu arquivo e o conjunto de perguntas pelas suas cinco. Resultado esperado: uma resposta por pergunta, cada uma com a probabilidade da opção.
7. Defina o destino de cada faixa de resultado: seguir, priorizar revisão ou encaminhar caso. Resultado esperado: a regra que a sua integração vai executar, já que fila e filtro automático não vêm do modelo.
8. Se você já tinha chamadas no Gemini Decision 1, troque o identificador para gemini-decision-2 e siga o guia de migração e calibração. Resultado esperado: a versão nova no ar pelo caminho oficial, com as perguntas no mesmo formato.

Fonte: <https://aistudio.google.com/apps/bundled/gemini-decisions-api-playground?fullscreenApplet=true>

## Para onde ir depois

Depois da primeira checagem no ar, o trabalho vira ajuste de pergunta e decisão de integração. Os endereços abaixo são os documentos oficiais de onde tudo aqui saiu, e cada um responde uma etapa diferente do caminho.

- Leia o anúncio do Gemini Decision 2 para ver as demonstrações e os casos de uso citados pela Google: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2
- Leia o anúncio da Decisions API, de 11 de novembro de 2026, que detalha os três formatos de pergunta, a escala de opções e o comportamento de custo e latência da interface: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/
- Siga a documentação oficial da Decisions API, com os guias de Python, JavaScript e REST: https://aistudio.google.com/docs/decisions-api
- Trabalhe as perguntas no Decisions API Playground antes de escrever código: https://aistudio.google.com/apps/bundled/gemini-decisions-api-playground?fullscreenApplet=true
- Gere e guarde a chave no Google AI Studio: Https://aistudio.google.com/api-keys
- Se a sua stack já usa LangChain, LiteLLM, OpenRouter, Vercel, Pydantic AI, Pipecat, LiveKit ou OpenCode, teste a entrada pelo framework que você já mantém, em vez de criar um serviço paralelo.
- Pratique com um lote real pequeno: 20 arquivos do seu acervo, as mesmas cinco perguntas, e anote quantos casos caem na faixa ambígua. Esse é o número que manda na sua integração.
- Monte a integração que decide o que fazer com a pontuação: para onde vai o caso acima do corte, para onde vai o caso ambíguo e quem revisa. É ela, e não o modelo, que transforma nota em fila.

Fonte: <https://aistudio.google.com/docs/decisions-api>

## Além do vídeo

- O anúncio da Decisions API traz três apps de demonstração prontos para experimentar a interface: Doorstep Parcels, Speed Sketch e Find the Zoo Keeper.
- No anúncio de 11 de novembro de 2026, o suporte ao Gemini in Google Cloud aparece anunciado como coming soon, junto do rollout das integrações de ecossistema.
- O campo input da Decisions API usa o mesmo formato de Content block da Interactions API, o que facilita aproveitar a montagem de entrada de um endpoint no outro.
- A Google descreve a Decisions API como um control plane de baixa latência no qual times lançam funções definindo opções, em vez de treinar classificadores próprios ou esperar chamadas generativas.
- O anúncio do Decision 1 lista como primitivas de uso a seleção de ferramenta, a checagem de política, o roteamento de modelo e a avaliação de contexto.
- O suporte a três perguntas de tipos diferentes em uma única chamada sobre a mesma entrada multimodal é apresentado como consequência da arquitetura nativamente multimodal do Gemini.
