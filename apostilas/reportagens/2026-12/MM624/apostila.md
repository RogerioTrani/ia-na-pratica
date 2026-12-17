# DeepSeek V4.1 Flash: o agente que guarda menos e termina mais

_2026-12-17 · reportagem_

A DeepSeek lançou o DeepSeek-V4.1-Flash-1214, um modelo aberto multimodal com pesos em licença MIT, 552B de parâmetros de backbone e contexto de até 1 milhão de tokens. Esta apostila explica o que foi anunciado, lê cada benchmark com os números dos concorrentes e mostra de onde vem o salto: o cache KV caiu para 890 bytes por token e o modelo passou a chamar ferramentas em paralelo. Depois de ler, você consegue interpretar as notas do Terminal-Bench 4.1, do Terminal-Bench Science 0.1, do SWE-sweep, do OSWorld V2.1 e do THU-ResearchMath sem confundir recorte, e saber quais ajustes de chamada usar. Você também sai daqui sabendo como baixar os pesos, qual a pasta de inferência local, o que o deepseek-recipe faz e como rodar o Terminal-Bench 4.1 você mesmo com o Harbor.

## Como usar esta lista

Cada seção desta apostila cobre uma parte do anúncio do DeepSeek-V4.1-Flash-1214: o que é o modelo, cada benchmark um por um, a arquitetura que barateou a memória, os limites declarados pela própria DeepSeek e o caminho prático para usar os pesos. O fio comum é um só: um modelo aberto que foi feito para executar tarefas longas com menos memória e menos idas e voltas com ferramentas.

Serve para duas pessoas. Quem monta agente usa as seções de benchmarks, de chamadas de ferramentas em paralelo e de parâmetros recomendados para decidir se troca de modelo. Quem só quer entender o lançamento lê o que é o modelo, o cache KV e o limite real. As notas vêm todas do cartão do modelo no Hugging Face e do relatório técnico da DeepSeek, e o recorte de cada uma está escrito na seção.

1. Comece por "DeepSeek-V4.1-Flash-1214": ao fim dela você sabe o que foi lançado, quem fez e sob qual licença.
2. Leia "O ganho de tempo: chamadas de ferramentas em paralelo" antes dos benchmarks: sem entender o paralelismo, as notas de agente parecem só mais uma tabela.
3. Percorra as seções de benchmark na ordem em que aparecem e confira, em cada uma, contra qual versão anterior a nota mudou e contra quais concorrentes ela foi publicada.
4. Pare em "O limite real" e em "Cuidados" antes de decidir qualquer coisa: é ali que estão as condições que validade a nota.
5. Feche por "Como usar: licença MIT e ferramentas de prompt", "Parâmetros recomendados de chamada" e "Como rodar o Terminal-Bench 4.1 você mesmo" se quiser baixar ou testar.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## DeepSeek-V4.1-Flash-1214

O DeepSeek-V4.1-Flash-1214 é uma versão atualizada que a DeepSeek descreve como construída sobre o DeepSeek-V4.1-Flash e o DeepSeek-V4.1-Flash-1017, tratando limitações de versões anteriores. Na apresentação da empresa, o resultado geral fica no nível de modelos open-source várias vezes maiores que ele, mas continua atrás dos proprietários líderes — essa frase é da própria página do modelo e é o recorte honesto do lançamento.

Tecnicamente, o DeepSeek-V4.1-Flash é um modelo multimodal Mixture-of-Experts com 552B de parâmetros de backbone e suporte a contextos de até 1 milhão de tokens. Ele processa imagem e texto de forma nativa e gera texto de maneira autorregressiva. Na página do Hugging Face, o repositório aparece como Image-Text-to-Text, com 763B de parâmetros nos arquivos e tipos de tensor BF16 · F32 · F8_E4M3 · I8.

O repositório e os pesos saem sob licença MIT. Isso significa que você pode baixar, hospedar e adaptar sem depender de um serviço da DeepSeek — é a diferença entre consumir uma API e ter o modelo na sua infraestrutura.

- Nome no Hugging Face: deepseek-ai/DeepSeek-V4.1-Flash-1214.
- Parâmetros de backbone: 552B, conforme o relatório técnico.
- Parâmetros somados nos arquivos do repositório: 763B.
- Contexto: até 1M de tokens.
- Entrada: texto e imagem. Saída: texto.
- Licença do repositório e dos pesos: MIT.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## Por que o Terminal-Bench importa

A maioria dos benchmarks de modelo mede conhecimento: uma pergunta, uma resposta certa. O Terminal-Bench mede outra coisa. Aqui o modelo recebe uma tarefa no terminal e executa passo a passo, sem ninguém corrigindo no meio do caminho. É prova de resistência: não se mede quem responde certo, e sim quem termina.

Isso muda o que uma nota significa. Um modelo pode acertar a pergunta teórica e travar na décima etapa de uma tarefa longa. Um modelo pode errar um detalhe de conhecimento e ainda assim fechar o serviço. Por isso o salto em Terminal-Bench pesa mais para quem usa agente do que uma nota de prova de conhecimento.

A base do Terminal-Bench é um benchmark contínuo: em vez de um instantâneo isolado por versão, novas versões são publicadas periodicamente como tags no repositório de origem, e o dataset no Hugging Face espelha esse modelo com uma tag por versão. A versão 4.1.0 tem 66 tarefas e saiu em 2026-11-03, com licença Apache License 2.0, como no repositório de origem.

- O que se mede: conclusão da tarefa, etapa por etapa, no terminal.
- O que não se mede: acerto de uma pergunta isolada.
- Versão usada nas notas do 1214: Terminal-Bench 4.1.
- Tamanho da versão 4.1.0: 66 tarefas, publicadas em 2026-11-03.

Fonte: <https://huggingface.co/datasets/harborframework/terminal-bench>

## Terminal-Bench 4.1

É o número que abre a fila do anúncio. No Terminal-Bench 4.1, o DeepSeek-V4.1-Flash-1214 marcou 61.1, contra 39.2 do DeepSeek-V4.1-Flash-1017 — uma versão nova do mesmo modelo, não um modelo maior. Para quem usa agente em tarefa longa, essa diferença é a que aparece na tela: a mesma consulta que antes travava no meio do caminho agora fecha.

A tabela do cartão do modelo coloca o 1214 entre os de ponta sem ser o maior da sala: fica à frente do Minimax M4 e do próprio 1017, atrás de Kimi K3.1 Pro, Claude Opus 5.5 e GPT 6.2 Sol, que empata praticamente com ele.

Os testes de coding-agent do 1214 são avaliados com o harness do Claude Code. Isso é parte do resultado: o harness é o programa que organiza as chamadas, executa as ferramentas e decide quando a tarefa acabou. Trocar o harness troca o número.

- DeepSeek-V4.1-Flash-1214: 61.1
- DeepSeek-V4.1-Flash-1017 (versão anterior): 39.2
- Kimi K3.1 Pro: 68.2
- Claude Opus 5.5: 66.4
- GPT 6.2 Sol: 61.5
- Minimax M4: 56.6
- Recorte: avaliação feita pela DeepSeek com o harness do Claude Code.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## Terminal-Bench Science 0.1

Aqui está o maior salto da tabela. O Terminal-Bench Science 0.1 mistura problema científico com execução no terminal: não basta raciocinar, é preciso rodar. A nota foi de 11.3 na versão anterior para 46.5 no 1214, mais que o quádruplo. Em tarefa longa e técnica, a versão nova fecha o serviço onde a antiga travava.

Esse padrão é típico de ganho de capacidade de execução, não de memória de fatos. Um modelo que mal passava de 11 pontos em tarefas científicas longas e volta a 46 mudou a forma como encara a tarefa: aguenta mais etapas sem perder o fio.

Na mesma tabela, o 1214 fica à frente do Minimax M4 (42.9) e do Kimi K3.1 Pro (38.1), e atrás de GPT 6.2 Sol (67.1) e Claude Opus 5.5 (63.3). A avaliação também foi feita com o harness do Claude Code.

- DeepSeek-V4.1-Flash-1214: 46.5
- DeepSeek-V4.1-Flash-1017 (versão anterior): 11.3
- GPT 6.2 Sol: 67.1
- Claude Opus 5.5: 63.3
- Minimax M4: 42.9
- Kimi K3.1 Pro: 38.1
- Salto da própria DeepSeek: de 11.3 para 46.5, mais que o quádruplo.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## SWE-sweep

![Notas no SWE-sweep: o 1214 lidera a tabela publicada.](figuras/06-swe-sweep.png)

_Notas no SWE-sweep: o 1214 lidera a tabela publicada._

O SWE-sweep mede correção de código. É o teste em que a versão anterior estava pior: 4.9 pontos, mal passando de 5. No 1214, a nota subiu para 13.1.

Esse é também o benchmark em que o 1214 lidera a tabela publicada. Ele fica à frente de GPT 6.2 Sol (11.6), Claude Opus 5.5 (10.1), Minimax M4 (3.9) e Kimi K3.1 Pro (2.9). Note a escala: são notas baixas em valor absoluto para todo mundo, o que indica tarefas difíceis, não um teste frouxo.

Um salto de 4.9 para 13.1 é proporcionalmente enorme, mas em valor absoluto continua perto do chão. A leitura correta é direcional: a versão nova corrige muito mais código do que a antiga, sem que isso signifique que ela corrige a maior parte dos casos.

- DeepSeek-V4.1-Flash-1214: 13.1
- DeepSeek-V4.1-Flash-1017 (versão anterior): 4.9
- GPT 6.2 Sol: 11.6
- Claude Opus 5.5: 10.1
- Minimax M4: 3.9
- Kimi K3.1 Pro: 2.9

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## OSWorld V2.1

No OSWorld V2.1, o 1214 marcou 83.3 contra 74.9 da versão anterior. Duas notas trazem um asterisco, e o asterisco é a parte mais importante de ler: ele indica que o teste rodou no subconjunto oficial offline de 82 tarefas, sem acesso à internet, justamente para impedir que o modelo buscasse a resposta na rede no meio da prova.

Sem internet, sobra só o que o modelo sabe fazer. Isso torna a nota mais parecida com um teste de capacidade do que com um teste de acesso a ferramentas de busca. Os números dos concorrentes sem asterisco foram citados dos relatórios oficiais de cada modelo, ou seja, podem ter vindo de outra configuração de teste — não é comparação direta.

Na tabela, Claude Opus 5.5 fica à frente com 87.2*, Minimax M4 com 80.0, Kimi K3.1 Pro com 79.6 e GPT 6.2 Sol com 75.5*. O 1214, com 83.3*, fica em meio da fila.

- DeepSeek-V4.1-Flash-1214: 83.3* (subconjunto offline oficial, 82 tarefas, sem internet)
- DeepSeek-V4.1-Flash-1017: 74.9* (mesmo subconjunto offline)
- Claude Opus 5.5: 87.2*
- Minimax M4: 80.0 (sem asterisco, citado do relatório oficial do modelo)
- Kimi K3.1 Pro: 79.6 (sem asterisco, citado do relatório oficial do modelo)
- GPT 6.2 Sol: 75.5*

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## THU-ResearchMath

O THU-ResearchMath é um benchmark privado da Tsinghua University, formado por 65 problemas de matemática de nível de pesquisa. Por ser privado, não é algo que você rode em casa para conferir: a nota é a que está publicada.

A versão anterior marcou 42.7 e o 1214 marcou 65.7. É um salto grande em raciocínio matemático formal, não em execução de tarefa no terminal.

Na mesma tabela, GPT 6.2 Sol fica bem à frente com 86.2, seguido de Claude Opus 5.5 com 81.3. O 1214, com 65.7, passa Kimi K3.1 Pro (53.9) e Minimax M4 (44.3), mas perde com clareza para os dois líderes proprietários.

- DeepSeek-V4.1-Flash-1214: 65.7
- DeepSeek-V4.1-Flash-1017 (versão anterior): 42.7
- GPT 6.2 Sol: 86.2
- Claude Opus 5.5: 81.3
- Kimi K3.1 Pro: 53.9
- Minimax M4: 44.3
- O que é: benchmark privado da Tsinghua University, com 65 problemas de matemática de nível de pesquisa.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## O ganho de tempo: chamadas de ferramentas em paralelo

Além da nota, mudou o relógio. Comparado ao DeepSeek-V4.1-Flash-1017, o 1214 mantém o comprimento total de saída parecido e passa a usar chamadas de ferramentas em paralelo, o que reduz de forma substancial as idas e voltas e o tempo de espera, encurtando bastante o tempo de conclusão da tarefa de ponta a ponta.

Isso importa porque o custo de um agente não é só a nota: é o tempo que ele fica te esperando. Um modelo que faz três consultas em sequência faz três esperas. Um que faz as três juntas faz uma. Com saída do mesmo tamanho, o ganho vem de remover fila.

A DeepSeek reporta melhoria substancial da fronteira desempenho × tempo de relógio em programação (DeepSWE v1.1) e em tarefas de longo horizonte (Terminal-Bench 4.1). É o tipo de ganho que aparece em dois eixos ao mesmo tempo: melhor nota e menos tempo. A empresa não divulgou o número desse ganho de tempo.

Imagine que sua tarefa no terminal exige ler três arquivos antes de responder. Em série, o agente espera cada arquivo voltar antes de pedir o próximo. Em paralelo, ele dispara os três e espera uma vez só. O resultado final é o mesmo; o relógio não é.

- O que mudou em relação ao 1017: chamadas de ferramentas em paralelo.
- O que se mantém: tamanho total de saída parecido.
- O que cai: idas e voltas de ferramenta, tempo de espera e tempo de conclusão de ponta a ponta.
- Onde a DeepSeek reporta melhoria da fronteira desempenho × tempo: DeepSWE v1.1 (coding) e Terminal-Bench 4.1 (longo horizonte).
- O número desse ganho de tempo não foi divulgado.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## Cache KV: 890 bytes por token

![Cache KV global em 890 bytes por token, cerca de um quarto do V4-Flash.](figuras/10-cache-kv-890-bytes-por-token.png)

_Cache KV global em 890 bytes por token, cerca de um quarto do V4-Flash._

O relatório técnico da DeepSeek tem título direto: "Pushing the Limits of KV Cache Compression", ou seja, apertar o limite da compressão do cache KV. Cache KV é a anotação que o modelo guarda do que já leu na conversa, para não precisar reler tudo a cada resposta. É por isso que todo agente lento existe: sem essa anotação, cada ida e volta releria o histórico inteiro.

O ganho do V4.1-Flash é medir essa anotação em bytes. O cache KV global ficou em 890 bytes por token, cerca de um quarto do DeepSeek-V4-Flash. Contra o DeepSeek-V1, a redução chega a 437 vezes. Em termos da própria DeepSeek, são reduções de cerca de 4 vezes em relação ao V4-Flash e de 437 vezes em relação ao V1.

É isso que transforma contexto de 1 milhão de tokens de conversa de conferência em número de produção. Um contexto gigante só é viável se a memória que ele consome por token couber no orçamento.

- Cache KV global por token: 890 bytes.
- Em relação ao DeepSeek-V4-Flash: cerca de 1/4, o que a DeepSeek descreve como redução de aproximadamente 4 vezes.
- Em relação ao DeepSeek-V1: redução de 437 vezes.
- Onde aparece: Figure 1 do relatório técnico, que compara o tamanho do cache KV global por token entre gerações de modelos DeepSeek.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## SWA Bounded Replay

Tem uma segunda camada, e ela trata de outra parte da memória. O SWA Bounded Replay reconstrói os estados de cache KV que faltam repetindo apenas os tokens mais recentes de uma janela, o que evita a necessidade de gravar esse cache persistente em SSD.

O efeito é direto sobre o disco e sobre a latência: a pegada do cache KV persistente cai para cerca de um oitavo do tamanho do DeepSeek-V4-Flash. Traduzindo, a parte que fica fixa na conversa pesa muito menos.

É isso que segura o custo quando o contexto cresce ao longo do dia. Um agente que atende de manhã à noite acumula histórico; se cada token histórico ocupasse memória persistente, o custo subiria junto com a conversa.

- O que faz: reconstrói estados de cache KV que faltam repetindo só os tokens mais recentes de uma janela.
- O que evita: persistir o cache KV em SSD.
- Resultado: cache KV persistente de cerca de 1/8 do tamanho do DeepSeek-V4-Flash.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## 552B de parâmetros, 8B em uso

A rede tem 552B de parâmetros no backbone, mas não acende tudo de uma vez. Na arquitetura descrita no relatório, ela usa Causal Encoder-Decoder (CED): um Transformer de 40 camadas organizado como 20 camadas de encoder causal seguidas de 20 camadas de decoder.

Nesse desenho, o cache KV global do decoder é projetado a partir dos estados finais do encoder, em vez de ser derivado dos estados ocultos de cada camada do decoder. É essa escolha que permite ativar apenas 8B de parâmetros por token durante o prefill (a leitura do prompt) e 16B durante o decode (a geração). A DeepSeek aponta isso como ganho direto de eficiência de custo para cargas de agente com muita entrada.

É a lógica da mistura de especialistas: muitas partes guardadas, poucas trabalhando em cada palavra. Por isso o modelo é grande no papel e leve de executar — e por isso o número de parâmetros totais, sozinho, não diz quanto processamento ele gasta.

- Backbone: 552B de parâmetros.
- Arquitetura: Causal Encoder-Decoder (CED), Transformer de 40 camadas.
- Divisão: 20 camadas de encoder causal e 20 camadas de decoder.
- Parâmetros ativados por token: 8B no prefill e 16B no decode.
- Mixture-of-Experts por camada: 1 expert compartilhado e 384 experts roteados, com 6 ativados por token.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Engram: memória condicional de 196B

Junta a isso uma memória condicional chamada Engram, com 196B de parâmetros, acessada de forma esparsa por busca baseada em token. O modelo guarda muito conhecimento separado e puxa só o que a tarefa pede, em vez de carregar tudo de uma vez.

A diferença em relação aos experts da rede principal é a função: os experts roteados trabalha na passagem de cada token; a memória condicional é consultada quando a tarefa pede um conhecimento específico. É biblioteca em vez de carteira no bolso.

Por isso o repositório soma 763B de parâmetros nos arquivos, contra 552B do backbone: há memória além da rede principal, e ela só acende quando é preciso.

- Engram: memória condicional com 196B de parâmetros.
- Acesso: esparsa, por busca baseada em token.
- Estrutura de experts por camada MoE: 1 compartilhado e 384 roteados, 6 ativados por token.
- Soma no repositório: 763B de parâmetros nos arquivos, contra 552B do backbone.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Como foi treinado

O DeepSeek-V4.1-Flash foi treinado do zero sobre um corpus multimodal de 45 trilhões de tokens. A atenção esparsa foi treinada em sequências de 64K de comprimento, e o contexto foi estendido até 1 milhão de tokens com mais 34 trilhões de tokens nessa etapa de alongamento.

No pós-treino, a receita segue o paradigma padrão SFT → RL → destilação on-policy (OPD), sem mudanças algorítmicas. O relatório diz que todas as mudanças substantivas estão no pipeline de dados: síntese automatizada em grande escala de tarefas e ambientes de agente, com escalonamento progressivo de dados, tarefas e rollouts.

Esse é o ponto que mais explica o salto em agente: a melhora não veio de um algoritmo novo de treinamento, e sim de mais e melhores tarefas de agente para treinar. O modelo também oferece um esforço de raciocínio controlável de forma contínua, inteiro de 1 a 100, que troca custo de inferência por precisão.

- Pré-treino: 45 trilhões de tokens de corpus multimodal, do zero.
- Atenção esparsa treinada em sequência de 64K.
- Extensão de contexto até 1M de tokens com mais 34 trilhões de tokens.
- Pós-treino: SFT → RL → on-policy distillation (OPD), sem modificações algorítmicas.
- Onde estão as mudanças: na síntese automática de tarefas e ambientes de agente.
- Esforço de raciocínio: inteiro contínuo de 1 a 100.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Onde ele fica à frente dos proprietários

Os números abaixo são do DeepSeek-V4.1-Flash no relatório técnico, comparando com modelos de fronteira em esforço máximo de raciocínio. Não são números do 1214. O recorte importa: todas as avaliações de agente usam Max reasoning effort, com N=8 amostras por tarefa no DeepSWE v1.1 e N=3 no Terminal-Bench 2.1, contêineres Linux, temperature=1.0, top_p=0.95, limite de contexto de 1M de tokens e max_steps=500 por agente.

Ou seja: são avaliações feitas pela própria DeepSeek, com configuração própria e scaffolds específicos. Elas mostram onde o modelo empata ou passa os donos — não que ele ganhe em tudo.

Terminal-Bench 2.1 e DeepSWE v1.1 são os destaques: em ambos, o V4.1-Flash fica acima de Opus-5.0 e GPT-5.6 Sol na tabela publicada.

- Terminal-Bench 2.1 (Pass@1): DS-V4.1-Flash 90.6, contra Opus-5.0 89.1, GPT-5.6 Sol 88.8, K3 88.3, GLM-5.3 88.2, DS-V4-Pro 87.9 e DS-V4-Flash 82.7.
- DeepSWE v1.1 (Resolved): DS-V4.1-Flash 74.2, contra Opus-5.0 74.0, GPT-5.6 Sol 73.0, K3 67.5, GLM-5.3 66.9, DS-V4-Pro 62.7 e DS-V4-Flash 54.4.
- CyberGym (Pass@1): DS-V4.1-Flash 88.1, contra GPT-5.6 Sol 84.5, GLM-5.3 84.5, K3 80.0, DS-V4-Pro 83.3 e DS-V4-Flash 76.7.
- HLE w/ tools (Pass@1): DS-V4.1-Flash 63.9, contra Opus-5.0 63.6, GLM-5.3 62.5, DS-V4-Pro 60.0, K3 59.8 e DS-V4-Flash 51.5.
- AutomationBench (Pass@1): DS-V4.1-Flash 54.8, contra Opus-5.0 50.3, GLM-5.3 48.8, K3 46.7 e GPT-5.6 Sol 45.8.
- Agent's Last Exam (Pass@1): DS-V4.1-Flash 31.8, contra Opus-5.0 28.6, GLM-5.3 28.5, K3 27.6 e GPT-5.6 Sol 26.7.
- Codeforces (Rating): DS-V4.1-Flash 3471, contra DS-V4-Pro 3348 e DS-V4-Flash 3289; os demais modelos aparecem sem valor nessa linha.
- MathArena Apex (Pass@1): DS-V4.1-Flash 65.6, empatando com K3 65.6, à frente de DS-V4-Pro 65.3 e DS-V4-Flash 58.6; os demais aparecem sem valor nessa linha.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## O limite real

Agora o contrapeso, e a DeepSeek escreve isso na própria página: o 1214 empata com modelos abertos várias vezes maiores, mas continua atrás dos proprietários líderes. Nota grande não é ganho em tudo, e a própria empresa publica onde fica a fronteira.

Na avaliação de modelos base, o framework é interno e pontuações a menos de 0,3 uma da outra são consideradas equivalentes. Isso tem duas consequências: pequenas diferenças entre colunas não significam superioridade, e qualquer comparação que você faça com esses números precisa respeitar essa régua.

Há regressões declaradas. No MGSM, o DeepSeek-V4.1-Flash-Base marca 80.2, abaixo dos 85.7 do DeepSeek-V4-Flash-Base e dos 84.4 do DeepSeek-V4-Pro-Base — o pior resultado da tabela base nesse teste. No HLE, o V4.1-Flash marca 36.8 (39.1 no subconjunto só de texto), abaixo de Opus-5.0 (56.3), GPT-5.6 Sol (44.5), K3 (43.5) e GLM-5.3 (42.0†). No GPQA Diamond, marca 90.9 contra 93.4 do Opus-5.0 e 94.1 do GPT-5.6 Sol.

Nos benchmarks de terminal mais antigos também: Terminal-Bench 3.0 fica em 30.0 contra 43.3 do Opus-5.0 e 34.4 do GPT-5.6 Sol; Terminal-Bench 4.0 fica em 31.2 contra 51.8 e 39.9. E no ZeroBench-main w/ tools (Pass@5), 49.0 fica abaixo de GPT-5.6 Sol (53.0) e Opus-5.0 (52.0).

Por fim, o resultado de agente depende do scaffold. Os testes usam harnesses e scaffolds específicos — Claude Code, Codex, OpenCode, Pi, mini-SWE e as variações DSH Minimal, DSH Standard e DSH PTC — e a nota muda conforme quem roda a tarefa. Um número de agente nunca é só do modelo.

- Frase da própria DeepSeek: desempenho no nível de modelos open-source várias vezes maiores, ainda atrás dos proprietários líderes.
- Régua de equivalência: no framework interno, pontuações a menos de 0,3 uma da outra contam como equivalentes.
- MGSM (base): 80.2, contra 85.7 do V4-Flash-Base e 84.4 do V4-Pro-Base.
- HLE: 36.8 (39.1†), contra Opus-5.0 56.3, GPT-5.6 Sol 44.5, K3 43.5 e GLM-5.3 42.0†.
- Terminal-Bench 3.0: 30.0, contra Opus-5.0 43.3 e GPT-5.6 Sol 34.4.
- Terminal-Bench 4.0: 31.2, contra Opus-5.0 51.8 e GPT-5.6 Sol 39.9.
- ZeroBench-main w/ tools (Pass@5): 49.0, contra GPT-5.6 Sol 53.0 e Opus-5.0 52.0.
- Scaffolds usados nos testes de agente: Claude Code, Codex, OpenCode, Pi, mini-SWE, DSH Minimal, DSH Standard e DSH PTC.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Como usar: licença MIT e ferramentas de prompt

Os pesos e o repositório saem em licença MIT, o que permite baixar, hospedar e adaptar. Para rodar sozinho, a página indica a pasta de inferência, com instruções de conversão de pesos e execução local.

A parte que mais quebra quem integra é a montagem do prompt. A pasta encoding traz uma implementação de referência autocontida em Python, com casos de teste para conversas multi-turno, chamadas de ferramentas, modo de pensamento, esforço numérico de raciocínio, mensagens de sistema no meio da conversa e conteúdo de imagem intercalado. O release do 1214 também inclui um chat template em formato Jinja, mas só como referência: em caso de divergência, vale a implementação de encoding.

Para produção, a DeepSeek lançou o deepseek-recipe, um conjunto de bibliotecas em Rust com bindings Python que entrega o mesmo formato de prompt como um toolkit mantido e consciente de protocolo. Ele converte requisições das APIs Messages, Chat Completions e Responses para o formato Conversation, codifica em prompts ou IDs de token do DeepSeek V4 e V4.1, e faz o caminho de volta: interpreta a saída do modelo em respostas completas ou em streaming, cobrindo pensamento, chamadas de ferramentas, imagens e configurações de geração. Inferência do modelo, execução de ferramentas e transporte HTTP ficam com quem chama.

- Licença: o repositório e os pesos do modelo sob MIT License.
- Inferência local: a pasta de inferência traz instruções de conversão de pesos e de execução local.
- Implementação de referência: a pasta encoding contém encoding.py, autocontida, com casos de teste.
- Template Jinja: chat_template.jinja existe no release do 1214, mas só como referência; em divergência, encoding prevalece.
- deepseek-recipe: bibliotecas Rust com bindings Python, com o mesmo formato de prompt, para Messages, Chat Completions e Responses API.
- O que o deepseek-recipe não faz: inferência do modelo, execução de ferramentas e transporte HTTP.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## Parâmetros recomendados de chamada

A DeepSeek publica os parâmetros de amostragem recomendados para o 1214, e eles ficam fora do lugar onde a intuição costuma colocar. As duas alavancas de amostragem vão em 1.0 e 1.0, o contexto é de 1M de tokens e a saída recomendada começa em 256K. Temperature 1.0 soa alto para quem está acostumado a reduzir aleatoriedade, mas é o valor que a própria empresa usa nas avaliações.

O esforço de raciocínio é um inteiro contínuo de 1 a 100: mais número, mais pensamento, trocando custo de inferência por precisão. Nas avaliações instruct do relatório, todos os resultados usam o esforço máximo, reasoning_effort=100, com temperature=1.0 e top_p=0.95. No release do 1214, a recomendação publicada é top_p 1.0.

A imagem entra como bloco separado de conteúdo, nunca colada dentro do texto. O próprio template do modelo levanta exceção quando um bloco de texto contém o marcador de imagem, com a instrução de que imagens devem ser blocos de conteúdo separados. Quem monta a requisição manualmente e mistura os dois recebe erro em vez de resposta.

- temperature: 1.0
- top_p: 1.0 no release do 1214; 0.95 ou 1.0 no relatório do DeepSeek-V4.1-Flash
- context_window: 1M tokens
- max_tokens: ≥ 256K
- Esforço de raciocínio: inteiro de 1 a 100, nas avaliações instruct usado em 100
- Imagem: sempre como bloco de conteúdo separado, nunca dentro do texto

```
temperature 1.0
top_p 1.0
context_window 1M tokens
max_tokens ≥ 256K
```

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## Onde roda: provedores, finetunes e quantizações

Dá para testar sem montar servidor. Na página do 1214 no Hugging Face há provedores de inferência no ar, e a árvore do modelo traz versões derivadas prontas: 9 finetunes e 31 quantizações, além de uma coleção com 12 itens. Isso significa que dá para começar pela versão mais leve e barata de hospedar antes de partir para os pesos completos.

O repositório do 1214 soma 763B de parâmetros nos arquivos, com tipos de tensor BF16 · F32 · F8_E4M3 · I8, em formato Safetensors e biblioteca transformers. Os tipos mistos indicam que parte dos pesos está em precisão reduzida, o que é o que torna um modelo desse tamanho hospedável.

A página do DeepSeek-V4.1-Flash, base desse release, tem uma árvore ainda maior: 10 provedores de inferência e, na árvore do modelo, 3 adapters, 35 finetunes e 148 quantizações. Se o 1214 não couber no seu hardware, a base tem mais variações para escolher.

- Repositório do 1214: 763B de parâmetros nos arquivos.
- Tipos de tensor: BF16 · F32 · F8_E4M3 · I8.
- Formato e biblioteca: Safetensors, transformers, tarefa Image-Text-to-Text.
- Árvore do 1214: 9 finetunes, 31 quantizações, coleção com 12 itens.
- Provedores de inferência no ar na página do 1214: 1.
- Na página do DeepSeek-V4.1-Flash: 10 provedores de inferência, 3 adapters, 35 finetunes e 148 quantizações.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## Como rodar o Terminal-Bench 4.1 você mesmo

A base de tarefas do Terminal-Bench está espelhada no Hugging Face como um único repositório com uma tag por versão, em vez de um repositório separado por release. A tag v4.1.0 é a versão usada nas notas do 1214, tem 66 tarefas e é um espelho de harbor-framework/terminal-bench nesse tag. O conteúdo traz registry.json e uma pasta por tarefa, com task.toml, instruction.md, environment/, tests/ e geralmente solution/, copiada do repositório de origem.

Os comandos abaixo são os que a própria base publica. Duas regras do Harbor valem: passe sempre a URL completa, porque um org/name sem URL no --repo cai no GitHub por padrão; e como o registry.json contém um dataset só, --dataset / -d pode ser omitido.

Se a sua versão do Harbor não resolver @ref em uma URL completa, baixe aquela revisão diretamente e aponte o --repo para a pasta local.

1. Rode a versão pinada do dataset com o Harbor: o resultado esperado é a execução do benchmark terminal-bench na versão 4.1.0.
2. Passe a URL completa do repositório no --repo, com o @ e a tag da versão: isso evita que o Harbor caia no GitHub e garante a versão correta.
3. Se o @ref não resolver na sua versão do Harbor, use hf download para baixar a revisão v4.1.0 para uma pasta local e aponte --repo para essa pasta: o resultado esperado é o mesmo benchmark rodando a partir do diretório local.
4. Para só listar o dataset sem executar nada, use harbor datasets list com a URL completa: o resultado esperado é a listagem do dataset terminal-bench da versão 4.1.0.
5. Confira o conteúdo antes de confiar: tasks/<task-name>/ deve trazer task.toml, instruction.md, environment/, tests/ e geralmente solution/.

```
harbor run -d terminal-bench/terminal-bench@4.1.0
harbor run --repo https://huggingface.co/datasets/harborframework/terminal-bench@v4.1.0 \
-a <agent> -m <model>
hf download harborframework/terminal-bench --repo-type dataset --revision v4.1.0 --local-dir ./terminal-bench-4.1.0
harbor run --repo ./terminal-bench-4.1.0 -a <agent> -m <model>
harbor datasets list --repo https://huggingface.co/datasets/harborframework/terminal-bench@v4.1.0
```

Fonte: <https://huggingface.co/datasets/harborframework/terminal-bench>

## Cuidados

Os números deste anúncio são, quase todos, da própria DeepSeek. Isso não os invalida, mas muda o que você pode concluir deles: eles mostram a direção do ganho e a posição na tabela publicada, não uma medição independente sob a sua carga de trabalho.

- Os resultados de coding-agent do 1214 foram avaliados com o harness do Claude Code; trocar o harness troca o número.
- No OSWorld V2.1, só as notas com asterisco usam o subconjunto offline de 82 tarefas; as sem asterisco foram citadas dos relatórios oficiais de cada modelo, então não é comparação direta.
- O THU-ResearchMath é um benchmark privado da Tsinghua, com 65 problemas: você não reproduz o teste em casa.
- Na avaliação interna de modelos base, diferença abaixo de 0,3 já é considerada equivalência; não leia 0,2 de diferença como vitória.
- Os ganhos de tempo com chamadas em paralelo são descritos como substanciais, mas a DeepSeek não divulgou o número.
- As avaliações de agentes do relatório usam Max reasoning effort, N=8 amostras por tarefa no DeepSWE v1.1 e N=3 no Terminal-Bench 2.1, contêineres Linux, temperature=1.0, top_p=0.95, contexto de 1M e max_steps=500.
- Os números de "onde ele fica à frente" são do DeepSeek-V4.1-Flash no relatório técnico, não do 1214: não transfira a nota de um para o outro.
- Os números do Terminal-Bench 4.1 vêm do cartão do modelo; a base oficial também publica seu próprio leaderboard, e os valores de concorrentes podem não coincidir entre as duas publicações.
- O chat template em Jinja do release do 1214 é só referência; em caso de divergência, vale encoding.py.
- O deepseek-recipe cuida do formato de prompt; inferência, execução de ferramentas e transporte HTTP continuam com quem integra.
- Imagem nunca vai dentro do bloco de texto: o template do modelo levanta exceção se o marcador de imagem aparecer em texto.
- Antes de hospedar sozinho, confira o tamanho: o repositório soma 763B de parâmetros nos arquivos, com tensores BF16 · F32 · F8_E4M3 · I8. Comece pelas quantizações da árvore do modelo.
- A base do Terminal-Bench traz um aviso de canary e pede que o dataset seja excluído de corpora de treino.
- Revisão humana continua necessária em qualquer decisão de produção: os testes medem execução em benchmark, não o seu caso de uso.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>

## Glossário

- Token: a unidade mínima que o modelo lê e escreve; o contexto e o cache KV são medidos em tokens.
- Contexto: a quantidade de conteúdo que o modelo enxerga de uma vez numa chamada, medida em tokens.
- Cache KV: a anotação que o modelo guarda do que já leu na conversa, para não reler tudo a cada resposta.
- Cache KV persistente: a parte da memória que fica gravada entre etapas da conversa, medida em pegada de disco.
- SWA: atenção de janela deslizante; o SWA Bounded Replay reconstrói os estados que faltam repetindo só os tokens mais recentes da janela.
- CSA2: Compressed Sparse Attention 2, o esquema de atenção que dá a cada camada um dos três modos estáticos Full, Reindex ou Reuse para compartilhar cache e índices.
- Hierarchical Sparse Indexer: componente do decoder que restringe as camadas de indexação posteriores a um pool de candidatos, limitando o custo de indexar independentemente do tamanho do contexto.
- FP4 em cache KV: armazenamento do cache principal em precisão FP4 (formato E2M1, com uma escala E4M3 a cada 16 canais).
- Parâmetros: os pesos internos da rede; quanto mais, mais conhecimento guardado — e mais memória.
- Backbone: a rede principal do modelo, aqui com 552B de parâmetros.
- Mixture-of-Experts (MoE): arquitetura em que a rede é dividida em especialistas e só alguns acendem por token.
- Expert compartilhado e expert roteado: o expert que sempre participa e o que é escolhido por token; no V4.1-Flash são 1 compartilhado e 384 roteados por camada, com 6 ativados por token.
- Engram: memória condicional de 196B de parâmetros, consultada de forma esparsa por busca baseada em token.
- Prefill: a etapa em que o modelo lê o prompt; aqui ativa 8B de parâmetros por token.
- Decode: a etapa em que o modelo gera a resposta; aqui ativa 16B de parâmetros por token.
- CED: Causal Encoder-Decoder, arquitetura de 40 camadas com 20 de encoder causal e 20 de decoder.
- DSpark: decodificação especulativa com geração de rascunho semi autorregressiva e verificação agendada por confiança.
- Benchmark: teste padronizado que dá uma nota comparável entre modelos.
- Harness ou scaffold: o programa que roda as tarefas, faz as chamadas de ferramenta e decide quando o modelo acabou.
- Chamada de ferramenta em paralelo: disparar várias consultas ao mesmo tempo em vez de uma por vez, cortando esperas.
- Fronteira desempenho × tempo de relógio: a curva que relaciona a nota alcançada com o tempo gasto; melhorar nela significa mais nota com menos espera.
- Esforço de raciocínio: parâmetro inteiro de 1 a 100 que aumenta o pensamento do modelo e troca custo de inferência por precisão.
- Temperature e top_p: alavancas de amostragem que controlam a aleatoriedade da saída; no 1214 as duas são recomendadas em 1.0.
- max_tokens: o limite de tokens que a resposta pode ter; a recomendação é de 256K ou mais.
- Finetune: versão do modelo treinada para uma tarefa ou domínio específico.
- Quantização: versão com pesos em precisão reduzida, mais leve e mais barata de hospedar.
- Licença MIT: licença permissiva que permite usar, modificar e distribuir o código e os pesos.
- Safetensors: o formato dos arquivos de pesos do modelo.
- Harbor: a ferramenta de linha de comando usada para rodar as tarefas do Terminal-Bench.

## Para onde ir depois

Se você monta agente que chama ferramenta, o próximo passo é um teste de uma tarde, e ele cabe numa tarde: pegue uma tarefa longa que você já resolve no terminal e rode nas duas versões do modelo.

O que medir não é só a nota. Dispare as consultas em paralelo e compare o tempo de ponta a ponta, porque é ali que o ganho do 1214 se aparece no seu trabalho. Com pesos em licença MIT e quantizações prontas, dá para subir de tamanho aos poucos: comece pela variação mais leve da árvore do modelo e só depois vá para os pesos completos.

A economia de memória é o que transforma contexto de 1 milhão de tokens em custo de produção. Vale conferir os dois números que sustentam isso no seu caso: 890 bytes por token de cache KV global e cerca de um oitavo de pegada no cache persistente com o SWA Bounded Replay.

- Baixar ou testar os pesos: o repositório e os pesos do 1214 estão em licença MIT em huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214.
- Testar sem servidor: usar um dos provedores de inferência no ar listados na página do modelo.
- Rodar local: seguir as instruções da pasta de inferência para conversão de pesos e execução local.
- Integrar em produção: usar o deepseek-recipe, que padroniza o prompt para Messages, Chat Completions e Responses API, deixando inferência, execução de ferramentas e transporte HTTP com você.
- Reproduzir um benchmark: na pasta de avaliação do relatório há instruções passo a passo para reproduzir o DeepSWE v1.1, cobrindo o agente dsh-minimal e o mini-swe-agent oficial, com o patch de integração com Pier incluído.
- Rodar o Terminal-Bench 4.1: usar os comandos harbor da seção anterior, com a URL completa e a tag v4.1.0.
- Citar o trabalho: a BibTeX indicada nas duas páginas é deepseekai2026deepseekv41flash, com título DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression, autor DeepSeek-AI, ano 2026.
- Em caso de dúvida sobre o modelo, o contato publicado é service@deepseek.com.
- Praticar: refaça a mesma tarefa longa nas duas versões e anote tempo de ponta a ponta, não só a nota.

Fonte: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>

## Além do vídeo

- Tabela de conhecimento do mundo nos modelos base: AGIEval 83.4, MMLU-Pro 74.1, C-Eval 92.1, MultiLoKo 45.5, SimpleQA-Verified 42.3 e SuperGPQA 53.1 para o DeepSeek-V4.1-Flash-Base.
- Tabela de código e matemática nos modelos base: BigCodeBench 60.6, HumanEval 79.4, GSM8K 93.0, MATH 61.1 e MGSM 80.2.
- Long context e multimodal nos modelos base: LongBench-V2 45.2, MMMU-Pro 56.5, CVBench 77.9, DocVQA 95.6 e RefCOCO-avg 86.0.
- Tabela completa de scaffolds: DeepSWE v1.1 e Terminal-Bench 2.1 por harness (Claude Code, Codex, OpenCode, Pi, mini-SWE, DSH Minimal, DSH Standard, DSH PTC), com N=8 e N=3 amostras por tarefa.
- Detalhes do CSA2: os três modos estáticos Full, Reindex e Reuse, o compartilhamento de cache principal e de K do indexador e a reutilização de índices Top-K.
- Detalhes do FP4 no cache KV: formato E2M1 com uma escala E4M3 por 16 canais.
- DSpark, a decodificação especulativa com geração de rascunho semi autorregressiva e verificação agendada por confiança.
- Single-Pass mHC, a revisão da mistura do fluxo residual com kernel Mega-mHC eficiente.
- Encoder de visão DeepSeek-ViT, treinado do zero com 2D-RoPE e downsampling por pixel-unshuffle 3×3, e o projector MLP de duas camadas que converte imagens em embeddings visuais.
- Detalhe do escalonamento do pipeline de dados no pós-treino: crescimento progressivo de dados, tarefas e rollouts.
- Benchmarks de conhecimento e raciocínio em esforço máximo: GPQA Diamond 90.9, HLE 36.8 (39.1†) e MathArena Apex 65.6, com os concorrentes de cada linha.
- Histórico de versões do Terminal-Bench: v3.0.0 com 74 tarefas em 2026-07-23 e v4.0.0 com 66 tarefas em 2026-08-26.
