# Qwythos 9B fez o app de notas inteiro na sua placa

_2026-12-31 · reportagem_

Um teste publicou o mesmo prompt para três IAs de programação, Opus 5.6, GPT-6.3 Astra e Qwythos 9B v2, com a tarefa de construir um gerador de nota de cobrança em um único arquivo HTML, offline e sem biblioteca externa. Este material destrincha as regras que definiram o desafio, o que cada modelo entregou, quanto tempo levou e por que duas das três entregas não podiam ser enviadas a um cliente. A parte central explica como rodar um modelo local de porte pequeno pelo LM Studio numa RTX 3070 de 8 GB, com compressão, contexto, temperatura e penalidade de repetição usados no teste. Você sai sabendo montar o pedido certo: escopo limitado, regras de cálculo escritas e base pronta antes do visual, deixando o modelo mais forte para acabamento e testes pesados. Fica também um portão de três provas, totais, campos preenchidos na prévia e PDF sem corte, para separar protótipo de documento enviável.

## O contexto

Um gerador de nota de cobrança parece o pedido mais fácil do mundo para uma IA de programação: é um formulário que vira um PDF. Ele serviu de teste exatamente por isso. O documento vai às mãos de quem paga, e um total alguns centavos diferente já tira a utilidade da ferramenta inteira. Qualquer modelo consegue imitar um layout bonito, então a conta é o que separa um resultado de outro. O teste colocou o Opus 5.6, o GPT-6.3 Astra e o Qwythos 9B v2 para construir o mesmo programa com o mesmo prompt, e foi publicado em 28 de dezembro de 2026 no site XDA Developers.

Freelancers e donos de negócio dependem desse documento todo dia, e um dado errado passa má impressão justamente porque a nota cobra dinheiro. Existe mercado pago para essa tarefa: aplicativos como o FreshBooks cobram tarifa porque resolvem sozinhos as partes chatas do processo. Montar a própria versão com um modelo de IA é o caminho barato, e a comparação mostra onde esse caminho costuma quebrar.

O desenho da comparação é o que dá valor ao resultado: duas IAs de modelo principal rodando na nuvem contra um modelo local rodando na placa de vídeo da própria máquina. A pergunta prática para quem trabalha com IA é até onde o computador que você já tem entrega um documento enviável e em que ponto ele para no rascunho.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## O pedido: um arquivo HTML, offline, sem biblioteca

O brief exigiu um único arquivo HTML funcionando sem internet, sem baixar biblioteca nem fonte. Nada de servidor: tudo roda no navegador. O layout tinha formulário à esquerda e a prévia da nota à direita, atualizando enquanto você digita. Essa restrição obriga o modelo a escrever sozinho o que uma biblioteca pronta resolveria por cima: soma, formatação de moeda, estado salvo no navegador e folha de impressão.

Um arquivo sem dependências também é o que você anexa num e-mail e abre em qualquer computador, sem instalar nada. A contrapartida é que cada detalhe de regra vem do prompt, e nada esconde erro de conta atrás de framework. O defeito aparece na primeira impressão, quando o documento precisa sair inteiro na página.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## As regras que a nota tinha de cumprir

O pedido pesou mais funcionamento do que aparência, e a lista abaixo funciona como checklist para quem quer montar a própria ferramenta com um modelo de IA. Regra escrita é o que dá como conferir o resultado: sem ela, sobra only a impressão de que está bonito.

- A numeração começava em INV-0001 e subia sozinha a cada documento novo.
- O vencimento caía 14 dias depois da data de emissão e continuava editável.
- O imposto entrava depois do desconto; essa ordem seguiu a regra da região de quem fez o teste, e a regra de imposto muda de um lugar para outro, então vale conferir a sua antes de montar a ferramenta.
- Cada valor precisava de duas casas decimais e do símbolo da moeda certa, com várias moedas para alternar no mesmo documento.
- O botão salvar guardava as notas no navegador, com uma lista para reabrir cada uma delas.
- Baixar o PDF tinha de imprimir somente a nota, em uma única folha A4.
- O teste trouxe um estúdio de exemplo, um cliente de exemplo e três itens de linha, com valores que precisavam fechar uma soma combinada; dados fictícios no lugar dos reais protegiam informação confidencial durante a demonstração.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Opus 5.6: seis minutos e um teste que o próprio modelo fez

O Opus 5.6 rodou no modo Medium do aplicativo Claude Code para desktop e entregou o app inteiro em seis minutos, sem nenhum ajuste manual no caminho. A escolha de modo importa na leitura do número: seis minutos é tempo daquele modo de esforço, naquela ferramenta, para aquele pedido, e serve de referência de prazo para tarefas do mesmo porte.

Antes de entregar, o modelo abriu o trabalho no Edge e no navegador embutido do Claude e testou sozinho, chegando a verificar se uma nota com 33 itens caberia em uma página. O total veio correto de primeira e o PDF saiu em uma folha limpa, inclusive nessa lista maior de itens. A auto-verificação é o comportamento que mais pesa aqui: um erro de layout de impressão costumava aparecer só na mão de quem recebe a nota, e foi ele que derrubou outro candidato do lote.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Os controles de uso que o Opus 5.6 acrescentou sem pedido

O diferencial da entrega do Opus 5.6 está nos cuidados com o uso depois da entrega, coisas que o prompt não pediu e que quem cobra clientes reconhece na primeira semana.

O ponto fraco dessa entrega é a aparência: o visual ficou cinza e discreto, e a janela de impressão do Claude não mostrou prévia, embora o PDF saísse certo. Nessa tarefa, a prévia da janela de impressão não era o documento final, então julgar o trabalho por ela levaria a um diagnóstico errado.

- O Opus 5.6 não deixa salvar duas notas com o mesmo número, erro que confunde facilmente o time financeiro do cliente.
- O vencimento acompanha a data de emissão automaticamente até você mudar a data manualmente; depois disso o modelo respeita a sua escolha.
- O app avisa quando o vencimento cai antes da emissão.
- Desconto, observações e dados de pagamento vazios somem do documento, em vez de virar linha zerada ou título vazio; no exemplo do teste não havia desconto, e a linha de desconto simplesmente não apareceu nos totais.
- A lista de notas salvas mostra cliente, vencimento e total de cada uma, permitindo achar a nota certa sem abrir todas.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## GPT-6.3 Astra: o mais rápido, com as contas mais bem cuidadas

O GPT-6.3 Astra foi o mais rápido do lote, levando pouco mais de três minutos, e entregou a interface mais bonita. Antes de entregar, ele abriu o arquivo no Chrome para conferir os próprios totais e o layout de impressão. A linha recente de modelos da OpenAI aparece no teste com acabamento visual acima da média, o que conta a favor quando alguém além de você vai olhar a ferramenta.

Nas contas, o Astra foi o mais cuidadoso: converteu tudo em centavos inteiros antes de somar qualquer coisa. Trabalhar com números inteiros em vez de valores decimais evita o problema clássico de representação decimal no computador, que produz centavos fantasma em somas com quantidades e alíquotas quebradas. A numeração subiu certa mesmo ao trocar de moeda, e o modelo recusou salvar ou imprimir sem número e datas. O PDF ainda sai com o número da nota no nome do arquivo.

O capricho chegou à marca: o Astra criou o nome Folio e um logotipo para o estúdio de exemplo, sem ninguém pedir. É o tipo de entrega que agrada ao olho e que não tem peso nenhum na decisão de enviar ou não uma cobrança.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Os dois tropeços do Astra no caminho do cliente

A prévia de impressão cortou as bordas do documento: o título da nota e os últimos algarismos dos valores escapavam da página. Uma soma correta que chega ilegível vira cobrança contestada, e o problema aparecia justamente na etapa em que o arquivo viraria PDF.

A segunda falha mexe no bolso do cliente. Se você define um vencimento próprio e depois muda a data de emissão, o Astra apaga a sua escolha e volta aos 14 dias automáticos, sozinho. O cliente recebe uma nota com data de vencimento que ninguém decidiu, e isso acontece depois de o documento sair da sua tela. Por esses dois pontos o Astra não ficou pronto para envio, ainda que as contas estivessem certas.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Antes do Qwythos: o Bonsai 27B travou no CSS

A primeira tentativa local foi com um modelo maior, o Bonsai 27B, de 27 bilhões de parâmetros. Ele se perdeu ao escrever as regras de cor das moedas, assunto que o pedido nem citava. A repetição não parou e o arquivo foi cortado no meio do CSS, a parte que cuida da aparência da página. A tela abriu em branco.

Um loop de repetição é um modo de falha típico de modelo de linguagem: ele entra num padrão e não consegue sair, consumindo o limite de geração até o arquivo terminar no meio de uma instrução. Arquivo cortado no meio do CSS significa sintaxe incompleta, e navegador não renderiza HTML com a folha de estilo interrompida: o resultado é página vazia, mesmo com a lógica de cálculo correta escrita antes.

Nada disso foi desperdício. A tentativa seguinte trocou de modelo e ganhou um limite para o tamanho das regras visuais, exatamente para impedir que a mesma fuga acontecesse.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Como rodar o Qwythos 9B v2 numa RTX 3070 de 8 GB

![Instale o LM Studio: o modelo baixa e roda no próprio computador, longe da nuvem.](figuras/09-como-rodar-o-qwythos-9b-v2-numa-rtx-3070.png)

_Instale o LM Studio: o modelo baixa e roda no próprio computador, longe da nuvem._

O Qwythos 9B v2 foi o candidato de porte pequeno, escolhido depois do tropeço do modelo maior. A atualização v2 foi feita justamente para cortar a repetição sem fim que derrubou o Bonsai 27B, o defeito exato que apareceu na tentativa anterior. As configurações abaixo são as do teste: mudar placa, compressão ou contexto muda o resultado observado.

1. Instale o LM Studio (lmstudio.ai), programa que baixa o modelo e roda tudo no próprio computador, longe da nuvem. Resultado esperado: o modelo aparece disponível na máquina para carregar.
2. Carregue o Qwythos 9B v2 na compressão Q4_K_M. Essa versão comprimida cabe nos 8 GB de VRAM da RTX 3070, a memória de vídeo da placa. Resultado esperado: o modelo sobe na placa sem estourar a memória.
3. Ajuste a janela de contexto para perto de 60 mil tokens e desligue o raciocínio estendido. Resultado esperado: espaço suficiente para o arquivo HTML inteiro caber na conversa, sem gastar geração com cadeia de raciocínio.
4. Deixe a temperatura em 0,45 e a penalidade de repetição em 1, valor que desliga a penalidade. Resultado esperado: geração mais determinística, que ajuda a manter o arquivo dentro do escopo pedido.
5. Reaproveite o mesmo prompt da comparação, acrescentando um limite para o número de linhas de CSS. Resultado esperado: o modelo tem até onde ir na parte visual e não vaga por regras de cor que ninguém pediu.
6. Dispare a geração. No teste, o aplicativo saiu inteiro numa única passada, sem entrar em loop.

Fonte: <https://lmstudio.ai/>

## O resultado local: 5.226 tokens em quatro minutos e meio

Com o limite nas linhas de CSS no lugar, o Qwythos 9B v2 escreveu 5.226 tokens a cerca de 19 tokens por segundo, o que deu quatro minutos e meio de geração. Token é a unidade de texto que o modelo produz, então a divisão entre quantidade gerada e velocidade explica o prazo: são dois números que andam juntos e que valem apenas para aquela tarefa, naquela placa, com aquela compressão.

Comparado aos seis minutos do Opus 5.6 e aos pouco mais de três minutos do GPT-6.3 Astra, o tempo do modelo local fica no meio do lote. A diferença de escala entre os três aparece aqui: o Qwythos tem 9 bilhões de parâmetros e rodou comprimido em 8 GB de VRAM, enquanto os outros dois trabalharam com folga na nuvem. Não dá para tirar de uma corrida dessa uma velocidade geral do modelo nem previsão de prazo para tarefas maiores.

Nada de loop no caminho, e os totais bateram com os dos modelos grandes do teste. O visual ficou apresentável, do tipo que um estúdio pequeno mostraria a um cliente.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## O limite do protótipo: conta certa, tabela vazia

A condição honesta desse protótipo local é que os itens não chegam à nota. A tabela aparece vazia, com os totais certos logo abaixo. Quem recebe a cobrança veria valores fechados sem nenhuma linha de serviço por trás, o que é o pior tipo de documento para mandar a um cliente.

Completam a lista os nomes da empresa e do cliente trocados e o recurso de salvar, que guarda só uma nota por vez.

- A explicação mais provável é a ligação entre formulário e prévia, e não o miolo do programa: a arquitetura básica estava lá e a matemática fechou certinha.
- Os três defeitos citados são apontados como corrigíveis; a leitura do teste é de um protótipo próximo do funcional, não de um arquivo descartável.
- O arquivo ainda não deve ir a um cliente sem esses ajustes, mesmo com os totais batendo com os dos modelos maiores.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Quem ganha e quem perde

Todos os três acertaram as contas, resultado que surpreendeu quem conduziu o teste, e foi o resto da operação que decidiu o ranking. Numeração, vencimento, moeda, salvamento e impressão pesaram mais do que o cálculo em si.

- Opus 5.6: Veio pronto para o envio direto. A aparência é simples, mas o PDF coube em uma página limpa com 33 itens e os controles de uso funcionaram todos.
- GPT-6.3 Astra: Entregou o documento mais bonito e a matemática mais cuidadosa do lote, e as páginas cortadas tiraram o envio da mesa.
- Qwythos 9B v2: Fechou um aplicativo inteiro em uma placa de 8 GB, sem travar, e foi a surpresa do teste. Pede ajustes na prévia e no salvamento para virar confiança total.
- Modelo local maior no teste (Bonsai 27B): não completou a tarefa; o arquivo nasceu cortado e abriu em branco.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Como funciona na prática

![O esqueleto que o modelo local levanta: formulário, prévia, moeda e total.](figuras/13-como-funciona-na-pratica.png)

_O esqueleto que o modelo local levanta: formulário, prévia, moeda e total._

Imagine que você mantém um estúdio pequeno e precisa de uma nota que comece em INV-0001, some três itens de linha e saia em uma folha A4, com vencimento 14 dias depois da emissão. O caminho barato abre a tarefa com um modelo local como o Qwythos 9B v2, que levanta o esqueleto: formulário à esquerda, prévia à direita, campos de moeda e a lógica de total já escrita.

Esse esqueleto é um protótipo, e o teste mostra por que tratá-lo como produto seria caro. No caso do Qwythos, a tabela de itens saiu vazia e os nomes de empresa e cliente vieram trocados: dois defeitos que passam na prova do total e falham na prova da prévia. A correção do formulário que alimenta a prévia é serviço para o modelo mais forte, aquele que você deixa para quando o acabamento e os testes pesarem.

Um caso parecido aconteceu do lado do Astra, que tinha a matemática mais cuidadosa do lote e ainda assim cortou o título e os últimos algarismos na prévia de impressão. Capricho visual e centavos exatos cobrem metade do caminho; a outra metade é o documento sair como foi pensado, e isso se confere antes do envio, não depois.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## O que conferir antes de confiar no resultado

Há diferença entre o que o teste mediu e o que ele sugere, e misturar as duas coisas leva a decisões erradas sobre a própria máquina.

- A explicação para a tabela vazia do Qwythos 9B v2 é a mais provável, não uma confirmação: pode ser a ligação entre formulário e prévia. Abra o arquivo e teste antes de assumir a causa.
- Cada número de tempo e de velocidade vale para um prompt, uma placa e uma configuração específica. Trocar compressão, contexto ou modo de esforço muda o resultado observado.
- A ordem do imposto depois do desconto seguiu a região de quem fez o teste. A regra do seu lugar pode ser outra, e ela precisa entrar escrita no prompt.
- As páginas cortadas do Astra apareceram na prévia de impressão; já a janela de impressão do Claude não mostrou prévia alguma e mesmo assim o PDF saiu certo. A prévia da janela não é prova suficiente nem prova de falha.
- O teste avaliou um arquivo de demonstração com estúdio, cliente e três itens fictícios. Ele não rodou sua carteira de clientes, sua tabela de moedas nem seu volume de notas.
- Protótipo que abre e calcula não é produto enviável: sem a conferência dos itens na nota, o documento sai errado e chega pronto ao cliente.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## O que você pode fazer hoje

A fórmula do teste vale para qualquer tarefa parecida e começa pelo caminho barato, usando o que você já tem em casa.

1. Escolha uma tarefa bem delimitada, do tipo um único arquivo com regras explícitas, e peça o esqueleto a um modelo local. Resultado esperado: base funcionando na sua máquina, sem custo de nuvem.
2. Escreva no pedido o escopo limitado de código, inclusive limite para o tamanho das regras visuais, como um teto de linhas de CSS. Resultado esperado: o modelo para dentro do que foi pedido em vez de inventar regras de cor.
3. Declare as regras de cálculo por extenso: ponto de partida da numeração, distância do vencimento, ordem entre desconto e imposto, casas decimais e moedas aceitas. Resultado esperado: totais conferíveis contra os seus próprios números.
4. Peça a base antes dos detalhes visuais e deixe o modelo mais forte para o acabamento e os testes pesados. Resultado esperado: o esforço caro vai para onde o erro custa dinheiro.
5. Rode as três provas antes de enviar qualquer documento: os totais batem, os campos aparecem preenchidos na prévia e o PDF sai sem corte, testado com uma lista grande de itens, como a de 33 linhas do teste. Resultado esperado: um arquivo que você mandaria a um cliente sem medo.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Glossário

- Token: Unidade de texto que um modelo de IA gera; a velocidade de um modelo local se mede em tokens por segundo.
- Janela de contexto: Quantidade de texto que o modelo consegue manter na memória durante a conversa; cerca de 60 mil tokens foi o valor usado no teste.
- Modelo local: IA que roda no próprio computador, sem enviar dados a um serviço na nuvem.
- VRAM: Memória da placa de vídeo; 8 GB foi o espaço disponível na RTX 3070 do teste.
- Q4_K_M: Formato comprimido do modelo, que reduz o espaço de memória ocupado para que ele caiba em placas menores.
- Parâmetro: Valor ajustado dentro do modelo durante o treinamento; 9 bilhões e 27 bilhões foram os portes comparados no lote local.
- CSS: Linguagem que define a aparência da página; um arquivo cortado no meio do CSS abre em branco no navegador.
- Raciocínio estendido: Modo em que o modelo gera etapas de pensamento antes da resposta; no teste ele foi desligado.
- Temperatura: Ajuste que controla quanto o modelo varia na escolha das palavras; 0,45 foi o valor do teste.
- Penalidade de repetição: Ajuste que pune trechos repetidos; o valor 1 equivale a deixar a penalidade desligada.
- Loop de repetição: Falha em que o modelo entra num padrão e não consegue sair, gastando a geração até o arquivo terminar cortado.
- Modo Medium: Nível de esforço escolhido no aplicativo Claude Code para desktop para rodar o Opus 5.6.
- Item de linha: Cada serviço ou produto listado na nota, com seu valor individual.

## Para onde ir depois

- Baixe o LM Studio em lmstudio.ai e carregue um modelo pequeno na compressão que caiba na sua placa, começando pelo contexto e pela temperatura usados no teste.
- Refaça o pedido com as regras da sua região, escrevendo no prompt a ordem entre desconto e imposto e as moedas que você aceita.
- Monte seu próprio conjunto de demonstração com um estúdio fictício, um cliente fictício e três itens de linha cuja soma você já conhece, para conferir os totais sem expor dados reais.
- Depois da primeira geração, imprima o PDF com uma lista grande de itens, na casa dos 33 itens testados, para ver se a folha quebra.
- Leia o teste completo no XDA Developers para conferir cada entrega na íntegra.
- Repita a mesma tarefa com outro modelo local que sua placa aguente e compare tempo de geração, presença de loop e resultado da prévia de impressão.

Fonte: <https://www.xda-developers.com/used-opus-5-6-gpt-6-3-astra-qwythos-9b-to-build-invoice-generator-only-one-was-ready-to-send-to-client/>

## Além do vídeo

- A leitura de mercado que abre o teste: aplicativos como o FreshBooks cobram tarifa porque resolvem sozinhos as partes chatas de gerar nota, o que faz da tarefa um bom banco de prova.
- A nota de que a Anthropic afirma que o Opus 5.6 faz mais para verificar o próprio trabalho do que o 5.5 fazia, e que o teste usou essa promessa como motivo para escolher a tarefa.
- A observação de que construções feitas com GPT-6.2 e GPT-6.3 Astra costumam ter o visual mais cuidado, e o Astra evita deliberadamente a aparência de ferramenta feita por IA.
- A avaliação de que a escolha de um modelo local de porte pequeno foi pessoal: o Qwythos vinha sendo um dos favoritos de quem conduziu o teste naquele período, e o objetivo declarado era ver até onde um 9B chegaria, não esperar paridade com os modelos de nuvem.
- A leitura de que o Bonsai 27B se mostrou um modelo de programação mais fraco ao travar numa tarefa que nem pedia regras de cor.
- A lista de itens de linha do estúdio de exemplo tinha valores que precisavam fechar uma soma combinada, o que permitia conferir o resultado sem revelar o montante real de um trabalho.
