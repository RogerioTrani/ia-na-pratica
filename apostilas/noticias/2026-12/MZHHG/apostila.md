# O Qwen4 de 12,5 GB que roda no teu PC

_2026-12-30 · noticia_

A Unsloth publicou em 28 de dezembro de 2026 o Unsloth Dynamic v3.5, algoritmo de quantização que reduz o Qwen4-35B-A3B a um arquivo GGUF de 12,5 GB, com 93,35% do desempenho da versão oficial em FP8 nas tarefas medidas. A escada vai a 39,9 GB e sobe pouco depois do meio: o arquivo de 24,5 GB já entrega 97,08%. Esta apostila ensina a ler essa escada, escolher o tamanho que cabe na tua máquina e confirmar o resultado com um teste próprio. Você também vai entender por que a nota de um benchmark se move conforme a velocidade de inferência e a configuração de thinking, que é o que separa comparação justa de número decorativo. Completam o conjunto de referências o tutorial de GRPO do NeMo Gym, listado com 3 a 5 horas de treino, o NeMo Helix como control plane aberto para agentes em produção e o Aligntune, com as licenças que o pip instala junto. Saem daqui comandos de instalação prontos e um roteiro de teste para esta semana.

## O fato

A Unsloth lançou o Dynamic v3.5, nova versão do seu algoritmo de quantização dinâmica de camadas, e publicou nove arquivos GGUF do Qwen4-35B-A3B. O menor pesa 12,5 GB e, nas medições da própria empresa, recupera 93,35% do desempenho da versão oficial em FP8 do modelo. O maior tem 39,9 GB e chega a 98,45%.

A base de comparação é sempre a mesma: o checkpoint oficial Qwen4-35B-A3B em FP8. Cada nota de benchmark vem de pelo menos três tentativas por tarefa, e a empresa declara que rodou os quantizados em contexto longo, com 1M no Terminal Bench 4.1 e 512K no Terminal Bench 2.1 e no DeepSWE v1.1.

O anúncio inclui uma peça de execução: o Unsloth Desktop, app aberto para macOS, Windows e Linux, que roda esses arquivos localmente e chega a 450 tokens por segundo com o UD-Q4_K_XL de 24,5 GB numa RTX 5090.

No mesmo conjunto de novidades estão a série de tutoriais de treinamento do NeMo Gym, da NVIDIA, com o tutorial de GRPO listado entre 3 e 5 horas, o NeMo Helix, control plane de código aberto para agentes em produção, e o Aligntune, toolkit de alinhamento da Lexsi Labs que chega como pacote pip carregando mais de uma licença.

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## Por que isso importa

Modelo grande não cabe em máquina pequena do jeito que veio. Um checkpoint em BF16 ocupa memória proporcional ao número de parâmetros, e a alternativa prática é trocar precisão numérica por espaço: a quantização reduz os bits usados por peso e faz o arquivo caber em RAM e VRAM comuns. O preço é quase sempre algum desempenho, e a pergunta relevante passa a ser quanto.

O formato GGUF é o container dessa decisão no ecossistema local. É o formato lido pelo llama.cpp, que carrega o modelo e faz inferência no teu computador sem servidor, sem orquestração e sem conta em nuvem. Quando um fornecedor publica uma escada de GGUFs, ele está oferecendo vários pontos de troca entre tamanho, memória e qualidade para você escolher.

O Qwen4-35B-A3B é um modelo MoE: tem 35B de parâmetros no total e cerca de 3B ativos por token, e foi avaliado em testes com contexto de até 1M de tokens no Terminal Bench 4.1. Arquitetura esparsa ajuda a velocidade, mas não resolve o problema do peso em disco e em memória, e por isso a compressão continua sendo o que define em qual máquina o modelo roda.

A escada de 12,5 GB a 39,9 GB importa porque ela converte uma decisão abstrata em escolha de hardware. Você compara o quanto de memória tem com o quanto de recuperação precisa, e testa na tua carga de trabalho. Os números publicados dão o ponto de partida; a decisão final vem do teu teste.

Fonte: <https://unsloth.ai/docs/models/qwen4>

## O que o Dynamic v3.5 muda na compressão

O método é a quantização dinâmica por camada, apresentada pela Unsloth em novembro de 2024 e hoje padrão no ecossistema. Em vez de tratar o modelo inteiro com a mesma taxa de bits, o algoritmo ajusta a compressão camada por camada, concentrando bits onde a perda pesa mais na saída. A versão 3.5 é o refinamento desse procedimento para o Qwen4.

A segunda mudança está no imatrix, o arquivo de calibração que diz ao quantizador quais pesos merecem mais precisão. A empresa declara uma mistura nova de dados: rodadas agênticas de código fora da amostra, raciocínio, mais de 10 idiomas em dados de chat, seguimento de instrução e JSON estruturado. Mais variety na calibração tende a segurar o comportamento em tarefas que o modelo enfrenta fora do domínio estreito de um único conjunto de dados.

A terceira mudança é de medição. A Unsloth rodou o Terminal Bench 4.1 com contexto de 1 milhão de tokens e várias voltas no limite, e o DeepSWE e o Terminal Bench 2.1 com 512K; os demais benchmarks tiveram no mínimo 128K a 256K de contexto. Isso importa porque modelo agêntico quebra em contexto curto, e um teste com janela pequena mede outro comportamento.

Um detalhe honesto do anúncio: a empresa mantém UD-Q5_K_S, UD-Q5_K_M e UD-Q6_K_XL sem atualização para o 3.5 por considerar que já estavam bons, e diz que vai levar o UD3.5 a toda a escada. Ao baixar, confirme a versão do arquivo.

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## A escada de arquivos do Qwen4

![Os quatro degraus citados da escada: 12,5 GB, 18,9 GB, 24,5 GB e 39,9 GB de disco.](figuras/04-a-escada-de-arquivos-do-qwen4.png)

_Os quatro degraus citados da escada: 12,5 GB, 18,9 GB, 24,5 GB e 39,9 GB de disco._

Os nove arquivos seguem uma curva de recuperação crescente, com dois saltos de ganho claro. Entre 12,5 GB e 18,9 GB você ganha cerca de 2,8 pontos percentuais de recuperação; entre 18,9 GB e 24,5 GB o ganho é de menos de 1 ponto, e do meio da escada até 39,9 GB sobram pouco mais de 1,3 ponto. A escolha relevante fica entre o primeiro degrau e o meio, porque o resto da escada é caro em disco para um ganho pequeno.

Os nomes dos arquivos são os que aparecem na publicação, e é por eles que você baixa a variante certa no hub de modelos.

- Un3.5 UD-IQ2_XS: 12,5 GB, recuperação de 93,35% e KLD de 0,0547. É o degrau mais apertado, pensado para caber em máquina com pouca memória.
- Un3.5 UD-Q2_K_XL: 15,7 GB, 95,06%, KLD 0,0271.
- Un3.5 UD-IQ3_XXS: 16,8 GB, 95,31%, KLD 0,0191.
- Un3.5 UD-IQ3_S: 17,9 GB, 96,08%, KLD 0,0181.
- Un3.5 UD-Q3_K_XL: 18,9 GB, 96,15%, KLD 0,0158.
- Un3.5 UD-Q4_K_XL: 24,5 GB, 97,08%, KLD 0,0096. É o arquivo associado ao rendimento de 450 tokens por segundo numa RTX 5090 no Unsloth Desktop.
- Un3.5 UD-Q5_K_S: 25,2 GB, 97,10%, KLD 0,0095.
- Un3.5 UD-Q6_K: 28,3 GB, 97,53%, KLD 0,0080.
- Un3.5 UD-Q8_K_XL: 39,9 GB, 98,45%, KLD 0,0055. Topo da escada, com o menor desvio declarado em relação à base.

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## Os números

Cada número abaixo vem de uma medição específica, com unidade e base definidas. Onde a base não está clara, o número serve para ordenar opções e não para prometer resultado na tua máquina.

- 12,5 GB é o peso do arquivo menor, comparado aos 39,9 GB do maior: o degrau de entrada ocupa cerca de um terço do disco do topo.
- 93,35% é a recuperação do UD-IQ2_XS sobre a base FP8 oficial nas tarefas medidas pela Unsloth. Não é uma nota absoluta nem garantia em teu workload.
- 97,08% é a recuperação do UD-Q4_K_XL, de 24,5 GB, na mesma base.
- 10% a 20% é quanto o raciocínio dos quantizados UD3.5 ficou mais curto que o dos outros fornecedores testados, próximo ao comprimento da base FP8. Comprimento menor significa menos tokens por resposta e menos tempo de geração, não necessariamente mais inteligência.
- 450 tokens por segundos é a velocidade declarada para o UD-Q4_K_XL de 24,5 GB no Unsloth Desktop numa RTX 5090, em uma tarefa por vez; os servidores de benchmark da empresa davam 150 a 250 tokens por segundo por tarefa em modo alto throughput.
- A Unsloth permite escolher qual engram usar.
- Pelo menos 3 tentativas por benchmark é o piso de repetição declarado para cada nota, o que reduz o efeito de uma rodada fora da curva isolada.
- 3 a 5 horas é a duração listada no NeMo Gym para o tutorial de treino de GRPO, régua de agenda para quem mantém agente próprio.
- 1M de tokens é o contexto usado no Terminal Bench 4.1; 512K no Terminal Bench 2.1 e no DeepSWE v1.1. Metade das tentativas resolvidas no TB 4.1 precisou de mais de 289K tokens e quase nenhuma usou menos de 50K.
- 25% das tentativas do FP8 e 31% a 32% dos quantizados de 2 bits passaram de 512K de contexto no TB 4.1, o que explica por que janela curta distorce teste agêntico.

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## Rodar o Qwen4 no teu PC

O Unsloth Desktop é o caminho mais curto: é o app aberto da empresa para macOS, Windows e Linux, que baixa, gerencia e roda o quantizado localmente, e por ele a Unsloth declara 400+ tokens por segundo no Qwen4 numa RTX 5090. A ferramenta também treina modelos, expõe API compatível com OpenAI e serve o modelo em LAN ou por túnel HTTPS.

O app deixa escolher qual arquivo de engram usar.

Antes de baixar, tenha claro o que você vai medir. Rodar uma conversa casual e rodar uma tarefa agêntica de 300 passos são cargas diferentes, e o mesmo arquivo se comporta de forma diferente nos dois casos.

Quem prefere linha de comando tem instaladores diretos para cada sistema, incluindo Homebrew no macOS e winget no Windows.

```
brew install --cask unsloth
```

Fonte: <https://github.com/unslothai/unsloth>

## Instalar o Unsloth no teu sistema

Três portas de entrada cobrem o essencial. Escolha a do teu sistema e confira a versão do app aberto depois de instalar.

1. Linux, macOS ou WSL: rode o script oficial e abra o app para baixar o modelo, confirmando que a versão carregada é a que suporta os GGUFs do Dynamic 3.5.
2. Windows: Use o instalador PowerShell; se a proteção de endpoint do computador gerenciado bloquear o pipeline, instale pelo winget e abra o app normalmente.
3. Servidor ou ambiente isolado: A imagem unsloth/unsloth no Docker Hub roda o Studio, e no Linux e no Mac o script da documentação configura o acesso à GPU uma única vez.

```
curl -fsSL https://unsloth.ai/install.sh | sh
```

Fonte: <https://github.com/unslothai/unsloth>

## Instalação no Windows

No Windows o instalador PowerShell é o caminho padrão. Empresas com endpoint protection costumam bloquear o pipe de execução remota; nesse caso o winget resolve sem pedir exceção.

```
irm https://unsloth.ai/install.ps1 | iex
winget install --id UnslothAI.Unsloth -e
```

Fonte: <https://github.com/unslothai/unsloth>

## Ligar o Qwen4 a um agente

![A ordem da documentação para ligar o agente ao modelo local com unsloth start.](figuras/09-ligar-o-qwen4-a-um-agente.png)

_A ordem da documentação para ligar o agente ao modelo local com unsloth start._

O comando unsloth start conecta agentes conhecidos a um modelo local, sem mudar o fluxo de trabalho de quem usa. Você inicia o Unsloth, carrega o modelo, abre a pasta do projeto e aponta o agente para ele.

O exemplo da documentação usa o modelo não quantizado em 3.5 da lista oficial como referência de sintaxe, com o seletor de quant depois dos dois pontos. Trocar de arquivo é trocar o nome depois da vírgula dupla do repositório, mantendo a mesma estrutura.

Existe a variante magra para edições de rotina: unsloth start claude --lean e unsloth start codex --lean usam janela de contexto menor e instruções mais curtas, e o modo lean do Codex pede Codex 0.147.0 ou mais novo, pulando busca na web, leitura de imagem e delegação de agentes.

A tabela de agentes suportados pelo start inclui Claude Code, OpenAI Codex, Visual Studio Code, DeepSeek Harness, OpenCode, Hermes Agent, Pi e OpenClaw.

```
unsloth start claude --model unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS
```

Fonte: <https://github.com/unslothai/unsloth>

## NeMo Gym: o tutorial de GRPO

A NVIDIA publicou no NVIDIA Documentation Hub uma série de tutoriais de treinamento do NeMo Gym. O de GRPO aparece listado com duração de 3 a 5 horas e ensina o agente a chamar ferramentas em várias etapas dentro do ambiente Workplace Assistant, escalando de nó único para multi-nó.

GRPO é o treino por diferença de grupo: o modelo gera várias respostas para a mesma tarefa, as recompensas do grupo servem de linha de base e o ajuste empurra o agente para as respostas melhores, sem um modelo de valor separado. É o tipo de treinamento que se usa quando você tem tarefas verificáveis e quer melhorar comportamento em várias voltas, não só a qualidade de uma resposta isolada.

Chamar ferramenta em vários passos é o comportamento que mais quebra em agente real: o modelo precisa escolher a ferramenta certa, ler o resultado, decidir o próximo passo e parar quando terminou. Treinar isso num ambiente de trabalho simulado é o que faz o tutorial servir como referência de setup, e não só de conceito.

Para quem mantém agente próprio, a faixa listada de 3 a 5 horas é útil como régua de agenda. Um treino que a documentação declara em horas já te obriga a planejar máquina, checkpoint e avaliação antes de apertar o botão.

```
nemo rl grpo
```

Fonte: <https://docs.nvidia.com/nemo/gym/tutorials/training-tutorials/>

## NeMo Helix: o control plane dos agentes em produção

Também da NVIDIA, o NeMo Helix é apresentado como control plane de código aberto para melhorar e endurecer agentes em produção. Control plane é a camada que fica acima do agente e organiza o ciclo de avaliação: ela decide o que rodar, como comparar e o que medir, enquanto o agente continua executando embaixo.

A função declarada é tripla na documentação: avaliar comportamento, testar mudanças e medir resultados em workflows repetíveis, para tornar os agentes enviados mais rápidos, mais precisos e mais seguros. Rodando na tua infraestrutura, a ferramenta se pluga na plataforma que você já usa, o que mantém modelo, dados e tráfego dentro do ambiente que você controla.

O ganho prático está na repetibilidade. Comparar a versão 12 e a versão 13 de um agente no mesmo conjunto de tarefas, com o mesmo harness e o mesmo critério de correção, é o que transforma uma opinião sobre o novo prompt em evidência. Sem essa camada, cada pessoa da equipe mede de um jeito e a discussão vira gosto.

O Helix é a peça que entra depois que o agente já está no ar. O NeMo Gym ensina a treinar o comportamento; o Helix fornece avaliação e medição desse comportamento em workflows repetíveis.

Fonte: <https://docs.nvidia.com/nemo-helix/documentation/home/>

## Aligntune: um pacote pip com várias licenças

O Aligntune é um toolkit modular da Lexsi Labs para alinhamento pós-treino de LLMs, distribuído como pacote pip. Uma única API em Python e uma CLI cobrem ajuste supervisionado, aprendizado por preferência e por reforço, destilação e ajuste de modelos de embedding, sobre os backends TRL, Unsloth ou estratégias evolutivas.

A parte que mais pega gente é o licenciamento. O código próprio do Aligntune está sob a Licença MIT, mas a roda também carrega mergekit (LGPL-3.0), tokenizer-extension (Apache-2.0) e uma cópia do trainer PPO do TRL (Apache-2.0). Isso já coloca quatro licenças dentro de um único pacote.

O instalador vai além: Pip install aligntune instala junto o CuratorKIT, que está sob a Lexsi Labs Source Available License v1.1, liberando uso não comercial sem licença separada. Licença de uso disponível não é licença aberta; para uso comercial o texto pede licença à parte.

O Unsloth não vem empacotado. Se você instalar por fora, entram os termos próprios dele, em grande parte AGPL-3.0, que impõem obrigações sobre o código que usa a biblioteca em serviço de rede. A tabela de terceiros na documentação é o lugar de ler isso antes do primeiro uso comercial.

```
pip install aligntune
```

Fonte: <https://github.com/Lexsi-Labs/aligntune>

## Instalar o Aligntune com o backend Unsloth

Os dois exemplos da documentação rodam com pip install aligntune puro. A integração com Unsloth é opcional e precisa de um passo extra por um motivo bem concreto: os metadados do Unsloth limitam transformers a 5.17.0 ou inferior, enquanto o Aligntune fixa transformers em 5.24.1.

Requisitos declarados: Python 3.11 ou mais novo, PyTorch de 2.11 a 2.13, GPU CUDA recomendada e Linux para o caminho com Unsloth.

1. Instale o Aligntune com o extra de Unsloth e confirme a versão do Python, que precisa ser 3.11 ou superior.
2. Instale o Unsloth com --no-deps na versão pinada, para o pip não rebaixar o transformers que o Aligntune fixa.
3. Confira o backend ativo: O padrão é backend="auto", que escolhe por você; um backend nomeado é o que roda, e pedir backend="unsloth" sem Unsloth utilizável gera erro.
4. Do código-fonte, clone o repositório e instale em modo editável para acompanhar o desenvolvimento.

```
pip install "aligntune[unsloth]"
pip install --no-deps unsloth==2026.11.13 unsloth_zoo==2026.11.13
```

Fonte: <https://github.com/Lexsi-Labs/aligntune>

## Estimar o custo antes de gastar GPU

A CLI do Aligntune traz duas rotinas que resolvem um problema caro: descobrir antes da rodada se o treino cabe no orçamento e se a configuração é válida. Advise estimate devolve custo e memória previstos para modelo, conjunto de dados e algoritmo informados; validate config checa o arquivo YAML que você vai usar.

Vale rodar os dois na ordem indicada pela documentação, estimativa primeiro e validação depois, porque o erro mais comum em treino é descobrir no meio de uma rodada de horas que a configuração estava errada ou que o job não cabe na máquina.

Os extras opcionais ampliam o pacote para onde você precisa: aligntune[vllm] adiciona geração com vLLM em Linux com CUDA, aligntune[eval] traz tarefas do lm-eval, aligntune[wandb] habilita registro no Weights & Biases, aligntune[tokenizer] instala PyICU para checagem de scripts ao estender tokenizers SentencePiece, aligntune[curation] completa os conectores do CuratorKIT e aligntune[all] reúne vllm, eval, wandb, tokenizer e unsloth, sem o curation.

O repertório de algoritmos é a razão de escolher um toolkit assim: a tabela da documentação lista SFT, DPO, Online-DPO, ORPO, SPIN, PPO, GRPO, GSPO, DAPO, Dr. GRPO, GBMPO, GRPO contrafactual, PACE, RAFT e destilação, com suporte nos backends TRL e Unsloth.

```
aligntune advise estimate --model Qwen/Qwen2.5-7B --dataset-size 10000 --algorithm grpo
```

Fonte: <https://github.com/Lexsi-Labs/aligntune>

## Por que a nota de um benchmark muda com a configuração

![Replay das rodadas: a nota sobe com a velocidade e dispara sem limite de tempo.](figuras/15-por-que-a-nota-de-um-benchmark-muda-com-.png)

_Replay das rodadas: a nota sobe com a velocidade e dispara sem limite de tempo._

A Unsloth dedica uma seção do anúncio à injustiça dos limites de tempo. Se a pontuação depende de terminar dentro de um prazo, a velocidade de inferência vira parte da nota. A empresa replayou rodadas do Terminal Bench 2.1 e mostra que o FP8 oficial sai de 30,6% com limite de tempo a 50 tokens por segundo para 49,4% a 200 tokens por segundo; sem limite de tempo, a mesma base chega a 83,53%. O UD-Q4_K_XL acompanha o movimento, de 24,3% a 44,7% e 80,52%.

Como correção, todos os quantizados foram rodados sem limite de tempo, com teto de passos: 150 no Terminal Bench 2.1 e 500 no DeepSWE e no TB 4.1, além de 8 horas por tentativa no TB 4.1. Ao comparar uma nota publicada por um fornecedor com a nota de outro, confira primeiro se as duas medições usaram a mesma regra de tempo e de passos.

A segunda variável silenciosa é o thinking preservado. O Qwen4 usa preserve_thinking como padrão, e a Unsloth observa que, no Terminal Bench 2.1, o modelo já pula o bloco de raciocínio em 16% das voltas; com interleaved_thinking desligado, passa a pular 42%. Pior: se o agente enxerga blocos vazios no histórico, ele copia o comportamento, e a taxa de pulo chega a 47% após uma primeira volta sem thinking, 72% depois de cinco seguidas e 94% depois de vinte.

O efeito prático apareceu em terceiros. A Unsloth relata que o leaderboard local de LLMs do Hugging Face reprocessou as rodadas do NemoChonk UD-Q8_K_XL porque o vLLM usava preserve_thinking ligado enquanto o harness GGUF forçava desligado, e a nota no DeepSWE mudou de 54,5% para 72,2%.

A terceira variável é a infraestrutura da própria medição. A empresa descreve tarefas que falham com a solução de referência no hardware deles, graders que estouram tempo, uma falha de cache KV que derrubou a velocidade de cerca de 6.500 para 1.000 tokens por segundo e centenas de contêineres que congelaram o disco. Eles regradaram 2.814 rodadas do DeepSWE, com 354 virando sucesso e 1 virando falha, e afirmam aplicar o mesmo critério a todos os quantizados. Isso é higiene de medição, e é o que torna uma tabela comparável.

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## O que muda para você

Imagine que você tem uma RTX 5090 e um fluxo de rotina com agente de código. Os dois candidatos razoáveis na escada são UD-Q4_K_XL, de 24,5 GB, e UD-Q6_K, de 28,3 GB.

Aqui o jogo deixa de ser qualidade e passa a ser caber ou não caber. Os GGUFs de 3 bits rodam nessa configuração, e a medição da empresa mostra o que você paga por isso: recuperação em torno de 95%, com KLD maior e, no caso do degrau de 2 bits, comportamento de raciocínio que se estende para compensar a perda de precisão.

Um terceiro cenário é a equipe que já mantém agente em produção e quer treinar o comportamento de chamar ferramentas em várias etapas. O caminho é o tutorial de GRPO do NeMo Gym no ambiente Workplace Assistant, e a duração listada de 3 a 5 horas é o que você reserva na agenda. A medição das rodadas fica com o NeMo Helix, que pluga na plataforma existente e na tua infraestrutura.

O caso em que a escada quase não muda nada é o de quem precisa do topo por um requisito específico de qualidade.

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## O que fazer hoje

Um teste curto e bem definido responde a pergunta que a tabela não responde. Reserve uma sessão e siga na ordem.

1. Instale o Unsloth Desktop pelo instalador do teu sistema e confirme a versão do app.
2. Baixe dois arquivos da escada: o UD-IQ2_XS, de 12,5 GB, e o UD-Q4_K_XL, de 24,5 GB.
3. Escolha de 10 a 20 tarefas suas, reais, com resposta verificável, e anote o critério de acerto antes de rodar, para não ajustar a régua depois de ver o resultado.
4. Rode as mesmas tarefas nos dois arquivos com contexto suficiente para o trabalho agêntico, mantendo passos máximos e temperatura iguais nas duas rodadas, e registre tempo e tokens gerados por tarefa.
5. Compare as duas anotações na tua carga. Se o de 12,5 GB fecha as tarefas críticas, os 12 GB a mais não compraram nada que você precise.
6. Se teu trabalho envolve agente com várias chamadas de ferramenta, abra a página de tutoriais do NeMo Gym e reserve as 3 a 5 horas listadas para o tutorial de GRPO.
7. Se você usa o Aligntune, abra o arquivo de licenças de terceiros e leia as condições antes de qualquer uso comercial.

Fonte: <https://unsloth.ai/>

## O que conferir

Recuperação é número relativo. Os percentuais da escada medem distância em relação ao FP8 oficial nas tarefas que a Unsloth escolheu, com o harness e as configurações que ela descreveu. Isso te dá ordenação entre arquivos e não prevê tua taxa de acerto.

Cada número tem dono. Os dados de tamanho, recuperação, comprimento de raciocínio e 450 tokens por segundo vêm da publicação da Unsloth, que comparou seus quantizados com fornecedores externos nas medições dela. As características do NeMo Gym e do NeMo Helix vêm da documentação da NVIDIA, e as condições do Aligntune vêm do repositório da Lexsi Labs.

A nota de benchmark muda com velocidade de inferência e com a configuração de thinking. Antes de confiar numa comparação entre fornecedores, confira limite de tempo, passos máximos, contexto e se as voltas de raciocínio foram preservadas no histórico. Sem essas quatro coisas alinhadas, a diferença medida pode vir do setup.

Contexto é requisito, não detalhe. Metade das tarefas resolvidas no TB 4.1 passou de 289K tokens e quase nenhuma ficou abaixo de 50K. Rodar tarefa agêntica em janela curta mede outra coisa.

Memória tem duas partes. Confira disco disponível antes de contar com esse deslocamento.

Licença se lê antes do uso. O Aligntune é MIT no código próprio, carrega componentes sob LGPL-3.0 e Apache-2.0, instala o CuratorKIT sob a Lexsi Labs Source Available License v1.1 e não empacota o Unsloth, cujos termos são em grande parte AGPL-3.0 se você instalar por fora.

Versões têm trava. O caminho com Unsloth exige Python 3.11 ou mais novo, PyTorch de 2.11 a 2.13 e --no-deps por causa do conflito entre transformers<=5.17.0 do Unsloth e transformers==5.24.1 do Aligntune. O modo lean do Codex pede 0.147.0 ou mais novo.

Nem toda a escada está no 3.5. A empresa declara que UD-Q5_K_S, UD-Q5_K_M e UD-Q6_K_XL ainda não receberam a atualização, com previsão de mudanças.

A publicação não mede tua tarefa, e por isso o teste da seção anterior é o passo que fecha a decisão.

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## Glossário

- GGUF: Formato de arquivo que o llama.cpp usa para carregar um modelo e rodar inferência numa máquina local, sem servidor.
- Llama.cpp: mecanismo de inferência em C++ que executa modelos GGUF em CPU e GPU, base do ecossistema de modelos locais.
- Quantização: Reduzir a precisão numérica dos pesos do modelo para diminuir tamanho de arquivo e uso de memória, aceitando alguma perda de qualidade.
- Dynamic v3.5: Algoritmo da Unsloth que ajusta a taxa de quantização camada por camada em vez de aplicar a mesma taxa ao modelo inteiro.
- FP8: Representação em 8 bits de ponto flutuante; aqui é a versão oficial do Qwen4-35B-A3B usada como base de comparação.
- BF16: Formato de 16 bits em ponto flutuante de cérebro largo, comum em treino e referência de comportamento completo.
- Imatrix: arquivo de calibração que orienta o quantizador sobre quais pesos merecem mais bits, construído a partir de dados de exemplo.
- Imatrix de calibração agêntica: versão nova que mistura rodadas de código fora da amostra, raciocínio, mais de 10 idiomas, seguimento de instrução e JSON estruturado.
- MoE: Mistura de especialistas, arquitetura em que só parte dos parâmetros entra em ação por token, no caso cerca de 3B ativos dos 35B totais.
- Engram: arquivo do download, de tamanho variável; a Unsloth permite escolher qual usar.
- KLD: Divergência de Kullback-Leibler aplicada à saída do modelo, medindo o desvio do quantizado em relação à base; quanto menor, mais perto.
- Tokens por segundo: Velocidade de geração de saída; define latência percebida e o tempo de uma rodada agêntica.
- Contexto: Janela de tokens que o modelo enxerga por volta, incluindo histórico e instruções.
- Thinking: Bloco de raciocínio que o modelo emite antes da resposta; preserve_thinking mantém os blocos anteriores no histórico.
- Terminal Bench, DeepSWE, LiveCodeBench, Aider Polyglot: benchmarks de tarefas agênticas, código e correção assistida por agente usados na medição.
- Mini-swe-agent e Terminus 2: harnesses de agente que executam as tarefas do benchmark e decidem o que vai para o histórico.
- GRPO: Otimização de política por diferença de grupo, treino por reforço que compara várias respostas da mesma tarefa sem modelo de valor separado.
- SFT: Ajuste supervisionado por pares de entrada e saída exemplar.
- DPO: Otimização por preferência direta, que aprende de pares de resposta melhor e pior.
- Control plane: Camada que fica acima do agente e organiza avaliação, teste de mudanças e medição de resultados.
- Nó único e multi-nó: Treino em uma máquina ou distribuído por várias.
- CuratorKIT: Pacote de curadoria de dados instalado junto pelo pip do Aligntune, sob licença de uso disponível.
- AGPL-3.0: Licença copyleft forte, com obrigações de fornecer o código de um serviço que usa a biblioteca pela rede.
- Source Available License: Licença que permite ler e usar o código com restrição, aqui com uso não comercial liberado sem licença separada.

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## Para onde ir depois

Depois do teu teste, os caminhos se separam por objetivo. Aprofundar a parte de execução local, a parte de treino de agente ou a parte de licenciamento são três rotas diferentes, e cada uma tem uma página oficial.

Pratique em cima do teste que você rodou em 30 de dezembro de 2026: repita a mesma tarefa três vezes em cada arquivo e anote a variação entre tentativas antes de concluir qualquer coisa sobre diferença de qualidade. Depois suba o contexto gradualmente e observe onde o arquivo menor começa a sofrer, que é o ponto que a escada não te conta.

Leve o que aprendeu para o Aligntune: rode a estimativa de custo com o modelo e o conjunto de dados que você planeja usar, valide a configuração e só então suba a GPU. A leitura do arquivo de licenças de terceiros vem antes do primeiro uso comercial, e essa é a parte que ninguém recupera depois.

- Escada e método de medição da Unsloth: https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs
- Como rodar o Qwen4 localmente, com requisitos de memória: https://unsloth.ai/docs/models/qwen4
- App aberto para baixar e rodar os GGUFs: https://unsloth.ai/
- Código da biblioteca e do Desktop: https://github.com/unslothai/unsloth
- Mecanismo que lê os arquivos GGUF: https://github.com/ggml-org/llama.cpp
- Série de tutoriais de treinamento, incluindo o de GRPO: https://docs.nvidia.com/nemo/gym/tutorials/training-tutorials/
- Documentação do control plane de agentes: https://docs.nvidia.com/nemo-helix/documentation/home/
- Repositório, algoritmos e condições de licença do Aligntune: https://github.com/Lexsi-Labs/aligntune
- Licenças de terceiros do pacote pip: https://github.com/Lexsi-Labs/aligntune/blob/main/THIRD_PARTY_LICENSES.md
- Seleção de backend no Aligntune: https://github.com/Lexsi-Labs/aligntune/blob/main/docs/getting-started/backend-selection.md

Fonte: <https://unsloth.ai/docs/basics/dynamic-3.0-ggufs/unsloth-dynamic-3.5-ggufs>

## Além do vídeo

- As notas completas por coluna de benchmark na tabela da Unsloth, caso a caso: TB 4.1 de 15,85 a 19,60, TB 2.1 com interleaved ligado de 79,61 a 83,35, DeepSWE de 58,85 a 65,59, LiveCodeBench v6 de 71,32 a 73,11 e Aider Polyglot de 65,14 a 68,54, com o FP8 oficial em 22,58, 84,71, 65,49, 72,57 e 69,71.
- As notas de raciocínio na tabela de 128K de contexto: média de 90,88 a 92,53 nos quantizados UD3.5 contra 93,48 do FP8, com AIME25, GPQA Diamond, MATH-500 L5 e MMLU-Pro desdobrados.
- Os tokens por chamada das tabelas de thinking, com o UD-IQ2_XS em 1,17x a média da base e quantizados de outros fornecedores chegando a 1,28x.
- A comparação de KLD entre UD3.5 e GSQ-RCO na faixa de 16 GB a 19 GB, de 11% a 23% menor no tamanho equivalente, e a ressalva de que o AtomicChat envia um arquivo de engram menor, o que encurta o download total sem tornar a comparação justa.
- A nota de que ExllamaV3 apresenta KLD menor que as construções para llama.cpp da Unsloth, embora a empresa afirme sair-se melhor no conjunto de benchmarks.
- Os detalhes do setup de grading repetido da publicação de Dynamic 3.1: temperatura 1,0, top_p 0,95, raciocínio xhigh nas tarefas agênticas, LiveCodeBench v6 com 3 rodadas de até 128K tokens por problema e Aider com pass @2 em 175 dos 225 exercícios.
- As tarefas removidas ou problemáticas no Terminal Bench e no Aider, com 85 tarefas restantes após quatro falhas com solução de referência e 47 exercícios de Java e 3 de Rust impossibilitados por cache de pacotes vazio.
- A otimização de infraestrutura das rodadas: DeepSWE de 12,4 para 2,8 horas por quantizado, 5,4 horas de GPU na mediana e 6,2M para 18,8M de tokens de saída por hora de GPU, com balanceador de carga e cache KV em CPU e SSD.
- A página de novidades da Unsloth com a linha do tempo das liberações, em que Dynamic V3.5 GGUFs aparece em 28 de dezembro de 2026 e Qwen4 35B-A3B em 4 de dezembro de 2026.
- Os extras de imagem Docker, including unsloth/unsloth-rocm para AMD, o script install_nvidia_toolkit.sh e as portas do Desktop e do Studio, com faixa de 1024 a 65515 e padrão 8888.
- As páginas do Aligntune que o vídeo não tocou: ajuste de modelos de embedding denso e esparso com exportação para vLLM, GGUF e Ollama, modelos em loop, recompensas verificáveis de matemática, execução de código, SQL, JSON-schema e regex, mesclagem, adaptadores, contexto longo e suporte a idiomas índicos com o comando aligntune indic-eval.
- As duas entradas de citação do Aligntune, com o artigo em arXiv:2602.09621 e a biblioteca AlignTune v2 a partir da versão 0.2.
