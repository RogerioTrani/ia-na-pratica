# GLM-5.4 escreve o script que pode editar seu vídeo

_2026-12-31 · reportagem_

O GLM-5.4 é o primeiro modelo carro-chefe da Z.ai construído sobre a arquitetura Loop Transformer, e a empresa o apresenta como o começo do que chama de Generalized Coding: o modelo escreve código e uma ferramenta externa executa o trabalho pesado. Esta apostila explica o mecanismo por trás dessa afirmação, 28 camadas rodadas em duas iterações, cache híbrido, mixture-of-experts e a cabeça MTP, e abre cada porta de entrada que existe hoje: a API da Z.ai, as rotas gerenciadas listadas na vitrine do Hugging Face e os quatro motores indicados para rodar local, com o comando documentado da vLLM. Depois de ler, você sabe escolher uma rota pelo preço e pela vazão informados, entender quais números são do GLM-5 e quais são do 5.4, montar seu primeiro script de automação de mídia com uma sequência de revisão antes de executar, e identificar na licença os dois requisitos que ativam a revisão de segurança da Z.ai.

## Como usar esta lista

O anúncio da Z.ai sobre o GLM-5.4 traz duas coisas separadas: uma afirmação de arquitetura (o modelo repete um bloco de camadas em vez de crescer em parâmetros) e uma afirmação de uso (código como base para tarefas mais amplas, que a empresa batizou de Generalized Coding). Esta apostila trata das duas e depois desce para o concreto: onde chamar o modelo, quanto custa, com que velocidade e com que hardware.

A parte de ação está organizada como uma lista de portas de entrada. Duas são gerenciadas, a API da Z.ai, onde o modelo atende pelo nome glm-5.4, e as rotas de inferência exibidas na vitrine do Hugging Face. Quatro são locais, exatamente na ordem em que a ficha do modelo as apresenta: SGLang, vLLM, TokenSpeed e Transformers. Todas têm endereço oficial na seção correspondente.

O que há em comum entre elas: Nenhuma executa nada sozinha. O modelo devolve texto, o guia da API declara texto na saída, e é uma ferramenta externa, editor de vídeo, motor de jogo ou software de CAD, que faz o corte, a legenda ou a modelagem. Por isso toda porta desta lista vem acompanhada de uma etapa de revisão sua.

Serve para dois perfis. Se você quer produzir, leia primeiro "Por onde começar" e as seções de API e rotas gerenciadas. Se você administra infraestrutura, vá direto às seções de hardware, preço e vazão, e decida com números do seu próprio teste. Vazão, preço e contagens de derivados têm data de leitura e mudam rápido.

## Por onde começar

O caminho mais curto para sentir o modelo trabalhando não é instalar nada: é pegar uma tarefa repetitiva, escrever o passo a passo em palavras e pedir o script. A sequência abaixo é a que o guia da API e a ficha sustentam.

1. Escolha uma tarefa que se repete toda semana e escreva o passo a passo em palavras, o corte, a legenda ou a conversão, na ordem em que você faz hoje. Resultado esperado: uma lista numerada de etapas, cada uma com entrada e saída claras, que um script consegue reproduzir.
2. Confirme que a interface que você vai usar aceita o formato do seu arquivo. O guia da API lista vídeo, imagem, texto e arquivo na entrada e texto na saída, mas o detalhamento escrito no guia é o da imagem: as outras modalidades dependem da interface. Resultado esperado: você sabe onde o arquivo entra e o que sai dele.
3. Use um arquivo próprio ou expressamente autorizado, e confira as regras de dados do serviço antes de enviar qualquer coisa para fora da sua máquina. Resultado esperado: nada sensível sobe para um serviço remoto sem que a política do serviço cubra aquele tipo de arquivo.
4. Peça um script compatível com a ferramenta que você já usa, citando o nome da ferramenta e a versão quando você a conhece. Resultado esperado: um código que você consegue ler linha por linha, com dependências identificáveis.
5. Revise dependências e permissões antes de executar: o que o script instala, onde escreve e quais pastas ele pode tocar. Resultado esperado: uma lista curta de mudanças que o script fará na sua máquina.
6. Faça o primeiro teste numa cópia autorizada do arquivo, nunca no original, e compare o tempo de escrever e revisar com o tempo de fazer à mão. Resultado esperado: um número seu, em minutos, que decide se a automação compensa.

Fonte: <https://docs.z.ai/guides/llm/GLM-5.4>

## O anúncio: o primeiro carro-chefe com Loop Transformer

A Z.ai descreve o GLM-5.4 como seu primeiro modelo carro-chefe construído sobre a arquitetura Loop Transformer, e afirma que ele atinge níveis de inteligência comparáveis aos de modelos de 2T a 3T de parâmetros. Essa comparação é afirmação da própria empresa, escrita na página da ficha, não é resultado de um benchmark independente publicado junto.

A ideia central cabe numa frase: O modelo repete o mesmo bloco de camadas e ganha mais voltas de raciocínio. Em vez de acrescentar parâmetros para ficar mais profundo, ele faz o mesmo conjunto de pesos trabalhar mais de uma vez sobre a representação. É uma troca: profundidade de raciocínio comprada com computação por token, não com tamanho de arquivo.

O repositório no Hugging Face foi criado em 1º de dezembro de 2026, data que aparece no metadado oficial da página. Esse metadado registra a abertura do repositório, e não fixa por si a data do anúncio no blog nem a disponibilidade do modelo em todas as interfaces.

A entrada anunciada no guia da API cobre vídeo, imagem, texto e arquivo, com texto na saída. O ponto que merece atenção é o recorte: o guia detalha a imagem, e as demais modalidades dependem da interface que faz a chamada. Um mesmo arquivo pode ser aceito em uma porta e rejeitado em outra, e isso não contradiz o anúncio, o anúncio é do modelo, a disponibilidade é do endpoint.

Fonte: <https://huggingface.co/zai-org/GLM-5.4>

## Generalized Coding: código vira a base de outras tarefas

A página do GLM-5.4 enquadra o modelo como o início de uma fase que a Z.ai chama de Generalized Coding, descrita no texto da ficha como o momento em que código passa a ser a base para resolver uma faixa muito mais ampla de tarefas e abrir novas capacidades. A expressão aparece também no título da coleção que a empresa montou em torno do modelo: "Toward Generalized Coding with Our First Loop Transformer".

A diferença em relação ao uso comum de um modelo de linguagem está em quem executa. Num chat tradicional, o texto é a resposta: alguém lê e faz o trabalho. Nesse desenho, o texto é um programa que opera uma ferramenta, e a ferramenta faz o trabalho pesado. Quem corta o vídeo, quem renderiza a legenda, quem move os eixos de um braço mecânico é o editor, o motor de jogo ou o software de CAD.

Isso muda o que você avalia no resultado. Um script errado não produz uma resposta ruim: produz um arquivo quebrado, uma renderização perdida ou nenhuma saída. Por isso o desenho depende de três coisas que o modelo não fornece sozinho, uma ferramenta compatível, autorização sobre o arquivo e revisão do código antes de rodar.

A boa notícia prática é que a barreira de entrada é a que você já tem: descrever com precisão uma sequência que você faz sempre igual. Quanto mais explícito o passo a passo, mais testável o script. Sequência repetitiva e bem especificada é a melhor candidata; tarefa criativa e indefinida não é.

Fonte: <https://huggingface.co/zai-org/GLM-5.4>

## O que a Z.ai demonstra

![O modelo escreve o script que o FreeCAD executa, com parâmetro nomeado no código.](figuras/05-o-que-a-z-ai-demonstra.png)

_O modelo escreve o script que o FreeCAD executa, com parâmetro nomeado no código._

A documentação da Z.ai traz exemplos concretos do GLM-5.4 operando ferramentas: gerar e editar conteúdo audiovisual, modelar em CAD um braço de seis eixos no FreeCAD e montar uma experiência interativa em três dimensões de observação de aves. O blog da empresa descreve ainda a criação demonstrativa de um jogo.

O exemplo do braço de seis eixos é o mais didático, porque mostra a forma da tarefa. O modelo não "desenha" a peça: ele escreve o script que o FreeCAD executa, e cada junta do braço aparece como parâmetro nomeado no código. Errar um ângulo é errar uma linha, o que é exatamente o que torna a revisão útil.

Imagine que sua tarefa semanal parecida com essa seja exportar todo clipe bruto de uma pasta em versão vertical com legenda queimada. A mesma estrutura vale: você descreve as etapas em palavras, pede o script na linguagem que o editor aceita, e confere etapa por etapa numa cópia. A diferença é só a ferramenta.

São demonstrações da própria casa, escolhidas pela empresa para mostrar o caminho que ela quer abrir. Não são teste independente nem garantia de qualidade: medem o que a Z.ai decidiu exibir, com os arquivos e as ferramentas que a Z.ai escolheu.

Fonte: <https://docs.z.ai/guides/llm/GLM-5.4>

## A conta das camadas e o cache híbrido

![O bloco de 28 roda em duas iterações entre 26 camadas de abertura e 24 de fechamento.](figuras/06-a-conta-das-camadas-e-o-cache-hibrido.png)

_O bloco de 28 roda em duas iterações entre 26 camadas de abertura e 24 de fechamento._

A documentação da Z.ai mostra como a arquitetura entra na máquina: o GLM-5.4 roda 28 camadas do modelo base GLM-5 ao longo de duas iterações. O mesmo bloco de pesos trabalha duas vezes sobre a representação, e a rede ganha profundidade de raciocínio sem duplicar os pesos daquele bloco. A conta vale para o bloco repetido, não para o modelo inteiro.

A receita informa que as 28 camadas do modelo base são executadas em duas iterações.

O ponto caro de repetir um bloco é o cache. Na primeira volta a rede já calculou chaves e valores de atenção e os índices de quais posições importam; recalcular tudo na segunda custaria memória e tempo. A documentação descreve um cache híbrido para resolver isso: a segunda volta reutiliza o KV esparso selecionado na primeira, mantém uma janela local própria e reaproveita os índices de atenção da primeira passagem.

O efeito é economia adicional de memória e de índices. O que não vem junto é garantia: nada nessa descrição assegura latência total menor que a de outro modelo, porque a segunda volta ainda processa cada token uma vez a mais.

- Prelude (abertura): 26 camadas, aplicadas uma vez.
- Loop (bloco repetido): 28 camadas, aplicadas duas vezes = 56 aplicações.
- Coda (fechamento): 24 camadas, aplicadas uma vez.
- Total: 78 camadas distintas e 106 aplicações por passagem.

Fonte: <https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json>

## A ficha dos arquivos: parâmetros, bytes e a escala da linha anterior

O peso real aparece na ficha. A vitrine arredonda para 754B params, com tipos de tensor BF16, F8_E4M3 e F32 misturados, a razão de os arquivos serem bem menores do que um arquivo BF16 puro desse tamanho sugeriria.

Cada métrica conta uma coisa diferente, e é aí que a comparação costuma quebrar. O texto do anúncio do GLM-5 informa 744B parâmetros, com 40B ativos. O rodapé de arquivos do Hugging Face traz 754B params tanto na página do GLM-5 quanto na do GLM-5.4. A receita da vLLM descreve aproximadamente 754B no GLM-5.4 somando o codificador visual e a camada MTP, com cerca de 32B ativos por token. Não conclua que a diferença entre todas as métricas se explica só pelo codificador e pela MTP: o GLM-5 não tem essa decomposição publicada no mesmo formato.

O modelo é um mixture-of-experts: Só parte dos especialistas acende a cada token.

A régua de comparação é a linha anterior. O GLM-4.5 tinha 355B parâmetros, 32B ativos por token e treino em 23T tokens. O GLM-5 subiu para 744B, com 40B ativos, e o pré-treino foi de 23T para 28,5T tokens. São números do histórico do GLM-5, não do pré-treino do 5.4. A Z.ai também embutiu no GLM-5 a atenção esparsa do DeepSeek, que reduz o trabalho de atenção preservando o contexto longo, e usou o slime, sua infraestrutura de reforço assíncrono.

- Parâmetros nos arquivos: 753.985.860.610 (vitrine: 754B params).
- Tipos de tensor declarados na ficha: BF16 · F8_E4M3 · F32.
- Ativos por token: Cerca de 32B na descrição da receita da vLLM para o GLM-5.4; 40B no texto do anúncio do GLM-5.
- Formato de distribuição no repositório oficial: GLM-5.4 em MXFP8, GLM-5.4-FP8 em FP8 e GLM-5.4-BF16 em BF16, todos listados como 744B-A40B na tabela de download, com link para Hugging Face e ModelScope.

Fonte: <https://github.com/zai-org/GLM-5>

## MTP: candidatos antes da confirmação

A receita da vLLM descreve no GLM-5.4 uma cabeça extra, o MTP (multi-token prediction), contada dentro dos aproximadamente 754B. Ela prevê vários tokens por passo de decodificação, em vez de um só.

O funcionamento é uma aposta controlada: O modelo adianta alguns candidatos e a etapa de verificação aceita apenas os que passam. Por isso a MTP não é garantia de que vários tokens finais saiam de uma vez, quando a aposta falha, o trabalho extra se perde e o passo recomeça do ponto aceito.

A consequência prática é que o ganho depende das condições de inferência: lote, hardware e configuração mudam o resultado, e a própria receita documenta configurações muito diferentes entre si. Não reduza isso a "mais rápido".

E o ponto que mais confundem em fatura: A MTP não reduz automaticamente o número de tokens cobrados nem o preço da rota gerenciada. Ganho de hardware não vira desconto no preço de outra empresa.

Fonte: <https://recipes.vllm.ai/zai-org/GLM-5.4>

## As notas da geração GLM-5

Antes das barras, o recorte: As notas vêm do relatório técnico 2602.15763, enviado em 17 de fevereiro de 2026 e revisado em 24 de fevereiro de 2026, e comparam modelos da geração GLM-5. Os números abaixo são resultados reportados exclusivamente para o GLM-5 naquela avaliação, não para o GLM-5.4. A comparação do 5.4 com modelos de 2T a 3T parâmetros é afirmação da empresa na página da ficha.

O blog do 5.4 traz um contraste que ajuda a ler qualquer tabela de arquitetura: uma ablação em modelo de 30B, com cerca de 10% mais computação de treino e saídas 10 a 14% mais curtas na maioria dos benchmarks citados. É teste de arquitetura em modelo menor, não teste do modelo final de 754B.

A condição de cada linha importa tanto quanto o número. As linhas têm colunas originais e verificadas, harnesses diferentes, limites de tempo e até modelos concorrentes funcionando como juiz. Olhe a coluna marcada antes de comparar.

- SWE-bench Verified: GLM-5 marca 77,8. Ficam à frente Claude Opus 4.5, com 80,9, e GPT-5.2 xhigh, com 80,0; logo atrás, Kimi K2.5 com 76,8, Gemini 3 Pro com 76,2, GLM-4.7 com 73,8 e DeepSeek-V3.2 com 73,1. A medição usa o ambiente OpenHands com instrução adaptada, e o benchmark corrige issues reais em repositório.
- Terminal-Bench 2.0 com a harness Terminus 2: GLM-5 marca 56,2 na coluna original e 60,7 no conjunto verificado, que corrige instruções ambíguas do benchmark. Claude Opus 4.5 registra 59,3, GPT-5.2 fica em 54,0, Kimi K2.5 em 50,8, GLM-4.7 em 41,0 e DeepSeek-V3.2 em 39,3. O card não confirma que os 59,3 do Opus venham do conjunto verificado, então a distância curta não virou superioridade comprovada em condições idênticas.
- Condições da linha Terminus 2: Limite de duas horas por tarefa, temperatura 0,7, top_p 1,0, máximo de 8.192 tokens novos por resposta, janela de 128K, com recursos limitados a 16 CPUs e 32 GB de RAM.
- Terminal-Bench 2.0 com a harness do Claude Code: GLM-5 repete 56,2 na coluna original e aparece com 61,1 no conjunto verificado. Claude Opus 4.5 fica em 57,9, DeepSeek-V3.2 em 46,4 e GLM-4.7 em 32,8. A tabela não reporta pontuações de Kimi K2.5, Gemini 3 Pro e GPT-5.2 nessa configuração, então a comparação é parcial.
- Condições da linha Claude Code: Avaliação em Claude Code 2.1.14 (modo think, esforço padrão), temperatura 1,0, top_p 0,95, até 65.536 tokens novos, sem limite de tempo de parede e mantendo as travas de CPU e memória por tarefa, com média de 5 execuções. A casa corrigiu problemas de ambiente que o próprio Claude Code introduzia. Não atribua o ganho só à troca de harness: ali muda também o conjunto, do original para o verificado.
- O conjunto verificado usado nas duas linhas está publicado como zai-org/terminal-bench-2-verified, no Hugging Face.
- AIME 2026 I: A tabela comparativa do relatório traz 92,7 para o GLM-5, e a seção de resultados de avaliação da página do modelo traz 95,83 (MathArena/aime_2026). As duas cifras convivem na mesma fonte, com origem de medição diferente, mais um motivo para checar qual painel você está citando.

Fonte: <https://huggingface.co/zai-org/GLM-5>

## glm-5.4 — chat e API da Z.ai

O caminho mais curto para usar o modelo hoje é a plataforma da Z.ai, onde a API já serve o GLM-5.4. O guia traz o nome exato que você passa no campo de modelo, recomenda raciocínio ativado e esforço no máximo, e declara contexto de 1M tokens com saída de até 128K por resposta. Entrada e saída dividem essa mesma janela: uma resposta longa consome espaço que era do prompt.

Um milhão de tokens é espaço suficiente para colar roteiro, planilha e código longo na mesma conversa, desde que a interface aceite o arquivo na entrada, a janela é de contexto, não uma promessa de que qualquer formato seja lido por qualquer porta.

Para quem já assina, o modelo está na cota dos assinantes, e o plano de cota semanal equivale a 1,5 vez o do GLM-5.3. Essa regra vale para esses planos, não para qualquer rota: quem chama por preço por token não herda essa relação.

Comece por aqui quando você quer validar a ideia do script antes de pensar em infraestrutura. Considere o tempo de revisão e verifique os preços da plataforma antes de usar a API.

- Modelo: GLM-5.4. Consulte a documentação da API da Z.ai para obter o identificador exato.
- Contexto: 1M tokens, compartilhado entre entrada e saída.
- Saída máxima: Até 128K tokens por resposta.
- Recomendação do guia: Raciocínio ativado e esforço no máximo.
- Cota: GLM-5.4 já incluído na cota dos assinantes; plano de cota semanal equivalente a 1,5 vez o do GLM-5.3.

```
glm-5.4
```

Fonte: <https://docs.z.ai/guides/llm/GLM-5.4>

## Rotas gerenciadas na vitrine do Hugging Face

A ficha do GLM-5.4 habilita provedores de inferência para Text Generation e lista 6 rotas, todas via OpenRouter: Amazon Bedrock, BaseTen, DeepInfra, Mistral, Parasail e PrimeIntellect. Na coleta de 25 de dezembro de 2026, a entrada vai de US$ 1,19 a US$ 1,40 por milhão de tokens e a saída fica entre US$ 3,74 e US$ 4,40. São preços-base dinâmicos, não proposta comercial.

O cache de entrada tem tarifa própria, registrada rota por rota: não é desconto sobre todo o trabalho. Rotas com cache de leitura barato compensam conversas que repetem o mesmo bloco longo; rotas com cache caro compensam chamadas curtas e variadas. Faça a conta com o seu padrão de uso.

A vitrine também mostra adesão em cima do modelo, e os dois grupos de números dizem coisas diferentes. Popularidade conta adesão; tamanho de arquivo conta peso de infraestrutura. Cada um entra separado na sua decisão.

A ficha do Hugging Face exibe seis provedores por meio do OpenRouter. Não confunda as 6 opções exibidas na ficha com o catálogo inteiro, e lembre que são 6 rotas de texto, não 6 garantias de modalidade ou de contexto cheio.

- Amazon Bedrock, entrada US$ 1,40, saída US$ 4,40, cache de leitura US$ 0,26 e gravação de cache US$ 1,75 por milhão de tokens; contexto de 1.048.576, saída máxima de 131.072; chamada de ferramenta e saída estruturada habilitadas; 61 tokens/s e latência de primeiro token no intervalo informado abaixo, na coleta de 25/12/2026.
- BaseTen, entrada US$ 1,40, saída US$ 4,40, cache de leitura US$ 0,18; contexto de 1.048.576, saída máxima de 262.144; quantização fp8 declarada; chamada de ferramenta habilitada e saída estruturada marcada como desabilitada; 81 tokens/s na mesma consulta.
- DeepInfra — a mais barata do retrato: Entrada US$ 1,19, saída US$ 3,74, cache de leitura US$ 0,221; contexto de 1.000.000, saída máxima de 131.072; quantização fp4 declarada; saída estruturada e chamada de ferramenta habilitadas; 101 tokens/s.
- Mistral, entrada US$ 1,40, saída US$ 4,40, cache de leitura US$ 0,18; contexto de 1.048.576, saída máxima de 131.072; quantização nvfp4 declarada; saída estruturada e chamada de ferramenta habilitadas; 74 tokens/s.
- Parasail, entrada US$ 1,40, saída US$ 4,40, cache de leitura US$ 0,26; contexto de 1.048.576, saída máxima de 131.072; quantização fp8 declarada; 136 tokens/s.
- Latência do primeiro token na coleta de 25/12/2026: de 455,5 a 1.566,5 milissegundos entre as rotas listadas. É o número que pesa em conversa interativa, porque é o tempo até a primeira palavra aparecer.
- Fora da ficha, a Z.ai informa até 200 tokens por segundo fora do pico e 70 a 80 no pico, sobre a própria infraestrutura. É declaração da empresa sobre a casa dela, não medição comparável entre rotas.
- Adesão na coleta de 25/12/2026: 26 quantizações, 11 ajustes finos, 3 drafters derivados e 2 espaços montados em cima do modelo, com 4.275 downloads no último mês e 802 curtidas. Download não é usuário único nem prova de execução, e não mede a transferência completa dos pesos.

Fonte: <https://huggingface.co/zai-org/GLM-5.4>

## SGLang

Para rodar em máquina própria, a Z.ai lista primeiro o SGLang. É um motor de inferência que documenta o serving desse modelo em cookbook oficial, e o código aberto fica no GitHub.

Suporte documentado não é instalação simples. Você ainda precisa de hardware que caiba os arquivos e de tempo para ajustar paralelo de tensor e uso de memória até o serviço subir estável, e é exatamente nesse ajuste que a maior parte das tentativas locais consome o dia.

O recorte de uso importa: O caminho é indicado para quem já montou serving de modelo grande. Se você nunca calibrou memória de cache, comece pela rota gerenciada e só desça para a GPU quando o volume justificar, o critério é custo por milhão de tokens da sua carga contra o custo da máquina, não a vontade de ter controle.

Rode e meça no seu ambiente. Vazão de uma máquina não é vazão da sua, e o documento oficial não substitui o teste com seu lote e seu contexto.

- Comece pelo cookbook do modelo: Cookbook.sglang.io/autoregressive/GLM/GLM-5.4.
- Código-fonte do motor: Github.com/sgl-project/sglang.

Fonte: <https://cookbook.sglang.io/autoregressive/GLM/GLM-5.4>

## vLLM

A receita oficial da vLLM para o GLM-5.4 está publicada e traz um recado direto no pré-requisito: nenhuma versão estável do pacote atende ao modelo ainda, então o caminho é a imagem especializada, vllm/vllm-openai:glm54 para NVIDIA ou vllm/vllm-openai-rocm:glm54 para AMD.

Na configuração padrão documentada, entram quatro GPUs GB300 de 288 GB cada, com tensor parallel e exportação de pesos em MXFP8. O comando abaixo sobe o serviço de inferência nessas quatro placas, já com o parse de ferramenta e de raciocínio ajustados para o modelo, e a mesma receita documenta outras plataformas.

O resultado esperado é o serviço de inferência do zai-org/GLM-5.4 no ar em tensor parallel 4, com parse de ferramenta e de raciocínio ativados.

Rodar depende do seu ambiente, das versões instaladas e da capacidade disponível. Sem esse hardware, a rota gerenciada é a comparação mais direta por custo e requisitos.

- A versão em texto puro da configuração, com a mesma consulta de hardware, fica em https://recipes.vllm.ai/zai-org/GLM-5.4.md.
- Código-fonte do motor: Github.com/vllm-project/vllm.

```
VLLM_USE_RUST_FRONTEND=1 vllm serve zai-org/GLM-5.4 --tensor-parallel-size 4 --attention-backend FLASHINFER_MLA_SPARSE --kv-cache-dtype nvfp4_ds_mla --kernel-config '{"sparse_indexer_topk_backend":"flashinfer_gvr2"}' --tool-call-parser glm47 --enable-auto-tool-choice --reasoning-parser glm47
```

Fonte: <https://recipes.vllm.ai/zai-org/GLM-5.4>

## TokenSpeed

O terceiro nome da lista da Z.ai é o TokenSpeed, motor de inferência da Lightseek. A página oficial traz receita específica para o GLM-5.4, listada no índice de modelos que o próprio README do projeto aponta.

O documento cobre serving do checkpoint MXFP8 com KV em BF16 e MTP ativo, em quatro GPUs B300 da NVIDIA ou oito MI355X e MI350X da AMD, e descreve só entrada de texto. É rota para quem já monta serving de modelo grande e quer comparar vazão entre motores com a mesma carga.

A promessa de velocidade só se confirma no seu teste. Compare as vazões com o mesmo prompt, o mesmo contexto e o mesmo limite de saída em cada motor; sem isso, a medição não diz nada.

Como a receita restringe a entrada a texto, ela não é o caminho para o cenário de vídeo, imagem e arquivo que o guia da API descreve. Se o seu caso depende de arquivo multimodal, confirme a modalidade na interface antes de dimensionar a máquina.

- Receita específica do GLM-5.4: Https://lightseek.org/tokenspeed/recipes/glm-5-4.
- Índice de receitas do TokenSpeed: Https://lightseek.org/tokenspeed/recipes/models#glm-5-4.
- Código-fonte: Github.com/lightseekorg/tokenspeed.

Fonte: <https://lightseek.org/tokenspeed/recipes/glm-5-4>

## Transformers

Fechando a lista da Z.ai, o Transformers é a biblioteca do Hugging Face que carrega o modelo em código Python, e a ficha vem marcada com ela: a biblioteca declarada na página é transformers, entre as etiquetas da ficha. A marcação é a indicação da própria Z.ai, não uma instalação testada por você nem garantia para toda versão do modelo.

A mesma página habilita provedores de inferência, com 6 nomes para conversar com o modelo sem instalar nada. Para começar hoje, o caminho mais curto é uma chamada de API e o seu primeiro script de corte, o Transformers entra depois, quando você precisa carregar o modelo dentro de um pipeline próprio.

Carregar não é o mesmo que servir: Servindo, você também responde por memória de cache, paralelo e tempo de resposta.

- Documentação da biblioteca: Huggingface.co/docs/transformers.
- Etiquetas técnicas registradas na ficha: Transformers, safetensors, glm_loop, mxfp8 e conversational.
- Classe de modelo indicada pela página para carregamento automático: AutoModelForSeq2SeqLM.

Fonte: <https://huggingface.co/docs/transformers>

## Cuidados

A licença é o item mais fácil de perder antes de comercializar. A ficha marca licença própria da Z.ai, não MIT, e o texto está publicado no repositório. Dois requisitos cumulativos ativam a revisão de segurança da empresa antes de qualquer uso comercial do software ou dos derivados: primeiro, o licenciado ou alguma afiliada opera negócio de Model as a Service; segundo, a receita agregada do grupo passa de US$ 1 bilhão em 12 meses consecutivos.

A definição de MaaS deixa fora a funcionalidade específica embutida em produto de usuário final e o simples encaminhamento de requisições a modelos hospedados por terceiros. Isso não é isenção irrestrita para qualquer uso comercial: quem atende os dois requisitos acima precisa passar pela revisão. A licença ainda pede para preservar avisos, exige cumprimento das leis e não garante resultado.

Sobre os números que circulam no assunto: Eles têm dono e têm data. As notas de benchmark são do GLM-5, a comparação com modelos de 2T a 3T é afirmação da Z.ai, e preço, vazão e contagens de derivados são retratos de uma consulta. Trate cada um com a etiqueta de onde veio.

- Licença: Leia o texto em https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE antes de qualquer uso comercial. Não é MIT.
- Acesso a ferramenta: O chat não ganha acesso à sua ferramenta só porque ela está aberta. A execução acontece fora do modelo, na ferramenta que você disponibilizar.
- Dados: Antes de enviar arquivo a um serviço remoto, confira as regras de dados e a autorização sobre aquele arquivo. Arquivo próprio ou expressamente autorizado.
- Código gerado: Revise linha por linha, porque pode falhar. Confira dependências e permissões antes de executar e faça o primeiro teste numa cópia autorizada.
- Multimodalidade: O guia da API lista vídeo, imagem, texto e arquivo na entrada e texto na saída, mas detalha a imagem. As outras modalidades dependem da interface, confirme na rota que você escolheu.
- Contexto: Entrada e saída dividem a mesma janela de 1M tokens, com saída de até 128K. A soma não pode ultrapassar a janela, e uma interface aceitar a janela declarada não é promessa de processamento perfeito de arquivo enorme.
- Cota: A regra de 1,5 vez a cota do GLM-5.3 vale para os planos citados no guia, não para qualquer rota ou plano.
- Preço e vazão: São preços-base dinâmicos e retratos que mudam rápido, sem teste independente nem contrato de velocidade. Confirme na página da rota no momento da decisão.
- Hardware: Tamanho de arquivo em disco não é RAM necessária, e modelo mixture-of-experts não obriga os pesos a caber numa única GPU.
- Benchmark: O 60,7 do GLM-5 no Terminus 2 é do conjunto verificado, e o card não confirma que os 59,3 do Claude Opus 4.5 venham desse mesmo conjunto. A Z.ai declara limite de duas horas por tarefa no Terminus 2. Compare coluna com coluna e condição com condição.
- Demonstrações: Os exemplos de vídeo, jogo, modelagem 3D e CAD são demonstrações da própria casa, escolhidas pela empresa. Não são teste independente nem garantia de qualidade.
- Contagens da vitrine: Download não é usuário único, nem prova de execução, nem medição da transferência completa dos pesos.
- Fato e hipótese: Fato é o que está em ficha, guia, receita e relatório; hipótese é qualquer extrapolação de que o ganho de uma rota ou de um motor se repete na sua carga.

Fonte: <https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE>

## Glossário

- Loop Transformer: Arquitetura em que um mesmo bloco de camadas é aplicado mais de uma vez, ganhando voltas de raciocínio sem duplicar os pesos daquele bloco.
- Iteração (volta): Uma passada completa do bloco repetido sobre a representação do texto. No GLM-5.4 são duas.
- Prelude e Coda: As 26 camadas de abertura e as 24 de fechamento, que rodeiam o bloco repetido e são aplicadas uma única vez.
- Camada distinta x aplicação: 78 camadas com pesos próprios produzindo 106 execuções de camada por passagem.
- KV cache: Memória das chaves e valores de atenção já calculados, reutilizada para não refazer trabalho.
- Cache híbrido: Combinação de KV esparso reaproveitado da primeira volta com uma janela local própria na segunda.
- Atenção esparsa (DSA): Técnica que olha só parte das posições do contexto, reduzindo o custo da atenção em janelas longas; é a do DeepSeek, embutida no GLM-5.
- Índice de atenção: A seleção de quais posições merecem atenção, reaproveitada da primeira para a segunda volta.
- Mixture-of-experts (MoE): Arquitetura em que só parte dos especialistas é ativada a cada token, por isso tamanho total e tamanho ativo divergem.
- Parâmetros ativos: Os pesos que de fato participam da geração de um token, no caso cerca de 32B no GLM-5.4.
- MTP (multi-token prediction): Cabeça extra que propõe vários candidatos por passo, com verificação aceitando só os válidos.
- Tensor parallel: Dividir as matrizes do modelo entre várias GPUs para caber e rodar.
- MXFP8, FP8, BF16, F32, NVFP4: Formatos numéricos usados nos pesos e no cache. Formato menor economiza espaço e memória, e é o que explica um arquivo de 780 GB com contagem de 754B parâmetros.
- Safetensors: Formato de distribuição dos tensores usado pela ficha, com arquivos particionados.
- Quantização: Versão do modelo com pesos comprimidos em formato menor, derivada do original.
- Fine-tune (ajuste): Versão derivada treinada sobre dados específicos.
- Drafter: Modelo auxiliar que gera candidatos para decodificação especulativa.
- Janela de contexto: Espaço compartilhado entre prompt e resposta, no caso 1M tokens, com saída de até 128K.
- Latência do primeiro token: Tempo entre enviar a requisição e receber a primeira palavra; pesa em conversa interativa.
- Tokens/s: Quantos tokens de saída o motor produz por segundo em determinada condição de carga.
- Harness: O ambiente de avaliação que envolve o modelo durante o teste, a mesma tarefa muda de nota conforme a harness.
- Conjunto verificado: Versão de um benchmark com instruções ambíguas corrigidas, no caso publicada como zai-org/terminal-bench-2-verified.
- SWE-bench Verified: Teste que mede a correção de issues reais em repositórios, em percentual.
- Terminal-Bench 2.0: Benchmark de tarefas reais de terminal.
- OpenRouter: Camada de roteamento por onde passam as rotas listadas na ficha.
- MaaS (Model as a Service): Vender acesso a um modelo como serviço, a categoria de negócio que, combinada com receita acima de US$ 1 bilhão, ativa a revisão de segurança da licença.
- Ablação: Teste que troca uma parte da arquitetura para medir o efeito dela isoladamente.

## Para onde ir depois

![Da leitura à execução: guia da API, anúncio oficial, ficha e o primeiro script.](figuras/18-para-onde-ir-depois.png)

_Da leitura à execução: guia da API, anúncio oficial, ficha e o primeiro script._

A sequência abaixo vai da leitura à execução: primeiro você entende o que a empresa afirma, depois confere nas páginas de onde cada número veio, e só então monta o primeiro script com critério de comparação definido.

- Leia o guia da API do GLM-5.4 para conferir modalidades, nome do modelo, janela de contexto e recomendação de esforço: https://docs.z.ai/guides/llm/GLM-5.4.
- Leia o anúncio oficial com as demonstrações de vídeo, jogo, modelagem 3D e CAD: https://z.ai/blog/glm-5.4.
- Abra a ficha para checar parâmetros, tipos de tensor, rotas de inferência e contagens de derivados: https://huggingface.co/zai-org/GLM-5.4.
- Antes de planejar uso comercial, leia o texto da licença: https://huggingface.co/zai-org/GLM-5.4/blob/main/LICENSE.
- Para instalação local, siga a receita da vLLM, o cookbook do SGLang ou a receita do TokenSpeed, uma por vez, no mesmo hardware quando quiser comparar: https://recipes.vllm.ai/zai-org/GLM-5.4, https://cookbook.sglang.io/autoregressive/GLM/GLM-5.4, https://lightseek.org/tokenspeed/recipes/glm-5-4.
- Para entender a geração anterior e as tabelas comparativas, leia o relatório técnico 2602.15763: https://arxiv.org/abs/2602.15763.
- Pratique com um caso pequeno: Escolha um corte que você faz sempre igual, escreva o passo a passo em palavras e gere o script para a ferramenta que você já usa.
- Monte seu critério de sucesso antes do primeiro teste: tempo total, tempo de revisão e quantidade de intervenções manuais. Sem número de comparação com o trabalho à mão, não há como decidir se a automação compensa.
- Guarde as instruções que funcionaram. O roteiro revisado vira ativo do seu trabalho e a mesma lógica abre legenda, conversão e modelagem.

Fonte: <https://docs.z.ai/guides/llm/GLM-5.4>

## Além do vídeo

- SWE-bench Multilingual: GLM-5 marca 73,3, contra GLM-4.7 66,7, DeepSeek-V3.2 70,2, Kimi K2.5 73,0, Gemini 3 Pro 65,0 e GPT-5.2 72,0, ficando atrás de Claude Opus 4.5 com 77,5.
- CyberGym: GLM-5 marca 43,2 contra Claude Opus 4.5 50,6, e o resultado é de corrida única (Pass @1) sobre 1.507 tarefas, em Claude Code 2.1.18 sem ferramentas web e com 250 minutos por tarefa.
- HLE: GLM-5 marca 30,5 no subconjunto só de texto e 50,4 com ferramentas; o julgamento dessas tarefas usa o GPT-5.2 (medium) como modelo juiz, e o MCP-Atlas usa o Gemini 3 Pro.
- MCP-Atlas (conjunto público): GLM-5 marca 67,8, com 500 tarefas e limite de 10 minutos por tarefa; τ²-Bench: 89,7, com ajuste de prompt em Retail e Telecom e correções de domínio no Airline.
- O trecho fornecido não informa resultados ou procedimentos de avaliação no BrowseComp.
- GPQA-Diamond 86,0, HMMT Nov. 2025 96,9 e IMOAnswerBench 82,5 na tabela do relatório, com GPT-5.2 (xhigh) à frente em HMMT (97,1) e IMOAnswerBench (86,3).
- Os parâmetros de avaliação das tarefas não são informados.
- Requisitos de versão declarados para o GLM-5: vLLM v0.19.0+, SGLang v0.5.10+, KTransformers v0.5.3+, Transformers v0.5.4+ e xLLM v0.8.0+, com guias próprios para Ascend NPU e KTransformers.
- A página do GLM-5 registra 95.816 downloads no último mês, 10 adapters, 38 finetunes, 1 merge, 19 quantizations e 100 Spaces usando o modelo.
- Na ficha do GLM-5.4, o template de conversa injeta a etiqueta de esforço de raciocínio, aceitando low e high com padrão max, e identifica <|endoftext|> como token de preenchimento.
- O repositório oficial lista os modelos da família com tamanho e precisão: GLM-5.3 e versões anteriores como 744B-A40B, e GLM-5.3-Flash como 320B-A18B sobre corpus de 30T tokens, com atenção híbrida esparso-linear.
