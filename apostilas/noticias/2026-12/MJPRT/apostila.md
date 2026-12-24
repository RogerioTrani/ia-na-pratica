# Sua senha em 10 tentativas, sem ver a tela

_2026-12-24 · noticia_

Este material explica o teste em que o GPT-6.3 Astra, modelo que a OpenAI lançou como carro-chefe da casa em 11 de dezembro de 2026, chegou à senha de um celular nas 10 primeiras tentativas, com a tela do aparelho escondida do começo ao fim do vídeo, e acertou em quatro dos cinco vídeos testados. Você vai entender o que entra nesse modelo (texto, imagem e áudio), por que a leitura de vídeo aparece escrita de dois jeitos diferentes em páginas diferentes e o que significam os números do Vals Index: 71,74% e 1º lugar entre 36 modelos, US$ 19,70 e 56 minutos e 38 segundos por teste completo. A apostila traz a tabela de preço por milhão de tokens, o ponto em que a tarifa de long-context vira, os rate limits por tier e as provas em que o mesmo modelo cai para 41º de 100 e 20º de 25. No fim, você sabe refazer o teste ao contrário com o seu próprio vídeo, conferir se o seu arquivo entra pela Responses API e decidir com critério se usa esse modelo num produto.

## O fato

Uma inteligência artificial chegou à senha de um celular nas 10 primeiras tentativas sem ver a tela. No vídeo do teste, a frente do aparelho ficou escondida do começo ao fim: nada de número digitado, nada de código refletido no vidro. O modelo é o GPT-6.3 Astra, lançado pela OpenAI como o carro-chefe da casa, com data de lançamento registrada em 11 de dezembro de 2026.

O teste usou cinco vídeos de pessoas abrindo o celular com a tela coberta. Em quatro deles a IA devolveu a senha certa, e o acerto veio já nas 10 primeiras tentativas, não no fim de uma varredura longa. O vídeo que escapou não estraga o resultado justamente porque o acerto foi rápido: o modelo não precisou esgotar as possibilidades para achar a senha.

O desempenho não é caso isolado de demonstração. No Vals Index, índice geral da Vals, empresa que compara esses sistemas, o GPT-6.3 Astra aparece em 1º entre 36 modelos, com 71,74% de acerto, avaliado no grau mais alto de raciocínio que o modelo aceita. Cenário favorável, e a tela escondida não segurou.

## Por que isso importa

![GPT-6.3 Astra recebe vídeo e áudio e devolve somente texto.](figuras/02-por-que-isso-importa.png)

_GPT-6.3 Astra recebe vídeo e áudio e devolve somente texto._

A proteção de uma senha de celular parte de uma suposição simples: se ninguém vê a tela, ninguém vê o código. O teste fura essa suposição por outro caminho. Não houve número digitado à mostra nem reflexo do código no vidro; o que a IA recebeu foi a cena de alguém desbloqueando o aparelho, e isso bastou para chegar à senha em poucas tentativas.

Isso acontece porque um modelo multimodal trata vídeo e áudio como entrada. A OpenAI descreve o GPT-6.3 Astra com texto, imagem e áudio na entrada e somente texto na saída, e lista a leitura de vídeo como ferramenta disponível na Responses API. Um clipe deixa de ser arquivo morto e vira dado que o modelo assiste, descreve e interpreta. Tudo que aparece na cena entra pelo mesmo bico de leitura que uma foto ou um áudio.

O número precisa ser lido com cuidado. Chegar à senha nas 10 primeiras tentativas significa que o modelo soube ordenar as candidatas mais prováveis e acertou cedo; não significa que qualquer senha caiba em 10 tentativas, nem que o teste tenha rodado com senhas escolhidas ao acaso.

Para quem usa o celular, a consequência é direta: o gesto que você trata como invisível é informação. Para quem constrói produto com IA, é outra e pesa mais: cada canal de entrada que você habilita é também uma superfície de exposição, tanto para o dado que você manda quanto para o que alguém pode deduzir dele.

Fonte: <https://developers.openai.com/api/docs/models/gpt-6.3-astra>

## O modelo que fez isso

![Janela de contexto, entrada máxima e saída máxima do modelo, em tokens.](figuras/03-o-modelo-que-fez-isso.png)

_Janela de contexto, entrada máxima e saída máxima do modelo, em tokens._

O GPT-6.3 Astra é o modelo de ID gpt-6.3-astra, que a OpenAI descreve como flagship e state-of-the-art, o carro-chefe da casa. A Vals registra o lançamento em 11 de dezembro de 2026, com a OpenAI como desenvolvedora e provider, e pesos fechados, o que significa que não dá para baixar e rodar por conta própria, só chamar pela API ou pelos produtos da OpenAI.

A página da OpenAI traz as dimensões que mandam no seu projeto: janela de contexto de 1.050.000 tokens, entrada máxima de 922.000 tokens e saída máxima de 128.000 tokens. A Vals arredonda a janela para 1M na sua ficha, mas o número operacional é o da documentação da OpenAI. Token é a unidade de texto que o modelo lê e escreve; a janela é o quanto cabe numa única conversa, e o limite de saída é o teto de resposta por chamada.

As modalidades de entrada são texto, imagem e áudio; a saída é só texto, o que quer dizer que imagem e áudio funcionam apenas como entrada neste modelo. O reasoning effort é fixo e aceita low, medium, high, xhigh ou max, é o botão de quanto o modelo pensa antes de responder; ao usar persistent reasoning, o reasoning effort é omitido. O modelo suporta Fast mode, mas não suporta Ultrafast mode, e fine-tuning aparece como não suportado: não há treino em cima dos seus dados nesse ID.

```
gpt-6.3-astra
```

Fonte: <https://developers.openai.com/api/docs/models/gpt-6.3-astra>

## Onde o modelo está disponível e com o quê

Na página do modelo, a OpenAI lista os endpoints por onde ele é chamado: Chat Completions em v1/chat/completions, Responses em v1/responses, Realtime em v1/realtime, Assistants em v1/assistants, Batch em v1/batches e Fine-tuning em v1/fine-tuning, além das rotas de mídia: Image generation, Videos, Image edit, Speech generation, Transcription e Translation. A rota de fine-tuning aparece listada, mas o fine-tuning deste modelo está marcado como não suportado: endpoint na lista não é recurso ligado.

É na Responses API que mora o que interessa para o caso do vídeo. Ela aceita áudio direto, mantém persistent reasoning entre múltiplos tool calls e traz a ferramenta de video understanding, feita para assistir gravações, é por ela que um clipe com a tela tapada entraria. Também suportados: streaming, function calling e structured outputs.

As ferramentas listadas como suportadas na Responses API são Web search, File search, Image generation, Code interpreter, Hosted shell, Apply patch, Skills, Computer use, MCP, Video understanding e Tool search.

```
v1/responses
```

Fonte: <https://developers.openai.com/api/docs/models/gpt-6.3-astra>

## Duas páginas, duas respostas sobre o vídeo

A mesma capacidade aparece escrita de dois jeitos, e isso pesa no seu projeto. A página da Vals para o GPT-6.3 Astra marca video input e file input como não suportados. A OpenAI diz o contrário na documentação do modelo: lista a leitura de vídeo como ferramenta disponível na Responses API.

As duas frases não estão brigando sobre o mesmo objeto. A Vals descreve o que entrou na configuração de avaliação dela; a OpenAI descreve o que a ferramenta suporta na API. Uma página não anula a outra, e o resultado prático é que a resposta certa depende do seu arquivo, do seu formato e do caminho de chamada que você usa.

Quem vai construir algo que manda gravação para o modelo não pode escolher a página preferida e seguir em frente. Antes de prometer isso num produto, teste com o seu arquivo e meça o que volta. O custo de descobrir isso depois é um recurso anunciado que não funciona na sua carga de trabalho.

Fonte: <https://www.vals.ai/models/openai_gpt-6.3-astra>

## Os números

Os números abaixo vêm do Vals Index, o índice geral da Vals, medido com reasoning effort no grau máximo, temperatura, top P e top K no valor padrão e 128.000 tokens de saída máxima. Cada nota vem com margem de erro, então o valor é uma faixa, não uma prova com gabarito fechado.

- 71,74% ± 1,13 e 1º lugar entre 36 modelos no Vals Index: é o índice geral de acurácia da Vals. A margem de ± 1,13 ponto percentual diz que o número oscila nessa faixa; não dá para tratar 71,74% como medida exata.
- 66,91% do GPT-6.2 Astra, a versão anterior: a comparação é com o antecessor direto no mesmo índice, e não com a concorrência inteira. A avaliação foi feita no Vals Index.
- 1º nos três benchmarks de código do Vals Index: Terminal-Bench 4.1 (71,72%), Vibe Code Bench v1.1.1 (85,22%) e Code Migration v1.1 (91,83%), mais 1º no SRE-Bench (82,06%). Em código, o topo das tabelas medidas pela Vals é deste modelo.
- 73,83% ± 2,34 e 1º entre 33 modelos no Vals Science Index, com 1º também em Terminal-Bench-Science (81,43%) e MysteryMechanism (60,81%): é o recorte de tarefas científicas e de engenharia.
- 89,12% ± 0,37 e 1º entre 153 modelos no LegalBench, o melhor resultado da página e a maior lista de concorrentes medida. Em finanças, o 1º lugar é no EMB v1.1 (78,23%).
- 31,03% ± 3,33 e 41º entre 100 modelos no Tax Agent Bench: em tarefa de imposto, o modelo acerta menos de um terço e cai para a parte de baixo da tabela. É o pior ranking da página.
- 69,13% ± 0,74 e 20º entre 25 modelos no Access to Justice Benchmark: aqui o modelo fica atrás da maioria dos testados.
- US$ 19,70 por teste completo do índice e 56 minutos e 38 segundos de latência: é o que a Vals registrou para rodar o índice inteiro com este modelo, no grau máximo de raciocínio. Não é o preço nem o tempo de uma pergunta isolada.
- US$ 8,00 por milhão de tokens de entrada e US$ 40,00 por milhão de saída: é o preço de tabela da OpenAI no modo Standard para contexto curto, a régua para estimar o seu uso.

Fonte: <https://www.vals.ai/models/openai_gpt-6.3-astra>

## O preço por token e as viradas de tarifa

Fora de benchmark, o que decide é a conta. A OpenAI publica quatro valores por milhão de tokens no modo Standard de contexto curto, e eles não são simétricos: a saída custa cinco vezes a entrada, o que muda tudo num uso que gera texto longo.

Há dois fatores que afetam esse preço antes de qualquer otimização de prompt. A primeira é o cache: token já.cacheado sai muito mais barato, e o cache write é cobrado à parte, com tempo de retenção atrelado ao valor pago. A segunda é o tamanho da requisição: acima de 272.000 tokens de entrada, a tarifa de long-context se aplica a toda a requisição, não só ao excedente. Um pedido grande demais pode dobrar o custo da chamada inteira.

- Entrada: US$ 8,00 por milhão de tokens (Standard, contexto curto).
- Cached input: US$ 0,40 por milhão de tokens, o valor de ler algo que já está em cache.
- Cache writes: US$ 10,00 por milhão de tokens para 30 minutos de retenção; um cache write de 12 horas custa US$ 20 por milhão de tokens para requisições short-context no preço Standard.
- Long-context (acima de 272.000 tokens de entrada, tarifa aplicada a toda a requisição): input US$ 16, cached input US$ 0,80 e output US$ 60 por milhão de tokens.
- Long-context, cache writes: US$ 20 por 30 minutos ou US$ 40 por 12 horas, por milhão de tokens.
- Batch: Metade da taxa Standard.
- Fast mode: O dobro da taxa Standard para o mesmo comprimento de contexto, velocidade comprada em preço, e o Ultrafast mode não é suportado neste modelo.

Fonte: <https://developers.openai.com/api/docs/models/gpt-6.3-astra>

## Rate limits: quanto você pode chamar

Rate limit é o teto de requisições e de tokens que a sua conta pode mandar por período. A OpenAI publica dois números por tier: RPM, requisições por minuto, e TPM, tokens por minuto. Exceder o teto gera erro de limite, não resposta mais lenta: a requisição simplesmente não passa.

Os limites deste modelo por tier são estes, e eles sobem automaticamente conforme o volume de requisições e o gasto na API, sem pedido manual. Para quem planeja lote grande, vídeo, por exemplo, que consome muitos tokens de entrada, o TPM é a métrica que costuma estourar primeiro, não o RPM.

- Build: 5.000 RPM e 1.000.000 TPM.
- Launch: 10.000 RPM e 4.000.000 TPM.
- Grow: 15.000 RPM e 40.000.000 TPM.

Fonte: <https://developers.openai.com/api/docs/models/gpt-6.3-astra>

## Onde ele fica atrás

Um modelo em 1º lugar no índice geral não é 1º em tudo, e a mesma página da Vals mostra onde ele tropeça. Isso decorre do desenho das avaliações, cada uma com sua lista de concorrentes e sua dificuldade. O que importa é o recorte, em qual teste, contra quantos modelos, com que nota.

Há ainda um detalhe de leitura que confunde muita gente: rank alto com nota baixa. No ProgramBench o modelo é 2º de 69 com 18,50% ± 2,75, uma das piores notas absolutas da página. Ranking diz a posição entre os que foram testados naquele benchmark; a porcentagem diz o quanto ele acertou. Os dois juntos contam a história, e a Vals avisa que alguns benchmarks podem usar provider e parâmetros diferentes dos exibidos no topo da página.

- Tax Agent Bench: 31,03% ± 3,33 e 41º entre 100 modelos, tarefa de imposto, o pior ranking da página.
- Access to Justice Benchmark: 69,13% ± 0,74 e 20º entre 25 modelos, atrás da maioria dos testados.
- HLAB-Vals-1.1: 17,08% ± 3,10 e 14º entre 53 modelos, a pior nota absoluta listada.
- ProgramBench: 18,50% ± 2,75 e 2º entre 69, posição boa, nota baixa; o 2º lugar aqui não é sinal de domínio.
- MedScribe: 88,54% ± 1,87 e 14º entre 113, nota alta e ainda assim fora do pódio, porque o campo estava forte.
- Vals Finance Index: 62,32% ± 1,43 e 11º entre 54; Finance Agent v2.1: 65,95% ± 2,02 e 11º entre 55, em finanças ele não lidera o índice, embora seja 1º no EMB v1.1.
- Vals Legal Index: 75,46% ± 1,84 e 11º entre 46, com 58,17% ± 3,43 no Legal Research Bench v2, mesmo sendo 1º em LegalBench.
- Public Benefits Bench v1.1: 65,36% ± 1,24 e 23º entre 52; SWE-bench Multimodal: 43,13% ± 2,26 e 14º entre 25.

Fonte: <https://www.vals.ai/models/openai_gpt-6.3-astra>

## O que muda para você

Exemplo: Você deixa o celular na mesa, tela para baixo, e desbloqueia com o polegar enquanto conversa. Do ponto de vista de quem está ao lado, nada foi revelado. Do ponto de vista de um modelo que assiste à cena, existe um recorte do seu dia que ninguém protege: o ângulo do aparelho, o movimento da mão, o momento em que a tela acende e apaga. Foi esse pedaço que o teste explorou, e a senha apareceu em quatro dos cinco vídeos.

Para o usuário, a lição não é trocar de senha às pressas. Perceber que a superfície sensível agora inclui tudo o que aparece ao redor da tela em qualquer gravação que circule. Antes de postar ou mandar um vídeo em que você desbloqueia algo, já sabe que existe leitura possível ali.

Para quem constrói, a mudança é de orçamento e de planejamento. Um pipeline que manda gravação para o modelo consome muitos tokens de entrada: com 272.000 tokens de entrada, a tarifa inteira da requisição salta para o patamar de long-context, e a saída passa de US$ 40,00 para US$ 60 por milhão de tokens. Some a isso a latência registrada pela Vals no grau máximo de raciocínio, 56 minutos e 38 segundos por teste, e a pergunta deixa de ser o quanto o modelo acerta e passa a ser se ele cabe no seu prazo e na sua margem.

E há a decisão de projeto que o anúncio levanta: sem fine-tuning neste modelo, o ajuste ao seu domínio vem de prompt, de contexto e de ferramentas, não de treino em cima dos seus dados. Quem contava com ajuste fino para um caso específico precisa reescrever o plano com os recursos disponíveis: reasoning effort, cache, Batch e Fast mode.

## O que fazer hoje

Antes de correr para trocar a senha, faça o teste ao contrário. O objetivo é ver com os seus olhos o que um modelo deduz de uma cena que você considera sem informação.

1. Grave você abrindo o celular com a tela virada para baixo, sem mostrar a tela em nenhum momento. Resultado esperado: um arquivo seu, igual em espírito ao do teste, com a frente do aparelho escondida do começo ao fim.
2. Mande esse vídeo para duas IAs diferentes e pergunte o que elas conseguem deduzir. Resultado esperado: duas respostas comparáveis, e a consciência de qual pedaço do seu dia você trata como invisível.
3. Antes de prometer leitura de vídeo num produto, teste com o seu arquivo pela ferramenta de video understanding da Responses API. Resultado esperado: você sabe se o seu formato entra, já que as páginas divergem sobre video input.
4. Cronometre a sua carga de trabalho com reasoning effort alto. Resultado esperado: você compara o seu tempo com os 56 minutos e 38 segundos que a Vals registrou por teste completo do índice no grau máximo, e sabe se o prazo cabe na sua aplicação.
5. Estime o custo da sua requisição mais comum e confira se ela passa de 272.000 tokens de entrada. Resultado esperado: você sabe de antemão se paga a tabela Standard ou a de long-context, que vale para a requisição inteira.

## O que conferir

Todo número desta apostila tem dono e tem recorte. O que é fato é a nota publicada pela Vals e a especificação publicada pela OpenAI; o que é leitura de cenário precisa ser marcado como tal. Abaixo, o que checar antes de confiar e de repetir o dado adiante.

- Cinco vídeos é uma demonstração, não uma taxa de sucesso para qualquer aparelho, qualquer senha ou qualquer modelo. Quatro acertos em cinco não se traduzem em probabilidade geral de quebra de senha.
- O acerto veio nas 10 primeiras tentativas, mas não há aqui informação sobre quais senhas foram usadas nem sobre o método de busca; não conclua que qualquer senha resiste ou cai em 10 tentativas.
- Toda nota da Vals vem com margem de erro, como 71,74% ± 1,13 no Vals Index e 31,03% ± 3,33 no Tax Agent Bench. Ao citar, cite a faixa.
- A Vals avisa que alguns benchmarks podem usar provider e parâmetros diferentes dos exibidos na página do modelo, e manda conferir a página de cada benchmark antes de comparar dois números entre si.
- A avaliação da Vals foi feita com reasoning effort no grau máximo, temperatura e top P e top K no padrão e 128.000 tokens de saída máxima. Fora dessa configuração, o desempenho observado pode ser outro.
- Video input e file input aparecem como não suportados na Vals e a ferramenta de video understanding aparece como disponível na Responses API, na OpenAI. Trate isso como divergência documental a ser resolvida com o seu arquivo, não como garantia de um lado nem do outro.
- Preço dobra no long-context e dobra de novo no Fast mode, e cai pela metade no Batch. Ao orçar, confira quais dos três fatores de preço sua operação usa.
- Rate limit depende do tier e sobe sozinho com volume e gasto: planejar no tier atual não garante folga no mês que vem.

Fonte: <https://www.vals.ai/models/openai_gpt-6.3-astra>

## Glossário

- Token: Pedaço de texto que o modelo lê e escreve; é a unidade cobrada no preço da API.
- Janela de contexto: Quantidade máxima de tokens que cabe numa conversa. Aqui, 1.050.000 tokens, com entrada de até 922.000 e saída de até 128.000.
- Reasoning effort: Grau de esforço de raciocínio que o modelo usa antes de responder. Este modelo aceita low, medium, high, xhigh ou max.
- Persistent reasoning: Mecanismo que mantém o raciocínio ao longo de múltiplos tool calls; quando ele é usado, o reasoning effort é omitido.
- Ajuste fino (fine-tuning): Treino do modelo em cima dos seus dados. Neste modelo, não suportado.
- Multimodal: Modelo que aceita mais de um tipo de entrada, aqui, texto, imagem e áudio.
- Video understanding: Ferramenta da Responses API feita para assistir gravações e devolver análise em texto.
- Responses API: A porta da OpenAI em que o programador manda o arquivo e recebe a resposta, no endpoint v1/responses.
- Cached input: Token de entrada que já está guardado em cache e é cobrado mais barato.
- Cache write: Cobrança para colocar conteúdo em cache, com preço ligado ao tempo de retenção.
- Long-context: Requisição acima de 272.000 tokens de entrada, que passa a ser cobrada pela tarifa mais alta em toda a requisição.
- Batch: Processamento em lote, cobrado pela metade da taxa Standard.
- Fast mode: Modo mais rápido, cobrado em dobro da taxa Standard para o mesmo comprimento de contexto.
- Vals Index: Índice geral da Vals, que compara modelos em diversos benchmarks e publica nota, custo por teste e latência.
- RPM e TPM: Requisições por minuto e tokens por minuto, os tetes de rate limit por tier.
- Flagship: O modelo principal, o carro-chefe da casa.

## Para onde ir depois

Depois de entender o teste e os números, o próximo movimento é abrir as duas páginas e ler os dados com a sua carga de trabalho na cabeça, em vez de ler como notícia.

- Abra a página do modelo na documentação da OpenAI e confira modalidades de entrada, saída, reasoning effort, Fine-tuning, Fast mode e os endpoints antes de desenhar qualquer chamada.
- Abra a página do modelo no Vals Index e leia os rankings um por um, buscando o benchmark que parece com o trabalho que você quer fazer, e não só a nota geral.
- Consulte a página de cada benchmark antes de comparar duas notas entre si, porque provider e parâmetros podem mudar de um teste para outro.
- Leia as seções de Video understanding, File inputs e Audio understanding da documentação da Responses API para saber por onde o seu arquivo entraria.
- Abra o Playground e teste o modelo antes de escrever qualquer linha de integração.
- Faça o teste ao contrário com o seu próprio vídeo e anote o que cada IA devolve; a anotação vale mais que a impressão.

Fonte: <https://developers.openai.com/api/docs/models/gpt-6.3-astra>

## Além do vídeo

- Knowledge cutoff do modelo: 18 de maio de 2026, segundo a página da OpenAI.
- A Vals avalia o modelo na versão v2.3 do Vals Index e mantém página de benchmark própria para ele.
- IOI: 94,44% ± 5,56 e 5º entre 49 modelos.
- BioMysteryBench: 79,26% ± 4,07 e 8º entre 39; Immigration: 68,61% ± 1,48 e 8º entre 27.
- Vibe Code Bench 1-100 v1.1: 49,28% ± 5,30 e 3º entre 13, o mesmo modelo que é 1º no Vibe Code Bench v1.1.1.
- Legal Research Bench v2: 58,17% ± 3,43 e 9º entre 49.
- O acesso também existe pelo ChatGPT, com API credits for ChatGPT subscribers, além do teste no Playground.
- A documentação da OpenAI oferece versão em Markdown das páginas: basta acrescentar .md ao endereço da página.
