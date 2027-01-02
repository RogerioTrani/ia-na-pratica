# LastKV corta o cache e rende sessões mais longas na GPU

_2027-01-02 · reportagem_

O LastKV, trabalho de nove pesquisadores da Universidade de Wisconsin-Madison com a Adobe, reduz o KV cache guardando uma única anotação por token nos blocos antigos de contexto: a da última camada, lida por todas as outras. Esta apostila ensina a ler os números do anúncio, 36 GiB viram 3,75 GiB num modelo de 3 bilhões de parâmetros criado só para o teste, separando o que é cache do que é memória total da placa, e o que é medição do paper do que é cálculo publicado pela Tom's Hardware. Você vai ver como o corte funciona bloco por bloco, quanto ele rende em 32 mil, 64 mil, 128 mil e 256 mil tokens, por que a vazão cresce com 16 sessões simultâneas e o que a conversão de um modelo pronto custa em qualidade. Cada número aparece com o recorte dele: em qual modelo, em qual placa, em qual teste, e se foi medido ou estimado. No fim você tem como montar uma medição própria, memória total, qualidade, latência por requisição e vazão com sessões simultâneas, e critérios para decidir onde a economia vale o trabalho de adaptação.

## O contexto: o que come memória numa conversa longa

![Da leitura do texto ao arquivo acumulado: o KV cache, que cresce junto com a conversa](figuras/01-o-contexto-o-que-come-memoria-numa-conve.png)

_Da leitura do texto ao arquivo acumulado: o KV cache, que cresce junto com a conversa_

Um modelo de linguagem lê o texto passando por uma pilha de camadas, e cada camada é um estágio por onde a previsão precisa passar. Para não reler o que já viu, cada camada anota cada token já processado. Token é a unidade em que o texto é cortado e contado, e não coincide com palavra. Um modelo de 32 camadas mantém 32 cadernos de anotação abertos ao mesmo tempo, e esse arquivo acumulado é o KV cache.

O KV cache cresce junto com a conversa, e esse crescimento acontece na memória de alta largura de banda, a HBM empilhada ao lado da GPU. Essa memória é escassa e cara, e por isso boa parte da indústria trabalha para reduzir o volume guardado por token. No SC26, Vikram Sharma Mailthody, da NVIDIA Research, deu uma referência de escala: esse volume cai cerca de 50% a cada ano, e costuma vir de um desenho de atenção mais eficiente.

Uma linha paralela de trabalho tira o cache da placa e manda para outro lugar, como o HorizonKV e o MFlashKV, da MiniMax. Cache menor ou cache fora da placa permite atender sessões mais longas ou mais usuários no mesmo hardware. O LastKV entra como mais uma opção nesse conjunto, com o ganho vindo da estrutura do próprio cache, e não de mover o arquivo para disco.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## O anúncio e o que entrou na conta

O post saiu em 25 de dezembro afirmando que o problema do KV cache estava completamente resolvido, com dez vezes menos memória: 36 GiB viraram 3,75 GiB num contexto de 128 mil tokens, quase dez vezes menos. O trabalho por trás se chama LastKV e é de nove pesquisadores da Universidade de Wisconsin-Madison com a Adobe.

A base dessa medida é um modelo de 3 bilhões de parâmetros criado só para o teste, com pesos aleatórios. Parâmetro é o valor que o modelo aprende no treino, e aqui nenhum deles foi aprendido. O desenho é atenção multi-head, o MHA, o mais antigo e o mais caro em cache, enquanto a maioria dos modelos recentes usa algo mais enxuto.

A conta cobre só o cache: ficam fora os pesos do modelo e o resto da memória da placa. Os resultados valem sob condições específicas, e o resto desta apostila serve exatamente para delimitar essas condições antes de qualquer decisão de infraestrutura.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Como o corte funciona, bloco por bloco

O método divide o texto que chega em blocos, os chunks. De um bloco antigo fica uma anotação só, a da última camada, e todas as camadas passam a ler essa cópia. O bloco mais recente e o anterior continuam tratados do jeito normal, com uma anotação por camada.

O conjunto do bloco anterior é uma mistura aprendida entre as anotações de cada camada e a da última camada. Essa mistura torna a troca gradual na virada de bloco, e não abrupta, o que evita erro no ponto em que o texto muda de faixa.

Encolher esse arquivo costuma acontecer por dois caminhos: descartar anotações ou comprimir cada uma em menos bits. O LastKV não faz nenhum dos dois. Ele continua guardando um conjunto completo de anotações para cada token e remove os conjuntos extras dos blocos antigos, que são as anotações específicas das outras camadas. O arquivo encolhe porque passa a ter uma anotação por token, e não uma por camada por token.

- No esquema padrão, cada token mantém uma anotação em cada camada: um modelo de 32 camadas sustenta 32 cadernos de anotação ao mesmo tempo.
- No bloco mais recente com LastKV, o tratamento é idêntico ao padrão, uma anotação por camada.
- No bloco anterior ao mais recente, o LastKV guarda uma mistura aprendida entre as anotações de cada camada e a da última camada.
- Nos blocos antigos, sobra uma anotação por token, a da última camada, que todas as camadas passam a ler.
- No Qwen4-35B-A3B convertido, a camada que sobrevive é a 28ª.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## O ganho colateral e o custo estrutural

Todas as camadas passam a ler a cópia da última. Assim, as camadas iniciais acessam uma visão já pronta do texto antigo, o que normalmente não acontece. Os autores chamam isso de recorrência e afirmam que ela ajuda a achar informação enterrada num contexto longo. Na prática, é como se o rascunho final do documento voltasse para quem tinha visto só o começo.

Essa melhora na recuperação de texto longo é uma afirmação de quem fez o trabalho. A prova fora do time ainda é fina, e no paper o teste de busca em contexto extenso é feito no modelo de 8 bilhões de parâmetros.

O outro lado é estrutural, e ele reaparece nos números de qualidade. Nenhum token passa a ter menos informação: continua de pé um conjunto completo de anotações por token. Muda o conjunto que fica, que é o da última camada lido por todas as outras, e a anotação própria de cada camada nos blocos antigos desaparece, porque só a visão final sobrevive. Por isso a conversão de um modelo pronto tem preço.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Crescimento: o cache continua em O(T)

![Cache por faixa extra de 128 mil tokens num modelo de 8 bilhões: 0,5 contra 16 GiB](figuras/05-crescimento-o-cache-continua-em-o-t.png)

_Cache por faixa extra de 128 mil tokens num modelo de 8 bilhões: 0,5 contra 16 GiB_

O LastKV não entrega memória constante. O cache continua em O(T), notação que significa um incremento por token novo, enquanto O(1) descreveria volume fixo independentemente do tamanho do texto. O que sai da conta é o multiplicador de camadas, e o crescimento fica bem mais lento.

Pelo cálculo publicado pela Tom's Hardware, cada faixa extra de 128 mil tokens soma cerca de 0,5 GiB ao cache de um modelo de 8 bilhões de parâmetros, contra 16 GiB no esquema padrão. Os dois valores são do cache, não da memória total da placa, e por isso não podem ser lidos como quanto sobra na GPU.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Cache e memória total, do 32K ao 256K

A tabela abaixo é de uma única sessão de uso com um modelo de 8 bilhões de parâmetros rodando numa única H100, a GPU de data center. Ela separa o cache da memória total justamente porque cada uma conta uma coisa: no cache a economia cresce com o contexto, e no conjunto da placa o ganho é bem menor.

Na memória total, o pico cai de 32,7 para 18,2 GiB em 128 mil tokens, uma redução de 44%, e de 48,7 para 18,7 GiB em 256 mil tokens, queda de 62%. Fora dessa configuração de uma sessão em uma H100, os dois percentuais não funcionam como promessa.

- 32 mil tokens: cache de 4,5 GiB no padrão contra 1,64 GiB com o LastKV, memória total de 20,7 GiB contra 17,8 GiB.
- 64 mil tokens: cache de 8,5 GiB contra 1,77 GiB, memória total de 24,7 GiB contra 17,9 GiB.
- 128 mil tokens: cache de 16,5 GiB contra 2,02 GiB, memória total de 32,7 GiB contra 18,2 GiB.
- 256 mil tokens: cache de 32,5 GiB contra 2,52 GiB, memória total de 48,7 GiB contra 18,7 GiB.
- Razão só no cache: 2,7 vezes em 32 mil tokens e 12,9 vezes em 256 mil tokens.
- Razão na memória total: 1,2 vez em 32 mil tokens e 2,6 vezes em 256 mil tokens.
- Crescimento do total entre 32 mil e 256 mil tokens: 0,9 GiB com o LastKV contra 28 GiB no esquema padrão.
- O que não dá para concluir desses pares: eles não informam quanto de contexto cabe no seu servidor com várias sessões, nem quantos usuários a placa atende.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Vazão: 16 sessões de 128K numa única H100

Na sessão única não há garantia de resposta mais rápida, e isso faz sentido: cada camada continua lendo a mesma quantidade de dados por token. O salto aparece quando muita gente usa ao mesmo tempo, porque o espaço economizado passa a caber mais conversas longas na mesma placa.

Os 141 tokens por segundo contra 11,3 são a soma de 16 sessões de 128 mil tokens, do teste dos próprios autores. Nesse cenário o esquema padrão ficou sem memória e precisou reler a conversa inteira a cada turno. É a diferença entre caber na placa e não caber, e por isso esse par de números mede capacidade de serviço, e não a velocidade de uma conversa individual.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Usar um modelo pronto: retreino e dois caminhos

O pesquisador que fez o post respondeu que o LastKV entra direto em checkpoints existentes, com adaptação mínima, e afirmou que o método serve para qualquer modelo. Checkpoint é o modelo salvo, com os pesos treinados, pronto para rodar ou para treinar mais. O paper é mais cauteloso: modelos existentes precisam de algum retreino para adotar o método.

Quem quiser experimentar tem dois caminhos. Usar um dos modelos convertidos publicados em 30 de dezembro, ou treinar de novo um checkpoint próprio. A segunda opção fica cara no exemplo do 8B do paper, que veio de um retreino com corpus na ordem de 1,76 trilhão de tokens e configurações de lançamento que pediam 448 GPUs. Esses números não significam que todos os tokens foram consumidos, nem que as 448 placas rodaram de fato. Nos modelos menores do paper, cada passo de treino fica entre 10% e 13% mais lento nas configurações principais.

O 8B que aparece no paper não está mais disponível para download, então quem quiser repetir o experimento não tem esse ponto de partida.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## O Qwen4-35B-A3B convertido

Em 30 de dezembro saiu também um LastKV do Qwen4-35B-A3B, um modelo aberto. A arquitetura dele explica por que o corte ali é mais estreito do que parece: das 40 camadas, só 10 mantêm anotações de longo alcance, e é sobre essas 10 que o corte de dez para uma se aplica. Por isso esse dez vezes não é a memória do modelo inteiro, já que os pesos continuam ocupando espaço e as camadas que já não guardavam anotações de longo alcance ficam fora da conta.

A camada que sobrevive aqui não é a última: o corte deixa a 28ª camada. O cache de longo alcance cai de 2,5 GiB para 0,25 GiB num contexto de 128 mil tokens, par de valores que vem do cálculo publicado pela Tom's Hardware, e não de uma medição do paper.

O custo dessa conversão foi apresentado assim pelo autor do anúncio: poucas horas em um nó H100, que a publicação traduz como um servidor só, e menos de 0,1% do compute do treino original. São afirmações de quem fez o trabalho, e não medição independente. Um preço tão baixo admite uma explicação simples: o modelo original pode ter escrito os exemplos de treino, e o convertido aprendeu deles, hipótese ainda sem confirmação.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Qualidade: a conversão, o 8B e a curva de busca

O preço da conversão aparece na qualidade medida por quem fez o trabalho. A média cai de 64,9% para 62,0%, e os 16 testes saíram mais baixos. São 16 benchmarks muito diferentes entre si, retrato geral do modelo, e não nota de um comportamento só. No conjunto de tarefas de programação, o convertido resolveu 32 das 51, contra 33 do original: um acerto a menos num grupo pequeno de tarefas, o que não permite concluir tendência.

No 8B do paper o retrato é diferente do da conversão. O LastKV ficou com média 48,62 contra 46,21 do padrão, somando 17 testes: ganhou 10 e perdeu 7. A maior parte dessa liderança veio de uma família só de testes de programação, o que deixa a média dependente de um comportamento isolado. O próprio autor do trabalho apontou que um dos testes inflou essa liderança: o modelo padrão deixou 16,5% das respostas em branco. Dentro do paper, o modelo ajustado para o método foi melhor em parte das tarefas, e não em todas.

Na busca em contexto extenso há uma virada que merece ser dita com exatidão. O 8B padrão segurou melhor o resultado até 16 mil tokens, e a partir de 32 mil o LastKV passou à frente. Nesse trecho da curva a pontuação dos dois lados já é baixa, então a vantagem é uma inversão entre notas fracas. O dado que fica é a ordem: o método toma a frente depois de o contexto crescer.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## O que já existia antes: modelos enxutos, bytes por token e cache compartilhado

Dimensionar os 36 GiB exige olhar o que roda hoje. Aqueles 36 GiB são um 3B em branco, com pesos aleatórios e atenção multi-head, o arranjo que mais gasta cache. Num contexto de 128 mil tokens, o cálculo publicado pela Tom's Hardware dá cerca de 14 GiB de cache para o Llama 3.2 3B e cerca de 4 GiB para o Qwen3.5-4B, valor que não está longe do resultado do paper. Um 8B com grouped-query attention, que agrupa as cabeças de consulta, vai de 16,5 para 2,02 GiB com o LastKV. Todos esses números são cache de uma sessão: Llama e Qwen são estimados, e o 8B é medido.

Quando a comparação vira bytes por token, o escopo precisa ser dito um por um. O DeepSeek V4.1 Flash usa 890 bytes por token no cache de longo alcance. No Qwen convertido, o LastKV usa 2.048 bytes por token, também no cache de longo alcance. No 3B do paper, os 30.720 bytes por token são o total do cache, somando as partes. É uma comparação entre escopos diferentes, e não um embate direto, ainda mais porque o DeepSeek grava em precisão de 4 bits e tem outro desenho de atenção.

Compartilhar cache entre camadas já está em produto. Em 2025, o modelo on-device da Apple reduziu o cache em 37,5% dessa forma, e o Gemma 4 E2B, da Google, tem 20 de 35 camadas reusando o cache de outra. A mudança trazida pelo LastKV é a direção: esses modelos puxam anotações das camadas iniciais para cima, e o LastKV distribui a anotação da última camada. A ideia também não é inédita: um paper de 2024, o LCKV, já compartilhava o cache da última camada, trabalho que os autores reconheceram depois que um revisor apontou a citação faltando.

- Llama 3.2 3B em 128 mil tokens: cerca de 14 GiB de cache, estimativa.
- Qwen3.5-4B em 128 mil tokens: cerca de 4 GiB de cache, estimativa.
- 8B com grouped-query attention em 128 mil tokens: 16,5 GiB no padrão e 2,02 GiB com o LastKV, medidos.
- Bytes por token no cache de longo alcance: 890 no DeepSeek V4.1 Flash e 2.048 no Qwen convertido.
- Bytes por token no cache total do 3B do paper: 30.720.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## A recepção: ICLR, vozes do time e a fila dos anúncios

O paper foi aceito para o ICLR, uma conferência forte de IA, com a decisão registrada em 17 de dezembro. Dos três revisores, dois pendiam para rejeitar, e o coordenador de área escreveu que os ganhos práticos de inferência continuam limitados. As duas coisas convivem: o ICLR avalia a contribuição científica, e a operação de um servidor de produção é outra medição.

As vozes de dentro ajudam a calibrar o alcance do anúncio, e os papéis não são iguais. Hanwen Jiang, da Adobe Research, diz ter participado do trabalho, chamou os dez vezes de resultado válido e acrescentou que aquilo é hype, não uma descrição precisa da contribuição científica. Yicong Hong é autor listado no paper, está animado com o trabalho e disse que eles claramente não resolveram completamente o problema do cache.

O post de 25 de dezembro caiu numa fileira. Em 13 de dezembro, um doutorando da Zhejiang University disse ter completamente resolvido o JEPA, alternativa aos modelos de linguagem no formato chatbot, e Jinyan Su, que estagiou com o autor do anúncio na Adobe, escreveu que o post do JEPA abriu o precedente e que outros foram seguindo. Menos de quatro horas depois do post do LastKV, o desenvolvedor Ash Hart escreveu que tinha acabado de resolver o KV cache com o HorizonKV, que manda a maior parte do cache para o SSD. Críticos disseram que era pesquisa anterior reembalada, possivelmente sem crédito, o que ele nega, e Eric Kryski contestou o rótulo de memória constante ao afirmar que é O(T), não O(1). Hart respondeu que a memória da GPU e a RAM ficam fixas e que só a cópia no SSD cresce, o que depende da configuração; ele corrigiu o projeto logo e incluiu citações de trabalho anterior.

Cheng Luo, que também diz ter participado do LastKV, comentou que os incentivos puxam para um lado: um post ousado rende visualização e convite para emprego, e o caminho silencioso do paper cuidadoso rende menos. Su, que critica a tendência, diz que há espaço para uma promoção razoável, porque um paper igual publicado depois pode receber menos atenção se os autores são menos conhecidos, o que pesa na carreira de quem trabalha fora dos grandes laboratórios. A versão que faz mais barulho viaja mais longe que o paper que a sustenta, e essa diferença é parte do assunto.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Como funciona na prática

Imagine que seu time atende muitas conversas longas e o limite que aparece no monitor é a memória da placa. Com 16 sessões de 128 mil tokens numa única H100, o esquema padrão fica sem memória e precisa reler a conversa inteira a cada turno, entregando 11,3 tokens por segundo somados. Com o LastKV as mesmas 16 sessões cabem e a soma chega a 141 tokens por segundo. O exemplo mostra ganho de capacidade: a placa passa a servir o volume que antes não cabia, e não uma resposta individual mais rápida.

Exemplo do outro lado, a conversão publicada em 30 de dezembro de um modelo aberto de 35 bilhões de parâmetros: das 40 camadas, 10 guardam anotações de longo alcance, e é sobre essas 10 que o corte acontece, mantendo a 28ª camada no lugar da última. O cache de longo alcance ali cai de 2,5 GiB para 0,25 GiB em 128 mil tokens, pelo cálculo publicado, enquanto os pesos seguem ocupando espaço. Quem lê só o dez vezes sem o recorte erra a conta da placa inteira.

A demonstração que mais circula também é de capacidade: uma H100, contexto de 256 mil tokens, 6 agentes de código virando 32, com cerca de 2,5 vezes mais saída. Ela foi apresentada por quem fez o trabalho, e não por um teste de fora, o que muda o peso da evidência na hora de planejar uma adoção.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Linha do tempo

![Antecedentes do LastKV e a fila de anúncios na sequência registrada no material](figuras/14-linha-do-tempo.png)

_Antecedentes do LastKV e a fila de anúncios na sequência registrada no material_

- 2024: o paper LCKV já compartilhava o cache da última camada entre camadas.
- 2025: o modelo on-device da Apple reduz o cache em 37,5% reusando cache entre camadas.
- Agosto: Paper, código original e pesos anteriores do LastKV já eram públicos, alguns desde esse mês.
- SC26: Vikram Sharma Mailthody, da NVIDIA Research, apresenta a referência de que o volume de cache por token cai cerca de 50% a cada ano.
- 13 de dezembro: um doutorando da Zhejiang University afirma ter completamente resolvido o JEPA.
- 16 de dezembro: o autor do anúncio publica no blog uma explicação completa, com uma seção de coisas que ainda não sabiam, depois substituída.
- 17 de dezembro: fica registrada a decisão de aceitação do paper no ICLR.
- 25 de dezembro: sai o post com os números de 36 GiB para 3,75 GiB em 128 mil tokens.
- 25 de dezembro, menos de quatro horas depois: Ash Hart anuncia o HorizonKV, com o cache movido em boa parte para o SSD.
- 30 de dezembro: são publicados código novo e modelos, entre eles a conversão do Qwen4-35B-A3B.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Quem ganha e quem perde

O argumento central é de capacidade: um cache menor permite atender sessões mais longas ou mais usuários no mesmo hardware, e isso tem valor num momento em que o gargalo é de hardware, com a memória no centro. O ganho é de espaço, e não de qualidade, porque a conversão de um modelo pronto custa notas mais baixas.

- Ganha quem serve muitas sessões longas no mesmo parque de GPUs, porque o limite de memória deixa de ser o que corta a conversa.
- Ganha quem trabalha com contexto muito longo num modelo já ajustado para o método, caso do 8B do paper, que ficou com média 48,62 contra 46,21 em 17 testes.
- Ganha quem testa em modelo aberto sem querer treinar do zero, com as conversões publicadas em 30 de dezembro.
- Perde qualidade quem converte um modelo pronto: média de 64,9% para 62,0%, com os 16 testes mais baixos e 32 das 51 tarefas de programação resolvidas contra 33.
- Perde anotação própria cada camada nos blocos antigos, porque só a visão da última camada continua sendo lida por todas.
- Não ganha nada em velocidade quem roda uma sessão só: cada camada lê a mesma quantidade de dados por token, e a resposta não fica mais rápida nesse caso.
- Não encontra o dez vezes quem olha a placa inteira: na memória total as razões medidas são 1,2 vez em 32 mil tokens e 2,6 vezes em 256 mil.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## O que ainda não se sabe

Fora do time que fez o trabalho, a checagem ainda é fina. O método já foi aplicado a um modelo de 35 bilhões de parâmetros, e falta teste externo para medir o efeito real na prática. Paper, código e blog já eram públicos antes do post de 25 de dezembro, só que sem link dentro dele, e as ressalvas não estavam escondidas.

- Os 36 GiB são cache de um modelo de 3 bilhões de parâmetros em branco, com pesos aleatórios e atenção multi-head, e não descrevem a memória de um modelo treinado.
- Os 44% e os 62% são memória total de um 8B em uma sessão numa única H100, e não funcionam como promessa fora dessa configuração.
- Os valores de 2,5 GiB e 0,25 GiB do Qwen convertido vêm de cálculo publicado pela Tom's Hardware, e não de medição do paper; o corte de dez vezes ali é do cache de longo alcance, e não do modelo inteiro.
- O cache continua em O(T): a economia desacelera o crescimento, mas não o interrompe.
- Adaptação de modelo existente é fato disputado: o autor do anúncio fala em adaptação mínima, o paper pede algum retreino.
- O custo de converter o Qwen em poucas horas num nó H100 e menos de 0,1% do compute original é alegação do autor do anúncio, sem medição independente.
- A demonstração de 6 para 32 agentes com cerca de 2,5 vezes mais saída foi apresentada por quem fez o trabalho, e não por um teste externo.
- Um dos 17 testes do 8B inflou a liderança porque o padrão deixou 16,5% das respostas em branco, apontamento do próprio autor, e o 8B daquela tabela não está mais disponível.
- A liderança do 8B veio em boa parte de uma família só de testes de programação, o que deixa a média dependente de um comportamento isolado.
- Na busca em contexto extenso, a vantagem do LastKV a partir de 32 mil tokens é uma inversão entre notas já baixas dos dois lados.
- O paper entrou no ICLR com dois de três revisores pendendo para rejeitar, e o coordenador de área escreveu que os ganhos práticos de inferência continuam limitados.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## O que você pode fazer

1. Monte uma medição na sua carga de trabalho, registrando memória total da placa, qualidade, latência por requisição e vazão com várias sessões simultâneas. Ao final você tem qual das duas contas manda no seu caso: o cache ou o conjunto da placa.
2. Compare os dois lados no mesmo comprimento de contexto, porque no cache a economia cresce com o contexto e na memória total da placa ela é bem menor. Se essa diferença não muda sua decisão, o corte ainda não é para você.
3. Escolha um caminho de teste: usar um dos modelos convertidos publicados em 30 de dezembro ou retreinar um checkpoint próprio. No segundo caso você precisa de orçamento de treino, já que o retreino do 8B do paper usou corpus na ordem de 1,76 trilhão de tokens e configurações que pediam 448 GPUs.
4. Rode sessões simultâneas antes de concluir qualquer coisa sobre velocidade, porque é ali que o ganho aparece: 141 tokens por segundo contra 11,3 com 16 sessões de 128 mil tokens. Em sessão única, a resposta não fica mais rápida.
5. No modelo de 35 bilhões de parâmetros, leia o corte de dez vezes como cache de longo alcance e confirme quanto do total ele representa, somando os pesos e as camadas que já não guardavam anotações de longo alcance.
6. Adote a conversão onde o gargalo é o cache e o time consegue acompanhar a adaptação, aceitando a queda de qualidade medida na conversão.
7. Segure o corte de hardware até a sua medição existir, e traga o resultado do seu teste para decidir em vez de usar os percentuais do anúncio.
8. Antes de confiar num número que circula, confira quem mediu: o paper, o anúncio ou uma fonte externa. A versão que faz mais barulho costuma viajar mais longe que a que sustenta o número.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Glossário

- Token: Unidade em que o texto é cortado e contado pelo modelo; não equivale a palavra.
- KV cache: Arquivo de anotações que cada camada guarda dos tokens já vistos; cresce com a conversa.
- Camada: Estágio da pilha por onde o texto passa; no esquema padrão cada uma mantém suas próprias anotações.
- Chunk: Bloco de texto no qual o modelo divide a conversa para decidir o que manter por camada.
- Parâmetro e peso: Valor que o modelo aprende no treino; no modelo de teste do paper eles são aleatórios.
- Checkpoint: Modelo salvo com os pesos treinados, pronto para rodar ou para receber mais treino.
- Atenção multi-head (MHA): Desenho em que cada cabeça guarda anotação própria, o mais antigo e o mais caro em cache.
- Grouped-query attention (GQA): Desenho que agrupa as cabeças de consulta e reduz o volume de cache.
- Cache de longo alcance: guarda anotações do texto antigo; no Qwen original só 10 de 40 camadas têm; no convertido, só 1.
- Recorrência: Nome dado pelos autores ao acesso das camadas iniciais à visão já pronta da última camada.
- O(T) e O(1): Notações de crescimento; O(T) soma volume a cada token novo, O(1) mantém volume fixo.
- HBM: Memória de alta largura de banda empilhada ao lado da GPU; escassa e cara.
- GiB: Unidade binária de volume de memória, usada em todas as medidas citadas.
- Nó H100: Servidor com GPUs H100; a publicação o traduz como um servidor só.
- Vazão: Quantidade de tokens por segundo que o serviço entrega no conjunto de sessões.
- Latência: Tempo que uma requisição leva para responder.
- Benchmark: Teste padronizado de qualidade; os 16 benchmarks medem comportamentos muito diferentes entre si.
- JEPA: Alternativa aos modelos de linguagem no formato chatbot.
- ICLR: Conferência forte de IA que aceitou o paper, com decisão registrada em 17 de dezembro.
- On-device: Modelo que roda no aparelho do usuário, e não num servidor de inferência.

## Para onde ir depois

- Leia o paper e o código publicados: o pacote novo com código e modelos convertidos saiu em 30 de dezembro, e o trabalho já era público antes do post.
- Estude os desenhos de atenção, de MHA a GQA: a maior parte da diferença entre os 36 GiB do teste e os cerca de 4 GiB de um modelo atual no mesmo contexto vem deles.
- Calcule quanto o cache do seu modelo ocupa hoje em 128 mil tokens e quanto ocuparia sem o multiplicador de camadas, para ter uma base própria antes de testar.
- Repita o desenho do teste dos autores na sua infraestrutura: uma sessão e depois 16 sessões de 128 mil tokens, comparando cache e memória total nas duas pontas de 32 mil e 256 mil.
- Acompanhe a linha de offload, com HorizonKV e o MFlashKV, da MiniMax, que ataca o mesmo gargalo tirando o cache da placa.
- Releia os números que você vai citar internamente com o recorte deles: qual modelo, qual placa, uma sessão ou várias, medido ou estimado.

Fonte: <https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-researcher-claims-to-have-completely-solved-the-kv-cache-problem-with-10x-savings-lastkvs-memory-cut-is-conditionally-valid-but-the-post-follows-a-trend-of-hype>

## Além do vídeo

- A promessa de abrir o código feita no post de 25 de dezembro, cumprida cinco dias depois com código novo e modelos.
- A observação de que um anúncio recente de memória constante tem limite rígido de capacidade antes de voltar a crescer.
- A expectativa de que a técnica receba teste mais largo de usuários em modelos abertos agora que está publicada e conhecida.
- A ressalva de que os cerca de 4 GiB de cache do Qwen3.5-4B em 128 mil tokens já estão próximos do resultado obtido pelo paper.
- A qualificação do corte de memória como condicionalmente válido, que aparece no título da publicação.
