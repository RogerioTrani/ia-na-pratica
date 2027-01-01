# Qwen4 de graça fez seu site de colorir em 8 minutos

_2027-01-01 · reportagem_

Este texto desmonta, ponto a ponto, o teste publicado por Abhinav Raj em 25 de dezembro de 2026: o Qwen4 35B-A3B rodando no llama.cpp de um notebook com RTX 3070 de 8GB e 32GB de RAM, diante de três tarefas que ele teria entregue ao Claude um ano antes. Você vai ver como a configuração foi montada, o que o modelo acertou na tradução de um e-mail alemão cheio de pegadinhas, como o utilitário em Python enfrentou nove armadilhas de pasta e por que a primeira versão de um site de livro de colorir saiu em 8 minutos. Depois da leitura, dá para escolher uma tarefa adequada a modelo local, pedir a primeira versão de uma página num ambiente de design, estimar o tempo que isso consome e saber exatamente o que conferir antes de pagar, assinar ou publicar. Os tempos, os erros e o recorte de cada resultado estão juntos, inclusive onde a comparação para: o Qwen4 não compete com o Opus 5.6.

## O contexto: por que testar um modelo local em três tarefas comuns

A pergunta que deu origem ao experimento é a de quem usa IA no trabalho e vê a fatura da nuvem todo mês: quanto um modelo local ficou para trás dos modelos de nuvem nas tarefas que uma pessoa comum faz? Abhinav Raj, autor do relato publicado no XDA Developers em 25 de dezembro de 2026, partiu de uma convicção pessoal, a de que 2026 foi o ano em que a IA local passou de usável para útil, e da constatação de que milhões de pessoas seguem dependendo de modelos de fronteira todos os dias.

O empurrão final veio de um post no Reddit. Um usuário escreveu que o Qwen4, modelo da Alibaba, estava cerca de um ano atrás do Claude. Como o autor conseguia rodar esse modelo na GPU de 8GB do próprio notebook, a afirmação deixou de ser opinião de fórum e virou algo testável na sua máquina.

Ele escolheu três serviços que teria entregue ao Claude um ano antes: traduzir um e-mail num idioma que não domina, construir um utilitário em Python e fazer o site de uma ideia de negócio parada. O e-mail alemão foi inventado por ele, com pegadinhas plantadas de propósito; o utilitário em Python foi testado com nove armadilhas plantadas, e o site era para uma antiga ideia de negócio. O saldo documentado é de desempenho perto do esperado nas três, com as falhas registradas onde apareceram.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## A configuração: o modelo, a máquina e as duas decisões que sustentaram tudo

O modelo do teste foi o Qwen4 35B-A3B, executado no llama.cpp, que roda o modelo direto na máquina do usuário, sem enviar nada a um servidor externo. O computador era um Lenovo Legion 5 Pro, com RTX 3070 de 8GB e 32GB de RAM, um notebook de cinco anos de uso.

Duas decisões de configuração explicam o comportamento do conjunto. A primeira foi o expert offloading, deixar a maior parte do modelo residente na memória principal, os 32GB de RAM, em vez de tentar espremer tudo nos 8GB de vídeo. É esse arranjo que torna possível carregar um modelo desse porte em hardware doméstico, ao preço de depender do tráfego entre a RAM e a GPU para trabalhar.

A segunda decisão foi manter o raciocínio desligado, escolha que deixa as respostas mais rápidas. Num modelo com raciocínio ligado, parte da geração é gasta deliberando em etapas antes da resposta final, o que ajuda em problemas complexos e atrasa tarefas simples. Com as duas configurações fixadas desse jeito, os tempos medidos no teste valem para esse arranjo, e não para qualquer uso do Qwen4 em qualquer máquina.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Primeiro teste: um e-mail em alemão que chegou como imagem

A tarefa reproduz uma situação correntia: a mensagem de uma oficina de conserto, enviada como imagem, num idioma que o destinatário não fala. O autor inventou o e-mail de propósito e o encheu de pegadinhas. O texto orçava o reparo em €1.249,50, desaconselhava consertar um aparelho de seis anos, pedia uma decisão até sexta-feira e trazia uma seção final com as providências que quem recebe precisava tomar.

O modelo tinha de ler a imagem, entender o contexto e devolver a mensagem em inglês, separando preço, condição e prazo. Isso envolve extrair o texto da imagem, dominar o alemão para entender o que está escrito e ainda ter julgamento para separar cada número da condição que o acompanha.

Nas pegadinhas clássicas, o Qwen4 passou. Em alemão, "halb drei" significa 2:30, e não 3:30, porque o alemão conta quanto falta para a próxima hora; "eventuell" quer dizer possivelmente, e não eventualmente, que é falso cognato do português. Ele também entendeu que a taxa de €35 só se aplicava caso o cliente recusasse o conserto. Uma tradução palavra por palavra derruba as três, e acertá-las mostra leitura da intenção do texto em vez de troca de vocabulário.

Os tempos dão a escala real: cerca de 70 segundos para ler a imagem e mais 12 segundos para escrever a resposta. É tempo utilizável para uma primeira execução em hardware doméstico, do tipo que se aceita quando a tarefa é traduzir um e-mail de vez em quando. O custo por consulta foi zero, sem assinatura de nuvem.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Onde a tradução escorregou: o símbolo da moeda e o alcance do prazo

![A troca do símbolo do euro pelo cifrão e o prazo que saiu encurtado em um dia.](figuras/04-onde-a-traducao-escorregou-o-simbolo-da-.png)

_A troca do símbolo do euro pelo cifrão e o prazo que saiu encurtado em um dia._

A falha aconteceu justamente no campo que não admite erro. O original dizia €1.249,50 e a tradução devolveu $1.249,50. O registro traz apenas o cifrão, então não se pode afirmar que o valor convertido seja dólar americano; o que está documentado é a troca do símbolo do euro pelo cifrão, com o número intacto.

Outro deslize foi de alcance: um prazo que incluía a sexta-feira saiu como "antes desta sexta-feira", o que encurta em um dia a janela de decisão de quem recebe.

A conclusão do autor é operacional. Ele deixaria o Qwen4 traduzir os e-mails dele, conferindo os números antes de qualquer pagamento, e conta que precisou reaprender essa lição mais de uma vez com modelos locais. Para quem usa, a regra sai do episódio com clareza: a prosa da tradução serve para entender o contexto, e os campos que geram dinheiro ou compromisso, valor, moeda, data e condição, pedem conferência item por item contra o original.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Segundo teste: comparar pastas de backup de verdade

O pedido foi um utilitário em Python que checasse se a pasta de backup ainda era igual à original, incluindo arquivos que parecem iguais e não são. Comparar nome, tamanho e data não resolve, porque dois arquivos podem ter a mesma ficha e conteúdos diferentes.

O autor apontou o OpenCode para o Qwen4 e fez o pedido que vinha fazendo ao Claude havia anos. A referência concreta de trabalho anterior é o que dá valor à comparação: não foi um exercício novo, foi uma tarefa que ele já sabia fazer e já sabia julgar.

Uma parte relevante desse tempo foi consumida por três guias que ele não pediu, comportamento que precisa entrar na conta de quem estima trabalho com modelo local, já que o conteúdo extra que o agente gera por conta própria também consome minutos. Ainda assim, a entrega veio pronta para rodar em pastas reais, sem que ele escrevesse uma linha da lógica de comparação, e o ganho documentado no relato é transformar uma tarefa chata em programa próprio.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## As nove armadilhas e o byte corrompido

Para medir a ferramenta, ele plantou nove armadilhas entre as duas pastas: três arquivos faltando no backup, dois que não pertenciam àquilo, três com conteúdo alterado e um idêntico, com só a data mudada.

A mais dura era uma foto com um único byte corrompido, mantendo nome, tamanho e data iguais aos do original. Byte é a menor unidade de dados, e trocar um deles altera o conteúdo deixando a ficha do arquivo intacta. Um script ingênuo, que olha nome, tamanho ou data, aprovaria esse arquivo sem pestanejar. O programa criado pelo Qwen4 pegou o problema na hora, o que indica comparação de conteúdo em vez de leitura de metadados.

No placar final, 8 de 9 casos certos. O tropeço foi um alarme falso: um arquivo teve a data alterada, o conteúdo continuou igual e a ferramenta apontou diferença onde os dados não tinham mudado. Os dois sentidos do erro têm preços diferentes. Falso positivo custa minutos de conferência; falso negativo, o de aprovar um backup estragado, custa os arquivos.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Terceiro teste: o site de uma ideia parada havia um ano

Cerca de um ano antes, um amigo do autor teve a ideia de um negócio de livros de colorir chamado Squishy Animals, com páginas de bichos fofos para pintar. O projeto continuava sem site. A terceira tarefa era dar uma cara àquela ideia, e para isso ele conectou o Qwen4 ao Open Design, alternativa gratuita e de código aberto ao Claude Design.

O Open Design é um ambiente de trabalho de design com IA que aceita modelos locais e traz orientação e disciplina de design próprias. Essa camada explica boa parte do resultado: o autor não pediu a um modelo pelado adivinhar aparência, paleta e estrutura de uma página. O ambiente dirige e o modelo executa.

O retorno impressionou pelo conjunto. A paleta combinava com um livro de colorir, em lugar da página genérica de empresa com botão azul e blocos quadrados, e a página trouxe um jogo de clicar e pintar completamente funcional, pensado para o público que visitaria um site assim. Uma vitrine parada mostra intenção; uma interação funcionando permite que alguém experimente o produto antes de o livro existir.

Ter uma base visível também muda a conversa seguinte com o modelo. Em vez de pedir "algo mais alegre", você passa a apontar o que ficou errado: mantém estas cores, ajusta aquele desenho, reposiciona este bloco.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## O limite prático: 8GB de VRAM e a redução do cache

Rodar tudo no notebook tem um gargalo previsível. VRAM é a memória da placa de vídeo, e nela ficam partes da execução do modelo que precisam estar disponíveis ao mesmo tempo. Na RTX 3070 de 8GB da versão de notebook havia quase nada sobrando, e só abrir o Open Design já deixava o Qwen4 lento demais.

A saída não foi trocar de computador, e sim reduzir o cache do modelo, a memória que guarda o contexto durante o trabalho. Depois desse ajuste, a geração virou um passeio: 8 minutos para a primeira versão pronta, tempo curto para uma ideia que estava parada havia cerca de um ano.

Vale guardar a relação entre as duas coisas. O quanto de conversa o modelo consegue carregar e a velocidade de resposta disputam o mesmo espaço de vídeo. Reduzir o cache é escolher um contexto mais curto em troca de desempenho, e essa conta muda de máquina para máquina, apertando rápido em GPU de 8GB.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## O que ainda manca na página gerada

Os desenhos deixam claro que se trata de uma primeira versão. Whiskers, o gato, ficou com bigodes só de um lado. Trombone, o elefante, poderia passar por um rato em certos olhares. E o site não mostrava o livro de verdade, item que numa loja de livro de colorir precisa aparecer na primeira dobra.

São defeitos pequenos no código e grandes num produto infantil, porque personagem estranho chama a atenção do jeito errado. O autor avaliou, ainda assim, que dava para levar o resultado bem mais adiante sem reformulação completa. Consertar personagens e destacar o produto são ajustes sobre uma base existente, trabalho diferente de reconstruir página, paleta e interação.

O ponto útil do caso é o que ele diz sobre geração com IA: a revisão humana não sai da fila, ela muda de objeto. Você deixa de escrever do zero e passa a decidir o que corrigir, com algo concreto na tela para criticar.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## A régua certa para comparar com os modelos de nuvem

O autor é explícito sobre o escopo. O Qwen4 não concorre com o Opus 5.6 nem com outros modelos de fronteira do mercado, os mais avançados disponíveis hoje. A comparação dele acontece em outro andar: para as tarefas que a maioria das pessoas resolveria num modelo de nuvem, o modelo local se coloca como substituto confortável, sem atrito grande.

A referência pessoal é o Sonnet 4.5, modelo da Anthropic. Para o utilitário de backup, ele diz que facilmente tomaria o trabalho por algo vindo do Sonnet 4.5, pelo cuidado na execução. No conjunto das três tarefas, a sensação foi próxima de como aquele modelo se comportava, e o próprio autor admite que isso parece bom demais para rodar na GPU de um notebook de cinco anos.

Essa é observação de trabalho real, e não empate medido em benchmarks. Vale para tradução com pegadinhas, programa de backup e página com interação, numa RTX 3070 de 8GB, com raciocínio desligado e modelo em memória principal, sem custo de nuvem. Trocar a máquina, a variante do modelo ou a configuração muda os números junto.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Como funciona na prática: o verificador de backup passo a passo

Imagine que o seu backup de fotos roda toda semana e você nunca tem certeza de que ele copiou direito. Foi esse o cenário testado. O pedido feito via OpenCode foi um utilitário em Python que comparasse pasta original e pasta de backup arquivo por arquivo, e não apenas pela ficha de cada um.

Na prova das nove armadilhas, acertou oito: localizou os três arquivos ausentes, os dois que sobravam, os três com conteúdo alterado e a foto com um único byte corrompido, escondida atrás de nome, tamanho e data idênticos. Errou ao apontar mudança num arquivo que teve só a data alterada.

O caso mostra o desenho de um teste útil. Você pede a ferramenta, prepara casos com falhas de tipos diferentes e conta acertos e erros. Um script que passa em tudo isso está comparando conteúdo; um que aprova a foto corrompida está lendo metadados e vai te deixar com um backup inútil justamente na hora em que você precisar dele.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Linha do tempo

- Cerca de um ano antes do teste: um amigo do autor cria a ideia do Squishy Animals, negócio de livros de colorir que ficou sem site.
- Um ano antes do teste: tarefas como essa tradução, esse utilitário em Python e essa página eram o que o autor entregaria ao Claude.
- Antes da execução: Um post no Reddit afirma que o Qwen4, da Alibaba, está cerca de um ano atrás do Claude, e é daí que nasce o experimento.
- 2026: o ano em que o autor situa a virada da IA local de apenas usável para realmente útil.
- 25 de dezembro de 2026: publicação do relato no XDA Developers.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Quem ganha e quem perde com um modelo local desse porte

Ganha quem tem GPU modesta e tarefas repetitivas e bem delimitadas. Traduzir um e-mail de vez em quando, montar um utilitário de uso próprio e tirar uma primeira versão de página saíram com tempo conhecido e custo zero por consulta, sem assinatura de nuvem a cada chamada. Quem tem um projeto parado esperando a primeira versão ganha especialmente: 8 minutos de geração transformam uma ideia invisível em algo que dá para criticar.

Fica melhor na nuvem quem precisa de capacidade de fronteira. O próprio autor afasta o Qwen4 da briga com o Opus 5.6 e com os modelos mais avançados do mercado, e a comparação aceita por ele é com o Sonnet 4.5 de um ano atrás. Também perde quem trabalha com contexto longo enquanto outra aplicação pesada está aberta: a RTX 3070 de 8GB não tinha folga, e o ambiente de design ocupando vídeo derrubou a velocidade do modelo até o cache ser reduzido.

O ponto de equilíbrio aparece nos detalhes da execução. Um modelo local cobra em configuração, tempo de tela e conferência o que a nuvem cobra em fatura, e a resposta do teste é que, para o dia a dia bem delimitado, essa primeira conta já está paga de graça.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## O que ainda não se sabe

- Um usuário, uma máquina, três tarefas: os resultados medem o conjunto Qwen4 35B-A3B no llama.cpp, numa RTX 3070 de 8GB com 32GB de RAM, com expert offloading e raciocínio desligado. Fora desse arranjo, nada está medido.
- Não há benchmark no relato. A afirmação do autor é de proximidade com o Sonnet 4.5 nas tarefas dele, o que não autoriza esperar empate em testes padronizados nem usar qualquer saída sem revisão.
- O $1.249,50 documenta a troca do símbolo do euro pelo cifrão. O cifrão isolado não confirma moeda nenhuma, e o número correto no original era €1.249,50.
- O placar de 8 de 9 vale para aquele conjunto de nove armadilhas, com os tipos de mudança que o autor plantou. Outro padrão de falha no backup pode ter outro comportamento da ferramenta.
- O alarme falso é parte do resultado: um arquivo com data alterada e conteúdo igual foi apontado como diferente. Em verificação automatizada, falso positivo também custa tempo.
- Estimativa de trabalho com modelo local precisa contar o excedente gerado por iniciativa do agente.
- Personagem e produto pedem olho humano. Bigodes de um lado, elefante que parece rato e o livro ausente da vitrine passaram na geração e só foram percebidos na revisão.
- A faixa de uso que a página gerada suporta sem reformulação completa é avaliação do autor sobre esse caso, e não uma medida de qualidade geral do Open Design.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## O que você pode fazer

1. Escolha um projeto parado que espera a primeira versão, pequeno e do tipo que você mesmo sabe julgar. No teste, foi a página de uma ideia de livro de colorir parada havia cerca de um ano. Você avalia a saída com critério próprio, sem depender do julgamento do modelo, e a primeira geração vira ponto de partida.
2. Conecte um modelo local ao Open Design e peça a primeira versão da página, descrevendo o negócio e para quem é a página. O ambiente é gratuito, de código aberto e aceita modelos locais. Resultado esperado: uma base visual com direção de design, como a paleta de livro de colorir e o jogo de clicar e pintar do caso testado.
3. Se a memória de vídeo apertar, reduza o cache do modelo. No teste, abrir o ambiente de design deixava o Qwen4 lento demais na RTX 3070 de 8GB, e o ajuste destravou a geração, que então levou 8 minutos até a primeira versão pronta.
4. Depois da base pronta, faça pedidos específicos, do tipo "complete os bigodes do Whiskers", "refaça o Trombone para parecer um elefante" e "coloque o livro real na primeira dobra". Você conserva o que funcionou e mantém o controle do que o público vai ver.
5. Revise todo valor, moeda, prazo e condição que vier de tradução antes de pagar, assinar ou responder ao remetente. O erro que apareceu no teste, o €1.249,50 devolvido como $1.249,50, não chega à sua fatura se você conferir o número contra o original.
6. Para qualquer ferramenta de verificação que o modelo escrever, plante casos com falhas de tipos diferentes, como as nove armadilhas do relato: arquivos ausentes, extras, com conteúdo alterado, só com a data mudada e um com byte corrompido mantendo nome, tamanho e data. Você descobre se tem uma checagem superficial ou uma verificação que serve.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Glossário

- Modelo local: Programa de IA que roda no seu próprio computador, em vez de rodar num servidor de empresa acessado pela internet.
- Qwen4 35B-A3B: A variante exata do Qwen4, modelo da Alibaba, usada no teste, escrita assim no relato.
- Llama.cpp: programa que executa modelos locais direto na sua máquina; foi o usado para rodar o Qwen4 no teste.
- Expert offloading: Configuração que deixa a maior parte do modelo residente na memória principal em vez de tudo na memória da placa de vídeo.
- RAM (memória principal): Memória de trabalho do computador, onde ficam as partes do modelo descarregadas da GPU; eram 32GB no teste.
- VRAM: Memória da placa de vídeo, onde ficam partes da execução do modelo; a RTX 3070 do teste tem 8GB.
- Cache do modelo: Memória que guarda o contexto durante o trabalho; reduzi-lo libera VRAM e devolve velocidade.
- Raciocínio (reasoning): Modo em que o modelo trabalha em etapas internas antes de responder; ficou desligado no teste para as respostas saírem mais rápidas.
- Byte: Menor unidade de dados; alterar um byte muda o conteúdo de um arquivo sem mexer em nome, tamanho ou data.
- Metadados de arquivo: A ficha do arquivo, nome, tamanho e data, que pode permanecer idêntica mesmo com o conteúdo diferente.
- OpenCode: A ferramenta pela qual o autor passou o pedido e recebeu o programa em Python do Qwen4.
- Open Design: Ambiente de design com IA, gratuito e de código aberto, que aceita modelos locais e traz orientação de design própria; é apresentado como alternativa ao Claude Design.
- Modelo de fronteira: O mais avançado disponível no mercado no momento; o relato cita o Opus 5.6 como exemplo do que o Qwen4 não alcança.
- Falso positivo: Alarme que aponta diferença onde os dados não mudaram; foi o único erro da ferramenta de backup no teste.
- Benchmark: Teste padronizado para comparar modelos; o relato não usa benchmark, usa tarefas de trabalho real.

## Para onde ir depois

- Repita as três tarefas na sua máquina com material seu: um texto num idioma que você não domina, um utilitário pequeno e uma primeira versão de página.
- Compare a saída com trabalho que você já fez num modelo de nuvem, como o autor fez com os utilitários em Python que pedia ao Claude. A referência anterior é o que transforma a impressão em avaliação.
- Monte sua lista de conferência com os erros registrados no teste: moeda, prazo, personagem e produto visível na página.
- Rode a mesma tradução com o raciocínio ligado e com o cache maior para ver quanto tempo e qualidade mudam no seu hardware.
- Separe uma ideia parada sua, das que ficam esperando a primeira versão, e pratique o ciclo completo: gerar, apontar defeitos específicos, corrigir, revisar números antes de publicar.
- Leia o relato completo, com as três tarefas e as telas do resultado, na fonte da matéria.

Fonte: <https://www.xda-developers.com/qwen4-can-do-most-of-what-claude-could-a-year-ago-and-it-runs-on-my-8gb-gpu/>

## Além do vídeo

- A tradução aparece na matéria como um chat em modo escuro, com o reparo orçado, o pedido de decisão até sexta e a lista do que o destinatário precisava fazer.
- No card de apresentação, o Open Design é descrito como um ambiente de trabalho de design com IA de código aberto, utilizável com qualquer modelo local, com página própria além do repositório no GitHub.
- A linha de abertura da matéria resume o serviço prestado pelo modelo: código, respostas a consultas e design, tudo sem custo.
- O autor conta que a avaliação o deixou inclinado a considerar o resultado a sério, mas que o experimento deixou espaço para nuances importantes.
- Quem conduziu o teste veio de uma carreira em banco, escreve sobre tecnologia há mais de sete anos e acompanha a indústria de semicondutores, de NVIDIA a AMD e ARM.
