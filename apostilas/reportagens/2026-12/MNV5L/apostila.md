# Por que a sanção não segurou a Huawei?

_2026-12-28 · reportagem_

Este material reconstrói o caso da Huawei e o transforma em método: como uma dependência crítica de fornecedor deixa de ser medo difuso e passa a ser projeto com nome, escopo, dono e prazo. Você vai entender o corte de 16 de maio de 2019, a prisão que veio antes dele, por que um chip de 7 nanômetros fabricado na China sem máquina EUV virou símbolo e o que o HarmonyOS mudou na prática. Depois, aplica o mesmo raciocínio às três dependências mais comuns num trabalho de hoje: o modelo de IA que escreve e atende por você, a nuvem que guarda seus arquivos e bancos de dados, e a empresa que processa seu cartão, Pix e boleto. No fim da leitura, você tem os endereços oficiais de cada alternativa, o teste concreto para rodar em cada uma e a data marcada para cobrar quem executa.

## O contexto

A Huawei carregava tecnologia americana dentro do produto que vendia, em quantidade enorme. Não era uma peça eventual: era parte do funcionamento do celular que saía da fábrica. Quando os Estados Unidos cortaram esse acesso, em 16 de maio de 2019, a leitura mais comum foi de que não havia saída possível para uma empresa cujo produto dependia de software e de cadeia de fabricação controlados por outro país.

A resposta da empresa não foi esperar. Foi dar à ameaça um nome de projeto: Delete America. A diferença entre um medo e um projeto é toda aí. Medo se comenta; projeto tem escopo dizendo o que sai de cima dele, dono com nome escrito e data em que alguém cobra. A meta era eliminar tecnologia americana de pontos vitais do ecossistema para reduzir vulnerabilidades que eram existenciais, e junto disso vieram pesquisa e desenvolvimento em escala, reorganização do portfólio e diversificação em nuvem, IA e carros.

Interesse desse caso para quem trabalha com tecnologia hoje é direto: quase todo fluxo depende de um único fornecedor. Um modelo de IA escreve, resume e atende cliente no seu lugar; a nuvem guarda arquivos, bancos de dados e sistemas; a processadora faz o cartão, o Pix e o boleto chegarem até você. Nenhum desses três aceita hoje o seu trabalho sem um contrato com outra empresa no meio. A Huawei é o mesmo problema na escala máxima, com sanção de país no lugar de mudança de preço.

Este texto percorre o caso com datas, nomes e a parte técnica explicada, e fecha com o método aplicado a essas três dependências, com o endereço oficial de cada alternativa e o teste que você pode agendar. A promessa é te dar o hábito de transformar aperto no peito em semana de trabalho.

## O corte de 16 de maio de 2019

O corte tem data. Em 16 de maio de 2019 a Huawei entrou na Entity List, a lista de restrição dos Estados Unidos. Entrar nessa lista significa que empresas americanas passam a ter autorização barrada para fornecer determinados itens e serviços à empresa listada. Na prática, o fornecimento deixa de ser comercial e passa a ser decisão de governo.

A partir dali o Google suspendeu o licenciamento dos serviços móveis do Android, o pacote que leva a Play Store e os serviços de conta ao aparelho. Um detalhe importa muito para entender o tamanho do estrago: os aparelhos já vendidos mantiveram os serviços; o corte atingiu os modelos novos. Quem já tinha o celular continuou usando. Quem ia comprar não teria loja de aplicativos, e uma loja de aplicativos é o que faz um smartphone acumular funções ao longo dos anos. O celular liga, mas para de evoluir.

O bloqueio não parou no software. A cadeia global de semicondutores, a indústria que fabrica os chips, também travou, e esse é o ponto mais duro do caso: software se reescreve, fábrica de chip não se improvisa. É por comparar esses dois níveis que o caso é útil. Perder o acesso a um serviço é um problema de substituição; perder acesso a uma máquina que ninguém mais no mundo faz é um problema de física e de prazo.

Imagine que você depende de um serviço que entra no seu produto como caixa preta, sem cópia e sem alternativa testada. A dor está na impossibilidade de dizer quando o serviço volta. É esse tipo de dependência que o restante deste texto ensina a mapear no seu próprio trabalho.

## A escalada: a prisão que veio antes do corte

A escalada veio antes do corte. Em 1º de dezembro de 2018, Meng Wanzhou foi presa em Vancouver, sob acusação de fraude ligada a negócios com o Irã. O nome entrou nas disputas de sanções e transformou um conflito comercial em crise geopolítica. Ela voltou à China em setembro de 2021, depois de acordo com os promotores americanos.

Esse detalhe de cronologia muda a interpretação de tudo que veio depois: a restrição de 2019 não foi um evento isolado e negociável, foi parte de uma disputa que já passava pela via judicial e pela diplomacia. Para uma empresa, é aqui que a conta muda de dono. O risco sai da mesa de compras, onde se resolve com contrato, preço e cláusula, e entra na diplomacia, onde não há mesa sua.

A consequência prática é uma frase que vale para qualquer fornecedor crítico: quando o risco deixa de ser comercial, esperar deixa de ser uma opção. Quem espera está apostando numa decisão que não controla, tomada por quem não responde pela sua operação. No caso Huawei, a aposta tinha nome e sobrenome e estava em outro continente.

Traga isso para dentro. Uma dependência só é risco de verdade quando o gatilho dela não depende de você: a versão que muda sem aviso, o limite de uso que aperta, a conta que trava, o processador que sai do ar no meio da tarde. O teste para saber se você tem uma dessas é perguntar quem decide, não quanto custa.

## Agosto de 2023: o chip que a Huawei não anunciou

Em agosto de 2023 a Huawei voltou ao jogo com o Mate 60 Pro. Dentro dele havia um chip 5G de 7 nanômetros, o Kirin 9000s, projetado pela HiSilicon e fabricado pela SMIC no processo chamado N+2. A empresa não anunciou esse detalhe no lançamento: quem mostrou o chip foi um desmanche da TechInsights, análise física do aparelho feita por terceiros.

Por que isso virou símbolo: É a definição de soberania tecnológica em um único objeto. Soberania tecnológica é conseguir fazer sozinho o que antes só entrava importado. Um celular com 5G construído com芯片 projetado dentro de casa e fabricado dentro de casa, depois de um bloqueio que atingiu justamente essa cadeia, contraria a expectativa de que o corte seria definitivo.

O modo como a informação chegou também ensina algo sobre como ler casos assim. Especificação que a empresa não anuncia e que aparece em desmanche independente é um dado com natureza diferente de um dado de catálogo oficial. Ela prova que o chip existe naquele aparelho; não prova volume de produção, nem custo, nem rendimento, nem disponibilidade em outros modelos. Separar o que o objeto mostra do que o processo industrial consegue sustentar é exatamente a distância entre um marco e uma vitória.

Para quem acompanha o tema de IA e infraestrutura, o ponto é de método: anúncio de capacidade e capacidade verificada são coisas distintas, e a segunda costuma chegar depois, por fora, em forma de análise de terceiros.

## Por que fazer 7 nanômetros sem EUV é o ponto duro

![A luz projeta o circuito sobre a camada sensível do wafer, e o que a luz atingir vira tran](figuras/05-por-que-fazer-7-nanometros-sem-euv-e-o-p.png)

_A luz projeta o circuito sobre a camada sensível do wafer, e o que a luz atingir vira tran_

Chegar a 7 nanômetros passa por litografia, a técnica de gravar os circuitos dentro do chip. Pense nela como a impressão do desenho elétrico: uma fonte de luz projeta o circuito sobre uma camada sensível do wafer, e o que a luz atingir é o que vira transistor. Nanômetro aqui é a escala do traço desse desenho, e a regra geral é que traço mais fino cabe mais circuito no mesmo pedaço de silício, o que costuma significar mais desempenho e mais economia de energia por tarefa.

O caminho padrão dessa impressão usa as máquinas EUV, da ASML. A China é proibida de importar esse equipamento. Sem EUV, a Huawei fez o diferente: litografia DUV com múltipla exposição, expondo o desenho em várias passadas. Em vez de gravar o traço fino numa única projeção, o mesmo passo é repetido com alinhamento entre as exposures, o que aumenta o número de etapas de fabricação de cada chip. Justamente por isso, a pergunta que sobra é até que volume e com que rendimento isso funciona.

A comparação de escala importa: Em 2023, os chips da Apple e da Samsung já estavam em 4 nanômetros, uma geração à frente dos 7 nanômetros do Kirin 9000s. Esse dado diz que o Kirin chegou gerações atrás do estado da arte, e não diz duas coisas que as pessoas costumam concluir dele: não diz que o 7 nanômetros chinês foi fácil ou barato, e não diz que a distância vai fechar ou vai aumentar. Ele marca posição na corrida, não resultado.

O que assusta nesse episódio é a base envolvida. Você carrega um chip no bolso o dia inteiro, e é ele que decide o que seu aparelho consegue rodar. Trocar essa base inteira no meio da corrida, sem a máquina que o resto da indústria usa, é uma aposta de anos em pesquisa, pessoas e fábrica, contra concorrentes que continuam rodando com o equipamento mais moderno.

## HarmonyOS: o sistema que nasceu do corte

Cortado o acesso aos serviços do Google, a Huawei correu para o próprio caminho: o HarmonyOS, sistema operacional criado para rodar no lugar do Android. Ele foi anunciado em agosto de 2019, dois meses depois do corte, pensado para TVs e dispositivos conectados. Só em 2021 chegou aos smartphones, com o HarmonyOS 2.0. A ordem das datas conta a estratégia: começou pelo dispositivo em que a loja de aplicativos pesa menos e deixou o celular por último.

A transição foi por degraus, e isso é raro em software de plataforma. Até a versão 4 o sistema ainda usava a base aberta do Android, o que permitia rodar aplicativos existentes enquanto a base nativa crescia. A ruptura veio no HarmonyOS 5, também chamado de Next, sem nenhum aplicativo de Android. Entre 2019 e a ruptura há um trabalho contínuo de convencer gente a construir em cima do sistema novo, porque trocar de sistema exige, além de escrever código novo, conseguir desenvolvedores dispostos a publicar na nova base.

Foi nesse contexto que a Huawei precisou reconstruir seu ecossistema: acelerar o HarmonyOS, atrair desenvolvedores e tentar substituir dependências críticas de software e hardware. São frentes diferentes de uma mesma tarefa: depender menos do que pode ser cortado.

A lição de plataforma é a mais dura do caso: substituir dependência crítica custa gente construindo o alternativo, todo dia. Sistema operacional sem desenvolvedor é código parado. Sempre que você escolher um plano B, a pergunta de sobrevivência é quem continua alimentando aquele plano B quando ninguém estiver olhando.

- HarmonyOS anunciado em agosto de 2019 para TVs e dispositivos conectados.
- HarmonyOS 2.0 chega aos smartphones em 2021.
- Até a versão 4, o sistema usava a base aberta do Android.
- HarmonyOS 5/Next rompe com o Android e não roda aplicativo de Android.
- F-Droid: Loja de aplicativos de código aberto. Aurora Store: cliente alternativo da Play Store.

```
https://f-droid.org/
```

Fonte: <https://consumer.huawei.com/cn/harmonyos-next/>

## Delete America: o medo que virou escopo de trabalho

Delete America não era grito de guerra, era escopo. A meta estava escrita: eliminar tecnologia americana de pontos vitais do ecossistema para reduzir vulnerabilidades existenciais. Note o recorte nessa frase. Troca-se apenas os pontos vitais, ou seja, os componentes cuja falta prejudicaria a operação. Escopo bom é o que diz o que sai de cima da ameaça e, por consequência, o que pode ficar.

Um escopo desses exige três frentes de trabalho, e todas apareceram no caso: pesquisa e desenvolvimento em escala, reorganização do portfólio e diversificação em nuvem, IA e carros. Pesquisa e desenvolvimento é o dinheiro e a gente para criar a substituição onde ela ainda não existe. Reorganização de portfólio é decidir quais produtos suportam a troca e em que ordem. Diversificação é não deixar a empresa inteira exposta ao mesmo gargalo, abrindo frentes em que a dependência é menor ou diferente.

O efeito de nomear a ameaça é operacional, não retórico. A partir do momento em que existe um nome, a conversa sai do campo da preocupação e entra no campo do orçamento: quem faz, com que verba, contra qual lista de componentes. É o que permite transformar uma crise de fornecimento em linha de trabalho com começo, meio e cobrança.

No seu trabalho existe um medo parecido, só que ele nunca virou projeto com nome. Talvez seja o modelo que escreve os seus textos, o provedor que guarda seus dados ou a conta por onde entra o dinheiro das suas vendas. A pergunta que converte medo em escopo é sempre a mesma: o que exatamente precisa sair de cima dessa dependência para você continuar operando se ela sumir amanhã.

## O método de quatro campos: nome, escopo, dono e data

O que fez a diferença no caso Huawei cabe em quatro campos, e eles funcionam igual em qualquer escala de empresa. Nome, para a ameaça: dar nome é o que permite falar dela numa reunião sem precisar explicar tudo de novo, e é o que tira o problema do status de sensação difusa. Escopo, dizendo exatamente o que sai de cima dela: quais tarefas, quais dados, quais componentes. Dono, um responsável com nome escrito. E data, o dia em que alguém cobra.

Cada campo corrige uma falha diferente. Sem nome, o problema não entra em agenda nenhuma. Sem escopo, a tentativa de solução vira reescrever o mundo e trava no primeiro trimestre. Sem dono, todo mundo acha que alguém está cuidando, e ninguém está. Sem data, a tarefa sobrevive elegantemente como item de ata, porque não existe cobrança marcada para o responsável.

A comparação honesta é entre dois destinos possíveis de um risco. Sem dono e sem data, o medo vira mais um item de ata e você segue adiando. Com os quatro campos preenchidos, ele vira semana de trabalho: alguém faz, em tal dia, e o resultado aparece em uma tarefa concreta que você pode conferir.

Escreva os quatro campos numa linha só, ao lado do nome da dependência. Exemplo de formato: nome do risco, o que sai dele, quem responde, dia da cobrança. Sem os quatro campos preenchidos, o item ainda é uma preocupação, não um projeto. As três seções a seguir entregam a matéria-prima para preencher os campos nas dependências mais comuns.

- Nome: Como você chama essa dependência na frente dos outros.
- Escopo: O que exatamente tem de sair de cima dela.
- Dono: Uma pessoa com nome escrito, não um time.
- Data: O dia em que alguém cobra o resultado.

## Primeira dependência: o modelo de IA

Toda semana você acorda usando um modelo de IA: ele escreve, resume e atende cliente no seu lugar. É a dependência mais nova da lista e a mais fácil de subestimar, porque o custo de entrada é baixo e a troca parece igualmente barata. Não é. Preço, limite de uso e versão podem mudar sem nenhum aviso, e a mudança pode cair justamente na véspera de uma entrega.

Nomeie isso de Plano B de Modelo e escreva o escopo, que aqui tem uma pergunta precisa: quais tarefas dele são insubstituíveis hoje. Separar o que é insubstituível do que é só confortável é o trabalho. Um resumo interno aceita outro modelo sem dor; um tom de atendimento ao cliente, um prompt calibrado ou um fluxo com ferramentas podem não aceitar.

Como plano B existem o ChatGPT, o Claude, o Gemini e o OpenRouter, que reúne vários modelos numa chave só. Essa última característica é a mais interessante para teste: com uma única chave de acesso você percorre modelos diferentes sem abrir cinco contas, o que reduz o atrito de comparar saída por saída no mesmo caso real.

O passo é pequeno e tem de ser: Escolha uma tarefa pequena, defina quem testa e marque a data no calendário. O objetivo é chegar ao dia da troca sabendo o que acontece, e não achar o modelo melhor. No dia marcado, você troca de parceiro com o serviço rodando, em vez de trocar correndo no meio do incêndio.

- ChatGPT, Claude, Gemini e OpenRouter como plano B testável.
- OpenRouter reúne vários modelos numa chave só, o que barateia a comparação.
- Escopo: Listar quais tarefas do modelo são insubstituíveis hoje.
- Teste: Uma tarefa pequena, um responsável e uma data no calendário.

```
chatgpt.com
claude.ai
gemini.google.com
openrouter.ai
```

Fonte: <https://openrouter.ai/>

## Segunda dependência: a nuvem

Nuvem é o servidor que guarda arquivos, bancos de dados e sistemas na casa de outra empresa. Enquanto tudo funciona, ela é invisível. Se a conta trava ou o contrato acaba, o seu dia para exatamente na hora em que eles param, e a recuperação depende de um caminho que você não treinou.

O trabalho aqui é dar um nome à dependência e listar o que roda dentro dela, do banco de dados ao backup. Essa lista é o escopo do projeto de saída, e ela costuma surpreender: quase ninguém descobre na primeira passada que determinado backup antigo, que determinado banco de dados de teste e que determinada chave continuam vivos na conta de outra empresa.

No Google, a exportação sai pelo Takeout. O pacote volta por link no e-mail ou é salvo no Drive, no Dropbox, no OneDrive e no Box. Repare que já existe aí um destino fora da casa: você pode mandar os dados do Google para o armazenamento de outra empresa no mesmo movimento, o que transforma o Takeout em teste de cópia e em exercício de duplicação ao mesmo tempo.

Marque a data desse teste de cópia e quem assina. Rodar uma exportação e conferir se o arquivo abre é o que separa plano de pânico. Um plano que ninguém rodou uma vez inteira é uma hipótese sobre o futuro, e hipótese não segura operação quando a conta trava.

- Listar o que roda dentro da conta de nuvem: banco de dados, arquivos e backup.
- Exportação oficial pelo Takeout, em takeout.google.com.
- Destinos do pacote: Link por e-mail, Drive, Dropbox, OneDrive ou Box.
- Definir a data do teste de cópia e quem assina por ele.

```
takeout.google.com
```

Fonte: <https://support.google.com/accounts/answer/3024190>

## Terceira dependência: o processamento de pagamento

Processamento de pagamento é a empresa que faz cartão, Pix e boleto chegarem até você. É a dependência mais silenciosa e a mais cara quando falha: ela pode travar sem aviso e a venda morre junto, em silêncio, no meio da tarde. Diferente de um erro de sistema, que gera chamado, uma fila de checkout parada gera caixa zero e nenhuma notificação.

As alternativas com Pix, cartão e boleto no Brasil incluem Asaas, Pagar.me, Mercado Pago, PagBank e iugu. Os modelos de integração variam, e essa variação é o que decide o esforço real de trocar. Mercado Pago documenta checkout embutido no seu site, com Checkout Bricks e API, e iugu documenta o iugu.js; Stripe também documenta integração embutida, com o Elements. Já Asaas e Pagar.me trabalham com link, fatura e API.

Essa distinção é prática e precisa aparecer no escopo. Checkout embutido significa que o cliente paga sem sair da sua página, o que costuma exigir desenvolvimento, certificado, testes e manutenção. Link e fatura resolvem sem tocar no seu site, mas mudam a experiência e a taxa de conclusão. Escolher plano B sem dizer qual desses formatos você precisa é escolher pela metade.

Um ponto decide se a troca é possível: A chave de acesso. A chave de cada uma dessas empresas fica no painel da conta, sob o dono da conta, e sem ela ninguém troca de lado. Então defina a data de deixar um segundo provedor apto a receber e escreva quem é o dono dessa conta. Assim a escolha acontece com a calculadora aberta, e não com o caixa fechado.

- Asaas, Pagar.me, Mercado Pago, PagBank e iugu rodam Pix, cartão e boleto.
- Checkout embutido no seu site: Mercado Pago (Checkout Bricks e API), iugu (iugu.js) e Stripe (Elements).
- Sem tocar no site: Asaas e Pagar.me com link, fatura e API.
- A chave de API fica no painel da conta e pertence ao dono da conta.
- Meta com data: Segundo provedor apto a receber, com dono definido.

```
asaas.com
pagar.me
mercadopago.com.br
pagbank.com.br
iugu.com
```

## Como funciona na prática

Imagine que uma operação pequena depende de um modelo de IA para redigir respostas de suporte, de uma conta de nuvem do Google para guardar contratos e backups, e de uma processadora para receber por Pix e cartão. Nada disso parece risco numa terça-feira comum. É exatamente aí que o método entra, porque os quatro campos ficam prontos em vinte minutos e a execução acontece depois, em dias separados.

Primeiro, o nome. Em vez de temos um problema com fornecedor, a operação escreve Plano B de Modelo, Dependência de Nuvem e Segundo Processador, e cola ao lado de cada um os outros três campos. O escopo sai de perguntas concretas: no modelo, quais tarefas são insubstituíveis hoje; na nuvem, o que roda dentro da conta, do banco de dados ao backup; no processador, qual formato de cobrança é necessário, checkout embutido no site ou link e fatura.

Depois, o dono e a data. Uma pessoa por linha, três linhas, três datas diferentes. O teste do modelo é uma tarefa pequena rodando em outra opção, com OpenRouter como atalho porque reúne vários modelos numa chave só. O teste da nuvem é uma exportação pelo Takeout conferida de ponta a ponta, com o pacote salvo também num destino fora do Google. O teste do processador é criar a conta no segundo provedor, gerar a chave no painel e registrar quem é o dono daquela conta.

O resultado esperado não é trocar de fornecedor. É chegar ao dia em que o fornecedor muda de preço, de versão ou de regras já sabendo o que acontece, com quem responde e com o caminho andado uma vez. Nessa situação você troca de parceiro com o serviço rodando, em vez de trocar correndo no meio do incêndio, e a decisão é tomada com a calculadora aberta.

## Linha do tempo

![As datas do caso: a resposta da Huawei foi construída ao longo de anos, começando dois mes](figuras/13-linha-do-tempo.png)

_As datas do caso: a resposta da Huawei foi construída ao longo de anos, começando dois mes_

As datas do caso não são decorativas: Elas mostram que a resposta da Huawei foi construída ao longo de anos, começando dois meses depois do corte e só quebrando o vínculo com o Android numa versão posterior. Cada marco abaixo é uma decisão de escopo que alguém tomou enquanto a empresa ainda estava sob restrição.

- 1º de dezembro de 2018: Meng Wanzhou é presa em Vancouver, sob acusação de fraude ligada a negócios com o Irã.
- 16 de maio de 2019: a Huawei entra na Entity List e o Google suspende o licenciamento dos serviços móveis do Android.
- Agosto de 2019: O HarmonyOS é anunciado, ainda para TVs e dispositivos conectados.
- Setembro de 2021: Meng Wanzhou volta à China após acordo com os promotores americanos.
- 2021: o HarmonyOS 2.0 chega aos smartphones.
- Agosto de 2023: O Mate 60 Pro chega com o Kirin 9000s, chip 5G de 7 nanômetros projetado pela HiSilicon e fabricado pela SMIC no processo N+2.
- 2023: no mesmo ano, chips da Apple e da Samsung já estavam em 4 nanômetros.
- Depois da versão 4, que ainda usava a base aberta do Android, o HarmonyOS 5/Next rompe com o Android e passa a não rodar aplicativo do sistema do Google.

## Quem ganha e quem perde

No caso Huawei, o ganho mais claro foi de quem passou a existir dentro da própria cadeia. HiSilicon, no projeto, e SMIC, na fabricação, ganharam o espaço que antes era ocupado por fornecedor americano. Cada camada que sai da dependência cria um lugar para alguém construir, e é por isso que substituir dependência crítica custa gente construindo o alternativo, todo dia: quem constrói esse alternativo é uma parte, não um efeito colateral.

Ganham também os desenvolvedores e as bases abertas que atendem quem precisa viver sem os serviços do Google. Uma loja de aplicativos de código aberto como a F-Droid e um cliente alternativo como a Aurora Store só têm sentido porque existe um caminho fora do padrão, e cada dispositivo vendido sem o pacote do Google aumenta a demanda por esses caminhos.

Perde o fornecedor que saiu do produto. A tecnologia americana não foi substituída por nada: foi substituída por outra, dentro do mesmo aparelho. Perde também, temporariamente, quem compara posição na corrida de processos e não o fato de ter chegado: o Kirin 9000s é de 7 nanômetros num ano em que Apple e Samsung estavam em 4 nanômetros, e essa distância é o custo visível da escolha.

Quem paga a conta inteira é o orçamento da empresa: pesquisa e desenvolvimento em escala, reorganização de portfólio e anos de diversificação em nuvem, IA e carros. Reconstruir um ecossistema inteiro consome gente e dinheiro por anos. A lição para o leitor é que trocar fornecedor nunca é grátis nem para a Huawei nem para você; a pergunta é só se a troca é planejada com data marcada ou imposta no meio de uma crise.

## O que ainda não se sabe

Antes de comemorar, um limite honesto: O marco de 2023 reacendeu o debate, não o encerrou. A dúvida concreta ficou em dois pontos. O primeiro é de escala: o processo de 7 nanômetros escala para produção em massa. Um chip existente no aparelho é uma prova de capacidade técnica; volume sustentado é outra coisa, e múltipla exposição em litografia DUV significa mais etapas por chip. O segundo ponto é de distância: quanto é, hoje, o atraso frente ao 4 nanômetros e ao 3 nanômetros dos concorrentes.

A pergunta maior continua em pé: A Huawei volta ao topo ou as sanções deixaram cicatrizes permanentes. Isso é hipótese em aberto, não conclusão. Fato é o que está datado no caso: o corte de 2019, a sequência de versões do HarmonyOS, a existência do Kirin 9000s de 7 nanômetros num Mate 60 Pro de agosto de 2023 e a comparação de geração com os 4 nanômetros de Apple e Samsung no mesmo ano. Tudo além disso é leitura.

Há também um cuidado de fonte que vale para qualquer caso de tecnologia. A Huawei não anunciou o chip no lançamento; a informação veio de um desmanche da TechInsights. Trate especificação revelada por terceiros como dado real sobre o exemplar analisado, e não como dado confirmado pela empresa sobre toda a linha de produção.

Nos três exercícios propostos, os erros mais comuns são previsíveis. Nomear o risco sem dono e sem data, o que devolve tudo para a ata. Testar o modelo alternativo com uma tarefa de exemplo em vez de uma tarefa real do seu dia. Rodar uma exportação na nuvem e não abrir o pacote depois para conferir. Assumir que a alternativa tem o mesmo preço, o mesmo limite e o mesmo formato de cobrança sem comparar item por item. E esquecer a chave: em pagamento, a chave de API fica no painel da conta, sob o dono da conta, e é comum descobrir tarde que a conta crítica estava no nome de alguém que já saiu.

- Escala do processo de 7 nanômetros para produção em massa é pergunta aberta.
- O tamanho do atraso frente ao 4 nanômetros e ao 3 nanômetros não está resolvido.
- O chip do Mate 60 Pro foi revelado por desmanche independente, não por anúncio da empresa.
- Alternativa de IA pode ter preço, limite de uso e versão diferentes dos do fornecedor atual.
- Checkout embutido e link de pagamento não são a mesma coisa e exigem esforços diferentes.
- Sem dono da chave de acesso, não existe troca de provedor.

## O que você pode fazer

Os passos abaixo seguem exatamente o método do caso: nome, escopo, dono e data. Cada um diz a ação, onde fazer e o que você deve ver para saber que deu certo. Você não precisa esperar uma sanção para fazer o mesmo; o ganho aparece no primeiro dia em que o fornecedor muda a regra.

1. Escolha a parte do seu trabalho que para se um fornecedor sumir amanhã. Abra a agenda agora e escreva um nome para ela. Resultado esperado: uma linha escrita com um nome de risco, não uma descrição vaga.
2. Escreva o escopo de cada dependência. Para o modelo de IA, responda quais tarefas dele são insubstituíveis hoje; para a nuvem, liste o que roda dentro dela, do banco de dados ao backup; para o pagamento, diga se você precisa de checkout embutido no site ou se link e fatura resolvem. Resultado esperado: uma lista de itens que precisam sair de cima do fornecedor.
3. Defina um dono com nome escrito para cada linha e marque a data em que alguém cobra. Resultado esperado: três nomes e três datas no calendário, uma por dependência.
4. Teste o plano B de modelo de IA. Acesse chatgpt.com, claude.ai, gemini.google.com ou openrouter.ai, escolha uma tarefa pequena do seu dia e rode nela. Resultado esperado: você sabe se a tarefa sobrevive à troca e quanto tempo ela leva no caminho novo.
5. Rode o teste de cópia da nuvem. Entre em takeout.google.com, inicie a exportação e escolha um destino fora da casa: o pacote pode voltar por link no e-mail ou ser salvo no Drive, no Dropbox, no OneDrive ou no Box. Resultado esperado: o arquivo abre e confere, com volume compatível com o que você lista no escopo.
6. Deixe um segundo processador apto a receber. Crie conta em asaas.com, pagar.me, mercadopago.com.br, pagbank.com.br ou iugu.com, gere a chave de API no painel e escreva quem é o dono dessa conta. Resultado esperado: uma cobrança de teste aprovada no provedor novo, com chave atribuída a alguém.
7. Na data marcada, revise os quatro campos e registre o que mudou: preço, limite de uso, versão, contrato. Resultado esperado: a troca acontece com o serviço rodando e com a calculadora aberta, em vez de virar corrida no meio do incêndio.

## Glossário

- Entity List: Lista de restrição dos Estados Unidos; entrar nela restringe com quem empresas americanas podem fornecer.
- Serviços móveis do Android: Pacote do Google que leva a Play Store e os serviços de conta ao celular.
- Semicondutor: A indústria que fabrica os chips, base física de qualquer aparelho eletrônico.
- Litografia: Técnica de gravar os circuitos dentro do chip, projetando o desenho sobre o material.
- EUV: Litografia ultravioleta extrema, o caminho padrão para os traços mais finos; as máquinas vêm da ASML.
- DUV: Litografia ultravioleta profunda, equipamento disponível e usado pela Huawei em várias passadas.
- Múltipla exposição: Gravar o desenho em várias passadas de luz, em vez de uma só.
- Nanômetro: Unidade de medida usada para a escala do traço no chip; número menor indica geração de processo mais avançada.
- Kirin 9000s: Chip 5G de 7 nanômetros encontrado no Mate 60 Pro, projetado pela HiSilicon.
- SMIC: Fabricante de chips chinesa que produziu o Kirin 9000s no processo chamado N+2.
- N+2: Nome do processo de fabricação usado pela SMIC para chegar aos 7 nanômetros.
- TechInsights: Empresa de análise que desmontou o aparelho e mostrou o chip.
- Soberania tecnológica: Capacidade de fazer sozinho o que antes só entrava importado.
- HarmonyOS: Sistema operacional da Huawei criado para rodar no lugar do Android.
- Base aberta do Android: Parte do Android publicada como código aberto, usada pelo HarmonyOS até a versão 4.
- F-Droid: Loja de aplicativos de código aberto.
- Aurora Store: Cliente alternativo da Play Store.
- OpenRouter: Serviço que reúne vários modelos de IA numa chave só.
- Google Takeout: Ferramenta oficial de exportação dos dados da conta Google.
- Processamento de pagamento: Empresa que faz cartão, Pix e boleto chegarem até você.
- Checkout embutido: Pagamento que acontece dentro do seu site, sem levar o cliente para fora.
- Chave de API: Credencial de acesso gerada no painel da conta, que permite ao sistema conversar com o provedor.

## Para onde ir depois

O hábito vale mais que o caso. Depois de preencher os quatro campos uma vez, ele fica barato de repetir e passa a acompanhar mudanças de fornecedor sem susto.

- Pratique nesta semana em uma única dependência: a que para primeiro se o fornecedor sumir amanhã.
- Leia a página oficial do HarmonyOS Next, em consumer.huawei.com/cn/harmonyos-next/, para ver como uma empresa documenta a própria ruptura de plataforma.
- Compare, no seu caso real, as saídas de modelo em chatgpt.com, claude.ai, gemini.google.com e openrouter.ai, usando uma tarefa pequena e cronometrando o esforço de adaptação.
- Confira a ajuda oficial do Google sobre como exportar seus dados antes de rodar o teste de cópia, e salve um pacote fora da casa de origem.
- Abra a documentação de checkout embutido de Mercado Pago e iugu e compare com link e fatura de Asaas e Pagar.me, escolhendo pelo formato que o seu site precisa.
- Descubra quem é o dono das chaves de API espalhadas pela sua operação e transfira a titularidade de tudo que estiver no nome de quem já saiu.
- Repita a revisão na data marcada e registre a diferença entre plano e pânico: com dono e prazo, a troca vira tarefa executada.

## Além do vídeo

- A moldura do caso como tentativa de xeque-mate que não entregou o resultado esperado.
- Os termos guerra dos chips e limites reais do bloqueio ocidental, usados como descrição do tema sem fato novo associado.
- A concentração de cadeia de suprimentos e o risco de plataforma como temas de estratégia empresarial do caso.
- A diversificação para o setor automotivo, citada como frente de expansão sem produto nem data.
- A execução em cenários hostis como leitura estratégica geral do caso.
- A existência de cadeias de recomendação e dublagem automática na página de origem do conteúdo, sem relação com o assunto.
