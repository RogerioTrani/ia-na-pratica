# RTX 3050 de 6 GB ganha 17,9% de FPS sem trocar de placa

_2026-12-06 · reportagem_

Esta apostila explica como uma RTX 3050 ganhou cerca de 18% de desempenho no FurMark 2 sem troca de peças, ao liberar um limite de energia escondido na VBIOS. Você vai entender o que é Power Limit, por que uma trava de 37,5 W derrubava o clock mesmo sem superaquecimento e como a IA ajudou a isolar esse limite. Também vai ver os números do teste, o que eles significam e por que o ajuste de 50 W não serve para uso diário. Por fim, conhece os riscos, incluindo a instabilidade em metade dos testes e a possibilidade de queimar componentes.

## O contexto

A GeForce RTX 3050 foi lançada há quase cinco anos e ainda pode ser encontrada à venda, principalmente na versão de 6 GB, que chegou ao mercado depois do modelo de 8 GB. Trata-se de uma placa de vídeo de entrada, pensada para jogos leves e médios.

Com o tempo, jogos mais exigentes passaram a pressionar a placa além do que ela entrega com folga. Nesses casos, a GPU (a parte da placa que processa imagens) fica sem potência para manter a velocidade desejada, e o número de quadros por segundo cai.

Foi nesse cenário que um overclocker decidiu investigar uma queda de desempenho que parecia não ter causa aparente. A resposta acabou sendo uma configuração de fábrica da própria placa, e não um problema de calor.

## O mistério da queda de clock

O overclocker SkatterBencher estudava desde 2023 uma EVGA GeForce RTX 3050 XC Gaming de 8 GB. A placa usava refrigeração líquida, controle externo de tensão e outras modificações, mas mesmo assim sofria quedas fortes de clock sob cargas pesadas.

Clock é a frequência de trabalho da GPU, medida em megahertz (MHz). Quanto maior o clock, mais operações a placa faz por segundo. Quando o clock cai, o desempenho cai junto, mesmo que o software continue pedindo o mesmo trabalho.

O teste que revelava o problema era o FurMark, um benchmark de estresse gráfico. Benchmark é um programa que mede o desempenho de um componente em uma tarefa padronizada, e o estresse gráfico leva a placa ao limite. Nesse teste, o clock despencava, mas os termômetros marcavam temperatura normal. Por isso, superaquecimento deixou de ser a explicação mais provável.

## Power Limit e a trava escondida na VBIOS

Power Limit é o teto de consumo de energia que a placa pode usar. Ele existe para proteger a placa e a fonte de energia. Quando a GPU tenta consumir mais do que esse teto, o controle da placa reduz a frequência para respeitar o limite.

A VBIOS é o firmware gravado na própria placa de vídeo, responsável por configurar seu funcionamento desde a inicialização. Nela há uma tabela de políticas, e cada linha define um comportamento. Na investigação, a IA apontou a linha 16 dessa tabela como a responsável pela queda.

Essa linha estava configurada de fábrica em 37,5 W para o trilho principal da GPU. Trilho de energia é o caminho elétrico que alimenta uma parte da placa. Sempre que o consumo desse trilho passava de 37,5 W, o hardware reduzia o clock efetivo para cerca de dois terços da frequência configurada. A trava atuava no hardware, e não por causa de temperatura.

## Como a IA entrou na investigação

Em 2026, o overclocker retomou o projeto com o Claude Code, ferramenta da Anthropic usada para escrever programas. Com ela, ele criou aplicações de diagnóstico em CUDA, a plataforma de programação da Nvidia que permite rodar código diretamente na GPU.

Essas aplicações liam os registros da VBIOS em tempo real, ou seja, mostravam o que a placa estava configurada para fazer enquanto o teste rodava. Esse tipo de leitura transforma uma suspeita vaga em dados que podem ser comparados entre um teste e outro.

Depois de cerca de três horas de investigação, a IA ajudou a isolar o gargalo na linha 16. A lição para quem programa é que a ferramenta acelera a busca, mas a conclusão depende de medir e comparar os resultados.

## O ajuste temporário de 50 W

![Antes e depois do limite de energia: de 37,5 W para 50 W, sem regravar a VBIOS.](figuras/05-o-ajuste-temporario-de-50-w.png)

_Antes e depois do limite de energia: de 37,5 W para 50 W, sem regravar a VBIOS._

Com o problema identificado, o overclocker elevou o limite de 37,5 W para 50 W. Isso representa um aumento de cerca de 33% no teto de consumo do trilho.

A mudança foi feita de forma temporária, em tempo de execução, sem alterar o firmware gravado na placa. Ou seja, ela vale enquanto o programa está rodando e não reprograma a VBIOS. O clock base configurado da GPU também não foi alterado. A placa apenas passou a usar energia que já podia consumir, mas que estava bloqueada pela trava.

O resultado apareceu no mesmo teste. Os números estão na seção seguinte, com o que cada um significa.

## Os números

![Quadros por segundo no FurMark 2 em 1080p: 73 antes e 86 com o limite de 50 W.](figuras/06-os-numeros.png)

_Quadros por segundo no FurMark 2 em 1080p: 73 antes e 86 com o limite de 50 W._

Os resultados abaixo são do FurMark 2 em 1080p, com a comparação entre o antes e o depois da liberação do limite de 50 W. Cada número só vale para esse teste e nessa configuração.

- Quadros por segundo (FPS): foram de 73 para 86, um ganho de 17,9%. FPS mede quantas imagens a placa entrega por segundo; quanto mais alto, mais fluida a imagem. Esse é o ganho medido no benchmark, e não uma promessa para qualquer jogo.
- Clock da GPU: foi de 1.534 MHz para 2.036 MHz, um aumento de 32,7%. Esse é o ritmo de trabalho do núcleo, e o aumento de clock é a causa direta do ganho de quadros nesse teste.
- Teto de energia: de 37,5 W para 50 W, aumento de cerca de 33%. Esse é o limite liberado, e não o consumo medido da placa em cada momento.
- Ajuste estável: 45 W foi o máximo estável, com ganho de 14,7%. O ganho menor mostra que, quanto mais energia liberada, mais a placa se aproxima do limite de estabilidade.

## Como funciona na prática

Imagine que você roda o FurMark 2 em 1080p com a placa no limite original de 37,5 W. Ao chegar à carga pesada, o consumo passa desse teto, o hardware derruba o clock para perto de dois terços do valor configurado e a imagem perde fluidez. Você vê a queda nos quadros, mas os termômetros continuam normais, o que confunde.

Agora imagine que o mesmo teste roda com o limite liberado para 50 W. O consumo pode ficar acima de 37,5 W sem que a trava derrube o clock. O clock sobe, e a média de quadros passa de 73 para 86 por segundo nos números medidos.

O que muda para quem lê é a causa da queda. Ela estava no limite configurado, e não no calor. Por isso, a mesma placa pode render mais sem nenhuma peça nova, mas o ganho vem acompanhado do risco de consumir mais energia do que a configuração de fábrica prevê.

## Linha do tempo

![Linha do tempo do estudo: de 2023 à publicação da reportagem do Canaltech em 04/12/2026.](figuras/08-linha-do-tempo.png)

_Linha do tempo do estudo: de 2023 à publicação da reportagem do Canaltech em 04/12/2026._

- Há quase cinco anos: a GeForce RTX 3050 é lançada.
- 2023: o overclocker SkatterBencher começa a estudar a EVGA RTX 3050 XC Gaming de 8 GB e a queda de clock no FurMark.
- 2026: ele retoma o projeto e usa o Claude Code para escrever aplicações de diagnóstico em CUDA.
- Após cerca de três horas de investigação: a IA ajuda a isolar a trava de 37,5 W na linha 16 da VBIOS.
- 04/12/2026: a reportagem do Canaltech sobre o destravamento é publicada, com os resultados do FurMark 2 e os alertas do autor.

## Quem ganha e quem perde

Quem ganha, em tese, são os donos de RTX 3050 que sofrem com queda de desempenho em jogos pesados e aceitam mexer na configuração da placa. Nos testes medidos, o ganho foi de 17,9% com 50 W e de 14,7% com 45 W. Esses números não garantem o mesmo resultado em outros jogos ou outras placas.

Quem perde são as pessoas que querem uma placa estável para o uso do dia a dia. O próprio autor afirma que o ajuste não serve para uso diário. Além disso, metade dos testes com 50 W causou instabilidade e travamentos.

Também perde quem remove proteções de fábrica, porque isso pode queimar componentes. E o código usado no teste é específico para o controlador de tensão daquela EVGA modificada fisicamente, por isso não vale para qualquer RTX 3050.

## O que ainda não se sabe

O principal ponto de atenção é a estabilidade. O ajuste de 50 W causou instabilidade e travamentos em metade dos testes. O limite estável medido foi de 45 W, com ganho de 14,7%. Quem for testar deve partir do valor estável, e não do valor máximo que a placa aceita sem cair.

Outro cuidado é a origem do ganho. Ele foi medido em um benchmark específico, o FurMark 2 em 1080p. Desempenho em jogos reais pode mudar, e o resultado de uma placa não vale para outra, porque o código foi escrito para uma EVGA modificada fisicamente.

Por fim, existe o risco físico. Remover proteções de fábrica pode queimar componentes. Quem não tem experiência com ajustes de tensão e energia deve tratar esse risco como real, sem depender de um teste feito por outra pessoa.

- Estabilidade: 50 W teve instabilidade e travamentos em metade dos testes.
- Limite estável: 45 W, com ganho de 14,7%.
- Escopo: o código é específico para o controlador da EVGA modificada fisicamente.
- Uso: o ajuste não serve para uso diário, segundo o autor.
- Risco: remover proteções de fábrica pode queimar componentes.

## Glossário

- Power Limit: teto de consumo de energia que a placa pode usar antes de reduzir o desempenho.
- VBIOS: firmware gravado na placa de vídeo, que define como ela inicia e funciona.
- Clock: frequência de trabalho da GPU, medida em MHz; quanto maior, mais operações por segundo.
- FPS: quadros por segundo; quantas imagens a placa entrega a cada segundo.
- FurMark: benchmark de estresse gráfico, usado para levar a placa ao limite e medir o desempenho.
- CUDA: plataforma de programação da Nvidia que permite rodar código diretamente na GPU.
- Trilho de energia: caminho elétrico que alimenta uma parte da placa.
- Firmware: programa gravado no próprio hardware, que controla seu funcionamento básico.
- Benchmark: programa que mede o desempenho de um componente em uma tarefa padronizada.

## Além do vídeo

- Outro caso citado pelo Canaltech: uma RTX 5090 de notebook superou uma RTX 5080 de PC de mesa com modificações de destravamento de Power Limit.
