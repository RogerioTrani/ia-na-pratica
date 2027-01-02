# Você pode baixar o Ergo, da Amazon, de graça

_2027-01-02 · noticia_

A Amazon liberou para download gratuito o Ergo, um modelo de IA com 1,1 trilhão de parâmetros e uso comercial permitido. Esta apostila explica o que são pesos abertos, quanto custa rodar o Ergo na nuvem da Amazon e por que a velocidade mais alta depende dos chips da casa. Você vai entender a conta por milhão de tokens, a diferença entre a velocidade anunciada e a medida, e o lugar do Ergo diante dos modelos fechados e dos abertos chineses. Depois de ler, você consegue comparar o custo do seu modelo atual com o do Ergo e sabe o que conferir na licença antes de testar.

## O fato

A Amazon apresentou o Ergo em 1º de dezembro de 2026, em Las Vegas, na maior conferência anual da Amazon Web Services, a divisão de nuvem da empresa. O modelo tem 1,1 trilhão de parâmetros, e o arquivo está liberado para quem quiser baixar e usar, com uso comercial permitido. Quem subiu ao palco foi Peter De Santis, o executivo que comanda ao mesmo tempo os modelos de inteligência artificial e os chips da Amazon. Essa combinação de funções explica boa parte do lançamento.

O Ergo foi feito para escrever código e para trabalhar como agente, o tipo de inteligência artificial que recebe uma tarefa longa, planeja, usa ferramentas e confere o próprio resultado. O treino usou algumas das máquinas mais caras do planeta, e o resultado desse treino agora pode ser baixado de graça. Para quem programa ou tem uma empresa, o anúncio junta duas coisas que raramente andam juntas: um modelo grande e a liberdade de rodá-lo onde quiser.

## Por que isso importa

Um modelo de inteligência artificial é, no fundo, um arquivo gigantesco de números. Esses números se chamam pesos, e neles fica tudo o que o modelo aprendeu. Produzir esse arquivo custa centenas de milhões de dólares em computação. Quando uma empresa libera os pesos para download, ela entrega o próprio modelo, e quem baixa passa a ter em mãos o mesmo arquivo que roda nos servidores da empresa.

A OpenAI guarda os pesos do GPT a sete chaves, e a Anthropic faz o mesmo com o Claude. Nesse arranjo, você paga para usar, pergunta por pergunta, sem nunca receber o arquivo. É como comprar uma fatia de bolo sem nunca ver a receita. A Amazon entregou a receita: com os pesos do Ergo em mãos, você roda o modelo nos seus próprios computadores e deixa de depender do servidor de outra empresa para cada resposta.

Essa diferença muda a conta e o controle. Quem tem o arquivo decide onde rodar, pode ajustá-lo com os próprios dados e sabe o que acontece com as informações que envia. Quem usa um modelo fechado terceiriza essas decisões junto com o processamento. O lançamento do Ergo coloca uma opção de peso aberto no mercado em que as opções mais fortes eram fechadas ou vindas da China.

## O que a licença permite

A licença do Ergo permite usar o modelo comercialmente, treinar em cima com os dados da sua empresa e rodar nos seus próprios computadores. Qualquer pessoa pode baixar o arquivo, modificar o modelo e colocá-lo dentro de um produto para vender. Existe uma política de uso aceitável, como em quase toda licença desse tipo, com regras sobre o que se pode fazer com o modelo.

Na prática, isso significa que uma empresa pode pegar o Ergo, ajustá-lo com documentos internos e usá-lo num produto pago sem pedir autorização por uso. O ajuste com dados próprios é o caminho para um modelo que conhece o vocabulário e os processos da empresa. Antes de adotar, leia o texto da licença com atenção ao uso comercial e à política de uso aceitável, porque é ali que estão as condições do seu caso.

## Um modelo para código e agentes

![O agente recebe a tarefa, quebra em etapas, usa ferramentas e confere antes de entregar.](figuras/04-um-modelo-para-codigo-e-agentes.png)

_O agente recebe a tarefa, quebra em etapas, usa ferramentas e confere antes de entregar._

O Ergo mira dois usos: escrever código e trabalhar como agente. Um agente recebe uma tarefa longa, quebra em etapas, usa ferramentas e confere o próprio resultado antes de entregar. Esse modo de trabalho pede um modelo que sustente várias etapas seguidas, e é exatamente o terreno em que a Anthropic colocou o centro da estratégia do Claude.

O tamanho ajuda a entender o custo de rodar. O Ergo tem 1,1 trilhão de parâmetros no total, mas usa só 55 bilhões para cada palavra que gera, mais ou menos 5% do arquivo. Como cada palavra passa por uma fração dos números, o modelo roda mais rápido e exige menos computação por resposta do que o tamanho total sugere. É essa fração ativa que torna o Ergo rápido e barato de rodar, mesmo sendo enorme.

## O preço na nuvem

![Preço por milhão de tokens do Ergo e do Claude Opus 5.5 na entrada e na saída.](figuras/05-o-preco-na-nuvem.png)

_Preço por milhão de tokens do Ergo e do Claude Opus 5.5 na entrada e na saída._

Quem não quiser rodar o Ergo sozinho pode usar a nuvem da Amazon, onde a empresa roda o modelo e cobra por uso. A unidade da conta é o token, um pedaço de texto, e o preço é por milhão deles. Na entrada, o que você envia, o Ergo custa US$ 1 por milhão de tokens; na saída, o que ele responde, US$ 3 por milhão. A Amazon fez questão de avisar que não é preço promocional.

A comparação direta é com o Claude Opus 5.5, o modelo mais avançado da Anthropic, que custa US$ 4 na entrada e US$ 20 na saída. Nessa conta, o Ergo sai 75% mais barato no que você envia e 85% mais barato no que ele responde. O percentual mede preço por token, e não qualidade da resposta nem custo por tarefa concluída: um modelo que erra mais pode sair caro mesmo com o token mais barato. Use os percentuais como ponto de partida da comparação e teste nas suas tarefas antes de trocar.

## A velocidade e o chip Trainium

Segundo a Amazon, o Ergo gera mais de 400 tokens por segundo na nuvem da empresa, rodando no chip Trainium 3. Tokens por segundo medem a velocidade da resposta: quanto mais alto o número, mais texto chega por segundo. Para comparar, os modelos mais avançados do mercado costumam responder entre 50 e pouco mais de 100 tokens por segundo. O número que virou manchete foi outro: 2.200 tokens por segundo num modo chamado turbo.

O turbo só existe num sistema novo da Amazon, o Trainium 3 SR, que junta o chip da empresa com outro chip feito para segurar o modelo numa memória ultrarrápida. Esse sistema ainda está em prévia limitada e não tem preço anunciado. Uma empresa independente de medição, a Artificial Analysis, testou o Ergo na nuvem da Amazon e chegou a 277 tokens por segundo, bem abaixo dos mais de 400 anunciados. Rápido, sim, mas o número medido fica abaixo do número da empresa.

O Trainium é a família de chips que a Amazon desenvolve há anos, e quase toda a inteligência artificial do mundo hoje roda em chips da Nvidia, inclusive dentro da própria Amazon. Se você tentar rodar o Ergo numa placa comum da Nvidia, funciona, mas nas palavras do próprio diretor de tecnologia de inteligência artificial da Amazon, não nessas velocidades. O Ergo funciona como um test drive: você baixa, gosta e descobre que o carro anda muito mais rápido na estrada da Amazon. O download é gratuito; a velocidade mais alta está no hardware da casa.

## O treino passou pela Nvidia

O Ergo, criado para mostrar a força dos chips da Amazon, não foi pré-treinado neles. A etapa mais pesada do treinamento, em que o modelo aprende a base, rodou em clusters de placas de vídeo da Nvidia. Os chips da Amazon entraram só na fase seguinte, a de ajuste do modelo. Nada disso é escondido, e o detalhe ajuda a ler o anúncio com calma: a vitrine dos chips da casa ainda depende do territory da Nvidia para nascer.

Bezos escreveu que as pessoas estão dormindo no nosso negócio de silício. O plano por trás da frase é concreto: a Amazon promete a próxima geração do chip para o segundo semestre de 2027, com 10 vezes o poder de computação do atual, e planeja começar a vender esses sistemas para clientes colocarem nos seus próprios data centers mais ou menos na mesma época. A empresa quer vender a pá, além de alugá-la, e o Ergo é a vitrine dessa pá.

## A Anthropic e o dinheiro que volta

![Investimento na Anthropic desde 2023, IPO em 19 de novembro e o modelo grátis lançado depo](figuras/08-a-anthropic-e-o-dinheiro-que-volta.png)

_Investimento na Anthropic desde 2023, IPO em 19 de novembro e o modelo grátis lançado depo_

A Amazon começou a investir na Anthropic, a dona do Claude, em 2023, e até hoje foram cerca de US$ 18 bilhões. Em 19 de novembro, a Anthropic estreou na bolsa no maior IPO da história, e a fatia da Amazon chegou a valer mais de US$ 200 bilhões no primeiro dia de negociação. Menos de duas semanas depois, a Amazon lançou um modelo de graça feito para programação e agentes, exatamente as duas áreas que a Anthropic colocou no centro da estratégia do Claude.

O dinheiro, porém, passa pelo mesmo lugar. Quando você usa o Claude, ele roda em boa parte nos servidores da Amazon, e a Anthropic se comprometeu a gastar pelo menos US$ 110 bilhões com a nuvem da Amazon até 2036. Quem paga o Claude repassa uma parte desse valor para a Amazon. Quem troca o Claude pelo Ergo para economizar provavelmente vai rodar o Ergo onde ele é mais rápido, na nuvem da Amazon. A empresa ganha se o Claude vencer e ganha se o Claude perder.

O próprio vice-presidente de chips da Amazon admitiu a convivência: dentro da empresa, os engenheiros usam o Claude em alguns casos e o Ergo quando o que importa é o tempo e o custo por tarefa. Os dois pagam aluguel no mesmo prédio. Para quem decide qual modelo usar, o recado útil é esse: a escolha pode ser por tarefa, e não por torcida.

## A pressão sobre a OpenAI

No mesmo dia em que o Ergo foi lançado, o Financial Times e outros veículos relataram que a OpenAI estava com dificuldade para fechar uma rodada de US$ 20 bilhões, mesmo depois de reduzir o valor que pedia pela empresa. Para quem vive de cobrar pelo modelo, um concorrente decente que custa zero para baixar não é uma boa notícia. A pressão recai sobre o modelo de negócio, não sobre um anúncio isolado.

Isso não quer dizer que o Ergo seja o melhor modelo do mundo. Na tabela publicada pela própria Amazon, os modelos líderes da Anthropic e da OpenAI continuam bem à frente em várias tarefas. O Ergo não precisa vencer os líderes: precisa ser bom o bastante e barato o bastante para uma empresa pensar duas vezes antes de pagar US$ 20 por milhão de tokens de saída. Essa é a régua pela qual o lançamento deve ser medido.

## O concorrente chinês e a questão dos dados

Os melhores modelos abertos do mercado são chineses. Enquanto as empresas americanas guardavam seus pesos, laboratórios da China passaram os últimos anos liberando modelos abertos cada vez mais fortes, e empresas do mundo inteiro começaram a usar. Bezos escreveu que, comparado a todos os modelos abertos, o Ergo é o número um ou o número dois nos testes. Na tabela publicada pela própria Amazon, o Kimi, da Moonshot, fica à frente do Ergo em oito dos 12 testes listados. No teste de programação mais citado, o Kimi faz 77,9 pontos e o Ergo 74,2. Das quatro vitórias do Ergo, três vêm de testes criados pela própria Amazon. Onde o Ergo é número um sem discussão é entre os modelos abertos americanos.

Esse recorte é o produto. Em Washington, o governo tem estudado colocar laboratórios chineses de inteligência artificial numa lista de restrições, o que obrigaria empresas americanas a pedir licença para usar esses modelos; também se discutiu exigir que as empresas declarem quando usam um modelo chinês. Segundo De Santis, é exatamente isso que preocupa os clientes, que querem uma opção feita nos Estados Unidos que possam rodar onde quiserem. São discussões em curso, e não regras em vigor.

Existe um segundo medo, mais silencioso: o que acontece com tudo o que você manda para o modelo. Código, documentos, estratégias e ideias passam pelos servidores de outra empresa quando o modelo é fechado, e ninguém consegue verificar direito o que acontece com esses dados depois. Com um modelo aberto rodando na sua própria infraestrutura, esse problema praticamente desaparece. Na nuvem da Amazon, a empresa promete que o Ergo roda sem guardar nem acessar seus dados. O Ergo foi desenhado para ser a escolha segura de quem receia o modelo chinês e não quer entregar seus segredos para ninguém.

## A estratégia do complemento

A jogada de dar uma coisa de graça para vender outra costuma ser contada com a história da Gillette, que daria o aparelho de graça para vender lâminas para sempre. Em 2011, um professor de direito da Universidade de Chicago foi atrás dos registros históricos e descobriu que, no período em que a Gillette tinha as patentes, entre 1904 e 1921, ela não fez isso: o aparelho não era vendido barato. A empresa só passou a fazer algo parecido depois que as patentes expiraram, para acompanhar a concorrência. A lição mais famosa dos negócios é, em boa parte, um mito.

A ideia por trás dela, porém, é real e tem nome melhor. Em 2002, o programador Joel Spolsky escreveu um ensaio que virou referência no Vale do Silício com uma tese simples: a demanda por um produto aumenta quando o preço dos seus complementos cai. Complemento é aquilo que se compra junto, como carro e gasolina. Empresas de tecnologia que gastam fortunas com software aberto fazem isso por estratégia, tornando barato aquilo que complementa o seu produto. O Google aplicou a lógica no Android, deu o sistema para os fabricantes de celular e ganhou um mundo de gente usando a busca e os serviços do Google. A Meta fez algo parecido com os modelos Llama, e em 2024 Mark Zuckerberg escreveu que as empresas não querem ficar presas a um fornecedor fechado e que abrir os modelos era bom para a Meta.

Aplicada à Amazon, a conta fecha. O produto da empresa é a computação: os chips e a hora de servidor na nuvem. O modelo é o complemento, e quanto mais barato e mais comum for o modelo, mais gente vai precisar de onde rodar. O Ergo é o barbeador da história, e a lâmina é a nuvem da Amazon, que já é um negócio enorme. O download gratuito empurra demanda para o lado que a empresa cobra.

## As duas leituras da jogada

A primeira leitura é a da jogada de eficiência. Um analista da More Insights resumiu assim: a Amazon percebeu que a vantagem dela está no custo e na eficiência, e com o Ergo leva o manual do varejo para a inteligência artificial, com preço baixo, volume enorme e margem construída na escala. A empresa prevê gastar cerca de US$ 220 bilhões em investimentos só neste ano, boa parte em data centers, e esses data centers precisam de clientes. Um modelo grátis que roda melhor nos chips da casa é uma forma de enchê-los.

A segunda leitura é a do aperto. A Amazon passou anos tentando competir de frente com a OpenAI e a Anthropic com os modelos da família Nova e não conseguiu. Em julho, fechou o seu laboratório de inteligência artificial geral em São Francisco e cortou equipes, e colocou a maior parte dos modelos Nova em modo de manutenção. Na nuvem, segundo a Synergy Research, a fatia da Amazon no mercado mundial caiu de 29% para 26% em um ano, enquanto o Google avança. O mercado reagiu com frieza: segundo a imprensa financeira, a ação subiu cerca de 2% com o anúncio e devolveu o ganho. Um analista da Forrester foi direto: o Ergo mantém a Amazon no jogo dos modelos, mas não passa ninguém.

As duas leituras podem ser verdade ao mesmo tempo. A Amazon pode estar atrás na corrida mais famosa e, ainda assim, bem posicionada para cobrar de todos que correm. Para quem avalia o lançamento, vale separar o que é fato medido do que é interpretação de analista: os números de nuvem e de investimento são fatos, e as duas leituras são hipóteses sobre a estratégia.

## Os números

- 1,1 trilhão de parâmetros: tamanho total do Ergo; cada palavra gerada usa 55 bilhões, mais ou menos 5% do total, o que explica o custo menor por resposta.
- US$ 1 por milhão de tokens de entrada e US$ 3 por milhão de saída: preço do Ergo na nuvem da Amazon, que a empresa diz não ser promocional.
- US$ 4 na entrada e US$ 20 na saída: preço do Claude Opus 5.5; na conta direta por token, o Ergo sai 75% mais barato na entrada e 85% na saída, sem medir qualidade.
- Mais de 400 tokens por segundo: velocidade anunciada pela Amazon para o Ergo no Trainium 3; a Artificial Analysis mediu 277 na nuvem da Amazon, abaixo do anunciado.
- 2.200 tokens por segundo: modo turbo, exclusivo do sistema Trainium 3 SR, em prévia limitada e sem preço anunciado; não dá para planejar custo com ele hoje.
- 77,9 a 74,2: pontos do Kimi e do Ergo no teste de programação mais citado, na tabela da própria Amazon; um teste só não mede o modelo inteiro.
- Oito dos 12 testes: Quantos o Kimi vence na tabela da Amazon; três das quatro vitórias do Ergo vêm de testes criados pela própria Amazon.
- US$ 46 bilhões: Faturamento da AWS no terceiro trimestre de 2026, com crescimento de 39%, o ritmo mais rápido em quase cinco anos.
- Quase US$ 18 bilhões: Lucro operacional da AWS em três meses, o tamanho do negócio que o Ergo complementa.
- Cerca de US$ 220 bilhões: investimentos previstos pela Amazon só neste ano, boa parte em data centers que precisam de clientes.
- De 29% para 26%: Queda da fatia da Amazon no mercado mundial de nuvem em um ano, segundo a Synergy Research, enquanto o Google avança.
- Cerca de US$ 18 bilhões: total investido pela Amazon na Anthropic desde 2023; a fatia chegou a valer mais de US$ 200 bilhões no primeiro dia do IPO.
- Pelo menos US$ 110 bilhões até 2036: compromisso de gasto da Anthropic na nuvem da Amazon, o caminho pelo qual o dinheiro do Claude volta para a Amazon.

## O que muda para você

Para quem programa ou tem uma empresa, a resposta é custo e controle. Um modelo forte pode ser baixado e rodado nos seus próprios servidores sem mandar seus dados para fora, e quem prefere a nuvem tem uma alternativa bem mais barata do que pagar por cada pergunta aos modelos fechados. A decisão concreta é comparar o que você paga hoje com o custo de rodar o Ergo, dentro ou fora da nuvem da Amazon.

Imagine que sua equipe paga hoje US$ 4 por milhão de tokens de entrada e US$ 20 de saída pelo Claude Opus 5.5. Ao trocar pelo Ergo na nuvem da Amazon, a conta direta por token fica 75% menor na entrada e 85% menor na saída. Se o trabalho envolve código e documentos sensíveis, existe ainda a opção de baixar o modelo e rodar nos computadores da empresa, sem enviar o contexto para fora. A troca pede teste nas suas tarefas, porque na tabela da própria Amazon os modelos líderes seguem à frente em várias delas.

## O que fazer hoje

1. Anote o que você paga hoje por milhão de tokens de entrada e de saída no modelo fechado que usa. O resultado é a base da comparação com o Ergo.
2. Leia a licença do Ergo antes de testar, com atenção ao uso comercial e à política de uso aceitável. O resultado é saber se o uso que você planeja é permitido.
3. Compare o custo de rodar o Ergo nos seus próprios computadores com o preço da nuvem da Amazon, de US$ 1 por milhão de tokens de entrada e US$ 3 de saída. O resultado é a decisão de onde rodar.
4. Se dados sensíveis são a preocupação, avalie rodar o modelo na infraestrutura da empresa; na nuvem da Amazon, a promessa é não guardar nem acessar seus dados. O resultado é um caminho escolhido para o contexto do seu trabalho.

## O que conferir

- Velocidade: Os mais de 400 tokens por segundo são número da Amazon, e a Artificial Analysis mediu 277. O turbo de 2.200 só existe no Trainium 3 SR, em prévia limitada e sem preço, então não entra na conta de custo hoje.
- Hardware: Em placa comum da Nvidia o Ergo funciona, mas não nessas velocidades, segundo o diretor de tecnologia de inteligência artificial da Amazon.
- Benchmarks: A frase de Bezos sobre número um ou número dois vale entre modelos abertos; na tabela da Amazon, o Kimi fica à frente em oito dos 12 testes, e três das quatro vitórias do Ergo vêm de testes criados pela própria Amazon.
- Preço: A Amazon diz que US$ 1 e US$ 3 não são promocionais; os percentuais de 75% e 85% comparam preço por token com o Claude Opus 5.5 e não medem qualidade nem custo por tarefa concluída.
- Licença: O uso comercial é permitido com política de uso aceitável; leia o texto inteiro antes de adotar o modelo num produto.
- Dados: A promessa de não guardar nem acessar dados vale para a nuvem da Amazon; rodar na própria infraestrutura mantém o contexto dentro de casa.
- Regulação: As restrições a laboratórios chineses e a exigência de declarar uso de modelo chinês estão em estudo e discussão no governo americano, não em vigor.
- Estratégia: A leitura de eficiência e a leitura de aperto são interpretações de analistas; os números de nuvem e de investimento são fatos, as duas leituras são hipóteses.

## Glossário

- Pesos: Os números que guardam tudo o que um modelo de IA aprendeu; baixar os pesos é ter o modelo.
- Parâmetros: Cada um desses números; o Ergo tem 1,1 trilhão.
- Pesos abertos: Modelo cujo arquivo é liberado para download, uso e modificação.
- Modelo fechado: Modelo cujo arquivo fica com a empresa; você paga para usar, pergunta por pergunta.
- Token: Um pedaço de texto; a cobrança e a velocidade são medidas por token.
- Tokens por segundo: Quantos pedaços de texto o modelo gera em um segundo; mede a velocidade da resposta.
- Agente: IA que recebe uma tarefa longa, planeja, usa ferramentas e confere o próprio resultado.
- Pré-treino: A etapa mais pesada do treinamento, em que o modelo aprende a base.
- Ajuste: Etapa seguinte ao pré-treino, em que o modelo é refinado, por exemplo com dados da sua empresa.
- Nuvem: Computadores de outra empresa que você aluga pela internet e paga pelo uso.
- Contexto: Tudo o que você manda para o modelo, como código, documentos e ideias.
- Política de uso aceitável: Regras que limitam o que se pode fazer com o modelo, mesmo com uso comercial permitido.
- Complemento: Produto que se compra junto de outro; quando fica mais barato, aumenta a demanda pelo produto principal.
- IPO: Primeira venda de ações de uma empresa na bolsa.
- Prévia limitada: Acesso restrito a um produto ainda em teste, sem disponibilidade geral.

## Para onde ir depois

- Amanhã, leia a licença do Ergo com atenção aos trechos de uso comercial e de política de uso aceitável, antes de qualquer teste.
- Pratique a conta por milhão de tokens com o seu uso real: some entrada e saída separadamente e compare com o que você paga hoje pelo modelo fechado.
- Se a sua empresa tem infraestrutura própria, teste o Ergo numa tarefa de código e compare o resultado com o do modelo atual antes de decidir a troca.
- Acompanhe a prévia do Trainium 3 SR e a próxima geração de chips prometida para o segundo semestre de 2027, porque a velocidade anunciada depende desse hardware.

## Além do vídeo

- Jeff Bezos anunciou o modelo pessoalmente numa sequência de quatro posts: o primeiro apresentava o Ergo, o segundo trazia os números e o terceiro falava de chips.
- O projeto do Ergo começou há menos de um ano, e o modelo é o primeiro resultado dele.
- O exemplo de complemento com passagem para Miami e quarto de hotel: se a passagem fica mais barata, mais gente viaja e o hotel pode cobrar mais.
