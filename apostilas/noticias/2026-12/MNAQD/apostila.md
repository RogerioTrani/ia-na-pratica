# Seu agente de código cabe num DGX Spark

_2026-12-17 · noticia_

A Zyphra abriu os pesos do ZAYA1.5-8B-Diffusion, um modelo de linguagem de difusão em arquitetura MoE com 8,8B de parâmetros no total e 1,3B ativos, feito para escrever código e tocar tarefas de agente, sob licença Apache 2.0. Esta apostila ensina como funciona a decodificação autoespeculativa que rascunha e confere tokens na mesma passada, quanto ela rende de velocidade em cada cenário de fila e onde o ganho encolhe. Você vai aprender a ler as notas das provas sem confundir tokens por passada com multiplicador de velocidade, e a separar o que a Zyphra mediu do que ainda ninguém de fora repetiu. No fim, dá para escolher entre o ZAYA1.5-8B-Diffusion, o Ling-3.0-Tiny, o Qwen3.5-4B e o Laguna XS 2.1 com o recorte certo de cada um, e subir o servidor de API no vLLM com o comando publicado no card oficial.

## Como usar esta lista

Esta apostila desmonta o lançamento da Zyphra peça por peça. Cada seção é uma parte do anúncio — a arquitetura, o esquema de decodificação, as notas em prova, o limite de fila, o treino e a instalação — e funciona sozinha: você pode ler só a que precisa.

O fio que amarra tudo é um só: dá para fazer mais com menos conta ativa. Um modelo que acende 1,3B de parâmetros por token marcou 61,1% no SWE-bench Verified, contra 60,2% do Laguna XS 2.1, que tem 33B no total. A apostila mostra como isso acontece, onde funciona e onde para de funcionar.

Serve para quem opera IA: quem roda agentes, mantém serviço de inferência ou decide onde comprar ou construir capacidade de código. Não exige conhecer difusão nem MoE — os termos entram explicados, e o glossário fecha a lista.

Leia na ordem uma vez para ter o mapa, depois volte só na seção da dúvida. Os números aparecem sempre com o recorte: em que hardware, com quantos pedidos simultâneos e de quem é a medição. Sem o recorte, o número não decide nada.

## Por onde começar

Antes de baixar qualquer coisa, o trabalho é no seu fluxo atual. O modelo novo só vale a comparação depois que você tem o seu próprio número de referência.

1. Escolha um fluxo de agente que hoje roda num modelo caro e anote o tempo até a resposta chegar, do envio à última token. Resultado esperado: uma linha de base sua, medida na sua máquina ou no seu provedor.
2. Confira se o seu hardware está no suporte listado pela Zyphra: placas NVIDIA Blackwell (B200, B300, GB200 e GB300), H200, o desktop DGX Spark e a AMD Instinct MI355X. Resultado esperado: você sabe se roda, sem testar às cegas.
3. Baixe os pesos BF16 do repositório Zyphra/ZAYA1.5-8B-Diffusion no Hugging Face. Resultado esperado: os pesos no seu cache local, prontos para o container montar.
4. Suba o servidor com a imagem vllm/vllm-openai:zaya usando o comando oficial do card. Resultado esperado: servidor de API compatível com OpenAI no ar na porta 8000, com a decodificação difusiva ativa.
5. Rode o mesmo fluxo nos mesmos pesos em dois modos, a decodificação difusiva e a autorregressiva tradicional, e compare o tempo. Resultado esperado: você descobre onde o seu gargalo é latência e onde é raciocínio — e isso muda o preço da sua operação.
6. Repita a medição com mais de um pedido ao mesmo tempo. Resultado esperado: um ganho menor que o de um pedido isolado; quanto menor é o seu teste que diz, porque a Zyphra mediu a queda dela, não a sua.

Fonte: <https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion>

## ZAYA1.5-8B-Diffusion: o que a Zyphra lançou

A Zyphra soltou o ZAYA1.5-8B-Diffusion, um modelo de linguagem de difusão com pesos abertos, voltado a código e trabalho agêntico. É texto puro: não aceita imagem nem vídeo, e não devolve imagem nem vídeo. A licença é Apache 2.0, uma das mais folgadas para uso comercial.

Ele é um modelo mixture-of-experts (MoE) com 8,8B de parâmetros no total e 1,3B ativos por token. A conta importa porque o custo de gerar texto acompanha os parâmetros que entram em ação, não o tamanho do arquivo. Um modelo pequeno por dentro pode carregar conhecimento largo por fora, desde que o roteamento acerte o especialista certo.

O modelo nasce do ZAYA1-8B base, da arquitetura ZAYA1, e muda só a parte final do treino. Não é um esforço do zero: é um ajuste de cauda que troca a forma de gerar texto por difusão autoespeculativa.

Para quem opera IA, o ponto prático é outro: baixar, rodar na sua máquina e não depender de API de terceiros. Isso muda contrato de preço, latência e o caminho que o seu código percorre antes de virar resposta.

- 8,8B de parâmetros no total, 1,3B ativos por token, em MoE com 16 especialistas e roteamento top-1.
- Janela de contexto de 131.072 tokens.
- Modalidade: texto puro, entrada e saída.
- Licença Apache 2.0, com os pesos publicados no Hugging Face.
- Derivado do ZAYA1-8B base, com mudança apenas no treino final.
- Suporte no vLLM desde o dia zero, com imagem dedicada.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## MoE com roteamento de especialista único: 40 camadas, 16 especialistas

Um MoE divide o modelo em vários blocos especialistas e, para cada pedaço de texto, escolhe quais deles trabalharão. É diferente de um denso, em que toda a rede processa todo token. O roteador é quem decide, e essa decisão acontece camada por camada.

No ZAYA1.5-8B-Diffusion, o card lista 40 camadas, cada uma com 16 especialistas, e um único especialista ativo por token. É o roteamento de especialista único, o top-1: o roteador escolhe um, e os outros 15 ficam quietos naquela passagem. Por isso o total é 8,8B e a conta ativa é 1,3B.

Há uma camada extra de custo: as cabeças de rascunho da difusão somam 0,67B parâmetros, o que fecha 9,5B no arquivo do checkpoint. O arquivo que você baixa é maior do que o trabalho que o modelo faz por token — os dois números são reais e respondem a perguntas diferentes, uma para armazenamento e outra para velocidade e custo.

O contexto vai a 131.072 tokens, espaço para carregar um repositório inteiro de uma vez. Janela longa diz quanto entra na vez; não diz quão bem o modelo raciocina sobre o que entrou. Na prova de raciocínio de contexto longo da própria Zyphra, o AA-LCR, o modelo ficou em 57,7%, atrás de dois concorrentes menores no total. Contexto disponível e uso do contexto são duas coisas que a escolha de modelo precisa separar.

- 40 camadas, 16 especialistas por camada, 1 especialista ativo por token.
- 0,67B em cabeças de rascunho de difusão, somando 9,5B no checkpoint.
- 1,3B ativos por token: é a conta que acompanha o custo de geração.
- 131.072 tokens de contexto: cabe um repositório inteiro na mesma janela.

Fonte: <https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion>

## Decodificação autoespeculativa: rascunho e conferência na mesma passada

A decodificação especulativa comum funciona com duas redes. Um modelo pequeno sugere vários tokens de uma vez, e um modelo maior confere a sugestão, aceitando o que ele teria dito e corrigindo o resto. Dá velocidade, mas custa duas redes para manter no ar, com dois pesos, duas latências e duas contas de memória.

O ZAYA1.5-8B-Diffusion dobra os dois papéis numa rede só, e é daí o nome autoespeculativo. Numa única passada, a mesma rede escreve o rascunho e o verifica. O ganho aparece no tempo de geração sem a despesa de servir um segundo modelo como rascunhador.

Cada passada tem duas regiões. A primeira guarda um token âncora, já travado, mais 7 tokens rascunhados, conferidos em ordem, um a um, de forma causal: cada posição só pode depender do que veio antes dela. A segunda região é um painel de 16 espaços em branco, os tokens de máscara, preenchido por difusão mascarada em passo único, e é esse painel que entrega o próximo rascunho.

Fechando a passada, um cabeçalho Markov pequeno corrige os logits do rascunho. A Zyphra diz que a peça vem da inspiração no DSpark, e que a montagem do treino parte do TiDAR, com um esquema de decodificação próprio. Uma rede, o trabalho de duas.

- Região 1: token âncora mais 7 tokens rascunhados, verificados causalmente na ordem.
- Região 2: painel de 16 tokens de máscara, preenchido por difusão mascarada em passo único, que fornece o próximo rascunho.
- Cabeçalho Markov pequeno ajusta os logits do rascunho no fim da passada.
- Montagem de treino sobre o TiDAR, com esquema de decodificação próprio da Zyphra.
- Nenhum modelo de rascunho separado precisa ser servido.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## Aceitamento: 2,2 de 7 rascunhos e 3,2 tokens por passada

![Cada passada: 7 rascunhos, 2,2 aceitos em média e cerca de 3,2 tokens gravados.](figuras/06-aceitamento-2-2-de-7-rascunhos-e-3-2-tok.png)

_Cada passada: 7 rascunhos, 2,2 aceitos em média e cerca de 3,2 tokens gravados._

O número que manda no esquema especulativo é a taxa de aceitamento: quantos dos tokens rascunhados o próprio modelo confirma. A Zyphra mede, em média, 2.2 dos 7 rascunhos aceitos por passada no seu conjunto de prompts.

Daí vem a conta da passada. Cada passada trava o token âncora e mais 2,2 tokens aceitos em média, o que fecha cerca de 3,2 tokens gravados, contra 1 token por passada na decodificação puramente autorregressiva.

Cuidado com a leitura apressada: 3,2 tokens por passada não é 3,2x de velocidade. É texto que avança a cada passada. A velocidade real depende de quanto tempo uma passada leva, e a Zyphra mediu o ganho de decodificação em até 2,1x, com um único pedido. Os dois números são do mesmo mecanismo e não são o mesmo número.

Quem sente o efeito é quem roda agentes em loop de escrever e reescrever, com muitas idas e voltas curtas. Em cada volta, a fila de tokens anda mais por passada, e o tempo total do loop encolhe sem trocar de modelo.

- 2,2 de 7 rascunhos aceitos por passada, na média medida pela Zyphra.
- Cerca de 3,2 tokens gravados por passada, contra 1 na decodificação autorregressiva.
- 3,2 é tokens por passada, não multiplicador de velocidade.
- O ganho de velocidade medido é de até 2,1x, com um pedido só.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## A velocidade medida: até 2,1x na decodificação

A Zyphra mediu o desempenho numa única NVIDIA B200, em FP8, o formato numérico compacto, usando 478 pedidos de até 32 mil tokens do seu conjunto de prompts próprio, com a resposta limitada a 4.096 tokens. Com um pedido no ar, o resultado foi 1.215 tokens por segundo, 2,1x acima da decodificação autorregressiva nos mesmos pesos.

A comparação é interna, e isso é o que dá força ao número: o concorrente do ZAYA1.5-8B-Diffusion na medição de velocidade é ele mesmo, no modo tradicional. Não há troca de modelo envolvida, então a diferença vem do esquema de decodificação.

A empresa afirma que a saída vem com a mesma distribuição do modo autorregressivo, ou seja, velocidade sem trocar o resultado. É afirmação da Zyphra sobre o próprio teste: ninguém de fora repetiu a medição.

Repare num detalhe de configuração que muda a leitura: os pesos publicados são BF16, e a velocidade foi medida em FP8. O número de 1.215 tokens por segundo vale para a B200 em FP8, com um pedido. Levar esse valor para outra placa, outro formato ou outra carga de trabalho é outra medição, sua.

- Hardware da medição: 1 NVIDIA B200, em FP8.
- Carga: 478 pedidos de até 32 mil tokens, com saída limitada a 4.096 tokens.
- 1 pedido: 1.215 tokens por segundo, 2,1x contra a decodificação autorregressiva nos mesmos pesos.
- Distribuição de saída igual à do modo tradicional, segundo a Zyphra, sem repetição independente.
- Pesos publicados em BF16: o teste de velocidade rodou em FP8.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## No relógio: 13,6 segundos contra 40,2 segundos

Imagine que você pede ao modelo um problema de física: o calor se espalhando ao longo de uma barra, com a solução escrita até o fim. A Zyphra usou exatamente esse demo para mostrar o efeito no tempo de parede, com um único pedido no ar.

O ZAYA1.5-8B-Diffusion resolveu em 13,6 segundos. O Qwen3.5-4B com o especulador DFlash levou 40,2 segundos no mesmo demo. É cerca de três vezes menos tempo para a mesma tarefa, e é o tipo de diferença que se percebe quando um agente encadeia muitas etapas.

Esse é um caso, não uma média. Um problema de física, um pedido, o ambiente da Zyphra. Ele serve para tornar concreto o ganho de decodificação, não para prometer 13,6 segundos na sua carga. O número que você aplica ao seu dia é o da sua medição, comparando o mesmo fluxo em dois modos.

O exemplo também marca o que o concorrente faz no demo: roda com especulador, ou seja, com o esquema clássico de duas redes trabalhando juntas. O ponto da comparação é justamente esse, o ganho sem a segunda rede separada.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## Os números do SWE-bench Verified: 61,1% com 1,3B ativos

![A Zyphra marca 61,1% no SWE-bench Verified, o melhor do conjunto de comparação.](figuras/09-os-numeros-do-swe-bench-verified-61-1-co.png)

_A Zyphra marca 61,1% no SWE-bench Verified, o melhor do conjunto de comparação._

O SWE-bench Verified pega problemas reais abertos em projetos de código, transforma cada um numa tarefa e conta quantos o modelo corrige sozinho. É uma das provas mais discutidas em código porque o problema não foi escrito para o teste: ele existiu, alguém achou, e a correção virou critério.

Nessa prova, a Zyphra marca 61,1%, o melhor resultado do conjunto de comparação. O Laguna XS 2.1, da Poolside, fica em 60,2% com 33B de parâmetros no total e 3B ativos. O Qwen3.5-4B aparece com 51,1% e o Ling-3.0-Tiny, com 48,1%.

A leitura que importa é a relação entre gasto e acerto. Na lista, quem gasta menos por token resolveu mais código: 1,3B ativos à frente de 3B ativos num modelo quatro vezes maior no total. Isso enfraquece a regra prática de que capacidade de código exige conta ativa alta.

O recorte necessário: o Verified é o conjunto filtrado e validado da SWE-bench, e o resultado vem da avaliação da Zyphra, com o modo de raciocínio forçado, sem repetição independente. A versão mais dura da mesma família mostra outro retrato, e ela cabe na decisão.

- ZAYA1.5-8B-Diffusion (Zyphra): 61,1%, o melhor do conjunto de comparação.
- Laguna XS 2.1 (Poolside, 33B total / 3B ativos): 60,2%.
- Qwen3.5-4B: 51,1%.
- Ling-3.0-Tiny: 48,1%.
- Todos os valores pelo harness de avaliação da Zyphra, a partir do card do ZAYA1.5.

Fonte: <https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion>

## As 16 provas: média de 49,5% e os picos

Um resultado isolado não sustenta uma escolha. O ZAYA1.5-8B-Diffusion alcança média de 49,5% em 16 provas de código, agentes e raciocínio. A nota fica encostada na do Nemotron 3.5 Lightning, um modelo de 32B.

Média de 16 provas é uma forma honesta de resumir amplitude: ela mistura onde o modelo vai bem com onde ele apanha. Empatar com um modelo 32B nesse conjunto significa que, no agregado, o ZAYA1.5 entrega nível de um modelo muito maior, com 1,3B ativos por token.

Nos picos, o HMMT de fevereiro de 2026, disputa de matemática olímpica, marca 77,5%, o melhor do conjunto de comparação. No LiveCodeBench v6, que testa algoritmo com problema novo, chega a 77,3%, atrás só dos 78,2% do Nemotron 3.5 Lightning.

No Terminal-Bench 2.1, uma das provas do conjunto, o ZAYA1.5 fica em 27,7%, igual ao Ling-3.0-Tiny, contra 29,0% do Laguna XS 2.1 e 17,5% do Qwen3.5-4B. É o retrato de um modelo forte em prova de raciocínio e código fechado, com resultado mediano em tarefa de terminal.

- Média das 16 provas: 49,5%, nivelada com o Nemotron 3.5 Lightning, de 32B.
- HMMT fevereiro de 2026: 77,5%, o melhor do conjunto de comparação.
- LiveCodeBench v6: 77,3%, atrás apenas dos 78,2% do Nemotron 3.5 Lightning.
- Terminal-Bench 2.1: 27,7%, contra 29,0% do Laguna XS 2.1, 27,7% do Ling-3.0-Tiny e 17,5% do Qwen3.5-4B.
- Nota: todas as provas vêm do harness da Zyphra, e não dos números que cada fornecedor reporta para si.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## Onde o ZAYA1.5-8B-Diffusion fica para trás

Há provas em que ele perde feio, e a Zyphra as mostra. No SWE-bench Pro v2, a versão mais dura do teste de bugs, marca 58,3% contra 77,4% do Laguna XS 2.1. São dezenove pontos para um modelo com cerca de um quarto dos parâmetros totais (8,8B contra 33B), o que diz que a vantagem dos 1,3B ativos vale no conjunto filtrado, não no mais difícil.

No raciocínio de contexto longo, medido pelo AA-LCR, ficam 57,7%, atrás do Qwen3.5-4B com 64,0% e do Ling-3.0-Tiny com 60,5%, ambos menores no total de parâmetros. Janela de 131.072 tokens não se traduz em raciocínio longo melhor: as duas coisas estão na ficha técnica e não andam juntas nesse resultado.

A média de 16 provas, 49,5%, conta junto esses tropeços. Por isso ela é o número mais útil para decidir em bloco, enquanto o SWE-bench Verified é o mais útil quando a sua tarefa se parece com ele.

O recorte que vale para tudo: as notas vêm da avaliação da própria Zyphra, com o modo de raciocínio forçado ligado, e nenhum de fora repetiu as medições. Antes de trocar um modelo em produção por causa desses números, o teste é na sua carga.

- SWE-bench Pro v2: 58,3% do ZAYA1.5-8B-Diffusion contra 77,4% do Laguna XS 2.1.
- AA-LCR (raciocínio de contexto longo): 57,7%, contra 64,0% do Qwen3.5-4B e 60,5% do Ling-3.0-Tiny.
- Notas do conjunto mais fraco também são da avaliação da Zyphra, com raciocínio forçado.
- Nenhum resultado foi repetido por fonte independente.

Fonte: <https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion>

## Lado a lado: ZAYA1.5-8B-Diffusion, Ling-3.0-Tiny, Qwen3.5-4B e Laguna XS 2.1

Colocar os quatro na mesma linha é o exercício que separa escolha por número de escolha por perfil. Os modelos vêm de casas diferentes — Zyphra, inclusionAI, Qwen e Poolside — têm janelas de contexto diferentes, licenças diferentes e, principalmente, formas diferentes de gerar texto.

Só o ZAYA1.5-8B-Diffusion é autoespeculativo por difusão. Os outros três geram de forma autorregressiva, sendo que o Laguna XS 2.1 tem especuladores DFlash publicados, o esquema de duas redes. Isso é o que torna a comparação de velocidade honesta apenas dentro do próprio modelo, no modo tradicional contra o modo difusivo.

Os contextos vão na direção oposta ao do tamanho de arquivo: o Ling-3.0-Tiny chega a 262.144 tokens com YaRN e o Qwen3.5-4B, a 262.144 nativos, contra 131.072 do ZAYA1.5 e 256K do Laguna XS 2.1. Se a sua tarefa depende de janela máxima, o menor da lista de código é justamente o que tem janela menor.

- ZAYA1.5-8B-Diffusion (Zyphra): 8,8B totais / 1,3B ativos em MoE; contexto de 131.072 tokens; Apache 2.0; texto; decodificação difusiva autoespeculativa; vLLM em Blackwell, H200, DGX Spark e MI355X.
- Ling-3.0-Tiny (inclusionAI): 7,9B totais em MoE; contexto de 262.144 tokens com YaRN; licença MIT; texto; decodificação autorregressiva.
- Qwen3.5-4B (Qwen): modelo de linguagem de 4B; contexto de 262.144 tokens nativos; Apache 2.0; aceita imagem, vídeo e texto; decodificação autorregressiva.
- Laguna XS 2.1 (Poolside): 33B totais / 3B ativos em MoE; contexto de 256K; licença OpenMDW-1.1; texto; autorregressivo, com especuladores DFlash publicados.
- SWE-bench Verified: 61,1% / 48,1% / 51,1% / 60,2% nessa mesma ordem.
- SWE-bench Pro v2: 58,3% / 45,6% / 35,8% / 77,4%.
- Média das 16 provas: 49,5% / 40,5% / 37,2% / 41,8%.
- Todas as notas são do harness de avaliação da Zyphra, a partir do card do ZAYA1.5, e não das notas que cada fornecedor publica para si.

Fonte: <https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion>

## O limite da fila: de 2,1x para 1,4x conforme a concorrência cresce

![O ganho cai de 2,1x para 1,4x quando a fila chega a 128 pedidos simultâneos.](figuras/13-o-limite-da-fila-de-2-1x-para-1-4x-confo.png)

_O ganho cai de 2,1x para 1,4x quando a fila chega a 128 pedidos simultâneos._

O ganho de velocidade não é constante. Ele encolhe conforme o número de pedidos simultâneos sobe, e a Zyphra publica essa queda em vez de escondê-la. De 4 a 64 pedidos simultâneos, o ganho cai para 1,7x a 1,8x. Com 128 simultâneos, vira 1,4x, e o conjunto ainda entrega 25.468 tokens por segundo.

Isso acontece porque a decodificação especulativa ganha tempo nas idas e voltas da geração de um texto só. Quando a placa já está cheia de trabalho, a largura de banda e o escalonamento viram o gargalo, e a economia de passadas pesa menos na conta final.

A consequência prática é clara: o modelo serve muito bem ao agente solitário, aquele que roda um fluxo por vez no seu desktop ou num serviço pequeno. Para uma API lotada, com many conversas ao mesmo tempo, o cálculo de capacidade muda e a comparação precisa ser feita na sua carga, com a sua concorrência de pedidos.

Os 25.468 tokens por segundo com 128 pedidos mostram que throughput agregado alto não é o mesmo que latência baixa por pedido. São duas métricas diferentes, e a sua decisão precisa escolher qual delas dói mais no seu produto.

O número de 2,1x carrega uma condição que não pode ser separada dele: foi medido com um pedido só. Citar 2,1x para um serviço com dezenas de usuários simultâneos é usar um número de outro cenário.

- 1 pedido: 2,1x de ganho, com 1.215 tokens por segundo.
- 4 a 64 pedidos simultâneos: 1,7x a 1,8x.
- 128 pedidos simultâneos: 1,4x, com 25.468 tokens por segundo no agregado.
- Bom encaixe para agente individual; para API congestionada, a conta de capacidade muda.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## Como foi treinado: três estágios depois da base

A receita vem depois do checkpoint base, em três estágios. O primeiro é pré-treino mascarado: o modelo aprende a reconstruir trechos escondidos do texto, a mesma lógica que dá à difusão a capacidade de preencher espaços em branco. Ao lado dessa perda, continua a previsão de próximo token, que mantém o comportamento autorregressivo que o modo tradicional usa.

O segundo estágio é um meio de treino agêntico, feito com repositórios inteiros, sessões de agente e raciocínio de contexto longo. É aqui que o modelo deixa de ser só um completador de texto e passa a ver o formato de uma tarefa que se quebra em passos, com ferramenta, erro e correção no meio.

O terceiro é reforço em etapas no modo autorregressivo, com os especialistas de raciocínio e de agente misturados e destilados. Como o roteamento escolhe um especialista por token, a mescla e a destilação decidem qual conhecimento fica em cada pedaço da rede.

A Zyphra afirma que usou dados abertos e sintéticos gerados por ela mesma, sem comprar tarefas de fornecedores. Quanto texto e quantas máquinas foram usados no treino, isso não foi divulgado: a comparação de custo real de origem fica aberta.

- Estágio 1: pré-treino mascarado, reconstruindo trechos escondidos, com previsão de próximo token em paralelo.
- Estágio 2: meio de treino agêntico, com código em nível de repositório, sessões de agente e raciocínio de contexto longo.
- Estágio 3: reforço em etapas no modo autorregressivo, com especialistas de raciocínio e de agente misturados e destilados.
- Dados declarados: abertos e sintéticos próprios, sem tarefas compradas de fornecedores.
- Base do esquema de treino: TiDAR, com decodificação própria da Zyphra.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## Onde roda e como subir no vLLM

O vLLM tem suporte no dia zero, com imagem dedicada. O suporte cobre as placas NVIDIA Blackwell (B200, B300, GB200 e GB300), a H200, o desktop DGX Spark e a AMD Instinct MI355X. Os pesos vêm em BF16 no Hugging Face, com licença aberta.

A decodificação difusiva não é um servidor separado: ela liga dentro da própria configuração de decodificação especulativa, num único ajuste, o método single_forward. Na prática, é a chave que ativa a rede que rascunha e confere sozinha, sem servir um modelo de rascunho ao lado.

O comando abaixo é o oficial do card, dirigido a Blackwell ou H200, e sobe um servidor de API compatível com OpenAI na porta 8000, já com o tratamento de escolha automática de ferramenta e o parser de raciocínio do próprio modelo. Copie como está: a imagem, o nome do repositório e o bloco de configuração entre aspas simples fazem parte do comando.

1. Resultado esperado: servidor de API no ar na porta 8000, com a decodificação difusiva ativa.
2. O comando do card é endereçado a NVIDIA Blackwell ou H200.
3. Os pesos BF16 ficam em Zyphra/ZAYA1.5-8B-Diffusion, baixados para o cache local que o container monta.
4. Suporte declarado cobre Blackwell, H200, DGX Spark e MI355X, da AMD.

```
docker run --gpus all --ipc=host -p 8000:8000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  vllm/vllm-openai:zaya Zyphra/ZAYA1.5-8B-Diffusion \
  --speculative-config '{"method": "single_forward"}' \
  --enable-auto-tool-choice --tool-call-parser zaya --reasoning-parser zaya
```

Fonte: <https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion>

## Licença aberta: o que a Apache 2.0 libera aqui

O ZAYA1.5-8B-Diffusion sai com pesos sob Apache 2.0, a licença aberta da Apache Software Foundation. É o tipo de licença que permite baixar, ajustar e publicar modelos derivados, o que torna o modelo uma peça de infraestrutura própria, e não só uma opção de catálogo.

Isso muda a decisão de operação de duas formas. A primeira é controle: os pesos descem para a sua máquina, e o código que o modelo escreve e executa não precisa passar por um provedor terceiro. A segunda é portabilidade entre casas: no mesmo conjunto de comparação, o Ling-3.0-Tiny vem sob MIT, o Qwen3.5-4B sob Apache 2.0 e o Laguna XS 2.1 sob OpenMDW-1.1, que são contratos diferentes para uso e redistribuição.

Licença responde a pergunta jurídica, não técnica. Ela não diz quantos recursos a sua placa vai gastar, nem se o modelo resolve o seu bug. Apache 2.0 libera o download; a validação do resultado continua sendo sua, com as notas da Zyphra como ponto de partida e não como veredito.

- Licença do ZAYA1.5-8B-Diffusion: Apache 2.0.
- Ling-3.0-Tiny: MIT. Qwen3.5-4B: Apache 2.0. Laguna XS 2.1: OpenMDW-1.1.
- Pesos BF16 publicados no Hugging Face, prontos para baixar e rodar localmente.

Fonte: <https://www.apache.org/licenses/LICENSE-2.0>

## Cuidados

Aqui é onde a decisão se separa do entusiasmo. Os números da Zyphra são um retrato sério, com o recorte declarado, mas são um retrato feito por quem lançou o modelo.

- Todas as notas de prova vêm do harness de avaliação da Zyphra, a partir do card do ZAYA1.5, com o modo de raciocínio forçado ligado, e não são os números que cada fornecedor publica para si. Ao comparar com a página de outro modelo, confira se você está comparando dois testes ou duas propagandas.
- Nenhum resultado foi repetido por fonte independente até a divulgação. Trate 61,1% no SWE-bench Verified como alegação bem documentada da fabricante, não como consenso.
- A velocidade de 1.215 tokens por segundo e o 2,1x valem para um único pedido numa B200 em FP8. Os pesos publicados são BF16, e a queda para 1,4x aparece com 128 pedidos simultâneos.
- 3,2 tokens por passada é avanço de texto a cada passada, não multiplicador de velocidade. O ganho medido é de até 2,1x com um pedido.
- O modelo perde nas provas mais duras: 58,3% no SWE-bench Pro v2 contra 77,4% do Laguna XS 2.1, e 57,7% no AA-LCR, atrás de dois modelos menores no total. Se o seu caso é correção difícil ou raciocínio sobre contexto longo, teste antes de decidir.
- A tabela da Zyphra lista 1,4B de parâmetros ativos para o Ling-3.0-Tiny, enquanto a inclusionAI e o receituário do vLLM listam 1,3B. É um caso de conferir a fonte de cada célula antes de usar a linha inteira.
- O card do Qwen3.5-4B, sob as configurações dele, reporta 55,8 no LiveCodeBench v6 e 57,0 no AA-LCR, diferentes dos 60,0 e 64,0 que aparecem na tabela da Zyphra. Um modelo pode ter duas notas boas e honestas, medidas por casas diferentes.
- O comando oficial do card é endereçado a Blackwell ou H200. Antes de subí-lo em outra placa da lista de suporte, confirme a configuração no seu ambiente.
- Quanto texto e quantas máquinas entraram no treino, a Zyphra não divulgou, então não dá para calcular custo de origem do modelo.
- Cabe uma checagem humana no que o modelo produz em código: resultado alto em SWE-bench não elimina revisão em pull request que toca produção.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## Glossário

- MoE (mixture-of-experts): arquitetura que divide o modelo em vários especialistas e acende só alguns para cada pedaço de texto.
- Parâmetros ativos: a quantidade de pesos que trabalha em cada token gerado, diferente do total guardado no arquivo.
- Roteamento de especialista único (top-1): o roteador escolhe um especialista por token e deixa os demais parados.
- Difusão mascarada: método que preenche espaços em branco do texto em vez de escrever token por token.
- Decodificação autoespeculativa: a mesma rede rascunha tokens e os verifica, sem um modelo de rascunho separado.
- Token âncora: o token já travado que abre a passada e dá ponto de partida para o rascunho.
- Tokens de máscara: posições em branco no painel de 16 espaços que a difusão preenche para gerar o próximo rascunho.
- Cabeçalho Markov: peça pequena no fim da passada que corrige as probabilidades do rascunho.
- Taxa de aceitamento: quantos tokens rascunhados são confirmados na verificação, aqui 2,2 de 7 em média.
- Janela de contexto: quantos tokens cabem numa mesma chamada, aqui 131.072.
- SWE-bench Verified: prova com problemas reais de projetos abertos, filtrados e validados, que conta quantos o modelo corrige sozinho.
- SWE-bench Pro v2: a versão mais dura da mesma família de testes de correção de bugs.
- LiveCodeBench v6: prova de algoritmo com problemas novos.
- HMMT: disputa de matemática olímpica; a edição de fevereiro de 2026 entra como prova de raciocínio.
- AA-LCR: prova de raciocínio sobre contexto longo.
- Terminal-Bench 2.1: uma das 16 provas do conjunto de código, agentes e raciocínio.
- BF16 e FP8: formatos numéricos de pesos e cálculos; o BF16 ocupa mais espaço e o FP8 é compacto.
- vLLM: servidor de inferência em código aberto que expõe API compatível com OpenAI.
- Concorrência: número de pedidos atendidos ao mesmo tempo pelo servidor.
- Prompt packet: o conjunto de prompts que a Zyphra usou nas medições de velocidade.

## Para onde ir depois

Depois de entender o mecanismo e os limites, o caminho é abrir as peças originais e reproduzir a medição que interessa para você.

- Abra o card do modelo em huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion para ver a ficha técnica e o comando oficial na fonte.
- Leia o anúncio da Zyphra em zyphra.com/our-work/zaya1.5-8b-diffusion, que traz o desenho da decodificação e as tabelas de comparação.
- Consulte a documentação do vLLM em docs.vllm.ai e o código em github.com/vllm-project/vllm antes de mexer na configuração especulativa.
- Compare as licenças na fonte: Apache 2.0 em apache.org/licenses/LICENSE-2.0 e as demais nas páginas de cada modelo.
- Pratique: suba o servidor no seu hardware, rode o mesmo fluxo nos dois modos de decodificação e anote tempo por pedido, isolado e com fila.
- Explore a organização da Zyphra em huggingface.co/Zyphra para ver de onde veio o ZAYA1-8B base.

Fonte: <https://www.zyphra.com/our-work/zaya1.5-8b-diffusion>

## Além do vídeo

- O receituário do vLLM para o Ling-3.0-Tiny roda numa GPU só (TP1), em BF16, FP8 e INT4.
- O Laguna XS 2.1 cobre BF16, FP8, INT4 e NVFP4 e tem especuladores DFlash publicados.
- O Hugging Face descreve o Qwen3.5-4B como 4B de modelo de linguagem e 5B quando entra o codificador de visão.
- A tabela de hardware e formatos da comparação traz informação diferente por linha, e não um suporte comum aos quatro modelos.
- A base de treino declarada é o TiDAR, com esquema de decodificação próprio da Zyphra, e o cabeçalho Markov é inspirado no DSpark: duas linhagens técnicas citadas no anúncio.
- A Zyphra mantém um conjunto de prompts próprio, usado nas 478 medições de velocidade.
