# Modelo local com 3,8 bilhões ativos compete com um bem maior

_2026-12-06 · tutorial_

Esta apostila ensina a rodar o Qwen4-35B-A3B no seu computador com llama.cpp e transformers. O modelo tem cerca de 35 bilhões de parâmetros no total, mas usa 3,8 bilhões por token, e a janela de contexto nativa é de 1.048.576 tokens. Ao terminar, você terá um servidor local respondendo no terminal, um script em Python que analisa uma imagem e um teste de tool calling que chama uma função externa. Você também vai saber medir a velocidade com MTP e entender por que o ganho de 22% reportado depende do hardware e do quant usado.

## O que você terá no fim

No fim deste passo a passo você terá quatro resultados concretos. O primeiro é um servidor local do llama.cpp rodando o Qwen4-35B-A3B quantizado em 6 bits (Q6_K), que expõe uma API compatível com OpenAI. O segundo é um chat interativo no terminal, aberto com o mesmo modelo. O terceiro é um script com transformers que carrega o modelo e o processor, analisa uma imagem por URL e responde em texto.

O quarto resultado é a chamada de uma função externa pelo modelo. Você define uma função de temperatura, o modelo pede a chamada com cidade e unidade, o seu script executa a função e devolve o resultado ao modelo, que responde ao usuário. Além disso, você mede a velocidade de geração com a decodificação especulativa MTP ligada, usando o llama-bench.

Fonte: <https://huggingface.co/blog/qwen4>

## Mixture-of-Experts: 35 bilhões no total, 3,8 bilhões por token

![Os 35 bilhões de parâmetros do modelo e os 3,8 bilhões ativos em cada token.](figuras/02-mixture-of-experts-35-bilhoes-no-total-3.png)

_Os 35 bilhões de parâmetros do modelo e os 3,8 bilhões ativos em cada token._

O Qwen4-35B-A3B é um modelo Mixture-of-Experts (MoE). Em uma rede tradicional, cada token passa por todos os parâmetros. Em um MoE, o modelo tem vários especialistas, e um roteador escolhe quais deles processam cada token. No Qwen4, cada camada tem 256 especialistas roteados, e cada token ativa 8 deles, mais um especialista compartilhado que participa sempre.

Isso explica os dois números do nome do modelo. O total de parâmetros é de cerca de 35 bilhões, e os parâmetros ativos por token são cerca de 3,8 bilhões. Para rodar localmente, é preciso espaço para guardar os pesos de todos os especialistas, mas o cálculo feito por token usa só uma fração deles. Por isso o arquivo é grande, e a velocidade de geração fica mais próxima de um modelo menor do que o tamanho total sugere.

Exemplo: imagine uma equipe de 256 especialistas em que cada pergunta é encaminhada para apenas 8 deles. A equipe inteira precisa estar no prédio, mas quem trabalha em cada pergunta é um grupo pequeno. Essa é a intuição do parâmetro ativo.

Fonte: <https://huggingface.co/blog/qwen4>

## Camadas híbridas, contexto longo e PLE

![O indexador agrupa tokens de quatro em quatro e escolhe até 512 grupos por consulta.](figuras/03-camadas-hibridas-contexto-longo-e-ple.png)

_O indexador agrupa tokens de quatro em quatro e escolhe até 512 grupos por consulta._

O decoder de texto repete um padrão de quatro camadas dez vezes, somando 40 camadas. Nas três primeiras de cada bloco, a atenção é feita com Gated DeltaNet, que mantém uma memória de tamanho fixo e a atualiza a cada token que lê. Na quarta, a atenção é feita com Qwen Sparse Attention (QSA), que permite ao token atual olhar para tokens individuais de qualquer ponto do contexto.

Como olhar para o contexto inteiro custaria caro, um indexador agrupa tokens em grupos de quatro e calcula uma chave média para cada grupo. Para cada consulta, ele escolhe até 512 grupos, e a atenção lê os tokens desses grupos, até 2.048 tokens selecionados, mais até três tokens do último grupo incompleto. O resultado é um cache menor em contextos longos, que é o que torna a janela de 1.048.576 tokens viável em um computador local.

Há também a tabela PLE (per-layer embedding), de cerca de 20,5 bilhões de parâmetros, na segunda camada. Cada token lê apenas 16 linhas dessa tabela, que são combinadas e somadas ao fluxo da rede. Segundo o blog oficial, esse recurso melhora a qualidade sem cálculo extra nem memória extra de acelerador, e a tabela é carregada do disco sob demanda na versão GGUF.

Fonte: <https://huggingface.co/blog/qwen4>

## Visão, formato GGUF, quantização e MTP

![Um ViT divide a imagem em patches 16 × 16 e junta grupos 2 × 2 em um token visual.](figuras/04-visao-formato-gguf-quantizacao-e-mtp.png)

_Um ViT divide a imagem em patches 16 × 16 e junta grupos 2 × 2 em um token visual._

O modelo aceita texto, imagem e vídeo como entrada e responde em texto. Na imagem, um ViT divide a figura em patches de 16 × 16 pixels e junta cada grupo de 2 × 2 patches em um único token visual, que entra no decoder de texto. Em vídeo, o processor amostra 2 quadros por segundo e agrupa os quadros em pares.

O GGUF é o formato de arquivo que o llama.cpp carrega. O repositório oficial publica três quantizações: Q4_K_M com 4 bits, Q6_K com 6 bits e Q8_0 com 8 bits. Quantizar significa guardar os pesos com menos bits. O arquivo fica menor e a velocidade costuma melhorar, em troca de alguma precisão. O repositório lista 32,9 GB para o Q4_K_M e 49 GB para o Q8_0.

O MTP (Multi-Token Prediction) é um rascunhador embutido no modelo. Ele propõe tokens à frente, e o modelo verifica esses rascunhos, o que é a decodificação especulativa. A opção `--spec-draft-n-max` define quantos tokens de rascunho são propostos por vez. O blog usou 3, e reporta 22% mais velocidade de geração em Apple Silicon M5 com o quant Q4.

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>

## Antes de começar

Você precisa de quatro coisas. A primeira é o llama.cpp instalado e acessível no PATH, o que permite rodar `llama-server` e `llama cli` de qualquer pasta. A segunda é Python com uma versão recente do transformers, usada no script do passo 4. A terceira é memória suficiente para o quant escolhido, já que o modelo inteiro precisa caber no equipamento. A quarta é espaço em disco para o arquivo GGUF e para o cache do Hugging Face.

No Windows, o instalador oficial do llama.cpp é o comando abaixo, executado no PowerShell. Em macOS e Linux, a documentação do projeto traz um instalador com curl. Depois da instalação, confirme que o comando `llama-server` é reconhecido no terminal.

```
irm https://llama.app/install.ps1 | iex
```

Fonte: <https://github.com/ggml-org/llama.cpp>

## Passo 1: baixar e servir o GGUF Q6_K

1. Abra um terminal e rode o comando abaixo. Resultado esperado: o llama-server baixa o GGUF quantizado do Hugging Face Hub na primeira execução e sobe o servidor com o arquivo de 6 bits.
2. Deixe este terminal aberto. Ele é o servidor, e os próximos passos usam outro terminal. Resultado esperado: o servidor fica aguardando requisições e não encerra sozinho.

```
llama-server -hf ggml-org/Qwen4-35B-A3B-GGUF:Q6_K
```

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>

## Passo 2: abrir o chat no terminal

1. Abra um segundo terminal, separado do servidor do passo 1.
2. Rode o comando abaixo com o mesmo identificador do Hugging Face usado no passo 1. Resultado esperado: o chat abre no terminal com o modelo de 6 bits, pronto para receber prompts de texto.

```
llama cli -hf ggml-org/Qwen4-35B-A3B-GGUF:Q6_K
```

Fonte: <https://huggingface.co/blog/qwen4>

## Passo 3: ativar MTP com 3 tokens de rascunho

1. Pare o servidor do passo 1 com Ctrl+C. Resultado esperado: o terminal volta ao prompt e a porta do servidor fica livre.
2. Suba o servidor de novo com o quant Q4_K_M e as opções de especulação abaixo. A opção `--spec-type draft-mtp` ativa o MTP, e `--spec-draft-n-max 3` define três tokens de rascunho. Resultado esperado: o servidor sobe com decodificação especulativa MTP usando o quant de 4 bits.
3. Lembre que o ganho de 22% do blog foi medido em Apple Silicon M5 com o quant Q4. Em outro hardware, o resultado muda, e o passo 6 mostra como medir o seu.

```
llama-server -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M --spec-type draft-mtp --spec-draft-n-max 3
```

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>

## Passo 4: criar o script multimodal.py

1. Crie o arquivo multimodal.py na pasta de trabalho e coloque as linhas abaixo no início. Elas importam as classes do transformers, carregam o processor do repositório huggingface/Qwen4-35B-A3B-processor e carregam o modelo Qwen/Qwen4-35B-A3B com distribuição automática entre os dispositivos. Resultado esperado: o arquivo existe com os imports e o carregamento do modelo e do processor.
2. Ao montar a mensagem de chat, o parâmetro reasoning_effort aceita os valores xhigh, high, low ou off. Use off para respostas diretas. Resultado esperado: a chamada ao template de chat aceita o valor sem erro.

```
from transformers import AutoModelForMultimodalLM, AutoProcessor
model_id = "Qwen/Qwen4-35B-A3B"
processor = AutoProcessor.from_pretrained( "huggingface/Qwen4-35B-A3B-processor" )
model = AutoModelForMultimodalLM.from_pretrained( model_id, device_map= "auto" )
```

Fonte: <https://huggingface.co/blog/qwen4>

## Passo 5: analisar uma imagem com reasoning off

1. Acrescente ao script a mensagem com a imagem por URL e o texto da pergunta, e passe a mensagem a apply_chat_template com reasoning_effort definido como off. A pergunta do exemplo é se os componentes desses remédios interagem entre si. Resultado esperado: o script imprime uma resposta textual sobre a interação entre os componentes dos remédios da imagem.
2. Entenda o caminho da imagem antes de rodar. O ViT divide a imagem em patches de 16 × 16, funde grupos de 2 × 2 em tokens visuais, e esses tokens entram no decoder junto com o texto. Com o raciocínio em off, a resposta sai direta, sem a etapa de pensamento. Resultado esperado: você consegue apontar, no seu script, onde a imagem é transformada em tokens.

```
messages = [ { "role" : "user" , "content" : [ { "type" : "image" , "image" : "https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/llama.cpp/pills.jpg" }, { "type" : "text" , "text" : "Do the components of these drugs interact with each other?" }, ], } ]
```

Fonte: <https://huggingface.co/blog/qwen4>

## Passo 6: testar tool calling com a função de temperatura

1. Defina a função get_current_temperature com os argumentos location e unit e uma docstring que descreve cada um, e passe-a no parâmetro tools do template de chat. Pergunte a temperatura em Paris. Resultado esperado: o modelo pede a chamada da função com cidade e unidade, em vez de responder diretamente.
2. Quando o modelo pedir a chamada, execute a função e adicione ao histórico a mensagem do assistente com a chamada e a mensagem do papel tool com o resultado. O conteúdo do resultado deve ser string. Resultado esperado: depois de receber o resultado, o modelo responde ao usuário com a temperatura de Paris. No exemplo, a função devolve 22 graus.

```
tool_call = { "name" : "get_current_temperature" , "arguments" : { "location" : "Paris, France" , "unit" : "celsius" }}
messages.append({ "role" : "assistant" , "tool_calls" : [{ "type" : "function" , "function" : tool_call}]})
messages.append({ "role" : "tool" , "content" : "22" }) # Note that the returned content is always a string!
```

Fonte: <https://huggingface.co/docs/transformers/chat_extras>

## Medir a velocidade com llama-bench

1. Rode o llama-bench com as opções abaixo. Troque o caminho do exemplo pelo caminho do seu arquivo GGUF. A opção -p mede o processamento do prompt, e -n mede a geração de tokens, com 128, 256 e 512 tokens. Resultado esperado: uma tabela com tokens por segundo, a média e o desvio padrão de cada tamanho de geração.
2. Compare o número de tokens por segundo de geração com o ganho de 22% do blog. Faça a comparação no mesmo hardware e com o mesmo quant, porque o blog mediu em Apple Silicon M5 com o Q4. Resultado esperado: você tem um número seu para decidir se o MTP compensa na sua máquina.

```
./llama-bench -m models/7B/ggml-model-q4_0.gguf -p 0 -n 128,256,512
```

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md>

## Exemplo completo: da pergunta à função

Imagine que você envia a pergunta sobre a temperatura em Paris. O template de chat recebe a mensagem do usuário e a lista de ferramentas, e o modelo decide que precisa da função. Ele não executa nada: responde com uma chamada contendo o nome get_current_temperature e os argumentos location igual a Paris, France e unit igual a celsius. Ele inferiu a França a partir de Paris e escolheu Celsius.

Seu script então executa a função get_current_temperature, que no exemplo devolve 22.0. O resultado entra no histórico como mensagem do papel tool, com conteúdo em string. Quando o template é aplicado de novo, o modelo lê a chamada e o resultado, e gera a resposta ao usuário. No exemplo do guia, a resposta é que a temperatura em Paris, na França, é de 22°C.

O mesmo fluxo vale para a análise de imagem do passo 5. Você troca a função pelo modelo visual: a imagem vira tokens, a pergunta vai junto, e a resposta sai em texto. Quando o raciocínio está em off, a resposta é direta. Quando ele está em high, que é o padrão, o modelo pode pensar antes de responder.

Fonte: <https://huggingface.co/docs/transformers/chat_extras>

## Teste de pronto

- [ ] O terminal do passo 1 mostra o servidor iniciado com o GGUF de 6 bits, sem erro de carregamento.
- [ ] O chat do passo 2 aceita um prompt de texto e responde no próprio terminal.
- [ ] O servidor do passo 3 sobe com o quant Q4_K_M e com as opções draft-mtp e draft n-max 3.
- [ ] O multimodal.py carrega o modelo e o processor e imprime uma resposta textual sobre a imagem, com reasoning_effort em off.
- [ ] A chamada de Paris leva o modelo a pedir get_current_temperature, e a resposta final cita o valor devolvido pela função, 22.
- [ ] O llama-bench imprime tokens por segundo com média e desvio padrão para 128, 256 e 512 tokens de geração.

## Erros comuns e cuidados

- Build do llama.cpp: o modelo precisa de um build com suporte à arquitetura qwen4_moe. O repositório GGUF indica o pull request https://github.com/ggml-org/llama.cpp/pull/33626. Se o servidor não reconhecer o modelo, confira a versão do binário antes de procurar outro problema.
- Trocar o quant muda o identificador: use Q6_K nos passos 1 e 2, e Q4_K_M no passo 3. Misturar os dois gera uma comparação que não serve para medir o MTP.
- Espaço em disco: o repositório lista 32,9 GB para o Q4_K_M e 49 GB para o Q8_0. Some o tamanho do arquivo escolhido ao espaço do cache do Hugging Face antes de baixar.
- O número de 22% é do blog: foi medido em Apple Silicon M5 com o quant Q4. Trate-o como referência, e meça no seu equipamento antes de decidir.
- Reasoning effort: os níveis são xhigh, high, low e off, e o padrão é high. Com off a resposta sai direta, sem a etapa de raciocínio, o que é bom para perguntas simples e ruim para tarefas que exigem análise.
- Tool calling: o modelo apenas pede a chamada. Quem executa a função é o seu script, e o resultado precisa voltar ao histórico como string.

Fonte: <https://huggingface.co/blog/qwen4>

## Glossário

- MoE (Mixture-of-Experts): arquitetura em que cada token passa só por alguns especialistas da rede, e não por todos.
- Parâmetros ativos: os parâmetros usados para processar um token. No Qwen4-35B-A3B são cerca de 3,8 bilhões.
- Quantização: guardar os pesos do modelo com menos bits, o que deixa o arquivo menor e costuma custar um pouco de precisão.
- GGUF: formato de arquivo de modelos lido pelo llama.cpp.
- MTP (Multi-Token Prediction): camada que propõe tokens de rascunho à frente, para o modelo verificar.
- Decodificação especulativa: técnica que gera rascunhos de tokens e os valida, acelerando a geração quando o rascunho é aceito.
- Tool calling: capacidade de o modelo pedir a execução de uma função, informando o nome e os argumentos.
- Reasoning effort: nível de raciocínio antes da resposta, de xhigh até off.
- Patch: bloco de 16 × 16 pixels da imagem, que o ViT transforma em vetor.
- Token visual: unidade que representa um grupo 2 × 2 de patches e entra no decoder de texto.
- llama-bench: ferramenta do llama.cpp que mede tokens por segundo na geração e no processamento do prompt.
- Hugging Face Hub: repositório online de modelos onde os arquivos GGUF e os processors são baixados.

## Plano de 7 dias

- Dia 1: instale o llama.cpp, confirme o llama-server no PATH e verifique Python com transformers e o espaço em disco.
- Dia 2: faça o passo 1 e sirva o GGUF Q6_K com llama-server.
- Dia 3: faça o passo 2 e converse com o modelo no chat do terminal.
- Dia 4: faça o passo 3 e suba o servidor com Q4_K_M e MTP com três tokens de rascunho.
- Dia 5: faça o passo 4 e o passo 5, criando o multimodal.py e analisando uma imagem com reasoning off.
- Dia 6: faça o passo 6 e teste o tool calling com a função de temperatura.
- Dia 7: faça a medição com llama-bench e confira cada item do teste de pronto.

## Para onde ir depois

- Leia o blog oficial do Qwen4 no Hugging Face para a visão completa da arquitetura e dos exemplos de transformers: https://huggingface.co/blog/qwen4
- Consulte a página do modelo Qwen/Qwen4-35B-A3B, com os parâmetros de amostragem recomendados para o modo de pensamento e para o modo sem pensamento: https://huggingface.co/Qwen/Qwen4-35B-A3B
- Compare o Q6_K com o Q8_0, que ocupa 49 GB, e veja se a diferença de velocidade e de qualidade vale o espaço extra no seu equipamento.
- Leia o README do llama-bench para outras opções de medição: https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md
- Leia o guia de tool use do transformers para usar funções mais complexas, com argumentos e respostas estruturadas: https://huggingface.co/docs/transformers/chat_extras

## Além do vídeo

- Entrada de vídeo no modelo, que exige torchcodec e ffmpeg instalados, com amostragem de 2 quadros por segundo.
- Execução com MLX, oMLX e mlx-lm em Apple Silicon, incluindo kernels Metal para QSA e a opção de offload do PLE para o SSD.
- Servidores de produção com vLLM e SGLang, com receitas para GPU NVIDIA H200 e decodificação MTP com dois tokens de rascunho.
- Ajuste fino com TRL e AsyncGRPOTrainer para triagem de alertas de segurança, executado em Hugging Face Jobs.
- Demonstrações do modelo com o agente de código Pi e com skills de geração de slides e animações.
