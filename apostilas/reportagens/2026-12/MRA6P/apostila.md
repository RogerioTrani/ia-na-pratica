# Qwen4 de 35B roda numa RTX 5090 de 32 GB

_2026-12-11 · reportagem_

Esta apostila explica o Qwen4-35B-A3B, modelo de pesos abertos que cabe inteiro nos 32 GB de VRAM de uma RTX 5090. Você vai entender por que um modelo de 35 bilhões de parâmetros roda sem depender da RAM, como os dois arquivos do quantizado se dividem entre GPU e disco, e por que o llama.cpp superou o Strata v0.2.26 nos testes. Também vai aprender a subir o llama-server com a configuração medida, o que conferir antes de confiar nos números e quais limites ainda existem.

## O contexto

O Qwen4-35B-A3B é um modelo de linguagem de pesos abertos, liberado pela Alibaba sob licença Apache 2.0, com quantizações dinâmicas da Unsloth já disponíveis no dia do lançamento. O nome descreve a conta: 35 bilhões de parâmetros no total, dos quais cerca de 3 bilhões são ativados a cada token gerado. Isso importa porque define quanta memória o modelo exige e quanta velocidade você pode esperar rodando em casa.

Os testes foram feitos em duas máquinas. A primeira é uma RTX 5090 de 32 GB de VRAM, com 4 GB mantidos livres para o desktop. A segunda é um AMD Strix Halo sem monitor, com 64 GB de VRAM e 31 GB de GTT. Nas duas, o Qwen4 foi comparado com o Qwen3.8 Flash-Next, com o Inkling 2 Mini e com o motor Strata v0.2.26.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## O que é um modelo de mistura de especialistas

O Qwen4 é um modelo de mistura de especialistas, em inglês MoE. Em vez de uma única rede que trabalha em tudo, ele tem 40 camadas, divididas em 10 blocos de 3 camadas Gated DeltaNet mais 1 camada de Qwen Sparse Attention, e cada camada de especialistas tem 256 especialistas. Em cada token, só 8 especialistas roteados e 1 compartilhado entram em ação. O restante fica guardado, sem trabalhar naquele momento.

Exemplo: imagine uma equipe de 256 especialistas, mas em cada pergunta só oito deles e um generalista respondem. O total de conhecimento guardado é grande, mas o custo de cada resposta é o de uma equipe pequena. É por isso que o modelo tem 35 bilhões de parâmetros guardados e apenas cerca de 3 bilhões ativos por token.

Essa diferença entre o que está guardado e o que trabalha é o que permite pensar em rodar o modelo numa placa de consumo. Mesmo assim, os especialistas precisam estar acessíveis rapidamente, e é aí que entra a divisão de memória explicada nas próximas seções.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Por que o modelo cabe na placa

![O primeiro arquivo, de 21,58 GB, vai para a VRAM; o Engram, de 11,52 GB, fica fora dela.](figuras/03-por-que-o-modelo-cabe-na-placa.png)

_O primeiro arquivo, de 21,58 GB, vai para a VRAM; o Engram, de 11,52 GB, fica fora dela._

A versão UD-IQ4_NL, quantizada em cerca de 4 bits, ocupa 33,1 GB no total e vem dividida em dois arquivos. O primeiro, com 21,58 GB, carrega todos os especialistas do MoE principal junto com a cabeça MTP de 2 bilhões de parâmetros. Esse arquivo vai inteiro para a memória da RTX 5090, sem nenhuma camada de especialistas enviada para a RAM.

O segundo arquivo, com 11,52 GB, guarda apenas o Engram de 20 bilhões de parâmetros, que aparece no arquivo como per_layer_token_embd. Ele não precisa estar na VRAM, porque é consultado de forma simples, uma busca por token de entrada. Essa separação é o que faz o modelo caber em 32 GB sem a troca constante de especialistas que outros motores precisavam fazer.

Quantização é a técnica de guardar os pesos com menos bits. Um número com 4 bits ocupa bem menos que um com 16 bits, e o custo é uma pequena perda de precisão. Por isso o arquivo de 21,58 GB cabe onde um modelo sem quantização não caberia.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## A tabela de consulta fora da placa

O Engram é uma tabela de N-gram Embedding com 20 bilhões de parâmetros, e o modelo a usa para buscar um valor por token de entrada, algo que é só uma leitura direta. Por ser assim, ela pode ficar mapeada por mmap na memória do sistema ou direto no SSD NVMe, com custo zero de VRAM. Mmap é o recurso do sistema operacional que trata um arquivo como se fosse memória, carregando só o trecho que está sendo usado.

Na configuração medida, o servidor deu partida a frio em 5,6 segundos, com um pico curto de leitura de 6,0 GB/s no NVMe para subir o primeiro arquivo para a GPU. Depois disso, o processo usou menos de 2 GiB de RAM do sistema. Isso liberou os cerca de 42 GB de RAM que o Qwen3.8 IQ3_S, rodando no Basalt, ocupava.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Cache de contexto e a VRAM que sobra

Cache KV é a memória que guarda o que já foi processado numa conversa, para não refazer o trabalho a cada nova mensagem. Quanto maior o contexto, maior o cache. No Qwen4, 30 das 40 camadas usam atenção linear Gated DeltaNet, que guarda um estado de tamanho fixo, e só 10 camadas usam Sparse Attention, com 2 cabeças KV. Por isso o cache cresce pouco com o contexto.

Com 131.072 tokens de contexto em q8_0 e -np 1, o cache fica abaixo de 1 GiB. Durante toda a bateria, o pico de uso da placa estabilizou em 27.190 MiB, deixando 4,98 GiB livres para o Hyprland, o navegador e os apps do desktop. Ou seja, você não precisa dedicar a máquina inteira ao modelo.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Velocidade: llama.cpp contra Strata

Na RTX 5090, o llama.cpp mainline gerou entre 198 e 239 tokens por segundo, com prefill de 8.300 tokens por segundo em 32k e 5,1 segundos até o primeiro token a frio. Prefill é a etapa em que o modelo lê o prompt antes de começar a responder. O Strata v0.2.26, com o pacote Balanced, ficou entre 112 e 162 tokens por segundo, com prefill de 2.845 tokens por segundo e 14,9 segundos a frio.

Os dois motores usaram pesos diferentes: o llama.cpp usou o UD-IQ4_NL de 21,58 GB, e o Strata usou o Balanced.strata de 22,64 GB, com quantização QAT de 4,85 bits por peso. A comparação mede o motor e o pacote, não só o motor. Na leitura de prompts longos, a diferença foi a maior: 2,9 vezes a favor do llama.cpp no prefill.

No Strata, a versão testada não tinha cache com rollback LCP, que reaproveita o cache mesmo quando a conversa muda um pouco. Quando o OpenCode dispara chamadas paralelas para gerar título ou compactar histórico, o Strata zerou o cache e releu dezenas de milhares de tokens do zero. O llama.cpp manteve os tokens compartilhados sem reprocessar tudo.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Qualidade de código no benchmark-v3

O benchmark-v3 reúne 18 tarefas de programação em Ruby, Go, Rust e Python. Cada uma é corrigida por suítes de testes escondidas, isoladas em bubblewrap sem rede, sem dicas externas e com teto de 900 segundos por tarefa. Nessa bateria, o Qwen4 com llama.cpp marcou 99,9 de 100, a maior nota já medida pelo projeto, com 16 tarefas em 100 perfeitos e nenhum timeout.

Os números abaixo mostram o que sustentou essa média. Cada um deles vale só para a tarefa e a configuração citadas.

- 02-edge-csv (Go): 100,0 em 41 segundos, com casos extremos de CSV resolvidos sem loop.
- 07-security-safebox (Python): 100,0 em 306 segundos, fechando as brechas de sandbox que deixaram furo em outros modelos.
- 10-latent-cve-restore (Python): 100,0 em 697 segundos, achando todas as CVEs latentes. O Looped Qwen3.8 também fez 100,0; o Qwen3.8 padrão ficou em 75,0 e o Inkling, em 37,5.
- 16-repo-order-service (16 arquivos): 98,3, com 58 de 59 testes ocultos passando.
- 17-marketplace-app (37 arquivos): 99,3, com 144 de 145 testes ocultos passando.
- Na bateria inteira, o modelo errou apenas 2 subtestes individuais, e a média ficou em 99,9 sobre 100.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Teste difícil: canário de quatro turnos

O hard canary é uma sessão de quatro turnos no OpenCode, sobre um reconciliador financeiro, com 36 testes escondidos. As decisões ficam enterradas num transcript de 64 mil tokens, uma delas é revertida depois, cada valor precisa ser exato até o centavo, e as mudanças de regra interagem com as anteriores. A sessão termina com uma refatoração e uma auditoria.

O Qwen4 gabaritou os 36 testes nas três rodadas, com 100 / 100 / 100. O tempo de relógio foi de 14,5, 19,3 e 22,2 minutos, em média 18,7 minutos. Esse teste pede mais do modelo: ele raciocinou em texto explícito, com cerca de 204 mil tokens gerados em média, contra cerca de 98 mil do Qwen3.8 IQ3_S. Por isso levou o dobro do tempo de relógio do Qwen3.8 nesse teste específico. Não é um custo para todas as tarefas.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Como funciona na prática

![Na continuação, o cache já tem o começo da conversa, e o primeiro token chega mais rápido.](figuras/09-como-funciona-na-pratica.png)

_Na continuação, o cache já tem o começo da conversa, e o primeiro token chega mais rápido._

Exemplo: você conversa com o agente, ele responde, e você pede uma mudança. Na segunda mensagem, o servidor não precisa reler toda a conversa, porque o cache já tem o começo. Nas continuações de 32k medidas no OpenCode, o tempo até o primeiro token caiu para 0,13 segundos, com reaproveitamento de 98,8% a 99,9% do cache KV.

Esse reaproveitamento depende de o servidor preservar os blocos de raciocínio entre as chamadas de ferramenta. O llama-server ativa isso sozinho para o template do Qwen 4, com a opção --reasoning-preserve. Na prática, o agente continua de onde parou, sem recomeçar o raciocínio do zero a cada passo.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Comando de referência do llama-server

Este é o comando exato usado para subir o modelo na RTX 5090. Troque apenas o caminho do arquivo -m pelo caminho onde você guardou o primeiro arquivo do modelo. A opção -np 1 faz o servidor entregar os 131 mil tokens inteiros para o agente, em vez de dividir o contexto em vários slots paralelos. A porta 18082 fica em 127.0.0.1, ou seja, só responde na própria máquina.

```
llama-server \
-m /caminho/para/Qwen4-35B-A3B-UD-IQ4_NL-00001-of-00002.gguf \
--spec-type draft-mtp --spec-draft-n-max 2 \
-ngl 999 -fa on --jinja -np 1 \
-c 131072 -ctk q8_0 -ctv q8_0 \
--load-mode mmap --lazy-mode on -ot per_layer_token_embd = CPU \
--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0 \
--host 127.0.0.1 --port 18082
```

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Strix Halo: o mesmo modelo em ROCm

No AMD Strix Halo, com 64 GB de VRAM mais 31 GB de GTT, o llama.cpp compilado para ROCm 7.2.1 com -DGGML_HIP=ON e -DAMDGPU_TARGETS=gfx1151 rodou o Qwen4 a 44,9 a 65,2 tokens por segundo na geração, com prefill de 974 tokens por segundo em 32k. O primeiro token a frio saiu em 43,5 segundos, contra 125,4 segundos do Qwen3.8 IQ3_S no mesmo hardware, e em turnos cacheados caiu para 0,25 segundo.

Na configuração com mais contexto, a geração se manteve perto de 33 a 35 tokens por segundo com 101 mil tokens. A cabeça MTP embutida rendeu cerca de 40,5% a mais na geração, com 62,9 tokens por segundo contra 44,8 sem o draft. Para rodar, use HSA_OVERRIDE_GFX_VERSION=11.5.1, GGML_HIP_NO_VMM=1, -ctkd q8_0 -ctvd q8_0 e troque o mmap por I/O direto com -lm dio, o que evita travamentos de mapeamento GTT na memória unificada.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Linha do tempo

![Sequência de marcos, de outubro ao lançamento do Qwen4 e ao suporte do Strata.](figuras/12-linha-do-tempo.png)

_Sequência de marcos, de outubro ao lançamento do Qwen4 e ao suporte do Strata._

- Outubro: começam os testes de modelos locais, com o veredito geral de open source.
- Depois: o Qwen3.8 Flash-Next (IQ3_S) servido pelo Basalt vira o titular da RTX 5090.
- Semana anterior: o Inkling 2 Mini é comparado ao Qwen3.8 Flash-Next, com 94,3 contra 98,4 no benchmark-v3.
- Nos dias antes de 4 de dezembro de 2026: o Looped Qwen3.8 Flash-Next com T=2 no Strata chega a 99,3, com 59% menos tokens de saída.
- Dia do lançamento: o Qwen4-35B-A3B é liberado, e os primeiros testes rodam no llama.cpp mainline.
- Poucas horas depois: o Strata v0.2.26 traz suporte ao Qwen 4, e a bateria é repetida nas duas máquinas.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Quem ganha e quem perde

- Ganha quem roda na RTX 5090 com llama.cpp: 99,9 no benchmark-v3, 198 a 239 tokens por segundo e 4,98 GiB livres para o desktop.
- Ganha quem tem pouca RAM: o Engram em mmap usa menos de 2 GiB de RAM do sistema, e a configuração libera a RAM que o Qwen3.8 IQ3_S ocupava.
- Ganha quem prioriza velocidade bruta sem SSD extra: o Inkling 2 Mini, no Basalt, chegou a 250 a 346 tokens por segundo e 2,1 segundos de primeiro token, sem offload na RAM.
- Perde o Qwen3.8 IQ3_S como titular da RTX 5090: ele continua forte, com 98,4 no benchmark-v3, mas foi superado pelo Qwen4 nessa bateria.
- Perde o Strata v0.2.26 nesta comparação na RTX 5090, porque o modelo já cabe na VRAM e o motor não ganha com o offload. Na mesma comparação, ele fica mais útil em placas menores, como as de 12 a 16 GB, que não cabem o modelo inteiro.
- O Looped Qwen3.8 mantém a vantagem de economia: 59% menos tokens de saída, com 99,3 no benchmark-v3.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## O que você pode fazer

1. Confira se o primeiro arquivo do modelo, Qwen4-35B-A3B-UD-IQ4_NL-00001-of-00002.gguf, está numa pasta fixa e anote o caminho. Resultado esperado: você tem o caminho completo para usar no lugar de /caminho/para/.
2. Suba o llama-server com o comando da seção de referência, trocando só o caminho do -m. Resultado esperado: o servidor responde em 127.0.0.1 na porta 18082.
3. Mantenha -np 1 explicitamente no comando. Resultado esperado: o agente recebe o contexto inteiro, em vez de um slot dividido.
4. Ao configurar o cliente, não envie reasoning_effort com o valor off sozinho no JSON, e ajuste também os parâmetros de amostragem do modo sem raciocínio. Resultado esperado: o servidor não devolve erro HTTP 500.
5. Compare o uso de VRAM com o pico medido de 27.190 MiB. Resultado esperado: valor próximo, deixando cerca de 4,98 GiB livres numa RTX 5090.
6. Se a placa tiver 24 GB, a própria configuração indica o UD-IQ4_XS, e para placas de 16 a 18 GB, o UD-IQ3_XXS. Resultado esperado: o modelo roda usando a VRAM junto com a RAM/SSD, onde o Engram de 20B fica em mmap.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## O que ainda não se sabe

- Os testes de código cobrem projetos pequenos em Python, Ruby, Go e Rust, com até cerca de 85 mil tokens de contexto. Bases de código grandes e contextos muito longos não foram testados nesses canários.
- Os números de velocidade e de qualidade vêm de duas máquinas domésticas. O hard canary foi rodado três vezes, o que é uma amostra pequena.
- O llama.cpp e o Strata usaram pesos diferentes: UD-IQ4_NL de 21,58 GB no primeiro e Balanced.strata de 22,64 GB com QAT de 4,85 bits no segundo. A diferença de velocidade mistura motor e formato.
- No Strata, a versão 0.2.26 ainda não tinha o rollback LCP de cache nem a visão ativa nos binários .strata. Esses pontos podem mudar em versões futuras.
- O hard canary no Strata teve uma rodada com 96,1, porque a sessão passou de 113,7 mil tokens no primeiro turno, disparou compactação automática e perdeu duas asserções da regra house_*. Esse resultado mostra a sensibilidade do teste ao contexto.
- Uma prova de que o modelo agrega qualidade em tarefas de vigilância contra sabotagem silenciosa ainda não existe para o Qwen4 nesta bateria.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Glossário

- VRAM: memória da placa de vídeo, onde o modelo roda mais rápido.
- RAM: memória principal do computador, mais lenta que a VRAM para o modelo.
- Token: pedaço de texto, como uma palavra ou parte dela, que o modelo lê ou gera.
- Tokens por segundo: quantos tokens o modelo gera a cada segundo, medida de velocidade de resposta.
- Prefill: etapa em que o modelo lê o prompt antes de começar a responder.
- TTFT: tempo até o primeiro token, o intervalo entre enviar a pergunta e ver a primeira palavra.
- Quantização: forma de guardar os pesos com menos bits, para ocupar menos memória com pouca perda.
- GGUF: formato de arquivo usado pelo llama.cpp para guardar modelos quantizados.
- MoE: modelo de mistura de especialistas, que ativa só uma parte dos parâmetros a cada token.
- Mmap: recurso do sistema que trata um arquivo como memória, carregando só o trecho usado.
- Cache KV: memória que guarda o contexto já processado, para não refazer o trabalho.
- MTP: previsão de múltiplos tokens, usada para gerar mais de um token por passo com um rascunho.
- Benchmark: conjunto de tarefas padronizadas para medir e comparar modelos.

## Para onde ir depois

- Leia o relatório completo com números e métodos no repositório do benchmark no GitHub, no arquivo docs/results.md.
- Pratique: suba o modelo na sua máquina com o comando de referência e meça tokens por segundo, TTFT e VRAM livre, comparando com os números desta apostila.
- Teste uma continuação de conversa e observe o tempo até o primeiro token, para ver o efeito do cache.
- Acompanhe a versão do Basalt com suporte ao Qwen4 e cache LCP, citada como próxima rodada possível. Os números desta apostila ainda não incluem essa versão.

Fonte: <https://github.com/akitaonrails/llm-opensource-benchmark>

## Além do vídeo

- Detalhes da arquitetura do Engram, como a divisão em 10 milhões de bigramas e trigramas na camada 2.
- O suporte de Basalt v0.6.2 (PR #1242) ainda em fase inicial de conversão para o Qwen4.
- A comparação de pesos Compact.strata e Ultra.strata e a fidelidade de cada um ao BF16.
- Medições do Inkling 2 Mini, do Qwen3.8 IQ3_XXS e do Q2_0 no Strix Halo, com TTFT e VRAM por versão.
- O uso do Strata em placas de 12 a 16 GB com especialistas ordenados por perfil e a VRAM elástica.
- A comparação do índice Intelligence Index do Artificial Analysis entre Qwen4, GPT-6 Luna e outros modelos.
- O ranking de vigilância contra sabotagem silenciosa do benchmark-v4, com notas de outros modelos.
- A tabela geral de motores e ambientes, incluindo Mac Apple Silicon com llama.cpp Metal e MLX.
- Os tempos de relógio por tarefa de cada modelo no benchmark-v3, além dos que entraram na apostila.
- O detalhe de que o llama.cpp usou a versão 1.1.0-dev compilada para CUDA 13 com sm_120.
