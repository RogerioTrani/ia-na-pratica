# Entender imagem e gerar laudo custava caro; agora roda em 5.5B

_2026-11-29 · noticia_

O LingSante-3.1-air-VL é um modelo médico open-source da equipe de saúde da Ant Group. Ele tem 124B de parâmetros no total, mas ativa só 5,5B por token, aceita texto e imagem e trabalha com janela de contexto de 256K tokens. Depois de ler, você sabe comparar parâmetros totais e ativos, copiar os comandos de execução e planejar um teste com os seus próprios casos, respeitando os limites de uso de um modelo de pesquisa.

## O fato

A equipe de saúde da Ant Group publicou o LingSante-3.1-air-VL, um modelo multimodal de código aberto para saúde. A Ant Ling anunciou o modelo no X e disse que, na avaliação da própria equipe, ele lidera os modelos comparados no AFU. O modelo tem 124B de parâmetros no total e 5,5B de parâmetros ativos por token, aceita texto e imagens e suporta janela de contexto de 256K tokens.

Segundo a página oficial no Hugging Face, é o primeiro grande modelo médico multimodal que a equipe de saúde da Ant Group libera como código aberto. Existe também uma variante quantizada, a LingSante-3.1-air-VL-MXFP4, cujo checkpoint completo ocupa 64,80 GiB.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Por que isso importa

![Compara os 124B de parâmetros totais com os 5,5B ativos por token do modelo.](figuras/02-por-que-isso-importa.png)

_Compara os 124B de parâmetros totais com os 5,5B ativos por token do modelo._

Um modelo denso usa todos os seus parâmetros para gerar cada token, e o custo de GPU cresce junto com o tamanho. O LingSante-3.1-air-VL usa a arquitetura mixture-of-experts (MoE), em que o modelo é dividido em partes especializadas e só algumas delas entram em ação a cada token. As demais ficam fora daquela conta.

Por isso há dois números a observar. O total de parâmetros (124B) indica o tamanho do conhecimento guardado no modelo. O de parâmetros ativos (5,5B) indica quanto trabalho cada token exige. Ao avaliar um modelo MoE, olhar só para o total leva a superestimar o custo de cada resposta. Olhar só para o ativo esconde um ponto: os pesos continuam ocupando espaço, e o checkpoint precisa caber na memória das GPUs.

O modelo foi construído sobre o Ling-3.0-flash-VL, que tem os mesmos 124B totais e 5,5B ativos por token. A página oficial o descreve como lightweight (leve) e nativamente multimodal.

Fonte: <https://huggingface.co/inclusionAI/Ling-3.0-flash-VL>

## Medicina e visão no mesmo modelo

O modelo reúne em um só sistema três tarefas que costumam exigir ferramentas separadas: entender imagem médica, gerar relatório e raciocinar sobre o caso. Ele recebe texto e imagem na mesma entrada, então não é preciso encadear um leitor de imagem, um gerador de texto e um módulo de raciocínio.

A página oficial lista quatro áreas clínicas de foco: laudos de imagem médica, avaliação multimodal de saúde, busca médica com síntese de evidências e agentes de interface gráfica (GUI) médicos. O modelo também mantém capacidades gerais: tarefas multimodais, compreensão de documentos e gráficos e uso de ferramentas.

Na leitura de imagem, o modelo considera o histórico do paciente, a técnica de imagem e a qualidade da imagem antes de examiná-la de forma sistemática. Depois pondera diagnósticos diferenciais e escreve as seções Findings e Impression do laudo. Ele interpreta várias imagens em conjunto e, em uma única radiografia de tórax complexa, identifica de 8 a 9 tipos de achados positivos, entre eles cardiomegalia, derrame pleural, atelectasia, consolidação, pneumonia e pneumotórax. Também interpreta imagens de pele, refeições e exames.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Avaliação de saúde com perguntas de acompanhamento

Na avaliação multimodal de saúde, o modelo cobre mais de 120 doenças de pele e consegue colher a história do paciente ao longo de várias interações. Antes de dar uma avaliação, pergunta sobre a região afetada, a duração dos sintomas, coceira ou dor e o histórico médico.

Na análise de dieta, identifica ingredientes mesmo quando estão sobrepostos ou misturados, decompõe pratos complexos, estima porções e analisa nutrientes. Na interpretação de exames, relaciona hemograma com marcadores inflamatórios e imunológicos para priorizar as próximas ações de acompanhamento.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Busca multimodal, ferramentas e agentes de GUI

![Sequência do raciocínio rastreável: imagem, busca, evidência e resposta.](figuras/05-busca-multimodal-ferramentas-e-agentes-d.png)

_Sequência do raciocínio rastreável: imagem, busca, evidência e resposta._

O modelo não depende só do que memorizou. Ele combina o raciocínio médico com busca multimodal e uso de ferramentas, o que o aproxima de um agente que consulta antes de concluir. Ele aceita busca imagem-para-imagem e consegue recuperar artigos médicos, diretrizes clínicas e casos semelhantes. Também pode usar ferramentas de imagem e caixas delimitadoras (bounding boxes) para verificar a localização de uma lesão antes de redigir o laudo.

A sequência imagem, busca, evidência e resposta torna o raciocínio rastreável e liga cada conclusão à evidência que a sustenta.

Nos fluxos de GUI, o modelo consegue, em consulta online, escolher hospital, especialidade, médico e horário e preencher os dados do paciente. Na compra de medicamentos, busca o remédio, escolhe a especificação do produto, informa receita e endereço e lida com pop-ups e verificações. As avaliações usam aplicativos reais, com interfaces e estados de login que mudam.

Um ponto de atenção: busca, uso de ferramentas e fluxos de GUI exigem um ambiente externo que forneça as ferramentas, mantenha o estado e valide as ações. O modelo sozinho não faz isso.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Treino conjunto: medicina sem perder o geral

O treino médico incorpora replay de dados multimodais gerais e alinhamento em tarefas gerais. Segundo a página oficial, isso preserva a compreensão multimodal geral, o OCR, a compreensão de documentos e gráficos, a busca multimodal e a interação com GUI. Na prática, um modelo especializado em saúde continua útil para ler um documento ou um gráfico fora do contexto clínico.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## A base: Ling-3.0-flash-VL

![Arquitetura do modelo base: codificador visual, projetor MLP e backbone híbrido.](figuras/07-a-base-ling-3-0-flash-vl.png)

_Arquitetura do modelo base: codificador visual, projetor MLP e backbone híbrido._

O LingSante é construído sobre o Ling-3.0-flash-VL, descrito como modelo multimodal nativo de nova geração, que herda do Ling-3.0-flash a linguagem, o raciocínio e o contexto longo e acrescenta entendimento nativo de imagem e vídeo.

A arquitetura descrita na página do modelo base tem um codificador visual ViT, que extrai características de imagens e vídeos, e um projetor MLP de duas camadas, que alinha essas características às representações de texto. O VideoRoPE codifica posição espacial e ordem temporal. O backbone híbrido tem 42 camadas e alterna camadas KDA e Gated MLA na proporção de 5:1, o que permite processar contexto longo com texto, imagens, vídeos e históricos extensos de tarefas de agente. Uma arquitetura MoE esparsa mantém 124B de capacidade total e ativa só 5,5B por token.

A página do modelo base informa que o Ling-3.0-flash-VL atingiu 42 pontos no Artificial Analysis Intelligence Index v4.1.1, 4 pontos acima dos 38 do Ling-3.0-flash. Esse resultado é do modelo base, não do LingSante.

Fonte: <https://huggingface.co/inclusionAI/Ling-3.0-flash-VL>

## A variante MXFP4

A LingSante-3.1-air-VL-MXFP4 parte do modelo LingSante-3.1-air-VL e mantém os 124B de parâmetros totais e os 5,5B ativos por token. A diferença está na quantização: os pesos são armazenados em formatos de menor precisão, e o checkpoint inteiro ocupa 64,80 GiB (69,58 GB; 69.578.795.992 bytes).

O método é a quantização pós-treino Round-to-Nearest (RTN), sem calibração e sem treino adicional. Os pesos dos especialistas roteados (gate_proj, up_proj e down_proj) vão direto de BF16 para MXFP4, formato com valores E2M1, grupo de 32, escalas E8M0 compartilhadas e dois valores FP4 empacotados por byte. Algumas matrizes selecionadas do modelo de linguagem (MLP denso, especialista compartilhado, KDA e atenção) vão para FP8. O codificador de visão, a projeção multimodal, os embeddings, o lm_head, os pesos do roteador e os parâmetros de normalização ficam em BF16, e alguns tensores específicos ficam em FP32.

Duas ressalvas da página oficial: os scores publicados são do modelo de origem e não representam medições do checkpoint quantizado, e latência, vazão e uso de memória dependem de hardware, precisão de ativação, kernels, paralelismo, tamanho de lote e comprimento de sequência. Esta versão não inclui os pesos MTP. A recomendação de implantação é 4 × NVIDIA H20-3e, com TP4 / EP4 / DP1.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL-MXFP4>

## Os números

- 124B de parâmetros totais: o tamanho do conhecimento guardado no modelo. Não é o que se calcula a cada resposta.
- 5,5B de parâmetros ativos por token: a parte do modelo que trabalha em cada token. Indica o custo de cada resposta, mas os 124B de pesos continuam precisando caber na memória.
- 256K tokens de janela de contexto: quanto texto, imagem e histórico cabem na entrada. A página oficial ressalva que contexto longo não garante a recuperação completa de todos os fatos relevantes.
- 64,80 GiB (69,58 GB) de checkpoint na variante MXFP4: o tamanho de todos os arquivos da versão quantizada. Não dá para concluir daí a latência nem o consumo de memória em execução, que dependem de hardware e configuração.
- 120+ doenças de pele cobertas e 8 a 9 tipos de achados positivos em uma radiografia de tórax complexa: capacidades descritas pela equipe, não medidas independentes.
- Liderança no AFU: resultado medido pelo próprio time contra os modelos comparados. Serve de ponto de partida para o seu teste, não de prova de eficácia clínica.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## O que muda para você

Quem opera IA passa a ter um modelo médico aberto que cobre imagem, laudo e raciocínio em uma só chamada, com custo por token de um modelo de 5,5B ativos. Exemplo: imagine que uma equipe de pesquisa precisa montar um fluxo que lê uma radiografia e redige um rascunho de laudo. Em vez de combinar três sistemas, ela sobe um servidor e envia imagem e texto na mesma requisição, como nos comandos abaixo.

A decisão de adoção passa por comparar os dois números (total e ativo), conferir quantas GPUs a configuração pede e testar com as suas imagens e os seus critérios. A página oficial indica usos de pesquisa, com revisão por profissionais qualificados.

## Rodando com SGLang (recomendado)

A página oficial recomenda o SGLang. O runtime inclui suporte multimodal nativo, decodificação especulativa MTP (NEXTN) e otimizações de contexto longo.

1. Baixe a imagem Docker no servidor com GPUs. Resultado esperado: a imagem lmsysorg/sglang:dev-Ling-3.0-flash-VL fica disponível localmente.
2. Suba o servidor com o comando abaixo, que usa 4 GPUs de 141 GB com TP4 e contexto de 256K com YaRN. Troque <your-hf-token> pelo seu token do Hugging Face. Resultado esperado: o servidor passa a atender na porta 30000.
3. Em 8 GPUs de 80 GB (H100/H800), use --tp 8 no lugar de --tp 4. As otimizações de decodificação para Hopper são ativadas com SGLANG_ENABLE_FP8_BLOCK_GEMV=1 e SGLANG_ENABLE_FUSED_KDA_OUTPUT_QUANT=1.
4. Envie uma requisição com o cliente curl da próxima seção. Resultado esperado: uma resposta em streaming com o laudo estruturado.

```
docker pull lmsysorg/sglang:dev-Ling-3.0-flash-VL
docker run --rm --gpus all --ipc=host --shm-size 32g \
 -p 30000:30000 \
 -e HF_TOKEN=<your-hf-token> \
 lmsysorg/sglang:dev-Ling-3.0-flash-VL \
 env SGLANG_ALLOW_OVERWRITE_LONGER_CONTEXT_LEN=1 \
 python3 -m sglang.launch_server \
 --model-path inclusionAI/LingSante-3.1-air-VL \
 --tp 4 \
 --context-length 262144 \
 --json-model-override-args '{"rope_scaling":{"rope_type":"yarn","factor":2.0,"rope_theta":6000000,"partial_rotary_factor":0.5,"original_max_position_embeddings":131072}}' \
 --trust-remote-code \
 --reasoning-parser ling3 \
 --tool-call-parser ling3 \
 --host 0.0.0.0 --port 30000
```

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Cliente para o servidor SGLang

O servidor expõe o endpoint /v1/chat/completions. A mensagem leva uma imagem (image_url) e um texto na mesma entrada. O parâmetro chat_template_kwargs com enable_thinking ligado ativa o modo de raciocínio, e a amostragem recomendada no exemplo é temperature 1.0, top_k 20 e top_p 0.95. Troque a URL de exemplo pela sua imagem.

```
curl -s http://localhost:30000/v1/chat/completions \
 -H "Content-Type: application/json" \
 -d '{"model": "inclusionAI/LingSante-3.1-air-VL", "messages": [{"role": "user", "content": [
 {"type": "image_url", "image_url": {"url": "https://example.com/chest_xray.png"}},
 {"type": "text", "text": "Read this chest X-ray and draft a structured imaging report."}
 ]}], "chat_template_kwargs": {"enable_thinking": true}, "stream": true, "temperature": 1.0, "top_k": 20, "top_p": 0.95}'
```

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Rodando com vLLM

A página oficial também traz o caminho com vLLM, usando um fork do projeto mantido pelo mesmo grupo.

1. Prepare o ambiente com os quatro primeiros comandos do bloco abaixo, que criam o ambiente virtual e clonam o repositório. Resultado esperado: o ambiente ~/my_ling_env existe e está ativo.
2. Instale o fork do vLLM dentro do diretório clonado. Resultado esperado: o pacote fica instalado em modo editável.
3. Defina MODEL_PATH e PORT e inicie o servidor com vllm serve. Resultado esperado: o servidor atende na porta escolhida com o nome de modelo auto.
4. Envie a requisição do cliente, trocando MASTER_IP e PORT pelos valores do seu servidor. Resultado esperado: resposta em streaming.

```
pip install uv
uv venv ~/my_ling_env
source ~/my_ling_env/bin/activate
git clone https://github.com/inclusionAI/vllm-ling-v3.git
cd vllm-ling-v3
VLLM_USE_PRECOMPILED=1 uv pip install --editable . --torch-backend=auto
vllm serve "$MODEL_PATH" \
 --port "$PORT" \
 --trust-remote-code \
 --served-model-name auto \
 --tensor-parallel-size 4 \
 --gpu-memory-utilization 0.85 \
 --enable-prefix-caching \
 --mamba-cache-mode align \
 --enable-auto-tool-choice \
 --tool-call-parser ling3 \
 --reasoning-parser ling3
curl -s http://${MASTER_IP}:${PORT}/v1/chat/completions \
 -H "Content-Type: application/json" \
 -d '{"model": "auto", "messages": [{"role": "user", "content": [
 {"type": "image_url", "image_url": {"url": "https://example.com/skin_photo.jpg"}},
 {"type": "text", "text": "What might this skin lesion be? Ask follow-up questions if needed."}
 ]}], "chat_template_kwargs": {"enable_thinking": true}, "stream": true, "temperature": 1.0, "top_k": 20, "top_p": 0.95}'
```

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Rodando a variante MXFP4

Para a versão quantizada, a página oficial recomenda o SGLang, em uma build que suporte bailing_moe_v3_vl, carregamento de checkpoint misto FP8/MXFP4, processamento multimodal, o backend MoE FlashInfer MXFP4, YaRN multimodal e os parsers ling3. A imagem lmsysorg/sglang:dev-Ling-3.0-flash-VL é a indicada.

1. Defina as variáveis e baixe a imagem com o primeiro bloco. Resultado esperado: a imagem fica disponível localmente.
2. Suba o servidor com 4 GPUs de 141 GB, TP4 e contexto de 256K com YaRN. Resultado esperado: o servidor atende na porta 30000 com o nome LingSante-3.1-air-VL-MXFP4. Em 8 GPUs de 80 GB (H100/H800), use --tp 8 no lugar do parâmetro de tamanho de TP.
3. Envie a requisição do cliente, trocando <image-url> pela URL da sua imagem. Resultado esperado: resposta em streaming com o laudo, limitada a 4096 tokens por max_tokens.

```
MODEL_PATH=inclusionAI/LingSante-3.1-air-VL-MXFP4
MODEL_NAME=LingSante-3.1-air-VL-MXFP4
PORT=30000
SGLANG_IMAGE=lmsysorg/sglang:dev-Ling-3.0-flash-VL
docker pull "$SGLANG_IMAGE"
docker run --rm --gpus all --ipc=host --shm-size 32g \
 -p "${PORT}:${PORT}" \
 -e HF_TOKEN \
 "$SGLANG_IMAGE" \
 env CUDA_VISIBLE_DEVICES=0,1,2,3 \
 OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 \
 SGLANG_ALLOW_OVERWRITE_LONGER_CONTEXT_LEN=1 \
 SGLANG_FLASHINFER_MOE_FUSED_FINALIZE=1 \
 python3 -m sglang.launch_server \
 --model-path "$MODEL_PATH" \
 --served-model-name "$MODEL_NAME" \
 --host 0.0.0.0 \
 --port "$PORT" \
 --trust-remote-code \
 --enable-cache-report \
 --tp-size 4 \
 --context-length 262144 \
 --json-model-override-args '{"text_config":{"max_position_embeddings":262144,"rope_parameters":{"rope_type":"yarn","factor":2.0,"rope_theta":6000000,"partial_rotary_factor":0.5,"original_max_position_embeddings":131072,"mrope_section":[8,12,12],"video_rope":true}}}' \
 --chunked-prefill-size 8192 \
 --dtype bfloat16 \
 --mem-fraction-static 0.80 \
 --max-running-requests 32 \
 --max-mamba-cache-size 320 \
 --attention-backend flashinfer \
 --mm-attention-backend triton_attn \
 --moe-runner-backend flashinfer_mxfp4 \
 --disable-shared-experts-fusion \
 --tool-call-parser ling3 \
 --reasoning-parser ling3 \
 --disable-cuda-graph
SERVER_IP=127.0.0.1
PORT=30000
curl -N -sS "http://${SERVER_IP}:${PORT}/v1/chat/completions" \
 -H 'Content-Type: application/json' \
 -d '{
 "model": "LingSante-3.1-air-VL-MXFP4",
 "messages": [{"role": "user", "content": [
 {"type": "image_url", "image_url": {"url": "<image-url>"}},
 {"type": "text", "text": "Read this chest X-ray and draft a structured imaging report."}
 ]}],
 "chat_template_kwargs": {"enable_thinking": true},
 "stream": true,
 "max_tokens": 4096,
 "temperature": 1.0,
 "top_k": 20,
 "top_p": 0.95
 }'
```

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL-MXFP4>

## O que fazer hoje

1. Abra a página do LingSante-3.1-air-VL no Hugging Face e leia a seção de uso responsável. Resultado esperado: você sabe o que o modelo pode e não pode fazer antes de qualquer teste.
2. Compare os parâmetros totais (124B) com os ativos (5,5B) e o tamanho do checkpoint com a memória das GPUs que você tem. Resultado esperado: você sabe se a configuração de 4 GPUs de 141 GB ou de 8 GPUs de 80 GB está ao seu alcance.
3. Escolha entre o modelo base e a variante MXFP4 conforme a sua memória de GPU. Resultado esperado: uma decisão registrada de qual checkpoint testar.
4. Suba o servidor com um dos comandos acima e rode casos com suas próprias imagens e seus critérios. Resultado esperado: um conjunto de respostas que você revisa com um profissional qualificado.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## O que conferir

O LingSante-3.1-air-VL é um modelo de pesquisa e não é um dispositivo médico. As saídas podem ser incompletas ou imprecisas e não substituem aconselhamento, diagnóstico ou tratamento profissional.

- Uso de alto risco exige revisão por pessoal qualificado, validação independente e conformidade com as regras aplicáveis de privacidade, segurança e saúde.
- O modelo não deve diagnosticar, prescrever, determinar tratamento nem fazer triagem clínica por conta própria. Laudos e avaliações de pele e dieta precisam de revisão por profissionais qualificados.
- Resultados de benchmark e de ambientes simulados não estabelecem eficácia clínica. A liderança no AFU foi medida pelo próprio time.
- O desempenho pode variar entre especialidades, condições de imagem, idiomas, populações, instituições e recursos locais. Qualidade da imagem, iluminação, oclusão e falta de contexto mudam a interpretação.
- Os scores publicados na página da variante MXFP4 são do modelo de origem e não medem o checkpoint quantizado.
- Contexto longo não garante a recuperação completa de todos os fatos. Confira a atribuição de fontes, omissões e contradições ao processar prontuários ou literatura.
- Proteja dados pessoais de saúde e cumpra as exigências de privacidade, segurança e governança de dados.
- Use acesso às ferramentas com privilégio mínimo, execução auditável e aprovação humana para ações de consequência. Resultados de busca e saídas de ferramentas podem conter erros ou instruções maliciosas.
- As saídas médicas podem estar erradas, incompletas, desatualizadas ou sem respaldo nas evidências citadas: verifique afirmações importantes em fontes atuais e nas imagens originais.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Glossário

- Parâmetro: valor numérico ajustado no treino que guarda o conhecimento do modelo.
- Parâmetros ativos: os parâmetros efetivamente usados para gerar um token em um modelo MoE.
- Mixture-of-experts (MoE): arquitetura em que o modelo é dividido em especialistas e só alguns são acionados a cada token.
- Modelo denso: modelo que usa todos os parâmetros em cada token.
- Multimodal: que aceita mais de um tipo de entrada, como texto e imagem.
- Janela de contexto: quantidade máxima de tokens que o modelo consegue considerar de uma vez.
- Checkpoint: arquivo ou conjunto de arquivos com os pesos do modelo.
- Quantização: redução da precisão numérica dos pesos para ocupar menos espaço.
- MXFP4: formato de 4 bits para pesos, com escalas compartilhadas por grupos de 32 valores.
- RTN (Round-to-Nearest): método de quantização que arredonda cada peso para o valor representável mais próximo.
- Tensor parallelism (TP): divisão do modelo entre várias GPUs. TP4 usa 4 GPUs.
- YaRN: técnica usada aqui para estender a janela de contexto para 256K.
- Benchmark: conjunto de testes padronizado para comparar modelos.
- AFU: benchmark em que a equipe diz que o modelo lidera os comparados.
- GUI agent: agente que opera interfaces gráficas, como apps e sites.

## Para onde ir depois

O próximo passo é montar um conjunto pequeno de casos reais, com as suas imagens e critérios, e comparar o modelo base com a variante MXFP4 na sua infraestrutura. Pratique também a construção do ambiente externo que busca e ferramentas exigem, com acesso mínimo e aprovação humana nas ações de consequência.

- Leia as páginas oficiais: https://huggingface.co/inclusionAI/LingSante-3.1-air-VL, https://huggingface.co/inclusionAI/LingSante-3.1-air-VL-MXFP4 e https://huggingface.co/inclusionAI/Ling-3.0-flash-VL.
- Consulte o cookbook do SGLang para o modelo base: https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.0-flash-VL.

Fonte: <https://huggingface.co/inclusionAI/Ling-3.0-flash-VL>

## Além do vídeo

- Arquitetura do modelo base: codificador ViT, projetor MLP de duas camadas, VideoRoPE e backbone de 42 camadas alternando KDA e Gated MLA na proporção de 5:1.
- O modelo base aceita também vídeo, no mesmo formato de mensagem com video_url.
- Pontuação de 42 do Ling-3.0-flash-VL no Artificial Analysis Intelligence Index v4.1.1, contra 38 do Ling-3.0-flash.
- Detalhes da quantização MXFP4: FP8 com blocos 128×128, tensores em BF16 e FP32 e ausência de pesos MTP.
- Recomendação de implantação da variante MXFP4: 4 × NVIDIA H20-3e com TP4 / EP4 / DP1.
- Fluxos de GUI para agendar consultas e comprar medicamentos em aplicativos reais.
- Treino conjunto com replay de dados gerais para preservar OCR e compreensão de documentos.
