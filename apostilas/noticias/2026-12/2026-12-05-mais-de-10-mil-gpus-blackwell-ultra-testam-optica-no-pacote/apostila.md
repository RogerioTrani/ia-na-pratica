# Mais de 10 mil GPUs Blackwell Ultra testam óptica no pacote

_2026-12-05 · noticia_

Esta apostila explica o anúncio da NVIDIA sobre a rede de um data center de IA e a óptica dentro do pacote do chip, a co-packaged optics. Você vai entender por que a energia gasta com cabos ópticos pesa na conta, como funcionam as cinco redes que a NVIDIA descreve e o que o teste feito pela Lambda mostrou. Depois da leitura, você saberá separar o que é dado medido do que é promessa, ler os números com o recorte certo e montar uma comparação própria entre duas tecnologias de rede.

## O fato

Na sessão GTC Washington, D.C., Gilad Shainer, vice-presidente sênior de redes da NVIDIA, apresentou a visão de que a rede transforma racks de servidores em um único computador. Segundo ele, a rede é o tecido que liga servidores, CPUs, GPUs, DPUs, NICs e switches e faz deles uma supercomputação.

O ponto central do anúncio é a co-packaged optics. Nela, o motor óptico fica no mesmo pacote que o chip de switch, em vez de ficar separado. A NVIDIA diz que essa aproximação reduz o consumo de energia da parte óptica da rede.

O caso real veio da Lambda. Mais de 10.000 GPUs NVIDIA Blackwell Ultra foram divididas entre óptica plugável e co-empacotada, o que permitiu comparar as duas lado a lado. Fiachra Groarke, vice-presidente de redes de nuvem e IA da Lambda, classificou os resultados como 'really nice results'.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Por que isso importa

Um data center de IA não é só um grupo de servidores. Para treinar e rodar modelos, milhares de GPUs precisam trocar dados o tempo todo. Essa troca passa pela rede, e a rede é feita de switches e de cabos, muitos deles ópticos. Quanto maior a rede, mais cabos e mais switches existem.

Por isso, a energia da rede entra na conta. Segundo a NVIDIA, redes ópticas usam hoje quase 10% da energia de computação. Esse número não diz que os chips gastam 10% da energia. Ele diz que a óptica da rede já responde por essa fatia do consumo, e que a fatia tende a crescer com a expansão da rede.

Quando a energia gasta com a rede cai, sobra energia para as GPUs. Esse é o raciocínio que liga a eficiência da óptica ao retorno financeiro: a energia economizada pode alimentar mais GPUs.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## As cinco redes de um fator de IA

![As cinco redes do fator de IA, das camadas de escala à entrada do sistema.](figuras/03-as-cinco-redes-de-um-fator-de-ia.png)

_As cinco redes do fator de IA, das camadas de escala à entrada do sistema._

A NVIDIA organiza a infraestrutura de um super intelligence factory em cinco redes. Cada uma tem um papel específico, mas todas foram desenhadas juntas. Elas aparecem nas próximas seções, uma por uma, para você ver onde cada tecnologia entra.

Pense nelas como camadas de escala. A primeira liga GPUs dentro de uma mesma unidade. A segunda liga muitas dessas unidades em um cluster. A terceira liga data centers distantes. A quarta cuida do armazenamento de dados de inferência. A quinta cuida do tráfego de entrada e da segurança.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Scale-up: GPUs como uma unidade

![A rede scale-up liga 72 GPUs hoje, segundo a NVIDIA, tratadas como um único bloco.](figuras/04-scale-up-gpus-como-uma-unidade.png)

_A rede scale-up liga 72 GPUs hoje, segundo a NVIDIA, tratadas como um único bloco._

A rede scale-up liga as GPUs em uma única unidade de computação. Ela usa a tecnologia NVIDIA NVLink. Hoje, segundo a NVIDIA, essa rede conecta 72 GPUs, com planos de crescer para mais de 1.000.

Na prática, essa é a camada mais próxima do chip. Quem olha para ela está olhando para o que o sistema trata como um único bloco de computação. Quando a NVIDIA fala em crescer o número de GPUs nessa camada, fala em aumentar esse bloco.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Scale-out: do bloco ao cluster

A rede scale-out conecta muitas dessas unidades em um cluster de centenas de milhares de GPUs. Ela usa a NVIDIA Spectrum-X Ethernet e a tecnologia InfiniBand.

A diferença para a scale-up está na escala. Enquanto a scale-up junta GPUs em um bloco, a scale-out junta blocos inteiros. É aqui que o número de switches e cabos cresce mais, e é por isso que a óptica entra como ponto de atenção.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Scale-across: data centers distantes trabalhando juntos

A rede scale-across usa a NVIDIA Spectrum-XGS para ligar data centers distantes entre si, de modo que eles possam rodar uma única carga de trabalho.

Imagine dois prédios com capacidade de computação em cidades diferentes. Sem essa camada, cada prédio roda sua parte isolada. Com ela, os dois passam a tratar o trabalho como um só. O anúncio não informa distâncias nem limites dessa ligação, então não dá para tirar conclusões além disso.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Context scale: armazenamento para dados de inferência

A rede context scale oferece uma nova camada de armazenamento para dados de inferência. Ela é construída sobre as DPUs NVIDIA BlueField.

Inferência é o momento em que o modelo já treinado responde a pedidos. Os dados gerados nesse momento precisam ser guardados e acessados rapidamente. Esta camada existe para atender essa necessidade específica.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Scale-in: o que entra e sai do sistema

A rede scale-in substitui a rede tradicional de entrada, conhecida como front-end, e cuida do tráfego seguro entre agentes, modelos e armazenamento.

Para quem já conhece redes de servidores, esse é o ponto de contato com o mundo de fora e entre as partes internas do sistema. A NVIDIA coloca essa camada como parte do mesmo desenho das outras quatro.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Topologia multi-plane

Além das cinco redes, a NVIDIA está avançando na topologia da rede, isto é, no desenho de como os elementos se ligam. A abordagem citada é a multi-plane, que melhora a escala e reduz o número de switches.

Menos switches significa menos equipamento para comprar, ligar e manter. O anúncio não traz detalhes de implementação dessa topologia, então o que você pode afirmar é o efeito declarado: mais escala com menos switches.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Co-packaged optics: a óptica junto do chip

![Na co-packaged optics, o motor óptico fica no mesmo pacote que o chip de switch.](figuras/10-co-packaged-optics-a-optica-junto-do-chi.png)

_Na co-packaged optics, o motor óptico fica no mesmo pacote que o chip de switch._

Na óptica tradicional, o módulo óptico é uma peça separada do switch, e ele é plugado nele. Na co-packaged optics, o motor óptico fica no mesmo pacote que o chip de switch. Os dois passam a dividir o mesmo encapsulamento.

A proximidade é a ideia central. Ao encurtar o caminho entre o chip e o motor óptico, a NVIDIA afirma que o consumo da óptica cai. A própria NVIDIA liga essa economia a mais espaço de energia para GPUs.

Para o leitor, a mudança é de arquitetura, não só de peça. Trocar um módulo plugável por um co-empacotado altera como o switch é montado e como ele esquenta, e é isso que o teste da Lambda colocou à prova.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## O teste da Lambda

A Lambda tem mais de 10.000 GPUs NVIDIA Blackwell Ultra divididas entre óptica plugável e óptica co-empacotada. Como os dois tipos rodam no mesmo ambiente, a comparação é direta: a mesma carga, o mesmo período e a mesma infraestrutura, com uma diferença de óptica.

Os resultados citados foram de latência, temperatura, vazão e taxa de erro. A latência caiu 10% quando o teste foi ampliado para um pod completo de 16 racks. Os módulos co-empacotados ficaram 15 graus Celsius mais frios que os plugáveis. Vazão e taxa de erro se mantiveram estáveis.

Groarke destaca o ganho de confiabilidade: menos interrupções e reparos mais rápidos. Ele disse que a Lambda vai 'dobrar a aposta' na tecnologia, com a justificativa de que ela ajuda a escalar em torno de energia e confiabilidade, duas restrições que aparecem sempre.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Os números

Cada número abaixo tem um dono e um recorte. Leia sempre com a frase ao lado, porque um número fora do seu contexto vira outra afirmação.

- 72 GPUs: quantidade que a rede scale-up conecta hoje, segundo a NVIDIA. É o tamanho atual do bloco, não o limite da tecnologia.
- Mais de 1.000 GPUs: meta de crescimento da rede scale-up, declarada pela NVIDIA. É plano, não resultado.
- Hundreds of thousands (centenas de milhares) de GPUs: escala do cluster da rede scale-out, segundo a NVIDIA.
- Quase 10% da energia de computação: fatia que redes ópticas usam hoje, segundo a NVIDIA. Mede a parte óptica da rede, não o consumo total do data center.
- Mais de 10.000 GPUs Blackwell Ultra: tamanho do ambiente da Lambda em que os dois tipos de óptica foram comparados.
- 16 racks: tamanho do pod completo usado no teste da latência. A queda de 10% vale para esse pod, não para qualquer rede.
- Latência caiu 10%: resultado do teste da Lambda, ao ampliar para o pod de 16 racks. Não é um ganho garantido em outras redes.
- 15 °C mais frios: diferença de temperatura dos módulos co-empacotados em relação aos plugáveis, no teste da Lambda.
- Cerca de US$ 100.000 por switch em três anos: estimativa da NVIDIA para cada switch convertido para co-packaged optics. É uma projeção de retorno, baseada em GPUs adicionais que a energia economizada pode rodar.
- Março: mês em que a NVIDIA diz que vai demonstrar um novo módulo óptico na conferência Optical Fiber Communication.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## O que muda para você

Se você trabalha com infraestrutura de IA, o ponto principal é tratar a rede como parte da conta de energia, e não só como cabo que liga os chips. A economia de energia da óptica pode virar capacidade para mais GPUs, e isso muda a decisão de compra.

Exemplo: imagine uma equipe que avalia um cluster com dezenas de switches. Ela olha a conta de energia da óptica, pergunta quanta energia seria poupada e quantas GPUs essa energia poderia rodar. Só depois compara latência e temperatura de cada opção, como fez o teste da Lambda.

Se você não opera um data center, o ganho para você é entender por que serviços de IA dependem de redes cada vez maiores e por que a eficiência energética da rede aparece nos anúncios.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## O que fazer hoje

1. Separe a energia da rede da energia dos chips. Resultado esperado: você tem duas contas distintas, e a parte óptica aparece sozinha.
2. Identifique em qual das cinco redes sua decisão está. Resultado esperado: você sabe se está olhando a ligação dentro de uma unidade, entre unidades, entre data centers, o armazenamento de inferência ou a entrada do sistema.
3. Compare as opções no mesmo ambiente, como fez a Lambda com plugável e co-empacotada. Resultado esperado: a diferença medida vem da óptica, não de outra mudança no sistema.
4. Confira quatro métricas do teste: latência, temperatura, vazão e taxa de erro. Resultado esperado: você vê se a menor latência veio junto com vazão e erro estáveis.
5. Calcule quantas GPUs a energia economizada poderia rodar. Resultado esperado: você transforma a economia de energia em capacidade, que é a lógica usada pela NVIDIA.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## O que conferir

Antes de confiar no anúncio, separe o que é medição do que é projeção. A latência de 10%, a queda de 15 °C e a vazão estável vêm do teste da Lambda. O valor de US$ 100.000 por switch é uma estimativa da NVIDIA para três anos.

O ganho de confiabilidade é um relato de Groarke, com menos interrupções e reparos mais rápidos. O anúncio não traz números de falhas nem de tempo de reparo, então não dá para medir o tamanho desse ganho a partir do que foi dito.

A tecnologia ainda está em fase de prova em larga escala. A Lambda é citada como uma das primeiras fábricas com co-packaged optics nessa escala, o que não significa que a tecnologia já esteja em uso generalizado.

Por fim, a NVIDIA disse que talvez tenha uma sexta rede no futuro, mas ainda não decidiu. Não trate as cinco redes como lista definitiva.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Glossário

- Co-packaged optics: óptica em que o motor óptico fica no mesmo pacote que o chip de switch.
- Switch: equipamento que encaminha dados entre partes de uma rede.
- GPU: processador gráfico usado para treinar e rodar modelos de IA.
- NIC: placa de rede que liga um servidor à rede.
- DPU: processador dedicado a tarefas de rede e armazenamento, usado para tirar esse trabalho da CPU e da GPU.
- Latência: tempo que um dado leva para ir de um ponto a outro da rede.
- Vazão: quantidade de dados transferida por unidade de tempo.
- Taxa de erro: proporção de dados transmitidos com falha.
- Pod: conjunto de racks tratado como uma unidade dentro do data center.
- Inferência: uso de um modelo já treinado para responder a pedidos.
- Topologia: desenho de como os equipamentos de uma rede estão ligados entre si.
- InfiniBand: tecnologia de rede de alta velocidade usada em computação de alto desempenho.

## Para onde ir depois

- Leia a matéria original da NVIDIA sobre a sessão no GTC Washington, D.C., para ver o contexto completo de cada rede.
- Acompanhe a demonstração do novo módulo óptico que a NVIDIA disse que vai mostrar em março, na conferência Optical Fiber Communication.
- Pratique a comparação de duas tecnologias no mesmo ambiente, mantendo cada métrica com o seu recorte: pod, número de GPUs e tipo de óptica.

Fonte: <https://blogs.nvidia.com/blog/gtc-washington-dc-gilad-shainer/>

## Além do vídeo

- A frase de Shainer sobre ver 'uma única unidade de computação' e 'one computer' na sessão.
- A possível sexta rede, mencionada por Shainer como ainda não decidida.
- O detalhe de que o anúncio associa a multi-plane à redução do número de switches, sem detalhes de implementação.
- A declaração de Groarke de que melhorias de um ou 10% já valem a pena para clientes.
- A descrição de Shainer da visita à fábrica da Lambda e da escolha do data center como o mais bonito que ele já visitou.
- A ligação entre os ganhos de eficiência e a receita, que o anúncio apresenta com o caso de cerca de US$ 100.000 por switch.
- A menção de que a NVIDIA vai demonstrar um novo módulo óptico na conferência Optical Fiber Communication, em março.
