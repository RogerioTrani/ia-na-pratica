# Opus 5.6 no topo do índice sem subir o preço

_2026-12-30 · noticia_

O Claude Opus 5.6 assumiu o primeiro lugar do Intelligence Index da Artificial Analysis com 65 pontos, sem mudança nenhuma na tabela de preço da Anthropic: a economia aparece no custo por tarefa concluída, $3,35 no nível xhigh contra $32,63 do Fable 5.2. Esta apostila destrincha o anúncio de 21 de dezembro de 2026, prova por prova, nível de esforço por nível de esforço, e mostra onde a geração nova perde terreno, no trabalho de conhecimento com agente, e onde avança mas ainda fica atrás do GPT-6.3 Astra, na ciência de terminal. Você vai entender o que é custo por tarefa e como ler os números de alucinação e precisão do AA-Omniscience sem se enganar. No fim, sai com um procedimento pronto para escolher o modelo tarefa por tarefa: qual nível de esforço usar, onde cada um roda, quanto custa e o que conferir antes de confiar no resultado.

## O fato

A Anthropic lançou em 21 de dezembro de 2026 o Claude Opus 5.6 e o Claude Sonnet 5.6. No mesmo dia, a Artificial Analysis, casa independente que compara modelos por desempenho e por custo, colocou o Opus 5.6 no primeiro lugar do seu Intelligence Index. No nível de esforço máximo, o modelo marca 65 pontos: três acima do Fable 5.2, líder até então, e dez acima do Opus 5.5, antecessor da própria Anthropic.

O preço por token não mudou. O Opus 5.6 continua a $4 por milhão de tokens de entrada e $20 por milhão na saída, e o Sonnet 5.6 segue em $2 e $10, exatamente os valores da geração 5.5. O que mudou foi o caminho até o resultado.

A Artificial Analysis mede, além do preço de tabela, o custo por tarefa concluída: quanto o modelo realmente gasta para entregar um trabalho pronto. Nesse segundo número o Opus 5.6 no nível xhigh fica em $3,35, contra $32,63 do Fable 5.2 no máximo, com inteligência equivalente entre os dois. É aí que a troca de líder acontece.

A vantagem, portanto, não vem da etiqueta de preço e sim do volume de texto que o modelo deixa de gerar para fechar cada tarefa. Menos tokens de saída por tarefa significa conta menor no fim do mês com a mesma tabela unitária.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## Por que isso importa

Uma conta de IA em produção tem duas linhas que costumam ser confundidas. A primeira é o preço por milhão de tokens, a tabela que a fabricante publica e que vale para qualquer uso. A segunda é o custo por tarefa concluída, medida da Artificial Analysis. A casa o calcula como média ponderada: pega o custo de cada avaliação, somando preço dos tokens de entrada, de acerto de cache, de escrita de cache, de raciocínio e de resposta, divide pelo número de tarefas daquela avaliação e pondera pelo peso dela no índice.

Essa segunda linha pesa muito quando o uso é agentic. Um agente não responde uma vez só: ele lê arquivos, chama ferramentas, interpreta o resultado, erra e refaz. Cada volta dessa consome tokens de entrada e, principalmente, tokens de saída, que são os mais caros da tabela. Um modelo que escreve o triplo de texto para chegar ao mesmo entregável cobra o triplo, mesmo com preço unitário idêntico.

Imagine que duas equipes fazem a mesma migração de código com dois modelos da mesma faixa de preço. O primeiro devolve um plano longo, reescreve trechos inteiros e repete raciocínio a cada passo. O segundo entrega a mesma mudança com bem menos texto por volta. Na fatura, as duas equipes pagam o mesmo preço por token e valores muito diferentes pelo trabalho.

Por isso o anúncio de 21 de dezembro mexe no extrato sem mexer na tabela: a economia declarada pela Artificial Analysis vem de usar menos tokens por tarefa, não de preço menor. E por isso também o número tem fronteira: o custo por tarefa medido pela casa vale para as nove avaliações do índice, rodadas nas condições da casa, e não para a sua fila de tarefas.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## O topo do índice e a escala de esforço

O Intelligence Index é um índice composto: Reúne nove avaliações difíceis para dar uma medida única de capacidade em trabalho de conhecimento, código, ciência e conhecimento geral. Na v5.1.1 entram AA-Briefcase v1.1, AutomationBench-AA v1.5, Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf v1.1, HLE-Diamond, FrontierPhysics e Terminal-Bench-Science 0.1. As quatro categorias pesam igual, 25% cada uma, e os pesos por avaliação variam: AA-Briefcase e FrontierCode levam 15% cada, Terminal-Bench 4.1, Terminal-Bench-Science e HLE-Diamond ficam entre 10% e 15%, AutomationBench e GDP.pdf, 5%.

O número do topo é 65, para o Opus 5.6 no esforço máximo. São três pontos acima do Fable 5.2, que era o líder, e dez acima do Opus 5.5. No nível xhigh, o Opus 5.6 marca 62 e empata com o Fable 5.2 no máximo, que também fecha em 62; nesse mesmo xhigh, a casa registra o Opus 5.6 um ponto acima do GPT-6.3 Astra no máximo, com menos da metade do custo por tarefa.

O resto da história vem da escala de esforço, o controle de quanto o modelo processa antes de responder. São cinco níveis: low, medium, high, xhigh e max. As notas publicadas no changelog para o Opus 5.6 são 65 no max, 62 no xhigh, 61 no high, 59 no medium e 59 no low. Compare com a geração anterior: o Opus 5.6 no modo baixo chega a 59, e o Opus 5.5 no modo máximo parava em 55. A configuração mais barata do modelo novo entrega mais intelligence do que a configuração mais cara do modelo antigo.

Isso muda a forma de comprar inteligência: Em vez de escolher só o modelo, você escolhe modelo e nível de esforço, e o preço por tarefa acompanha essa escolha. As corridas do índice rodaram nos cinco níveis, com o fallback padrão da Anthropic ativado, então as notas correspondem a essa configuração. E o recorte importa: o Opus 5.6 lidera apenas 3 das 9 avaliações, então um índice alto não quer dizer vitória em cada prova.

Fonte: <https://artificialanalysis.ai/changelog>

## O custo por tarefa concluída

O custo por tarefa é a métrica em que a troca de líder fica visível. A Artificial Analysis mede essa linha em dólar, como média ponderada dos cinco tipos de token envolvida em cada avaliação do índice, e publica o resultado por modelo e por nível de esforço.

O mecanismo aparece na própria página do índice, que traz uma coluna de tokens de saída por tarefa, separando tokens de raciocínio de tokens de resposta. Quanto menos texto o modelo produz para fechar a tarefa, menor o custo, porque o preço de saída é o mais alto da tabela. Na página, o modelo que menos tokens de saída usa para rodar o índice inteiro é o GPT-6.3 Astra no nível low, com 3,29 milhões. É essa variável, e não o preço unitário, que explica a distância entre $3,35 e $32,63.

A casa desenha o resultado como uma fronteira entre inteligência e custo: os cinco níveis de esforço do Opus 5.6 aparecem todos sobre a fronteira Intelligence vs Cost per Task, o que significa que não há outro modelo que entregue mais inteligência pelo mesmo custo em cada um desses pontos. Fronteira, aqui, quer dizer o conjunto de opções eficientes: se um modelo está fora dela, existe outro que faz mais por menos.

- $3,35: custo por tarefa do Opus 5.6 no nível xhigh, contra $32,63 do Fable 5.2 no máximo. Os dois empatam em inteligência no índice, e a distância é de cerca de dez vezes no custo por resultado entregue. Não vale para a sua tarefa específica: é média das nove avaliações, nas condições da casa.
- $1,42: custo por tarefa do Opus 5.6 no nível low, contra $12,22 do Opus 5.5 no máximo. Nesse ponto, o modelo novo fica quatro pontos acima no índice gastando cerca de 12% do custo do antecessor no topo.
- $2,80: custo por tarefa do Sonnet 5.6 no xhigh, contra $12,22 do Opus 5.5 no máximo, com dois pontos a mais de índice e cerca de 23% do custo.
- $1,40: custo por tarefa do Sonnet 5.6 no nível high, com 54 pontos de índice, posição que a Artificial Analysis coloca na fronteira de custo e desempenho.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## As três vitórias em terreno de agente

![Notas do Opus 5.6 e do concorrente nas 3 avaliações do índice que ele lidera.](figuras/05-as-tres-vitorias-em-terreno-de-agente.png)

_Notas do Opus 5.6 e do concorrente nas 3 avaliações do índice que ele lidera._

O Opus 5.6 lidera 3 das 9 avaliações do Intelligence Index, e as três são de trabalho com agente. No Terminal-Bench 4.1, de tarefas executadas na linha de comando, chega a 73%, contra 68% do Kimi K3.1 Pro. No FrontierCode-AA 2.0, código difícil em repositório de código aberto, faz 51%, contra 49% do Claude Fable 5.2. No AutomationBench-AA, automação de rotina em software por assinatura, marca 92%, acima dos 89% do Gemini 4 Neon. As outras seis avaliações fecham o índice e o placar fica dividido entre concorrentes.

O Terminal-Bench 4.1 são 66 tarefas, três repetições cada uma, com correção por suíte de testes e pontuação em pass@1: conta o acerto na primeira tentativa, agregado nas repetições. Uma das tarefas descritas na metodologia pede migrar uma API de comércio eletrônico de MySQL para PostgreSQL sem downtime, com tráfego de clientes rodando durante a troca, prazo de 28.800 segundos e latência p95 de cada endpoint presa perto da linha de base. É o tipo de trabalho em que o modelo opera o terminal sozinho, por horas.

O AutomationBench-AA, listado em v1.5, é a corrida da Artificial Analysis sobre um benchmark da Zapier: 100 tarefas de fluxo de trabalho em SaaS, três repetições, resolvidas por ferramentas de REST API sobre apps simulados. A nota tem dente: qualquer violação de guardrail zera a tarefa, então um agente que escreve onde não devia ou altera um valor que não devia recebe zero mesmo tendo acertado o resto. No índice, essa avaliação pesa 5%.

O FrontierCode-AA 2.0 cobre 132 itens de mudança de código em repositórios abertos, com suíte de testes e um juiz de rubrica; falhar qualquer checagem bloqueante dá nota zero. É a avaliação de maior peso na categoria de código, 15%, e a vitória de 51% sobre 49% do Fable 5.2 é estreita o bastante para não ser lida como diferença de qualidade em qualquer repositório.

Fonte: <https://artificialanalysis.ai/methodology/intelligence-benchmarking>

## Os ganhos sobre o Opus 5.5

O salto mais visível é contra o antecessor no esforço máximo, medido na v5.1. No FrontierPhysics, prova de pesquisa em física criada pela BenchFlow, o Opus 5.6 marca 34%, dez pontos acima dos 24% do Opus 5.5. No Terminal-Bench-Science, ciência na linha de comando, são 78%, alta de 19 pontos sobre os 59% do antecessor. No Terminal-Bench 4.1, o resultado é 73%, 14 pontos acima dos mesmos 59%. No AutomationBench-AA, a marca vai a 92% contra 65%, alta de 27 pontos.

Essas quatro barras contam a mesma coisa de quatro lados: a geração nova ganhou mais onde o modelo precisa operar ferramentas e sustentar uma tarefa longa, e não onde ele precisa só responder certo a uma pergunta isolada. É coerente com o custo por tarefa cair junto: o modelo chega ao resultado com menos voltas e menos texto.

A liderança, porém, não é geral. No Terminal-Bench-Science, o Opus 5.6 fica atrás do GPT-6.3 Astra, que marca 83%, e o GPT-6.3 Astra continua na frente também no FrontierPhysics. Traduzindo o recorte: para pesquisa em física e para trabalho científico no terminal, a nota da casa ainda aponta outro modelo no topo, e o FrontierPhysics é prova de resultado de agente avaliado por rubrica, não de acerto objetivo simples.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## Sonnet 5.6, a linha de volume

O Sonnet 5.6 é o modelo de uso intensivo, aquele que muita equipe deixa rodando o dia inteiro em correção de bugs, redação de relatórios e preenchimento de formulários, nas descrições da própria Anthropic. No Intelligence Index, o Sonnet 5.6 no esforço máximo marca 59 pontos, sete acima do Sonnet 5.5. As notas por nível publicadas pela casa são 59 no max, 57 no xhigh, 54 no high, 49 no medium e 46 no low.

Na curva de custo e desempenho, o ponto forte é o intermediário: o Sonnet 5.6 (high) fica em 54 de índice por $1,40 de custo por tarefa e aparece na fronteira. No xhigh, o custo por tarefa é $2,80, contra $12,22 do Opus 5.5 no máximo, que fica dois pontos abaixo dele no índice.

A casa também registra onde o Sonnet 5.6 não é a melhor escolha: nos níveis baixos de esforço ele fica ofuscado pelo GPT-6.2 Sol, e nos níveis altos é ofuscado pelo próprio Opus 5.6. Ou seja, a linha de volume tem um intervalo de trabalho onde é imbatível em preço por resultado, e fora dele existem alternativas melhores na medição da Artificial Analysis.

Na tabela, o Sonnet 5.6 fica em $2 por milhão de tokens de entrada e $10 na saída, com cache de leitura a $0,10 e cache de escrita a $2,50. Ele virou o modelo padrão do plano gratuito do Claude, o que coloca essa faixa de desempenho na mão de quem não paga nada.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## Código em agente e trabalho profissional

Fora das provas do índice, a casa mede o código em agente de verdade e o trabalho profissional em arquivos reais. No Artificial Analysis Coding Agent Index, o Opus 5.6 no máximo, rodando no Claude Code, marca 60: um ponto à frente do Gemini 4 Neon no xhigh operando no Antigravity CLI, que fecha em 59, e dois acima do Opus 5.5 no máximo. O Sonnet 5.6 no máximo chega a 57, um acima do Sonnet 5.5. O recorte importa aqui: cada nota é obtida com o modelo operando dentro de uma ferramenta específica, e o número não se transfere para outro agente.

No GDP.pdf, prova de trabalho profissional com resposta longa ancorada num PDF extenso, o Opus 5.6 acerta 42% em all-pass contra 39% do Opus 5.5. O Sonnet 5.6 fica em 39%, abaixo dos 44% do Sonnet 5.5. All-pass é o critério mais duro: a tarefa só conta como acerto quando o entregável passa em todos os critérios da rubrica, não em parte deles.

Na outra ponta está o AA-Briefcase, pacote de tarefas de escritório conduzidas de ponta a ponta por agente, avaliado em comparação par a par por juízes com rubrica. A pontuação sai em Elo, o número que compara modelo contra modelo em vez de medir acerto absoluto. O Opus 5.6 alcança 1.758 e o Opus 5.5 tinha 1.789, distância fora da faixa de confiança do antecessor. O Sonnet 5.6 marca 1.732 contra 1.804 do Sonnet 5.5, recuo de 72 pontos, o pior resultado relativo da geração.

A própria Artificial Analysis resume isso como menos progresso em trabalho intelectual agentic. Na prática, a geração nova é melhor em código, automação e terminal e não é melhor em entregar um pacote de trabalho de escritório do começo ao fim. Como o AA-Briefcase pesa 15% do índice, o número de cima esconde essa perda: o Opus 5.6 pode liderar o índice e ainda ser o modelo errado para a sua esteira de relatórios.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## Confiabilidade: menos alucinação, mais precisão

![Alucinação no AA-Omniscience, no max: Opus 50%→31%, Sonnet 43%→35%.](figuras/09-confiabilidade-menos-alucinacao-mais-pre.png)

_Alucinação no AA-Omniscience, no max: Opus 50%→31%, Sonnet 43%→35%._

A alucinação cai, medida no AA-Omniscience, prova de memória factual da casa, com 3.000 questões de resposta aberta. No Opus 5.6 no máximo, a taxa de alucinação é 31%, 19 pontos abaixo dos 50% do Opus 5.5. No Sonnet 5.6 no máximo são 35%, oito abaixo dos 43% do antecessor. A precisão sobe para 76% no Opus 5.6, dez pontos a mais, e 72% no Sonnet 5.6, 21 acima. Na prova, o índice conta a acurácia com peso de 10% e a ausência de alucinação com 5%, dentro dos 25% da categoria geral.

Os dois números precisam ser lidos juntos. Alucinação menor não quer dizer alucinação pequena: na prática, a taxa de alucinação do Opus 5.6 no máximo ainda é de 31% nessa prova. Um modelo que inventa menos continua sendo um modelo que inventa, e a queda de 50% para 31% não autoriza ninguém a remover a checagem humana de um processo que depende de fato.

Duas ressalvas de origem entram aqui. O AA-Omniscience é avaliação proprietária da Artificial Analysis, não um benchmark externo reproduzível por terceiros. E o AutomationBench-AA é a corrida da casa sobre um benchmark criado pela Zapier, com ambiente simulado e ferramentas próprias. Ambos sustentam comparações entre modelos dentro do mesmo método, que é para o que foram feitos, e não uma auditoria independente do produto.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## Onde os modelos rodam e quanto custam

O pacote de acesso é o mesmo da geração anterior. Na API, a chamada usa o identificador de modelo copiado abaixo, aos mesmos preços de entrada e saída dos modelos 5.5. Nos apps Claude e no Claude Code, os dois estão disponíveis nos planos pagos; o Opus 5.6 aparece em Pro, Max, Ultra e Team, e o Sonnet 5.6 é o modelo padrão no plano gratuito. A Anthropic liberou os dois modelos na AWS, no Google Cloud e no Microsoft Foundry, e os dois chegam ao Claude Duet, o agente proativo da casa.

Na empresa, o comportamento é diferente do consumidor: no Enterprise os modelos vêm desligados por padrão, e o dono da organização liga em Organization settings > Models. A Anthropic informa que em 5 de janeiro o acesso e os padrões do Enterprise se ajustam conforme as configurações vigentes, a menos que o dono opte por sair antes dessa mudança. O Opus 5.6 também fica disponível com retenção zero de dados para clientes enterprise qualificados, na Claude Platform ou por nuvens que tenham relação com a Anthropic ou seus parceiros.

Na tabela, o Opus 5.6 custa $4 por milhão de tokens de entrada e $20 por milhão de saída, com leitura de cache a $0,20 e escrita de cache a $5 para TTL de 5 minutos. O Sonnet 5.6 fica em $2 e $10, com cache de leitura a $0,10 e escrita a $2,50. A janela de contexto segue em 1 milhão de tokens, com entrada de imagem e texto, inalterada em relação ao Opus 5.5 e ao Sonnet 5.5. Para serviço que precisa rodar dentro dos Estados Unidos, a inferência só em território americano custa 1,1 vez o preço normal. E em contrato: a economia real vem do texto que o modelo deixa de gerar, não do preço.

Há duas mudanças de comportamento na API que afetam código que já existe. Nos dois modelos, saídas estruturadas passam a não garantir correspondência com o schema, e resumos de raciocínio deixam de ser transmitidos em streaming. No Sonnet 5.6, o raciocínio passa a estar sempre ligado. Quem tem validação de schema ou consumo de streaming na aplicação precisa testar a integração antes de trocar o identificador em produção.

```
claude-opus-5-6
```

Fonte: <https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6>

## Como foi medido: a mudança para a v5.1.1

Antes de comparar qualquer nota nova com notas antigas, olhe a data da metodologia. Em 23 de dezembro de 2026 o Intelligence Index foi da v5.1 para a v5.1.1, e duas coisas mudaram. O Terminal-Bench 4.1 e o Terminal-Bench-Science 0.1 passaram a rodar no operador de agentes mini-swe-agent na versão 3.1.0, com compactação de contexto durante a tarefa. E a correção do FrontierPhysics passou a contar também as corridas que batem no limite de 20 horas durante uma chamada de ferramenta.

Isso não é detalhe de rodapé. Trocar o operador do terminal muda o agente que executa a tarefa: muda como a conversa longa é condensada, quantos tokens cabem e o que o modelo vê ao voltar para um passo anterior. Um modelo que se beneficiava de histórico completo pode pontuar diferente no mesmo modelo com compactação ligada. Mexer na regra do limite de tempo do FrontierPhysics muda o denominador da nota de física: corrida que estourou o relógio no meio de uma chamada de ferramenta agora entra no resultado.

O parâmetro padrão da casa é: Temperatura 0 para modelos sem raciocínio e 0,6 para modelos com raciocínio, máximo de 16.384 tokens de saída para os modelos sem raciocínio, correção em pass@1, até 30 tentativas automáticas quando a API falha e sandbox da e2b nos benchmarks agentic. O Intelligence Index é uma suíte principalmente textual e em inglês; raciocínio visual, entrada de voz e desempenho multilíngue são medidos em índices separados. Um modelo ótimo no índice não é, por esse número, ótimo em imagem, em português ou em fala.

As avaliações do índice foram rodadas nos cinco níveis de esforço, com o fallback padrão da Anthropic ativado, e o custo informado combina as contagens de tokens reportadas pelo provedor da API com a taxa de acerto de cache medida ao longo do tempo. Consequência direta: quem quer repetir a comparação ou conferir custo por provedor tem uma tabela própria para isso, o LLM Performance Leaderboard, e as tabelas modelo a modelo com custo por tarefa estão abertas no site da casa.

```
github.com/SWE-agent/mini-swe-agent
```

Fonte: <https://artificialanalysis.ai/changelog>

## As três provas novas de dezembro

A casa abriu três avaliações novas em dezembro, todas fora do Intelligence Index e publicadas como avaliações adicionais. A primeira é o DeepRSI v1.1, de 24 de dezembro, que mede agente de pesquisa em problemas reais de aprendizado de máquina, com horizonte de até 48 horas de trabalho autônomo. São 13 tarefas, o código inicial é fixo e a nota sai em Elo por vitória medida no verificador privado. O Opus 5.6 no máximo lidera com 1.987 de Elo, 193 pontos à frente do GPT-6.3 Astra no máximo, e tem a maior nota em 7 das 13 tarefas.

A segunda é o VIALS-AA v2, de 22 de dezembro, feito em colaboração com a Handshake AI: prova de raciocínio visual em pesquisa de ciências da vida, com 211 tarefas no total, das quais 50 são privadas. Avaliação privada importa como defesa contra vazamento: o modelo não pode ter visto a resposta em material público, então a nota mede transferência em vez de memorização.

A terceira é o AA-InboxBench, de 21 de dezembro, que dá ao modelo dez minutos para responder a um dia cheio de mensagens em e-mail, chat, texto e voz. Cada cenário roda três vezes e o critério declarado é consistência: conta a parcela de cenários em que as três corridas pontuam acima de 90% sem falha grave. É uma forma diferente de medir, porque um modelo que acerta uma vez por acaso aparece mal aqui, e é o retrato mais honesto de uso em rotina assistida.

Essas três provas valem como leitura lateral do anúncio: mostram a casa ampliando a medição para horizonte longo, raciocínio visual em área técnica e consistência repetida, exatamente o terreno onde o Opus 5.6 ganhou no DeepRSI. Nenhuma delas faz parte do índice de 65 pontos, então não entram na nota do topo.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## Os números

Cada número abaixo vem com o recorte em que foi medido. Fora desse recorte, ele não autoriza conclusão sobre o seu caso de uso.

- 65: pontos do Opus 5.6 no max no Intelligence Index v5.1.1, média ponderada de nove avaliações. Três acima do Fable 5.2 e dez acima do Opus 5.5. Não é nota de acerto em nenhuma tarefa específica.
- 59 vs 55: Opus 5.6 no low contra Opus 5.5 no max. Mostra que a configuração econômica do modelo novo supera a configuração mais cara do antigo no índice.
- $3,35 contra $32,63: custo por tarefa do Opus 5.6 (xhigh) e do Fable 5.2 (max), empatados em inteligência. É custo das nove avaliações da casa, não da sua fila.
- $3,35: preço de tabela não mudou. Opus 5.6 a $4 por milhão de entrada e $20 por milhão de saída; Sonnet 5.6 a $2 e $10.
- 73%, 51%, 92%: Opus 5.6 no max em Terminal-Bench 4.1, FrontierCode-AA 2.0 e AutomationBench-AA, vitórias sobre Kimi K3.1 Pro (68%), Fable 5.2 (49%) e Gemini 4 Neon (89%). São 3 das 9 avaliações.
- 34%, 78%: ganhos em FrontierPhysics e Terminal-Bench-Science, com +10 e +19 pontos sobre o Opus 5.5. Em ciência, o GPT-6.3 Astra segue na frente, com 83% no Terminal-Bench-Science.
- 60 e 57: Coding Agent Index do Opus 5.6 no max no Claude Code e do Sonnet 5.6 no max. O Opus fica um ponto acima do Gemini 4 Neon no Antigravity CLI, que marca 59; cada nota vale para o agente em que foi medida.
- 1.758 contra 1.789 de Elo: AA-Briefcase do Opus 5.6 e do Opus 5.5, com distância fora da faixa de confiança do antecessor. É recuo em trabalho de escritório com agente.
- 1.732 contra 1.804 de Elo: AA-Briefcase do Sonnet 5.6 e do Sonnet 5.5, recuo de 72 pontos, o pior resultado relativo da geração.
- 42% contra 39%: GDP.pdf all-pass do Opus 5.6 sobre o Opus 5.5; no Sonnet, 39% contra 44% do 5.5, resultado misto.
- 31% e 35%: taxa de alucinação no AA-Omniscience de Opus 5.6 e Sonnet 5.6 no max, contra 50% e 43% dos antecessores. A precisão sobe a 76% e 72%. Ainda sai erro em cerca de três de cada dez respostas.
- 1.987 de Elo: liderança do Opus 5.6 no max no DeepRSI v1.1, 193 pontos acima do GPT-6.3 Astra, com a maior nota em 7 de 13 tarefas de pesquisa em ML de até 48 horas.
- 1 milhão de tokens: janela de contexto inalterada, com entrada de imagem e texto. Cinco níveis de esforço disponíveis: low, medium, high, xhigh e max.
- 21 de dezembro a 3 de janeiro: janela em que a Anthropic ampliou o limite de uso até duas vezes nos planos pagos qualificados.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## O que muda para você

Se você paga por token e usa o modelo pelo app, a mudança é imperceptível: o preço continua o mesmo e o Sonnet 5.6 já é o padrão do plano gratuito. Quem sente a diferença é quem roda agente em tarefa longa e programática, porque nesse uso o que manda é o volume de texto que o modelo produz até entregar.

Imagine um time que mantém rotinas de automação em software por assinatura, daquelas que chamam várias ferramentas por execução. A conta desse time depende de quantas voltas o agente dá e de quanto texto ele escreve em cada volta, não do preço unitário. Nesse desenho, mover a rotina para o Opus 5.6 no nível xhigh significa pagar o resultado por $3,35 na medição da casa, contra $32,63 do Fable 5.2 no máximo, com inteligência equivalente. É uma diferença de ordem de grandeza no mesmo trabalho, e ela aparece na fatura mesmo sem desconto nenhum na tabela.

A escolha passa a ser por tarefa, e não por modelo. Para código em repositório, terminal e automação, o Opus 5.6 é o ponto de partida, com o nível de esforço como alavanca de custo. Para física e ciência no terminal, a medição da casa ainda aponta o GPT-6.3 Astra na frente. Para pacote de trabalho de escritório do começo ao fim, o AA-Briefcase mostra os dois modelos novos abaixo dos antecessores, e o GDP.pdf é misto. Para volume diário de bug, relatório e formulário, o Sonnet 5.6 tem preço de tarefa próprio e um ponto de equilíbrio no nível high.

Uma consequência que vale como regra geral: com preço de tabela congelado, todo ganho de custo vem de comportamento do modelo. Se a sua tarefa é curta e o modelo acerta na primeira, a economia é pequena. Se ela é longa, com muitas voltas e muito texto, é ali que a diferença de uma geração aparece multiplicada.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## O que fazer hoje

![Os passos do dia: medir a tarefa mais cara no Opus 5.5 e comparar o custo final no Opus 5.6.](figuras/15-o-que-fazer-hoje.png)

_Os passos do dia: medir a tarefa mais cara no Opus 5.5 e comparar o custo final no Opus 5.6._

O objetivo dos passos é trocar de modelo com número próprio, não com número de índice. Cada item diz onde fazer e o que você deve ver para saber que deu certo.

1. Escolha a tarefa mais cara da sua lista, a que mais te fez revisar a saída, e anote o custo final dela no Opus 5.5. Resultado esperado: um valor em reais ou dólares por tarefa concluída, com o nível de esforço usado, que serve de linha de base.
2. Rode a mesma tarefa no Opus 5.6 e compare o valor final com a linha de base. Resultado esperado: diferença de custo por resultado entregue, que é a métrica que pesa no extrato, não a diferença de preço de tabela.
3. Comece do nível de esforço mais baixo que ainda resolve e suba só quando precisar. A escala é low, medium, high, xhigh e max, e no Opus 5.6 as notas do índice vão de 59 no low a 65 no max. Resultado esperado: o menor custo por tarefa que ainda entrega o seu critério de aceite.
4. Na API, aponte a chamada para o identificador claude-opus-5-6, mantendo os mesmos preços da geração 5.5. Resultado esperado: resposta válida com o novo modelo, sem alteração de preço por token.
5. Antes de trocar modelo em integração que existe, teste saída estruturada e leitura de streaming. As notas da Anthropic registram que, nos dois modelos, saídas estruturadas passam a não garantir correspondência com o schema, resumos de raciocínio deixam de vir em streaming e, no Sonnet 5.6, o raciocínio está sempre ligado. Resultado esperado: seu validador de schema e seu consumidor de stream continuam passando, ou você descobre o ajuste antes da produção.
6. Se a sua organização é Enterprise, peça ao dono para ligar os modelos antes do teste. O caminho é Organization settings > Models, e eles vêm desligados por padrão. Resultado esperado: os dois modelos aparecem como opção para os usuários da organização.
7. Se você usa a conta paga e vai trabalhar bastante nestas semanas, aproveite a janela: a Anthropic ampliou o limite de uso até duas vezes nos planos pagos qualificados de 21 de dezembro a 3 de janeiro. Resultado esperado: mais requisições antes de bater no teto, com prazo para acabar.

```
claude-opus-5-6
```

Fonte: <https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6>

## O que conferir

Um índice novo e uma metodologia nova criam três armadilhas comuns: comparar notas de datas diferentes, tratar custo de laboratório como custo da sua tarefa e esquecer que o anúncio tem perdas registradas pela própria casa.

- Não compare a nota de agora com notas antigas sem checar a versão: em 23 de dezembro a metodologia foi para a v5.1.1, com mini-swe-agent 3.1.0 e compactação de contexto no Terminal-Bench 4.1 e no Terminal-Bench-Science, e com o FrontierPhysics passando a contar corridas que atingem o limite de 20 horas durante uma chamada de ferramenta.
- Custo por tarefa não é o seu custo: É média ponderada das nove avaliações da casa, com preços de entrada, cache, raciocínio e resposta somados. A sua tarefa pode cair em qualquer lado desse número.
- O índice é texto e inglês: Raciocínio visual, fala e multilíngue são medidos à parte, então nota alta aqui não cobre entrada de imagem na sua aplicação.
- O Opus 5.6 vence 3 das 9 avaliações e perde as duas provas de ciência para o GPT-6.3 Astra. Índice no topo não é liderança em tudo.
- Há recuo registrado pela própria Artificial Analysis: os dois modelos pontuam abaixo dos antecessores no AA-Briefcase, o Opus 5.6 fora da faixa de confiança do Opus 5.5, e os resultados do GDP.pdf são mistos.
- Duas das provas têm origem na casa: O AA-Omniscience é avaliação proprietária e o AutomationBench-AA é a corrida da Artificial Analysis sobre um benchmark da Zapier. Elas comparam modelos entre si, dentro do método da casa.
- Alucinar menos não é alucinar pouco: 31% no Opus 5.6 e 35% no Sonnet 5.6. Saída com fato, número ou afirmação pública continua exigindo checagem humana.
- Preço tem condição: Os valores anunciados são os de tabela; inferência restrita a território americano sai por 1,1 vez o preço normal, e a retenção zero de dados do Opus 5.6 depende de elegibilidade da conta.
- No Enterprise, o padrão é desligado: Sem o dono ligar em Organization settings > Models, sua equipe não vê o modelo, e em 5 de janeiro o acesso e os padrões mudam conforme as configurações atuais, salvo opção contrária.
- Leitura de 59 vs 55 exige o recorte: É o Opus 5.6 no esforço baixo contra o Opus 5.5 no esforço máximo, comparação entre configurações diferentes do mesmo índice, e não comparação de preço.

Fonte: <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index>

## Glossário

- Token: Pedaço de texto que o modelo lê ou escreve e que a conta cobra; a saída custa mais caro que a entrada.
- Intelligence Index: Índice composto da Artificial Analysis que reúne nove avaliações e dá uma nota única de capacidade em trabalho de conhecimento, código, ciência e conhecimento geral.
- Custo por tarefa concluída: Quanto custa terminar o trabalho, em dólar, somando tokens de entrada, cache lido, cache escrito, raciocínio e resposta, dividido pelo número de tarefas e ponderado pelo peso de cada avaliação.
- Nível de esforço: Controle de quanto o modelo processa antes de responder; os cinco são low, medium, high, xhigh e max, e cada nível tem nota e custo próprios.
- Fronteira de custo e desempenho: Conjunto de opções em que não existe outra que entregue mais resultado pelo mesmo custo; estar na fronteira significa ser eficiente naquele ponto.
- Pass@1: critério em que só conta o acerto na primeira tentativa, agregado sobre as repetições da avaliação.
- All-pass: nota máxima de uma tarefa só quando todos os critérios da rubrica passam; um critério estourado zera o item.
- Guardrail: Travessa do teste; violar uma regra de conduta anula o crédito da tarefa inteira.
- Elo: Pontuação relativa que compara um modelo contra outro em confronto direto; só faz sentido dentro do mesmo conjunto de comparações.
- Faixa de confiança: Intervalo em que a nota medida pode variar por ruído do teste; ficar fora dela significa diferença que não se explica por acaso.
- Janela de contexto: Quantidade máxima de texto e imagem que o modelo recebe de uma vez, em tokens; aqui, 1 milhão.
- Cache de leitura e de escrita: Preço cobrado por reusar parte do contexto já processada e por gravá-la; o TTL é o tempo de validade dessa gravação.
- Fallback padrão: Regra da fornecedora que reencaminha a chamada para outro modelo em certas condições; o índice rodou com o fallback padrão da Anthropic ligado.
- Agentic: Uso em que o modelo executa passos com ferramentas, lê o resultado e continua, em vez de responder uma única vez.
- Streaming: Envio da resposta em pedaços conforme ela é gerada; mudança nesse envio quebra interfaces que dependem dele.

Fonte: <https://artificialanalysis.ai/methodology/intelligence-benchmarking>

## Para onde ir depois

Depois de rodar a sua primeira comparação de custo por tarefa, vale abrir as páginas que sustentam cada número e montar sua própria tabela, com o seu conjunto de tarefas no lugar das nove da casa.

- Abrir o artigo da Artificial Analysis sobre o lançamento, com as tabelas completas de custo por tarefa modelo a modelo.
- Consultar a página do Intelligence Index v5.1.1 para ver nota por nível de esforço, custo por tarefa e tokens de saída por tarefa, separando raciocínio de resposta.
- Ler a metodologia das avaliações para entender quantas questões, repetições e pesos tem cada prova, e por que uma nota de 51% não é comparável a outra de 51% em prova diferente.
- Passar no changelog da casa para acompanhar mudanças de versão do índice antes de comparar qualquer nota com uma nota antiga.
- Usar o LLM Performance Leaderboard para comparar preço e desempenho das mesmas variantes por provedor de API.
- Consultar o changelog e o anúncio da Anthropic para o que muda na API, no Enterprise e nos planos, que é onde aparecem as condições contratuais do uso.
- Praticar a escolha por tarefa: Monte três casos seus, um de código em repositório, um de automação em SaaS e um de documento profissional, e rode os três no Opus 5.6 e no Sonnet 5.6, variando o nível de esforço, antes de decidir qual fica como padrão da equipe.
- Conferir as provas do terreno em que a geração nova não é líder: Terminal-Bench-Science e FrontierPhysics, para entender o que o GPT-6.3 Astra ainda faz melhor.

Fonte: <https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6>

## Além do vídeo

- SubQ Savant 1.5 marca 51 no Coding Agent Index e aparece na fronteira de pontuação por custo por tarefa, segundo artigo da Artificial Analysis de 21 de dezembro.
- Kimi K3.2 Flash pontua 43 no Intelligence Index, equivalente ao Kimi K3.1 Pro e ao MiniMax-M4 no máximo, com resultado de trabalho de conhecimento agentic no nível do GPT-6.3 Astra; a nota publicada no nível Max é 44.
- Na página do Intelligence Index, Command A+ e North Mini Code aparecem com custo por tarefa de $0,00 e o GPT-6 Luna no low em $0,0048, ao lado de 118 modelos no total, 29 com nota de índice.
- O changelog registra resultados novos de DeepSeek V4.1 Flash 1214, Ling 3.3 Flash, MiniMax-M4, GLM-5.3 e GLM-5.4 em provedores como Fireworks, Together AI, Baseten e DeepInfra entre 22 e 28 de dezembro.
- A correção do AA-Briefcase usa comparação par a par com nota de sucesso de tarefa, qualidade analítica e qualidade de apresentação, em 91 tarefas distribuídas em 4 cenários, com peso de 15% no índice.
- O AA-Omniscience é a única prova da categoria geral do índice com peso fracionado: 10% para acurácia e 5% para a parcela de não alucinação, sem uso de ferramentas.
- As avaliações do índice usam sandbox da e2b para os benchmarks agentic e combinam a contagem de tokens do provedor com a taxa de acerto de cache medida continuamente, em vez de uma medição única.
- Entre as avaliações adicionais da casa estão GDPval-AA v2.1, Harvey LAB-AA v1.1, APEX-Agents-AA, AA-AnalystAgent, EnterpriseOps-Gym-AA, ATLAS-Finance-AA, MKA e AA-CalendarBench, fora das nove do Intelligence Index.
- O anúncio da Anthropic descreve o Opus 5.6 como melhoria em visão e noção espacial, com salvaguardas em biologia, cibersegurança, uma fatia de pesquisa em IA e criptografia, e que parte desses pedidos é redirecionada para um modelo anterior.
