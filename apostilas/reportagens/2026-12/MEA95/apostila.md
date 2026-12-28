# Descubra qual cliente atende ao chamado sem custo novo

_2026-12-28 · reportagem_

A inteligência artificial já consegue ler o som dos animais com precisão suficiente para virar ciência e, em um caso, produto vendido. Nesta apostila você entende o que é bioacústica e por que ela precisa cruzar áudio com comportamento para dizer alguma coisa. Você vê, com os números de cada estudo, o que já foi demonstrado em morcegos, elefantes, golfinhos e porcos, e o que continua sendo promessa de fornecedor ou pedido de patente. No fim, sai com uma forma de testar essa lógica de "ler resposta por resposta" na base de dados que a sua operação já tem.

## O contexto: existe uma conversa acontecendo fora do nosso ouvido

Bioacústica é o estudo da produção, da propagação, da recepção e da função dos sons nos organismos. Repare que o campo não olha só para o som que sai: olha também para como ele viaja pelo ambiente, para quem consegue recebê-lo e para que serve. Isso importa porque parte da comunicação animal acontece em faixas de frequência que o ouvido humano não alcança. Ou seja, mesmo uma pessoa atenta, parada no meio do campo, não escuta o recado inteiro.

Por isso o método desses trabalhos é sempre um cruzamento de três coisas: análise do áudio, observação do comportamento dos animais e identificação de quem emitia cada chamada. Sozinho, o arquivo de som não diz nada: é uma sequência de ruídos sem dono. O sentido aparece quando alguém consegue ligar cada gravação ao que estava acontecendo naquele momento, quem brigava, quem chamava, quem respondia.

A inteligência artificial entra nesse quadro para dar escala ao cruzamento, não para fazer o trabalho de observação no lugar de quem observa. Um pesquisador consegue revisar dezenas de gravações; um modelo consegue revisar milhares de vocalizações e encontrar padrões que passariam despercebidos na leitura humana. É essa diferença de volume, e não alguma capacidade de "traduzir", que explica os resultados das últimas décadas.

O que muda para quem lê: Sempre que aparecer a expressão "a IA entendeu os animais", a pergunta certa é qual foi o acervo, quem observou o comportamento e em que contexto as gravações foram feitas. As três respostas estão nas seções a seguir, e são ellas que dizem se o resultado vale ou não.

Fonte: <https://www.nature.com/articles/srep39419>

## Morcegos: quase 15 mil vocalizações classificadas pelo contexto

Em 2016, Yosef Prat, Mor Taub e Yossi Yovel acompanharam uma colônia de morcegos-frugívoros-egípcios durante meses e passaram quase 15 mil vocalizações para um modelo. O número é de vocalizações analisadas, unidades de som emitido —, não de horas de gravação. Essa distinção muda o tamanho do que foi feito: quase 15 mil eventos sonoros é muito para achar padrão, e é bem menos que um acervo de milhares de horas.

O modelo encontrou informações sobre quatro coisas a cada chamada: quem emitiu, a quem ela se dirigia, em que contexto aconteceu e qual foi a resposta. Os episódios mais claros que emergiram dessa análise foram conflito por comida, disputa de local de pouso e tentativa de acasalamento. Ou seja, o que a máquina devolveu não foi uma frase, e sim um retrato do tipo de situação em que cada som aparece.

Essa é a primeira das duas grandes aplicações da bioacústica com IA: classificar vocalizações pelo contexto em que elas ocorrem. Não é tradução de frase por frase para uma língua humana, e o retrato vale para aquela colônia observada, não para todas as espécies de morcego. Transferir o resultado para outro grupo de animais exigiria repetir o trabalho com o acervo desse grupo.

Fonte: <https://www.nature.com/articles/srep39419>

## Elefantes: as chamadas carregam traços que apontam quem as recebe

O estudo de 2024, conduzido pela equipe de Michael Pardo com elefantes-africanos selvagens no Quênia, foi em duas etapas: uma análise computacional das chamadas gravadas e depois testes de reprodução de gravações no campo. Na primeira etapa, a análise encontrou nas chamadas componentes que parecem identificar o destinatário, um análogo de nome, não um nome no sentido humano.

Duas correções de leitura evitam que o resultado vire caricatura. Primeiro, cada elefante tem chamadas variáveis, formadas por componentes que aparecem nelas e apontam para quem elas se destinam. Segundo, o som testado na reprodução não era o que o destinatário emite, e sim uma chamada que havia sido dirigida a ele por outro indivíduo.

Na etapa de reprodução, os pesquisadores tocaram chamadas antes destinadas àquele animal e chamadas destinadas a outros indivíduos. A resposta dos animais foi diferente em cada caso. Isso é o que o teste sustenta: diferença mensurável de resposta conforme o endereço da chamada. O que ele não mostra é o que o elefante pensou ou se perguntou por que estava sendo chamado, atribuir esse raciocínio ao animal é sair do dado.

Esse estudo representa a segunda aplicação: estudar a quem uma chamada se destina. Para quem trabalha com dados, a ideia transferível é simples e útil: tratar o grupo como um bloco apaga informação que existe registro por registro.

Fonte: <https://www.nature.com/articles/s41559-024-02420-w>

## Golfinhos: um acervo de 40 anos feito por outra instituição e um modelo apresentado em 2025

O acervo de gravações de golfinho não é do Google. Ele é do Wild Dolphin Project, que acompanha golfinhos-pintados-do-Atlântico nas Bahamas desde 1985. Em 14/04/2025, o Google, junto com esse projeto e com pesquisadores da Georgia Tech, apresentou o DolphinGemma, um modelo treinado com esses sons.

O treino tinha um objetivo específico: Aprender padrões de vocalização e produzir sequências sonoras parecidas com as dos animais. Isso é diferente de traduzir. Não existe um tradutor validado de golfinho para português, nem foi demonstrado que cada som corresponda a um significado individual. O que existe é um modelo que aprendeu a estrutura sonora de um repertório real e consegue gerá-la.

Vale guardar a lógica, porque ela se repete em todos os casos desta apostila: muito áudio, muito contexto, e a máquina encontrando o padrão. O acervo longo é a condição de possibilidade. Um projeto de quatro décadas é o tipo de coisa que só existe porque alguém decidiu financiar e acompanhar um mesmo grupo de animais por tempo suficiente, e é esse investimento, não o modelo, que produz o material de treino.

Fonte: <https://blog.google/technology/ai/dolphingemma/>

## Suínos: escuta contínua e um alerta que chega antes da inspeção manual

Aqui a bioacústica vira produto. A SoundTalks faz monitoramento acústico da saúde respiratória de suínos, com escuta contínua dentro das granjas. Em vez de um funcionário passar pelo galpão em horários fixos e ouvir os animais, o som é captado o tempo todo e analisado pelo sistema.

No site da empresa, ela anuncia detectar sinais respiratórios até 5 dias antes da inspeção manual. É preciso ler esse número com o recorte certo: é a vantagem máxima declarada pelo fornecedor. Não é previsão garantida de doença, não é diagnóstico de cada animal e não há economia comprovada por fonte independente. O que o número descreve é uma janela de tempo entre o alerta e o que um funcionário perceberia a olho.

E para que serve essa janela? O alerta serve para o responsável técnico investigar e decidir a conduta sanitária. O valor não está em a máquina dizer "este animal está doente", e sim em existir sinal suficiente para alguém agir antes de o problema se espalhar pelo galpão. A decisão continua sendo humana e clínica.

Fonte: <https://www.soundtalks.com/en/swine-respiratory-health-monitoring>

## Grunhidos lidos pelo contexto: 7.414 chamadas de 411 porcos

Um degrau além apareceu em 2022, numa colaboração internacional liderada por Elodie Briefer, da Universidade de Copenhague, na Dinamarca. Foram analisadas 7.414 chamadas de 411 porcos, em contextos diferentes de criação. O modelo encontrou padrões ligados a contextos positivos e negativos, tendo como referência o comportamento observado naqueles animais.

A expressão "tendo como referência o comportamento observado" é o coração do resultado. O modelo não inventou uma escala de humor: ele aprendeu a associar certos padrões sonoros a situações que pesquisadores já tinham descrito. Sem essa âncora, a classificação seria só uma opinion machine encontrando semelhanças internas.

O erro mais comum ao ler esse tipo de estudo é procurar uma regra clínica única. A duração do grunhido é apenas um dos parâmetros acústicos, entre outros que o modelo usa. Não existe a regra de que grunhido longo significa doença e grunhido curto significa calma. O produto, nesses trabalhos, é transformar um sinal que passava despercebido em alerta para quem tem de decidir.

Fonte: <https://www.nature.com/articles/s41598-022-07174-8>

## O Brasil: 234.251.041 bois contra pouco mais de 214 milhões de pessoas

![As 234.251.041 cabeças de bovinos registradas pelo IBGE em 2025, número que domina a tela.](figuras/07-o-brasil-234-251-041-bois-contra-pouco-m.png)

_As 234.251.041 cabeças de bovinos registradas pelo IBGE em 2025, número que domina a tela._

O IBGE registrou 234.251.041 cabeças de bovinos em 2025, contra uma população humana de pouco mais de 214 milhões de pessoas. O contraste é o que dá peso ao assunto no país: o rebanho brasileiro é maior que a população brasileira, e o Brasil vende carne para o planeta inteiro. Em qualquer tecnologia que reduza perda dentro de galpão e confinamento, escala desse tamanho multiplica o efeito.

O que o número não sustenta é a passagem direta do porco para o boi. O resultado obtido em suínos não se transfere sozinho para o bovino: menos medicação, menos mortalidade e carne de melhor qualidade precisam de demonstração na espécie e nas condições de cada criação. Espécie diferente, clima diferente, sistema de criação diferente e tipo de instalações diferentes mudam o som que o microfone capta.

Então a leitura correta é esta: A escala brasileira é o que faz valer a pena provar o resultado aqui. Se a demonstração vier na espécie e nas condições locais, os dias de antecedência se transformam em economia por cabeça. Se vier sem demonstração, é só um número grande sendo usado como atalho de argumentação.

Fonte: <https://apisidra.ibge.gov.br/values/t/3939/n1/1/v/105/p/2025/c79/2670>

## Mercado pet: um pedido de patente descreve, não entrega

No mercado pet, o movimento já é de empresa grande. A Beijing Baidu Netcom Science and Technology tem um pedido de patente, o EP4783162A1, que descreve combinar dados multimodais, classificar emoções e convertê-las em linguagem humana. "Multimodal" quer dizer mais de um tipo de dado ao mesmo tempo: som, imagem, movimento e outros sinais juntos, em vez de olhar só um.

O que um pedido de patente é: A descrição de uma proposta técnica, depositada para proteger uma ideia. O que ele não é: prova de que aquilo funciona. Publicar pedido de patente não comprova eficácia clínica, não indica produto vendido, não traduz linguagem animal e não garante detecção de dor antes de ela virar emergência.

Ainda assim, o documento é útil para ler o interesse econômico dele. Os atores que quereriam esse dado são claros: veterinário, plano de saúde, plano pet e marca de ração. Cada um usaria a informação de um jeito diferente, diagnóstico, precificação de cobertura, retenção de cliente e formulação de produto. Ver quem quer o dado antes de ele existir é uma maneira rápida de entender para onde um mercado vai.

Fonte: <https://patents.google.com/patent/EP4783162A1/en>

## Três aplicações diferentes, não uma técnica só

Juntando os casos, aparecem três tipos de aplicação, e não uma técnica única de separar o som de um indivíduo do barulho do grupo. Cada um responde a uma pergunta diferente, e confundi-los é a fonte da maioria das manchetes exageradas.

O primeiro é classificar vocalizações pelo contexto, como no estudo de 2016 com morcegos: dado o som, em que tipo de situação ele aparece. O segundo é estudar a quem uma chamada se destina, como no de 2024 com elefantes: essa chamada é para este indivíduo ou para outro. O terceiro é monitorar sinais de saúde numa granja de suínos, como no monitoramento respiratório contínuo.

No terceiro caso há um limite que precisa ficar explícito: um alerta respiratório estatístico não prova que o animal avisa antes de adoecer. Os sinais captados podem já refletir alteração de saúde em curso. O valor aparece no passo seguinte, quando o alerta chega tempo de alguém investigar e agir, e não na frase de que o bicho se queixa antes de ficar doente.

Fonte: <https://www.soundtalks.com/en/swine-respiratory-health-monitoring>

## Os números, e o que cada um sustenta

Cada número desta história responde a uma pergunta diferente. Ler o que ele significa, e o que ele não permite concluir, é a diferença entre entender o assunto e repetir uma manchete.

- Quase 15 mil vocalizações de morcegos-frugívoros-egípcios: volume de eventos sonoros classificados em estudo de 2016, base do retrato de conflito por comida, disputa de pouso e acasalamento. Não é horas de gravação, e o resultado vale para aquela colônia.
- 7.414 chamadas de 411 porcos: estudo de 2022 que relacionou padrões sonoros a contextos positivos e negativos de criação. Sustenta a existência de padrões associados ao comportamento observado; não sustenta regra clínica por duração de grunhido.
- Até 5 dias antes da inspeção manual: Vantagem máxima anunciada pela SoundTalks para detecção de sinais respiratórios em suínos. Não é previsão garantida de doença, nem diagnóstico por animal, nem economia comprovada por fonte independente.
- 234.251.041 cabeças de bovinos no Brasil em 2025, contra pouco mais de 214 milhões de pessoas: escala do rebanho brasileiro. Não prova que os resultados obtidos com suínos se repitam em bovinos.
- 1985: ano em que o Wild Dolphin Project começou a acompanhar golfinhos-pintados-do-Atlântico nas Bahamas. É a origem do acervo de golfinho, não do modelo.
- 14/04/2025: data em que o Google, com o Wild Dolphin Project e pesquisadores da Georgia Tech, apresentou o DolphinGemma, treinado para produzir sequências sonoras parecidas com as dos animais.

## Linha do tempo

A ordem das coisas explica por que essas aplicações apareceram nesta sequência.

- 1985: o Wild Dolphin Project começa a acompanhar golfinhos-pintados-do-Atlântico nas Bahamas, dando origem ao acervo que décadas depois serviria de material de treino.
- 2016: estudo com morcegos-frugívoros-egípcios passa quase 15 mil vocalizações por um modelo e encontra informações sobre emissor, destinatário, contexto e resposta.
- 2022: colaboração internacional liderada por Elodie Briefer, da Universidade de Copenhague, analisa 7.414 chamadas de 411 porcos e encontra padrões ligados a contextos positivos e negativos.
- 2024: estudo com elefantes-africanos selvagens no Quênia encontra componentes nas chamadas que parecem identificar o destinatário e mostra, na reprodução de gravações, resposta diferente conforme a quem a chamada era dirigida.
- 14/04/2025: Google, Wild Dolphin Project e pesquisadores da Georgia Tech apresentam o DolphinGemma, treinado para aprender padrões de vocalização e produzir sequências sonoras parecidas.
- O Brasil tem mais boi do que gente e vende carne para o mundo inteiro.

## Quem ganha e quem perde

Quem ganha primeiro é quem cria animal. Quem mantém granja ou confinamento é quem passa a ter uma escuta contínua que não cansa e não depende de horário de visita. A janela anunciada de até 5 dias antes da inspeção manual é tempo para investigar e decidir, e em uma operação grande o valor de decidir antes se multiplica pelo número de animais.

Também ganham os grupos de pesquisa e as instituições que acumulam acervo. Os 40 anos de gravações de golfinhos e as 15 mil horas de gravações de morcegos mostram que o ativo mais raro nesses estudos é o arquivo de som com comportamento registrado ao lado. Quem tem acervo longo tem vantagem estrutural sobre quem tenta começar do zero.

Quem sai perdendo é quem confunde as camadas. Transformar uma vantagem declarada por fornecedor em previsão garantida de doença, ou um pedido de patente em produto à venda, produz decisão errada de compra e desgasta a tecnologia quando o resultado não aparece. E o alerta estatístico não substitui a decisão do responsável técnico: ele alimenta a decisão, não a toma.

Do lado de quem observa, a IA não substituiu o trabalho de campo em nenhum desses estudos. Ela deu escala ao cruzamento entre áudio e comportamento. O наблюдador continua sendo parte do método, e é essa parte que não pode ser automatizada sem que o resultado perca sentido.

## Como funciona na prática

Exemplo: No teste dos elefantes, o caminho foi este. Primeiro os pesquisadores gravaram chamadas no grupo e usaram análise computacional para identificar, entre muitas gravações, a quem cada uma parecia dirigida. Depois tocaram, numa caixa de som na savana, a gravação de uma dessas chamadas. O elefante certo levantou a cabeça e veio andando.

Repare na estrutura do experimento, porque ela é o que ensina: a hipótese nasceu do dado, e o campo veio para testar o dado. Ninguém tocou um som achando que daria certo; tocou porque o modelo apontou um padrão que só o campo podia confirmar ou derrubar.

Imagine que você quisesse fazer o mesmo com um grupo que você já acompanha. O primeiro passo é o registro: gravações com identificação de quem emite e de quem respondia. Sem essa terceira informação, o comportamento, o arquivo vira ruído, por mais inteligente que seja o modelo.

Fonte: <https://www.nature.com/articles/s41559-024-02420-w>

## O que ainda não se sabe

Cada afirmação desta história tem um grau de firmeza diferente. Separar os graus antes de repetir qualquer uma delas é a parte do trabalho que não pode ser automatizada.

- Os "até 5 dias" são a antecedência atribuída ao sistema de uma farmacêutica alemã em relação à percepção de um funcionário, e não uma previsão garantida de doença.
- Um alerta respiratório estatístico não prova que o animal avisa antes de adoecer: os sinais captados podem já refletir alteração de saúde em curso.
- O resultado obtido com suínos não se transfere sozinho para o bovino. Menos medicação, menos mortalidade e carne melhor precisam de demonstração na espécie e nas condições de cada criação.
- Há um som específico para cada elefante, e o animal chamado reagiu à reprodução. O estudo mostra diferença de resposta, não raciocínio do animal.
- Não existe tradutor validado de golfinho para português. O Google está treinando um modelo, parecido com o ChatGPT, com 40 anos de gravações de golfinhos.
- O pedido de patente do Baidu descreve uma proposta técnica. Ele não comprova eficácia clínica nem existência de produto à venda.
- O retrato dos morcegos e o dos porcos vêm dos estudos citados e não são, por si, regra geral para a espécie.
- Qualquer aplicação desses princípios a outro tipo de dado exige validação no seu próprio contexto. O que os estudos demonstram é o método com aqueles acervos.

## O que você pode fazer

O experimento com elefantes trata o grupo como um conjunto de indivíduos endereçados. A leitura que segue é uma hipótese do canal, não um resultado comprovado por esse estudo: aplicar essa lógica a respostas de clientes é extrapolação, e por isso ela se testa em amostra pequena antes de virar rotina.

1. Pegue as respostas de clientes que sua operação já registrou, usando apenas dados que ela tem autorização para usar. Resultado esperado: uma base existente que serve de ponto de partida sem exigir coleta nova.
2. Separe essas respostas por oferta, em vez de ler todas juntas como um bloco. Resultado esperado: grupos que possam ser comparados entre si, do mesmo jeito que as chamadas foram comparadas quanto ao destinatário.
3. Teste primeiro numa amostra pequena, com um recorte de ofertas e de período. Resultado esperado: um sinal visível o bastante para justificar o trabalho, ou ausência dele, antes de qualquer escala.
4. Meça o que mudou depois da separação, comparando com o comportamento registrado antes dela. Resultado esperado: uma resposta sobre efeito, e não sobre impressão.
5. Só amplie depois de medir. E preserve o custo real da operação: a base já existente derruba o custo de entrada, mas análise, integração e validação continuam exigindo recurso.

## Glossário

- Bioacústica: Estudo da produção, da propagação, da recepção e da função dos sons nos organismos.
- Vocalização: Som emitido por um animal; é a unidade contada nos estudos de morcegos e porcos desta apostila.
- Parâmetro acústico: Característica mensurável de um som, como sua duração.
- Contexto observado: O comportamento registrado dos animais no momento da chamada; é a referência contra a qual os padrões sonoros são classificados.
- Componente que identifica o destinatário: Traço presente na chamada que aponta para o indivíduo a quem se dirige; cada elefante tem um som próprio.
- Reprodução de gravações: Tocar novamente, no campo, sons já gravados para ver como os animais reagem.
- Acervo: Conjunto de gravações reunidas ao longo do tempo, com registro de quem emitia cada som.
- Dados multimodais: Combinações de mais de um tipo de dado, som, imagem, movimento, analisados juntos.
- Modelo: Sistema treinado com muitos exemplos que encontra padrões neles e, em alguns casos, gera新材料 parecida com o que aprendeu.

## Para onde ir depois

Se quiser verificar qualquer número desta apostila, procure o documento original. Ler o resumo dele já ensina mais do que qualquer manchete sobre o assunto.

- Leia o estudo sobre elefantes no Quênia e procure as duas partes: a análise das chamadas por IA e o teste com a gravação tocada em caixa de som. É esse caminho, dado e teste, que vale copiar para qualquer análise sua.
- No estudo com morcegos em Israel, observe como o algoritmo analisou 15 mil horas de gravação e identificou disputas por lugar, comida e proximidade.
- No estudo com porcos, veja como a duração do grunhido é ligada ao estado do animal: curto, tranquilo; longo, problema.
- No anúncio do Google, confira o que se diz sobre o modelo treinado com 40 anos de gravações de golfinhos.
- Na página do sistema da farmacêutica alemã, leia a promessa: aviso de lote adoecendo até 5 dias antes de um funcionário perceber.
- No pedido de patente do Baidu, pratique ler o que um documento desse tipo descreve em vez do que ele entrega.
- E pratique em casa: Separe, na base que sua operação já tem, as respostas de clientes por oferta e meça o que muda. Comece por uma lista e uma oferta, e leia uma resposta por vez.

## Além do vídeo

- Em Israel, os pesquisadores colocaram 15 mil horas de gravação de morcegos em um algoritmo.
- Nos testes de reprodução com elefantes, as chamadas tocadas no campo eram gravações que já tinham sido dirigidas a indivíduos específicos do grupo.
- Para entender o que o animal fala, é preciso cruzar milhares de horas de som com o que ele fazia naquela hora.
