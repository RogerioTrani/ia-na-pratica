# Ash-Droid decide em 230 ms numa placa de 8 GB, sem rede

_2026-12-04 · noticia_

Esta apostila explica o Ash, um modelo compacto de visão e ação (VLA) criado pela Multiverse Computing a partir do π0.5, modelo open source da Physical Intelligence. Você vai entender por que rodar a decisão do robô na própria placa importa, como o modelo foi comprimido e recuperado, o que significam os números de tamanho, precisão, memória e latência, e em que casos esses resultados valem. Ao final, você saberá medir a latência e a memória na placa que vai no robô antes de prometer tempo real.

## O fato

Em 4 de dezembro de 2026, a Multiverse Computing publicou no Hugging Face o post que apresenta o Ash, um modelo de visão e ação (VLA) pensado para rodar na borda, isto é, dentro do próprio robô. O Ash foi construído aplicando a tecnologia CompactifAI, da própria empresa, ao π0.5, um dos principais modelos robóticos de código aberto, criado pela Physical Intelligence.

O Ash vem em duas versões, Ash-Droid e Ash-Libero. As duas têm cerca de 60% menos parâmetros que o modelo original. A empresa afirma que cada uma pontua mais alto em benchmarks públicos, roda em 40% a 50% menos tempo e usa metade da memória. O ponto central do anúncio é outro: o Ash cabe em um computador de borda comum, onde o original, como foi lançado, fica sem memória.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Por que isso importa

Um robô tem um computador de bordo que já roda o controle de movimento, a percepção dos sensores e o gerenciamento de energia. O modelo de IA que decide o que o robô faz precisa disputar memória e processamento com tudo isso. Em placas pequenas, esse espaço é curto.

A solução mais comum era levar a decisão para a nuvem. Funciona, mas cada decisão passa a depender de um link de rede. Esse link acrescenta atraso e pode cair no meio de um movimento. Ou seja, a conexão deixa de ser só um detalhe de infraestrutura e vira parte do controle do robô. Por isso, rodar o modelo localmente muda a conta para quem trabalha com robótica e IA no mundo físico.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Como funciona um modelo de visão e ação

![Imagens da câmera e uma instrução entram no modelo, que devolve movimentos para o robô.](figuras/03-como-funciona-um-modelo-de-visao-e-acao.png)

_Imagens da câmera e uma instrução entram no modelo, que devolve movimentos para o robô._

Um modelo de visão e ação, conhecido pela sigla VLA, recebe duas coisas: imagens da câmera do robô e uma instrução escrita, como pegue o objeto da mesa. Como saída, ele devolve movimentos. Por isso ele é chamado de cérebro do robô: é ele que transforma o que está sendo visto e pedido em gesto físico.

Cada execução do modelo é chamada de decisão. Uma decisão produz uma sequência curta de movimentos, não um único comando isolado. O tempo que leva uma decisão define com que frequência o robô consegue reavaliar a cena. Quanto mais rápida a decisão, mais o robô reage ao que acontece ao redor.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Como o Ash foi feito

![As quatro etapas que transformam o π0.5 no Ash, da análise ao ajuste fino.](figuras/04-como-o-ash-foi-feito.png)

_As quatro etapas que transformam o π0.5 no Ash, da análise ao ajuste fino._

O processo tem quatro etapas. Na análise, uma análise de redes tensoriais do modelo original mostra quais partes da rede carregam o comportamento do robô e quanto cada parte pode ser reduzida. Na compressão, o modelo é comprimido com a CompactifAI, combinando técnicas escolhidas para cada componente.

Na cura, o modelo comprimido é treinado de novo, tendo o modelo completo como professor, até reproduzir o comportamento dele. Na última etapa, o ajuste fino, o modelo compacto recebe dados escolhidos para as fraquezas que o original mostra. Segundo a empresa, é isso que faz o Ash ser mais do que uma cópia menor: como um modelo compacto é barato de treinar, dá para treiná-lo de novo com foco nos erros do original.

O processo foi feito duas vezes, partindo de duas versões do π0.5 publicadas pela Physical Intelligence. Uma é a versão DROID, generalista, treinada com dados de robôs reais de vários laboratórios, cenas e objetos. A outra é a versão LIBERO, especialista, ajustada em 40 tarefas em uma mesa simulada. O Ash-Droid herda o papel generalista e o Ash-Libero, o especialista.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Ash-Droid: o generalista

O Ash-Droid foi testado no MolmoSpaces, um benchmark público do Allen Institute for AI. Nele, um braço de robô fica em casas simuladas, com objetos e visões de câmera para os quais o modelo não foi construído, e precisa pegar, colocar, abrir e fechar. O placar do benchmark separa os modelos que treinaram com dados do MolmoSpaces dos que não treinaram. O Ash-Droid nunca viu esses dados, então compete no segundo grupo, ao lado do π0.5 original.

Nesse teste, a média das 9 tarefas ficou em 30,8% para o Ash-Droid, com 1,51 bilhão de parâmetros, e em 20,5% para o π0.5 DROID original, com 3,62 bilhões. A diferença de 10 pontos tem intervalo de confiança de 95% entre +9,1 e +11,4 pontos. O Ash-Droid também ficou à frente em todas as nove tarefas. Segundo a empresa, a maior parte do ganho vem dos dados de treinamento, e não só da compressão.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Ash-Libero: o especialista e a mudança de cena

O Ash-Libero é o modelo especialista, ajustado para uma mesa simulada. Ele foi testado no LIBERO-PRO, que parte das tarefas padrão do LIBERO e muda uma coisa por vez: os objetos, onde eles estão, a instrução, o que é pedido ou o ambiente. A ideia do teste é mostrar o quanto um modelo decorou as cenas de treino. Segundo a empresa, a maioria dos modelos, incluindo o π0.5, perde muito quando os objetos são apenas trocados de lugar.

No LIBERO-PRO, a média de 20 suítes ficou em 58,1% para o Ash-Libero, com 1,46 bilhão de parâmetros, e em 53,7% para o original, com 3,62 bilhões. A diferença de 4,4 pontos tem intervalo de confiança de 95% entre +3,4 e +5,4 pontos, então está acima do ruído da avaliação. O ganho, porém, é modesto. Quando os objetos mudam de lugar, o acerto sobe de 26,9% para 39,0%. Em três tipos de mudança, os dois modelos ficam no mesmo nível.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Os números

![Parâmetros do π0.5 original e das duas versões Ash, em bilhões.](figuras/07-os-numeros.png)

_Parâmetros do π0.5 original e das duas versões Ash, em bilhões._

Os números abaixo medem coisas diferentes. Tamanho é a quantidade de parâmetros do modelo. Sucesso é a fração de tentativas em que o robô completa a tarefa. Latência é o tempo de uma decisão, em milissegundos, medido com TensorRT. Memória de pico é o maior uso de memória da GPU durante a execução. Nenhum desses números diz sozinho se o robô vai funcionar bem na sua aplicação.

- Parâmetros: o π0.5 original tem 3,62 bilhões; o Ash-Droid tem 1,51 bilhão (58,3% a menos) e o Ash-Libero, 1,46 bilhão (59,7% a menos). É o tamanho do modelo, não o tamanho do arquivo final de uso.
- Arquivo de pesos: 7,47 GB no original, 3,02 GB no Ash-Droid e 2,92 GB no Ash-Libero. É o espaço que o modelo ocupa em disco.
- MolmoSpaces (média de 9 tarefas): 20,5% no original e 30,8% no Ash-Droid. Mede a capacidade de pegar, colocar, abrir e fechar em casas simuladas.
- LIBERO-PRO (média de 20 suítes): 53,7% no original e 58,1% no Ash-Libero. Mede a robustez quando a cena muda.
- Latência na GPU H200, com TensorRT: 30,2 ms e 26,1 ms no original (DROID e LIBERO); 17,1 ms no Ash-Droid e 15,6 ms no Ash-Libero. É o tempo de uma decisão em um data center.
- Latência na GPU RTX 5080, com TensorRT: 53,6 ms e 50,7 ms no original; 25,7 ms no Ash-Droid e 24,2 ms no Ash-Libero. É o tempo de uma decisão em uma placa de mesa.
- Latência na Jetson Orin Nano Super, 8 GB, com TensorRT: o original não coube em precisão total; o Ash-Droid levou 230 ms e o Ash-Libero, 221 ms. Esse é o número que interessa para um robô com computador embarcado.
- Memória de pico na H200: 7,3 GB no original, 3,6 GB no Ash-Droid e 3,7 GB no Ash-Libero. Na RTX 5080: 7,0 GB no original, 3,3 GB no Ash-Droid e 3,4 GB no Ash-Libero. Metade da memória muda o que cabe no mesmo hardware.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Teste na placa de 8 GB

A Jetson Orin Nano Super tem 8 GB de memória e é um computador pequeno, do tipo que vai dentro de um robô. Nela, o π0.5 original não coube, em precisão total, com o PyTorch e o TensorRT padrão, nem no JetPack 6.2.1. A memória estourou nos dois casos. As versões Ash rodam na mesma placa, em cerca de 2,9 GB de memória.

Com a placa inteira em uso, o consumo ficou em torno de 21 W. Como cada decisão leva cerca de 230 ms, isso dá cerca de 5 joules por decisão. Na prática, a placa entrega cerca de quatro decisões por segundo, com TensorRT e sem quantização. Essa é a taxa que um robô tem para reagir ao que a câmera vê.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## O que muda para você

Se você trabalha com IA em robôs, a pergunta deixa de ser só quão bom é o modelo e passa a ser o que sobra de memória e de tempo depois que ele roda na placa do robô. Um modelo que é ótimo na GPU do escritório pode não caber na placa que vai no robô.

Exemplo: imagine um robô que pega caixas em uma linha de montagem. Cada decisão leva cerca de 230 ms na placa de 8 GB. Enquanto o modelo pensa, o robô depende da última decisão que recebeu. Se essa decisão depende de uma nuvem, a queda do link deixa o braço sem instrução no meio do gesto. Com o modelo na própria placa, essa dependência some, mas o tempo de cada decisão continua valendo para o que o robô consegue fazer.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## O que fazer hoje

1. identifique a placa que vai no seu robô e a memória disponível. Resultado esperado: você sabe quantos GB sobram depois do software de controle, da percepção e do gerenciamento de energia.
2. compare o tamanho do modelo com a memória que sobra. Resultado esperado: você sabe se o modelo cabe antes mesmo de testar. Lembre que o original não coube na Jetson de 8 GB em precisão total.
3. meça a latência de uma decisão na placa real, não na GPU do escritório. Resultado esperado: você tem o tempo por decisão na sua placa, que é o número que define a taxa de reação do robô.
4. meça também o pico de memória durante a execução. Resultado esperado: você sabe se há folga para o resto do sistema rodar junto.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## O que conferir

Os resultados de sucesso vêm de benchmarks públicos em simulação. Segundo a própria empresa, uma comparação controlada de taxas de sucesso em um robô físico é o próximo passo. Não trate o ganho de 10 pontos no MolmoSpaces como garantia de desempenho em uma fábrica ou em uma casa real.

O ganho do Ash-Libero no LIBERO-PRO é modesto: 4,4 pontos. Em três dos cinco tipos de mudança, os dois modelos ficam no mesmo nível. O ganho aparece principalmente quando os objetos são movidos, de 26,9% para 39,0%.

Os números de velocidade e memória do Ash valem sem quantização, na configuração descrita. A exceção é o Raspberry Pi, que usa INT8 com SmoothQuant nos dois modelos. Compare sempre com a mesma configuração dos dois lados.

Parte dos pontos finais de treinamento foi escolhida com base nas próprias avaliações de benchmark, e não em um conjunto separado de testes. Isso pede cautela ao ler a comparação.

Licença: os modelos são gratuitos para qualquer uso, inclusive comercial, para organizações com receita anual abaixo de USD 20 milhões. Acima disso, são gratuitos para uso não comercial, e há licença comercial. Leia o arquivo LICENSE de cada repositório antes de usar em produto.

Os números do original dependem da versão do software usada. Na Jetson, a falha de memória foi medida com o JetPack 6.2.1 e o TensorRT 10.3.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Glossário

- VLA: modelo de visão e ação. Recebe imagens da câmera e uma instrução escrita e devolve movimentos para o robô.
- Decisão: uma execução do modelo, que produz uma sequência curta de movimentos.
- Parâmetros: os valores internos que o modelo aprendeu no treinamento. Mais parâmetros costumam significar mais memória e mais tempo de cálculo.
- Latência: o tempo que leva uma decisão, do envio da entrada até a resposta.
- Memória de pico: o maior uso de memória durante a execução do modelo.
- Compressão: redução do tamanho do modelo mantendo o comportamento o mais próximo possível do original.
- Borda (edge): computação feita no próprio equipamento, perto de onde os dados são gerados, sem depender da nuvem.
- TensorRT: biblioteca da NVIDIA que otimiza a execução de modelos em GPUs e placas NVIDIA.
- Taxa de sucesso: a fração de tentativas em que o robô completa a tarefa.
- Benchmark: teste padronizado usado para comparar modelos sob as mesmas condições.

## Para onde ir depois

- Próximo passo: rode a medição de latência e de memória de pico na placa do seu robô, com o mesmo tipo de teste descrito nesta apostila.
- Depois: compare dois modelos pela mesma métrica na mesma placa, sempre com o mesmo tamanho de entrada e a mesma precisão.
- Por fim: leia a licença do modelo que pretende usar e confirme se ela cobre o seu caso de uso.

Fonte: <https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model>

## Além do vídeo

- Raspberry Pi 5, 8 GB, com INT8 e SmoothQuant nos dois modelos: 16,9 s no original e 7,1 s no Ash-Droid (2,4 vezes mais rápido); memória de 5,3 GB no original e 3,8 GB no Ash-Droid.
- Relato da equipe do PyTorch sobre o π0.5 na Jetson, com pipeline próprio (JetPack 7.2.1, TensorRT 11 e ExecuTorch): cerca de 450 ms e 5,4 GB para um bloco de 50 ações. Os softwares e as configurações são diferentes, então os números não são diretamente comparáveis.
- Detalhamento do RoboLab por nível de dificuldade: 43,6% contra 33,6% nas tarefas simples, 43,1% contra 30,8% nas moderadas e 32,4% contra 18,9% nas complexas.
- Posição no placar público do RoboLab: o original aparece com 28,0% (intervalo de 25,5% a 30,6%), e o Ash-Droid, com 41,8% (39,0% a 44,7%), ficaria em oitavo lugar entre 21 entradas.
- Comparação com outros VLAs no RoboLab: apenas o BiMind v0.5 (8 bilhões de parâmetros, 49,2%) fica à frente do Ash-Droid. O Ash-Droid supera o HiDream-O1-Embodied (6 bilhões, 39,9%) e o BiMind v0.1 (7 bilhões, 33,3%), com cerca de um quarto do tamanho.
- Comparação com modelos de política baseados em modelo de mundo: Cosmos3-Nano-Policy (16 bilhões, 36,8%) e DreamZero (14 bilhões, 25,7%) ficam atrás do Ash-Droid no RoboLab.
- PolaRiS: o π0.5 DROID treinado com dados simulados PolaRiS, usado como professor do Ash-Droid, marca 29,9% no MolmoSpaces nas medições da empresa. O Ash-Droid chega a esse nível com 42% do tamanho.
- No MolmoSpaces, o Ash-Droid fica à frente de todos os modelos com até 4 bilhões de parâmetros que não treinaram com dados do benchmark, e também à frente de três modelos de cerca de 5 bilhões.
- Mudanças específicas do LIBERO-PRO: quando o ambiente muda, o acerto sobe de 56,5% para 66,9%. Compressão e cura sozinhas igualaram o original (53,9% contra 53,7%) antes do ajuste fino.
- Reprodução independente dentro da Multiverse, com outra configuração de avaliação: 58,3% contra 54,0% no LIBERO-PRO.
- Latência por decisão no H200 em PyTorch eager (sem torch.compile): 114,9 ms no Ash-Droid contra 188,3 ms no original, e 113,4 ms no Ash-Libero contra 181,7 ms. Na RTX 5080: 77,4 ms e 74,8 ms no Ash, contra 128,5 ms e 128,9 ms no original.
- Medição de consumo e energia da Jetson, com 330 s de execução contínua a 21,3 a 21,8 W no modo MAXN_SUPER, e o detalhamento da configuração de software em cada máquina (drivers, CUDA, PyTorch e TensorRT).
