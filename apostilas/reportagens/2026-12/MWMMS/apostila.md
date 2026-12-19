# O Qwen 4 Max para no meio do seu texto longo

_2026-12-19 · reportagem_

Esta apostila explica por que dois modelos que quase empatam no índice de inteligência podem entregar trabalhos muito diferentes: o Qwen 4 Max marca 39 no Artificial Analysis Intelligence Index e o Mistral 5 Flash marca 37, mas o teto de resposta de um é de 65.536 tokens e o do outro chega a 262.144. Você vai aprender a ler uma ficha técnica de modelo, índice, janela de contexto, modalidades, preço por token, efeito do cache, velocidade e licença, sem se deixar levar pela nota sozinha. Depois da leitura, dá para calcular a fatura mensal de cada um, entender o que acontece quando a resposta é cortada no meio, montar um roteamento simples entre os dois e decidir qual serve para vídeo, para saída longa e para quem precisa hospedar o modelo em casa.

## O contexto

Existe um tipo de frustração que não aparece em nenhum ranking: você pede um trabalho grande de uma vez, um app inteiro, um relatório longo, a síntese de um documento extenso, e a resposta para no meio da frase. A sensação é de que o modelo se perdeu, mas na maioria das vezes ele apenas chegou ao teto de saída, o limite de tokens que ele pode devolver em uma única chamada. Esse teto é uma especificação do produto, não uma qualidade da escrita, e por isso fica fora das tabelas de comparação de inteligência.

É exatamente aí que o confronto entre Qwen 4 Max e Mistral 5 Flash se resolve. Os dois foram medidos pelo mesmo avaliador, o Artificial Analysis, rodando os dois do mesmo jeito, o que torna a comparação direta: 39 contra 37 no índice de inteligência. Dois pontos de distância. A diferença prática entre eles, porém, está em outros lugares, o tamanho da resposta que cada um devolve numa chamada, o que cada um aceita como entrada, a fatura e o caminho de implantação.

Aprender a ler esses outros lugares é o que muda o seu trabalho. Um índice agregado diz algo sobre a qualidade média da resposta; ele não diz se a sua tarefa cabe em uma chamada só, se o preço se sustenta no seu volume mensal e se você pode ou não rodar o modelo na sua própria infraestrutura. Nesta apostila, cada um desses eixos é tratado separadamente, com o número, a unidade, a comparação e o que não dá para concluir dele.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## Quem é cada modelo

O Qwen 4 Max é o modelo de ponta da Alibaba: fechado, no mercado desde 16 de novembro de 2026, vendido como API da Alibaba Cloud. Não há arquivo de pesos para baixar, não há licença de modelo para revisar e não há caminho de auto-hospedagem. A própria Alibaba não divulga o tamanho do modelo nem a contagem de parâmetros, informação que o Artificial Analitycs registra como não divulgada.

O Mistral 5 Flash é da Mistral e saiu em 17 de dezembro de 2026 com os pesos abertos, em preview. Ou seja: o arquivo dá para baixar. Ele foi criado em parceria com a NVIDIA, por meio da Nemotron Coalition, com pré-treino conjunto entre os times de pré-treino da Mistral e da Nemotron e pós-treino da Mistral, sobre a plataforma DSX AI Factory.

Essa diferença de filosofia não é detalhe de rodapé: ela define onde você pode rodar o modelo, o que você assina quando usa e o que acontece com seus dados. Um é um contrato de API; o outro é um arquivo que pode entrar na sua rede. Os dois têm também uma API hospedada própria, o que significa que dá para usar os dois por trás da mesma aplicação, sem hospedar nada.

Fonte: <https://mistral.ai/news/mistral-5/>

## O índice de inteligência: 39 contra 37

O Artificial Analysis Intelligence Index é uma nota única, composta por nove avaliações que misturam trabalho de conhecimento, programação, ciência e raciocínio geral: AA-Briefcase v1.1, AutomationBench-AA, Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf v1.1, HLE-Diamond, FrontierPhysics e Terminal-Bench-Science 0.1. Nessa versão v5.1, o Qwen 4 Max marca 39 e o Mistral 5 Flash marca 37, dois pontos de distância.

O que esses números significam depende da turma com que cada um é comparado, e as turmas são diferentes. O Mistral 5 Flash aparece em 3º entre 16 modelos de pesos abertos com mais de 150 bilhões de parâmetros, muito acima da mediana de 29 dessa classe. O Qwen 4 Max aparece em 36º entre 62 modelos na sua classe de preço, a de blended acima de 1 dólar por milhão de tokens, classe cuja mediana é 43: nessa turma, ele está abaixo da mediana.

Por isso a distância de dois pontos é frágil como critério de compra. A nota não mede o tamanho máximo da resposta que você consegue numa chamada, não mede o que o modelo aceita como entrada e não mede o custo no seu volume real de uso. Ela compara modelos em turmas diferentes, com medianas diferentes, e dois pontos se movem com uma atualização de versão, o que vale lembrar principalmente porque um dos dois modelos está em preview.

Um cuidado de leitura: As duas notas não saem do mesmo ajuste de raciocínio. O Qwen 4 Max foi medido no esforço xhigh, que é o padrão dele; os 37 do Flash correspondem à variante de esforço máximo, enquanto o padrão do Flash é o alto. Ao comparar fatura, você está comparando duas linhas de base distintas.

Fonte: <https://artificialanalysis.ai/models/mistral-5-0-flash>

## O teto de saída: 65.536 contra 262.144 tokens

![Teto de saída: 65.536 tokens no Qwen 4 Max contra 262.144 no Mistral 5 Flash.](figuras/04-o-teto-de-saida-65-536-contra-262-144-to.png)

_Teto de saída: 65.536 tokens no Qwen 4 Max contra 262.144 no Mistral 5 Flash._

Token é a unidade com que o modelo conta o texto que ele lê e escreve. O teto de saída é o máximo de tokens que o modelo pode devolver em uma resposta única. Passou disso, a resposta acaba, por melhor que ela estivesse saindo. É um limite do produto, não do seu pedido.

A divergência maior entre os dois: o teto de saída do Qwen 4 Max é de 65.536 tokens, e o Mistral 5 Flash devolve até 262.144 tokens numa resposta só. Quatro vezes mais texto em uma chamada única. Na prática, um relatório inteiro cabe de um lado; do outro, você fatia o trabalho em partes.

Esse número é o que costuma travar um pipeline, e ele não aparece no índice de inteligência nem nas fichas do Artificial Analysis, do anúncio da Mistral ou da página do Hugging Face: os dois tetos vêm do comparativo que mediu os dois modelos lado a lado, e é a ele que se deve atribuir esses dois valores. Isso não os torna menos úteis, torna-os um dado para conferir no painel do provedor que você usar antes de desenhar a arquitetura em cima dele.

Imagine que você monta um gerador de documentação que pede um módulo inteiro por chamada. Com 65.536 tokens de teto, a unidade de trabalho é limitada pelo modelo, não pelo seu prompt: você precisa dividir, numerar as partes e depois costurar. Com 262.144, a mesma entrega pode sair de uma vez, e o custo aparece em outro lugar, na velocidade e no preço do token, não no trabalho de orquestração.

Fonte: <https://www.orcarouter.ai/pt/blog/mistral-5-vs-qwen-4-max>

## O que acontece quando o teto corta

Imagine um relatório de 80 mil tokens de saída. Um modelo travado em 65.536 não fecha essa tarefa de uma vez. Ele fatia em duas ou três chamadas, e cada uma precisa reler o contexto inteiro para começar. Se você já viu a resposta parar no meio, foi isso que aconteceu.

O problema vai além do trabalho extra de juntar as partes. Cada recomeço cobra tokens de entrada de novo, porque o contexto precisa ser reenviado, e as partes podem sair divergentes: termos que mudam de nome no meio do documento, decisões que a segunda chamada contradiz, código que repete uma função já escrita na primeira. Quanto mais partes, mais costura manual e mais chance de incoerência, e é por isso que um teto baixo vira custo de qualidade, não só de tempo.

Vale separar o que é fato do que é consequência esperada: o teto e o ato de fatiar são especificação e comportamento descrito no comparativo; a divergência entre partes é o risco que ele aponta, não uma medição de quantas vezes ela ocorre. A checagem é sua, no seu material, e é justamente o teste da última seção desta apostila.

- Geração de código numa chamada única: Um módulo completo, com vários arquivos, estoura o teto mais cedo do que um texto corrido do mesmo assunto.
- Texto longo: Relatórios, documentação técnica, roteiros e artigos que precisam fechar de uma vez.
- Síntese de um documento grande: A saída cresce junto com a entrada quando você pede cobertura completa em vez de resumo curto.
- Agentes que devolvem um arquivo estruturado numa só resposta: JSON, planilha ou artefato completo, onde a resposta truncada é um erro de parse, não um parágrafo faltando.
- Se o seu dia de trabalho é esse conjunto, dois pontos de índice viram detalhe na escolha.

Fonte: <https://www.orcarouter.ai/pt/blog/mistral-5-vs-qwen-4-max>

## Entradas, raciocínio e ferramentas: o que cada um aceita e entrega

O Qwen 4 Max lê texto, imagem e vídeo. O Mistral 5 Flash recebe texto e imagem, e os dois devolvem só texto. Se você trabalha com vídeo, essa capacidade pesa mais do que pontos de índice: é uma carta que o Flash não tem, e nenhuma nota de inteligência a substitui. Na prática, é mandar uma gravação de tela e pedir a reprodução de um bug, ou anexar um projeto e pedir a página correspondente.

As janelas de contexto são da mesma classe, mas não são iguais: o Artificial Analysis registra 984 mil tokens de contexto para o Qwen 4 Max e 1 milhão para o Mistral 5 Flash. Contexto é o que você consegue mandar para o modelo ler de uma vez; saída máxima é o que ele consegue devolver de uma vez. São dois limites diferentes, e um modelo pode ter contexto grande e teto de resposta pequeno, como é o caso do Qwen 4 Max.

Nos dois lados há saída estruturada e chamadas de ferramenta. O Qwen 4 Max traz busca na web pronta e orçamento de raciocínio ajustável; o Mistral 5 Flash traz chamada de funções, saídas estruturadas, agentes e conversas e completamento de prefixo. Antes de comparar fatura, olhe o padrão de raciocínio de cada um, porque é ele que faz a mesma pergunta custar coisas muito diferentes.

O Qwen 4 Max foi medido no esforço xhigh por padrão. O Mistral 5 Flash roda no alto por padrão, e os 37 dele são a linha do esforço máximo. Nenhuma das duas é a linha de base da outra: ao comparar preço por tarefa, você está comparando um modelo no ajuste mais pesado contra outro na linha de cima, com padrão diferente no uso comum.

- Qwen 4 Max: Entrada de texto, imagem e vídeo; saída de texto; contexto de 984 mil tokens; busca na web integrada; esforço de raciocínio padrão xhigh.
- Mistral 5 Flash: Entrada de texto e imagem; saída de texto; contexto de 1 milhão de tokens; completamento de prefixo; esforço padrão alto, com a nota 37 medida na variante de esforço máximo.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## Quanto custa: por token, por tarefa e por mês

Preço é onde a distância entre os dois cresce. A tabela separa os dois tanto na entrada quanto na saída, e a diferença é grande o bastante para moldar a arquitetura, não só o orçamento. Os valores abaixo estão em dólar por milhão de tokens.

Existe também o cache, que muda a conta de quem repete as mesmas perguntas todo dia: quando o modelo já processou um trecho de contexto, a releitura custa muito menos. No Mistral 5 Flash a entrada em cache cai para 0,025 dólar por milhão de tokens, um desconto de 88% na comparação com a entrada cheia. O Artificial Analysis registra desconto de cache de 95% no Qwen 4 Max, medido na própria tabela dele.

O dado que deve entrar num business case não é o preço por token isolado, e sim o custo por tarefa concluída: o Artificial Analysis calcula quanto custa rodar as avaliações do índice, somando entrada, cache, raciocínio e resposta. E o dado que entra no orçamento é a conta mensal do seu volume real, que aparece nos itens abaixo.

- Entrada, por milhão de tokens: Qwen 4 Max US$ 1,50; Mistral 5 Flash US$ 0,21.
- Saída, por milhão de tokens: Qwen 4 Max US$ 4,50; Mistral 5 Flash US$ 0,60.
- Entrada em cache: Mistral 5 Flash US$ 0,025 por milhão de tokens, desconto de 88%; desconto de cache registrado de 95% no Qwen 4 Max.
- Custo por tarefa do Intelligence Index: Qwen 4 Max US$ 3,72; Mistral 5 Flash US$ 0,99.
- Preço blended (mistura ponderada de entrada, cache e saída) por milhão de tokens: Qwen 4 Max US$ 0,80; Mistral 5 Flash US$ 0,12.
- Conta de um mês com 100 milhões de tokens de entrada e 20 milhões de saída, na tabela cheia: US$ 33 no Mistral 5 Flash contra US$ 240 no Qwen 4 Max.
- Mesma conta com 80% da entrada coberta por cache: US$ 18,20 no Flash contra US$ 126 no Qwen 4 Max, distância que continua perto de sete vezes, 6,9x.
- Os valores de conta mensal e de desconto com cache vêm do comparativo entre os dois modelos; as tabelas unitárias vêm das páginas do Artificial Analysis e do anúncio da Mistral.

Fonte: <https://artificialanalysis.ai/models/mistral-5-0-flash>

## Velocidade: primeiro token, saída por segundo e tempo por tarefa

Velocidade aparece em três medidas diferentes, e confundi-las é o erro mais comum na leitura de ficha. O tempo até o primeiro token de resposta é a espera antes de qualquer coisa aparecer. A velocidade de saída é o ritmo do texto depois que ele começa. O tempo por tarefa é quanto o modelo leva para terminar um trabalho inteiro, incluindo o raciocínio.

No Artificial Analysis, o Mistral 5 Flash registra 36,21 segundos até o primeiro token, 213 tokens por segundo de saída e 10,6 minutos por tarefa do índice, ocupando a 5ª posição entre 15 modelos em desempenho. O Qwen 4 Max registra 70,37 segundos até o primeiro token, 84 tokens por segundo e 23,7 minutos por tarefa, em 54º entre 62 na mesma régua, desempenho que a avaliação descreve como lenta por tarefa.

Outra medida que costuma passar despercebida é a verbosidade, ou seja, quantos tokens o modelo gasta para resolver uma tarefa. Na corrida do índice, o Qwen 4 Max gerou 120 mil tokens de saída por tarefa, contra uma mediana de 64,2 mil na sua classe, e usou 18,2 milhões de tokens de entrada. O Mistral 5 Flash gerou 135 mil de saída por tarefa, abaixo da mediana de 141 mil da sua classe, com 28,5 milhões de entrada. A razão entre saída e entrada é de 0,66% no Qwen e 0,475% no Flash.

O que isso significa na fatura: Um modelo prolixo pode gastar mais tokens por tarefa mesmo com o token mais barato, e um modelo com token caro pode custar menos que o previsto se resolver a tarefa com pouca saída. É por isso que o custo por tarefa concluída do Artificial Analysis existe, ele fecha a conta entre preço e volume, e é o número que você deve comparar, mantendo o recorte de que ele mede as tarefas do índice, não as suas.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## Implantar: pesos abertos, licença e hardware

![422,1 bilhões de parâmetros no total contra 24,1 bilhões ativos no Mistral 5 Flash.](figuras/09-implantar-pesos-abertos-licenca-e-hardwa.png)

_422,1 bilhões de parâmetros no total contra 24,1 bilhões ativos no Mistral 5 Flash._

Tem a parte de infraestrutura, que costuma pesar mais que a nota. O Mistral 5 Flash vem com os pesos abertos no Hugging Face e pode ser baixado. São 422,1 bilhões de parâmetros no total e 24,1 bilhões ativos, e a própria página o chama de versão de prévia. Parâmetros ativos é o que entra em cada cálculo: o modelo é grande no arquivo, mas só uma parte dele trabalha por token, o que explica como ele cabe em menos hardware do que um modelo denso equivalente.

A licença é a Mistral 5 Ecosystem Open-Weight License, um MIT modificado. Ela exige acordo separado para quem hospeda como serviço ou fatura mais de um bilhão de dólares por ano. Testes e benchmarks são permitidos, e o uso é gratuito para quem não se encaixa nas duas condições. Antes de expor o modelo para clientes, leia a licença: o gatilho está na venda de hospedagem de modelo ou no porte da empresa, e o uso interno não o aciona.

Para quem faz self-hosting, o comparativo registra que o checkpoint MXFP4 tem 258,31 GB, está sem restrição de acesso no Hugging Face, tem um fork do vLLM como implementação de referência e uma pegada sugerida de 8 placas H100, 4 placas H200, 2 placas B200 ou 2 placas B300. São números do comparativo, não uma especificação oficial da Mistral: confirme no repositório e no seu provedor de GPU antes de fechar orçamento.

Do outro lado, o Qwen 4 Max é API da Alibaba Cloud, sem arquivo para baixar e sem tamanho de modelo divulgado. Para uma equipe que precisa de residência de dados, de um checkpoint fixo ou de inferência local, a comparação termina aí: o Flash pode ser baixado e o Qwen 4 Max não. Para uma equipe que precisa de compreensão de vídeo e aceita uma API hospedada, o Qwen 4 Max tem a capacidade que falta ao Flash. E, como o Flash é preview, quem hospeda deve ficar de olho no nome do checkpoint, porque ele pode mudar.

- Onde baixar os pesos: Huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
- Uso imediato sem hospedar: API da Mistral ou OpenRouter, segundo o anúncio oficial.
- Gatilhos de acordo comercial na licença: Hospedar modelo como serviço ou fatura acima de um bilhão de dólares por ano.

```
huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
```

Fonte: <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview>

## Mistral 5 Nano e a frente de cyber

O anúncio de 17 de dezembro de 2026 trouxe dois modelos, os NemoChonks: o Flash e o Nano. O Mistral 5 Nano tem 95 bilhões de parâmetros, com 7 bilhões ativos, cerca de um décimo do tamanho médio de um modelo de fronteira, e roda em um único GPU NVIDIA Hopper. Em preview, o preço é de US$ 0,105 por milhão de tokens de entrada, US$ 0,0125 de entrada em cache e US$ 0,30 de saída. A Mistral afirma que ele supera o Mistral Large 4 rodando mais de 15 vezes mais rápido.

Esse é o outro eixo que um índice não mostra: tamanho e custo de hospedagem. Um modelo de fronteira clássico passa de 1 trilhão de parâmetros e exige cluster; o Nano foi desenhado para caber em uma GPU, o que muda a conta de quem precisa rodar dentro da própria rede ou do próprio VPC. No Artificial Analysis Intelligence Index, Flash e Nano ocupam 2 das 5 primeiras posições entre modelos de pesos abertos.

A frente em que a Mistral mais concentra o discurso é a de defesa cibernética. No Cyber Index do Artificial Analysis, o Flash tem a nota mais alta entre os modelos abertos e o Nano empata com o Kimi K3.1, um modelo 28 vezes maior. Os dois também aparecem com as taxas de recusa a tarefas maliciosas mais altas do setor, segundo o anúncio.

A justificativa é a assimetria: O atacante precisa de uma falha, o defensor precisa corrigir todas, e uma API fechada cria dependência externa, com provedor que pode mudar preço, restringir acesso geográfico ou suspender serviço. Com pesos abertos, a defesa de fronteira pode rodar inteiramente na própria infraestrutura. O mesmo raciocínio vale para dados sensíveis: a Mistral cita chip design e modelos CAD proprietários como domínios em que o trabalho não pode sair da rede interna.

Há um contraponto que o próprio anúncio coloca: as capacidades de cyber são de dois gumes, porque a habilidade de achar e corrigir uma vulnerabilidade é a mesma de explorá-la. Por isso, trabalho ofensivo legítimo, como red teaming e teste de invasão, fica restrito a parceiros verificados por um programa com processo de conhecimento do cliente. Planejar cyberdefesa com esses modelos é liberado; operar ofensiva exige passar pelo processo.

Fonte: <https://mistral.ai/news/mistral-5/>

## O Qwen Code e os canais de acesso ao Qwen 4 Max

O Qwen 4 Max chegou ao mercado em 16 de novembro de 2026 e foi integrado ao Qwen Code na semana do update de 19 de novembro, que cobriu três versões estáveis, da v0.27.3 à v0.28.0. O modelo está disponível via Model Studio (Bailian), QwenCloud, assinatura Qwen ou outro canal, e é descrito como voltado a raciocínio complexo, programação e tarefas agênticas, aceitando texto, imagem e vídeo.

No Qwen Code, a profundidade de raciocínio vem em três níveis, low, high e xhigh, com padrão no high, e dá para desligar o raciocínio. Repare que esse é o padrão da ferramenta, não o ajuste com que o Artificial Analysis mediu o modelo, que foi o xhigh: ao comparar custo com o Mistral 5 Flash, verifique em qual esforço você está rodando.

Nos canais Model Studio (Bailian) e QwenCloud existem dois ajustes de economia de tokens: a retenção de cache pode passar do padrão de 5 minutos para 1 hora, e o nível de detalhe de imagem pode ser reduzido. Cache que expira rápido é dinheiro jogado fora em trabalho que relê o mesmo repositório a cada minuto.

Duas novidades de fluxo de trabalho interessam a quem usa vários agentes ao mesmo tempo. Sessões novas em um workspace Git confiável trabalham por padrão no próprio worktree, outra cópia de trabalho do mesmo repositório, com histórico de commits compartilhado e arquivos separados —, então várias sessões editam cópias próprias sem sobrescrever o que está na sua mão, e no fim você transforma em branch regular ou devolve para o diretório original. Para não usar isso, defina worktree.defaultForNewSessions como false.

Há ainda a saída de resultados para Feishu, WeCom e DingTalk por webhook: você adiciona um bot personalizado ao grupo, cola a URL do webhook no Web Shell e notificações e resultados de tarefas agendadas chegam lá como mensagens em Markdown. Essa conexão envia em um só sentido e não recebe mensagens do grupo, para conversar com o agente no grupo, use o tipo de conexão de bot já existente.

Dois pontos de segurança merecem destaque. A atualização do update corrige o modo AUTO, que tratava uma resposta vaga como se fosse um sim e autoaprovava operações perigosas: agora excluir resultados, descartar mudanças e reescrever histórico compartilhado só passam com pedido explícito. E o Web Shell pode ser aberto de outra máquina sobre HTTP simples, o que expõe a sessão em rede não criptografada, mantenha isso em rede local ou túnel próprio.

- Atualizar o Qwen Code para a versão com o Qwen4-Max, copiado exatamente como publicado: npm i @qwen-code/qwen-code@latest -g
- Ajuste de economia nos canais Bailian e QwenCloud: retenção de cache de 5 minutos (padrão) para 1 hora e redução do detalhe de imagem.
- Controle de paralelismo: Worktree.defaultForNewSessions como false faz as sessões novas trabalharem direto no branch atual.

```
npm i @qwen-code/qwen-code@latest -g
```

Fonte: <https://qwenlm.github.io/qwen-code-docs/en/blog/updates/weekly-update-2026-11-19/>

## Como funciona na prática

Imagine que você tem uma aplicação que faz três coisas: entende gravações de tela para reproduzir bugs, escreve módulos completos de código e resume documentos longos para a equipe. Esse mix é o caso em que escolher um único modelo é o erro, e a escolha se resolve por tarefa, não por ranking.

Nesse cenário, o roteamento deixa de ser palpite e passa a seguir dois critérios objetivos que você pode medir. Tudo que depende de vídeo na entrada vai para o Qwen 4 Max, porque o Mistral 5 Flash não aceita vídeo. Qualquer resposta que precise passar de 65.536 tokens de saída vai para o Mistral 5 Flash, porque o Qwen 4 Max não fecha esse trabalho numa chamada só, a nenhum preço. O que sobra, o miolo de chat, extração e tarefas curtas, é território dos dois, e aí decidem preço por tarefa e velocidade.

O passo seguinte é medir a divisão real do tráfego, e não a divisão imaginada. Se a maior parte das suas chamadas termina dentro de 65.536 tokens e a qualidade do Flash é suficiente, a economia no preço por token e no custo por tarefa é o número maior da decisão. Se boa parte dos trabalhos precisa de vídeo ou exige o raciocínio mais pesado, o Qwen 4 Max ganha nesses trechos e você paga por eles apenas onde eles importam.

Um detalhe de arquitetura que o comparativo destaca: os dois podem ficar atrás da mesma aplicação como APIs hospedadas, sem que ninguém hospede pesos. Nesse meio-termo, o critério deixa de ser infraestrutura e passa a ser preço por tarefa, velocidade e modalidades. E, como um dos modelos está em preview e os dois têm preço recém-definido, essa divisão precisa ser remediada antes de virar contrato.

Fonte: <https://www.orcarouter.ai/pt/blog/mistral-5-vs-qwen-4-max>

## Linha do tempo

![16/11/2026 Qwen 4 Max, 19/11/2026 integração no Qwen Code e 17/12/2026 Mistral 5 Flash.](figuras/13-linha-do-tempo.png)

_16/11/2026 Qwen 4 Max, 19/11/2026 integração no Qwen Code e 17/12/2026 Mistral 5 Flash._

Os dois modelos têm quase exatamente um mês de diferença, e o calendário explica parte do que você lê nas tabelas: um chegou como produto estabelecido de um provedor fechado, o outro como prévia de um lançamento aberto construído com um parceiro de hardware.

- 16 de novembro de 2026: lançamento oficial do Qwen 4 Max, modelo proprietário da Alibaba, disponível por API de um provedor, a Alibaba Cloud.
- 19 de novembro de 2026: update semanal do Qwen Code anuncia a integração do Qwen4-Max, cobrindo as versões estáveis v0.27.3 a v0.28.0, com sessões em worktree próprio e envio de resultados a grupos.
- 17 de dezembro de 2026: a Mistral anuncia em preview o Mistral 5 Nano e o Mistral 5 Flash, os NemoChonks, com pesos no Hugging Face, uso via OpenRouter e plataforma da Mistral e a tabela de preços de preview.
- 18 de dezembro de 2026: data de leitura das tabelas de catálogo e preços citadas no comparativo entre os dois modelos.
- 19 de dezembro de 2026: os valores do índice nesta apostila correspondem ao Artificial Analysis Intelligence Index v5.1, que incorpora nove avaliações.

Fonte: <https://mistral.ai/news/mistral-5/>

## Quem ganha e quem perde

Nenhum dos dois está errado: Eles foram feitos para cortes diferentes. A leitura correta de uma comparação como essa não é descobrir o melhor modelo, e sim descobrir se o seu trabalho está na faixa em que cada um é a escolha óbvia.

Para quem vive de resposta longa, volume e hospedagem própria, o Mistral 5 Flash resolve três problemas de uma vez: devolve até 262.144 tokens numa chamada, tem o token mais barato dos dois em entrada e saída e vem com pesos que podem entrar na sua rede. Ele abre mão da entrada de vídeo e, na régua agregada, de dois pontos de índice.

Para quem precisa de vídeo na entrada e de raciocínio pesado em tarefas pontuais, o Qwen 4 Max é o caminho: aceita texto, imagem e vídeo, traz busca na web integrada, chega a 39 no índice e roda sobre uma API gerenciada, sem arquivo para manter. Paga-se por isso em preço por token, em minutos por tarefa e na impossibilidade de baixar o modelo.

E há quem perde nas duas pontas: Quem espera de um índice único a resposta sobre custo, velocidade e limite de resposta. Uma nota agregada não vê o teto de saída, não vê a modalidade de entrada, não vê a sua conta mensal e compara classes diferentes com medianas diferentes. Quem decide por índice compra um número; quem decide pela tarefa compra uma capacidade.

Fonte: <https://www.orcarouter.ai/pt/blog/mistral-5-vs-qwen-4-max>

## O que ainda não se sabe

Antes de comprometer um caminho de produção, separe três coisas: o que está em ficha oficial, o que vem de avaliação independente e o que é relatório de terceiro. Nesta comparação, os tetos de saída de 65.536 e 262.144 tokens aparecem no comparativo entre os dois modelos e não constam das páginas do Artificial Analysis, do anúncio da Mistral nem da página do Hugging Face, são o tipo de especificação que você confere no painel do provedor que for usar, porque é o número em cima do qual o pipeline vai ser desenhado.

O Mistral 5 Flash é uma prévia, com a Mistral dizendo que mais melhorias virão. Isso tem consequência prática: a nota no índice, o preço e o nome do checkpoint podem mudar, e quem hospeda o modelo fica com versões se movendo embaixo do próprio serviço. O preço de preview é o preço publicado em 17 de dezembro de 2026, não uma tabela de contrato.

As capacidades que mais aparecem no anúncio da Mistral vêm de avaliações internas ou privadas, o conjunto de programação derivado do monorepo, o benchmark de 301 tarefas multi-turno, o benchmark interno de planilhas, o AA-Briefcase privado e o Agentic CAD-QA. A própria Mistral admite que os benchmarks agênticos públicos saturam rápido e capturam só parte desse trabalho, e é justamente por isso que criou as avaliações próprias: são medições úteis, mas feitas pela casa que publica o resultado.

Sobre o tamanho do Qwen 4 Max, a Alibaba não divulga contagem de parâmetros. Circula em relatórios de terceiros um número em torno de 2,4 trilhões, que deve ser tratado como relatório, não como especificação. E as notas do índice não são definitivas: um dos modelos está em preview e o índice ganhou versão, então refaça a comparação antes de publicar uma decisão com base em 39 e 37.

- Confira no painel do provedor o teto de saída real da sua rota: 65.536 no Qwen 4 Max e 262.144 no Mistral 5 Flash são valores citados pelo comparativo, não pelas fichas do avaliador nem pelas páginas oficiais.
- Modelo em preview: A página do Hugging Face chama o Mistral 5 Flash de versão de prévia, e o anúncio diz que mais melhorias virão. Guarde o nome exato do checkpoint se você hospeda.
- Padrões de raciocínio diferentes: O Qwen 4 Max é medido no xhigh, e o 37 do Flash é a linha do esforço máximo com padrão no alto. Comparar fatura sem alinhar esse ajuste é comparar coisas distintas.
- Benchmarks internos ou privados da Mistral: leitura com o recorte de origem, inclusive a admissão da casa de que os índices públicos saturam rápido.
- Números de terceiros sobre o Qwen 4 Max: Cerca de 2,4 trilhões de parâmetros não é especificação divulgada pela Alibaba.
- Pontos fracos registrados para o Qwen 4 Max: FrontierPhysics com 2,5%, ATLAS-Finance-AA com 5,3% e Harvey LAB-AA v1.1 com 9,4% são as notas mais baixas listadas na ficha.
- Licença: O uso comercial é permitido com restrições sob a Mistral 5 Ecosystem Open-Weight License, com acordo separado para hospedagem como serviço ou receita anual acima de US$ 1 bilhão.
- Segurança no Qwen Code: O modo AUTO já tratou resposta vaga como aprovação; hoje excluir resultados, descartar mudanças e reescrever histórico compartilhado exige pedido explícito. E o Web Shell acessível por HTTP simples de outra máquina não é canal para rede pública.
- Revista humana continua no circuito: Nenhum dos dois modelos substitui a checagem do que ele escreveu sobre código, números e decisões de projeto antes de virar entrega.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## O que você pode fazer

A decisão deixa de ser do ranking e passa a ser da sua tarefa, mas só depois de um teste simples que leva poucos minutos e não exige nenhuma conta nova.

1. Escolha o maior trabalho real que você tem hoje, um módulo de código, um relatório, uma síntese longa, e peça tudo de uma vez, sem avisar o modelo sobre limites. Resultado esperado: uma resposta completa ou um corte no meio do texto.
2. Conte quantas vezes a IA precisou recomeçar para terminar. Mais de uma recomeço significa que um teto estava fatiando a sua entrega, e nenhum ranking mostra isso.
3. Some os tokens de saída e de entrada dessa tentativa no contador que o seu provedor mostra. Resultado esperado: um número real de tokens por tarefa, que é o que entra no cálculo de custo, em vez de uma estimativa.
4. Calcule sua conta mensal com os preços publicados: multiplique seu volume de entrada por 1,50 e o de saída por 4,50 no Qwen 4 Max; entrada por 0,21 e saída por 0,60 no Mistral 5 Flash, tudo por milhão de tokens. Resultado esperado: duas faturas para comparar, na referência de 100 milhões de entrada e 20 milhões de saída, que dá US$ 33 contra US$ 240 na tabela cheia.
5. Se você repete o mesmo contexto, ative e meça o cache: no Qwen Code, aumente a retenção de 5 minutos para 1 hora nos canais Bailian e QwenCloud e reduza o detalhe de imagem. Resultado esperado: queda na linha de entrada, já que a entrada em cache custa US$ 0,025 por milhão no Flash.
6. Mande um vídeo ou uma gravação de tela para os dois. Resultado esperado: o Qwen 4 Max interpreta; o Mistral 5 Flash não aceita vídeo, e isso elimina ele para essa fila de trabalho.
7. Se hospedagem é uma opção real para você, leia a licença antes de qualquer teste de escala: a Mistral 5 Ecosystem Open-Weight License exige acordo separado para quem hospeda como serviço ou fatura acima de US$ 1 bilhão por ano. Resultado esperado: a certeza de que o seu uso é gratuito ou a necessidade de negociar.
8. Antes de fechar produção, refaça sua própria avaliação e releia as tabelas de preço e de índice, porque um dos modelos está em preview e as notas mudam de versão.

Fonte: <https://www.orcarouter.ai/pt/blog/mistral-5-vs-qwen-4-max>

## Glossário

- Token: Unidade com que o modelo conta o texto que lê e escreve; o preço e os limites são sempre medidos em tokens, não em palavras.
- Teto de saída: Máximo de tokens que o modelo pode devolver em uma única resposta. Passou disso, a resposta termina, mesmo que estivesse correta.
- Janela de contexto: Quanto texto o modelo consegue levar em conta de uma vez na entrada. É diferente do teto de saída: dá para ter contexto grande e resposta curta.
- Artificial Analysis Intelligence Index: Nota única composta por nove avaliações de conhecimento, programação, ciência e raciocínio, calculada por um avaliador independente que roda todos os modelos do mesmo jeito.
- Esforço de raciocínio: Ajuste que define quanto o modelo pensa antes de responder. Aparece aqui como low, high e xhigh, e cada produto tem o seu padrão.
- Parâmetros: Os números ajustados no treinamento de um modelo. Parâmetros ativos são os que trabalham para gerar cada token, e um modelo pode ser grande no total e pequeno no ativo.
- Pesos abertos: Arquivos com os parâmetros do modelo disponíveis para download, permitindo rodar o modelo na sua própria máquina ou rede.
- MIT modificado: Base de licença permissiva do MIT com condições extras; aqui, a condição é acordo separado para hospedagem como serviço ou receita anual acima de US$ 1 bilhão.
- Cache de prompt: Mecanismo que cobra mais barato pela parte do contexto que o modelo já processou antes. Útil quando você repete as mesmas perguntas o dia todo.
- Retenção de cache: Por quanto tempo o trecho processado fica guardado e continua barato. No Qwen Code pode passar de 5 minutos para 1 hora.
- Tokens por segundo (tok/s): Velocidade de escrita do modelo depois que a resposta começa.
- Tempo até o primeiro token: Quanto você espera antes de ver qualquer coisa. Afeta a sensação de resposta, não o tempo total.
- Custo por tarefa: Quanto custa concluir uma tarefa do índice, somando entrada, cache, raciocínio e resposta. É o número que entra num business case.
- Preço blended: Preço médio ponderado de entrada, cache e saída, usado para comparar modelos numa mesma faixa de custo.
- Worktree: Outra cópia de trabalho do mesmo repositório Git, com histórico compartilhado e arquivos separados, usada para rodar várias sessões em paralelo sem sobrescrever nada.
- Win rate: Porcentagem de vezes em que um modelo foi avaliado como melhor que o concorrente em comparação às cegas.
- Preview: Versão liberada para teste e implantação antes do lançamento definitivo, com preço e desempenho sujeitos a mudança.
- Raciocínio agêntico: Uso do modelo em várias etapas, chamando ferramentas e corrigindo o próprio caminho até fechar a tarefa, em vez de responder de uma vez.

Fonte: <https://artificialanalysis.ai/models/mistral-5-0-flash>

## Para onde ir depois

O caminho seguinte é transformar o que você leu em duas rotinas: um teste de teto de saída no seu próprio trabalho e um painel onde preço e velocidade apareçam por tarefa, não por tabela. A partir daí, a escolha entre os dois deixa de ser opinativa.

- Rode no seu próximo trabalho grande o teste de recomeço descrito acima e anote o resultado como critério fixo de escolha de modelo.
- Monte uma planilha com três colunas por tarefa: tokens de entrada, tokens de saída e chamadas necessárias para fechar. Aultiply pelos preços de 1,50 e 4,50 para o Qwen 4 Max e de 0,21 e 0,60 para o Mistral 5 Flash, por milhão de tokens.
- Separe sua fila de trabalho em três caixas, precisa de vídeo, precisa de mais de 65.536 tokens de saída, ou aceita qualquer um dos dois, e roteie cada caixa para um modelo.
- Se você hospeda, teste a pegada de hardware antes de prometer capacidade: o arquivo citado é o checkpoint MXFP4 de 258,31 GB, com serving sugerido em 8 H100, 4 H200, 2 B200 ou 2 B300.
- Se você usa Qwen Code, atualize com npm i @qwen-code/qwen-code@latest -g, revise as permissões do modo AUTO e confirme que o Web Shell não está exposto em HTTP simples numa rede compartilhada.
- Considere o Mistral 5 Nano para tarefas que não exigem a janela grande: 95 bilhões de parâmetros com 7 bilhões ativos, rodando em um único GPU Hopper, a US$ 0,105 de entrada e US$ 0,30 de saída por milhão de tokens.
- Refaça a comparação de preço e índice antes de firmar produção, porque os preços são novos e um dos modelos está em preview.
- Consulte as fichas do avaliador e os anúncios oficiais para acompanhar mudanças de nota e de versão nos dois modelos.

Fonte: <https://artificialanalysis.ai/models/qwen4-max>

## Além do vídeo

- Na avaliação interna de programação da Mistral, feita com 200 PRs mesclados do próprio monorepo e mantida fora do treino, os modelos foram de 6% resolvidos no Devstral 2 para 60% no Mistral Large 4 em outubro e 77% no Mistral 5 Flash.
- No benchmark interno com 301 tarefas multi-turno, avaliado por rubrica rígida, o Mistral 5 Flash marca 45 pontos percentuais acima do Mistral Large 4, supera os modelos mais recentes da DeepSeek e da Kimi e se aproxima de modelos fechados de fronteira.
- Avaliação cega da Surge AI em programação agêntica: taxa de vitória de 68% contra o Kimi K3.1 e 64% contra o DeepSeek-Flash-4.1-1214.
- No FrontierCode 2.0 o Flash fica competitivo com os pares de pesos abertos; na avaliação interna de frontend, com 100 tarefas em 12 linguagens e juiz agêntico, supera Kimi K3.1 Pro e Claude Haiku 5.5 e fica a cerca de 2 pontos do DeepSeek-V4.1-Flash-1012, enquanto o Nano praticamente empata com o Claude Haiku 5.5 por uma fração do preço.
- No CritPt v2, subconjunto difícil, o Flash é o melhor modelo aberto e marca acima do Claude Fable 5.1.
- No benchmark CVDP da NVIDIA, de design e verificação de RTL, o Flash supera o DeepSeek V4.1, fica a dois pontos do Kimi K3.1 e a cerca de cinco pontos de Gemini 4 Neon e Opus 5.5.
- No Agentic CAD-QA, avaliação interna de inspeção de CAD e raciocínio geométrico, Flash e Nano superam DeepSeek V4.1, Kimi K3.1 e o fechado Opus 5.5, ficando a dois pontos do Gemini 4 Neon.
- No trabalho de conhecimento, o Flash rivaliza com o Gemini 4 Neon na avaliação privada AA-Briefcase e com o Claude Fable 5.2 no GDP.pdf; no benchmark interno de planilhas, os dois ficam na fronteira de código aberto, parecidos com o Kimi-K3.1 e logo atrás do GPT 6.1-Sol.
- As contribuições semanais da equipe no monorepo da Mistral cresceram mais de 5 vezes só em novembro.
- A Mistral afirma ter lançado o Mistral 5 dez semanas depois do Mistral Large 4.
- Os modelos foram criados na plataforma DSX AI Factory, e a Mistral posiciona o Mistral Forge para empresas que precisam treinar modelos próprios com sua própria propriedade intelectual e dados sensíveis.
- O Nano é apresentado como herdeiro do Mistral 7B, o modelo que há três anos provou que um modelo pequeno podia render acima do seu peso.
