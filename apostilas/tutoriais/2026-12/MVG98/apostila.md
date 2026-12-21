# Desmonte um vídeo plano por plano e saia com a receita

_2026-12-20 · tutorial_

O rea-video é um projeto de código aberto que roda na sua própria máquina, com um agente que executa comandos, e devolve a análise de um vídeo plano por plano: cada plano responde se foi filmado, gerado por IA ou escrito em código, e como refazê-lo. Depois desta apostila você consegue instalar a ferramenta com uma única frase, escolher o arquivo certo antes que a recompressão apague as provas, rodar a desmontagem, ler o relatório feito para gente e descer pelas camadas do pacote VIDEO.md que o agente consome gastando menos tokens. Você também sai sabendo validar o pacote fora do projeto, decidir quando vale ligar um modelo de visão pago, planejar o refazimento pelo modelo que você usa e ensaiar a geração sem gastar nada. No caminho estão os números de acurácia, o caso em que ferramentas locais chamaram 35% de um unboxing filmado de IA e a revisão visual do agente devolveu o resultado, e os cuidados que evitam erro barato.

## O que você terá no fim

O rea-video é um projeto de código aberto que inverte o caminho habitual: em vez de gerar um vídeo novo a partir de um exemplo, ele pega um vídeo pronto e explica, plano por plano, como aquele vídeo foi feito. Cada plano recebe um julgamento com evidência: foi filmado, foi gerado por IA ou foi escrito em código. Sobre isso a ferramenta entrega o caminho de refazimento: plano de captação, prompt reconstruído ou abordagem de código.

Cada análise produz duas saídas com públicos diferentes, e confundir as duas é o erro mais comum de quem começa. A primeira é um relatório (report.html ou PDF), escrito para o seu olho, com estrutura mais clara e feito para você entender como o vídeo foi montado e como refazê-lo. A segunda é o pacote VIDEO.md, escrito para a sua IA: ele é organizado em camadas, para que o agente leia somente o que a pergunta pede e gaste menos tokens.

Um caso real do próprio projeto mostra o tamanho do trabalho: um clipe de 72 segundos, um unboxing filmado do começo ao fim, é devolvido como 29 planos. Nada disso depende de nuvem ou assinatura: o modo que usa apenas as ferramentas locais é offline e gratuito. No seu fim, você fica com uma pasta de análise contendo o relatório legível, o pacote em camadas e as trilhas de áudio separadas.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Como funciona a esteira, em quatro etapas

A ferramenta não é um botão mágico: É uma esteira de quatro etapas, e entender essa ordem muda como você lê qualquer resultado depois. A primeira etapa corta o vídeo em planos e separa o áudio em três trilha: voz, música e efeitos. Essa separação é o que permite julgar, por exemplo, se a voz é humana ou gerada sem que a música atrapalhe a leitura.

A segunda etapa junta prova, e é aqui que o projeto se diferencia de uma análise por aparência. Ele mede: cadência de quadro, ruído do sensor, se a imagem inteira se move como um único plano plano, e se há marcas de geração (AIGC) nos metadados. Ele olha: mãos, texto e física da cena. E ele escuta: batidas por minuto, tom, e se é canto ou fala.

A terceira etapa decide, e a regra é explícita: prova dura, como marca AIGC nos metadados e cadência de quadro, pesa mais do que parece. Conflito não é escondido: vira pendência marcada para o agente revisar visualmente. É exatamente essa pendência que você vai tratar no teste de pronto, mais à frente.

A quarta etapa planeja o refazimento. Ela agrupa os planos conforme o que o modelo de vídeo de destino realmente consegue fazer: duração máxima de clipe, suporte a vários planos e quantas imagens de referência ele aceita. Agrupar assim é o que segura o custo, porque planos de um mesmo cenário podem caber numa única geração.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Antes de começar

Os requisitos são poucos e todos locais. O agente precisa de Python 3.10 ou mais novo e do ffmpeg instalado na máquina. Você precisa de um agente que consiga executar comandos, o projeto cita Claude Code e Codex, e funciona em qualquer agente com essa capacidade, porque a instalação e o fluxo foram desenhados para agente, não para você decorar parâmetro.

O quarto item do lado seu é o arquivo: O vídeo original. Ele importa mais do que parece, como a próxima seção explica. Um modelo com capacidade de vídeo é opcional: sem ele, a análise continua de pé, e um agente que enxerga imagens confere sozinho os planos que ficarem em dúvida.

- Python 3.10 ou mais novo na máquina.
- Ffmpeg instalado na máquina.
- Um agente que roda comandos (por exemplo Claude Code ou Codex).
- O arquivo original do vídeo, baixado na origem, antes da compressão da rede social.
- Opcional: Endpoint e chave de um modelo com capacidade de vídeo, como Gemini ou Doubao.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Passo 1: instalar a ferramenta com uma frase

A instalação começa com a frase que o projeto coloca na página inicial. Você entrega o endereço do repositório e o caminho do vídeo numa linha só; o agente instala a linha de comando, aprende o fluxo e emenda a primeira análise sem que você abra nenhum configurador. No fim, você tem uma ferramenta local respondendo, sem conta, sem chave e sem serviço de nuvem no meio.

1. Abra o seu agente e cole a frase do Quick start, trocando o caminho final pelo caminho do seu vídeo. Resultado esperado: o agente responde com a linha de comando que vai usar e começa o fluxo.
2. Deixe a primeira chamada terminar até o fim. Instalar a habilidade no agente não traz o programa junto: o agente instala a linha de comando na rodada em que a análise começa. Resultado esperado: uma pasta de análise criada, com o relatório e o pacote em camadas dentro.
3. Confirme que nada dependeu de conta ou chave: o modo só com ferramentas é offline e gratuito. Resultado esperado: a análise roda sem crédito, sem assinatura e sem serviço de nuvem no caminho.

```
Install https://github.com/JuneYaooo/rea-video, then break down this video: /path/to/video.mp4
```

Fonte: <https://github.com/JuneYaooo/rea-video>

## Instalar como plugin do agente

Existe um segundo caminho de instalação, o de plugin, que acrescenta a habilidade do projeto ao seu agente. Use-o se você trabalha sempre no mesmo agente: a habilidade passa a fazer parte do agente, e o agente continua instalando a linha de comando na primeira análise que rodar.

A escolha entre os dois caminhos é de preferência, não de resultado. O que não muda em nenhum dos casos é o requisito: o programa em si desce na primeira análise.

```
codex plugin marketplace add JuneYaooo/rea-video
codex plugin add rea-video@rea-video
claude plugin marketplace add JuneYaooo/rea-video
claude plugin install rea-video@rea-video
npx skills add JuneYaooo/rea-video -g -a antigravity -y
```

Fonte: <https://github.com/JuneYaooo/rea-video>

## Escolha o arquivo antes da recompressão

![Acerto offline cai de 98,3% no conjunto de ajuste para 88,6% em vídeos recodificados.](figuras/06-escolha-o-arquivo-antes-da-recompressao.png)

_Acerto offline cai de 98,3% no conjunto de ajuste para 88,6% em vídeos recodificados._

Toda a força da parte offline vem do que a compressão apaga. Quando uma plataforma recebia um vídeo e o redistribui, ela redesenha o arquivo e leva junto o ruído do sensor, aquela assinatura minúscula que denuncia geração. Sem essa marca, as ferramentas perdem uma das provas mais duras que elas têm, e a checagem visual deixa de ser enfeite.

Os números mostram o tamanho do efeito. No conjunto de ajuste, só com ferramentas, o acerto do julgamento chega a 98,3%. Num lote de vídeos recodificados, o mesmo modo offline cai para 88,6%, e com revisão visual do agente volta para 100%. Guarde a ordem: primeiro o arquivo limpo, depois o resto.

Então aponte o vídeo baixado na origem, antes da compressão da rede social. Se só existir o download da plataforma, siga em frente, mas saiba que uma segunda leitura vai ser necessária. E um aviso prático: os vídeos de exemplo que acompanham o repositório foram recomprimidos para que o repositório ficasse pequeno, o que tira as marcas de plataforma, então rodar os exemplos dá resultado diferente dos relatórios publicados, sobretudo sem modelo de visão.

```
/path/to/video.mp4
```

Fonte: <https://github.com/JuneYaooo/rea-video>

## Os números, e o que cada um significa

Todos os números abaixo são de acurácia do julgamento sobre como o vídeo foi feito, ponderado pela duração dos planos. Ponderado significa que um plano longo pesa mais na conta do que um plano curto: um acerto nos planos longos move o número mais do que vários acertos em planos de um segundo. As amostras são pequenas e os números vêm do próprio repositório, com o modo de reproduzi-los publicado.

- 98,3% no conjunto de ajuste (15 vídeos), só com as ferramentas, no modo offline e gratuito: é o piso do modo que você pode rodar sem gastar nada, em arquivo bom.
- 99,6% e 98,9% no holdout (16 vídeos), só com ferramentas: a coluna mostra dois números, holdout (9 vídeos) e holdout2 (7 vídeos), e a diferença entre eles é o quanto o resultado oscila entre dois conjuntos de teste.
- 88,6% em 10 vídeos recodificados, só com ferramentas: a queda em relação ao conjunto de ajuste é o efeito da recompressão, não uma mudança no julgamento.
- 99,6% nos mesmos 10 vídeos recodificados com modelo de visão (Gemini): mostra que a camada de visão recupera a perda causada pela compressão.
- 100% nos mesmos 10 vídeos recodificados com revisão visual do agente: é o teto possível nessa amostra, e chega sem pagar por modelo nenhum.
- 97% a 99% na detecção de material real: é a faixa em que a ferramenta identifica o que é gravação, captura ou foto de produto real.
- 95% de recall e 94% de precisão nos limites entre planos, em nove clipes rotulados à mão: recall diz quanto dos limites reais a ferramenta encontrou; precisão diz quanto do que ela apontou como limite era limite de verdade.
- O que não dá para concluir desses números: Eles vêm de conjuntos de teste pequenos e publicados pelos próprios autores, então não são uma garantia para o seu vídeo específico. O que eles sustentam é a ordem de preferência: arquivo original, depois ferramentas, depois revisão visual.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Passo 2: rodar a desmontagem

Com o ambiente pronto, a desmontagem é um comando só: você aponta o arquivo de entrada e a pasta de saída da análise. O que sai dessa pasta é a base de tudo o que vem depois, cada passo subsequente consome um arquivo entregue pelo passo anterior.

1. No terminal, rode a desmontagem apontando o arquivo de entrada e a pasta de saída. Resultado esperado: a pasta de saída é criada com o relatório, o pacote em camadas e as trilhas de áudio separadas.
2. Abra a pasta de saída e localize o relatório. Resultado esperado: um arquivo de relatório que abre no navegador ou em PDF, com a desmontagem separada do refazimento.
3. Não abra o dado bruto nesta etapa. Resultado esperado: você lê primeiro a prova e só depois a promessa, o que evita aceitar uma classificação sem entender o porquê dela.

```
rea-video decompose reference.mp4 -o out/ref
```

Fonte: <https://github.com/JuneYaooo/capsule-cinema>

## Passo 3: ler o relatório feito para gente

O relatório é um produto para o seu olho: Uma página navegável, de estrutura mais clara, que você lê numa tarde qualquer. Ele explica como o vídeo foi feito e como refazer, plano por plano, e a parte de refazimento ganhou seção própria, o que ajuda a revisar as duas sem perder o fio.

Na parte de leitura entram arranjos de cena, posições de câmera, enquadramento, movimento e iluminação, são doze configurações de luz, cada uma com a lista de equipamento, e o color grade. Isso é o que transforma um vídeo que você admira em um plano de produção possível: você passa a saber quantas posições de câmera existiam e como a cena estava iluminada, informação que um gerador de clone rápido não te dá.

Um ponto prático: O relatório sai no idioma em que você pede, chinês ou inglês. Nada de esperar português. Ler na sua língua reduz a chance de aceitar uma classificação errada sem perceber, porque tradução mental cansa e cansaço gera leitura apressada num documento cheio de evidência técnica.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Passo 4: descer pelas camadas do pacote

Aqui mora a parte que mais economiza tokens. Uma desmontagem completa chega a centenas de milhares de tokens, e um modelo que lê tudo a cada pergunta fica lento, caro e tende a repetir palpites como se fossem fato. O pacote resolve isso organizando o conteúdo em níveis: um cartão de algumas centenas de tokens com o resumo e o mapa do vídeo; uma visão geral e um mapa; uma linha do tempo, com uma linha por plano; e, por último, um arquivo por plano, com o dado bruto e as imagens.

Cada arquivo informa o próprio tamanho em tokens, então você decide o custo antes de ler: o mapa lista todos os arquivos com o tamanho de cada um. Na prática, a maioria das perguntas é respondida pela visão geral, com cerca de 2 mil tokens; com a linha do tempo, em torno de 4 mil, dá para responder perguntas sobre planos individuais também. A habilidade do agente lê o pacote em vez do dado bruto, e é por isso que todo pedido de análise gera esse pacote.

Outra decisão de design que vale entender: O que aparece na imagem fica separado do que a ferramenta deduziu. Na linha do tempo, uma chave terminada em til faz a dedução ficar visível, e cada julgamento carregado traz probabilidade. Se algo parece firme demais para o seu gosto, a marcação de confiança está no arquivo, não escondida.

- Comece pelo cartão: Ele tem algumas centenas de tokens e é suficiente para decidir se vale abrir o pacote.
- Desc para a visão geral e o mapa: É o nível que responde a maioria das perguntas, em torno de 2 mil tokens.
- Desc para a linha do tempo: Uma linha por plano, com tempo de início e fim, o que se viu e como o plano foi feito.
- Abra o arquivo de um plano só quando a pergunta for sobre aquele plano: é o nível de detalhe, e cada arquivo declara o próprio tamanho.
- Deixe o dado bruto e as imagens de fora do contexto do agente: eles existem para programas e modelos de imagem, não para leitura.

```
out/ref/VIDEO.md
```

Fonte: <https://github.com/JuneYaooo/rea-video/blob/main/README.md>

## Passo 5: valide o pacote em outro agente

Um detalhe estrutural muda o jogo: O pacote não é propriedade de quem o criou. É um formato aberto, com especificação própria fora do projeto, e qualquer agente ou ferramenta consegue ler o resultado sem nunca ter ouvido falar do rea-video. Isso importa quando a desmontagem vira peça de um fluxo maior, um editor, um gerenciador de tarefas, outro agente que só escreve roteiro, e evita que tudo fique preso numa conversa que expira amanhã.

1. Instale o leitor do formato como pacote, com o gerenciador do Python. Resultado esperado: o comando do leitor passa a existir na sua máquina.
2. Aponte a conferência para a pasta da análise. Resultado esperado: a ferramenta lista cada regra que o pacote quebra; se quebrar alguma, o processo termina com código de saída 1.
3. Se a conferência acusar problema, resolva antes de ler. Resultado esperado: você descobre a estrutura torta antes de perder tempo interpretando conteúdo.
4. Guarde a dupla de comandos no histórico do seu terminal: ela é o cinto de segurança do pacote.

```
pip install videomd
videomd check out/ref
```

Fonte: <https://github.com/JuneYaooo/rea-video/blob/main/README.md>

## Passo 6: ajuste o idioma do que sai

O texto das análises sai no idioma em que você pede, e existe uma preferência fixa para trazer relatórios, ajuda e mensagens da linha de comando para o inglês. É um comando de uma linha e vale para as análises seguintes, o que o torna melhor decidido antes do lote do que no meio dele.

Saiba onde o idioma não chega: As tabelas de capacidade dos modelos, os resultados de avaliação e a habilidade do agente seguem em chinês. Resolva esse pedaço com um tradutor aberto na mesa, e não no susto.

```
rea-video prefs lang en
```

Fonte: <https://github.com/JuneYaooo/rea-video>

## Passo 7: ligue um modelo que enxerga vídeo

Esta é a única parte do fluxo que pode custar dinheiro, e ela é opcional. Um modelo com visão de vídeo deixa o julgamento entre filmado, gerado e tridimensional mais firme, e acrescenta um prompt reconstruído para cada plano. Você entrega o endpoint e a chave ao agente e paga o que aquele serviço cobrar; o projeto não cobra assinatura. Gemini e Doubao funcionam.

Não transforme isso em pré-requisito. Em arquivo original, as ferramentas locais já seguram a maior parte do trabalho, e o modo só com ferramentas é offline e gratuito. Se o seu agente enxerga imagens, ele mesmo confere os planos que ficaram em dúvida: é assim que o lote recomprimido volta para cima de 99% sem modelo nenhum.

A regra de bolso é uma só: Modelo pago apenas quando a evidência fraca aparece na mesa. E o refazimento automático tem regra própria: ele faz ensaio gratuito antes de chamar qualquer coisa cobrada.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Passo 8: confira legendas, cortes e áudio

Toda análise vai além de classificar a imagem, e é aí que ela vira plano de produção. A leitura cobre a camada gráfica e a sonora com detalhe suficiente para você refazer a peça sem adivinhar nada.

- Legendas e texto estilizado: Cada linha chega com início e fim e é exportável em SRT ou ASS, além de cor, contorno e a forma como o texto entra na cena.
- Figurinhas, emoji e picture-in-picture: A leitura traz onde cada um fica na tela e por quanto tempo permanece.
- Edição: Onde estão os cortes, com que velocidade e se eles batem na música.
- Áudio: Se a voz é humana ou gerada, se a trilha é de banco ou de modelo, a batida por minuto dela e o ponto exato de onde cada efeito sonoro cai.
- Efeitos sonoros em trilha própria: Dá para mexer em som sem tocar na imagem.
- Material que é seu: A análise aponta gravações de tela, capturas e fotos de produto que você precisa fornecer.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Passo 9: peça os truques e os destaques

Existe um tipo de vídeo que ganhou tratamento próprio, e ele é o mais difícil de copiar no olho nu. Em vídeo de mágica, a análise encontra o momento em que o objeto muda, quadro a quadro, mostra o quadro ampliado e entrega um recorte em câmera lenta para você entender a virada.

Peça os destaques e ela puxa a reviravolta, o clímax e a mancada, tudo marcado no tempo. Isso serve para muito mais do que mágica: qualquer clipe em que a informação aparece num instante de meio segundo. Você para de adivinhar onde está o gancho e passa a ver o quadro em que a coisa acontece, e, nessa altura, dá para copiar ritmo em vez de copiar imagem, o que muda o seu plano de refazimento.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Que tipos de vídeo a análise cobre

A tabela de tipos do projeto é o melhor mapa do que esperar de cada entrada. Nela, cada tipo de vídeo traz um pacote diferente de informação, e saber ler essa tabela evita frustração: nem todo vídeo entrega prompt reconstruído, nem todo vídeo precisa de modelo de vídeo para ser refeito.

- Filmagem real (fala para a câmera, mesa, demonstração de produto na mão, vlog, visita a loja): setups e posições de câmera, enquadramento, movimentos de câmera, iluminação com doze configurações e lista de equipamento, e color grade.
- Vídeo por IA (texto ou imagem para vídeo, curta dramático por IA, videoclipe por IA): evidência, um prompt reconstruído por plano, como agrupar em gerações e qual modelo usar.
- Avatar (retrato movido por áudio, sincronia labial): quais planos são de avatar e qual retrato e áudio você precisa.
- 3D e animação (explicadores em Blender ou C4D, animação de produto, animação 2D, stop motion): se vale gerar com modelo de vídeo ou renderizar a partir de código 3D.
- Código e template (tipografia cinética, demonstrações de interface, gráficos, cards de slide): texto, layout e tempo de movimento, prontos para virar um projeto Remotion.
- Gravação de tela (tutorial de software, demonstração web): quais partes são material real que você precisa gravar você mesmo.
- Misto e edições (personagens de IA com interface em código e captura de tela real; filmagem real com edições de IA): cada plano julgado separadamente e depois reassembly na linha do tempo original.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Como ela se compara a um gerador de clone rápido

Vale saber a diferença de propósito, porque as duas ferramentas respondem perguntas diferentes. A documentação do projeto compara o rea-video com o Hypit, que pega um vídeo de referência e faz um novo: o agente lê grades de quadros para entender o original, gera imagens com os modelos que suporta (Seedance, PixVerse, MiniMax, Wan e outros) e renderiza legendas e motion graphics em HTML.

Segundo a fonte, o Hypit não pergunta como o original foi feito: um vídeo de câmera real passa pelo mesmo fluxo de trabalho, e ele não diz quantas câmeras foram usadas nem como a cena foi iluminada. Ele também não tem Kling nem Veo, não tem caminho dedicado para avatar nem para 3D, e não tem música por IA, é preciso trazer a sua. A mesma fonte diz que ele é mais forte em vídeos de fala para a câmera, podcast e entrevista que seguem roteiro, e mais fraco em edições guiadas por música, motion graphics de produto e curtas cinematográficos.

O rea-video não renderiza vídeo: Ele trabalha plano a plano para decidir se algo foi filmado, gerado por IA ou feito em código e, em seguida, entrega plano de captação, prompt ou abordagem de código para cada plano. A recomendação da fonte é direta: para um clone rápido, o Hypit é mais rápido; para entender como o original foi feito e refazê-lo com baixo custo, use o rea-video. Os dois podem ser usados juntos.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Passo 10: planeje o refazimento pelo modelo

Depois de saber como foi feito, você decide como refaz, e essa decisão é de orçamento. A esteira agrupa os planos pelo que o modelo aguenta: duração máxima do clipe, suporte a vários planos e quantas imagens de referência ele aceita. Sem nomear um modelo, o plano vem com as especificações oficiais por padrão; nomeie o que você usa, ou fixe o seu habitual, e o plano inteiro se curva àquele modelo.

Agrupar bem é o que segura o custo. Um dos exemplos do projeto é um clipe de 19 segundos com 10 planos em que cinco planos de diálogo são interrompidos por trechos de interface, mas compartilham um cenário: uma única geração cobre todos os cinco. Você também define o alcance: com a flag de escopo para IA, só os planos que já eram gerados são refeitos; quando a troca inclui pessoa, objeto e cenário e a peça inteira vai ser refeita, a documentação pede a variante de escopo completo.

O recorte importa: Esse alcance é o que decide se a conta vem alta ou baixa.

```
rea-video plan out/ref --model seedance-2.0 --generate ai
```

Fonte: <https://github.com/JuneYaooo/capsule-cinema>

## Passo 11: ensaie a geração antes de pagar

Nenhum centavo sai da sua conta antes de você bater o olho na lista. A geração nasce de um arquivo de tarefas, criado a partir da desmontagem já salva em disco, e o ensaio monta tudo, mostra quantos segundos entram e quantas chamadas cada modelo vai receber, sem falar com serviço pago.

1. Gere o arquivo de tarefas a partir da desmontagem salva. Resultado esperado: existe um arquivo de tarefas em disco, com as tarefas já escritas.
2. Rode o ensaio, com a flag de simulação. Resultado esperado: a lista completa aparece, com os segundos de cada tarefa e as chamadas que cada modelo vai receber, sem nenhuma chamada a serviço cobrado.
3. Leia a lista procurando o que depende de você. Resultado esperado: você vê antes do gasto quais planos esperam a sua filmagem e quais são de código.
4. Só depois dessa leitura humana, confirme. Resultado esperado: a confirmação é sua, e é um clique lento.

```
rea-video remake-plan out/ref/breakdown.json
rea-video remake-run out/ref/remake/jobs.json --dry-run
```

Fonte: <https://github.com/JuneYaooo/capsule-cinema>

## Passo 12: gere e monte na linha do tempo

A partir da confirmação, o mesmo lote vira geração cobrada, com cada tarefa no lugar que a desmontagem reservou. Quando a poeira baixa, vem a junção: o resultado encontra a desmontagem e reencaixa cada plano no tempo original. Você não cola fragmentos soltos numa linha do tempo qualquer; está devolvendo a estrutura para casa, com as suas peças já dentro.

1. Depois do ensaio aprovado, rode a geração. Resultado esperado: as tarefas são executadas e os resultados aparecem no lugar reservado pela desmontagem.
2. Rode a montagem, apontando a desmontagem e o arquivo de resultados. Resultado esperado: cada plano reencaixa no tempo original da peça analisada.
3. Espere os três tipos de plano no resultado: os gerados voltam sozinhos para a linha do tempo; os de câmera real ficam no lugar à espera da sua filmagem, seguindo o plano de captação que veio no relatório; os de código viram um projeto escrito pelo agente, com texto, layout e tempo de movimento.
4. Se a troca incluir pessoa, objeto e cenário, o modo parcial deixa o resto parado: refaça o plano no modo completo.

```
rea-video remake-run out/ref/remake/jobs.json
rea-video assemble out/ref/breakdown.json out/ref/remake/results.json
```

Fonte: <https://github.com/JuneYaooo/capsule-cinema>

## Passo 13: transforme a análise em receita

Um vídeo entendido é uma coisa; uma linha de produção que se repete é outra. A receita guarda o método: ganchos, estrutura de planos, ritmo de corte, regras de som e o padrão visual que funcionou. Ela não guarda o fato daquela semana, nem os dados temporários, muito menos chave de acesso. Da próxima vez, você troca tema e material e continua com a mesma espinha.

O rascunho nasce da desmontagem e recebe um nome escolhido por você. Nada é gravado sem a flag de escrita, e isso é proposital: o rascunho pede leitura humana antes de virar método. Uma vez gravada, a cápsula pode ser empacotada e instalada em outra máquina, levando o seu padrão junto.

```
rea-video capsule-draft out/ref/breakdown.json --capsule-name my_recipe
```

Fonte: <https://github.com/JuneYaooo/capsule-cinema>

## O caso que mostra por que a revisão visual importa

Pegue o exemplo que melhor explica o efeito: um unboxing filmado do começo ao fim, com 72 segundos e 29 planos. Era tudo filmagem real, um rig de celular por cima da cena, um tapete, uma posição de câmera, sem narração, com som ambiente mais uma trilha de banco. Depois da transcodificação da plataforma, as ferramentas offline classificaram 35% daquilo como gerado por IA. A revisão visual do agente devolveu a peça para 97% filmagem real.

O que estava por trás do erro é o tipo de coisa que engana o olho e o algoritmo: um plano que parecia gerado era só um tapete e um suporte de celular. Ninguém que faz esse julgamento no olho acerta sempre, e a diferença custa caro, um plano chamado de IA à toa pode mandar você pagar uma geração para recriar algo que já foi filmado.

O mesmo padrão aparece em outro caso do projeto, com o erro admitido na documentação. Em um videoclipe de IA, o modelo de visão classificou alguns planos como drama filmado; o agente identificou caracteres chineses falsos num pergaminho e classificou aqueles planos como IA. Ou seja: a camada que olha a imagem erra, e a revisão que confere o caso a caso devolve o acerto.

Imagine que você vai recriar uma peça parecida com a sua. Sem a revisão, você gasta chamadas de geração em planos que eram filmagem, e deixa de filmar o que era real. Com a revisão, cada plano duvidoso chega até você com a prova escrita ao lado, e a decisão de gastar é sua, informada.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Erros comuns e cuidados

Os cuidados abaixo são os pontos em que dinheiro e tempo se perdem. Todos vêm da documentação do projeto.

- Rodar nos exemplos do próprio repositório dá resultado diferente do relatório publicado: os vídeos de exemplo foram recomprimidos e perderam as marcas de plataforma, sobretudo no resultado sem modelo de visão.
- Confiar no modo só de ferramentas num vídeo baixado de plataforma: a recompressão apaga a evidência de ruído, e é preciso uma checagem visual para voltar acima de 99%.
- Instalar a habilidade no agente e esperar o programa: instalar a habilidade não traz a linha de comando; ela desce na primeira análise, então deixe a chamada terminar.
- Tratar o modelo de visão como obrigatório: Ele é opcional, e em arquivo original as ferramentas locais já seguram a maior parte do trabalho.
- Rodar a geração sem o ensaio: Sem a flag de simulação, tudo vai direto para o modelo cobrado. Leia a lista antes de confirmar.
- Achar que o refazimento automático refaz tudo: ele é parcial. Planos de IA voltam sozinhos; os de câmera real esperam a sua filmagem pelo plano de captação; os de código viram um projeto escrito pelo agente.
- Gravar a receita sem querer: O rascunho só entra na lista de receitas com a flag de escrita, e pede revisão antes do uso.
- Reusar material de terceiros: A ferramenta serve para aprender a estrutura, o ritmo e as técnicas de um vídeo e refazê-lo com material de que você tem direitos. Não reutilize imagens, músicas, personagens ou imagem de outras pessoas, e siga as regras das plataformas e a rotulagem de conteúdo de IA ao publicar.
- Golpe com o nome do projeto: Os autores avisam que o rea-video é código aberto, que eles não lançaram e não vão lançar nenhum token de criptomoeda, e que qualquer token com o nome do projeto não tem afiliação com eles nem recebe taxas deles.
- Idioma parcial: As tabelas de capacidade, os resultados de avaliação e a habilidade do agente seguem em chinês mesmo com a preferência de idioma ajustada.
- Onde entra revisão humana: Os planos com conflito ou dúvida. A ferramenta não esconde o conflito, ela marca a pendência, e é ali que você decide, com a prova na frente.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Teste de pronto

- [ ] A pasta de saída da análise existe e dentro dela há o relatório e o pacote em camadas: você abriu o relatório e leu a lista de planos.
- [ ] O relatório traz a seção de refazimento separada da desmontagem, e o texto está no idioma que você pediu.
- [ ] O cartão do pacote tem algumas centenas de tokens e o mapa lista cada arquivo com o seu tamanho em tokens.
- [ ] Na linha do tempo, cada plano ocupa uma linha, e o que foi visto fica separado do que a ferramenta deduziu.
- [ ] A conferência do pacote termina sem listar nenhuma regra quebrada.
- [ ] Cada plano marcado como dúvida foi conferido por um agente que enxerga imagens, com a prova escrita ao lado do julgamento.
- [ ] O ensaio da geração listou segundos e chamadas sem falar com nenhum serviço cobrado.
- [ ] A receita só foi gravada depois da sua revisão do rascunho.

```
videomd check out/ref
```

Fonte: <https://github.com/JuneYaooo/rea-video>

## Glossário

- Plano (shot): O trecho contínuo de vídeo entre dois cortes; a unidade que a análise julga um por um.
- VIDEO.md: Formato aberto de pacote de desmontagem de vídeo, lido por camadas, com especificação própria fora do projeto.
- Pacote em camadas: Organização do resultado em níveis, do cartão até o arquivo de cada plano, para o agente ler só o que a pergunta precisa.
- Token: Unidade de texto que os modelos leem e cobram; o tamanho de cada arquivo do pacote é medido nela.
- Ruído do sensor: Assinatura minúscula que a câmera deixa na imagem e que a compressão da plataforma apaga.
- Marca AIGC: Marca de geração deixada nos metadados do arquivo; é prova dura na decisão da ferramenta.
- Cadência de quadro: O ritmo com que os quadros se repetem ao longo do plano; também usado como prova.
- Metadados: Dados que acompanham o arquivo e descrevem como ele foi criado.
- Recall: Quanto de tudo o que existia a ferramenta encontrou. Precisão: quanto do que ela apontou era de verdade.
- Holdout: Conjunto de teste separado do conjunto de ajuste, usado para ver se o resultado se repete.
- Ponderado pela duração dos planos: No cálculo da acurácia, planos mais longos pesam mais.
- BPM: Batidas por minuto da trilha; a análise mede isso e verifica se os cortes batem no ritmo.
- SRT e ASS: Dois formatos de arquivo de legenda; cada linha da análise é exportável neles.
- Picture-in-picture: Janela de vídeo sobreposta à cena; a análise traz posição e tempo de permanência.
- Ensaio (dry run): Rodada que monta a lista de tarefas e mostra segundos e chamadas sem acionar serviço pago.
- Endpoint e chave: Endereço do serviço do modelo e a credencial que autoriza o uso; você paga o que esse serviço cobrar.
- Cápsula (receita): Método de produção guardado, estrutura, ritmo, som e padrão visual, reutilizável trocando tema e material.
- Remotion: Caminho de refazimento dos planos de código, que viram um projeto escrito pelo agente.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Plano de 7 dias

- Dia 1: Confirme Python 3.10 ou mais novo, ffmpeg e um agente que roda comandos; instale a ferramenta com a frase do Quick start e deixe a primeira análise terminar.
- Dia 2: Separe o arquivo original, antes da recompressão da plataforma, e rode a desmontagem apontando entrada e pasta de saída.
- Dia 3: Leia o relatório inteiro, na parte de desmontagem: setups, posições de câmera, enquadramento, movimentos e iluminação.
- Dia 4: Desça pelas camadas do pacote, do cartão à linha do tempo, e valide a pasta com a conferência do leitor.
- Dia 5: Ajuste a preferência de idioma e confira legendas, cortes e áudio na análise; ligue um modelo de visão só se aparecer evidência fraca.
- Dia 6: Planeje o refazimento nomeando o modelo que você usa, defina o alcance e rode o ensaio com a flag de simulação.
- Dia 7: Leia a lista do ensaio, confirme, gere e monte na linha do tempo original; depois gere o rascunho de receita e revise antes de gravá-lo.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Para onde ir depois

- Pegue a peça que mais funciona no seu nicho e desmonte: é o teste mais rápido de tudo o que esta apostila ensina.
- Refaça só a estrutura, com material de que você tem direitos, e compare o resultado com o plano de captação que veio no relatório.
- Transforme o padrão que passou na prova em receita, revise o rascunho e use a mesma espinha na próxima peça com tema e material trocados.
- Se a desmontagem virar peça de um fluxo maior, use o leitor do formato em outro agente: o pacote é lido sem depender do projeto que o escreveu.
- Antes de gastar, sempre passe pelo ensaio: Ele mostra quantos segundos e quantas chamadas cada modelo vai receber.

Fonte: <https://github.com/JuneYaooo/rea-video>

## Além do vídeo

- Rea-video trabalha com um vídeo por vez; para drama curto em vários episódios com enredo corrido, o README indica outro projeto, o rea-toon.
- As tabelas de capacidade de modelos de vídeo, imagem e áudio ficam no diretório rea_video/capabilities/ do repositório e servem para escolher os modelos do plano de refazimento.
- A separação de áudio usa UVR MDX-Net para voz e música e BandIt v2 para efeitos sonoros; os dois modelos são baixados no primeiro uso e não fazem parte do repositório.
- Registro de atualizações do projeto: 2026-11-11 (pacote VIDEO.md, relatório reescrito, efeitos sonoros em trilha separada); 2026-11-15 (planos de refazimento pelo modelo escolhido e relatório dividido em desmontagem e refazimento); 2026-11-17 (melhor tempo de cortes e movimentos); 2026-11-19 (vídeos de mágica e destaques); 2026-11-21 (layout de relatório mais claro e refazimento com as especificações oficiais do MiniMax H3 por padrão).
- Outros casos publicados no repositório: Clipe misto de 19 s com 10 planos (personagens de IA falando, interface feita em código e 8 s de gravação de tela real); explainer 3D de 67 s com 21 planos e narração por IA, que dá para fazer em 10 gerações de vídeo ou com código escrito por um modelo; promo de produto de 70 s com 12 planos, 83% de motion graphics guiado por código e 12% de gravação de tela, sem precisar de modelo de vídeo.
- Documentos em inglês do repositório: Docs/en/workflow.md (o caminho completo da instalação ao plano de refazimento), docs/en/what-it-detects.md (tudo o que é detectado: 10 tipos visuais, câmera, luz, color grade e áudio), docs/en/replicate.md (como refazer a partir do relatório), docs/en/cases.md (detalhes de cada exemplo), docs/en/decompose.md (regras de detecção), docs/en/cli.md (uso da linha de comando e integração com o refazimento) e docs/en/videomd.md (o pacote que agentes e ferramentas leem).
- A demonstração da capa do repositório compara um anúncio filmado no celular, todo filmagem real com um cenário e duas posições de câmera, com uma versão refeita por IA e outro produto: 8 planos em 3 gerações.
- Os números de acurácia e o modo de reproduzi-los estão publicados no repositório, no arquivo eval/RESULTS.md.
- A especificação do formato aberto do pacote, com os guias de integração e de escrita, fica em videomd.github.io/videomd.
