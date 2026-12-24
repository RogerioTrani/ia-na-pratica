# Sua gravação de vídeo trava na IA mais barata

_2026-12-24 · reportagem_

Esta apostila compara o Qwen4 Max, da Alibaba, e o Mistral 5 Flash, da Mistral, no ponto que realmente separa os dois: o que cada um consegue ler. Depois de ler, você sabe dizer qual modelo recebe cada tarefa da sua semana, quanto cada escolha custa por token e por tarefa concluída, onde o teto de saída de 65.536 tokens trava um pipeline inteiro e o que a licença de pesos abertos do Mistral permite fazer com o modelo dentro da sua máquina. Você vai montar uma regra de roteamento em duas frases, refazer a conta de um mês de trabalho com os preços de tabela e sair com a lista do que conferir antes de fixar qualquer um dos dois em produção.

## O contexto: dois lançamentos com um mês de diferença

Em 16 de novembro de 2026 a Alibaba colocou no ar o Qwen4-Max, o carro-chefe da nova geração da Qwen, voltado a raciocínio complexo, código e tarefas agênticas. Um mês depois, em 17 de dezembro de 2026, a Mistral anunciou em preview o Mistral 5 Nano e o Mistral 5 Flash, os dois construídos em parceria com a NVIDIA como parte da Nemotron Coalition, pré-treinados pelos times de pré-treinamento da Mistral e da Nemotron e pós-treinados pela Mistral. Os dois lados parecem concorrentes diretos porque entregam texto como resposta e porque os dois foram medidos pela mesma casa de avaliações, a Artificial Analysis.

A filosofia, porém, é oposta. O Qwen4 Max é um serviço proprietário da Alibaba: você chama por API. O Mistral 5 Flash é um modelo de pesos abertos: você baixa e roda na sua infraestrutura, ou consome pela API da Mistral, pelo OpenRouter ou pela plataforma da Mistral. Essa diferença de arquitetura define quem pode acessar seus dados, quanto você paga e o que acontece quando o fornecedor decide mudar o preço.

Para quem usa IA no trabalho, isso muda a decisão de lugar. A pergunta útil não é qual modelo tem a nota maior, e sim qual aceita o arquivo que você produz. Uma gravação de reunião, uma aula, uma demonstração de produto só passam pela porta de entrada de um dos dois. Preço, tempo de espera e teto de resposta vêm depois, e cada um desses fatores puxa para um lado diferente.

No anúncio, a Mistral afirma que Flash e Nano colocam a Europa e os Estados Unidos na frente ou pelo menos empatados com a China na fronteira de modelos abertos, e que o Mistral 5 saiu dez semanas depois do ML4. É a declaração da empresa, e como tal deve ser lida. Os números independentes dos dois modelos vêm das páginas da Artificial Analysis.

Fonte: <https://mistral.ai/news/mistral-5/>

## A porta de entrada: o que cada modelo consegue ler

Todo modelo tem duas bordas: O que entra e o que sai. Os dois aqui devolvem texto, então a comparação de qualidade sempre parte do mesmo tipo de resposta. O que muda é a porta de entrada, e é ela que decide se uma tarefa existe para aquele modelo.

O Qwen4 Max recebe texto, imagem e vídeo, e devolve texto. A documentação do Qwen Code diz que o modelo lida com texto, imagens e vídeo e que é possível mandar imagens e gravações direto para a conversa. A Artificial Analysis registra as mesmas três modalidades de entrada.

O Mistral 5 Flash recebe texto e imagem, e devolve texto. A página da Artificial Analysis descreve o modelo como suportando entrada de texto e imagem e saída de texto. Isso significa que um arquivo de vídeo não entra: não há porta para ele, não importa o preço que você pague.

A implicação prática é direta. Se a sua tarefa envolve um arquivo de vídeo, você não está escolhendo entre dois modelos: está escolhendo um só. Toda discussão de custo, velocidade e nota de benchmark acontece depois dessa filtragem, e acontece no conjunto de tarefas em que o vídeo não aparece.

- Qwen4 Max: Entrada de texto, imagem e vídeo; saída de texto.
- Mistral 5 Flash: Entrada de texto e imagem; saída de texto.
- Os dois devolvem texto, então nenhuma diferença de qualidade entre eles se explica pelo formato da resposta.

Fonte: <https://qwenlm.github.io/qwen-code-docs/en/blog/updates/weekly-update-2026-11-19/>

## Onde o vídeo aparece na sua semana

A escolha se decide no seu calendário, não na tabela de preço. Pegue o que você gravou nesta semana: conversa com cliente, aula gravada, demonstração de produto, chamada de suporte. São arquivos que carregam informação que só o vídeo entrega. O áudio traz o tom de voz e a hesitação de quem negociou; a imagem traz a tela compartilhada, o gesto sobre o produto, o erro que apareceu no vídeo do bug e não apareceu no log.

Quando você converte essa gravação em transcrição e manda só o texto, perde justamente o que não foi dito. A demonstração em que o cliente apontou o dedo para um canto da tela, a aula em que o professor desenhou algo no quadro, o atendimento em que a pessoa suspirou antes de concordar: tudo isso é sinal, e tudo isso fica de fora da transcrição.

Por isso a entrada de vídeo não é um recurso de vitrine. Ela é o que permite mandar a gravação bruta e pedir uma leitura do conjunto. A documentação do Qwen Code descreve exatamente esse tipo de uso: anexar um print de design e pedir que o modelo monte a página, ou mandar uma gravação de tela e pedir que ele organize os passos de reprodução de um bug. Nenhuma dessas tarefas existe num modelo que só aceita texto e imagem.

Faça o teste honesto com a sua rotina: Conte quantos arquivos por semana só existem como vídeo. Se o número é zero, o Qwen4 Max não tem vantagem nenhuma sobre o Flash para você, e a conversa passa a ser preço e velocidade. Se o número é maior que zero, essa parcela está presa a um único fornecedor.

Fonte: <https://qwenlm.github.io/qwen-code-docs/en/blog/updates/weekly-update-2026-11-19/>

## A conta por token e a conta por tarefa

Fora do vídeo, o preço separa os dois com folga. A Mistral publicou no anúncio, como preço de preview do Mistral 5 Flash: US$ 0,21 por 1M tokens de entrada, US$ 0,025 por 1M de entrada em cache e US$ 0,60 por 1M tokens de saída. A Artificial Analysis registra para o Qwen4 Max US$ 1,50 por 1M de entrada e US$ 4,50 por 1M de saída, na API da Alibaba Cloud.

Comparando a mesma medida, a entrada do Qwen4 Max custa cerca de sete vezes a do Flash, e a saída também fica nessa proporção. O preço blended calculado pela Artificial Analysis, que combina cache, entrada e saída na razão 7:2:1, é de US$ 0,12 por 1M tokens no Flash e US$ 0,80 no Qwen4 Max. A própria Artificial Analysis observa desconto de cache de 88% no Flash e 95% no Qwen4 Max, e lembra que o preço pode variar por provedor.

Preço por token, porém, não é o número que vai no business case. O que importa é o custo da tarefa concluída, porque os dois modelos gastam quantidades diferentes de tokens para chegar lá. A Artificial Analysis mede US$ 0,99 por tarefa do Intelligence Index no Mistral 5 Flash e US$ 3,72 no Qwen4 Max. A distância por tarefa é menor que a distância por token: o Qwen4 Max fecha a tarefa do índice com menos leitura e menos escrita que o Flash, e isso devolve parte da economia.

Os dados de prolixidade explicam o movimento. Na avaliação do índice, o Qwen4 Max leu 18,2 milhões de tokens de entrada por tarefa e gerou 120 mil tokens de saída, contra 28,5 milhões de entrada e 135 mil de saída do Flash. A Artificial Analysis chama o Qwen4 Max de muito prolixo em relação à mediana de 64,2 mil tokens de saída da classe, e chama o Flash de razoavelmente conciso frente à mediana de 141 mil da dele.

Um terceiro número entra no orçamento: US$ 0,99 e US$ 3,72 por tarefa medidos num conjunto padronizado de avaliações de escritório, código e raciocínio. Não é a sua tarefa. Serve como ordem de grandeza e como forma de comparar os dois na mesma régua, e só vira previsão quando você mede o seu próprio volume.

- Mistral 5 Flash: US$ 0,21 entrada / US$ 0,025 entrada em cache / US$ 0,60 saída, por 1M tokens, preço de preview publicado pela Mistral.
- Qwen4 Max: US$ 1,50 entrada / US$ 4,50 saída por 1M tokens na API da Alibaba Cloud, segundo a Artificial Analysis.
- Custo por tarefa do Intelligence Index: US$ 0,99 no Flash e US$ 3,72 no Qwen4 Max.
- Preço blended (razão 7:2:1): US$ 0,12 por 1M no Flash e US$ 0,80 por 1M no Qwen4 Max, podendo variar por provedor.
- No Qwen4 Max, os canais Model Studio (Bailian) e QwenCloud permitem estender a retenção de cache de 5 minutos, que é o padrão, para 1 hora, e reduzir o detalhe de imagem.

Fonte: <https://artificialanalysis.ai/models/mistral-5-0-flash>

## O teto de saída: 262.144 contra 65.536 tokens

![Teto de saída: Flash devolve 262.144 tokens numa resposta; o Qwen4 Max para em 65.536.](figuras/05-o-teto-de-saida-262-144-contra-65-536-to.png)

_Teto de saída: Flash devolve 262.144 tokens numa resposta; o Qwen4 Max para em 65.536._

Existe um segundo limite, e ele não aparece na tabela de preço. Numa resposta só, o Mistral 5 Flash devolve até 262.144 tokens. O Qwen4 Max para em 65.536. O modelo que lê o seu vídeo é justamente o que tem o teto quatro vezes menor.

Esse limite é silencioso porque quase toda conversa normal fica muito abaixo dele. Ele aparece quando a tarefa pede um artefato longo numa única chamada: geração de código sem cortes, redação longa, síntese de uma transcrição inteira, um agente que precisa devolver um documento estruturado de uma vez. Passou de 65.536 tokens de resposta, o Qwen4 Max não entrega inteiro numa chamada só.

O que acontece ao estourar o teto não é uma falha barulhenta: a resposta simplesmente não sai completa. Para continuar, você divide o trabalho em várias chamadas, e cada chamada precisa reler o contexto que já viu e pode divergir das anteriores em nomes, números e decisões. O custo some duas vezes: você paga a releitura e você revisa a costura entre os pedaços.

Não confunda esse teto com a janela de contexto, que é outra coisa e mede o quanto entra, não o quanto sai. A Artificial Analysis registra janela de contexto de 984 mil tokens no Qwen4 Max, o equivalente a cerca de 1.475 páginas A4, e de 1 milhão de tokens no Mistral 5 Flash, cerca de 1.500 páginas. Os dois são da classe de 1M de contexto, e mesmo assim um deles não consegue escrever 100 mil tokens de resposta numa chamada.

- Teto de saída numa única resposta: 262.144 tokens no Mistral 5 Flash, 65.536 no Qwen4 Max.
- Janela de contexto: 1 milhão de tokens no Mistral 5 Flash, 984 mil no Qwen4 Max, segundo a Artificial Analysis.
- Toda tarefa que exige mais de 65.536 tokens de resposta exige divisão em chamadas no Qwen4 Max, com releitura de contexto e risco de divergência entre os pedaços.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## O tempo de espera é preço, mas não vem na fatura

A Artificial Analysis mede o Qwen4 Max em 74,51 segundos até o primeiro token de resposta. É o tempo entre você mandar a chamada e começar a ver algo aparecer. Para comparação, a mesma página mede o Mistral 5 Flash em 34,25 segundos até o primeiro token, valor que a própria casa considera um pouco acima da mediana de 21,12 segundos da classe.

Por tarefa, a diferença vira minutos. O Qwen4 Max leva 23,4 minutos para fechar uma tarefa do Intelligence Index, contra 9,8 minutos do Mistral 5 Flash, que a Artificial Analysis registra como mais rápido que a mediana de 15,3 minutos dos modelos comparáveis.

Tempo de espera entra na conta de formas que o preço por token esconde. Numa tarefa automatizada que roda de madrugada, ninguém reclama. Numa chamada com cliente na outra ponta, no atendimento que espera, ou no fluxo em que um agente encadeia etapas, 23,4 minutos por tarefa é o que limita quantas tarefas o time entrega por dia. Um modelo mais barato por token que leva duas horas e meia para fazer dez tarefas pode sair mais caro que um modelo rápido.

Esse argumento vale para o volume, não para a qualidade. A descrição que a Artificial Analysis faz do Qwen4 Max inclui explicitamente a expressão notadamente lento por tarefa, e a observação de que ele fica abaixo da média de inteligência na classe de modelos com preço blended acima de US$ 1 por 1M tokens. É uma avaliação de terceiro, calculada dentro de um recorte de comparação, e não um veredito absoluto sobre o modelo.

Um cuidado ao comparar números de esforço: A Artificial Analysis mede o Qwen4 Max com esforço xhigh por padrão e o Mistral 5 Flash com esforço high por padrão. Esforço é o quanto o modelo é deixado pensar antes de responder. Duas configurações padrão diferentes significam duas linhas de base diferentes, e é preciso lembrar disso ao comparar fatura de API entre os dois.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## Pesos abertos e licença: o que dá para fazer com o Flash

A terceira linha divisória nenhuma assinatura resolve. Os pesos do Mistral 5 Nano e do Mistral 5 Flash estão no Hugging Face, e a Artificial Analysis confirma que o Flash tem pesos abertos e lista a Mistral como provedor. O Qwen4 Max, na mesma leitura, é proprietário: os pesos não estão disponíveis e a Alibaba não divulgou o tamanho nem a contagem de parâmetros do modelo.

Isso significa que você pode baixar o Flash e rodar na sua máquina, no seu datacenter ou na sua VPC, sem que o arquivo saia de casa. Para dados que não podem ser enviados a um serviço externo, a escolha já foi feita antes de qualquer comparação de preço. E significa também que você depende do seu próprio hardware: o anúncio afirma que o Mistral 5 Nano roda em uma única GPU NVIDIA Hopper, enquanto modelos abertos com o mesmo desempenho em cibersegurança exigem um cluster de GPUs.

A licença é a Mistral Ecosystem Open-Weight 5, um MIT modificado. A descrição da Mistral é que o uso é gratuito, salvo quando você ganha muito dinheiro com os modelos: hospedadores de modelo como serviço e empresas grandes precisam de acordo comercial. A empresa registra explicitamente que testar e benchmarkar é permitido. A Artificial Analysis classifica o uso comercial como permitido com restrições pela licença.

O ponto de atenção é que a licença não libera tudo. Dizer que dá para rodar em qualquer lugar promete mais do que o texto entrega: se você hospeda o modelo para terceiros como serviço, ou trabalha numa empresa do porte que a licença alcança, existe uma condição comercial antes do deploy. Ler a licença é parte do trabalho de baixar pesos, não uma etapa opcional.

A troca completa é esta: Com o Flash você ganha residência de dados, checkpoint próprio e independência de fornecedor, e paga em engenharia de infraestrutura e em leitura de licença. Com o Qwen4 Max você ganha entrada de vídeo e zero servidor para administrar, e aceita que o acesso passa pela API da Alibaba, disponível no Model Studio (Bailian), no QwenCloud, por assinatura Qwen ou outro canal.

A Mistral argumenta que essa segunda parte importa muito: APIs fechadas criam dependência externa, porque o provedor pode mudar preço, restringir acesso geográfico ou suspender o serviço, às vezes com pouco aviso. É o raciocínio que ela usa para justificar rodar ciberdefesa de fronteira em infraestrutura própria.

- Pesos do Mistral 5 Flash e do Mistral 5 Nano: disponíveis no Hugging Face.
- Licença: Mistral Ecosystem Open-Weight 5, um MIT modificado, gratuita exceto para hospedadores de modelo como serviço e empresas de grande porte, que precisam de acordo comercial; testar e benchmarkar é permitido.
- Qwen4 Max: Sem pesos publicados, acesso por API da Alibaba no Model Studio (Bailian), QwenCloud, assinatura Qwen ou outro canal.
- As previews do Mistral 5 estão disponíveis para testar, implantar e customizar desde o anúncio, e para todos os usuários pagos no Mistral Vibe; os modelos também aparecem no OpenRouter e na plataforma da Mistral.

Fonte: <https://huggingface.co>

## As notas de inteligência, cada uma dentro da sua classe

A Artificial Analysis mede os dois no mesmo instrumento, o Intelligence Index v5.1, que combina nove avaliações de trabalho real, conhecimento, ciência e código. O Qwen4 Max marca 39. O Mistral 5 Flash marca 37. Dois pontos de índice, o que é pouco, mas a comparação para aí.

Porque os dois números são lidos contra grupos diferentes. O Qwen4 Max é comparado aos modelos com preço blended acima de US$ 1 por 1M tokens, e a mediana desse grupo é 43: nesse recorte, ele fica abaixo da média. O Mistral 5 Flash é comparado aos modelos de pesos abertos com mais de 150 bilhões de parâmetros, whose mediana é 29: nesse recorte, ele fica bem acima da média, e a Artificial Analysis o coloca em terceiro lugar entre dezesseis modelos dessa classe.

Então não existe aqui um vencedor de confronto direto que você possa extrapolar para a sua tarefa. Existe um modelo acima da mediana da sua faixa de preço e outro bem acima da mediana da sua classe de pesos abertos, separados por dois pontos na régua da mesma casa.

A Mistral, no anúncio, atribui ao Flash a nota 40,4 no AA Intelligence Index. A página da Artificial Analysis mostra 37 no índice v5.1. As duas fontes divergem sobre o mesmo número, e a diferença importa quando alguém apresenta o índice como argumento de compra.

Um número que sustenta melhor a conversa é o da própria Mistral sobre evolução interna: nas 200 tarefas de código derivadas de pull requests do monorepo da empresa, mantidas fora do treinamento, os modelos da casa foram de 6% resolvidos no Devstral 2 para 60% no Mistral Large 4 em outubro e 77% no Mistral 5 Flash.

Fonte: <https://artificialanalysis.ai/models/mistral-5-0-flash>

## O Mistral 5 Nano: a mesma família em um décimo do tamanho

Vale conhecer o terceiro nome dessa história, porque ele explica o argumento da Mistral. O Mistral 5 Nano tem 95 bilhões de parâmetros no total, com 7 bilhões ativos por token de raciocínio, o que a empresa descreve como cerca de um décimo do tamanho médio dos modelos de fronteira. A promessa é de mais inteligência por dólar do que qualquer modelo aberto disponível, rodando em um único GPU NVIDIA Hopper ou consumido pela API da Mistral.

O preço acompanha o tamanho: US$ 0,105 por 1M de entrada, US$ 0,0125 de entrada em cache e US$ 0,30 de saída, também em preview. É metade do custo de saída do Flash e um sétimo do Qwen4 Max.

Nas comparações que a Mistral publica, o Nano supera o Mistral Large 4 rodando mais de 15 vezes mais rápido, chega perto do Claude Haiku 5.5 por uma fração do preço, e no Artificial Analysis Cyber Index empata com o Kimi K3.1, que a empresa descreve como um modelo 28 vezes maior.

O recorte importa: Todas essas comparações são afirmações do anúncio da Mistral, medidas nas avaliações que a empresa escolheu. O Nano não aparece no roteiro de decisão entre vídeo e resto, porque ele também não é descrito como modelo de entrada de vídeo. Ele entra como opção quando o gargalo é custo por token e quando existe uma GPU disponível.

Fonte: <https://mistral.ai/news/mistral-5/>

## O que a Mistral mediu no próprio trabalho

Os números mais interessantes do anúncio não são de benchmark público. A Mistral conta que transformou 200 pull requests já aprovados no seu monorepo, todos mantidos fora do treinamento, em tarefas de código verificáveis, para criar uma avaliação sem contaminação de dados. Foi nesse conjunto, descrito como mais realista que榜单 públicos, que o Flash chegou a 77%.

A empresa admite, no mesmo texto, que os benchmarks agênticos públicos saturam rápido e capturam apenas parte do trabalho de engenharia. É uma ressalva incomum vinda de quem anuncia, e é o motivo pelo qual a avaliação interna ganhou espaço no post.

Para medir comportamento de agente em tarefas longas, a Mistral montou um benchmark interno com 301 tarefas de múltiplos turnos, tiradas de cenários comuns de código e trabalho de conhecimento, com correção por rubrica estrita. O alvo são as falhas que ninguém vê em teste curto: o agente afirmar que rodou um teste que pulou, ignorar uma correção, esquecer uma restrição, inventar um detalhe ou travar repetindo uma chamada de ferramenta que falhou. Nesse conjunto, o Flash marca 45 pontos percentuais acima do Mistral Large 4, supera os modelos mais recentes da DeepSeek e da Kimi e se aproxima de modelos fechados de fronteira.

Em avaliação de terceiros, a Surge AI mediu taxa de vitória do Flash de 68% contra o Kimi K3.1 e 64% contra o DeepSeek-Flash-4.1-1214, em tarefas de código agêntico. No FrontierCode 2.0, a Mistral descreve o Flash como competitivo com os pares de pesos abertos.

No teste interno de front-end, com 100 tarefas em 12 linguagens tiradas de requisições reais anonimizadas, o Flash supera o Kimi K3.1 Pro e o Claude Haiku 5.5 e fica a cerca de 2 pontos do maior DeepSeek-V4.1-Flash-1012. A Mistral descreve aí um comportamento específico: o modelo inspeciona os próprios renders e refina o trabalho passo a passo, escrevendo shaders, iluminação, animação e geometria procedural.

Em domínios industriais, o anúncio coloca o Flash como melhor modelo aberto no CritPt v2, de raciocínio em física de pesquisa, pontuando acima do Claude Fable 5.1; no CVDP da NVIDIA, de design e verificação de circuitos, superando o DeepSeek V4.1, a dois pontos do Kimi K3.1 e a cerca de cinco dos fechados Gemini 4 Neon e Opus 5.5; e no Agentic CAD-QA, de inspeção de modelos CAD, acima de DeepSeek V4.1, Kimi K3.1 e Opus 5.5, a dois pontos do Gemini 4 Neon. No benchmark interno de planilhas, Flash e Nano ficam na fronteira de código aberto, parecidos com o Kimi K3.1 e logo atrás do GPT 6.1-Sol.

O efeito colateral dessa história toda apareceu dentro da Mistral: a empresa diz que as contribuições semanais no monorepo cresceram mais de cinco vezes só em novembro, com modelos bons o suficiente para trabalhar em tarefas reais do repositório.

- 200 pull requests do monorepo, fora do treinamento, viraram tarefas de código verificáveis: 6% no Devstral 2, 60% no Mistral Large 4 e 77% no Mistral 5 Flash.
- 301 tarefas de múltiplos turnos corrigidas por rubrica estrita: Flash 45 pontos percentuais acima do Mistral Large 4.
- Surge AI: Taxa de vitória de 68% contra Kimi K3.1 e 64% contra DeepSeek-Flash-4.1-1214.
- Teste interno de front-end: 100 tarefas em 12 linguagens, com avaliação de um juiz agêntico em funcionalidade, qualidade de interface e design visual.

Fonte: <https://mistral.ai/news/mistral-5/>

## Ciberdefesa: por que rodar em casa deixou de ser detalhe

Uma parte importante do anúncio da Mistral trata de quem controla o modelo, não do preço. A empresa argumenta que atacantes já usam agentes de IA para achar e explorar vulnerabilidades em horas em vez de dias, e que o jogo é assimétrico: o atacante precisa de uma falha, o defensor precisa corrigir todas. Poder rodar a defesa dentro da própria infraestrutura deixa de ser preferência arquitetural e vira requisito operacional.

O número que ela usa é o Artificial Analysis Cyber Index, onde o Flash tem a maior nota entre os modelos abertos e o Nano empata com o Kimi K3.1, que a Mistral descreve como 28 vezes maior. A conclusão prática do texto é que modelos abertos com esse desempenho em cyber normalmente exigem um cluster de GPUs, e que o Nano roda em uma única GPU, o que coloca a capacidade dentro do alcance de um time de segurança corporativa.

A própria Mistral registra o problema de dupla face: as habilidades que encontram e corrigem uma vulnerabilidade são as mesmas que podem explorá-la. Por isso o trabalho legítimo de segurança ofensiva, como red teaming e teste de invasão, é atendido por parceiros vetados que solicitam acesso pelo Cyber Program, passando por processo de KYC, que é a verificação de identidade e de legitimidade do cliente. Se a sua intenção é ofensiva autorizada, o caminho é programático e não basta assinar a API.

Para quem escolhe entre os dois modelos, o efeito é simples de aplicar: uma carga de segurança que não pode mandar artefatos para fora pode usar os pesos do Flash, e não pode usar o Qwen4 Max, que só existe por API. E a dependência de API fechada tem o outro lado da moeda: o provedor pode alterar preço, restringir acesso por região ou suspender o serviço, às vezes com pouco aviso.

Fonte: <https://mistral.ai/news/mistral-5/>

## A regra de divisão de tráfego

Depois de separar preço, teto, tempo e licença, a regra que sobra cabe em duas frases e não depende de nota de benchmark. Toda chamada que traz um arquivo de vídeo vai para o Qwen4 Max, o único dos dois que aceita vídeo. O que é texto ou imagem fica no Mistral 5 Flash.

Essa divisão é o que resolve o aparente paradoxo do confronto: o modelo mais caro e mais lento é obrigatório para uma fatia do seu trabalho, e o mais barato e mais rápido leva tudo o resto. A economia não aparece brigando pelo arquivo de vídeo, aparece exatamente onde o vídeo não entra.

Existe um segundo corte que vale independentemente do vídeo: tarefas de saída longa. Qualquer resposta acima de 65.536 tokens precisa ir para o Flash, porque o Qwen4 Max não consegue entregá-la inteira numa chamada, a nenhum preço. Somar essa regra à anterior protege o pipeline antes mesmo de pensar em custo.

O terceiro corte é de dados. O que não pode sair da sua infraestrutura vai para os pesos do Flash, com a checagem de licença antes do deploy. O que passa nos três cortes é a sua carga de API gerenciada, e aí sim preço e tempo por tarefa decidem.

- Vídeo na entrada: Qwen4 Max, Model Studio (Bailian), QwenCloud ou assinatura Qwen.
- Texto ou imagem na entrada: Mistral 5 Flash, na API da Mistral, no OpenRouter, na plataforma da Mistral ou auto-hospedado.
- Resposta acima de 65.536 tokens: Mistral 5 Flash, porque o teto do Qwen4 Max não entrega a tarefa inteira numa chamada.
- Dado que não pode sair de casa: Pesos do Mistral 5 Flash no Hugging Face, depois de ler a licença.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## Como funciona na prática

Imagine que você faz parte de um time que atende clientes por vídeo e documenta o trabalho em texto. Numa semana típica, aparecem quatro arquivos de gravação: uma reunião de escopo com cliente, uma aula de treinamento interno, uma demonstração do produto e uma chamada de suporte em que o cliente mostra a tela com o erro. Cada um deles é vídeo, então os quatro vão para o Qwen4 Max, e só para ele.

No mesmo período, o time produz dez relatórios a partir de documentos e prints, escreve trechos de código com o desenho da interface anexado como imagem, e monta a síntese de um contrato longo. Nada disso é vídeo, então tudo vai para o Mistral 5 Flash, que cobra US$ 0,21 por 1M de entrada e US$ 0,60 por 1M de saída.

Agora a conta de um mês, usando só os preços de tabela dos dois lados. Suponha 100 milhões de tokens de entrada e 20 milhões de saída no total, com 80% da entrada vindo de cache, o caso comum quando muito contexto se repete entre chamadas. A economia não vem de escolher o modelo melhor: vem de não mandar para o modelo caro o que ele não precisa ver.

Um detalhe dessa conta merece leitura honesta. O Qwen4 Max tem desconto de cache de 95% contra 88% do Flash, o que o favorece justamente quando o contexto se repete, e os dois preços refletem preview e tabela de hoje. O número que sobrevive é a proporção, não o valor absoluto: se a mesma carga roda nos dois, a fatia de vídeo é o que sustenta a parte mais cara da fatura.

Agora imagine que a aula gravada precisa virar uma apostila completa, transcrição comentada e resumo executivo numa resposta só, e que a estimativa de saída passa de 65.536 tokens. Essa tarefa muda de lado: vai para o Flash, não pelo preço, mas pelo teto. No Qwen4 Max ela teria de ser cortada em chamadas, cada uma relendo o contexto, e o custo some duas vezes, em token e em revisão.

Fonte: <https://artificialanalysis.ai/models/mistral-5-0-flash>

## Linha do tempo

- 16 de novembro de 2026: entra no ar o Qwen4-Max, modelo carro-chefe da nova geração da Qwen, com entrada de texto, imagem e vídeo e foco em raciocínio complexo, código e tarefas agênticas.
- 19 de novembro de 2026: o post semanal do Qwen Code registra a conclusão da integração do Qwen4-Max, depois de três lançamentos estáveis na semana, e lista os canais de acesso: Model Studio (Bailian), QwenCloud, assinatura Qwen ou outro canal.
- Dezembro de 2026: O Mistral 5 Flash passa a aparecer na Artificial Analysis como modelo de pesos abertos lançado em dezembro.
- 17 de dezembro de 2026: a Mistral anuncia em preview o Mistral 5 Nano e o Mistral 5 Flash, os NemoChonks, com pesos no Hugging Face e preços de preview publicados.
- Novembro de 2026: A Mistral registra crescimento de mais de cinco vezes nas contribuições semanais do seu monorepo, attributed pela empresa aos modelos já capazes de trabalhar em tarefas reais do repositório.

Fonte: <https://mistral.ai/news/mistral-5/>

## Quem ganha e quem perde

Ganha quem tem vídeo na rotina. Se a sua semana é feita de gravações, a escolha já foi feita por você, e o Qwen4 Max é o único dos dois caminhos. O preço maior por tarefa é o custo de uma capacidade que não existe no concorrente, e não um prêmio sobre qualidade.

Ganha quem precisa de resposta longa numa chamada só. Os 262.144 tokens de teto do Flash são quatro vezes os 65.536 do Qwen4 Max, e essa é a diferença que decide se um pipeline de documento único, código extenso ou artefato estruturado roda de ponta a ponta ou precisa ser fatiado.

Ganha quem precisa de residência de dados. Pesos no Hugging Face, licença aberta com condição comercial e a possibilidade de rodar em infraestrutura própria colocam o Flash num território onde o Qwen4 Max simplesmente não entra, porque não há pesos para baixar.

Ganha quem roda volume com orçamento fechado. US$ 0,99 contra US$ 3,72 por tarefa do Intelligence Index e 9,8 contra 23,4 minutos por tarefa são a distância entre um lote que cabe no dia e um que não cabe.

Perde, no Flash, quem depende de vídeo: Não há porta de entrada para esse arquivo. Perde, no Qwen4 Max, quem precisa de saída muito longa numa chamada, quem não pode mandar dados para fora e quem quer comparar pelo índice: a Artificial Analysis descreve o modelo como abaixo da média de inteligência na sua classe de preço, notadamente lento e muito prolixo.

Perde também quem tratou qualquer um dos dois como especificação fechada. A Mistral descreve Nano e Flash como lançamentos em preview, com mais melhorias por vir, e os preços dos lados são de tabela e podem variar por provedor. Quem fixa arquitetura hoje sem medir no próprio ambiente está apostando numa fotografia.

Fonte: <https://artificialanalysis.ai/models/mistral-5-0-flash>

## O que ainda não se sabe e o que conferir antes de confiar

Antes de amarrar a decisão em número, confira em qual régua ele foi medido. As notas de inteligência de um modelo e de outro vêm de classes de comparação diferentes, uma por preço e outra por tamanho e abertura de pesos, e as posições de ranking não são intercambiáveis. Somar ou subtrair as duas notas e anunciar um vencedor é ler errado a tabela.

Duas notas convivem para o mesmo modelo. A Mistral publica 40,4 no AA Intelligence Index para o Flash; a página da Artificial Analysis mostra 37 no índice v5.1. Trate a divergência como parte do dado, não como erro de cópia, e pergunte qual versão do índice e qual esforço de raciocínio geraram o número que estão te mostrando.

Os padrões de raciocínio não são equivalentes. A Artificial Analysis registra esforço xhigh por padrão no Qwen4 Max e high por padrão no Flash, e nota que a linha de Flash no índice é a do esforço Max. A documentação do Qwen Code, por sua vez, descreve três níveis no Qwen4-Max, low, high e xhigh, com padrão em high e opção de desligar o raciocínio, dentro do Qwen Code. Ao comparar fatura, iguale o esforço primeiro.

A licença é uma condição, não um enfeite. A Mistral descreve a licença como gratuita salvo para hospedadores de modelo como serviço e empresas grandes, que precisam de acordo comercial, com teste e benchmark permitidos. Antes de baixar o checkpoint para produção, leia o texto da licença e confirme se o seu caso cai na condição.

Nenhum dos dois é versão final. A Mistral chama Nano e Flash de previews, e diz que mais melhorias vêm. Os preços de US$ 0,21 e US$ 0,60 são de preview. A Alibaba não divulgou tamanho nem contagem de parâmetros do Qwen4 Max, e a Artificial Analysis classifica o modelo como proprietário, sem pesos disponíveis.

Por fim, separe fato de afirmação. Tudo que vem da Mistral sobre bater modelos de fronteira fechados veio do anúncio da própria empresa, medido nas avaliações que ela escolheu, e a própria Mistral reconhece que benchmarks agênticos públicos saturam rápido e capturam só parte do trabalho de engenharia. Os únicos números independentes dos dois modelos nesta comparação são os da Artificial Analysis. O resto é material de campanha, útil para saber onde a empresa quer ser medida.

- Releia a nota em cada página: A mesma casa mostra classes de comparação diferentes para os dois modelos.
- Confirme qual esforço de raciocínio estava ativo quando o número foi medido.
- Verifique se o seu caso é hospedagem de modelo como serviço ou empresa de grande porte, o que muda a exigência da licença.
- Refaça a medição de custo com o seu volume real, e não com a tarefa padronizada do índice.
- Releia as tabelas de preço antes de fechar produção: os dois lados estão em valores de preview ou de API recente.

Fonte: <https://mistral.ai/news/mistral-5/>

## O que você pode fazer hoje

A tarefa leva uma tarde e muda o lado da fatura. O objetivo é sair com uma lista de quais chamadas são obrigatoriamente de vídeo, quais são de saída longa e qual volume fica no modelo barato.

Cada passo abaixo termina com um resultado verificável. Se o resultado não apareceu, o passo não foi concluído e o próximo vai sair errado.

1. Abra as pastas e o histórico de gravações dos últimos sete dias e liste os arquivos de vídeo: reunião com cliente, aula, demonstração de produto, chamada de suporte. Resultado esperado: um número de arquivos que exigem entrada de vídeo e que, portanto, só têm um destino.
2. Separe o que é texto ou imagem: Documentos, prints de tela, planilhas de saída, código com design anexado como imagem. Resultado esperado: o volume de tarefas que pode rodar no Mistral 5 Flash, que é onde a economia aparece.
3. Faça um teste real de vídeo no Qwen4 Max, pelo Model Studio (Bailian), pelo QwenCloud ou pela assinatura Qwen, mandando uma gravação de tela de um problema e pedindo os passos de reprodução organizados. Resultado esperado: uma resposta que cite o que apareceu na tela e não na transcrição.
4. Meça a maior resposta que o seu fluxo gera hoje em tokens e compare com 65.536. Resultado esperado: a certeza de quais tarefas precisam ir para o Mistral 5 Flash por causa do teto de saída, independentemente de preço.
5. Abra a API do Mistral 5 Flash e rode a mesma tarefa de texto ou imagem que você já fez no outro modelo, anotando os tokens de entrada, de saída e o tempo até o primeiro token. Resultado esperado: o seu próprio par de números para comparar com os US$ 0,99 e US$ 3,72 por tarefa e com os 9,8 e 23,4 minutos medidos pela Artificial Analysis.
6. Se existe dado que não pode sair da sua infraestrutura, leia o texto da licença Mistral Ecosystem Open-Weight 5 e confirme se você é hospedador de modelo como serviço ou empresa alcançada pela condição comercial. Resultado esperado: um sim ou não documentado antes de baixar qualquer checkpoint no Hugging Face.
7. Escreva a regra de roteamento em duas frases e coloque no lugar onde o time consulta: vídeo e saída acima de 65.536 tokens têm destino fixo, o resto fica no modelo mais barato. Resultado esperado: uma linha que qualquer pessoa do time aplica sem precisar abrir a documentação.

Fonte: <https://qwenlm.github.io/qwen-code-docs/en/blog/updates/weekly-update-2026-11-19/>

## Glossário

- Token: Pedaço de texto que o modelo lê ou escreve; o preço é cobrado por milhão de tokens, e a janela de contexto também é medida em tokens.
- Token de entrada e token de saída: Entrada é o que você manda, saída é o que o modelo devolve; a saída costuma custar muito mais, e os preços por 1M tokens dos dois modelos seguem essa lógica.
- Teto de saída: Número máximo de tokens que o modelo devolve numa única resposta, 262.144 no Mistral 5 Flash e 65.536 no Qwen4 Max.
- Janela de contexto: Quantidade total de tokens que cabe numa conversa, o quanto o modelo consegue ler de uma vez; não é o limite do que ele consegue escrever.
- Time to first token: Tempo entre enviar a chamada e receber o primeiro token da resposta, medido em segundos pela Artificial Analysis.
- Tarefa do Intelligence Index: Unidade de trabalho padronizada usada pela Artificial Analysis para calcular custo e tempo, o que torna possível comparar modelos diferentes na mesma régua.
- Preços de tabela e preço blended: Preço de tabela é o valor por milhão de tokens; blended é uma média ponderada que combina entrada, entrada em cache e saída numa proporção fixa.
- Entrada em cache: Trecho de contexto que o modelo já processou antes e é cobrado com desconto; a retenção define por quanto tempo esse cache vale.
- Pesos abertos: Os números treinados do modelo são publicados para download, permitindo rodar em infraestrutura própria.
- Modelo proprietário: O modelo só existe como serviço do fornecedor, sem download de pesos.
- Auto-hospedagem: Rodar o modelo baixado no seu servidor ou nuvem privada, em vez de chamar a API de terceiro.
- MIT modificado: Licença derivada do MIT, muito permissiva, com uma condição comercial extra para determinados usos.
- KYC: Verificação de identidade e de legitimidade do cliente, o processo que a Mistral exige para acesso a usos ofensivos de segurança.
- Preview: Versão liberada oficialmente antes do lançamento final, com preço e desempenho sujeitos a mudança.
- Esforço de raciocínio: Quanto o modelo é deixado pensar antes de responder; nos dois aparece em níveis, e comparar preços sem igualar o esforço engana.
- Taxa de vitória (win rate): Percentual de vezes em que avaliadores ou juízes preferiram a resposta de um modelo à de outro, como nas avaliações da Surge AI.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## Para onde ir depois

A decisão de hoje vale enquanto os preços e os tetos forem estes. A melhor forma de manter a vantagem é transformar o que você acabou de montar em rotina de medição, e não em opinião fixa.

Duas horas de atenção por mês são suficientes para perceber a hora em que a regra de roteamento precisa mudar: um reajuste de preço, uma versão final do preview, um novo canal de acesso ou a liberação de uma modalidade de entrada que faltava.

- Guarde a tabela de preços dos dois modelos com a data da leitura e compare de novo antes de qualquer compromisso de produção.
- Monte um conjunto próprio de tarefas, no espírito do que a Mistral fez ao transformar 200 pull requests em tarefas verificáveis, para medir os modelos no seu material em vez de medir o índice dos outros.
- Rode a mesma tarefa nos dois modelos registrando três números por execução: tokens de entrada, tokens de saída e segundos até o primeiro token.
- Defina um gatilho de reavaliação: Se a fatia de vídeo cair na sua semana, ou se as respostas começarem a bater em 65.536 tokens, a divisão de tráfego inteira precisa ser refeita.
- Acompanhe as páginas da Mistral e da Artificial Analysis para ver quando o preview vira versão final e quando os preços de tabela mudam.
- Leia o texto da licença antes de hospedar para terceiros, e confirme internamente quem pode aprovar um acordo comercial se a sua empresa cair na condição.

Fonte: <https://mistral.ai/news/mistral-5/>

## Além do vídeo

- As taxas de recusa a tarefas maliciosas do Mistral 5, que a empresa apresenta como as mais altas do setor, e o destaque dado ao desempenho do Nano em defesa cibernética e correção de vulnerabilidades.
- A colocação da Mistral de que o Nano é herdeiro direto do Mistral 7B, o modelo que há três anos provou que um modelo pequeno podia render acima do peso.
- Os resultados de trabalho de conhecimento do anúncio, em que o Flash rivaliza o Gemini 4 Neon na avaliação privada AA-Briefcase e o Claude Fable 5.2 no GDP.pdf, e em que os dois ficam na fronteira de código aberto no benchmark interno de planilhas, parecidos com o Kimi-K3.1 e logo atrás do GPT 6.1-Sol.
- As posições de ranking por classe na Artificial Analysis, como o terceiro lugar do Flash entre dezesseis modelos em inteligência e o sexto lugar entre quinze em tempo por tarefa.
- As outras novidades do Qwen Code do mesmo período: sessões que trabalham em worktrees próprios por padrão, transferência de tarefas entre espaços de trabalho e envio de resultados para grupos no Feishu, WeCom e DingTalk.
- As medidas de velocidade de saída em tokens por segundo publicadas nas duas páginas da Artificial Analysis.
- A descrição da Mistral sobre os modelos inspecionarem os próprios renders para refazer shaders, iluminação e geometria procedural nos exemplos de mundos 3D.
- O detalhe de que o pré-treinamento foi feito em conjunto pelos times de pré-treinamento da Mistral e da Nemotron, e o pós-treinamento pela Mistral, na plataforma DSX AI Factory.
- A configuração de profundidade de raciocínio do Qwen4-Max dentro do Qwen Code, que permite desligar o raciocínio e subir o esforço quando uma falha de teste é difícil de localizar.
