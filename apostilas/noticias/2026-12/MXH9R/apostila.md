# MiniMax-M4 empata com o Kimi K3.1 Pro pela metade do custo

_2026-12-11 · noticia_

A Artificial Analysis mediu o MiniMax-M4, modelo da MiniMax lançado em 3 de dezembro de 2026. Ele marcou 47 no índice da empresa, a mesma nota do Kimi K3.1 Pro, com menos da metade do custo por tarefa. Esta apostila explica o que esse índice mede, como ler o custo por tarefa, o que é mistura de especialistas e o que significa o M4 ainda não ter pesos abertos. Depois de ler, você sabe quando vale testar o M4 no lugar do modelo que usa hoje e o que conferir antes.

## O fato

A MiniMax lançou o MiniMax-M4 em 3 de dezembro de 2026, segundo a página do modelo na Artificial Analysis. A empresa publicou o repositório no GitHub e, em 8 de dezembro, o artigo técnico no Hugging Face Papers.

A Artificial Analysis deu ao M4 nota 47 no Intelligence Index, versão 5.0.2, no esforço máximo. É a mesma nota do Kimi K3.1 Pro. O antecessor, MiniMax-M3, lançado em 1º de junho de 2026, marcava 19 no mesmo índice.

## O que é o Intelligence Index

A Artificial Analysis é uma empresa que testa modelos de IA com o mesmo conjunto de tarefas e publica os resultados. O Intelligence Index junta testes de raciocínio, programação e tarefas de agente num número só, o que permite comparar modelos de empresas diferentes.

O esforço é quanto o modelo pensa antes de responder. No M4, a nota muda com ele: 47 no máximo, 42 no xhigh, 41 no médio e 40 no alto e no baixo. Ao comparar dois modelos, confira se as notas são do mesmo esforço.

## Custo por tarefa

Além da nota, a Artificial Analysis mostra quanto custou rodar cada tarefa do índice pela API. Esse número junta o preço do token e a quantidade de texto que o modelo gera, que muda muito de um modelo para outro.

No esforço máximo, o M4 custou US$ 1,74 por tarefa. O Kimi K3.1 Pro, com a mesma nota 47, custou US$ 3,68. Na tabela que a OpenAI publicou no anúncio do GPT-6.3 Astra, com o mesmo índice, o Astra tem 64,0 a US$ 6,13 por tarefa e o Claude Fable 5.2 tem 64,8 a US$ 26,54.

- MiniMax-M4: 47, US$ 1,74 por tarefa.
- Kimi K3.1 Pro: 47, US$ 3,68 por tarefa.
- GPT-6.3 Astra: 64,0, US$ 6,13 por tarefa (tabela da OpenAI).
- Claude Fable 5.2: 64,8, US$ 26,54 por tarefa (tabela da OpenAI).

## Preço da API

Token é o pedaço de texto que o modelo lê ou escreve; a API cobra por milhão deles. O M4 cobra US$ 0,80 por milhão de tokens de entrada e US$ 3,10 na saída. O cache, que é o trecho repetido do pedido que a API reaproveita, tem 94% de desconto.

Para comparar: o Kimi K3.1 Pro cobra US$ 2,00 na entrada e US$ 10,00 na saída, e o M3 cobrava US$ 0,30 e US$ 1,20. Em agente de código, que manda o mesmo contexto muitas vezes, o desconto do cache pesa bastante na conta.

## Mistura de especialistas

O M4 tem 2,74 trilhões de parâmetros no total e usa 66 bilhões em cada token, segundo o repositório da MiniMax. Parâmetro é cada número ajustado no treino do modelo.

Esse desenho se chama mistura de especialistas, ou MoE. O modelo é dividido em partes, e um roteador escolhe só algumas para cada token. Assim ele guarda muito conhecimento, mas gasta na resposta como um modelo bem menor. O M3 seguia a mesma ideia em escala menor: 428 bilhões no total e 23 bilhões ativos.

## Contexto e velocidade

A janela de contexto é quanto texto o modelo lê de uma vez. No M4, chega a 1 milhão de tokens.

Na medição da Artificial Analysis, o M4 gera 82 tokens por segundo e leva em média 30,2 minutos por tarefa do índice no esforço máximo. No esforço baixo, são 23 minutos. O repositório diz que o modelo foi otimizado para o acelerador Ascend 950DT, da Huawei.

## Pesos abertos ou não

Pesos abertos são o arquivo do modelo que qualquer pessoa baixa e roda no próprio servidor, sem depender da API da empresa. O M3 saiu assim, sob a MiniMax Community License, e o Kimi K3.1 Pro também tem pesos abertos.

O M4 ainda não. A Artificial Analysis marca o modelo como proprietário, com pesos não disponíveis. No GitHub, a MiniMax escreveu que vai liberar os pesos em breve, sem data e sem licença publicada. Por enquanto, o acesso é pela API da MiniMax e pelo MiniMax Code.

## Os números que você precisa entender

Cada número mede uma coisa diferente. Leia junto com o que ele não permite concluir.

- 47: nota no Intelligence Index no esforço máximo. Empata com o Kimi K3.1 Pro e fica abaixo do topo, que passa de 64.
- US$ 1,74: custo médio de uma tarefa do índice. O seu custo depende do tamanho das suas tarefas.
- 19 para 47: salto do M3 para o M4 no mesmo índice, em seis meses.
- 2,7 trilhões e 66 bilhões: parâmetros totais e ativos por token.
- 94%: desconto do cache na API.

## O que fazer hoje

Se você usa um modelo grande pela API num agente de código, siga estes passos.

1. Escolha uma tarefa real que você já roda com o modelo atual. Resultado esperado: uma base de comparação com o seu código, e não com o índice.
2. Rode a mesma tarefa no M4 pela API da MiniMax, no esforço máximo. Resultado esperado: resultado e custo lado a lado.
3. Compare o custo por tarefa, o tempo e a qualidade do resultado. Resultado esperado: a decisão vem da sua medida.
4. Se você precisa rodar no seu servidor, espere a liberação dos pesos. Resultado esperado: você não monta o fluxo em cima de algo que ainda não pode hospedar.

## O que conferir antes de confiar

A nota da Artificial Analysis é uma medição independente, mas com um conjunto fixo de tarefas. Ela não substitui o teste com o seu trabalho.

- Confira o esforço de cada nota antes de comparar modelos.
- Veja se o seu provedor já oferece o M4: a Artificial Analysis lista só a própria MiniMax.
- Leia a licença quando os pesos saírem: o repositório ainda não traz nenhuma.
- Confira o tempo por tarefa: 30 minutos em média no esforço máximo pode ser demais para uso interativo.

## Glossário

- Intelligence Index: índice da Artificial Analysis que junta testes de raciocínio, programação e agentes.
- Esforço: quanto o modelo pensa antes de responder; mais esforço custa mais e demora mais.
- Token: pedaço de texto que o modelo lê ou escreve; unidade de cobrança da API.
- Cache: trecho repetido do pedido que a API reaproveita e cobra mais barato.
- Mistura de especialistas (MoE): desenho em que só parte do modelo trabalha em cada token.
- Pesos abertos: arquivo do modelo liberado para baixar e rodar no próprio servidor.

## Para onde ir depois

- Veja a página do modelo em artificialanalysis.ai/models/minimax-m4.
- Leia o repositório em github.com/MiniMax-AI/MiniMax-M4.
- Leia o artigo técnico em huggingface.co/papers/2612.11484.

## Além do vídeo

- Nos esforços menores, o M4 marca entre 40 e 42 no índice.
- O M4 gera 82 tokens por segundo e leva 30,2 minutos por tarefa no esforço máximo.
- O repositório diz que o modelo foi otimizado para o acelerador Ascend 950DT, da Huawei.
- O M3 tinha 428 bilhões de parâmetros, 23 bilhões ativos e pesos abertos.
