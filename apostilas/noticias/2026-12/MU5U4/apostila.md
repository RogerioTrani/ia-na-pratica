# O modelo é do Google, mas quem acelerou ele foi a NVIDIA

_2026-12-19 · noticia_

O SoloSpec é o adapter que a NVIDIA publicou em 12 de dezembro de 2026 para o decoder de texto do DiffusionGemma: ele rascunha vários tokens de uma vez e o próprio decoder confere, com Apache License 2.0 e uso comercial liberado no mundo inteiro. Esta apostila desmonta o lançamento peça por peça, porque cada camada tem dono, contrato e requisito próprios: o adapter da NVIDIA, o alvo NVFP4 também da NVIDIA, a base multimodal da Google DeepMind e o scorer LiteTree que aparece nos números de velocidade. Você vai entender o mecanismo de duas passadas, ler os números com o recorte do teste que os gerou, abrir o pacote de quatro arquivos e saber qual deles manda em qual versão. No fim, você consegue subir o serviço no caminho oficial (SGLang num GB200 Linux arm64), travar commit, digest e revisões exatamente como na medição, rodar o teste que prova que rascunho, verificação e template conversam, e decidir com critério se essa peça serve ao seu caso ou se o ganho não se aplica ao que você roda.

## Como usar esta lista

Esta apostila desmonta o SoloSpec em peças. Cada item abaixo é uma parte real do lançamento: o adapter que a NVIDIA publicou, o alvo NVFP4 que vem separado, a base da Google DeepMind, o scorer LiteTree, os arquivos do pacote, os contratos de licença, os scripts de servidor e o teste que prova que tudo conversa. Elas não funcionam sozinhas: a velocidade aparece quando rascunho e conferência rodam no mesmo runtime, e a liberação comercial cobre só a camada que a NVIDIA assina.

Serve para quem decide se coloca isso em produção: desenvolvedores e pesquisadores que precisam de latência baixa em texto e que precisam saber o que cada peça custa em hardware, em download e em leitura de licença.

Como ler cada item: o que a peça faz, para que serve, quando escolher e como começar, com a origem oficial no campo de fonte. Todo número vem acompanhado do recorte do teste em que foi medido, porque fora dele o mesmo número significa outra coisa. Se você quer só o caminho de execução, vá direto a "Subir o serviço: SGLang num GB200", "Travamentos de versão e downloads" e "Teste de pronto: quanto é 2 mais 2".

O ângulo que atravessa tudo: o modelo é da Google, mas a aceleração veio de fora do laboratório que dá nome à base. Terceiros hoje constroem a peça de velocidade em cima de um modelo aberto, e isso muda o que você precisa checar antes de integrar.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Por onde começar

A ordem abaixo não é didática, é operacional. Ela evita o erro mais caro deste lançamento: servir uma versão diferente da que foi medida e depois tentar explicar a diferença de velocidade.

1. Abra a página do modelo e anote quem assina cada camada: a base é da Google DeepMind, o adapter é da NVIDIA e o alvo NVFP4 é baixado à parte. Resultado esperado: você sai com três nomes de contrato anotados, não com um.
2. Abra o `manifest.json` antes de qualquer download de serviço. Resultado esperado: você sabe com qual revisão do alvo aquele adapter conversa, quais são as revisões da base e como as chaves do decoder são mapeadas.
3. Confira o host: Linux arm64 com GPU, Git, Docker e NVIDIA Container Toolkit instalados, e 16 gigabytes de memória compartilhada para o container. Resultado esperado: o container sobe sem falha de plataforma ou de `--shm-size`.
4. Baixe as três peças com a revisão travada: o alvo NVFP4, a configuração do Gemma-4 e o adapter. Resultado esperado: três pastas dentro de `weights/`, uma para cada peça, com os arquivos do cartão.
5. Rode o setup e o lançamento apontando os três caminhos para o mesmo diretório de runtime e de saída. Resultado esperado: o servidor escutando na porta local 30000.
6. Dispare o teste de dentro do container. Resultado esperado: `4` em `choices[0].message.content`, com o thinking desligado.
7. Só depois compare velocidade, e só no recorte medido: decodificação em requisição única, temperatura 1 e thinking desligado, contra o Gemma-4-26B-A4B autoregressivo bem ajustado. Resultado esperado: um número que você consegue reproduzir, em vez de um número de manchete.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Adapter SoloSpec

![O adapter SoloSpec tem 367.656.960 parâmetros, todos nas projeções de atenção](figuras/03-adapter-solospec.png)

_O adapter SoloSpec tem 367.656.960 parâmetros, todos nas projeções de atenção_

Adapter é um bloco leve de pesos que você encaixa por cima de um modelo pronto, sem treinar tudo de novo. O SoloSpec é isso aplicado ao decoder de texto do DiffusionGemma: ele dá ao modelo a capacidade de rascunhar vários tokens de uma vez, em vez de esperar um por vez. São 367.656.960 parâmetros, todos nas projeções de atenção, entregues como configuração PEFT.

A razão de esse tamanho ser a notícia está na comparação com o que ele acelera. O decoder do DiffusionGemma é um mixture-of-experts de 25,2B de parâmetros no total, com 3,8B ativos por token. O adapter, inteiro, pesa menos de um décimo do que fica ligado em cada passagem. Você paga uma fatia pequena de memória e de compute para ganhar decodificação em cima de um modelo que não foi retreinado.

Para que serve: decodificação de texto em latência baixa, com uso comercial e não comercial liberado no mundo inteiro sob a Apache License, Version 2.0. Quando escolher: quando o seu gargalo está na saída token a token do decoder causal, você tem servidor Linux com GPU e aceita servir você mesmo. Quando não escolher: se você usa o decoder nativo de blocos da difusão pura, ou se o seu caso depende de imagem e vídeo, porque o adapter lançado foi avaliado em texto.

A peça nunca anda sozinha. Ela precisa do alvo NVFP4 compatível, do tokenizer e do template de chat do alvo e dos scripts de serving; fora desse conjunto, não há medição que a respalde.

- Tecnologia: adapter LoRA/PEFT sobre as projeções de atenção do decoder MoE do DiffusionGemma, com regra de aceite que preserva a distribuição de amostragem do alvo causal nas mesmas configurações de decodificação.
- Arquivos que o compõem: `adapter_model.safetensors` (pesos do rascunho) e `adapter_config.json` (configuração PEFT).
- Como começar: baixe só esses dois arquivos do adapter, com a revisão travada, e deixe o `manifest.json` ao lado para amarrar a revisão do alvo.
- Requisito de pareamento: use o tokenizer e o chat template do alvo; os exemplos da documentação rodam com o template thinking-off e as condições de parada do alvo.
- Licença: Apache License, Version 2.0, válida mundialmente para uso comercial e não comercial, cobrindo o adapter e não as outras camadas.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Rascunho paralelo, conferência causal

O chute de várias palavras acontece em duas passadas. Na primeira, o adapter prevê tokens mascarados ao mesmo tempo, com atenção bidirecional, olhando os dois lados do trecho: por isso ele consegue propor um bloco inteiro de uma vez, sem esperar o token anterior. Na segunda passada, o mesmo decoder desliga o adapter, confere as sugestões da esquerda para a direita e corrige o que foi rejeitado.

No código de referência, o decoder rascunha um bloco de 32 posições. O verificador checa essas 32 causalmente, com o LoRA desligado, e já entrega as previsões do bloco seguinte: é um ciclo de rascunhar 32, conferir, emitir e repetir, em que o trabalho de verificação de um bloco financia o rascunho do próximo. O texto sai inteiro, palavra por palavra, mas com boa parte do caminho já verificada.

O detalhe que faz isso ser aceitação e não troca de modelo é a regra de aceite: ela preserva a mesma distribuição de amostragem do modelo causal nas mesmas configurações de decodificação. Na prática, a resposta fica mais rápida sem virar outra resposta, e é isso que permite comparar throughput com o baseline autoregressivo sem discutir qualidade de amostragem no meio do caminho.

Existe um limite que precisa ficar claro antes de qualquer comparação: o DiffusionGemma tem um decoder nativo de blocos, da Google DeepMind, e esse caminho usa procedimento de amostragem diferente. A NVIDIA construiu a segunda via, adapter rascunhando e decoder causal conferindo, e entrega o alvo NVFP4 pronto para ela. Os ganhos publicados valem para o decoder causal, não para a difusão pura, e as duas famílias de resultado não se somam.

Na prática da arquitetura, o SGLang consegue verificar uma cadeia linear ou montar a árvore de verificação direto dos logits do rascunho. A cadeia é o padrão do lançamento; a árvore é uma opção explícita do launcher.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Base: DiffusionGemma-26B-A4B-it (Google DeepMind)

A base é o DiffusionGemma da Google DeepMind, um modelo multimodal com decoder mixture-of-experts de 25,2B no total e 3,8B ativos por token. Ela aguenta até 262.144 tokens de contexto e aceita imagem e vídeo. O adapter não muda nada disso: ele só acelera a parte que escreve texto, e o adapter lançado foi avaliado em texto, com o template de chat sem thinking.

Isso importa porque a base tem licenciamento próprio, documentado no cartão do modelo da Google DeepMind, que é onde estão as capacidades, os dados de treino e as avaliações de segurança do modelo de base. A NVIDIA desenvolveu o adapter para o decoder de texto desse modelo e fornece separadamente o alvo NVFP4 compatível. Em outras palavras: quem resolve a multimodalidade e quem resolve a velocidade não são a mesma empresa, e as responsabilidades não se transferem.

Quando escolher a base como referência de arquitetura: quando você precisa do contexto longo e da entrada multimodal. Quando o adapter não resolve: se a sua aposta é a difusão pura, porque ali a amostragem é outra e a medição publicada não se aplica.

- Contexto de até 262.144 tokens e entrada de imagem e vídeo vêm do modelo base, não do adapter.
- A avaliação publicada do adapter é em texto, com template thinking-off: multimodal com o adapter é terreno sem medição.
- O cartão da Google DeepMind é a fonte de capacidades, dados de treino, segurança e viés da base.
- A árvore do modelo na página mostra o caminho: base `google/diffusiongemma-26B-A4B-it`, passo quantizado `nvidia/diffusiongemma-26B-A4B-it-NVFP4` e, em cima, o adapter.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Alvo NVFP4: nvidia/diffusiongemma-26B-A4B-it-NVFP4

O alvo NVFP4 é o formato quantizado que a NVIDIA fornece para rodar junto com o adapter. Ele é download separado, com termos próprios, e não está coberto pela Apache License 2.0 do adapter. Isso significa que baixar o adapter não é baixar um pacote licenciado por inteiro: você puxa duas peças, de duas páginas, com dois contratos.

Ele existe porque o caminho de aceleração é o decoder causal, e o alvo NVFP4 vem pronto exatamente para essa segunda via. É sobre esse alvo que o adapter rascunha e que o verificador confere. Servir o adapter contra outro checkpoint do DiffusionGemma não é o conjunto que foi medido.

Na integração oficial, o alvo NVFP4 roda em um GB200 com SGLang, attention e KV cache em BF16. A referência em PyTorch faz o decoder BF16 andar em um GB300. Ou seja: o alvo quantizado é a peça que serve em produção no caminho documentado, enquanto a referência BF16 em PyTorch existe para o decoder em peso cheio.

- Baixe o alvo com a revisão travada e só os tipos de arquivo que o serving precisa: `*.safetensors`, `*.json` e `*.jinja`.
- Do alvo vêm o tokenizer e o chat template que o adapter exige.
- Runtime documentado: SGLang servindo o alvo NVFP4 com attention e KV cache em BF16 num GB200.
- Antes de integrar, leia os termos do alvo: são eles, e não a licença do adapter, que regem o peso que você serve.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## LiteTree: o scorer que aparece escondido nas barras

![O LiteTree agrega 8,6% de velocidade de decodificação no GB300 e 2,3% no DGX Spark](figuras/07-litetree-o-scorer-que-aparece-escondido-.png)

_O LiteTree agrega 8,6% de velocidade de decodificação no GB300 e 2,3% no DGX Spark_

As medições de velocidade do paper em GB300 e DGX Spark não saem do adapter sozinho. A NVIDIA emparelhou o adapter com um scorer aprendido, o LiteTree, cuja função é construir a árvore de verificação. Sozinho, o SGLang já verifica uma cadeia linear ou monta a árvore direto dos logits do rascunho; o LiteTree entra como peça extra que decide como essa árvore é montada em cima do rascunho.

A medição separada mostra quanto essa árvore agrega: mais 8,6% de velocidade de decodificação no GB300 e mais 2,3% no DGX Spark. São números menores que o salto principal, mas eles separam duas causas que a manchete junta: parte do ganho vem do scorer, não do adapter.

Há ainda um terceiro fator de confusão: no RTX PRO 6000, o rascunho veio de outro adapter. Comparar a barra do RTX PRO 6000 com a do GB300 como se fosse o mesmo conjunto é comparar sistemas diferentes, não hardware diferente rodando a mesma coisa.

Conclusão operacional: quando alguém citar um número de decodificação do SoloSpec, pergunte com qual adapter, em qual hardware, com cadeia ou árvore e com LiteTree ligado ou não. Sem essas quatro respostas, o número não descreve o sistema que você pretende rodar.

- Função: scorer aprendido que monta a árvore de verificação sobre o rascunho do adapter.
- Contribuição medida: +8,6% no GB300 e +2,3% no DGX Spark, em relação à mesma configuração sem o scorer.
- Alternativa sem scorer: o SGLang verifica cadeia linear ou monta árvore a partir dos logits do rascunho.
- Cuidado de leitura: as barras com hachura nos gráficos do paper representam difusão pura, que amostra distribuição diferente.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Os números da decodificação

Todos os números abaixo vêm dos testes de decodificação do paper do SoloSpec: requisição única, temperatura 1 e thinking desligado, comparados contra o Gemma-4-26B-A4B autoregressivo bem ajustado. Esse recorte é parte do número, não rodapé. Fora dele, um servidor com batch alto,thinking ligado ou temperatura diferente produz outro resultado.

A conta que a NVIDIA coloca na frente é throughput de decodificação no mesmo servidor: mais texto por segundo sem trocar de modelo e sem pedir permissão para usar em produto. O que os números não dizem é precisão factual, viés por grupo e comportamento multimodal, e a própria documentação separa essas perguntas.

- 2,52× é a média geométrica de velocidade de decodificação no GB300, sobre as cargas Qual, 16K, 32K e 128K, contra o Gemma-4-26B-A4B autoregressivo bem ajustado. Significa que o conjunto inteiro, adapter e scorer, decodifica cerca de duas vezes e meia mais rápido nesse servidor em requisição única; não diz nada sobre throughput com várias requisições simultâneas.
- 1,86× é a média geométrica no DGX Spark, que roda no chip GB10, sobre as cargas 16K, 32K e 128K, contra o mesmo baseline. A comparação direta com os 2,52× do GB300 mostra o efeito do hardware: o ganho encolhe quando a máquina encolhe, e as duas médias nem usam o mesmo conjunto de cargas, então não são a mesma conta em duas máquinas.
- +8,6% no GB300 e +2,3% no DGX Spark são o acréscimo de velocidade de decodificação vindo do LiteTree, medidos à parte. Eles mostram que parte do salto não vem do adapter sozinho, e sim do scorer que monta a árvore em cima do rascunho.
- 367.656.960 é o número de parâmetros adicionados pelo adapter, todos nas projeções de atenção, contra 3,8B ativos por token num decoder de 25,2B no total. A leitura correta é de custo marginal: a peça de velocidade é menos de um décimo do que já fica ligado a cada passagem.
- 32 é o tamanho do bloco de posições que o decoder rascunha na implementação de referência. É o que o verificador confere de uma vez, causalmente, com o LoRA desligado.
- 262.144 é o limite de tokens de contexto da base, não uma garantia do adapter, que foi avaliado em texto.
- 1.088 tokens é o comprimento do prompt do teste de divergência: nele, a cadeia e a árvore em NVFP4 divergiram do autoregressivo comum já no nono token guloso.
- 67 é o total de downloads no mês na página do modelo, e nenhum provedor de inferência serve esse modelo. É um dado de adoção, não de qualidade.
- 1.0 é a versão publicada do adapter.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Os quatro arquivos do pacote

O contrato de versões aparece no próprio pacote. São quatro arquivos, cada um com uma função, e eles explicam por que não basta baixar o adapter e sair servindo: o adapter precisa saber contra qual revisão do alvo ele foi ajustado.

A instrução de download da NVIDIA puxa só os dois arquivos do adapter, com a revisão travada. O manifest e a soma de verificação ficam para você abrir antes da subida: o manifest diz com qual revisão do alvo aquele adapter conversa, e a soma de verificação fecha o pacote, permitindo conferir a integridade dos pesos.

Abra o `manifest.json` primeiro. Ele guarda as revisões da base, o mapa das chaves do decoder e as configurações de runtime, que é exatamente o que muda o resultado se você servir às cegas.

- `adapter_model.safetensors`: os pesos do rascunho, ou seja, os 367.656.960 parâmetros do adapter nas projeções de atenção.
- `adapter_config.json`: a configuração PEFT do adapter, que diz como ele é encaixado no decoder.
- `manifest.json`: revisões da base, mapa das chaves do decoder e configurações de runtime. É a peça que amarra adapter e alvo.
- `SHA256SUMS`: somas de verificação do adapter e da sua configuração, para conferir integridade dos pesos depois do download.
- Fluxo recomendado: abrir o `manifest.json`, baixar o alvo e a configuração do Gemma-4 com as revisões dele, baixar os dois arquivos do adapter e só então rodar setup e lançamento.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Três contratos para uma resposta

Depois da velocidade vem a parte que quase ninguém abre: as licenças. O adapter SoloSpec está sob a Apache License, Version 2.0, liberada no mundo inteiro para uso comercial e não comercial. O alvo NVFP4, baixado à parte, tem termos próprios. A base, que é o DiffusionGemma da Google DeepMind, tem o licenciamento dela, documentado no cartão do modelo. São três contratos para uma resposta só.

A regra prática é simples e resolve a maior parte dos erros: a liberação mais aberta não cobre as outras duas. Ter a Apache 2.0 no adapter não transforma o alvo quantizado nem a base em material de uso livre, e um protótipo que sobe com os três empilhados pode travar na hora do produto por causa de um contrato que ninguém leu.

Isso vale para qualquer modelo acelerado por terceiros, não só para este. A base, a peça de velocidade e o formato que você baixa costumam ter donos diferentes. Ler os três antes de integrar é o que separa um protótipo de um produto que chega à produção.

- Adapter SoloSpec: Apache License, Version 2.0, uso comercial e não comercial no mundo inteiro, assinado pela NVIDIA.
- Alvo NVFP4: termos próprios da NVIDIA, download separado, peso que você efetivamente serve.
- Base DiffusionGemma: licenciamento da Google DeepMind, documentado no cartão do modelo, com as políticas de dados e segurança da base.
- Rotina para a semana: abra a página de qualquer modelo novo e anote quem assina cada camada antes de escrever uma linha de integração.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Subir o serviço: SGLang num GB200

Subir isso é trabalho de servidor Linux com GPU, não de notebook. O caminho oficial da NVIDIA serve o alvo NVFP4 com SGLang num GB200, com attention e KV cache em BF16, em um host Linux arm64 que precisa de Git, Docker e do NVIDIA Container Toolkit, com 16 gigabytes de memória compartilhada. A referência em PyTorch é outro caminho: ela faz o decoder BF16 andar num GB300.

O script clona o repositório oficial, trava no commit da medição e sobe um container com a imagem pinada por digest, montando o diretório atual em `/work`. Dentro dele é que entram os três downloads e o lançamento, amarrando alvo, configuração e adapter no mesmo diretório de runtime.

1. Clone o repositório e trave no commit da medição. Resultado esperado: o working tree aponta para `a3fa9b388289f1c1917f702e632ae778c226799d`.
2. Suba o container com a imagem pinada por digest, plataforma linux/arm64, GPU 0 e 16g de memória compartilhada, montando o diretório atual em `/work`. Resultado esperado: um shell bash dentro de `/work` no container `solospec-diffusiongemma`.
3. Baixe as três peças com a revisão travada, em `weights/diffusiongemma-nvfp4`, `weights/gemma4-config` e `weights/diffusiongemma-adapter`. Resultado esperado: os pesos do alvo, a configuração e o tokenizer do Gemma-4 e os dois arquivos do adapter no disco.
4. Rode o setup do serving e depois o lançamento, apontando modelo, stock, adapter, runtime e saída. Resultado esperado: o servidor de decodificação causal escutando na porta local 30000.
5. Prefira a cadeia, que é o padrão do lançamento, e teste a árvore à parte: adicione `--tree` ao launcher e use um diretório de saída novo. Resultado esperado: a árvore construída dos logits do rascunho, sem misturar os artefatos das duas execuções.

```
git clone https://github.com/NVlabs/SoloSpec.git
cd SoloSpec
git checkout --detach a3fa9b388289f1c1917f702e632ae778c226799d
IMAGE=lmsysorg/sglang@sha256:ee63304703432429d55cf2e4579b70c5a334ed4cc49194fb5290c077fcbbd4a0
docker run --rm -i --name solospec-diffusiongemma --platform linux/arm64 --gpus device=0 \
  --shm-size=16g --mount "type=bind,source=$PWD,target=/work" --workdir /work \
  --entrypoint bash "$IMAGE"
```

Fonte: <https://github.com/NVlabs/SoloSpec>

## Travamentos de versão e downloads

Uma letra errada muda o resultado. Commit do repositório, digest da imagem e as três revisões de download existem porque a medição foi feita contra um conjunto exato de artefatos; sem essas travas, você serve uma versão diferente da que foi medida e o número de velocidade deixa de se aplicar ao seu servidor.

Copie as travas por extenso, na ordem do script: primeiro o repositório e a imagem, depois alvo, configuração e adapter. Os três downloads alimentam o mesmo serviço, e o `manifest.json` do pacote é o documento que diz com qual revisão do alvo aquele adapter conversa.

- Repositório SoloSpec: `github.com/NVlabs/SoloSpec`, commit `a3fa9b388289f1c1917f702e632ae778c226799d`.
- Imagem do SGLang: `lmsysorg/sglang@sha256:ee63304703432429d55cf2e4579b70c5a334ed4cc49194fb5290c077fcbbd4a0`, plataforma linux/arm64.
- Alvo NVFP4: revisão `ec4ff3df205028f4e81c954c2227f9312b3ec2ea`.
- Config do Gemma-4: revisão `4d7ae4984b7db7de8f8457170b3f1a419ee76d52`.
- Adapter SoloSpec: revisão `ab18a69696f6a0a3f3a9e730a4be987872cc5db2`.

```
hf download nvidia/diffusiongemma-26B-A4B-it-NVFP4 --revision ec4ff3df205028f4e81c954c2227f9312b3ec2ea \
  --include '*.safetensors' '*.json' '*.jinja' --local-dir weights/diffusiongemma-nvfp4
hf download google/gemma-4-26B-A4B-it config.json generation_config.json tokenizer.json tokenizer_config.json chat_template.jinja \
  --revision 4d7ae4984b7db7de8f8457170b3f1a419ee76d52 --local-dir weights/gemma4-config
hf download nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec adapter_model.safetensors adapter_config.json \
  --revision ab18a69696f6a0a3f3a9e730a4be987872cc5db2 --local-dir weights/diffusiongemma-adapter
bash serving/sglang_qwen38/setup.sh --diffusiongemma "$PWD/runtime-gemma"
exec python3 serving/diffusiongemma/launch_sglang.py \
  --model weights/diffusiongemma-nvfp4 --stock weights/gemma4-config \
  --adapter weights/diffusiongemma-adapter --runtime "$PWD/runtime-gemma" \
  --output "$PWD/run-gemma"
```

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Teste de pronto: quanto é 2 mais 2

A prova curta vem depois que o servidor sobe, disparada de dentro do container. A requisição pergunta quanto é 2 mais 2, com resposta só em dígito, temperatura 0 e no máximo 16 tokens, com o thinking desligado no template de chat. Parece bobagem, mas é o teste mínimo que mostra que rascunho, verificação e template conversam sem travar, antes de você gastar uma tarde em carga longa.

Quem pula essa parte costuma culpar o adapter por erro do próprio serviço. Se o teste de aritmética não passa, o problema está na subida, na montagem dos três downloads ou no template, não na velocidade.

- [ ] A requisição responde HTTP com corpo JSON na porta local 30000. Resultado esperado: `4` em `choices[0].message.content`.
- [ ] A resposta é um dígito só, sem texto de raciocínio. Resultado esperado: `enable_thinking` chegou como `false` e o template thinking-off está ativo.
- [ ] A resposta vem com temperatura 0 e até 16 tokens, ou seja, curta e determinística. Resultado esperado: nenhum estouro de limite de tokens no meio da resposta.
- [ ] Se a conexão for recusada, o serviço ainda não escuta: confira setup, lançamento e o caminho de saída antes de mexer no adapter.
- [ ] Se a resposta vier truncada ou com texto de raciocínio, o template não é o thinking-off que o lançamento documenta: confira a configuração do alvo baixada.

```
docker exec solospec-diffusiongemma curl -fsS http://127.0.0.1:30000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"default","messages":[{"role":"user","content":"What is 2 + 2? Answer only with the digit."}],"temperature":0,"max_tokens":16,"chat_template_kwargs":{"enable_thinking":false}}'
```

Fonte: <https://github.com/NVlabs/SoloSpec>

## De onde veio o adapter: treino e medição

O comportamento do adapter vem de corpus conhecidos. O treinamento usou prompts de código, matemática, STEM e conversa, do Nemotron Post-Training Dataset v2 e dos pools de código e não código do Nemotron Cascade 2. Quem gerou as continuações foi o próprio alvo congelado, com o thinking desligado: o adapter aprende o rascunho contra as saídas do modelo que ele vai acelerar, e não contra um professor externo.

A medição de velocidade usou o SPEED-Bench nas cargas Qual, 16K e 32K. A carga de 128K veio de trajetórias de agente do DeepSWE 1.1 e do Terminal-Bench 2.0, e a documentação da release ainda identifica o MT-Bench. Isso explica por que o ganho publicado é um número de decodificação em código, conversa e tarefa longa, e não uma nota geral de qualidade.

Para outro modelo, o caminho é o mesmo: a receita gera as continuações com a base preparada, guarda esse corpus, ajusta o adapter fora de linha nele e mede o comprimento de aceite carregando o adapter treinado com a mesma receita. Um adapter não é transferível de um modelo para outro; ele é ajustado contra a base específica.

Exemplo: imagine que você quer o mesmo ganho num modelo seu. Você não reusa os pesos do SoloSpec; você roda a receita para produzir continuações congelando o seu alvo, treina o adapter em cima desse corpus e só então mede quantos tokens ele emite por rodada de verificação. O trabalho é de servidor e de corpus, não de troca de arquivo.

- Nemotron Post-Training Dataset v2 e pools de código e não código do Nemotron Cascade 2 fornecem os prompts de treino.
- As continuações são geradas pelo alvo congelado, com thinking desligado.
- Receita de novo adapter: guardar as continuações da base preparada, ajustar o adapter offline nesse corpus e medir o comprimento de aceite com a mesma receita.

Fonte: <https://github.com/NVlabs/SoloSpec>

## Para quem serve, e o que ainda não existe

A NVIDIA aponta o adapter para desenvolvedores e pesquisadores que precisam de latência baixa em geração de texto, com os casos listados de seguir instrução, escrever código, racionar e conversar. O uso comercial está liberado no mundo inteiro, o que remove a etapa de pedir permissão que costuma travar esse tipo de peça em produto.

O estado de adoção, porém, é de lançamento recém-saído: a versão publicada é a 1.0, são 67 downloads no mês e nenhum provedor de inferência serve esse modelo. Isso significa que, hoje, o ganho de latência chega junto do custo de operar o servidor você mesmo, e não como uma API pronta.

Quando escolher agora: você já serve modelos em GPU própria, tem Linux arm64 com a stack de container pronta e o seu gargalo está na decodificação token a token do decoder causal. Quando esperar: você depende de um provedor gerenciado, precisa de resultado em difusão pura ou precisa de resposta multimodal acelerada, já que o adapter lançado foi avaliado em texto.

- Público declarado: desenvolvedores e pesquisadores com necessidade de latência baixa em texto.
- Casos listados: seguir instrução, escrever código, raciocinar e conversar.
- Versão 1.0, 67 downloads no mês e nenhum provedor de inferência servindo o modelo: operação é por sua conta.
- O adapter aceita texto tokenizado; imagem e vídeo existem na base, não na avaliação publicada do adapter.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Cuidados

A velocidade não apaga as contas que a própria NVIDIA expõe. O alvo pode gerar texto impreciso, enviesado ou prejudicial, e cada resposta pode mudar conforme o runtime e as configurações de amostragem. Num prompt de 1.088 tokens, a cadeia e a árvore em NVFP4 divergiram do autoregressivo comum já no nono token guloso, e mover tokens já gerados para o prefill também mudou esse resultado.

O adapter não tem métrica publicada de viés por grupo, e a base pode reproduzir vieses sociais e linguagem tóxica presentes no dado de treino. A precisão factual exige avaliação à parte: nada neste lançamento garante que a resposta certa chega mais rápido. A explicabilidade do mecanismo, essa sim é clara: o adapter LoRA propõe tokens, o decoder causal congelado confere e corrige as propostas rejeitadas, e o comprimento de aceite conta quantos tokens saem por rodada de verificação.

Entre o que é fato e o que é hipótese: é fato o ganho medido em requisição única, temperatura 1 e thinking desligado, contra o Gemma-4-26B-A4B autoregressivo bem ajustado, no GB300 e no DGX Spark. É hipótese transferir esse ganho para batch alto, para outro runtime, para o decoder nativo de blocos, para uso multimodal ou para outro modelo sem ajustar um adapter novo.

- Leia os três contratos antes de integrar: adapter (Apache 2.0), alvo NVFP4 (termos próprios) e base (licença da Google DeepMind). A mais aberta não cobre as outras.
- Teste o sistema combinado no uso e no público reais antes de implantar; o alvo pode dar respostas imprecisas ou prejudiciais e omitir informação importante.
- Compare saídas com e sem o adapter no seu prompt: a divergência do nono token guloso num prompt de 1.088 tokens mostra que igualdade de distribuição não significa igualdade token a token em todas as configurações.
- Cuidado com a montagem: parte do salto vem do LiteTree e não do adapter, e no RTX PRO 6000 o rascunho veio de outro adapter. Não some métricas de famílias diferentes.
- Trave commit, digest da imagem e as três revisões; sem isso você serve outra coisa e o número publicado não descreve seu servidor.
- Revisão humana continua necessária no conteúdo: não há métrica publicada de viés por grupo e a precisão factual pede avaliação separada.
- Use imagem e vídeo com o modelo de base apenas quando você tem os direitos e as permissões necessárias sobre o conteúdo.

Fonte: <https://huggingface.co/nvidia/diffusiongemma-26B-A4B-it-NVFP4-SoloSpec>

## Glossário

- Adapter: bloco leve de pesos encaixado por cima de um modelo pronto, que muda um comportamento sem retreinar o modelo inteiro.
- LoRA / PEFT: família de métodos que ajustam uma pequena camada de pesos sobre o modelo congelado; no SoloSpec, os pesos extras ficam todos nas projeções de atenção.
- Mixture-of-experts (MoE): arquitetura em que só parte dos parâmetros entra em ação por token; aqui, 25,2B no total com 3,8B ativos.
- Token: unidade de texto que o modelo lê e escreve; a velocidade de decodificação é medida em tokens por unidade de tempo.
- Decodificação: etapa em que o modelo gera o texto token a token, depois de processar o prompt; é onde o adapter atua.
- Rascunho (draft): proposta de vários tokens de uma vez, feita pelo adapter, que ainda será conferida.
- Verificação causal: conferência das propostas da esquerda para a direita, respeitando a ordem, com o adapter desligado.
- Aceitação: regra que decide quais propostas do rascunho entram; ela preserva a distribuição de amostragem do alvo causal.
- Comprimento de aceite: quantos tokens o modelo emite por rodada de verificação; é a grandeza que traduz rascunho em velocidade.
- Atenção bidirecional: mecanismo que olha os dois lados de um trecho ao prever, permitindo chute paralelo de tokens mascarados.
- Árvore de verificação: estrutura que testa várias候选 de rascunho ao mesmo tempo; o SGLang a monta a partir dos logits do rascunho ou com o scorer LiteTree.
- Cadeia (chain): verificação linear, token a token, que é o padrão do lançamento.
- Prefill: etapa que processa o prompt de uma vez; mover tokens já gerados para o prefill mudou o resultado do autoregressivo no teste longo.
- NVFP4: formato quantizado do alvo fornecido pela NVIDIA, baixado à parte e com termos próprios.
- BF16: formato numérico de 16 bits usado nos pesos do decoder de referência e na attention e no KV cache do serving documentado.
- KV cache: memória que guarda as chaves e valores já calculados da atenção, para não recalcular a cada token.
- Thinking: modo em que o modelo emite raciocínio explícito antes da resposta; os números do SoloSpec foram medidos com ele desligado.
- Guloso (greedy): amostragem que sempre escolhe o token de maior probabilidade; temperatura 0 é o caso guloso.
- Média geométrica: forma de combinar razões de melhoria de várias cargas em um número só, usada nos ganhos de 2,52× e 1,86×.
- Digest de imagem: endereço de container travado por hash, que garante exatamente a mesma imagem do teste.
- Soma de verificação (SHA256SUMS): lista de hashes para conferir que os pesos baixados são os do pacote, sem corrupção ou troca.

## Para onde ir depois

A peça é nova e o terreno é de quem sobe o próprio servidor, então o próximo passo é transformar leitura em repetição: subir uma vez com as travas certas e depois variar um fator por vez.

Exemplo: pegue a mesma carga de prompt, rode primeiro com a cadeia padrão, depois com `--tree` em diretório de saída novo, e anote os dois tempos. É assim que você descobre quanto do ganho publicado aparece na sua máquina e na sua mistura de trabalho.

- Leia o paper do SoloSpec, em especial as tabelas das cargas e a tabela que separa a contribuição do LiteTree, para entender o recorte de cada número.
- Percorra os scripts de `serving/diffusiongemma` no repositório oficial antes de lançar, para saber o que o setup monta no diretório de runtime.
- Siga o guia de serving com SGLang e o guia da referência em PyTorch, que são os dois caminhos documentados.
- Rode a rotina de licenças num modelo que você já usa: anote quem assina a base, quem assina a peça de velocidade e quem assina o formato baixado.
- Se o seu objetivo é outro modelo, estude a receita offline de treino de adapter e a medição de comprimento de aceite, que é o caminho para produzir um adapter próprio.
- Guarde a página do modelo como referência de versão: é nela que as revisões travadas e o `manifest.json` continuam válidos.

Fonte: <https://github.com/NVlabs/SoloSpec>

## Além do vídeo

- A página oferece o download dos dados do benchmark em CSV, que traz as duas métricas juntas e acrescenta os resultados do DGX Spark.
- A difusão pura é contada em tokens por passada de denoising, enquanto o SoloSpec é contado em tokens aceites por bloco verificado, nas configurações do RTX PRO 6000 e do GB300 com o seu scorer aprendido.
- Os exemplos de inferência da release usam prompts curtos de código e aritmética e um prompt longo de histograma.
- A receita de treino offline inclui um exemplo independente em PyTorch para o Qwen3-8B.
- A documentação aponta o pull request #3712 da NVIDIA Model Optimizer, no commit 9e1a962.
- Os links de dados do Nemotron Cascade 2 aparecem separados em SFT e RL.
- A Google DeepMind descreve a filtragem de certos dados pessoais e sensíveis durante o treino do modelo base.
- A coleção pública reúne os adapters two-pass do SoloSpec com as instruções de serving específicas de cada modelo: são 3 itens.
- A página mantém um canal para reportar preocupação de qualidade, risco ou segurança, ao lado da política de privacidade da NVIDIA.
