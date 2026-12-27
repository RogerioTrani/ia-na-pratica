# Seu agente paga para reler tudo a cada passo

_2026-12-13 · reportagem_

Esta apostila explica por que agentes de IA passaram a dominar o volume de tokens na OpenRouter e por que o cache de contexto virou o centro da conta. Você vai entender o que é um agente, o que é um token e por que reler o mesmo contexto a cada passo custa caro. Vai ver como a taxa de cache de agentes subiu de 55% para 91%, quais fatores explicam a queda de 84% no preço médio por token e como os modelos abertos mudaram o mapa. No fim, você sai com um roteiro para medir a taxa de cache e o gasto no seu próprio uso.

## O contexto

Em 2026, o uso de IA deixou de ser sobretudo gente digitando em uma janela de chat. A OpenRouter, plataforma que dá acesso a modelos de dezenas de laboratórios por uma única conexão, registrou 3,13 quadrilhões de tokens e 209 bilhões de requisições entre dezembro de 2025 e novembro de 2026. O volume total subiu 25 vezes em relação ao ano anterior, de 127 trilhões para 3,13 quadrilhões de tokens.

O ritmo dentro do ano foi ainda mais rápido. Na semana de 1º de dezembro de 2025, a plataforma processou 5,4 trilhões de tokens. Na última semana completa de novembro de 2026, foram 250 trilhões. Desde 28 de setembro, toda semana completa processou mais tokens que o período inteiro de dezembro de 2024 a novembro de 2025. A OpenRouter não representa o mercado inteiro, mas o relatório afirma que ela reúne um recorte amplo e variado do uso de IA.

Fonte: <https://openrouter.ai>

## Agentes passaram a dominar o volume

![Fatia dos tokens da OpenRouter respondida por agentes, de 19% em dezembro de 2025 para 79%](figuras/02-agentes-passaram-a-dominar-o-volume.png)

_Fatia dos tokens da OpenRouter respondida por agentes, de 19% em dezembro de 2025 para 79%_

Um agente é um programa que chama o modelo várias vezes até terminar uma tarefa, usando ferramentas no caminho. Ele não faz uma pergunta e espera uma resposta. Ele lê arquivos, executa ações, recebe resultados e volta ao modelo com tudo isso. Por isso, o uso de agentes muda a forma como o volume cresce.

Em dezembro de 2025, as chaves de API de agentes respondiam por 19% dos tokens da plataforma. Em novembro de 2026, responderam por 79%. O relatório aponta 6 de fevereiro como o primeiro dia em que agentes usaram mais tokens que humanos, e a distância entre os dois só cresceu: chegou a 8,3 vezes na semana de 23 de novembro. Em termos de gasto, os agentes ficaram com 54% do total em novembro, com 21% das gerações.

Fonte: <https://openrouter.ai>

## Como o relatório separa agente de uso humano

A OpenRouter não pergunta quem está por trás de cada chave. Ela dá a cada chave com tráfego classificado uma nota de 0 a 1, calculada por um classificador ponderado com sete sinais. Entre eles estão a taxa de chamadas de ferramentas, o intervalo de tempo entre requisições, o número de turnos por requisição e a média de ferramentas de entrada. Chaves com nota 0,5 ou mais são agentes. Chaves abaixo de 0,25 são humanas. As demais ficam como mistas.

O comportamento confirma a separação. Em outubro, chaves de agentes tiveram em média 112 turnos por conversa, contra 6 das chaves humanas. Usaram uma ferramenta em 80% das requisições, contra 1% das humanas. A mediana do intervalo entre requisições foi de 8,5 segundos para agentes e de 47 segundos para humanos. Esses rótulos descrevem como a chave se comporta, não quem ou o que está por trás dela. Uma pessoa pode acompanhar de perto uma chave de agente, por exemplo.

Fonte: <https://openrouter.ai>

## Por que o agente encarece a conta

O agente relê o próprio trabalho. A cada passo, ele devolve ao modelo instruções, arquivos e resultados de ferramentas que já apareceram antes. Em dezembro de 2025, uma requisição média de agente carregava 11 vezes mais tokens que uma humana. Em outubro de 2026, carregava 24 vezes mais: 86.200 tokens contra cerca de 3.500 de uma chave classificada como humana. Em outubro, a entrada respondeu por 99% do uso dos agentes.

A saída também cresceu. Os tokens de saída por requisição de agente dobraram entre dezembro e outubro, e o raciocínio do modelo respondeu por 59% desse total. Já o uso humano tem outro perfil: em outubro, 25% das requisições humanas pediram saída estruturada, um formato fixo que um software consegue ler, contra 5% das requisições de agentes.

Fonte: <https://openrouter.ai>

## O que é cache e por que ele pesa tanto

Cache, nesse contexto, é uma memória do trecho que o modelo já leu. Quando uma requisição repete um começo que já foi processado, o provedor reaproveita esse trecho em vez de processá-lo do zero. A tarefa fica mais barata e, em geral, mais rápida. Quem cria modelos e quem os serve passaram o ano tentando guardar o máximo possível desse contexto relido.

O efeito no preço é grande. Segundo o relatório, um token de entrada sem cache custa, em média, quase 8 vezes mais que um token lido do cache. Um token de saída, o que o modelo escreve, custa 28 vezes mais que um token do cache. Como o agente relê o contexto dezenas ou centenas de vezes, essa diferença se repete em cada passo. Por isso, a taxa de cache, que é a parcela da entrada lida do cache, passa a pesar mais que o preço de tabela.

Fonte: <https://openrouter.ai>

## Cache de agentes: de 55% para 91%

![A taxa de cache da entrada de agentes subiu de 55% para 91% entre dezembro de 2025 e novem](figuras/06-cache-de-agentes-de-55-para-91.png)

_A taxa de cache da entrada de agentes subiu de 55% para 91% entre dezembro de 2025 e novem_

Na semana de 1º de dezembro de 2025, 55% dos tokens de entrada de agentes foram lidos do cache. Na semana de 9 de novembro de 2026, esse número chegou a 91%. No uso humano, a mesma taxa foi de 20% para 27%. A melhora veio quase toda de quem roda agente, e não de quem usa o modelo por chat.

Dito de outro jeito: a parcela da entrada de agentes que não vinha do cache caiu de 45% para 9%. A OpenRouter descreve essa mudança como milhões de dólares que deixaram de ser gastos relendo texto antigo por preço de texto novo. O número é da plataforma e vale para o tráfego dela.

Fonte: <https://openrouter.ai>

## Os provedores correram atrás do cache

Não foi só a criadora do modelo que mexeu nisso. Entre os provedores de modelos abertos com tráfego de agente relevante, a mediana da taxa de cache subiu de 55% em janeiro para 91% em novembro. Em janeiro, 14 provedores atingiam o limite de tráfego considerado relevante. Em novembro, eram 75. Naquele mês, 61 deles estavam acima de 80% e 41 passaram de 90%.

Alguns saltos individuais foram grandes. A SiliconFlow foi de 16% em janeiro para 91% em novembro, e a NVIDIA foi de 11% em junho para 91% em novembro. Os líderes em novembro foram a DeepSeek, com 99%, a Databricks, com 98%, a Pareto Inference, com 98%, e a Inferact vLLM, com 96%. Segundo o relatório, se a taxa de cache de agentes tivesse ficado parada ao longo do ano, os clientes da plataforma teriam pago centenas de milhões de dólares a mais.

Fonte: <https://openrouter.ai>

## De onde vem a queda de 84% no preço por token

![Preço médio de um milhão de tokens pagos caiu de US$ 0,88 em janeiro de 2026 para US$ 0,14](figuras/08-de-onde-vem-a-queda-de-84-no-preco-por-t.png)

_Preço médio de um milhão de tokens pagos caiu de US$ 0,88 em janeiro de 2026 para US$ 0,14_

Na primeira semana completa de janeiro de 2026, um milhão de tokens pagos custava em média US$ 0,88 na plataforma. Na semana de 23 de novembro, o mesmo milhão custava US$ 0,14, uma queda de 84%. O preço ficou entre US$ 0,60 e US$ 0,80 durante a primavera e caiu forte a partir do meio do ano. Uma queda de 84% não se explica por um único fator, e a OpenRouter separou a parte de cada um em pontos percentuais, ou seja, em fatias da queda total.

O cache explica 33 pontos. A parcela da entrada paga que veio do cache subiu de 28% para 85%. A migração de tráfego para modelos abertos, que começaram bem mais baratos, explica 28 pontos. Um mix com mais tokens de entrada explica 16 pontos: a relação entre entrada e saída passou de 11,5 para 45,7, e nos agentes foi de 61 para 94. Os modelos novos lançados mais baratos explicam só 3 pontos. Os sucessores de modelos conhecidos costumam ser mais baratos, como o Haiku 5.5, 85% abaixo do Haiku 4.5, mas essas quedas quase não movem a média da plataforma. Sete de onze famílias lançaram sucessores mais baratos, e algumas subiram, como o Kimi K3.1 Pro, 175% acima do Kimi K2.

Fonte: <https://openrouter.ai>

## Modelos abertos ganham volume, fechados ainda ganham gasto

Modelos de pesos abertos, ou open-weight, são aqueles cujos pesos foram publicados, e assim qualquer provedor pode servi-los. Na semana de 1º de dezembro de 2025, eles tinham 31% dos tokens. Em fevereiro, passaram de 50% pela primeira vez, com Kimi K2.5 e MiniMax M2.5 no topo. Em março, caíram para 31%. A partir do fim de abril, voltaram à maioria e chegaram a 73% na semana de 9 de novembro e a 78% na semana de 23 de novembro.

O gasto não acompanhou o volume. Os modelos abertos ficaram perto de 10% do gasto até março. Em julho, saltaram de 15% para 29% em duas semanas, com o Kimi K3, lançado em 16 de julho, que chegou a 8% de todo o gasto da plataforma na semana de 27 de julho. Ainda assim, os modelos fechados, ou closed-weight, levaram cerca de três quartos do dinheiro gasto na OpenRouter. Eles não encolheram: o gasto com fechados cresceu quase 6 vezes de janeiro a meados de novembro. Só perderam participação em um mercado que cresceu mais rápido.

Fonte: <https://openrouter.ai>

## Modelos têm vida curta

Os modelos que mais recebem tokens mudam rápido. Em outubro, 82% dos tokens foram para modelos com menos de três meses de vida, contra 52% em novembro de 2025. Modelos com menos de um mês receberam 43%. Modelos com mais de seis meses caíram de 19% para 6% dos tokens. Com lançamentos cada vez mais frequentes, cada modelo tem uma janela estreita para conquistar e manter usuários.

Alguns exemplos mostram a velocidade. O GPT-5.6 Luna chegou a 18% de todos os tokens na semana de 7 de setembro e perdeu mais da metade dessa fatia duas semanas depois. O DeepSeek V4.1 Flash chegou a 28% dos tokens na semana de 5 de outubro e caiu para cerca de 10% duas semanas depois, enquanto o V4.1 Flash 1017 subiu para cerca de 20%. Muitas vezes, a maior ameaça de um modelo é o próprio sucessor.

Fonte: <https://openrouter.ai>

## Como funciona na prática

Imagine que um agente de programação recebe uma tarefa. Ele lê o código, roda um teste, vê o erro e corrige. A cada uma dessas etapas, o programa envia ao modelo as instruções, os arquivos abertos e o resultado do teste. Em outubro, a média de uma requisição de agente na OpenRouter foi de 86.200 tokens, e 99% desse volume era entrada.

Agora imagine que, nesse fluxo, a maior parte dessa entrada já está no cache. Na média dos agentes, 91 de cada 100 tokens de entrada foram lidos do cache, e só 9 entraram como texto novo. O custo sai do volume de tokens e passa a depender de quanto desse volume volta do cache. Por isso, duas pessoas com o mesmo modelo e o mesmo preço de tabela podem pagar contas bem diferentes, conforme o fluxo de cada uma reaproveite ou não o contexto.

Fonte: <https://openrouter.ai>

## Linha do tempo

- Semana de 1º de dezembro de 2025: a plataforma processa 5,4 trilhões de tokens, Grok 4.1 Fast lidera com 652 bilhões, agentes têm 19% dos tokens, 55% da entrada de agentes vem do cache e modelos abertos têm 31% dos tokens.
- Início de dezembro de 2025: a Anthropic lança o Opus 4.5, e a fatia de tokens de agentes na família Anthropic sobe de 24% para 42% em uma semana.
- Início de janeiro de 2026: o preço médio é de US$ 0,88 por milhão de tokens pagos.
- Semana de 5 de janeiro de 2026: agentes pagam US$ 1,00 por milhão de tokens, contra US$ 0,82 dos humanos.
- Fevereiro de 2026: Kimi K2.5 e MiniMax M2.5 levam os modelos abertos acima de 50% dos tokens pela primeira vez.
- 6 de fevereiro de 2026: primeiro dia em que agentes usam mais tokens que humanos.
- Março de 2026: os modelos abertos caem para 31% dos tokens.
- Fim de abril de 2026: os modelos abertos retomam a maioria dos tokens e não a perdem mais. O DeepSeek V4 Flash chega nessa época.
- 16 de julho de 2026: o Kimi K3 é lançado. Na semana de 27 de julho, tem 8% de todo o gasto da plataforma.
- 3 de setembro de 2026: o GPT-6 Astra é lançado e leva sozinho 15% do gasto dos quatro laboratórios fechados naquele mês.
- Meados de outubro de 2026: o novo roteador passa a valer para 100% do tráfego. No início de novembro, ele se estende a todos os modelos.
- Semana de 9 de novembro de 2026: a taxa de cache de agentes chega a 91% e os modelos abertos a 73% dos tokens.
- Semana de 23 de novembro de 2026: a plataforma processa 250 trilhões de tokens na semana, agentes chegam a 8,3 vezes os humanos e os modelos abertos ficam com 78% dos tokens.

Fonte: <https://openrouter.ai>

## Quem ganha e quem perde

Ganham os provedores que conseguem reaproveitar o contexto. A DeepSeek liderou os modelos abertos com 46% dos tokens e 31% do gasto desse grupo. A Moonshot AI ficou com 4% dos tokens abertos e 21% do gasto, porque seus modelos são mais caros. Ganham também os fornecedores de modelos mais capazes em tarefas de alto valor: em novembro, o Claude Opus 5.5 liderou o gasto entre todos os modelos, com 14%.

Perdem os modelos que não acompanharam a troca. A família Llama, da Meta, respondia por um terço dos tokens abertos em janeiro de 2025 e ficou abaixo de 0,1% em novembro de 2026. A família MiMo, da Xiaomi, caiu de 15% dos tokens abertos em janeiro para 1% em fevereiro. Os laboratórios fechados também sentem a pressão: a OpenAI foi de 12% a 27% da fatia dos quatro laboratórios fechados em um ano, mas teve semanas de queda enquanto a Anthropic e o Google disputavam a liderança.

Fonte: <https://openrouter.ai>

## O que ainda não se sabe

- O rótulo de agente ou humano descreve o comportamento da chave. Uma pessoa pode supervisionar de perto um agente, e uma chave classificada como humana pode ser software fazendo tarefas mais simples. Se for o caso, a parcela dos agentes é ainda maior.
- Nos números de preço e gasto pago na OpenRouter, ficam de fora os modelos gratuitos, o tráfego com chave própria (BYOK), os revendedores e as contas internas.
- O gasto desacelerou. Em 5 de outubro, o gasto semanal chegou a 8,2 vezes o de janeiro e depois ficou parado por seis semanas. Em 16 de novembro, estava em 7,6 vezes, enquanto os tokens iam de 31 a 44 vezes. O gasto só voltou ao nível de outubro na última semana de novembro. Pode ser que os desenvolvedores e as empresas tenham passado a controlar mais o orçamento de IA. Também é possível que modelos muito baratos, como o DeepSeek V4.1 Flash 1017, tenham absorvido uma demanda que iria para modelos mais caros. A OpenRouter trata as duas explicações como possibilidades, não como conclusão.
- O paradoxo de Jevons diz que o consumo total pode superar a economia do preço menor, mas não diz em que prazo isso acontece. A OpenRouter lembra que, em 2024 e 2025, o gasto também estagnou por algumas semanas antes de quadruplicar nos quatro meses seguintes. Esse padrão não garante o que vem agora.
- Preço médio por token é uma média ponderada pelo volume. Ele não é o preço de um modelo específico e muda com o mix de tráfego, com o peso de entrada e com o cache. Também não mede qualidade: o modelo mais usado nem sempre é o mais capaz em um teste de referência.

Fonte: <https://openrouter.ai>

## O que você pode fazer

1. conte, em uma tarefa típica, quantas vezes o programa chama o modelo e quantas ferramentas usa. Resultado esperado: você sabe se o seu uso se parece com um agente, com muitos turnos e chamadas de ferramenta, ou com alguém digitando em um chat.
2. antes de escolher o modelo, confira a taxa de cache do seu fluxo. Resultado esperado: você sabe qual parcela da entrada volta do cache e quanto dela é texto novo.
3. compare o preço anunciado com o custo efetivo, que conta cache e tokens de saída. Resultado esperado: você vê se um preço de entrada baixo se traduz em custo baixo no seu caso.
4. acompanhe tokens e gasto em separado, semana a semana. Resultado esperado: você percebe quando o volume cresce mais que o gasto, ou o contrário, antes que a conta chegue.

Fonte: <https://openrouter.ai>

## Glossário

- Agente: programa que chama o modelo várias vezes até terminar uma tarefa, usando ferramentas no caminho.
- Token: pedaço de texto que o modelo lê ou escreve. É a unidade pela qual se paga.
- Token de entrada: o que o modelo lê, como instruções, arquivos e resultados de ferramentas.
- Token de saída: o que o modelo escreve. Costuma custar bem mais que o de entrada.
- Cache: memória do trecho já lido. O provedor reaproveita esse trecho em vez de processá-lo de novo.
- Taxa de cache: parcela dos tokens de entrada lida do cache.
- Chave de API: credencial usada por um programa ou pessoa para acessar o modelo.
- Modelo de pesos abertos (open-weight): modelo cujos pesos foram publicados, e que qualquer provedor pode servir.
- Modelo de pesos fechados (closed-weight): modelo cujos pesos não são publicados.
- Provedor de inferência: quem roda o modelo e atende as requisições.
- Preço médio por token (blended): média ponderada pelo volume de tokens pagos.
- Ponto percentual: diferença entre dois percentuais. Por exemplo, de 10% para 15% são 5 pontos.
- Raciocínio: parte dos tokens de saída que o modelo usa para pensar antes de responder.
- Paradoxo de Jevons: quando o consumo total cresce tanto que supera a economia que o preço menor geraria.

## Para onde ir depois

- Leia a parte de definições e metodologia do relatório State of AI 2026, da OpenRouter, em openrouter.ai, para ver como cada número foi medido.
- Pratique: na sua próxima tarefa com agente, meça os tokens de entrada, a taxa de cache e o gasto da mesma forma que o relatório faz, por semana.
- Depois de duas semanas de medição, compare a taxa de cache do seu fluxo com a média de 91% dos agentes na plataforma e veja se o seu uso se parece com o deles.

## Além do vídeo

- Retenção por laboratório: entre as contas que começaram a usar um laboratório entre dezembro de 2025 e abril de 2026, nenhum teve mais de 41% das contas ativas no sexto mês em relação ao primeiro. A DeepSeek liderou com 41%, seguida por Google (38%) e Anthropic (37%). A Xiaomi ficou em 16%.
- Lançamentos e retenção: nas primeiras semanas, os usuários do lançamento ficam mais tempo. Quatro semanas depois, 34% dos usuários da primeira semana do GPT-5.6 Luna continuavam ativos, contra 11% dos que chegaram depois. No Kimi K3, a proporção foi de 21% contra 10%.
- Contas grandes: em outubro, as contas que gastavam pelo menos US$ 10.000 por mês usaram em média 44 modelos, contra 23 em junho. Contas de empresas em pequeno número usam vários modelos ao mesmo tempo e trocam os lançamentos conforme chegam.
- Em outubro, 95% das chaves com limite ficaram abaixo de 80% do teto, e só 2% chegaram a ele.
- Retenção de dados (ZDR): as contas com essa proteção ativa responderam por 16% dos tokens e 22% do gasto, contra 9% do gasto um ano antes.
- Categorias de tarefa: o gasto com mídia respondeu por 12% do gasto classificado, com cerca de 1% dos tokens. Geração de imagem custou em média US$ 3,15 por milhão de tokens, e transcrição de voz, US$ 10,87.
- Matemática e lógica: é a única categoria de texto puro acima de US$ 1 por milhão de tokens, cerca de 6 vezes o preço médio de implementação de software.
- Modelos abertos não são sempre baratos: em outubro, um milhão de tokens do Kimi K3 saiu em média por US$ 0,66, mais que os US$ 0,53 do GPT-6.1 Sol.
- Preço por tabela do Anthropic e OpenAI: o Claude Opus 5.5 custa US$ 4 por milhão de tokens de entrada e US$ 20 de saída, menos da metade do GPT-6 Astra, de US$ 10 e US$ 50 de tabela.
- Benchmarks e uso: dos dez modelos mais bem colocados no Artificial Analysis Intelligence Index, só o Claude Opus 5.5 e o Claude Sonnet 5.5 passaram de 1% dos tokens da OpenRouter em novembro. O DeepSeek V4.1 Flash 1017, em 19º lugar, somado ao V4.1 Flash original, teve mais de um terço de todos os tokens.
- Roleplay: em interação de roleplay, o Claude Sonnet 4.5 ainda liderava o gasto, com 17%, mais de um ano depois do lançamento.
