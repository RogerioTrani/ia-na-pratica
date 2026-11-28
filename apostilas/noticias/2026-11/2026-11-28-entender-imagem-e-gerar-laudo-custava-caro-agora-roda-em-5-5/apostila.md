# Entender imagem e gerar laudo custava caro; agora roda em 5.5B

_2026-11-28 · noticia_

O LingSante-3.1-air-VL é um modelo médico open-source da equipe de saúde do Ant Group, com 124B de parâmetros no total e só 5,5B ativos por token. Esta apostila explica como funciona a arquitetura mixture-of-experts, o que o modelo faz com texto e imagem, o que significa o resultado no benchmark AFU e o que muda na versão quantizada MXFP4, de 64,8 GiB. Ao ler, você saberá comparar parâmetros totais e ativos, subir o modelo com SGLang ou vLLM usando os comandos oficiais e testar o modelo com seus próprios casos antes de qualquer uso sério.

## O fato

O LingSante-3.1-air-VL é um modelo multimodal de medicina, de código aberto, publicado no Hugging Face pela inclusionAI. Segundo a página oficial, é o primeiro grande modelo médico multimodal que a equipe de saúde do Ant Group libera como open-source. A Ant Ling anunciou o modelo no X como um modelo que combina compreensão de imagem médica, geração de relatório e raciocínio médico com busca multimodal e uso de ferramentas.

Ele aceita texto e imagem como entrada, tem 124B de parâmetros no total, 5,5B de parâmetros ativos por token e janela de contexto de 256K tokens. Foi construído sobre o Ling-3.0-flash-VL, modelo multimodal de base da mesma organização.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Por que isso importa

![Dos 124B de parâmetros totais, só 5,5B ficam ativos em cada token.](figuras/02-por-que-isso-importa.png)

_Dos 124B de parâmetros totais, só 5,5B ficam ativos em cada token._

Um modelo denso usa todos os seus parâmetros a cada token gerado, então o custo de GPU cresce junto com o tamanho do modelo. O LingSante-3.1-air-VL usa a arquitetura mixture-of-experts (MoE), na qual o modelo é dividido em blocos especializados, os especialistas, e só parte deles entra em ação para cada token. O resto fica fora daquela conta.

Por isso dois números descrevem o modelo. Os 124B de parâmetros totais indicam o tamanho do conhecimento guardado. Os 5,5B de parâmetros ativos indicam quanto do modelo trabalha em cada token. A página oficial descreve o modelo como lightweight (leve) justamente por causa desse segundo número.

Para quem opera IA, a pergunta deixa de ser só se o modelo funciona e passa a incluir quanto custa rodá-lo. A conta de computação por resposta segue os parâmetros ativos. A memória para guardar os pesos continua ligada ao tamanho do checkpoint, ponto que reaparece na seção sobre a versão MXFP4.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## A arquitetura por baixo: o Ling-3.0-flash-VL

![Pilha do Ling-3.0-flash-VL: ViT, projetor MLP de duas camadas, backbone de 42 camadas e Mo](figuras/03-a-arquitetura-por-baixo-o-ling-3-0-flash.png)

_Pilha do Ling-3.0-flash-VL: ViT, projetor MLP de duas camadas, backbone de 42 camadas e Mo_

O LingSante-3.1-air-VL foi construído sobre o Ling-3.0-flash-VL, que tem os mesmos 124B totais e 5,5B ativos por token e janela de até 256K tokens. Segundo a página do modelo base, um codificador visual ViT extrai características de imagens e vídeos, e um projetor MLP de duas camadas alinha essas características com as representações de texto.

O modelo base tem um backbone híbrido de 42 camadas que alterna camadas KDA e Gated MLA na proporção de 5:1, o que permite processar contextos longos com eficiência, e uma arquitetura MoE esparsa que mantém a capacidade total de 124B enquanto ativa só 5,5B por token. Ele também usa VideoRoPE para codificar posição espacial e ordem temporal. A página do modelo base informa que o Ling-3.0-flash-VL marcou 42 no Artificial Analysis Intelligence Index v4.1.1, 4 pontos acima dos 38 do Ling-3.0-flash. Esse número pertence ao modelo base, não ao LingSante.

Fonte: <https://huggingface.co/inclusionAI/Ling-3.0-flash-VL>

## Imagem, laudo e raciocínio no mesmo modelo

O modelo cobre tarefas que costumam pedir sistemas separados: entender a imagem médica, gerar o relatório e raciocinar sobre o caso. Como recebe texto e imagem na mesma entrada, você chama um só modelo em vez de costurar um leitor de imagem, um gerador de texto e um raciocinador.

A página oficial descreve quatro áreas clínicas de foco: laudos de imagem médica, avaliação multimodal de saúde (reconhecimento de doenças de pele, análise de dieta e nutrição e interpretação de exames), busca médica com síntese de evidências e agentes de interface gráfica (GUI) médicos. O modelo também mantém boas capacidades em tarefas multimodais gerais, compreensão de documentos e gráficos e uso de ferramentas.

No raciocínio de imagem, o modelo considera o histórico do paciente, a técnica de imagem e a qualidade da imagem antes de revisá-la de forma sistemática. Depois pondera diagnósticos diferenciais e escreve as seções Findings e Impression. Ele consegue interpretar várias imagens em conjunto e identificar de 8 a 9 tipos de achados positivos em uma única radiografia de tórax complexa, entre eles cardiomegalia, derrame pleural, atelectasia, consolidação, pneumonia e pneumotórax.

Na avaliação de saúde, o modelo cobre mais de 120 doenças de pele e conduz a anamnese em vários turnos: antes de avaliar, pergunta sobre a área afetada, a duração dos sintomas, coceira ou dor e o histórico médico. Na análise de dieta, identifica ingredientes mesmo sobrepostos ou misturados, decompõe pratos complexos, estima porções e analisa nutrientes. Em exames, relaciona hemograma com marcadores inflamatórios e imunológicos para priorizar os próximos passos.

O treinamento médico incorpora reposição de dados multimodais gerais e alinhamento em tarefas gerais, o que, segundo a página oficial, preserva a compreensão multimodal geral, o OCR, a leitura de documentos e gráficos, a busca multimodal e a interação com interfaces.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Busca multimodal e uso de ferramentas

O modelo não fica preso ao que memorizou. Ele combina o raciocínio médico com busca multimodal e uso de ferramentas, o que o aproxima de um agente: consulta antes de concluir. Num fluxo clínico, consultar bem pesa tanto quanto acertar de memória.

A página oficial diz que o modelo faz busca de imagem por imagem e pode recuperar artigos médicos, diretrizes clínicas e casos semelhantes. Pode usar ferramentas de imagem e caixas delimitadoras (bounding boxes) para verificar a localização de lesões antes de redigir o laudo. A sequência imagem, busca, evidência e resposta torna o raciocínio rastreável e liga cada conclusão à evidência que a sustenta.

Há também fluxos de agente em interfaces gráficas. Em um agendamento online, o modelo pode escolher hospital, departamento, médico e horário e preencher os dados do paciente. Na compra de medicamentos, pode buscar o remédio, escolher a especificação do produto, preencher receita e endereço e lidar com pop-ups e verificações. As avaliações usam aplicativos reais, com interfaces e estados de login que mudam.

Um requisito importante: busca, uso de ferramentas e fluxos de GUI exigem um ambiente externo que forneça as ferramentas, mantenha o estado e valide as ações. O modelo sozinho não faz isso.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## A prova: o resultado no AFU

Na publicação no X, a Ant Ling afirma que, na avaliação da própria equipe, o modelo lidera os modelos comparados no AFU. O recorte importa: quem mediu foi o próprio time, contra os modelos que ele escolheu comparar.

A página oficial lista as áreas avaliadas: aplicações multimodais de saúde, laudos de imagem, raciocínio médico multimodal complexo, compreensão médica multimodal e texto médico, além de tarefas multimodais gerais, documentos e gráficos, busca multimodal e agentes de GUI.

A própria documentação adverte que resultados de benchmark e de ambientes simulados não estabelecem eficácia clínica. Trate a liderança no AFU como ponto de partida para o seu teste, não como garantia de desempenho nos seus dados.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## A variante LingSante-3.1-air-VL-MXFP4

Para quem quer gastar menos memória de GPU, existe o LingSante-3.1-air-VL-MXFP4. Ele parte do modelo base LingSante-3.1-air-VL e mantém os 124B de parâmetros totais e os 5,5B ativos por token, com janela de 256K tokens. O checkpoint inteiro ocupa 64,80 GiB (69,58 GB).

A quantização é do tipo Round-to-Nearest (RTN), feita depois do treinamento, sem dados de calibração e sem treino adicional. Os pesos dos especialistas roteados (gate_proj, up_proj e down_proj) passam direto de BF16 para MXFP4, formato com valores E2M1, grupos de 32 e escalas E8M0 compartilhadas, com dois valores FP4 por byte. Matrizes selecionadas do modelo de linguagem vão para FP8. O codificador de visão, o projetor multimodal, os embeddings, o lm_head, os pesos do roteador e os parâmetros de normalização continuam em BF16, e alguns tensores ficam em FP32.

A documentação explica que o MXFP4 reduz o espaço necessário para os pesos dos especialistas em comparação com FP8 ou BF16. Latência, vazão e uso de memória dependem de hardware, precisão de ativação, kernels, paralelismo, tamanho de lote e comprimento de sequência. Esta versão não inclui os pesos de MTP, e a implantação recomendada é 4 × NVIDIA H20-3e com TP4 / EP4 / DP1.

Atenção ao recorte dos resultados: os scores publicados na página da variante pertencem ao modelo de origem, LingSante-3.1-air-VL, e não representam medições do checkpoint quantizado.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL-MXFP4>

## Os números

- 124B de parâmetros totais: é a capacidade total do modelo, o tamanho do conhecimento guardado. Não é o que se paga por resposta.
- 5,5B de parâmetros ativos por token: é a parte do modelo que trabalha em cada token e que dá a medida do custo de computação por resposta. Não reduz, por si só, o espaço que os pesos ocupam.
- 256K tokens de contexto: o tamanho da janela de entrada. A documentação avisa que contexto longo não garante a recuperação completa de todos os fatos relevantes.
- 64,80 GiB (69,58 GB; 69.578.795.992 bytes): tamanho de todos os arquivos do checkpoint MXFP4. Vale só para a variante quantizada.
- 8 a 9 tipos de achados positivos em uma única radiografia de tórax complexa: capacidade descrita pela documentação oficial, não uma taxa de acerto.
- Mais de 120 doenças de pele cobertas: indica a abrangência da avaliação de pele, não a precisão do diagnóstico.
- 42 no Artificial Analysis Intelligence Index v4.1.1: score do modelo base Ling-3.0-flash-VL, 4 pontos acima dos 38 do Ling-3.0-flash. Não é um score do LingSante.

## O que muda para você

Se você avalia IA médica open-source, o critério passa a ter dois números: parâmetros totais para o tamanho do conhecimento e parâmetros ativos para o que se paga por resposta. Dois modelos com o mesmo total podem ter custos de inferência bem diferentes.

Exemplo: imagine uma equipe de pesquisa que hoje usa um sistema para ler a imagem, outro para redigir o relatório e um terceiro para raciocinar sobre o caso. Com um modelo que recebe texto e imagem juntos, ela pode testar um único serviço com a mesma entrada. Para isso ainda precisa validar, com as suas imagens e os seus critérios, se a qualidade se sustenta.

O modelo é um modelo de pesquisa e não é um dispositivo médico. Os usos previstos pela documentação são leitura e geração assistida de laudos em ambiente de pesquisa, avaliação multimodal com revisão de profissional qualificado, perguntas e respostas médicas com verificação de fonte e desenvolvimento de busca multimodal, chamada de ferramentas e agentes de GUI.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Subir o servidor com SGLang

![Sequência para subir o servidor SGLang: baixar a imagem Docker e rodar o contêiner.](figuras/10-subir-o-servidor-com-sglang.png)

_Sequência para subir o servidor SGLang: baixar a imagem Docker e rodar o contêiner._

A página oficial recomenda o SGLang. O runtime tem suporte nativo a multimodal, decodificação especulativa MTP (NEXTN) e otimizações para contexto longo. O servidor de referência usa 4 GPUs da classe de 141 GB, com TP4 e contexto de 256K com YaRN.

1. Baixe a imagem Docker no servidor com GPU, usando o comando da seção de código abaixo. Resultado esperado: a imagem lmsysorg/sglang:dev-Ling-3.0-flash-VL fica disponível localmente.
2. Rode o contêiner com o segundo comando, trocando <your-hf-token> pelo seu token do Hugging Face. Resultado esperado: o servidor SGLang inicia carregando o modelo inclusionAI/LingSante-3.1-air-VL e escuta na porta 30000.
3. Em 8 GPUs de 80 GB (H100/H800), use --tp 8 no lugar de --tp 4. Resultado esperado: o modelo é dividido entre as 8 placas.
4. Envie uma requisição ao servidor com o comando curl da seção seguinte. Resultado esperado: o servidor devolve em streaming um laudo estruturado de imagem.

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

## Chamar o modelo com uma imagem

O servidor expõe o endpoint /v1/chat/completions. A mensagem do usuário leva uma lista de conteúdos: uma imagem (image_url) e um texto com a instrução. O campo chat_template_kwargs com enable_thinking ligado ativa o modo de raciocínio. Troque https://example.com/chest_xray.png pelo endereço da sua imagem de teste.

```
curl -s http://localhost:30000/v1/chat/completions \
 -H "Content-Type: application/json" \
 -d '{"model": "inclusionAI/LingSante-3.1-air-VL", "messages": [{"role": "user", "content": [ {"type": "image_url", "image_url": {"url": "https://example.com/chest_xray.png"}}, {"type": "text", "text": "Read this chest X-ray and draft a structured imaging report."} ]}], "chat_template_kwargs": {"enable_thinking": true}, "stream": true, "temperature": 1.0, "top_k": 20, "top_p": 0.95}'
```

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Alternativa: vLLM

A página oficial também documenta a execução com vLLM, usando um fork do projeto mantido pela inclusionAI. Primeiro prepare o ambiente; depois suba o servidor, definindo antes as variáveis MODEL_PATH e PORT. Em seguida, o cliente curl usa a mesma estrutura de mensagem com imagem e texto.

```
pip install uv
uv venv ~/my_ling_env
source ~/my_ling_env/bin/activate
git clone https://github.com/inclusionAI/vllm-ling-v3.git
cd vllm-ling-v3
VLLM_USE_PRECOMPILED=1 uv pip install --editable . --torch-backend=auto
```

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Servidor vLLM

Com o ambiente pronto, o comando abaixo sobe o servidor com tensor parallel de 4, cache de prefixo e os parsers ling3 para raciocínio e chamada de ferramentas.

```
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
```

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Subir a variante MXFP4

Para a versão quantizada, a documentação pede um build do SGLang com suporte a bailing_moe_v3_vl, carregamento de checkpoint misto FP8/MXFP4, processamento multimodal, o backend FlashInfer MXFP4 MoE, YaRN multimodal e os parsers ling3. A imagem lmsysorg/sglang:dev-Ling-3.0-flash-VL é a indicada. Servidor de referência: 4 GPUs da classe de 141 GB, TP4, contexto de 256K com YaRN. Em 8 GPUs de 80 GB (H100/H800), use --tp 8.

Primeiro baixe a imagem e defina as variáveis. Depois rode o contêiner.

```
docker pull lmsysorg/sglang:dev-Ling-3.0-flash-VL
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
```

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL-MXFP4>

## O que fazer hoje

1. Abra a página do LingSante-3.1-air-VL no Hugging Face (huggingface.co/inclusionAI/LingSante-3.1-air-VL) e leia as seções de uso previsto e de limitações. Resultado esperado: você sabe o que o modelo se propõe a fazer e o que ele não deve fazer.
2. Confira o hardware disponível: a referência é 4 GPUs da classe de 141 GB com TP4, ou 8 GPUs de 80 GB com --tp 8. Resultado esperado: você sabe se roda o modelo completo ou se precisa de outra infraestrutura.
3. Escolha entre o modelo completo e a variante LingSante-3.1-air-VL-MXFP4 (checkpoint de 64,80 GiB), lembrando que os scores publicados são do modelo de origem. Resultado esperado: uma versão definida para o teste.
4. Suba o servidor com SGLang e envie uma requisição com uma imagem de teste. Resultado esperado: o modelo devolve um laudo estruturado em streaming.
5. Monte um conjunto de casos seus, com as suas imagens e os seus critérios, e compare os resultados com o que o time anunciou no AFU. Resultado esperado: uma medida própria, que não depende da avaliação de quem fez o modelo.

## O que conferir

- O LingSante-3.1-air-VL é um modelo de pesquisa e não é um dispositivo médico. A saída pode ser incompleta ou imprecisa e não substitui aconselhamento, diagnóstico ou tratamento médico profissional.
- O modelo não deve diagnosticar, prescrever, determinar tratamento nem fazer triagem clínica de forma independente. Uso de alto risco exige revisão por pessoal qualificado, validação independente e conformidade com as regras de privacidade, segurança e saúde aplicáveis.
- A liderança no AFU foi medida pela própria equipe, contra modelos escolhidos por ela. Resultados de benchmark e de ambientes simulados não estabelecem eficácia clínica.
- O desempenho pode variar entre especialidades, condições de imagem, idiomas, populações, instituições e recursos locais. Qualidade da imagem, iluminação, oclusão e falta de contexto mudam a interpretação.
- Contexto longo não garante a recuperação completa de todos os fatos relevantes. Verifique atribuição de fonte, omissões e contradições ao processar prontuários ou literatura.
- Resultados de busca e saídas de ferramentas podem conter erros ou instruções maliciosas. Use acesso a ferramentas com privilégio mínimo, execução auditável e aprovação humana para ações de consequência.
- Proteja os dados pessoais de saúde e cumpra os requisitos de privacidade, segurança e governança de dados.
- Busca, uso de ferramentas e fluxos de GUI exigem um ambiente externo que forneça ferramentas, mantenha o estado e valide as ações.
- Na variante MXFP4, os scores publicados referem-se ao modelo de origem e não ao checkpoint quantizado; confira latência, vazão e memória no seu hardware.

Fonte: <https://huggingface.co/inclusionAI/LingSante-3.1-air-VL>

## Glossário

- Mixture-of-experts (MoE): arquitetura em que o modelo é dividido em blocos especializados e só alguns são acionados para cada token.
- Parâmetros ativos: parte dos parâmetros que realmente trabalha em cada token. Aqui, 5,5B de 124B.
- Parâmetros totais: soma de todos os parâmetros do modelo, incluindo os que não são usados em um token específico.
- Token: pedaço de texto (ou de imagem convertida) que o modelo processa de cada vez.
- Janela de contexto: quantidade máxima de tokens que o modelo consegue considerar numa mesma entrada. Aqui, 256K.
- Modelo denso: modelo que usa todos os parâmetros a cada token.
- Multimodal: que aceita mais de um tipo de entrada, como texto e imagem.
- Quantização: técnica que guarda os pesos do modelo com menos bits para ocupar menos espaço.
- MXFP4: formato de 4 bits em ponto flutuante, com escalas compartilhadas por grupos de 32 valores, usado nos pesos dos especialistas da variante quantizada.
- RTN (Round-to-Nearest): método de quantização que arredonda cada valor para o mais próximo, sem treino adicional.
- Checkpoint: arquivo (ou conjunto de arquivos) com os pesos salvos do modelo.
- Benchmark: conjunto de testes padronizado para comparar modelos. AFU é o benchmark em que o time diz liderar.
- Tensor parallelism (TP): divisão do modelo entre várias GPUs. TP4 usa 4 GPUs e TP8 usa 8.
- SGLang e vLLM: servidores de inferência que expõem o modelo por uma API.
- YaRN: técnica para estender a janela de contexto de um modelo.
- Agente: sistema que consulta fontes e usa ferramentas antes de dar uma resposta.
- GUI agent: agente que opera uma interface gráfica, como um aplicativo de agendamento.
- Bounding box: caixa desenhada sobre uma região da imagem para marcar, por exemplo, a posição de uma lesão.

## Para onde ir depois

- Leia a página do modelo base Ling-3.0-flash-VL (huggingface.co/inclusionAI/Ling-3.0-flash-VL) para entender a arquitetura e o livro de receitas do SGLang citado nela.
- Compare, nos seus casos, o modelo completo e a variante MXFP4 em qualidade, latência e memória.
- Pratique com prompts de laudo e de anamnese em vários turnos, sempre com revisão de um profissional qualificado.
- Se for testar agentes, monte um ambiente com ferramentas, estado e validação de ações, com acesso mínimo e aprovação humana.

Fonte: <https://huggingface.co/inclusionAI/Ling-3.0-flash-VL>

## Além do vídeo

- Arquitetura do modelo base: backbone híbrido de 42 camadas alternando KDA e Gated MLA na proporção de 5:1, codificador ViT, projetor MLP de duas camadas e VideoRoPE.
- Score de 42 do Ling-3.0-flash-VL no Artificial Analysis Intelligence Index v4.1.1, 4 pontos acima do Ling-3.0-flash.
- Capacidades de avaliação de saúde: mais de 120 doenças de pele, análise de dieta e interpretação de exames de sangue.
- Fluxos de agente de GUI para agendamento online e compra de medicamentos.
- Comandos de instalação e execução em vLLM, e a receita completa da variante MXFP4 no SGLang.
- Detalhes técnicos da quantização MXFP4: E2M1, grupo de 32, escalas E8M0, FP8 E4M3 em blocos 128×128 e tensores mantidos em BF16 e FP32.
- Uso previsto e limitações detalhadas da documentação oficial.
