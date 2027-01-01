# No exemplo da AWS, US$ 23 mil a menos na conta de disco

_2027-01-01 · noticia_

A AWS apresentou os tipos gp3a e io2a do Amazon EBS, chamados Adaptive Volumes, que cobram pelo dado armazenado e não pelo tamanho provisionado. Esta apostila mostra por que essa cobrança muda a fatura de quem migra discos para a nuvem. Você vai entender a performance cobrada à parte no gp3a, as faixas de preço do storage e o papel do TRIM. Depois da leitura, saberá calcular se um volume compensa em gp3a ou io2a, como a avaliação do AWS Transform escolhe o tipo de cada volume e o que conferir antes de migrar.

## O fato

A AWS apresentou os Amazon EBS Adaptive Volumes, formados pelos tipos gp3a e io2a. Eles pertencem às famílias General Purpose SSD e Provisioned IOPS SSD do EBS, o serviço de volumes de bloco da AWS.

Segundo o artigo oficial, os dois tipos entregam a mesma performance e durabilidade de gp3 e io2. A diferença principal está na cobrança: gp3 e io2 cobram pelo tamanho provisionado, enquanto gp3a e io2a cobram pelos dados armazenados. O artigo também descreve o AWS Transform, que recomenda o tipo de volume EBS de cada carga durante a avaliação de migração e depois migra a carga para esse tipo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Por que isso importa

Em um data center local, a equipe dimensiona cada volume para a capacidade que a carga vai precisar ao longo da vida dela, e paga o array de antemão. Boa parte dessa capacidade fica vazia, esperando o crescimento. No array local, o espaço vazio não gera custo extra, porque o equipamento já está pago.

Na AWS, a maioria dos tipos do EBS, incluindo gp3 e io2, cobra pela capacidade contratada. Um volume de 1.000 GiB com 300 GiB de dados paga os 1.000 GiB todo mês. Quando isso se repete em centenas ou milhares de volumes, a diferença vira um custo grande e evitável.

Por isso a migração costuma levar cada volume no tamanho que ele tinha no local. Com gp3a e io2a, esse tamanho pode ser mantido, e a fatura passa a acompanhar o conteúdo gravado no disco.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Como a cobrança muda

![Volume de 2.000 GiB com 800 GiB de dados: cerca de $160 por mês no gp3 e $78 no gp3a.](figuras/03-como-a-cobranca-muda.png)

_Volume de 2.000 GiB com 800 GiB de dados: cerca de $160 por mês no gp3 e $78 no gp3a._

Em gp3a e io2a, a cobrança recai sobre o dado guardado. Um volume de 1.000 GiB com 300 GiB de dados é cobrado por 300 GiB, mas continua com os 1.000 GiB de espaço disponível. Quando o dado cresce ou diminui, a conta acompanha essa variação.

O artigo usa um volume de 2.000 GiB com 800 GiB de dados. No gp3, o volume custa cerca de $160 por mês. No gp3a, custa cerca de $78 por mês: cerca de $58 de storage em faixas sobre os 800 GiB usados, mais cerca de $20 de performance. O espaço reservado para crescer fica fora da conta, e por isso o valor cai.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Performance cobrada à parte

Performance, neste caso, aparece em duas medidas. IOPS é a quantidade de operações de leitura e escrita por segundo. MBps é a vazão de dados, medida em megabytes por segundo. Ambas entram no preço do volume, mas de formas diferentes em gp3 e em gp3a.

O gp3 inclui no preço do storage um piso de 3.000 IOPS e 125 MBps. O gp3a não inclui esse piso: a performance é cobrada à parte, a partir de 1.000 IOPS e 125 MBps. Esse mínimo custa cerca de $10 por mês, calculado como 1.000 IOPS a $0,005 por IOPS mais 125 MBps a $0,04 por MBps.

Para ter os mesmos 3.000 IOPS e 125 MBps do gp3, o gp3a custa cerca de $20 por mês. Por isso a diferença de custo de performance entre os dois tipos é de no máximo cerca de $20 por volume por mês. Acima de 3.000 IOPS e 125 MBps, gp3 e gp3a cobram a mesma taxa por IOPS e por MBps, então a performance extra custa igual nos dois.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Camadas de preço do storage

O storage do gp3a tem duas faixas por volume. Os primeiros 500 GiB de capacidade usada custam $0,08 por GiB-mês, a mesma taxa do gp3. A capacidade acima de 500 GiB cai para $0,06 por GiB-mês. Quanto mais dado houver acima de 500 GiB, maior a vantagem do gp3a sobre o gp3.

O io2a segue a mesma estrutura. Os primeiros 500 GiB usados por volume custam $0,125 por GiB-mês, igual ao io2, e o excedente cai para $0,09 por GiB-mês. Esses valores são os da região US East (N. Virginia), usada no exemplo do artigo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Quando escolher gp3a ou gp3

- Gp3a: volume com até 500 GiB de dados que tem mais de cerca de 250 GiB ociosos. Se ele precisa só de 1.000 IOPS, a folga necessária cai para cerca de 125 GiB, porque o piso de performance do gp3a fica menor.
- Gp3a: qualquer volume com mais de cerca de 1,5 TiB de dados, mesmo quando está totalmente usado. A faixa mais barata acima de 500 GiB pesa mais que o custo de performance.
- Gp3a: carga com crescimento incerto. Você provisiona o espaço para o crescimento e só paga por ele quando o dado chega.
- Gp3: volume pequeno e próximo do tamanho certo. Nesse caso, o espaço ocioso não cobre o custo de performance do gp3a, e o gp3 sai mais barato. O ponto de equilíbrio fica em cerca de 250 GiB com o baseline completo do gp3 e cai para cerca de 125 GiB quando a carga precisa só de 1.000 IOPS.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## io2a: a mesma lógica

O preço de IOPS do io2a é igual ao do io2. Por isso não há diferença de custo de performance entre os dois. A escolha entre eles depende só da cobrança de storage.

Exemplo: Um volume de 1.000 GiB com 500 GiB de dados custa $125 por mês de storage no io2. No io2a, o mesmo volume custa $62,50 por mês, porque só os 500 GiB preenchidos entram na conta. Quanto mais espaço ocioso o volume tiver, maior a economia.

Existe um empate. Com alto desempenho e volume totalmente usado até 500 GiB, não há capacidade ociosa nem faixa mais barata. Nesse caso io2a e io2 custam igual, e o artigo mantém o io2. Acima de 500 GiB de dados usados, a faixa menor deixa o io2a mais barato, mesmo com o volume cheio.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## TRIM devolve o espaço à conta

TRIM é o aviso que informa ao disco quais blocos o sistema operacional não usa mais. Em gp3 e io2, o TRIM reduz o tamanho dos snapshots do EBS, mas não muda a cobrança mensal, porque ela segue a capacidade provisionada. Em gp3a e io2a, o TRIM reduz a superfície cobrada: quando o sistema apaga arquivos e envia o TRIM, o uso cai e a cobrança cai junto.

Cada sistema faz isso à sua maneira. No Linux, a maioria das distribuições envia o TRIM de forma periódica pelo comando fstrim, ou pela opção discard de montagem. No Windows Server 2012 em diante, o otimizador de armazenamento nativo cuida disso. Em gp3a e io2a, o TRIM já vem ligado por padrão.

Há um limite. O TRIM libera apenas o espaço que a aplicação devolve ao sistema. Um banco de dados que pré-aloca o arquivo não libera espaço quando linhas são apagadas.

```
fstrim
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Como a AWS escolhe o tipo de disco

O AWS Transform Storage Assessment lê três sinais de cada volume. O primeiro é a capacidade, com o provisionado e o usado. O segundo é a performance, com picos e médias de IOPS e de vazão, a latência e o tamanho médio da operação. O terceiro é a atividade, que mostra se o volume tem qualquer IO.

Com esses sinais, a avaliação encaminha cada volume a um tipo. Volume sem atividade medida, chamado zumbi, vai para o sc1, o tipo mais barato, mantido até que se confirme que ele não é mais necessário. Cargas grandes e sequenciais vão para HDD, confirmadas pelo tamanho médio da operação e pela vazão sustentada: st1 para dado morno e sc1 para dado frio. Cargas transacionais padrão vão para gp3, ou para gp3a quando ele custa menos. Cargas de alto IOPS ou vazão, ou com Multi-Attach, vão para io2, ou para io2a quando o volume tem capacidade ociosa ou mais de 500 GiB de dados.

Quando a fonte informa a capacidade de cada disco, o disco de boot e cada disco de dados viram volumes separados, e cada um recebe a própria recomendação. A fonte precisa reportar capacidade e performance para a avaliação funcionar.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Duas saídas para a capacidade ociosa

Para um volume com espaço ocioso, há dois caminhos. O primeiro é o right-sizing: provisionar um volume ajustado ao espaço realmente usado, com margem para crescer. O segundo é manter o tamanho de origem em gp3a ou io2a, que cobram só o dado armazenado.

A avaliação testa o segundo caminho sozinha. Para cada volume roteado a gp3 ou io2, ela precifica o tipo provisionado e o tipo adaptativo sobre o uso real, e recomenda o de menor custo. Essa comparação já vem feita por padrão, sem entrada extra do usuário.

A economia depende da fonte de dados. No exemplo, o NetApp DII reporta a capacidade usada por disco, então cada volume gp3a é precificado pelo que contém de fato.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Duas visões: custo e performance

A mesma base de inventário sai em duas visões. A Cost Optimized escolhe o tipo de EBS de menor custo que atende a capacidade e a performance de cada volume.

A Performance Optimized usa a mesma lógica e ainda coloca em io2 ou io2a os volumes com latência média sub-milissegundo. Esse é o caso de banco de dados e de aplicação sensível ao tempo de resposta.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Da avaliação à migração

Depois da recomendação, o AWS Transform MGN migra cada servidor direto para o tipo de EBS indicado, incluindo gp3a e io2a. Nesse lançamento, ele roda o TRIM em segundo plano depois do test ou do cutover, de modo que a cobrança reflete o espaço realmente usado desde o início.

O Storage Assessment não exige licença de software nem compromisso de migração. Você pode rodá-lo por conta própria no AWS Transform, ou pedir que um AWS Migration Solutions Architect lidere o trabalho e entregue o business case.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Os números do exemplo

- Parque: 992 volumes de bloco em US East (N. Virginia), na visão Cost Optimized, vindos de um export do NetApp DII. A escolha de tipo e de tamanho é igual nas duas corridas, e só muda o passo final de precificação.
- Espaço: 401.682 GiB usados dentro de 834.889 GiB provisionados, ou 48% do espaço com dados. O restante é capacidade ociosa, que no gp3 seria cobrada.
- Corrida sem gp3a: 803 volumes em gp3 por $47.638, 162 em sc1 por $3.239 e 27 em st1 por $1.733. Total de $52.610 por mês.
- Corrida com gp3a: 416 volumes seguem em gp3 por $6.326 e 387 vão para gp3a por $18.324. Sc1 e st1 mantêm os mesmos valores. Total de $29.622 por mês.
- Economia: $22.988 por mês. Na fatura inteira, a queda é de 44%. A parte de SSD cai de $47.638 para $24.650, uma redução de 48%.
- Divisão: Dos 803 volumes gp3 avaliados, 387 migraram para gp3a e 416 ficaram no gp3, porque a economia de storage não cobriu o custo de performance. Nos discos de boot, 298 de 627 mudaram. Nos discos de dados, 89 de 176 mudaram.
- Limite do exemplo: O parque não tinha volume que exigisse io2, então o caso é apenas de gp3 para gp3a. Os dados são anonimizados e mostrados como ilustração.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## O que muda para você

![Volume de 1.000 GiB com 300 GiB de dados: a cobrança passa de 1.000 GiB para 300 GiB.](figuras/14-o-que-muda-para-voce.png)

_Volume de 1.000 GiB com 300 GiB de dados: a cobrança passa de 1.000 GiB para 300 GiB._

O disco grande deixa de ser caro só por ser grande. Ele pode ficar pronto para crescer e cobra pelo que chegou a ele.

Exemplo: Um volume de 1.000 GiB com 300 GiB de dados. Em gp3 ou io2, ele é cobrado pelos 1.000 GiB. Em gp3a ou io2a, é cobrado pelos 300 GiB, e o espaço que sobra fica disponível sem custo até o dado chegar.

Antes de trocar qualquer volume, some o espaço provisionado e o dado real de cada um. Essa coluna define a decisão.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## O que fazer hoje

![Três passos para começar: definir o escopo, reunir os dados e rodar a avaliação.](figuras/15-o-que-fazer-hoje.png)

_Três passos para começar: definir o escopo, reunir os dados e rodar a avaliação._

1. Defina o escopo: Comece pelos sistemas perto de troca de hardware ou de fim de suporte. Resultado esperado: uma lista de sistemas que serão avaliados primeiro.
2. Reúna os dados: Use a ferramenta de descoberta do AWS Transform ou um export do NetApp DII, do RVTools, do Migration Evaluator ou do Cloudamize, desde que a fonte reporte capacidade e performance. Resultado esperado: um inventário com capacidade e performance por volume. Com dados já prontos, a avaliação sai em dias. Para um retrato mais completo, a coleta leva um período.
3. Rode a avaliação: Revise a recomendação de cada volume, incluindo os casos em que gp3a ou io2a saem mais baratos que gp3 ou io2, e compare as visões Cost Optimized e Performance Optimized. Resultado esperado: um tipo de EBS e um custo mensal para cada volume.
4. Migre: Use o AWS Transform MGN para levar cada servidor direto ao tipo recomendado. Resultado esperado: o servidor sobe no tipo de EBS indicado, com o TRIM rodando em segundo plano depois do test ou do cutover.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## O que conferir

- Performance do gp3a é cobrada à parte, com piso de 1.000 IOPS e 125 MBps. Em volume pequeno ou próximo do tamanho certo, o gp3 pode sair mais barato.
- O TRIM só libera o espaço que a aplicação devolve. Bancos que pré-alocam arquivos não liberam espaço quando linhas são apagadas.
- Volume zumbi, sem IO medido, vai para o sc1, que cobra no mínimo 125 GiB. Esses volumes pedem revisão para exclusão depois da migração.
- A economia depende de a fonte reportar a capacidade usada por disco. Sem esse dado, a precificação pelo uso real não acontece.
- Os preços citados são os da região US East (N. Virginia), usada no exemplo.
- O artigo informa $275.854 por ano. Para estimar a sua conta, use o valor mensal do seu parque.
- Io2a e io2 custam igual até 500 GiB usados com volume cheio. O io2a só passa a compensar com mais dado ou com espaço ocioso.

Fonte: <https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/>

## Glossário

- EBS: Amazon Elastic Block Store, o serviço de volumes de bloco da AWS ligados a um servidor.
- Gp3a e io2a (Adaptive Volumes): tipos de EBS que cobram pelo dado armazenado.
- Gp3 e io2: tipos de EBS que cobram pela capacidade provisionada.
- IOPS: Quantidade de operações de leitura e escrita por segundo.
- MBps: Vazão de dados, em megabytes por segundo.
- GiB: Unidade de capacidade de armazenamento.
- GiB-mês: Um GiB guardado durante um mês, unidade de cobrança do storage.
- TRIM: Aviso ao disco sobre os blocos que o sistema não usa mais.
- Right-sizing: Ajustar o volume ao espaço realmente usado, com margem para crescer.
- Volume zumbi: Volume sem atividade de IO medida.
- Sc1 e st1: tipos de HDD. O sc1 serve a dado frio e o st1 a dado morno.
- Storage Assessment: Avaliação do AWS Transform que recomenda o tipo de EBS e o custo mensal de cada volume.
- Cutover: Troca definitiva da carga do ambiente de origem para o novo ambiente.

## Para onde ir depois

- Abra o inventário de volumes e escreva, para cada um, o tamanho provisionado ao lado do dado realmente usado.
- Leia o artigo oficial da AWS sobre Amazon EBS Adaptive Volumes e AWS Transform Storage Assessment: https://aws.amazon.com/blogs/machine-learning/reduce-block-storage-costs-with-amazon-ebs-adaptive-volumes-and-aws-transform/
- Acesse a página oficial do AWS Transform: https://aws.amazon.com/transform/
- Consulte as fontes de entrada citadas: NetApp Data Infrastructure Insights, em https://www.netapp.com/data-infrastructure-insights/; RVTools, em https://www.dell.com/en-us/shop/vmware/sl/rvtools; AWS Migration Evaluator, em https://aws.amazon.com/migration-evaluator/; e Cloudamize, em https://cloudamize.com/en/

## Além do vídeo

- Gráficos de roteamento e de mapeamento do parque, com e sem gp3a, com a contagem de volumes por tipo.
- Tabela-resumo de escolha entre gp3, gp3a, io2 e io2a por perfil de volume.
- Detalhe de que volumes de sc1 e st1 não são comparados com os adaptativos, porque gp3a e io2a se aplicam apenas a cargas SSD.
