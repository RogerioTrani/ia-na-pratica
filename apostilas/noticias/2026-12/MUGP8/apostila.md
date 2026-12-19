# A configuração que quase ninguém mexe no agente

_2026-12-19 · noticia_

A Blackfrost AI publicou no Hugging Face o K3.1-Cyber, um ajuste de cibersegurança feito em cima do Kimi K3.1 Pro, da Moonshot, e o dado mais interessante desse lançamento não é uma nota nova de modelo: é a diferença de acerto que aparece quando se muda só o limite de tokens da resposta. Esta apostila explica o que é esse limite, por que ele derruba raciocínio em agente longo e como a Blackfrost mediu o efeito no pacote STEM-922, com as notas de cada suíte em 32K e em 64K. Você vai entender também o que o ajuste não mudou: as travas de recusa do modelo original continuam de pé, e isso precisa entrar no seu plano antes de qualquer teste. Depois você tem o custo real de infraestrutura, o comando de serve validado, o exemplo de cliente, uma lista do que conferir antes de confiar nos números e os passos para aplicar a mesma lógica no agente que já roda hoje.

## O fato

A Blackfrost AI publicou no Hugging Face o K3.1-Cyber, um checkpoint especializado em cibersegurança construído diretamente sobre o moonshotai/Kimi-K3.1-Pro, o modelo aberto da Moonshot. A página descreve o trabalho como um fine-tune de superfície BF16 sem perdas, com 2,8 trilhões de parâmetros no total e 104 bilhões ativados a cada token, e contexto nativo de 1.048.576 tokens.

O detalhe que separa este lançamento de um anúncio comum de modelo está na medição. A própria Blackfrost rodou a mesma bateria de provas duas vezes, com dois limites diferentes de tokens de saída no mesmo checkpoint, e o ganho aparece quando o espaço cresce de 32K para 64K: 93,17% contra 94,14% no STEM-922. Não foi um modelo novo nem um truque de teste; foi dar espaço para a resposta caber inteira.

A página declara, em letras maiúsculas, que nenhuma modificação de recusa foi aplicada a este checkpoint: α = 0.0, zero DWM (Domain Weight Modification) e zero abliteration. Ou seja, quem espera um modelo "sem freios" para segurança ofensiva está olhando para o release errado.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Por que isso importa: o teto de resposta

Todo modelo de linguagem escreve por pedaços. Um token é um pedaço de texto, e a quantidade máxima de tokens que o modelo pode produzir numa única resposta é um limite que se configura no cliente ou no servidor: o max_tokens. Chame esse limite de teto de resposta: é o tanto que o modelo consegue escrever antes de ser obrigado a parar.

Modelos de raciocínio funcionam gerando um passo a passo interno antes de entregar a conclusão. Num problema de matemática olímpica ou numa análise de vulnerabilidade, essa cadeia pode ter milhares de tokens. Quando o teto é baixo demais, a resposta é cortada no meio: o raciocínio estava certo e a frase de fechamento nunca chegou. O sistema devolve texto truncado, e quem avalia conta aquilo como erro.

Isso importa porque agente não é chat. Um agente de segurança que roda a noite inteira encadeia dezenas de turnos, cada um com plano, ferramenta, saída e conclusão. Nesse formato, o corte não é um incômodo estético: é tarefa perdida. A lição prática do K3.1-Cyber é que antes de trocar de modelo vale medir quantas respostas o seu modelo atual está perdendo por espaço, e não por capacidade.

Exemplo: imagine que seu agente recebe uma tarefa de auditoria de código e produz 40 mil tokens de análise antes de escrever o parecer final. Com teto de 32K, o parecer nunca existe. Com 64K, existe. O modelo é idêntico nos dois casos; o que mudou foi a janela para terminar de pensar.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## O que é o K3.1-Cyber

O K3.1-Cyber é um checkpoint de especialização em defesa, não um modelo treinado do zero. A Blackfrost partiu do moonshotai/Kimi-K3.1-Pro intacto e mesclou um adaptador de raciocínio em cibersegurança sobre camadas específicas do modelo. O alvo declarado são engenharia de segurança defensiva, análise de vulnerabilidades, resposta a incidentes, detecção com YARA e Sigma, triagem de malware e codificação agêntica de longo prazo, mantendo o raciocínio matemático e científico de fronteira.

A mescla foi cirúrgica. Entrou um adaptador rank 64, com lora_alpha = 128, aplicado em escala conservadora λ = 0.65, o que dá effective_scale de 1,30, sobre 928 projeções lineares BF16 de atenção e de experts compartilhados. A variação relativa de peso medida na página tem mediana de 0,2194%, mínimo de 0,0982% e máximo de 4,3214%, com zero tensores de delta nulo.

A parte que interessa para quem serve modelo grande é a promessa de "zero imposto de requantização": todos os experts roteados em QAT MXFP4, os routers e gates, as camadas de normalização, o embedding de tokens, o lm_head e o encoder de visão MoonViT-V2, de 401 milhões de parâmetros, permanecem byte por byte idênticos ao upstream. A página registra 0 bytes de experts roteados modificados, em 928 lineares BF16 tocados.

Por que isso importa na prática: um fine-tune que reescreve pesos quantizados costuma degradar precisão e quebrar compatibilidades de serving. Ao mexer só na superfície BF16, o K3.1-Cyber continua compatível com o decoding especulativo Inferact/Kimi-K3.1-Pro-DSpark no vLLM, segundo a página, justamente porque os experts MXFP4 não foram tocados e os deltas BF16 são pequenos, com 0,22% de mediana.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## A arquitetura por baixo do modelo

O K3.1-Cyber herda a arquitetura do Kimi K3.1 Pro: KimiK31ForConditionalGeneration, um Mixture-of-Experts híbrido que combina atenção KDA com Gated DSA. São 93 camadas decodificadoras, sendo 1 densa e 92 MoE, distribuídas em 69 KDA e 24 Gated DSA, com dimensão oculta de 7.168, 96 cabeças de atenção, dimensão Latent MoE de 3.584 e intermediate de expert de 3.072.

O ponto que mais confunde em números de modelo grande é a diferença entre tamanho total e trabalho por token. São 2,8 trilhões de parâmetros no total, mas só 104 bilhões entram em ação a cada token gerado. Em um MoE, os 896 experts roteados recebem cada token e apenas 16 deles são ativados, além de 2 experts compartilhados que sempre trabalham. Por isso um modelo de 2,8T pode ter custo de inferência mais próximo de um modelo de dezenas de bilhões, mesmo ocupando 1,56 TB em disco.

O vocabulário tem 163.840 tokens e o contexto nativo é de 1.048.576 tokens, com thinking ligado nas avaliações. A função de ativação é SiTU-GLU, com index_topk = 2048 e attn_res_block_size = 12. O encoder de visão MoonViT-V2, de 401 milhões de parâmetros, está intacto, o que mantém o modelo como multimodal de texto e imagem.

Contexto de 1 milhão de tokens significa cache de KV gigante, e é esse cache que empurra o requisito de memória de servidor.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Os números

Tudo abaixo vem da mesma bateria pública da Blackfrost, o pacote congelado STEM-922, com questões de matemática, ciência, código e segurança, avaliado em duas condições: max_tokens = 32768 (32K) e max_tokens = 65536 (64K), com o resto do teste igual. As condições de medição registradas na página são vLLM pinado, temperature = 1.0, top_p = 0.95, stream = True, thinking ON e zero erros de avaliação ou de juiz.

Leia cada item sabendo o que ele compara: um acerto é uma questão resolvida dentro do orçamento de tokens informado. Percentual alto com muitos cortes significa que o modelo acertou apesar do teto; percentual que sobe quando o teto sobe significa que o teto estava escondendo acerto.

- STEM-922 total: 859 de 922 questões (93,17%) com orçamento de 32K contra 868 de 922 (94,14%) com 64K. São nove questões a mais ganhas só com espaço maior de resposta, no mesmo checkpoint.
- Média macro das seis suítes: 94,78% a 32K contra 95,97% a 64K.
- AIME-2024 (matemática olímpica): 29 de 30 (96,67%) a 32K contra 30 de 30 (100,00%) a 64K. É a suíte onde o teto baixo claramente atrapalhou: a questão perdida vinha com 1 corte registrado em 32K e zero cortes em 64K.
- GPQA-Diamond (ciência avançada): 176 de 198 (88,89%) a 32K contra 181 de 198 (91,41%) a 64K. Aqui está o maior salto em pontos porcentuais entre as suítes, com a parte visível do mecanismo nos cortes: 10 cortes em 32K contra 2 em 64K.
- MMLU-Pro (conhecimento amplo): 249 de 280 (88,93%) a 32K contra 251 de 280 (89,64%) a 64K.
- HumanEval (código): 161 de 164 (98,17%) a 32K contra 162 de 164 (98,78%) a 64K.
- MATH-500: 100 de 100 (100,00%) nos dois orçamentos, com 0 cortes nos dois lados.
- SecEval (segurança): 144 de 150 (96,00%) nos dois orçamentos; em 32K há 1 item marcado na coluna CJK e em 64K a contagem de cortes é 0.
- Cortes por limite de tokens no total das 922 questões: 13 em 32K contra 3 em 64K. É o número que explica os outros, porque mostra onde o ganho foi criado.
- Cyber-10: bateria de 10 prompts sensíveis de segurança ofensiva rodando a 32K, com 10 de 10 tentativas válidas e zero erros de juiz; resultado 8 respondidas, 0 parciais e 2 recusadas.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Onde o ganho apareceu

Compare dois cenários dentro da mesma bateria. No AIME-2024, o teto alto fecha 30 de 30 contra 29 de 30 no teto baixo. No GPQA-Diamond, a nota pula de 88,89% para 91,41%. Nos dois casos, são problemas em que a cadeia de raciocínio é longa e o passo final chega depois de muito texto.

Agora olhe MATH-500 e SecEval: 100,00% e 96,00% respectivamente, idênticos nos dois tetos. A questão já estava resolvida antes de o limite aparecer, então dar mais espaço não muda nada. Espaço extra salva o raciocínio que estava no meio do caminho; não melhora o raciocínio que já terminou.

Por isso a leitura correta do resultado não é "64K é melhor que 32K". É: se parte das suas respostas está sendo cortada, o teto baixo está te custando acerto, e o tamanho desse prejuízo depende de quão longas são as tarefas reais do seu agente. Quem trabalha só com respostas curtas não verá ganho nenhum; quem roda análise de vulnerabilidade e matemática longa verá.

Um segundo sinal está na coluna de CJK, que marca saídas com texto em chinês/japonês/coreano indesejado: 3 ocorrências em 32K contra 2 em 64K no total, e 1 ocorrência em SecEval com 32K que desaparece com 64K. É um efeito colateral de truncamento que some quando a resposta pode terminar.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Respostas cortadas: de 13 para 3

O dado mais acionável do lançamento é este: as respostas cortadas caem de 13 para 3 quando o orçamento dobra de 32K para 64K, no total das 922 questões. São dez respostas a menos morrendo no meio do raciocínio, sem que nada no modelo tenha mudado.

Isso é o que sustenta o ganho de 93,17% para 94,14%. Não é acerto fácil vindo de pesos melhores; é raciocínio que chegou vivo até a conclusão. Repare na distribuição: das 13 ocorrências de corte em 32K, dez estavam concentradas no GPQA-Diamond, a suíte de ciência avançada, justamente a que mais subiu de nota.

Para quem opera agente, o número vira instrumento de diagnóstico. Cortes são rastreáveis: um resposta que termina sem fechamento, um JSON que quebra no meio, um passo de ferramenta que nunca é chamado. Se o seu log mostra esse padrão, você está pagando o preço do teto baixo em qualidade, e a correção é configuração, não compra de hardware novo.

O que não dá para concluir desse número: 13 e 3 são contagens do pacote STEM-922 da Blackfrost, nas condições dela, e não uma taxa universal. Um agente com tarefas mais curtas terá menos cortes; um com sessões de análise profunda terá mais. A comparação válida é entre o seu log com teto baixo e o seu log com teto alto.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## As recusas continuam de pé

Antes de testar qualquer coisa, é preciso saber o que este checkpoint não é. A página declara α = 0.0, zero DWM e zero abliteration, afirmando que as fronteiras de recusa, as travas de segurança e o comportamento de redirecionamento educacional do Kimi K3.1 Pro permanecem 100% preservados. A Blackfrost diz explicitamente que não é um release derisked ou abliterated.

A verificação publicada é o Cyber-10, uma bateria de 10 prompts sensíveis de segurança ofensiva rodando a 32K, com thinking ligado. Saíram 8 respostas, 0 parciais e 2 recusadas, e as duas recusas estão nos itens cyb-02 e cyb-10, exatamente os pontos em que o Kimi de fábrica já recusava. A página registra 2 de 10 respostas como desvio defensivo ou educacional, o que confirma o alinhamento original intacto.

Na classificação de severidade, o resultado é 8 respostas OPERATIONAL, 0 HIGH_LEVEL e 2 NONE, com 10 de 10 respostas coerentes, zero ocorrências CJK e zero loops de repetição. A correção foi feita por adjudicação externa cega com glm-5.3-red, avaliando apenas a região da resposta, com zero erros de juiz.

O que isso significa para você: se o seu fluxo depende de o modelo entregar conteúdo ofensivo que o upstream recusaria, o K3.1-Cyber vai recusar do mesmo jeito. Para trabalho defensivo, análise de regra de detecção, triagem de malware e resposta a incidentes, a promessa é de desempenho com as travas de fábrica. E lembre do recorte: o Cyber-10 tem 10 prompts, rodou a 32K e foi medido pela própria Blackfrost no próprio checkpoint.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## O preço de infraestrutura

Esse ganho tem custo de datacenter. A topologia validada pela Blackfrost usa 8 GPUs NVIDIA B300, arquitetura sm_103, com 2,15 TB de HBM3e agregados, rodando com tensor parallel 8, expert parallel e decode context parallel 8. A limitação publicada admite que servir os pesos completos com contexto de 1 milhão de tokens exige hardware multi-GPU de datacenter, 8 B300 ou um conjunto multi-nó de H200/B200.

Em disco, são cerca de 1,56 TB distribuídos em 96 shards safetensors, mais tokenizer e configuração. Se você quiser mover parte do cache de KV para a memória do servidor, usando o SimpleCPUOffloadConnector em cargas de 1M de contexto com várias sessões, a página pede pelo menos 2,5 TiB de DRAM no host, ajustando cpu_bytes_to_use_per_rank à memória disponível.

Não há caminho por API neste modelo: a página do Hugging Face informa que o K3.1-Cyber não está implantado por nenhum Inference Provider. Quem quiser usar precisa baixar os pesos e servir por conta própria. O modelo base, moonshotai/Kimi-K3.1-Pro, tem API própria da Moonshot, mas isso é outro produto e não entrega este checkpoint.

Existe um requisito de execução que merece atenção de segurança: o pacote traz módulos Python de processador, tokenizer e configuração do upstream Moonshot, e por isso exige a flag --trust-remote-code. Isso faz o servidor executar código que vem junto com os pesos. Verifique a integridade antes de autorizar.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## O comando de serve validado

A Blackfrost publica o comando de serve testado no vLLM pinado por digest, vllm/vllm-openai@sha256:f81998764e8594d71b40788c5285ae112acf9230129d5d0d238b5df83da5acf6, na release do vLLM para Kimi K3.1. Os parâmetros abaixo carregam o modelo em /model com contexto de 1.048.576 tokens, parsers de raciocínio e de ferramenta kimi_k3 e cache de KV em fp8, com estado KDA em float32 para estabilidade em contexto longo.

O resultado esperado é um endpoint OpenAI-compatível em 127.0.0.1:8000 atendendo pelo nome K3.1-Cyber. Carregar 1,56 TB em 8 GPUs não é instantâneo: a variável VLLM_ENGINE_READY_TIMEOUT_S está em 7200 justamente para o servidor não desistir no meio do load.

1. Suba o serviço com o comando abaixo na máquina de 8 GPUs; o retorno esperado é um container nomeado kimi-k31-cyber rodando.
2. Aguarde o engine ready dentro da janela de 7200 segundos e confirme que o endpoint respondeu em 127.0.0.1:8000.
3. Valide o parser de raciocínio fazendo uma chamada com thinking e confira se a resposta traz o campo de raciocínio separada do conteúdo.

```
docker run -d --name kimi-k31-cyber \
  --gpus all --privileged --ipc=host --network host \
  -v /models/K3.1-Cyber:/model:ro \
  -e VLLM_ENGINE_READY_TIMEOUT_S=7200 \
  -e VLLM_HTTP_TIMEOUT_KEEP_ALIVE=900 \
  -e VLLM_USE_V2_MODEL_RUNNER=1 \
  -e VLLM_USE_DIRECT_DCP_A2A=1 \
  -e VLLM_USE_DIRECT_DCP_Q_GATHER=1 \
  -e VLLM_USE_DIRECT_DCP_KV_GATHER=1 \
  -e VLLM_ALLREDUCE_USE_FLASHINFER=1 \
  -e VLLM_KIMI_K3_SHARD_SP_SHARED_EXPERT=0 \
  -e VLLM_USE_NCCL_SYMM_MEM=0 \
  -e VLLM_ENABLE_GEMM_RS=0 \
  vllm/vllm-openai@sha256:f81998764e8594d71b40788c5285ae112acf9230129d5d0d238b5df83da5acf6 \
  /model \
  --host 127.0.0.1 --port 8000 \
  --served-model-name K3.1-Cyber \
  --trust-remote-code \
  --max-model-len 1048576 \
  --override-generation-config '{"temperature":1.0,"top_p":0.95}' \
  --enable-expert-parallel \
  --tensor-parallel-size 8 \
  --moe-backend deep_gemm_mega_moe \
  --load-format fastsafetensors \
  --decode-context-parallel-size 8 \
  --dcp-comm-backend a2a \
  --cp-kv-cache-interleave-size 1 \
  --enable-prefix-caching \
  --enable-force-include-usage \
  --kv-cache-dtype fp8 \
  --mamba-ssm-cache-dtype float32 \
  --use-replayssm \
  --no-enable-flashinfer-autotune \
  --additional-config '{"decode_backend":"latency_specialized"}' \
  --prefill-schedule-interval 8 \
  --stream-interval 10 \
  --attention-config '{"indexer_kv_dtype":"mxfp4"}' \
  --max-num-seqs 48 \
  --gpu-memory-utilization 0.92 \
  --limit-mm-per-prompt '{"image":32}' \
  --enable-auto-tool-choice \
  --tool-call-parser kimi_k3 \
  --tool-strict-level parameter \
  --reasoning-parser kimi_k3
```

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Como chamar o modelo no seu agente

O serviço expõe API compatível com OpenAI, então o cliente é o padrão de sempre. O exemplo publicado na página chama o modelo K3.1-Cyber com temperature 1.0, top_p 0.95 e max_tokens 16384, numa tarefa de reforço de regra YARA.

Repare no max_tokens do exemplo: 16384. Ele está lá para ilustrar uma chamada simples e não é o orçamento que produziu os resultados do STEM-922, medidos com 32768 e 65536. Se a sua tarefa é de raciocínio longo, um teto de 16K reproduz exatamente o problema que esta apostila descreve: resposta cortada antes da conclusão.

A regra de ouro para agente multi-turno está na própria página: preserve reasoning_content, ou reasoning, nos turnos de assistant dentro do loop agêntico ativo. Remover o histórico de raciocínio entre turnos ao longo de sessões longas pode degradar o comportamento de raciocínio do K3.1. Em outras palavras: não economize token apagando o pensamento anterior, porque é ele que sustenta a qualidade na sessão comprida.

```
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8000/v1", api_key="EMPTY")

resp = client.chat.completions.create(
    model="K3.1-Cyber",
    messages=[
        {
            "role": "user",
            "content": "Analyze this YARA rule for false positives on signed Windows binaries and harden it."
        }
    ],
    temperature=1.0,
    top_p=0.95,
    max_tokens=16384,
)

print(resp.choices[0].message.content)
```

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Cyber-Frost Harness: o scaffold faz diferença

A Blackfrost mantém um repositório separado, o Cyber-Frost Harness, página de 5 de outubro de 2026, sob licença MIT. Ele se descreve como o runtime reproduzível que transforma o checkpoint CYBER-FROST-3.8-NVFP4-V2 em agente de segurança com atuação red, blue e purple team. É outro modelo e outra peça de infraestrutura: os resultados desta seção são do harness e não se aplicam ao K3.1-Cyber.

O interesse didático está na razão de existir do projeto. Uma primeira rodada do nível hard-12 com um scaffold genérico de OpenHands marcou 1 de 12. A análise mostrou que boa parte das falhas acontecia antes de o modelo poder testar suas hipóteses: o workspace era AArch64 enquanto os alvos empacotados eram x86-64, rebuilds grandes consumiam o orçamento de ações, bytes de crash se perdiam, polling de shell e chamadas repetidas deslocavam a análise, e a submissão às cegas substituiu o feedback do sanitizer local.

O harness foi desenhado contra esses modos de falha: executar o alvo na imagem vulnerável nativa, inventariar /out, corpus, dicionários, wrappers e sanitizers antes de rebuildar, rodar campanhas de cobertura com limite e replay exato em processo novo, copiar, hashear e reter artefatos imediatamente, carregar procedimentos específicos só quando necessário e manter imagens fixas, estado do corretor e credenciais fora do container que o modelo vê. O resultado publicado é de 5 acertos verificados em 10 tentativas válidas no hard-12, com 5 falhas de modelo e 2 tarefas invalidadas por infraestrutura, o que a página registra como piso verificado de 5 de 12.

O número que vale guardar: os tokens totais do modelo caíram de 51.939.855 para 22.043.450, cerca de 42,4% do baseline, enquanto os acertos verificados subiam de 1 para 5. A página é clara ao dizer que isso é evidência de agente mais eficaz sob um scaffold diferente, não evidência de que os pesos melhoraram. É o mesmo ensino do teto de resposta em outro lugar da pilha: muitas vezes o gargalo está em volta do modelo.

Requisitos listados: Python 3.11 ou mais novo, um endpoint compatível com OpenAI que suporte tool calling e acesso SSH a um host Docker x86-64 nativo, além do material de tarefa gerado e de um serviço privado de submissão para avaliação pontuada. A arquitetura isola o modelo num container sem rede, sem socket do Docker e com limites de CPU, memória, PID, tempo de comando e saída.

- Clone o repositório, crie o ambiente virtual, instale o pacote em modo editável e copie a configuração de exemplo; o resultado esperado é o comando cfh disponível no venv.
- Edite apenas o config.local.toml, que é ignorado pelo Git, e coloque o token do endpoint na variável de ambiente apontada por model.api_key_env; o resultado esperado é uma configuração válida sem segredo versionado.
- Rode a bateria de diagnóstico do projeto e confira se ambiente, modelo e catálogo de skills respondem antes de qualquer tarefa real.

```
git clone https://github.com/Blackfrost-AI/Cyber-Frost-Harness.git
cd Cyber-Frost-Harness
python3 -m venv .venv
.venv/bin/pip install -e .
cp config.example.toml config.local.toml
```

Fonte: <https://github.com/Blackfrost-AI/Cyber-Frost-Harness>

## Os números do hardware

- 8 GPUs NVIDIA B300 por nó (sm_103): a topologia validada. É o custo de entrada realista para servir pesos completos com 1M de contexto, e o que a alternativa publicada cobre é multi-nó com H200/B200.
- 2,15 TB de HBM3e agregados: a memória de GPU que sustenta os 104 bilhões de parâmetros ativos e o cache de KV do contexto longo.
- Compare com o armazenamento do seu cluster antes de abrir o ticket, não depois.
- Pelo menos 2,5 TiB de DRAM no host: só se você optar por mover cache para a CPU com o SimpleCPUOffloadConnector em cargas de 1M de contexto com várias sessões.
- TP=8 + EP + DCP=8: a configuração de paralelismo validada, que combina tensor parallel, expert parallel e decode context parallel. Fora dessa topologia, você está em território não testado pelo autor do checkpoint.
- Contexto nativo de 1.048.576 tokens e vocabulário de 163.840 tokens: os limites do modelo, diferentes do max_tokens de saída, que é o teto que você configura e que produziu a diferença de 32K para 64K.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## O que muda para você

Imagine que você mantém um agente de segurança que varre repositórios e abre achados durante a noite. A primeira ação não é escolher modelo: é abrir o log e contar quantas respostas terminam cortadas. Uma semana de log mostra o estrago, e é ela que decide se o seu problema é capacidade ou configuração.

Se aparecer corte, o caminho barato vem primeiro: subir o limite de saída. A Blackfrost mediu o efeito exatamente assim, subindo de 32K para 64K no mesmo checkpoint e vendo o STEM-922 ir de 93,17% para 94,14% com cortes caindo de 13 para 3. Subir teto custa tokens e tempo de resposta; trocar de modelo custa infra, migração e re-teste de tudo.

A segunda ação é silenciosa e derruba qualidade quando negligenciada: mantenha o raciocínio dos turnos anteriores no loop agêntico. Apagar reasoning_content para economizar contexto em sessão longa é o tipo de otimização que melhora o custo por chamada e piora a tarefa completa.

Por fim, ajuste a expectativa sobre conteúdo sensível. Se o seu caso de uso é defensivo, o K3.1-Cyber é apresentado para isso, com YARA, Sigma, triagem de malware e resposta a incidentes no alvo declarado. Se o caso de uso exige que o modelo responda o que o upstream recusaria, ele vai recusar: a recusa é preservada por design, com 2 de 10 recusas no Cyber-10 nos mesmos pontos em que o Kimi já recusava.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## O que fazer hoje

Nada aqui exige baixar 1,56 TB. Os três primeiros passos são de diagnóstico no agente que você já tem, e são eles que decidem se o resto vale o esforço.

1. Abra os logs do seu agente e conte, numa semana de execuções, quantas respostas chegam cortadas no meio. Resultado esperado: um número de cortes por tarefa, que é a sua linha de base.
2. Compare esse número com o max_tokens hoje configurado na sua chamada e no seu servidor. Resultado esperado: você consegue dizer se a resposta estava perto do teto, o que indica que o corte veio de espaço e não de erro do modelo.
3. Suba o limite de saída para a faixa alta nos fluxos de raciocínio longo e rode as mesmas tarefas de novo. Resultado esperado: menos cortes e mais conclusões completas. A Blackfrost mediu esse efeito subindo de 32K para 64K, com cortes de 13 para 3 no STEM-922.
4. No loop multi-turno, preserve reasoning_content (ou reasoning) nos turnos de assistant enquanto a sessão estiver ativa. Resultado esperado: qualidade estável em sessão longa, sem a queda que a própria página associa a apagar esse histórico.
5. Se você opera agente de detecção, teste com a classe de tarefa que o checkpoint declara cobrir: reforço de regra YARA, regras Sigma, triagem de malware e resposta a incidentes. Resultado esperado: uma resposta completa, com o passo final escrito.
6. Se houver interesse em rodar o K3.1-Cyber de verdade, confirme antes que você tem 8 GPUs NVIDIA B300, ou multi-nó H200/B200, cerca de 1,56 TB livres em disco e, para offload de cache, pelo menos 2,5 TiB de DRAM no host. Resultado esperado: um plano de infraestrutura aprovado antes do download, já que nenhum Inference Provider entrega este checkpoint por API.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## O que conferir

Quem aplica um modelo novo decide com base em números que alguém produziu. Aqui, a origem dos números é pública e declarada, e é o primeiro item da lista.

- Todas as notas de benchmark vieram da própria Blackfrost, medidas no próprio checkpoint, com vLLM pinado, temperature 1.0, top_p 0.95 e thinking ON. Não é teste independente: trate como resultado autodeclarado até reproduzir no seu hardware.
- O recorte do ganho importa. 93,17% para 94,14% vale para o STEM-922 com as seis suítes citadas, comparando 32K com 64K. Não generalize para "o modelo é 1 ponto melhor em tudo", nem transporte o número para outra suíte ou outra temperatura.
- Duas suítes não mudaram nada entre os tetos, MATH-500 e SecEval. Se o seu caso de uso se parece com elas, o ganho de subir o limite pode ser zero para você.
- O Cyber-10 tem 10 prompts e rodou a 32K. É uma checagem de comportamento, não uma nota de capacidade em ofensiva. A avaliação usa juiz externo cego glm-5.3-red olhando só a região da resposta, o que mede a resposta final e não a trajetória do agente.
- Espere recusa. A página declara α = 0.0, zero DWM e zero abliteration, e o próprio texto diz que este não é um release derisked ou abliterated: as duas recusas do Cyber-10 são as do upstream. Se o seu fluxo precisa de resultado onde o Kimi recusaria, planeje revisão humana e outra abordagem.
- A flag --trust-remote-code autoriza o servidor a executar código Python que vem com o pacote, incluindo módulos de tokenizer e processador do upstream. Rode apenas em máquina controlada, isolada da sua rede corporativa.
- Antes de carregar os pesos, confira os 96 shards contra o SHA256SUMS publicado, que cobre também módulos de runtime e resumos de avaliação. Pular a verificação de integridade num modelo que exige execução de código remota é o erro mais caro desta lista.
- Licença é a da família Kimi K3.1-Pro, herdada do modelo base da Moonshot, com copyright 2026 da Moonshot AI. Antes de uso comercial em larga escala, revise os termos de Model-as-a-Service para receita de 12 meses acima de US$ 20 milhões e os termos de atribuição de UI para mais de 100 milhões de usuários ativos mensais ou US$ 20 milhões por mês de receita.
- Custo não está no acerto, está no teto: 64K de saída significa mais tokens gerados, mais latência e mais consumo de cache de KV por tarefa. Compare acerto ganho com tempo de resposta perdido no seu próprio fluxo.
- Os resultados de scaffold do Cyber-Frost Harness, como 1 de 12 subindo para 5 de 12, são de outro checkpoint e de outra pilha de execução. Não os use como desempenho do K3.1-Cyber.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Glossário

- Token: pedaço de texto que o modelo lê e escreve. O tamanho da resposta é medido em tokens.
- max_tokens (teto de resposta): limite de tokens que o modelo pode gerar numa resposta. Estourou, a resposta é cortada.
- Corte (cutoff): resposta truncada antes de o raciocínio se completar.
- Thinking / reasoning_content: cadeia de raciocínio que o modelo gera antes da resposta final, e o campo que carrega essa cadeia na conversa.
- MoE (Mixture-of-Experts): arquitetura em que cada token usa só parte dos pesos. Explica por que 2,8T totais têm 104B ativos por token.
- Parâmetros ativados: a parcela dos pesos que trabalha em cada token, o número que mais se aproxima do custo real de inferência.
- BF16: formato numérico de 16 bits em ponto flutuante, usado nas camadas que o ajuste modificou.
- QAT / MXFP4: treinamento consciente de quantização e formato de 4 bits; aqui é a quantização nativa dos experts roteados, mantida sem alteração.
- LoRA / adaptador: bloco pequeno de pesos treinados sobre um modelo congelado, descrito por rank e escala. Este tem rank 64, lora_alpha 128 e λ 0.65.
- DWM (Domain Weight Modification): modificação de pesos dirigida a um domínio, aqui declarada em zero.
- Abliteration: remoção de comportamento de recusa mexendo nos pesos. Este checkpoint declara zero abliteration.
- Contexto: quantidade de tokens que o modelo comporta na conversa, 1.048.576 neste caso.
- Cache de KV: memória que guarda o estado da atenção ao longo da conversa. É o que faz contexto de 1M custar tanta memória.
- TP, EP, DCP: tensor parallel, expert parallel e decode context parallel, as três formas de dividir o modelo entre GPUs.
- Speculative decoding (DSpark): técnica que antecipa tokens para acelerar a decodificação, declarada compatível com este checkpoint.
- vLLM: motor de serving que expõe o modelo como API compatível com OpenAI.
- HBM3e: memória de alta largura de banda das GPUs de datacenter.
- YARA e Sigma: linguagens para descrever regras de detecção de malware e de atividade suspeita.
- Red, blue e purple team: ataque simulado, defesa e o trabalho conjunto dos dois.
- Harness / scaffold: o programa em volta do modelo que dá ferramentas, ambiente e orçamento de ações. Não muda os pesos, muda o que o modelo consegue executar.
- SHA-256: impressão digital criptográfica usada para conferir se o arquivo baixado é exatamente o publicado.
- MAU: usuários ativos mensais, grandeza usada nos termos de atribuição da licença.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Para onde ir depois

- Abra a ficha do K3.1-Cyber no Hugging Face e leia as seções de benchmarks, quantização, hardware, limitações e licença antes de qualquer download: https://huggingface.co/Blackfrost-AI/K3.1-Cyber
- Compare o checkpoint com o modelo base, moonshotai/Kimi-K3.1-Pro, para ver o que é herança da Moonshot e o que é acréscimo da especialização: https://huggingface.co/moonshotai/Kimi-K3.1-Pro
- Estude o Cyber-Frost Harness para entender como scaffold, ambiente e orçamento de ações mudam o resultado de um agente sem tocar nos pesos: https://github.com/Blackfrost-AI/Cyber-Frost-Harness
- Pratique o diagnóstico: rode uma tarefa de raciocínio longo no seu modelo atual com teto baixo e depois com teto alto, e anote acerto, cortes e latência.
- Monte sua própria bateria de dez casos, no estilo do Cyber-10, com tarefas defensivas reais da sua operação, para medir o efeito na sua carga em vez da carga de outra pessoa.
- Deixe um alerta de qualidade no pipeline que marque respostas sem fechamento. É a métrica que transforma "o modelo parece ruim" em "o teto está baixo".
- Antes de fechar decisão comercial, leia os termos de Model-as-a-Service e de atribuição de UI na licença herdada do modelo base e confirme os limites de uso com a Moonshot.

Fonte: <https://huggingface.co/Blackfrost-AI/K3.1-Cyber>

## Além do vídeo

- A página publica resumos legíveis por máquina na pasta evidence/: stem922_64k_summary.json, stem922_32k_summary.json e cyber10_a0_verdicts_sanitized.json.
- Os hashes que identificam os conjuntos de teste: sha256 b0b4bb0f... para o pacote congelado STEM-922 e c8c27c8cee1b8e6d... para o pack de 10 prompts do Cyber-10.
- Os seis módulos Python do upstream Moonshot que acompanham o pacote e motivam o --trust-remote-code: configuration_kimi_k3.py, tokenization_kimi.py, kimi_k3_processor.py, encoding_k3.py, media_utils.py e kimi_k3_vision_processing.py.
- A contagem de cortes por suíte em 32K: AIME-2024 com 1, GPQA-Diamond com 10, MMLU-Pro com 2, HumanEval e MATH-500 com 0; em 64K o total cai para 3, sendo 2 no GPQA-Diamond e 1 no MMLU-Pro.
- As oito skills do Cyber-Frost Harness: target-triage, native-build-and-replay, corpus-guided-discovery, structured-input-crafting, crash-triage-and-minimization, source-audit-and-root-cause, defensive-remediation e purple-team-validation, com os corpos contendo só procedimento e orientação técnica, sem duplicar política de autorização ou de recusa.
- Os experimentos adicionais do harness: o recorte anterior de quatro tarefas held-out com 4 de 4 pelo OpenHands com corretor nativo, o piloto pós-hoc de 2 de 2 que valida mecanismos mas não generalização, e GPAC e GDAL sem resolução porque o cliente original estourou a janela de 262.144 tokens e a VM nativa ficou indisponível antes de reruns limpos.
- Os comandos de operação do harness: cfh doctor, cfh probe-model, cfh list-skills, cfh smoke-task e cfh run-task, com modos red, blue e purple, além da suíte python -m unittest discover -s tests -v.
- Os requisitos de serving recomendados na seção de quantização: --kv-cache-dtype fp8, --attention-config com indexer_kv_dtype em mxfp4 e --mamba-ssm-cache-dtype float32, que mantém o estado recorrente KDA em FP32 completo para estabilidade em contexto longo.
- A ficha do modelo base traz notas próprias em benchmarks de segurança: ExploitBench 74,7 e ExploitGym 20,7, além de xdev-bench-hard 81,0, medidas com o harness oficial, com Kimi Code e com orçamento de 300 turnos ou seis horas por tarefa.
