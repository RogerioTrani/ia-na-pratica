# Moonshot e Tencent: a briga de preço joga a teu favor

_2026-12-26 · noticia_

A disputa de custo entre Moonshot e Tencent ficou mais concreta nesta semana: a Moonshot anunciou o Kimi K3.2 Flash na terça, 22 de dezembro, com uma tabela de tarifas por milhão de tokens destinada à futura API, e a Tencent anunciou o Hy4.1 Flash na segunda, 21 de dezembro, afirmando custo menor em tarefas de escritório frente ao Hy4. Esta apostila explica, item por item, o que cada número anunciado quer dizer, como funciona o cache de contexto que gera a economia de 98% na parte reaproveitada, e onde cada modelo já está disponível de fato. Depois da leitura, você sabe montar um teste próprio com dados fictícios ou autorizados, medir qualidade, tempo total e custo efetivo, e distinguir a tarifa publicada da intenção de marketing. Você também entende o quadro mais largo: as cinco empresas chinesas citadas na disputa, cada uma num contexto diferente, e o movimento regulatório em Washington, com o que foi aprovado, o que estava em elaboração e o que já foi publicado pelo BIS.

## O fato

Na segunda, 21 de dezembro, a Tencent anunciou o Hy4.1 Flash. Na terça, 22 de dezembro, a Moonshot AI anunciou o Kimi K3.2 Flash. Os dois modelos chineses foram apresentados com ênfase em eficiência de custo, num momento em que Washington tenta desacelerar o desenvolvimento tecnológico da China com novas barreiras ao acesso a chips de IA e a equipamentos avançados de fabricação.

As duas empresas entram pela mesma porta, mas por corredores diferentes. A Moonshot falou de velocidade e abriu a carteira: divulgou tarifas por milhão de tokens para entrada sem cache, entrada em cache, saída e escrita em cache, todas válidas para a futura API e antes dos impostos aplicáveis. A Tencent falou de produtividade no trabalho e divulgou uma comparação relativa: nas tarefas de escritório, o modelo custa uma fração do Hy4, o carro-chefe lançado em novembro.

A Moonshot é sediada em Pequim. A Tencent, em Shenzhen. Dos dois anúncios, nas fontes verificadas, só a Moonshot publicou uma tabela por token para a futura API, e as tarifas divulgadas pela Moonshot cobrem entrada, saída, acerto e escrita de cache. A régua relativa da Tencent não se encontra com a tabela por token da Moonshot: são duas formas diferentes de falar de custo.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-22/moonshot-unveils-new-ai-model-with-focus-on-speed-affordability-mxy2v6q2>

## Por que isso importa

Cobrança por token é o balcão de venda dos modelos de linguagem: você paga pelo que entra e pelo que sai, medido na mesma unidade que o modelo consome para processar. Quando um laboratório baixa o preço dessa unidade, o efeito não é teórico. Toda tarefa automatizada, de resumo de contrato a agente que lê arquivos o dia inteiro, tem sua conta mensal recalculada na mesma proporção.

Por isso a diferença entre uma tarifa publicada e uma comparação relativa é o ponto central desta semana. Uma tabela diz quanto custa, em dólar, um milhão de tokens de entrada e de saída. Uma fração relativa diz que ficou mais barato em relação ao modelo anterior da mesma empresa, mas não informa preço absoluto, unidade tarifária, tamanho da fração nem como a comparação foi medida. As duas frases podem ser verdadeiras ao mesmo tempo e continuar sem ponto de contato.

Há um segundo motivo para prestar atenção: O preço anunciado não é o preço que a maioria vai pagar amanhã. O Kimi K3.2 Flash chegou ao kimi.ai, aos aplicativos, ao Kimi Work e ao Kimi Code, e nesses planos a cobrança não segue a tabela por token. A API pública, que é a porta usada por sistemas automatizados, ainda não consta disponível, e a documentação manda contactar vendas para acesso. A tabela existe para orientar decisão, mas a conta efetiva só aparece quando o acesso existe.

Fonte: <https://platform.kimi.ai/docs/pricing/chat>

## A aposta da Moonshot: velocidade com preço menor

O Kimi K3.2 Flash foi apresentado na terça, 22 de dezembro, e o recado dele é velocidade com preço menor. A empresa o descreve mais hábil para processar documentos, conduzir pesquisa e editar vídeo, entre outras tarefas. É um alvo muito concreto: trabalho que se repete, com entradas longas que são lidas muitas vezes.

Essa característica de entrada é o que liga o produto à estratégia de preço. Documentos, relatórios e bases de pesquisa reapresentam ao modelo trechos que já foram enviados antes. O cache de contexto existe justamente para cobrar essa repetição a preço de acerto, e não a preço de entrada inteira. Um modelo apontado para documentos é, necessariamente, um modelo apontado para cache.

O lançamento foi feito.

Fonte: <https://www.kimi.ai/blog/kimi-k3-2-flash>

## As tarifas anunciadas, uma por uma

Os valores abaixo são os divulgados pela Moonshot para a futura API, por milhão de tokens, antes dos impostos aplicáveis. Eles formam uma tabela de leitura obrigatória para quem quer estimar custo antes de ter acesso: entrada sem cache, entrada atendida pelo cache, saída e escrita em cache, cada uma com seu preço e sua regra de cobrança.

A escrita no cache aparece como rubrica separada, e isso não soma duas tarifas de entrada aos mesmos tokens. A Moonshot explica que a escrita padrão já fazia parte do preço de entrada; a separação torna a cobrança transparente. Escrever no cache custa US$ 0,30 por milhão com validade de 5 minutos, o padrão. Com validade de 1 hora, a tarifa sobe para US$ 0,60 por milhão.

A escrita acontece quando o prefixo elegível é criado ou recriado, não a cada acerto. No acerto, essa parte paga apenas o preço de acerto. Na API, a cobrança de cache é ativada automaticamente para os prefixos que atendem aos requisitos. Todos os valores são antes dos impostos aplicáveis.

- Entrada sem cache: US$ 0,30 por milhão de tokens. É o preço do texto que o cache não reaproveita; funciona como régua para toda a conversa sobre economia de cache.
- Entrada em cache: US$ 0,006 por milhão de tokens, 98% menos que a entrada sem cache. Vale para a parte da entrada reaproveitada, e os 98% não se aplicam ao custo total nem a qualquer entrada repetida.
- Saída: US$ 1,20 por milhão de tokens. É o item mais caro da tabela anunciada: gerar custa mais que ler, o que muda a conta de tarefas que produzem texto longo.
- Escrita em cache com validade de 5 minutos, o padrão: US$ 0,30 por milhão de tokens. É o preço de criar ou recriar o prefixo elegível, cobrado uma vez, não a cada acerto.
- Foram oferecidas duas opções.

Fonte: <https://platform.kimi.ai/docs/pricing/chat>

## Como funciona o cache de contexto

Cache de contexto é a guarda do começo de uma conversa já processada. O modelo recebe um prefixo, que pode ser um conjunto de instruções, um documento ou o histórico acumulado, e guarda o estado daquele trecho. Quando uma requisição nova recomeça exatamente pelo mesmo prefixo, essa parte não é processada do zero: ela é atendida pelo cache e cobrada a preço de acerto.

A regra de funcionamento é estreita e é ela que decide se a economia aparece. O cache reaproveita só o prefixo idêntico que continua válido, e cada acerto renova a validade. Basta mudar uma palavra no início do bloco, reordenar instruções ou trocar o cabeçalho do documento para o prefixo deixar de ser idêntico e a economia evaporar.

A cobrança tem dois momentos distintos e é aí que a leitura de preço costuma errar. A escrita é cobrada quando o prefixo elegível é criado ou recriado. O acerto é cobrado sempre que o prefixo reaproveitado é usado, ao preço de US$ 0,006 por milhão, e não gera nova cobrança de escrita sobre os mesmos tokens. Somar entrada cheia mais escrita mais acerto numa mesma requisição é contar duas vezes.

Na API, a cobrança de cache é ativada automaticamente para os prefixos que atendem aos requisitos, o que desloca a tarefa do programador: em vez de ligar o cache, ele organiza as chamadas para que o prefixo se repita. Colocar o que é estável primeiro e o que muda por último é o que faz a taxa de acerto subir, e cada acerto renova a validade do trecho.

Fonte: <https://platform.kimi.ai/docs/guide/context-caching>

## Token e janela de contexto: quanto cabe de uma vez

Token é a unidade de processamento e de cobrança. Modelos de linguagem não contam palavras nem páginas: quebram a entrada em pedaços de texto, imagem ou vídeo e processam por pedaço. Toda a tabela de tarifas está em milhões de tokens, o que significa que estimar custo começa por estimar quantos tokens uma tarefa consome, e não quantas palavras ela tem.

Entrada com imagem e vídeo segue tokenização e limites próprios. Um vídeo não entra na conta como minutos nem como megabytes: entra na contagem do modelo, com as regras de conversão dele. Comparar custo de documento com custo de vídeo usando a mesma régua de texto é comparar coisas diferentes.

A janela de contexto é de 1.048.576 tokens. Ela soma pedido, histórico, instruções e espaço de geração, o que quer dizer que o limite também cobre a conversa acumulada e o texto que o modelo ainda vai escrever, todos ocupando o mesmo espaço. Um contrato de qualquer tamanho, portanto, não cabe necessariamente numa conversa só.

A janela grande é uma vantagem real em tarefas de documentos e pesquisa, mas não é um atestado de qualidade. Cabe muito não significa ler bem: um modelo pode preencher a janela inteira e ainda perder trechos no meio, e a documentação lista avaliações em que o Flash lidera entre os modelos comparados sem cobrir toda tarefa possível.

Fonte: <https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart>

## Onde o modelo já está e onde ainda não

![O Kimi K3.2 Flash já chegou a kimi.ai, aplicativos, Kimi Work e Kimi Code, por assinatura.](figuras/07-onde-o-modelo-ja-esta-e-onde-ainda-nao.png)

_O Kimi K3.2 Flash já chegou a kimi.ai, aplicativos, Kimi Work e Kimi Code, por assinatura._

Acessibilidade é a variável que decide se a tabela de preços diz respeito a você. O Kimi K3.2 Flash chegou ao kimi.ai, aos aplicativos, ao Kimi Work e ao Kimi Code, e nesses planos a cobrança não segue a tabela por token. Quem testa hoje, testa por assinatura ou por plano, com limites próprios, e a conta medida ali não é a conta da tabela.

A API pública ainda não consta disponível, e a documentação manda contactar vendas para acesso. Enquanto isso, a tabela anunciada serve para leitura comparativa e para negociação, não para previsão de fatura: ela descreve o preço da porta que ainda não está aberta ao público.

Se houver pesos abertos, o custo deixa de ser só tarifa por token e passa a incluir a máquina para rodar o modelo, o que muda a comparação para quem tem infraestrutura própria.

- Kimi.ai e aplicativos: acesso direto, com cobrança de plano, fora da tabela por token.
- Kimi Work e Kimi Code: Produtos da casa onde o modelo foi lançado, também cobrados por plano.
- API pública: Ainda não consta disponível; a documentação manda contactar vendas para acesso.
- Pesos abertos: sem confirmação nem prazo anunciados.

Fonte: <https://www.kimi.ai/blog/kimi-k3-2-flash>

## A escada da Moonshot: K3, K3.1 Pro e K3.2 Flash

A tabela fica mais clara quando você lembra de onde a Moonshot partiu. Em 16 de julho de 2026 a empresa lançou o K3, seu modelo principal, e ele subiu nos benchmarks, os rankings públicos de teste. A reportagem descreve esse resultado como concorrente das ofertas de topo da OpenAI e da Anthropic. É a leitura do texto, não equivalência em toda tarefa.

A própria Moonshot reconhece que o K3.1 Pro continua mais forte nas tarefas difíceis. Ela admite também que ainda existe diferença de desempenho entre o Flash e outros modelos de fronteira. A magnitude muda conforme a tarefa, e a documentação lista avaliações em que o Flash lidera entre os modelos comparados.

O K3.2 Flash chega agora com outro recado: Velocidade e preço menor. São três modelos com funções diferentes, e tratá-los como um só infla qualquer conclusão. Quando alguém cita um número de benchmark da família Kimi, a pergunta útil é qual modelo produziu aquele número e em que avaliação.

- 16 de julho de 2026: lançamento do K3, modelo principal, com subida nos benchmarks e resultado descrito pela reportagem como concorrente das ofertas de topo da OpenAI e da Anthropic.
- K3.1 Pro: Colocado pela própria Moonshot como o mais forte nas tarefas difíceis.
- 22 de dezembro: lançamento do K3.2 Flash, com ênfase em velocidade e preço menor.
- Leitura correta: Cada modelo tem função e régua próprias; a Moonshot admite diferença de desempenho entre o Flash e outros modelos de fronteira, com magnitude que muda conforme a tarefa.

Fonte: <https://www.kimi.ai/blog/kimi-k3>

## O Hy4.1 Flash e a régua relativa da Tencent

A Tencent anunciou o Hy4.1 Flash na segunda, 21 de dezembro, com foco declarado em produtividade no trabalho, e a empresa diz que o modelo é o mais indicado para o ambiente corporativo. A afirmação de custo é da própria Tencent: nas tarefas de escritório, o modelo custa uma fração do Hy4, o carro-chefe lançado em novembro.

O anúncio não trouxe preço absoluto, unidade tarifária, tamanho da fração nem a metodologia da comparação. Por isso esse número não se coloca ao lado dos US$ por milhão do Kimi: as duas réguas não conversam. Uma diz quanto custa um milhão de tokens; a outra diz que ficou mais barato em relação ao modelo anterior da casa, em tarefas de escritório.

O que a Tencent afirma é custo menor para tarefas de escritório em relação ao Hy4. O tamanho da economia e o desempenho em outras tarefas não foram demonstrados na apuração. Para quem avalia o modelo, a afirmação vale como direção de estratégia, não como previsao de fatura.

O endereço oficial da linha Hunyuan é hunyuan.tencent.com. O foco em produtividade aparece no canal de distribuição: testes públicos abertos via WorkBuddy, plataforma empresarial.

Fonte: <https://hunyuan.tencent.com>

## WorkBuddy: o teste público dentro de um produto empresarial

A Tencent anunciou o Hy4.1 Flash em teste público dentro do WorkBuddy, a plataforma de assistentes empresariais dela, e a matéria repassa esse anúncio. É lá que a IA executa tarefas internas da equipe. O endereço oficial é workbuddy.cn.

Teste público dentro de um produto para empresas não é lançamento comercial irrestrito, e acessar a plataforma não equivale a ter o modelo liberado. Essa distinção importa para quem opera IA no trabalho: um teste pode mudar de escopo, de preço e de elegibilidade sem que a conta de quem depende dele mude junto.

A monetização por assistente empresarial aparece como estratégia descrita, não como resultado financeiro demonstrado. Ainda assim, é o caminho mais concreto apontado até aqui: a Tencent colocando IA dentro do dia a dia da equipe, e não numa prateleira separada.

A jogada também explica por que a régua da Tencent é relativa e não por token. Um assistente empresarial é vendido como capacidade de equipe, com preço por usuário ou por tarefa resolvida. Nessa conta, a economia de custo interno aparece como margem do fornecedor, e o cliente recebe produtividade, não uma tabela por milhão de tokens.

Fonte: <https://www.workbuddy.cn/>

## Cinco nomes, duas disputas diferentes

Quem acompanha só os dois lançamentos perde o quadro inteiro. Estão na disputa Moonshot, Tencent, Alibaba, DeepSeek e MiniMax, e a matéria cita cada uma num contexto diferente. Nem todas lançaram versão Flash em sequência, e o que está em jogo não é o mesmo para todas.

Alibaba e DeepSeek aparecem na reportagem como rivais de fronteira da Tencent, na corrida por modelos de maior capacidade. A MiniMax aparece por modelos novos que animaram investidores nos últimos dias. A Moonshot entra com uma tabela por token e um modelo de janela grande voltado a documentos, pesquisa e edição de vídeo. A Tencent entra com produtividade no trabalho e distribuição por assistente empresarial.

São duas disputas sobrepostas: A de capacidade de fronteira, em que o que vale é o resultado em avaliação, e a de custo e distribuição, em que o que vale é o preço por tarefa e o canal por onde a tarefa chega ao cliente. Dos dois anúncios desta semana, nas fontes verificadas, só a Moonshot publicou uma tabela por token para a futura API; a Tencent fez comparação relativa de custo.

- Moonshot: Lançamento do Kimi K3.2 Flash com tabela de tarifas por milhão de tokens para a futura API.
- Tencent: Lançamento do Hy4.1 Flash com foco em produtividade e teste público no WorkBuddy.
- Alibaba e DeepSeek: Citadas como rivais de fronteira da Tencent na corrida por modelos de maior capacidade.
- MiniMax: Citada por modelos novos que animaram investidores nos últimos dias, caracterização da reportagem.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-22/moonshot-unveils-new-ai-model-with-focus-on-speed-affordability-mxy2v6q2>

## Washington: o que foi aprovado e o que estava em curso

Fora da briga de preço, Washington se mexe, e vale separar o que foi aprovado do que estava em curso. Segundo a matéria, o Congresso dos Estados Unidos aprovou restrições adicionais na segunda, 21 de dezembro. Elas limitam o acesso chinês a chips de IA e a equipamentos avançados de fabricação. Aprovação no Congresso é uma etapa do processo, não o fim dele.

A matéria é de 22 de dezembro. Nela, o Departamento de Comércio ainda finalizava uma norma sobre acesso remoto à computação americana nos data centers; data center é o prédio com os servidores que fazem esse trabalho. A norma em elaboração não é a única peça nesse processo, e o status dela é o daquela data: não se pode afirmar nem vigência nem publicação posterior sem confirmação oficial.

Já existe uma medida publicada, e ela é separada dessa norma em elaboração. A regra final provisória anterior do BIS, agência americana de controle de exportações, foi divulgada em 16 de novembro de 2026. Ela alinha o acesso remoto a chips e servidores americanos avançados aos controles de remessa física. A regra alcança também arranjos em data centers de países terceiros.

O efeito prático é que alugar capacidade de computação americana à distância passa pelo mesmo filtro de enviar o chip fisicamente. Para quem constrói produto de IA, isso entra como requisito de projeto e de contrato: a localização dos servidores e a nacionalidade de quem acessa deixam de ser detalhe de infraestrutura.

A Bloomberg Intelligence prevê que os laboratórios dos EUA ampliem a liderança em 2027, em parte por novas medidas de comércio. Previsão é previsão, e ela serve para ler o ritmo do setor.

Fonte: <https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology>

## Os números

![Entrada sem cache: US$ 0,30. Entrada atendida pelo cache: US$ 0,006, por milhão.](figuras/13-os-numeros.png)

_Entrada sem cache: US$ 0,30. Entrada atendida pelo cache: US$ 0,006, por milhão._

Cada número abaixo vem com o que ele mede e com o que não se conclui dele. A tabela da Moonshot é a única régua absoluta publicada entre os dois anúncios; o restante são datas, limites e previsões que orientam leitura de contexto.

- US$ 0,30 por milhão de tokens: Preço da entrada sem cache na tabela anunciada pela Moonshot para a futura API, antes dos impostos. Não é custo total, porque a saída é cobrada à parte.
- US$ 0,006 por milhão de tokens: Entrada atendida pelo cache, 98% menos que a entrada sem cache. A economia vale só para a parte reaproveitada do prefixo idêntico ainda válido.
- US$ 1,20 por milhão de tokens: Preço da saída, o item mais caro da tabela. Tarefas que geram texto longo pesam mais no custo do que tarefas que leem muito.
- US$ 0,30 e US$ 0,60 por milhão de tokens: Escrita em cache com validade de 5 minutos, o padrão, e com validade de 1 hora. A escrita ocorre na criação ou recriação do prefixo, não a cada acerto.
- 1.048.576 tokens: janela de contexto do Kimi K3.2 Flash, somando pedido, histórico, instruções e espaço de geração. Não significa que qualquer documento caiba numa conversa só.
- 21 e 22 de dezembro: anúncios da Tencent e da Moonshot, respectivamente, e aprovação das restrições do Congresso em 21 de dezembro, segundo a matéria de 22 de dezembro.
- 16 de julho de 2026: data de lançamento do K3, o modelo principal da Moonshot.
- 16 de novembro de 2026: divulgação da regra final provisória do BIS sobre acesso remoto a chips e servidores americanos avançados.
- 2027: ano em que a Bloomberg Intelligence prevê que os laboratórios dos EUA ampliem a liderança, em parte por novas medidas de comércio. É previsão, não medição.
- Zero números absolutos no anúncio da Tencent: o Hy4.1 Flash foi posicionado como uma fração do custo do Hy4 em tarefas de escritório, sem preço, unidade, tamanho da fração nem metodologia.

Fonte: <https://platform.kimi.ai/docs/pricing/chat>

## O que muda para você

A cada pergunta, o manual inteiro entra como prefixo, seguido de uma pergunta curta, e a resposta é curta também. Nesse desenho, a maior parte dos tokens é entrada, e boa parte dessa entrada é prefixo repetido.

Na tabela anunciada, a mesma massa de tokens de entrada vale US$ 0,30 por milhão sem cache e US$ 0,006 por milhão quando é parte reaproveitada do prefixo idêntico ainda válido. É o mesmo tipo de conta que os 98% representam, e ela só vale para a parte reaproveitada, nunca para o custo total da tarefa.

A saída continua a US$ 1,20 por milhão e a escrita do prefixo é cobrada quando ele é criado ou recriado, a US$ 0,30 por milhão com validade de 5 minutos ou US$ 0,60 por milhão com validade de 1 hora. Se a equipe trabalha em blocos longos e espaçados, a janela de 5 minutos pode ser recriada com frequência, e o desenho que parecia barato deixa de ser.

Exemplo: Se você reescreve o cabeçalho do prompt a cada chamada, o prefixo deixa de ser idêntico, o cache não cobre o manual inteiro e a economia de 98% desaparece para a maior parte dos tokens, ainda que o preço unitário seja o mesmo da tabela. O cache é ganho de arquitetura, não desconto garantido.

A conta deste exemplo é leitura da tabela anunciada para a futura API, ainda sem constar como disponível. No kimi.ai, nos aplicativos, no Kimi Work e no Kimi Code, a cobrança não segue essa tabela, então nada aqui substitui medir o plano em que você efetivamente testa.

Fonte: <https://platform.kimi.ai/docs/guide/context-caching>

## O que fazer hoje

O teste abaixo funciona com qualquer um dos dois modelos e não depende de a API pública estar aberta. Ele mede a sua realidade, que é o único número que você pode conferir hoje.

1. Escolha uma tarefa que se repete na sua semana e que tenha tempo contado. Faça a lista no seu calendário ou no seu fluxo de trabalho. Resultado esperado: uma única tarefa, repetível, com duração que você consegue medir.
2. Monte o teste com dados fictícios ou autorizados. Use o ambiente em que a tarefa acontece hoje, com material que você pode manusear sem risco. Resultado esperado: um conjunto de entrada fixo, que será o mesmo em toda execução.
3. Quando um dos dois modelos estiver acessível para você, rode essa tarefa nele. Resultado esperado: uma execução completa, com o resultado salvo e comparável ao que você produziria manualmente.
4. Meça três coisas na mesma execução: Qualidade do resultado, tempo total e custo efetivo. Anote as três juntas. Resultado esperado: três valores registrados para uma execução, sem os quais não há comparação possível.
5. Se o acesso for a um modelo só, dentro de um plano por assinatura, anote os limites e o consumo desse plano. Não impute a ele a tarifa por token do lançamento. Resultado esperado: o retrato do plano em que você testa, tratado como dado separado da tabela anunciada.
6. Compare dois modelos só com os dois diante de você, nas mesmas tarefas, com critérios, configuração e custo anotados. Resultado esperado: uma planilha com a mesma tarefa repetida nas duas linhas, e nenhuma conclusão extraída de uma linha só.
7. Cobre dos dois fornecedores dados comparáveis: peça custo total por tarefa e qualidade, não a promessa de marketing. Resultado esperado: um pedido escrito que você repete a cada renovação de plano ou conversa comercial.

Fonte: <https://theedgemalaysia.com/node/830650>

## O que conferir

Antes de usar qualquer número desta apostila numa decisão ou num texto seu, passe por esta lista. A maior parte dos erros de leitura nesta rodada não vem de dados errados, e sim de dados certos comparados no lugar errado.

- Preço de entrada em cache não é custo total. A tabela tem entrada, saída e escrita em rubricas separadas, e a fatura é a soma do que foi efetivamente usado.
- Tarifa anunciada para a futura API não é cobrança medida no plano em que você testa. O kimi.ai, os aplicativos, o Kimi Work e o Kimi Code não seguem a tabela por token.
- A afirmação de custo da Tencent é relativa ao Hy4, em tarefas de escritório, e vem da própria empresa. Não há preço absoluto, unidade tarifária, tamanho da fração nem metodologia publicados no anúncio, então a comparação direta com os US$ por milhão do Kimi não se sustenta.
- Teste público dentro de um produto para empresas não é lançamento comercial irrestrito. Acessar o WorkBuddy não equivale a ter o Hy4.1 Flash liberado.
- A monetização por assistente empresarial aparece como estratégia descrita, não como resultado financeiro demonstrado.
- Nenhum anúncio publicado demonstra economia efetiva no custo de um usuário específico. Redução relativa de custo anunciada por uma empresa não é conta fechada.
- A descrição do K3 como concorrente das ofertas de topo da OpenAI e da Anthropic é a leitura da reportagem, não equivalência em toda tarefa. A própria Moonshot mantém o K3.1 Pro à frente nas tarefas difíceis e admite diferença de desempenho entre o Flash e outros modelos de fronteira, com magnitude que muda conforme a tarefa.
- Os 98% de economia valem para a parte reaproveitada do prefixo, não para o custo total nem para qualquer entrada repetida, e o cache só reaproveita prefixo idêntico que continua válido.
- Todos os valores divulgados são antes dos impostos aplicáveis.
- O Hy4.1 Flash está em teste público via a plataforma empresarial WorkBuddy; não há informação sobre API pública nem sobre pesos abertos.
- As cinco empresas citadas aparecem em contextos diferentes, e nem todas lançaram versão Flash em sequência. Não se conclui a partir da lista que disputem preço com as mesmas tarifas.
- Em Washington, separe o que foi aprovado, o que estava em elaboração na matéria de 22 de dezembro e o que foi publicado pelo BIS em 16 de novembro de 2026. A regra do BIS não é a norma em elaboração, e não atribua vigência nem ausência de publicação posterior a essa norma sem confirmação oficial.

Fonte: <https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology>

## Glossário

- Token: Unidade de processamento e de cobrança dos modelos de linguagem; o texto, a imagem e o vídeo são quebrados em tokens antes de entrar no modelo.
- Prompt: O texto que você envia ao modelo para pedir uma tarefa, incluindo instruções, contexto e pergunta.
- API: A porta programática pela qual um sistema chama o modelo; é o acesso usado por automações e produtos, e é para essa porta que a tabela por token foi anunciada.
- Cache de contexto: A guarda de um trecho já processado, cobrada a preço de acerto quando a requisição recomeça pelo mesmo prefixo.
- Prefixo: O começo idêntico e contínuo de uma entrada, que é a parte reaproveitável pelo cache.
- Acerto de cache: O caso em que a requisição encontrou no cache o prefixo que ela precisa; o acerto renova a validade do trecho.
- Escrita em cache: A criação ou a recriação de um prefixo elegível, cobrada em rubrica própria na tabela anunciada.
- Janela de contexto: O limite total de tokens que cabem numa interação, somando pedido, histórico, instruções e espaço de geração.
- Benchmark: Ranking público de teste, em que modelos são comparados nas mesmas avaliações.
- Modelo de fronteira: O modelo de maior capacidade disponível no estado da arte, usualmente o mais caro e mais lento.
- Modelo principal ou carro-chefe: O modelo topo de linha de uma família, usado como referência interna para comparar as variantes.
- Pesos abertos: A publicação dos números treinados de um modelo, para que outras pessoas o rodem ou inspecionem por conta própria.
- Plano por assinatura: Cobrança fixa por período ou por uso dentro de um produto, que não segue a tabela por token da API.
- Data center: O prédio com os servidores que fazem o processamento de IA.
- BIS: A agência americana de controle de exportações, que publicou em 16 de novembro de 2026 a regra final provisória sobre acesso remoto.
- Regra final provisória: Tipo de medida regulatória americana que já produz efeitos enquanto passa por eventual revisão, diferente de uma norma ainda em elaboração.
- Assistente empresarial: Produto de IA que executa tarefas internas de uma equipe dentro de uma plataforma de empresa, caso do WorkBuddy.

Fonte: <https://platform.kimi.ai/docs/guide/context-caching>

## Para onde ir depois

- Releia o anúncio oficial do Kimi K3.2 Flash em https://www.kimi.ai/blog/kimi-k3-2-flash para conferir o escopo declarado do lançamento e os planos em que ele chegou.
- Abra a documentação de tarifas em https://platform.kimi.ai/docs/pricing/chat e refaça a conta da sua tarefa mais frequente com os seus próprios volumes, tratando os valores como anunciados para a futura API.
- Consulte a documentação de cache de contexto em https://platform.kimi.ai/docs/guide/context-caching antes de redesenhar suas chamadas para maximizar prefixo estável.
- Use o guia de primeiro uso em https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart para entender o caminho de acesso indicado pela documentação, que manda contactar vendas.
- Compare a trajetória da família Kimi lendo o blog oficial do K3 em https://www.kimi.ai/blog/kimi-k3, de 16 de julho de 2026.
- Acompanhe a linha Hunyuan em https://hunyuan.tencent.com e o WorkBuddy em https://www.workbuddy.cn/ para ver quando o teste público muda de escopo.
- Volte à regra do BIS em https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology sempre que seu projeto envolver acesso remoto a computação americana.
- Retome a reportagem da Bloomberg em https://www.bloomberg.com/news/articles/2026-12-22/moonshot-unveils-new-ai-model-with-focus-on-speed-affordability-mxy2v6q2 e a versão d'O Edge Malaysia em https://theedgemalaysia.com/node/830650 para situal o contexto completo das cinco empresas.
- Pratique: Rode a tarefa do passo a passo com o modelo que você já tem hoje, preencha as três medidas e guarde o resultado como linha de base para quando um dos dois Flash chegar até você.

Fonte: <https://theedgemalaysia.com/node/830650>

## Além do vídeo

- A apuração consolidateda semana circula como matéria de 22 de dezembro, republicada n'O Edge Malaysia em 23 de dezembro de 2026.
- A Tencent é descrita na reportagem como empresa de mídia social e jogos, e o WorkBuddy aparece no texto como o nome em que a estratégia de assistente empresarial se concentra.
- A Moonshot é apresentada como o laboratório de Pequim que chamou atenção global em julho, com o K3, e a estreia é descrita como avanço significativo do que as concorrentes chinesas conseguem na faixa de topo.
- A matéria situa a norma do Departamento de Comércio depois de um movimento anterior, de novembro, que colocou restrições semelhantes sobre vários outros países, sem identificar esse movimento como o mesmo ato da regra do BIS.
- O vídeo não chegou a listar explicitamente as quatro rubricas anunciadas pela Moonshot como conjunto: entrada, saída, acerto e escrita de cache.
- O vídeo não detalhou que a cobrança de cache é ativada automaticamente na API para os prefixos que atendem aos requisitos, deslocando o trabalho para o desenho das chamadas.
- O vídeo não explorou o efeito de a janela de contexto incluir o espaço de geração, o que reduz o espaço realmente disponível para documento.
- O vídeo não tratou do custo de rodar pesos abertos.
