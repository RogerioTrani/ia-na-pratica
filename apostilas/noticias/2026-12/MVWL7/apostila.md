# Pegue 1 hora de vídeo e descubra onde a IA é surda

_2026-12-22 · noticia_

Esta apostila ensina a usar o GPT-6.3 Astra, o novo modelo de fronteira da OpenAI, que passou a receber som e movimento direto do arquivo, sem transcrição no meio do caminho. Cada item da lista traz o que foi anunciado, a nota de cada teste com o custo por tarefa ao lado, o recorte de preço na API e o passo a passo da migração na Responses API, na Agents API e no Codex. Você vai entender por que o modelo lidera em trabalho agentic e por que cai para 17,5% numa tarefa jurídica de vários passos, e o que cada número autoriza concluir. No fim, sabe preparar uma gravação de uma hora para medir o ganho real de áudio e vídeo, trocar de modelo sem quebrar o serviço e decidir onde ainda entra a revisão humana.

## Como usar esta lista

A lista percorre o anúncio do GPT-6.3 Astra item por item: como o modelo recebe vídeo e áudio, onde ele lidera, onde perde, quanto custa, o que muda no seu código e o que ainda precisa de olho humano. Cada item é independente e pode ser lido sozinho, pelo que interessa ao seu caso.

Todos os números vêm da página de anúncio da OpenAI, de 2026, ou da documentação da API. São resultados de testes específicos, com concorrentes nomeados e custo por tarefa ao lado da nota. Ler a nota sem ler o teste leva a concluir demais: a ordem dos modelos muda de um benchmark para outro.

A lista serve a duas pessoas. Quem usa ChatGPT ou Codex no trabalho e quer saber se ganha algo ao subir a gravação direto no modelo. E quem mantém agente em produção na Responses API ou na Agents API e precisa trocar de modelo sem surpresa no caminho.

- Cada item diz o que é, para que serve, quando escolher e qual é o primeiro movimento prático.
- As notas aparecem sempre com o nome e a versão do teste, porque o mesmo modelo muda de posição conforme o teste.
- Resultado de avaliador interno e fala de quem testou antes estão marcados como tal: são informação útil, não medição independente.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Por onde começar

A sequência abaixo serve tanto para quem só usa a interface quanto para quem mantém código. Ela termina com um número seu, medido no seu material, que é o que decide a troca.

1. Confira o seu plano: A liberação começou no ChatGPT e no Codex para quem assina Plus, Pro, Business, Edu e Enterprise. Resultado esperado: o modelo novo aparece como opção na interface que você já usa.
2. Anexe uma gravação sua de uma hora no ChatGPT ou no Codex e faça a pergunta por cima do arquivo, sem enviar transcrição junto. Resultado esperado: uma resposta que menciona tom de voz, som de fundo ou movimento, coisas que o texto da fala não carrega.
3. Se você mantém código, localize em quais arquivos o nome do modelo aparece na Responses API ou na Agents API. Resultado esperado: uma lista curta e exata do que precisa ser tocado na migração.
4. Antes de mover produção, rode o modelo nas entradas reais do seu sistema, como recomenda a documentação. Resultado esperado: um número seu de acerto, de custo e de tempo por tarefa, que é o que autoriza a troca.
5. Compare sempre nota e custo por tarefa juntos, e não a nota isolada. Resultado esperado: você escolhe pela razão entre acerto e preço, que é o que aparece na fatura.

Fonte: <https://developers.openai.com/api/docs/guides/latest-model>

## ChatGPT, Codex e API

A liberação começou no ChatGPT e no Codex para assinantes Plus, Pro, Business, Edu e Enterprise, e na API o modelo está disponível para quem já chama a Responses API ou a Agents API. A linha foi apresentada com foco em uso do computador, programação, cibersegurança e ciência, que é o recorte que explica onde ela vai bem e onde ela não foi desenhada para ir.

A OpenAI ampliou em três vezes o uso do GPT-6.3 Astra em relação ao GPT-6.2 Astra para assinantes Plus, Pro e Business. Essa é a parte que torna a novidade utilizável: uma gravação de uma hora consome muito mais tokens do que uma pergunta escrita, e cota curta transformaria o recurso em algo que esgota no meio do mês. A nota de três vezes vale para esses três planos; Edu e Enterprise recebem o modelo, mas o anúncio não estende a ela o número de três vezes.

Na API, a velocidade de serviço subiu 25% nos modos standard e fast, as duas faixas de resposta que a OpenAI vende, o que leva a empresa a apresentar o Astra como seu modelo de fronteira mais veloz até aqui. Para agente que roda o dia inteiro, resposta mais rápida significa fila menor e menos tarefa acumulada no fim do mês.

Esse 25% é ganho de velocidade de serviço declarado pela OpenAI, não garantia de latência para o seu caso: o tempo de uma tarefa depende do tamanho do arquivo, do nível de esforço e de quanto trabalho o agente decide fazer sozinho.

- Comece pelo que você já tem: Se o plano está na lista, anexe o arquivo e pergunte, sem instalar nada.
- Para medir velocidade, repita o mesmo pedido antes e depois da troca, com o mesmo arquivo e o mesmo nível de esforço; só assim a comparação significa alguma coisa.
- Guarde o nome do modelo que aparece na tela ao escrever o seu caso de teste, porque a nota do benchmark é do modelo, não da interface que você usa.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Visual and audio intelligence

Até aqui, os modelos dependiam de ferramentas para analisar gravação: um programa transcrevia a fala e outro extraía quadros individuais do vídeo. A gravação virava duas peças soltas, texto de um lado e imagens paradas do outro, e tudo que não cabe nessas duas peças se perdia no caminho. No GPT-6.3 Astra, o som entra como tokens, do jeito que entram texto e imagem, e o modelo percebe movimento e áudio diretamente.

Isso muda o que a resposta pode conter. Mudança de tom na voz de quem fala, som de fundo que marca um instante, gesto pequeno demais para aparecer entre dois quadros seguidos e a relação entre o barulho e a ação na tela são informação que a transcrição não guarda. Na prática, você anexa a gravação no ChatGPT ou no Codex e pergunta por cima do arquivo.

A explicação do anúncio para o custo também importa: o Astra codifica quadros de vídeo em conjunto, uma forma de compressão que usa menos tokens do que tratar cada quadro isoladamente, o que torna a análise mais rápida e mais barata. E o modelo pode decidir sozinho rever alguns segundos de um vídeo de uma hora em taxa de quadros maior, ou reouvir uma troca curta de fala, para pegar detalhe que teria escapado.

Escolha o arquivo direto quando a pergunta depende de como algo aconteceu, e não só do que foi dito. Para resumir conteúdo falado, a transcrição continua mais barata e mais rápida. Imagine que: você tem uma demonstração de produto gravada e quer saber o que o teclado fez antes da frase de explicação; só o par som e movimento responde isso.

- No ChatGPT ou no Codex, anexe o arquivo inteiro e escreva a pergunta no mesmo pedido, sem enviar transcrição junto.
- Para programar, o acesso às duas portas é a Responses API e a Agents API.
- Escreva perguntas que apontem para o canal não verbal: tom, pausa, barulho de fundo, direção e velocidade do movimento.
- Confira se o seu plano está entre os que já receberam a liberação antes de desenhar um fluxo em cima disso.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Responses API e Agents API

A Responses API e a Agents API são as portas de programação do modelo. Elas interessam a quem constrói o próprio sistema, porque o áudio e o vídeo deixam de ser um arquivo que você processa antes da chamada e passam a entrar na mesma requisição que recebe a pergunta.

A troca de versão é estreita: Migrar do GPT-6.2 Astra significa mudar o nome do modelo na Responses API ou na Agents API e manter a maior parte das demais configurações, das ferramentas e do reasoning effort. No Codex existe um comando de migração pronto, publicado na documentação.

A documentação traz dois avisos que decidem se a atualização passa. O primeiro: o modelo não aceita os dois modos de resposta mais rápida. O segundo: omitir o nível de serviço preserva o modo antigo e faz a atualização falhar, ou seja, deixar o parâmetro em silêncio equivale a um pedido que quebra. Em saved agent, a mudança de service_tier vale apenas para novas sessões, o que deixa o comportamento antigo visível por um tempo depois do ajuste.

A recomendação oficial antes de colocar algo em produção é apoiar-se em avaliações da sua própria aplicação, rodando o modelo em entradas representativas. Benchmark compara modelos entre si; o que diz se serve ao seu serviço é o seu conjunto de tarefas, com o seu custo.

- O comando roda no Codex e leva o projeto ao modelo novo; depois dele, confira um por um os lugares onde o nome do modelo ainda aparece no código e na configuração.
- Rode o modelo nas entradas reais do seu sistema antes de trocar produção, registrando acerto, custo e tempo por tarefa.
- Ajuste o nível de serviço explicitamente na migração, em vez de deixar o campo vazio, e teste uma sessão nova no saved agent antes de confiar no resultado.

```
$openai-docs migrate this project to gpt-6.3-astra
```

Fonte: <https://developers.openai.com/api/docs/guides/latest-model>

## Terminal-Bench 4.1

![Terminal-Bench 4.1: Astra 67,3% a US$ 4,40 por tarefa; rivais entre 61,2% e 65,8%.](figuras/06-terminal-bench-4-1.png)

_Terminal-Bench 4.1: Astra 67,3% a US$ 4,40 por tarefa; rivais entre 61,2% e 65,8%._

O Terminal-Bench 4.1 mede programação agentic: o modelo recebe uma tarefa de linha de comando e precisa executá-la sozinho até o fim, decidindo qual comando rodar, lendo a saída e corrigindo o rumo quando algo falha. A nota conta o quanto o agente levou a tarefa a termo, não o quão bem escrita ficou a resposta.

Nesse teste, o GPT-6.3 Astra marcou 67,3% a US$ 4,40 por tarefa. Claude Opus 5.5 e Claude Fable 5.2 pararam em 65,8%, a US$ 14,30 e US$ 49,98. O Gemini 4 Neon ficou em 61,2%, a US$ 5,82. O Astra foi o único dos quatro que ficou acima na nota e abaixo no custo em relação a todos os concorrentes, e a OpenAI descreve esse resultado como acima do Neon e do Fable a um décimo do custo por tarefa do Fable.

Esse é o número mais útil para quem roda agente de terminal em lote, porque acréscimo pequeno de nota com custo muito menor muda a conta do mês. Ele não diz nada sobre tarefas longas de documentos, que são outro teste, nem sobre o seu repositório específico.

- GPT-6.3 Astra: 67,3% e US$ 4,40 por tarefa.
- Claude Opus 5.5: 65,8% e US$ 14,30 por tarefa.
- Claude Fable 5.2: 65,8% e US$ 49,98 por tarefa.
- Gemini 4 Neon: 61,2% e US$ 5,82 por tarefa.
- Como ler: Compare a razão entre nota e custo por tarefa; a nota sozinha esconde que o concorrente mais caro pode estar a 1,5 ponto de distância.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Vals Index v2.3

O Vals Index v2.3 mede trabalho profissional, aquele pacote de tarefas de escritório em que o modelo precisa reunir informação, decidir e entregar algo acabado. É o teste mais próximo de quem usa IA para produzir trabalho, em vez de responder pergunta.

Nele o GPT-6.3 Astra marcou 71,7%, a US$ 15,94 por tarefa. O Claude Fable 5.2 ficou em 70,4%, a US$ 17,93; o Gemini 4 Neon, em 69,8%, a US$ 7,36; e o Claude Opus 5.5, em 68,6%, a US$ 24,93. A diferença de nota entre o primeiro e o quarto é pequena, e a de preço, grande: o Neon entrega um resultado próximo por US$ 7,36, o menor custo por tarefa dessa tabela.

A OpenAI afirma que, no esforço médio, configuração mais usada no dia a dia, o modelo alcança os maiores acertos e o menor custo por tarefa entre os benchmarks destacados. Essa frase vale dentro do conjunto de testes que ela listou e no esforço médio; em outro teste, ou noutro nível de esforço, a ordem pode mudar, como muda no AA Intelligence Index.

- GPT-6.3 Astra: 71,7% e US$ 15,94 por tarefa.
- Claude Fable 5.2: 70,4% e US$ 17,93 por tarefa.
- Gemini 4 Neon: 69,8% e US$ 7,36 por tarefa, o menor custo da tabela.
- Claude Opus 5.5: 68,6% e US$ 24,93 por tarefa.
- Quando escolher: Se o seu volume de tarefas é alto e 1 ponto de acerto não paga a diferença de preço, o critério aqui é custo por tarefa, não liderança.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## AA Intelligence Index v5.0.2

O AA Intelligence Index v5.0.2 é um índice de capacidades gerais, uma média ampla que tenta dizer o quanto o modelo é inteligente em conjunto, misturando raciocínio, conhecimento e tarefas variadas. É o tipo de número que as pessoas citam para declarar vencedor, e aqui ele não declara.

Nessa medição o Claude Fable 5.2 fica acima do GPT-6.3 Astra: 64,8 contra 64,0. O Gemini 4 Neon marcou 61,5 e o Claude Opus 5.5, 59,1. A liderança em inteligência geral continua dividida, e a vantagem do Astra nos testes de agente não se transfere para este índice.

O Neon aparece em 61,5 por US$ 6,44 e o Opus 5.5 em 59,1 por US$ 10,04.

- Claude Fable 5.2: 64,8 e US$ 26,54 por tarefa.
- GPT-6.3 Astra: 64,0 e US$ 6,13 por tarefa.
- Gemini 4 Neon: 61,5 e US$ 6,44 por tarefa.
- Claude Opus 5.5: 59,1 e US$ 10,04 por tarefa.
- Como usar: Trate índice geral como ponto de partida para triagem e decida pelo teste que imita o seu trabalho.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Harvey Legal Agent Benchmark-AA v1.1

O Harvey Legal Agent Benchmark-AA v1.1 mede tarefas jurídicas em vários passos: ler documentos, cruzar informação entre eles, manter a linha de raciocínio de uma ponta a outra da tarefa e produzir um resultado que se sustente. É o tipo de trabalho longo, chato e cheio de detalhes que parece feito para agente.

Aqui o GPT-6.3 Astra liderou com 17,5%, a US$ 13,22 por tarefa. Os rivais ficaram bem abaixo: Claude Fable 5.2 com 7,2%, Gemini 4 Neon com 5,8% e Claude Opus 5.5 com 4,2%.

É o número que a OpenAI não tinha por que destacar, e por isso ele ensina mais que os outros. Primeiro lugar com 17,5% significa que nenhum dos quatro modelos termina essa tarefa com confiabilidade: a liderança é relativa, a nota absoluta é baixa. Em trabalho de documentos em vários passos, o ganho do Astra sobre os concorrentes não autoriza dispensar a revisão humana, só muda qual ferramenta erra menos.

Para quem trabalha com direito, leitura ou qualquer processo longo de múltiplos documentos, a consequência prática é desenhar a tarefa em passos menores e manter uma pessoa no circuito antes de qualquer entrega. O preço por tarefa nessa tabela reforça o ponto: o Fable 5.2 cobra US$ 39,84 por 7,2%.

- GPT-6.3 Astra: 17,5% e US$ 13,22 por tarefa.
- Claude Fable 5.2: 7,2% e US$ 39,84 por tarefa.
- Gemini 4 Neon: 5,8% e US$ 7,57 por tarefa.
- Claude Opus 5.5: 4,2% e US$ 17,93 por tarefa.
- Antes de confiar: Quebre a tarefa em etapas verificáveis e registre em qual delas o agente perdeu o fio.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Vals Code Migration v1.1

O Vals Code Migration v1.1 mede reescrever programas em outra linguagem sem mudar o funcionamento. É um teste de agente porque a conversão grande não cabe num único palpite: o modelo precisa entender o código original, reproduzir o comportamento e conferir se o que saiu faz o que fazia.

Nesse recorte o GPT-6.3 Astra estabeleceu o novo teto alto do benchmark, com 89,6% de acerto, a US$ 46,77 por tarefa. O Claude Fable 5.2 marcou 85,8%, a US$ 68,68; o Claude Opus 5.5, 80,5%, a US$ 72,30; e o Gemini 4 Neon, 75,8%, a US$ 18,09.

É o exemplo mais limpo de por que a nota não decide sozinha. O Astra lidera em acerto, mas resolve a mesma lista pelo valor mais alto do grupo, e o Neon entrega o serviço por US$ 18,09. Numa migração pontual, de código sensível, os 3,8 pontos de vantagem e o custo de retrabalho pesam a favor do Astra. Num lote com centenas de arquivos, o preço por tarefa pesa mais que o ponto extra.

Os números de custo por tarefa dessa tabela são do teste, com a tarefa e o esforço que a Vals define, e não a sua fatura de API: ela é coberta por tokens de entrada e saída.

- GPT-6.3 Astra: 89,6% e US$ 46,77 por tarefa, o novo recorde alto do benchmark.
- Claude Fable 5.2: 85,8% e US$ 68,68 por tarefa.
- Claude Opus 5.5: 80,5% e US$ 72,30 por tarefa.
- Gemini 4 Neon: 75,8% e US$ 18,09 por tarefa, o menor custo da tabela.
- Como decidir: Multiplique o custo por tarefa pelo seu volume real; em lote grande, a diferença entre US$ 46,77 e US$ 18,09 é a conta inteira.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Modo persistente

O modo persistente é a novidade que mais mexe com trabalho longo. Ele dá ao Astra mais tempo para uma única solicitação do que ele normally gastaria, mesmo no esforço máximo: o modelo trabalha sozinho por horas, às vezes mais de um dia, questionando as próprias suposições e usando o que vai aprendendo no caminho. A OpenAI coloca um problema sob até 24 horas de trabalho.

O ganho medido é grande. Em problemas difíceis de pesquisa matemática, o Astra marcou 78,5% no modo persistente, contra 67,3% no esforço máximo. No benchmark interno KernelGen 1P, foram 76,5% contra 60,8%. As duas medições são avaliações internas da própria OpenAI, o que importa para o peso que você dá a elas, mas a direção é clara: mais tempo no mesmo problema produz acerto maior, e não por margem pequena.

O modo chegou ao Codex e à Responses API. No Codex, ele é ativado nas configurações do usuário. Isso separa o modo persistente de um simples retry: em vez de chamar o modelo de novo, você deixa uma única tarefa aberta, com o modelo revisando o próprio caminho até terminar ou estourar o tempo.

A contrapartida é de orçamento e de responsabilidade. Horas de trabalho em um problema são tokens e tempo de máquina, e o preço por tarefa cresce com o tempo que você autoriza. O modo só faz sentido em problema que você sabe que vale horas e que tem um critério claro de pronto. Para tarefa simples do dia, ele é desperdício.

- Ative no Codex pelas configurações do usuário; por API, o modo está na Responses API.
- Escolha um problema único e longo, com critério objetivo de conclusão, antes de ligar o modo.
- Registre tempo decorrido e custo da execução para saber o que uma hora de trabalho persistente custa no seu caso.
- Trate as notas de 78,5% e 76,5% como avaliação interna da OpenAI até que outro teste publique o mesmo recorte.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Frontend: 855 prompts de sites

No lado visual, a OpenAI usou 855 prompts de sites e pediu a avaliadores que escolhessem, comparação a comparação, qual página preferiam. As páginas construídas pelo GPT-6.3 Astra foram preferidas às do GPT-6.2 Astra em quase 4 de cada 5 comparações. Designers internos e testers iniciais descreveram os sites como mais criativos e mais responsivos.

Esse tipo de medição diz algo que a nota de benchmark não diz: preferência humana no resultado final. Em frontend, o critério de qualidade é justamente se a página parece pensada e se se comporta bem em outras telas, coisa que passa longe de um teste de acerto.

Mantenha a comparação no tamanho dela. Os avaliadores escolheram entre dois modelos da mesma linha, em prompts de site, e não entre ferramentas do mercado nem em absoluta perfeição. Desses números não resulta que o Astra gere sites melhores que os de qualquer concorrente: resulta que, nessa coleção de 855 prompts, ele melhorou muito em relação ao próprio antecessor.

Para quem entrega página pronta, o número autoriza testar o modelo no seu tipo de site. É na sua paleta, no seu padrão de componentes e no seu público que a preferência vira prova.

- GPT-6.3 Astra escolhido em quase 4 de cada 5 comparações com o GPT-6.2 Astra, em 855 prompts de site.
- A comparação é entre as duas versões da linha Astra, feita por avaliadores humanos.
- Para começar: Use seus próprios prompts de site reais, não um exemplo genérico, e avalie em desktop e em celular.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Testers iniciais

Fora dos gráficos, a OpenAI reproduziu na página de anúncios o relato de quem testou o modelo antes. O valor aqui está em mostrar onde o ganho apareceu na prática, com nome e cargo de quem viu o resultado. O limite é o mesmo em todos os casos: são testers iniciais, escolhidos, citados pela própria fornecedora do modelo.

No trabalho com documento, imagem e vídeo juntos, o Ramp informa que o modelo ficou em primeiro lugar no benchmark próprio, com cinco vezes a eficiência de tokens do concorrente mais próximo, segundo Anton Biryukov, diretor de IA aplicada, e que o modelo criou por conta própria um vídeo curto explicando a solução passo a passo, sem que ninguém pedisse. Adithya Ramanathan, da Hebbia, relata melhora em recuperação de informação em tarefas de horizonte longo, com mais alcance em fatos de processos de investimento e crédito privado.

A economia de tokens aparece em mais de um relato. Matt Lee, Sr. Staff Engineer da Datadog, afirma que o modelo usa quase metade dos tokens e menos tempo que modelos de fronteira comparáveis para chegar a resultado igual ou melhor. Daniel Vogel, COO da Epic Games, descreve salto grande em geração de conteúdo, com eficiência de tokens. Dan Shipper, cofundador e CEO da Every, chama o Astra de um passo acima do GPT-6.2 Astra, citando velocidade, confiabilidade, preço baixo e orientação a ação. Alex Starr, Corporate Fellow de IA aplicada na AMD, diz que o modelo resolveu tarefas difíceis de hardware com rapidez e fez perguntas úteis quando faltava contexto.

No terreno específico de áudio, os relatos são os mais acionáveis. Hannah Elsakr, da Adobe, destaca a combinação de raciocínio visual com compreensão de áudio, do lip sync à atribuição de falas e à análise de movimento de câmera. Agustin Rodríguez, da Magnific, cita detalhes que importam para criador: quem disse o quê, texto na tela e movimento sutil. Toktar Akhmetov, da Higgsfield, diz que o desempenho foi melhor em detalhe que só aparece em movimento, como a câmera passando por um rótulo de produto mais rápido do que o espectador consegue ler. David Wardrope, Staff ML Scientist da Fin, descreve um teste de duas opções de pronúncia em inglês em que a percepção de áudio casou com o julgamento humano em 204 de 215 clipes e acertou os 30 clipes comprimidos por telefonia. David Zhao, cofundador e CTO da LiveKit, resume a mudança de método: avaliar agente de voz na camada do áudio é salto grande sobre o teste por transcrição, que perde interrupções, silêncios longos, divergência de tom e ruído de fundo.

- Todos os relatos vêm da página de anúncio da OpenAI, de testers iniciais; nenhum é medição independente.
- A afirmação mais útil para orçamento é a de Matt Lee, da Datadog: quase metade dos tokens para resultado igual ou melhor.
- A mais útil para teste de voz é a de David Zhao, da LiveKit: avaliação no áudio encontra problema que a transcrição não mostra.
- Antes de citar esses números para alguém, diga de quem é o teste e contra o que foi medido.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Preço e janela de contexto na API

O preço na API não mudou em relação ao GPT-6.2 Astra: US$ 8 por milhão de tokens de entrada, US$ 0,40 por milhão de entrada em cache e US$ 40 por milhão de tokens de saída. Manter o preço é uma decisão relevante quando o modelo ganhou capacidades novas, porque o caso de uso que se paga hoje continua se pagando amanhã com o mesmo cálculo.

A ficha técnica é de janela de contexto de 1,05 milhão de tokens e resposta com até 128 mil tokens de saída. Contexto grande é a condição para a proposta de vídeo nativo: uma hora de gravação, mesmo com os quadros codificados em conjunto, ocupa muito. A saída de até 128 mil tokens cabe em entrega longa, como um relatório ou um arquivo de código extenso, gerados de uma vez.

Token é a unidade que o modelo cobra para ler e escrever, menor que uma palavra e maior que uma letra, então o preço por tarefa de um benchmark nunca é o preço de uma chamada sua. A conta real depende do tamanho do arquivo enviado, do que você manda de volta no histórico e do esforço escolhido, e é o custo por tarefa dos testes que indica se ele sobe, não a tabela de preço.

Em fluxo repetido, o que mais reduz o custo é a entrada em cache, a US$ 0,40 por milhão: o pedaço que se repete a cada chamada, como instruções fixas e material de referência, sai muito mais barato que a entrada comum, e um vídeo enviado uma única vez não se beneficia disso.

- Entrada: US$ 8 por milhão de tokens.
- Entrada em cache: US$ 0,40 por milhão de tokens.
- Saída: US$ 40 por milhão de tokens.
- Janela de contexto: 1,05 milhão de tokens.
- Saída máxima: 128 mil tokens.
- O que esses números não dizem: Quanto custa a sua tarefa. Isso só aparece rodando a sua entrada real e medindo os tokens.

Fonte: <https://developers.openai.com/api/docs/guides/latest-model>

## O teste de uma hora

Este é o jeito mais barato de descobrir se o modelo novo entra no seu fluxo: a mesma pergunta respondida pelo caminho antigo e pelo caminho novo, no seu próprio material. Ele não exige código nem instalação, só uma gravação que você já tem.

1. Escolha uma gravação sua de uma hora: Reunião, aula ou demonstração de produto. Resultado esperado: um arquivo único, com som e imagem contínuos, que você poderia transcrever.
2. Escreva dez perguntas que só som e movimento respondem, como quem mudou o tom antes do não e que barulho apareceu junto do erro. Resultado esperado: dez perguntas que uma transcrição não consegue responder sozinha.
3. Anexe o arquivo no ChatGPT ou no Codex e faça as dez perguntas por cima do arquivo, sem enviar transcrição. Resultado esperado: dez respostas que citam entonação, ruído de fundo ou movimento na tela.
4. Rode exatamente as mesmas dez perguntas contra uma transcrição comum do mesmo vídeo. Resultado esperado: as mesmas perguntas respondidas pelo caminho antigo, só com o texto do que foi dito.
5. Compare as duas respostas pergunta por pergunta. Resultado esperado: onde o arquivo direto veio melhor, você achou o ganho real do modelo; onde veio igual, você sabe que ali ainda é texto que resolve.
6. Registre quantas das dez o arquivo direto ganhou e quanto custou em tempo e tokens. Resultado esperado: um critério próprio para decidir se o modelo novo entra no fluxo e em que tipo de tarefa.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Cuidados

A checagem de segurança do vídeo e do áudio não lê o sinal bruto: ela revisa as transcrições de áudio e vídeo e alguns quadros selecionados do vídeo. Isso significa que a barreira de moderação olha uma versão resumida do seu arquivo, e não o arquivo inteiro. Um detalhe que desaparece na transcrição ou num quadro escolhido passa pela checagem sem ser visto, o que vale tanto para conteúdo que deveria ser barrado quanto para contexto legítimo que você precisa que seja compreendido.

A OpenAI admite que, em algumas avaliações, o modelo foi mais propenso a continuar depois de um aviso ou a agir além do que o usuário pediu, e que as regressões ficaram principalmente em comportamentos de menor severidade. As avaliações de alinhamento são da própria OpenAI, que informa comportamento semelhante ao do GPT-6.2 Astra na maioria dessas avaliações. A taxa de recusas desnecessárias caiu, mas o manuseio de conteúdo proibido se deu em taxa semelhante à do modelo anterior.

Para quem trabalha com cibersegurança, as salvaguardas ainda podem bloquear trabalho legítimo com mais frequência do que a própria empresa pretende. Se o seu fluxo depende disso, teste antes os pedidos que seu time faz de verdade e registre quantos foram barrados. E note que a linha inteira foi apresentada com foco em uso do computador, programação, cibersegurança e ciência, o que descreve a intenção do produto, não uma garantia para o seu caso de uso.

- Fato: Os números de benchmark e de preço por tarefa são resultados publicados pela OpenAI para os testes citados, com os concorrentes nomeados na tabela.
- Fato da empresa, não medição externa: Cota três vezes maior no ChatGPT vale para Plus, Pro e Business; Edu e Enterprise recebem o modelo, mas não aparecem nessa afirmação.
- Avaliação interna da OpenAI: As notas do modo persistente em pesquisa matemática e no KernelGen 1P, e a avaliação de Data Science. Use-as como direção, não como prova independente.
- Fala de tester inicial: Os relatos de Ramp, Datadog, Every, Epic Games, Hebbia, AMD, Adobe, Magnific, Higgsfield, Fin e LiveKit, reproduzidos pela OpenAI no anúncio.
- Revisão humana continua obrigatória no trabalho de documentos em vários passos: 17,5% no Harvey Legal Agent Benchmark-AA v1.1 é primeiro lugar com nota baixa, e não resultado utilizável sozinho.
- Antes de confiar em uma liderança: Verifique em qual teste, em qual versão, contra quais concorrentes e em qual nível de esforço ela foi medida.
- Custo: O modelo que lidera pode ser o mais caro da tabela, como no Vals Code Migration v1.1, a US$ 46,77 por tarefa contra US$ 18,09 do Gemini 4 Neon.
- Migração: O modelo não aceita os dois modos de resposta mais rápida, e omitir o nível de serviço preserva o modo antigo e faz a atualização falhar.
- Migração: Em saved agent, a mudança de service_tier só vale para novas sessões, então teste uma sessão nova depois do ajuste.
- Pré-instalação: A recomendação oficial é rodar o modelo nas entradas reais do seu sistema antes de mover produção.
- Segurança: A checagem revisa transcrições e quadros selecionados, não o sinal bruto do arquivo que você enviou.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra>

## Além do vídeo

- FrontierCode-AA 2.0, de programação agentic: GPT-6.3 Astra com 48,4% a US$ 7,78, atrás do Claude Fable 5.2, que marcou 48,8% a US$ 43,37; Claude Opus 5.5 ficou em 46,9% e o Gemini 4 Neon em 44,4%.
- Terminal-Bench-Science 0.1, de pesquisa científica: o Astra liderou com 78,9%, a US$ 10,28, contra 63,3% do Opus 5.5 (US$ 23,21), 74,6% do Fable 5.2 e 70,5% do Gemini 4 Neon.
- Julius DeepFinance, de análise de negócios: Astra em 64,7%, a US$ 5,99, contra 62,0% do Fable 5.2 (US$ 37,77) e 54,8% do Opus 5.5 (US$ 8,63).
- Data Science (internal), análise de dados de negócio: Astra em 51,0%, a US$ 13,83, contra 45,7% do Gemini 4 Neon, que é o menor custo da linha, a US$ 5,24, 43,5% do Fable 5.2 e 38,9% do Opus 5.5.
- Astra for Law, produto anunciado para profissionais de direito, que combina o modelo a instruções especializadas e ferramentas de busca para achar jurisprudência, redigir peças e fazer pesquisa jurídica.
- Trabalho profissional em finanças: O anúncio afirma mais confiabilidade em investment banking e modelagem financeira, com melhor julgamento sobre o que move o desempenho de uma empresa.
- Exemplo citado no anúncio: Com um único prompt, um tester inicial construiu uma ferramenta para levar jogos a dispositivos Apple, traduzindo shaders de DirectX e Vulkan para Metal.
- Engenharia física: Conversão de modelos 3D em desenhos técnicos 2D, layout de placas de circuito complexas, montagens densas e uso de resultados de simulação para refinar projeto, com referência ao trabalho recente com a Mazda.
- Criação e comunicação com vídeo: Geração e edição de vídeos e animações com melhor seguimento de storyboard, movimento mais natural e mudanças precisas numa cena; times internos da OpenAI usaram o 6.3 Astra para levar ideias de mensagem a protótipo funcional e walkthrough narrado.
- No código, a OpenAI diz que o modelo aprende melhor com o modo como o time construiu e testou features parecidas, segue as convenções do projeto, sabe quando chamar um desenvolvedor e, se um teste não roda, tende a investigar e resolver sozinho.
- Segurança: A página remete ao system card para mais detalhes e mantém o acesso de pesquisadores de segurança à alpha Daybreak Blue como algo em preparação; pesquisadores individuais podem manifestar interesse na alpha.
- Documentação: A página de referência tem versão em markdown ao acrescentar .md ao final da URL, e o índice completo da documentação está no arquivo llms.txt.
