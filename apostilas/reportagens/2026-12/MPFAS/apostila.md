# Por que um modelo pequeno acerta mais que um gigante?

_2026-12-24 · reportagem_

Este material mostra como um modelo de linguagem é construído do texto cru da web até virar um modelo de raciocínio: filtragem de dados, tokenização, arquitetura, pré-treino, distribuição em milhares de GPUs, mid-training, ajuste supervisionado e treinamento de preferência. Cada seção traz os números com o que eles significam, os limites de cada medição e o que você pode aplicar na base de conhecimento da sua própria operação.

## Antes de treinar, quase toda a web foi descartada

![De 15 trilhões de tokens do FineWeb, o FineWeb-Edu guardou 1,3 trilhão.](figuras/01-antes-de-treinar-quase-toda-a-web-foi-de.png)

_De 15 trilhões de tokens do FineWeb, o FineWeb-Edu guardou 1,3 trilhão._

Todo modelo de linguagem grande é construído em duas fases: um pré-treino com trilhões de tokens e um pós-treino que o torna útil. Mas antes das duas existe uma decisão que acontece antes do primeiro passo de treino: qual texto entra na máquina. No caso do FineWeb, da Hugging Face, essa decisão foi de corte, não de volume.

A empresa partiu de 96 coletas (snapshots) do Common Crawl, os arquivamentos públicos da web. Depois do processamento, esse material rendeu 15 trilhões de tokens. O FineWeb-Edu, a versão educacional do conjunto, guardou 1,3 trilhão de tokens de texto avaliado como tendo valor educacional — cerca de 9% do total.

Um token é o pedaço de texto que o modelo lê e escreve: uma palavra inteira quando é comum, pedaços de palavra quando é rara. É a unidade de trabalho do treino, e é nela que se contam custo, memória e tempo. Por isso a escolha de quais tokens entram decide diretamente o que o modelo vai saber e quanto vai custar ensiná-lo.

A intuição comum diz que modelo bom vem de dado demais. O preparo do corpus do FineWeb é descrito como um esforço para remover texto, não para adicionar: o crawl cru chega repetido, cheio de menu, banner e rodapé. Treinar nisso gasta máquina duas vezes no mesmo trecho e empurra o modelo a decorar em vez de generalizar.

Fonte: <https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu>

## Etapa 1 — Extrair o texto da página

A primeira etapa recebe o HTML cru, o código que descreve a aparência de uma página, e dele retira só o texto principal. Menu de navegação, anúncio e rodapé ficam de fora. É trabalho mecânico, sem sofisticação, e ainda assim define o piso de tudo que vem depois: o que não é retirado aqui passa adiante.

O peso dessa etapa vem do volume. Um rodapé idêntico presente em milhões de páginas entra no corpus milhões de vezes, e o modelo vê o mesmo texto sem nenhum contexto de página. Extrair o corpo é o que separa o texto de uma página do layout dela.

Esse pipeline é público. O código do processamento sai como datatrove, um pacote aberto no GitHub, e os conjuntos de dados ficaram publicados na Hugging Face. Quem quiser replicar o preparo tem o código e o resultado para comparar.

Fonte: <https://github.com/huggingface/datatrove>

## Etapa 2 — Filtrar idioma, URL e heurísticas

Depois da extração vem o filtro, em três frentes ao mesmo tempo. Um detector de idioma separa o texto pela língua. Uma lista de bloqueio derruba URLs de domínios que só produzem ruído. E regras heurísticas olham a forma do texto: excesso de símbolos, parágrafo sem corpo, página que é basicamente um formulário vazio.

Heurística é regra prática, não prova. Ela não entende o conteúdo, reconhece a aparência do lixo — o tipo de regra que nasce de quem cansou de ver o mesmo ruído voltar em cada coleta. Ela funciona porque é barata e roda sobre trilhões de tokens.

O limite dessa etapa é o próprio método: regra fixa detecta forma, não qualidade. Duas páginas podem passar em todas as heurísticas e uma delas não ter nenhum valor. É essa lacuna que a última etapa vem preencher.

Fonte: <https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu>

## Etapa 3 — Remover o documento repetido

A terceira etapa procura documentos quase iguais e derruba os repetidos. Quase é a palavra importante: não é só o arquivo idêntico, é a mesma informação republicada em vários lugares com pequenas mudanças.

O motivo para tirar é duplo. Texto repetido gasta máquina treinando duas vezes a mesma frase, e repetição incentiva memorização em vez de generalização: o modelo aprende a reproduzir o trecho em vez de aprender o padrão por trás dele. Um corpus cheio de repetição tende a decorar, e decorar não transfere para uma pergunta nova.

Terminado esse corte, o corpus fica menor e mais honesto. Atenção ao que essa etapa não faz: nada nela diz se o texto é bom. Ela só garante que o texto é único.

Fonte: <https://huggingface.co/datasets/HuggingFaceFW/fineweb>

## Etapa 4 — Pontuar cada página por qualidade educacional

A etapa que pesou mais do que se esperava vem por último. Um classificador montado sobre um modelo de linguagem dá uma nota de valor educacional a cada página, e o conjunto final guarda as melhores. Foi assim que nasceu o FineWeb-Edu, que ficou com 1,3 trilhão de tokens.

A troca de régua é o ponto interessante dela: a régua passou a ser máquina lendo máquina, não curadoria humana página por página. Isso é o que torna o filtro possível em escala de trilhões de tokens — e é também o que deixa a decisão invisível, porque ninguém assina embaixo do porquê cada página recebeu aquela nota.

O efeito apareceu onde todo mundo mede. Modelos pré-treinados no FineWeb-Edu subiram de forma acentuada em MMLU e ARC, benchmarks de conhecimento e raciocínio. Limpar rendeu mais que adicionar, e isso vale para a base de conhecimento da sua empresa também.

Fonte: <https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu>

## A mistura do Llama 3: nem todo token vale igual

Exemplo de como qualidade vira decisão de produto: no Llama 3, a Meta não deixou a composição do pré-treino ao acaso. A mistura final foi de aproximadamente 50% de conhecimento geral e 25% de matemática e raciocínio. Entram ainda 17% de código e 8% de tokens multilíngues.

Essas porcentagens não descrevem o pipeline, descrevem uma escolha. Quem decide quanto de matemática entra está decidindo o que o modelo deve ser capaz de fazer. O resto é execução: depois de definir a mistura, limpa-se o volume correspondente de cada tipo de texto.

Para quem monta base própria, a leitura prática é inversa à intuição comum: primeiro escreva o que o sistema precisa saber e em que proporção; depois procure o texto que sustenta cada fatia. Inverter essa ordem produz uma base grande e sem direção.

Fonte: <https://arxiv.org/abs/2407.21783>

## Tokenização: como o texto vira números

Uma rede neural não lê texto diretamente; ela opera sobre números. O tokenizador faz essa ponte: divide o texto em pedaços e converte cada pedaço em um ID inteiro, retirado de um vocabulário fixo. A maioria dos modelos usa byte pair encoding (BPE).

O BPE é treinado por repetição. Começa-se com bytes ou caracteres individuais como vocabulário; contam-se todos os pares adjacentes que aparecem no corpus; o par mais frequente é fundido em um token novo; e o processo se repete até o vocabulário atingir o tamanho desejado. O efeito é que palavras comuns viram um token só, enquanto palavras raras se dividem em pedaços reaproveitáveis — nada fica fora do vocabulário.

O tamanho do vocabulário é uma troca real. Vocabulário maior comprime o texto em menos tokens, mas aumenta as camadas de embedding e de saída. O Llama 3 usa vocabulário de 128 mil entradas: 100 mil tokens vindos do tiktoken, da OpenAI, mais 28 mil adicionados para línguas não inglesas.

Uma consequência prática vale guardar: como a contagem depende do tokenizador, comparar tokens entre modelos diferentes é sempre aproximado. O mesmo parágrafo pode render números diferentes em duas famílias de modelo.

Fonte: <https://arxiv.org/abs/2407.21783>

## A arquitetura: o Transformer que lê esses números

Quase todo modelo de linguagem em produção é um Transformer do tipo decoder-only, desenho que vem do paper Attention Is All You Need (2017), da Google, que ficou com o decodificador e deixou o encoder de lado.

Um passo para frente tem quatro partes. O embedding transforma cada ID de token em um vetor aprendido. Vem depois uma pilha de N blocos de Transformer; cada bloco tem autoatenção causal seguida de uma rede MLP, com conexões residuais e normalização envolvendo os dois. A máscara causal garante que um token só possa olhar para tokens anteriores — é isso que torna a previsão do próximo token possível. Por fim, uma cabeça de saída produz uma nota (logit) para cada entrada do vocabulário.

A autoatenção é o que permite a cada posição puxar informação de todas as posições anteriores. O paper original a define como softmax(QKᵀ/√dₖ)V, em que Q, K e V são projeções aprendidas da entrada.

Modelos modernos mantêm esse esqueleto e trocam peças. O Llama 3 405B é um Transformer denso com janela de contexto de 128 mil tokens. Janela de contexto é o comprimento máximo de texto que o modelo enxerga de uma vez.

```
softmax(QKᵀ/√dₖ)V
```

Fonte: <https://arxiv.org/abs/2407.21783>

## O pré-treino: adivinhar o próximo token, trilhões de vezes

O pré-treino usa um único objetivo: dados os tokens das posições 1 até t, prever o token t+1. Não precisa de rótulo humano, porque o próprio texto fornece a resposta em cada posição. É por isso que o pré-treino pode operar sobre trilhões de tokens: a anotação é gratuita.

Um passo de treino funciona assim: amostra-se um lote de sequências de tokens, por exemplo de 4.096 ou 8.192 tokens; o modelo faz um passo para frente e obtém uma distribuição de probabilidade sobre o vocabulário em cada posição; calcula-se a perda de entropia cruzada, que é o logaritmo negativo da probabilidade atribuída ao token verdadeiro seguinte; a perda retropropaga e gera um gradiente para cada parâmetro; e o otimizador, usualmente o AdamW, atualiza todos os parâmetros.

A máscara causal torna isso eficiente: uma sequência de 8.192 tokens rende 8.192 problemas de previsão num único passo para frente, em vez de um por vez.

O resultado dessa fase é o modelo base. Ele continua texto bem, mas não segue instruções de forma confiável — uma pergunta direta pode virar uma lista de novas perguntas. Isso não é defeito do treino, é o que o objetivo produz.

Fonte: <https://arxiv.org/abs/2406.17557>

## A conta do compute e a lição do Chinchilla

Ninguém liga a máquina sem antes repartir um orçamento fixo. Dois trabalhos definiram as regras dessa divisão. A OpenAI, com Kaplan e colaboradores (2020), mostrou que a perda cai como uma lei de potência em função do tamanho do modelo, dos dados e do compute — tendência sustentada por mais de sete ordens de magnitude.

A DeepMind refinou a divisão com o trabalho do Chinchilla. Foram mais de 400 modelos treinados, de 70 milhões a mais de 16 bilhões de parâmetros. O texto variou de 5 bilhões a 500 bilhões de tokens. A conclusão é que parâmetro e dado devem crescer juntos: dobrou o modelo, dobra o texto.

A verificação veio dentro do orçamento do Gopher: um modelo de 70 bilhões, treinado com mais tokens, bateu o de 280 bilhões. No MMLU, o de 70 bilhões marcou 67,5%, mais de 7 pontos à frente.

A estimativa que circula liga as três grandezas: o compute de treino é aproximadamente 6 vezes o número de parâmetros vezes o número de tokens. No Llama 3 405B, são 6 vezes 405 bilhões vezes 15,6 trilhões, o que dá 3,79×10²⁵ FLOPs — e bate com os 3,8×10²⁵ FLOPs que a Meta publica.

Um detalhe que mudou o modo de decidir tamanho: o Llama 3 treinou muito além da proporção que o Chinchilla considerava ótima, empurrando muitos tokens por poucos parâmetros. Isso pesa mais na formação e pesa menos em cada resposta gerada, porque roda menos matemática por token. Treinar demais um modelo menor custa mais no início e deixa a inferência mais barata — a velha troca de quem coloca IA em produção: pagar na obra para pagar menos no boleto.

```
C ≈ 6 × N × D
```

Fonte: <https://arxiv.org/abs/2203.15556>

## O limite de memória e o paralelismo em quatro direções

Um modelo de 405 bilhões de parâmetros não entra numa placa só. Em treinamento com Adam em precisão mista, cada parâmetro pede cerca de 16 bytes entre peso, gradiente e estado do otimizador. Dá uns 6,5 terabytes antes de contar as ativações. A conta de memória explode muito antes da conta de inteligência.

O paper da ZeRO, da Microsoft, quantificou o problema: em paralelismo simples de dados, a memória estourava por volta de 1,4 bilhão de parâmetros numa GPU de 32 GB. A solução foi parar de copiar tudo em cada máquina e distribuir estado do otimizador, gradiente e parâmetro entre as máquinas. Isso virou o DeepSpeed, e o FSDP do PyTorch segue a mesma lógica até hoje.

O Llama 3 foi além e combinou quatro formas de fatiar o problema ao mesmo tempo, o que a Meta chama de 4D parallelism. Cada dimensão corta uma coisa diferente e cobra um preço diferente, como na lista a seguir.

O resultado medido foi de 38% a 43% de aproveitamento dos FLOPs do modelo (MFU) em BF16. Com 16.384 GPUs e sequências de 8 mil tokens, chegou a 41%. Ou seja: mesmo com o melhor particionamento disponível, mais da metade da capacidade das placas não virou aprendizado.

- Tensor (TP): fatia as matrizes de peso de cada camada. O custo é o tráfego pesado, por isso ele fica dentro de um servidor.
- Contexto (CP): fatia o comprimento da sequência. É necessário para sequências de 128 mil tokens.
- Pipeline (PP): fatia grupos de camadas. O custo são as bolhas de tempo ocioso entre os estágios.
- Dados / FSDP (DP): fatia o lote e os estados do modelo. O custo é a sincronização de gradientes pelo cluster.

Fonte: <https://arxiv.org/abs/1910.02054>

## 466 interrupções em 54 dias

![466 interrupções em 54 dias no pré-treino do Llama 3, e 419 delas inesperadas.](figuras/12-466-interrupcoes-em-54-dias.png)

_466 interrupções em 54 dias no pré-treino do Llama 3, e 419 delas inesperadas._

Falha é rotina nessa escala. Numa janela de 54 dias, o pré-treino do Llama 3 sofreu 466 interrupções de job, e 419 delas foram inesperadas.

Cerca de 78% tiveram causa confirmada ou suspeita em hardware, e problema de GPU respondeu sozinho por 58,7% dos casos. O número importa porque mostra onde está o gargalo operacional: não é o algoritmo, é a máquina.

A consequência de engenharia é direta: checkpoint frequente e reinício rápido são infraestrutura central de treino, não capricho. Um checkpoint é a cópia do estado do modelo que permite voltar a treinar do ponto salvo em vez de recomeçar do zero. Sem ela, cada uma dessas interrupções não tem de onde voltar.

Fonte: <https://arxiv.org/abs/2407.21783>

## Os três estágios do treino do Llama 3 405B

Um treino grande não é uma passada plana. O paper do Llama 3 divide o treino do 405B em três estágios, e o primeiro é o pré-treino inicial.

Nele, o otimizador AdamW trabalha com taxa de aprendizado de pico de 8×10⁻⁵. A taxa não começa no pico: ela sobe em linha reta durante 8.000 passos, que é o aquecimento, e depois cai por curva de cosseno até 8×10⁻⁷ ao longo de 1,2 milhão de passos. A taxa de aprendizado é o tamanho do passo que cada atualização dá; começar alto demais desestabiliza o treino no começo, e terminar perto de zero permite assentar o que foi aprendido.

O lote também cresce junto com o treino, o que estabiliza a fase inicial: primeiro treina-se com sequências curtas e lotes menores, e só depois se aumenta o volume visto por passo. Os números da lista a seguir dizem quantos tokens o modelo vê em cada atualização, ao longo da corrida.

- De 0 a 252 milhões de tokens vistos: lote de 4 milhões de tokens, com sequência de 4.096.
- De 252 milhões a 2,87 trilhões de tokens vistos: lote de 8 milhões de tokens, com sequência de 8.192.
- Depois de 2,87 trilhões de tokens vistos: lote de 16 milhões de tokens, com sequência de 8.192.

Fonte: <https://arxiv.org/abs/2407.21783>

## Mid-training: contexto longo e o ajuste final

O segundo estágio alonga a janela de contexto: de 8 mil para 128 mil tokens, em 6 incrementos. Foram cerca de 800 bilhões de tokens nessa fase. Alongar contexto não é trocar um número de configuração: o modelo precisa aprender a usar informação distante, e isso exige treino com sequências realmente longas.

O terceiro estágio é o annealing: nos 40 milhões de tokens finais, a taxa de aprendizado cai linearmente até zero e as fontes de melhor qualidade são reforçadas na mistura. A Meta ainda faz a média dos checkpoints dessa fase para entregar o modelo base.

Hoje os estágios 2 e 3 têm nome: mid-training. É onde comprimento de contexto, qualidade de dado e foco de domínio recebem o último empurrão antes do pós-treino. Repare que é exatamente ali que a qualidade do dado volta a pesar, com as fontes melhores puxadas para cima na mistura.

Fonte: <https://arxiv.org/abs/2407.21783>

## SFT: ensinar o formato da resposta

Ao fim do pré-treino existe um modelo base que continua texto bem e não é assistente. O fine-tuning supervisionado (SFT) resolve isso treinando pares de pedido e resposta. A receita é a mesma do pré-treino — a perda é a entropia cruzada do próximo token — mas duas coisas mudam.

A primeira mudança é o dado: conversas curadas, escritas por pessoas ou geradas por modelos e depois filtradas. A segunda é a máscara: a perda costuma ser calculada só nos tokens da resposta, nunca nos tokens do pedido. Sem a máscara, o modelo gastaria aprendizado aprendendo a repetir a pergunta.

A OpenAI montou o InstructGPT com demonstrações escritas por anotadores sobre pedidos reais da API, e o resultado foi a prova mais direta da força do pós-treino: um modelo de 1,3 bilhão de parâmetros depois do alinhamento foi preferido pelos avaliadores ao GPT-3 base de 175 bilhões naquela distribuição de pedidos. Mudar comportamento rendeu mais do que multiplicar os parâmetros por 100.

No Llama 3 a coleta foi automatizada por amostragem com rejeição: a Meta gerava várias respostas para o mesmo pedido, pontuava cada uma com um modelo de recompensa e ficava com a melhor. O ajuste rodou com taxa de 10⁻⁵, entre 8,5 mil e 9 mil passos, e o processo se repetia em rodadas, cada uma partindo de um modelo mais forte.

Fonte: <https://arxiv.org/abs/2203.02155>

## Três caminhos para ensinar preferência

O SFT mostra respostas boas. O treinamento de preferência ensina qual de duas respostas é melhor — um sinal mais barato de coletar do que demonstrações completas. Hoje há três caminhos, e cada um corta o problema por um lado.

No RLHF, usado no InstructGPT, a receita tem três passos: ajuste supervisionado com demonstrações; coleta de rankings humanos das saídas do modelo para treinar um modelo de recompensa que as prediga; e otimização do modelo ajustado contra essa recompensa com PPO, mais uma penalidade que mantém o modelo perto do original.

No DPO, desenvolvido em Stanford, a mesma meta é alcançada sem reforço: é uma perda de classificação sobre o par de resposta escolhida e rejeitada, sem modelo de recompensa separado e sem amostragem durante o treino. A Meta usou DPO no Llama 3 com beta de 0,1 e taxa de 10⁻⁵.

Na Constitutional AI, da Anthropic, a maior parte dos rótulos de dano feitos por gente é substituída por feedback de IA: uma lista escrita de princípios guia a autocrítica e a revisão em uma fase supervisionada, e um modelo de preferência treinado por IA fornece a recompensa na fase de reforço.

- RLHF (com PPO): usa modelo de recompensa; roda loop de reforço; a preferência vem de rankings humanos.
- DPO: não usa modelo de recompensa separado (é implícito); não roda loop de reforço; trabalha com pares de escolha humana ou de IA.
- Constitutional AI: usa modelo de recompensa treinado por IA; roda loop de reforço; a preferência vem de feedback de IA guiado por princípios.

Fonte: <https://arxiv.org/abs/2305.18290>

## Reforço com recompensa verificável e o GRPO

O estágio mais novo ensina raciocínio com reforço sobre tarefas que podem ser conferidas. Resultado de conta e teste de código se corrigem sozinhos, sem juiz humano — a recompensa não depende de opinião.

A DeepSeek deixou isso mais barato com o GRPO (Group Relative Policy Optimization). O PPO precisa de um modelo crítico de valor tão grande quanto a política; o GRPO joga esse modelo fora e constrói sua referência a partir de um grupo de amostras, como na lista a seguir.

O efeito foi medido no DeepSeekMath: o GRPO levou o GSM8K de 82,9% para 88,2% e o MATH de 46,8% para 51,7%. São ganhos de alguns pontos percentuais em benchmarks de matemática — o que se pode concluir é que o método funcionou naquele treino e naquela comparação; o que não se conclui dele é que o mesmo ganho apareceria em outra base ou outra tarefa.

- Amostra-se um grupo de G respostas para o mesmo pedido.
- Cada resposta é pontuada — por exemplo, 1 se a resposta final da conta estiver correta.
- A vantagem de cada resposta é a sua recompensa menos a média do grupo, dividida pelo desvio-padrão do grupo.
- As respostas acima da média do grupo são empurradas para cima, as abaixo são empurradas para baixo.

Fonte: <https://arxiv.org/abs/2402.03300>

## DeepSeek-R1: o raciocínio apareceu sem ensino — e o caminho de volta

O DeepSeek-R1 levou a lógica ao extremo. Na versão R1-Zero, o GRPO rodou direto sobre o modelo base, sem nenhuma etapa supervisionada antes. Cadeias longas de raciocínio surgiram sozinhas.

Só que o preço apareceu no texto: as saídas tinham legibilidade ruim e misturavam idiomas. O modelo aprendeu a pensar em etapas longas sem ter aprendido a se apresentar.

A receita final admitiu o caminho de volta: dados de cold-start supervisionado e vários estágios alternando ajuste supervisionado e reforço. É a mesma lição do FineWeb, agora no pós-treino: curadoria venceu volume outra vez.

Fonte: <https://arxiv.org/abs/2501.12948>

## Como se mede cada estágio

Cada estágio é medido sozinho, e isso é o que separa time que aprende de time que aposta. A sequência de medição vai do sinal mais barato e mais interno até o sinal mais próximo do uso real.

- [ ] Acompanhar a perda durante o pré-treino: ela deve cair ao longo da corrida.
- [ ] Rodar benchmarks de conhecimento e raciocínio, como MMLU, GSM8K e MATH, depois do pré-treino.
- [ ] Rodar testes de preferência humana e de preferência de modelo no pós-treino.
- [ ] Conferir se o ganho apareceu nos dois lugares: ganho que aparece na perda mas não em tarefas de fora costuma indicar contaminação ou overfitting — o modelo decorou a prova.
- [ ] Aplicar a mesma régua em projeto próprio, do primeiro lote ao último, em vez de medir só o resultado final.

Fonte: <https://arxiv.org/abs/2406.17557>

## O que você pode fazer

A decisão de quem monta base de conhecimento para IA não é juntar mais texto, é escrever a regra de exclusão. A ordem abaixo é a mesma que fez 15 trilhões de tokens virarem 1,3 trilhão.

1. Comece extraindo o corpo da página: retire menus, anúncios e rodapés do HTML antes de qualquer outra coisa. O resultado esperado é texto de página, não layout de página.
2. Filtre por idioma e derrube as URLs de domínios que só produzem ruído, além das páginas sem corpo de prosa. O resultado esperado é um corpus numa língua só e sem as páginas que passam nas regras mas não têm conteúdo.
3. Derrube o que se repete: procure documentos quase iguais dentro da base. O resultado esperado é uma base menor e sem repetição, que não gasta máquina duas vezes na mesma frase.
4. Só depois deixe um classificador pontuar qualidade e guarde as melhores páginas. O resultado esperado é um subconjunto das sobras, escolhido por valor e não por volume.
5. Escreva a mistura antes de coletar: defina quanto de cada tipo de conteúdo a base deve ter, como fez a Meta no Llama 3. O resultado esperado é uma base com direção, e não uma pilha grande de texto.
6. Aplique a mesma régua de medição em cada etapa, e desconfie de ganho que aparece só numa métrica interna.

Fonte: <https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu>

## O que conferir

Alguns números deste assunto separam bem de mal uso. Vale saber o recorte de cada um antes de repeti-los.

- Comparar contagem de tokens entre modelos é aproximado: a contagem depende do tokenizador de cada modelo.
- Vocabulário maior comprime o texto em menos tokens, mas aumenta as camadas de embedding e de saída — não é escolha gratuita.
- O modelo base não é assistente: ele continua texto bem, mas não segue instruções de forma confiável. Antes de avaliar qualquer resultado, confirme em qual estágio o modelo estava.
- Os 38% a 43% de aproveitamento de FLOPs são a eficiência medida no treino do Llama 3 em BF16, não um teto geral para qualquer treino.
- A nota de valor educacional vem de um classificador montado sobre um modelo de linguagem: é uma régua de máquina, não curadoria humana, e o critério dela não é auditável página por página.
- Os ganhos de 82,9% para 88,2% no GSM8K e de 46,8% para 51,7% no MATH são do DeepSeekMath com GRPO, na comparação feita naquele trabalho.
- A preferência do modelo de 1,3 bilhão sobre o GPT-3 base de 175 bilhões vale naquela distribuição de pedidos, medida por avaliadores humanos no InstructGPT.
- Ganho que aparece na perda mas não em tarefas de fora é sinal de alerta: contaminação ou overfitting. Aqui entra revisão humana, porque nenhuma métrica interna prova que o teste não foi memorizado.
- No R1-Zero, o reforço direto no modelo base produziu raciocínio longo com saída de legibilidade ruim e idiomas misturados — o que mostra que métrica de recompensa não garante uso apresentável.

Fonte: <https://arxiv.org/abs/2407.21783>

## Glossário

- Token: pedaço de texto que o modelo lê e escreve; a unidade de contagem do treino.
- Tokenizador: programa que divide o texto em tokens e converte cada um em um número.
- BPE (byte pair encoding): método de treino do tokenizador que funde repetidamente o par mais frequente do corpus.
- Vocabulário: lista fixa de tokens que o modelo conhece; no Llama 3, 128 mil entradas.
- Perda (loss): medida de quão errada a previsão do modelo está; quanto menor, melhor.
- Entropia cruzada: a função de perda usada no pré-treino e no SFT, baseada na probabilidade do token correto.
- Taxa de aprendizado: o tamanho do passo que cada atualização dos parâmetros dá.
- AdamW: o otimizador que atualiza os parâmetros a partir dos gradientes.
- Aquecimento (warmup): subida da taxa de aprendizado no começo do treino, em linha reta.
- Annealing: queda da taxa de aprendizado no fim do treino, até zero.
- Lote (batch): quantidade de sequências processadas antes de cada atualização.
- Checkpoint: cópia do estado do modelo que permite retomar o treino de um ponto salvo.
- Janela de contexto: comprimento máximo de texto que o modelo enxerga de uma vez.
- Precisão mista: treino que combina formatos numéricos diferentes para economizar memória.
- FLOPs: unidade de quantidade de cálculo; o compute de treino é estimado em cerca de 6 vezes parâmetros vezes tokens.
- MFU (model FLOPs utilization): fração da capacidade teórica das GPUs que virou cálculo útil.
- ZeRO: técnica de fatiar estado do otimizador, gradiente e parâmetro entre as máquinas em vez de copiá-los.
- 4D parallelism: combinação de paralelismo de tensor, contexto, pipeline e dados no mesmo treino.
- Modelo base: resultado do pré-treino; continua texto bem, mas não segue instruções de forma confiável.
- Mid-training: fase intermediária que alonga o contexto e faz o ajuste final de qualidade de dado.
- SFT (fine-tuning supervisionado): treino em pares de pedido e resposta, com a perda só sobre a resposta.
- Amostragem com rejeição: gerar várias respostas, pontuá-las e manter a melhor.
- RLHF: ajuste por reforço usando um modelo de recompensa treinado com rankings humanos.
- PPO: algoritmo de reforço usado no RLHF, que exige um modelo crítico de valor.
- DPO (Direct Preference Optimization): treino direto sobre pares de resposta escolhida e rejeitada, sem reforço e sem modelo de recompensa separado.
- Constitutional AI: abordagem em que princípios escritos guiam a autocrítica e a recompensa vem de IA.
- GRPO (Group Relative Policy Optimization): variante de reforço que elimina o modelo crítico e usa média e desvio do próprio grupo de respostas.
- Recompensa verificável: pontuação que se confere sozinha, como resultado de conta ou teste de código.
- Contaminação: situação em que o teste já estava nos dados de treino e o ganho é falso.
- Overfitting: o modelo decora o que viu em vez de aprender o padrão.

## Para onde ir depois

Pratique a ordem inteira em algo pequeno: pegue um conjunto de documentos seu, aplique extração, filtro, deduplicação e pontuação de qualidade nessa sequência, e meça o antes e o depois. Os materiais abaixo são a fonte de cada parte do caminho.

- The FineWeb Datasets: Decanting the Web for the Finest Text Data at Scale — o paper que descreve o pipeline de dados: https://arxiv.org/abs/2406.17557
- datatrove — o código aberto do pipeline de preparo de dados: https://github.com/huggingface/datatrove
- Conjunto FineWeb-Edu, a versão educacional com 1,3 trilhão de tokens: https://huggingface.co/datasets/HuggingFaceFW/fineweb-edu
- Conjunto FineWeb, o corpus completo antes do corte educacional: https://huggingface.co/datasets/HuggingFaceFW/fineweb
- Common Crawl, a origem das coletas: https://commoncrawl.org/
- The Llama 3 Herd of Models — mistura de dados, estágios de treino, paralelismo e falhas: https://arxiv.org/abs/2407.21783
- Training Compute-Optimal Large Language Models (Chinchilla) — a proporção entre parâmetros e tokens: https://arxiv.org/abs/2203.15556
- ZeRO: Memory Optimizations Toward Training Trillion Parameter Models — por que fatiar a memória é necessário: https://arxiv.org/abs/1910.02054
- DeepSpeed — implementação da ideia ZeRO: https://www.deepspeed.ai/
- Documentação do FSDP do PyTorch: https://pytorch.org/docs/stable/distributed.fsdp.html
- Training language models to follow instructions with human feedback (InstructGPT) — SFT e RLHF: https://arxiv.org/abs/2203.02155
- Direct Preference Optimization — o caminho sem reforço: https://arxiv.org/abs/2305.18290
- Constitutional AI: Harmlessness from AI Feedback — recompensa vinda de IA: https://arxiv.org/abs/2212.08073
- DeepSeekMath — o GRPO e os números de GSM8K e MATH: https://arxiv.org/abs/2402.03300
- DeepSeek-R1 — reforço direto no modelo base e a receita final: https://arxiv.org/abs/2501.12948

## Além do vídeo

- Modelos Mixture-of-Experts trocam o bloco MLP de cada camada por muitos MLPs especialistas e roteiam cada token para alguns deles, em vez de usar um único MLP.
- O guia descreve sete estágios até o lançamento — dados, tokenização, arquitetura, pré-treino, mid-training, ajuste supervisionado e treinamento de preferência e reforço — em que os cinco primeiros constroem o modelo base e os dois últimos o transformam em assistente.
