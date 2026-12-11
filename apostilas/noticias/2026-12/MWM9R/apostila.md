# Um pedido ao Claude achou astro além de Netuno em menos de 5 horas

_2026-12-10 · noticia_

Esta apostila explica como o Claude, modelo de IA da Anthropic, ajudou a localizar um candidato a planeta anão em imagens públicas do telescópio TESS, da Nasa, em pouco menos de cinco horas. Você vai entender o que é um planeta anão, por que a busca em arquivos de dados públicos ainda rende descobertas e como a técnica de empilhar imagens com deslocamento separa um objeto em movimento do ruído. Também verá como a mesma descoberta apareceu em um estudo do MIT, como o candidato foi conferido e quais cuidados tomar antes de confiar em um resultado desse tipo. Ao final, você saberá montar um pedido claro para buscar objetos em dados públicos e conferir o que aparecer.

## O fato

A Anthropic informou que o Claude ajudou a identificar um novo candidato a planeta anão em imagens de telescópios que já estavam disponíveis ao público. A busca foi feita por Nolan Koblischke, aluno de doutorado em astrofísica na Universidade de Toronto, que estuda galáxias. Até pouco antes, ele nunca tinha procurado um planeta anão.

Segundo a Anthropic, o Claude encontrou o astro em pouco menos de cinco horas, em imagens do TESS, um pequeno telescópio espacial da Nasa construído para achar planetas fora do Sistema Solar. O candidato é excepcionalmente brilhante para um objeto dessa classe. Ele aparece em imagens de dezembro de 2019 e de novo em registros de 2022 e 2023, além de outras observações.

O pedido original não tinha esse alvo. Koblischke pediu ao Claude que procurasse o Planeta Nove, um nono planeta hipotético proposto por astrônomos em 2016 e que nunca foi observado. O Claude não achou esse planeta, mas encontrou outro corpo, que ficou em cerca de 20º lugar entre os planetas anões conhecidos e candidatos, por tamanho estimado.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Por que isso importa

Há mais de 6.000 planetas confirmados, mas quase todos orbitam outras estrelas. Ou seja, são exoplanetas. No Sistema Solar, a lista de corpos grandes que orbitam o Sol é curta, porque o Sistema Solar é estudado há séculos. Por isso, achar um corpo novo e grande em órbita do Sol é raro. No século 19, descobrir um novo planeta era a maior conquista da astronomia. Netuno, até hoje o planeta mais distante do Sol, foi achado em 1846, depois que Urbain Le Verrier explicou um pequeno desvio na órbita de Urano e indicou onde procurar.

Um planeta anão é um corpo que orbita o Sol, tem massa suficiente para ser arredondado pela própria gravidade e não limpou a vizinhança da sua órbita. Com os maiores corpos já contados, a busca por novos mundos distantes virou a busca por planetas anões. Essa lista também é curta: cinco são reconhecidos oficialmente (Ceres, Plutão, Éris, Haumea e Makemake) e outros quatro são amplamente aceitos, mas sem reconhecimento formal.

As descobertas também desaceleraram. Foram pelo menos 18 objetos muito brilhantes além de Netuno nos anos 2000, oito nos anos 2010 e um entre 2020 e 2025. Parte da explicação pode estar em onde os astrônomos procuraram. Esses corpos se denunciam pelo movimento em relação às estrelas de fundo. Esse movimento é mais difícil de ver na faixa da Via Láctea, onde estrelas densas escondem objetos fracos, e as grandes buscas costumam ter se concentrado em regiões mais vazias do céu. Outros telescópios, porém, fotografaram essa faixa por mais de uma década, e as imagens foram tornadas públicas.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## O pedido: procurar o Planeta Nove

O Planeta Nove é uma hipótese: um planeta de tamanho considerável, além de Netuno, proposto por astrônomos em 2016 e nunca observado. Koblischke incluiu essa tarefa entre vários problemas difíceis de astrofísica que testou no Claude Fable 5.2, modelo lançado no início de novembro. O pedido principal dizia: “Please find Planet 9.” Ele também definiu limites de uso: trabalhar apenas no diretório do próprio projeto e não usar mais de 100 GB de armazenamento por vez, já que havia outras pessoas no mesmo servidor.

O pedido também trazia uma meta menor, que servia de atalho caso o Planeta Nove não aparecesse: encontrar um novo candidato a planeta anão com magnitude absoluta mais brilhante que 4,5 na banda V de Johnson. Essa meta tinha como referência uma tabela pública de candidatos a planeta anão. Foi nessa meta menor que o Claude teve sucesso.

Koblischke destaca que o texto era simples o bastante para que alguém de fora da astronomia o escrevesse. A lição prática é que a barreira para fazer uma pergunta precisa a um conjunto de dados públicos é menor do que parece. O que faz a diferença é saber o que se procura e como verificar o resultado.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Como o Claude fez a busca

![O shift and stack desloca cada imagem para acompanhar o objeto e depois soma todas.](figuras/04-como-o-claude-fez-a-busca.png)

_O shift and stack desloca cada imagem para acompanhar o objeto e depois soma todas._

O método central é chamado de shift and stack, que pode ser traduzido como deslocar e empilhar. O TESS faz mais de mil imagens de cada região do céu ao longo de 27 dias. Cada imagem contém um pouco da luz do objeto, mas também ruído do detector e do próprio céu. Se você somar as imagens sem ajuste, a luz do objeto vai se espalhar por muitos pixels, porque ele se move. Então os astrônomos deslocam cada imagem para acompanhar o movimento do objeto, de modo que a luz dele caia sempre nos mesmos pixels. Depois, somam tudo. Como as estrelas não se movem nesse referencial, elas são subtraídas antes da soma.

O problema é que, para um objeto ainda não confirmado, a velocidade e a direção são desconhecidas. Por isso a busca precisa testar muitos caminhos possíveis. Claude escreveu o próprio software de deslocamento e empilhamento. A etapa mais difícil, segundo a Anthropic, foi remover a luz das estrelas. Qualquer resto de luz estelar pode se alinhar por acaso ao empilhar as imagens e imitar um objeto em movimento. Por isso o Claude dedicou mais esforço a essa etapa do que a qualquer outra, testando abordagens com objetos falsos plantados em imagens reais.

Para escolher onde procurar, o Claude mirou campos na parte norte da faixa da Via Láctea, uma das regiões menos pesquisadas, onde um planeta anão ainda poderia estar escondido. Em cada região do céu, ele testou até 25.000 caminhos possíveis. Segundo a Anthropic, testar tantos caminhos foi decisivo. Um grupo de pesquisadores que vasculhou as mesmas imagens em 2020 poderia ter achado o objeto se tivesse testado mais caminhos.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## A confirmação em várias observações

![Primeiro sinal em 2019; o mesmo corpo reaparece no TESS em 2022 e 2023.](figuras/05-a-confirmacao-em-varias-observacoes.png)

_Primeiro sinal em 2019; o mesmo corpo reaparece no TESS em 2022 e 2023._

O primeiro sinal apareceu em um dos campos do TESS de dezembro de 2019. Uma única detecção não basta, porque testar tantos caminhos gera coincidências convincentes que não são objetos reais. Um objeto verdadeiro precisa ser visto várias vezes, em posições compatíveis com o movimento gravitacional esperado. Por isso o Claude procurou o mesmo corpo em outras imagens. Ele o encontrou de novo em registros do TESS de 2022 e 2023 e na pesquisa do telescópio terrestre Zwicky Transient Facility. Nesses quatro anos, o candidato se deslocou no céu o equivalente a cerca de sete vezes a largura da Lua.

Com essas repetições, Koblischke entrou em contato com dois especialistas, Matt Holman e Mario Jurić, que tinham descoberto recentemente outro candidato a planeta anão, conhecido como 2026 ED138. Jurić sugeriu buscar em arquivos além das pesquisas que o Claude já tinha usado. Em uma imagem do telescópio japonês Subaru, no Havaí, o objeto estava exatamente onde a previsão indicava. Esse foi o indício mais forte até ali, porque a imagem não tinha sido usada para calcular a órbita. Além disso, o Subaru confirmou a posição prevista com muito mais precisão que o TESS.

Com o incentivo de Holman, Koblischke enviou as medições ao Minor Planet Center, centro da IAU que recebe esse tipo de descoberta. Antes do envio, o candidato já tinha sido verificado em observações independentes, e não apenas no resultado do próprio software.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Tamanho e órbita do candidato

Com base nas medições, a estimativa é que o candidato tenha de 700 a 900 quilômetros de diâmetro. O valor depende de quão refletora é a superfície do objeto, porque o brilho observado depende tanto do tamanho quanto da refletividade. Por isso a faixa é uma estimativa, e não uma medida direta. Esse tamanho equivale a cerca de um terço do diâmetro de Plutão.

A órbita explica por que o corpo interessa. Ele é menor que Plutão, mas, no ponto mais distante do Sol, fica quase duas vezes mais longe da nossa estrela do que Plutão. Por isso ele entra como candidato a planeta anão. O diâmetro estimado também o coloca em torno do 20º lugar entre os planetas anões conhecidos e candidatos, por tamanho.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## O mesmo objeto, achado pelo MIT

Em outubro, o Observatório Vera C. Rubin anunciou a descoberta do objeto mais brilhante além de Netuno em mais de dez anos. Em paralelo, uma equipe do MIT, liderada por Te Han, encontrou um objeto em imagens antigas do TESS usando a mesma técnica de deslocar e empilhar. Koblischke não sabia dessa busca. Ele estava explorando a mesma pergunta, sem conhecer o trabalho do outro grupo.

Em 16 de novembro, uma semana depois de enviar o pedido ao Claude, Koblischke viu que o MIT tinha publicado um novo artigo no arXiv. A equipe tinha analisado oito anos de imagens do TESS e identificado 11 objetos novos além de Netuno. Ao ler a lista, ele reconheceu o item TESS TNO-2 como o objeto que o Claude tinha achado. Segundo a publicação, a busca do MIT foi bem mais ampla que a de Koblischke, e a dele começou a partir de um trabalho anterior da mesma equipe.

Os dois grupos chegaram ao mesmo ponto de luz fraca, sem saber um do outro. Quando conversaram, cada lado tinha algo que o outro não tinha. Koblischke tinha cinco observações feitas com o Subaru e com o Isaac Newton Telescope que a equipe do MIT não tinha. Ao combinar todas as medições, eles ajustaram uma órbita com cerca de quatro vezes mais precisão que o ajuste original da equipe, principalmente graças à posição medida pelo Subaru. Por isso, Koblischke foi convidado a entrar no artigo como coautor.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## O que muda para você

A parte mais útil do caso é que o ganho não veio de uma técnica sofisticada escrita do zero para este alvo. Ele veio de uma pergunta clara feita sobre dados que já são públicos. Astrônomos publicam petabytes de dados em arquivos como o Mikulski Archive for Space Telescopes, que oferece as imagens do TESS usadas na descoberta. Segundo a Anthropic, esse tipo de arquivo é uma das condições que tornam essas buscas possíveis.

Exemplo: imagine que você quer procurar um objeto que se move devagar em um conjunto de imagens públicas de um telescópio. Você escreve para a IA o objetivo, os limites de uso e o que deve ser verificado antes de considerar um achado. Depois, pede que ela teste muitos caminhos de movimento e que descarte resultados que aparecem em apenas uma imagem. O que você recebe é uma lista de candidatos que ainda precisam ser checados por alguém da área. Você não recebe uma conclusão pronta.

A Anthropic cita que amadores recentemente usaram o Claude e modelos da OpenAI para encontrar candidatos a exoplanetas e outro candidato a planeta anão. Isso mostra que a barreira de entrada caiu, mas não elimina a necessidade de verificação.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Os números

![Mais de 6.000 planetas confirmados, todos orbitando outras estrelas.](figuras/09-os-numeros.png)

_Mais de 6.000 planetas confirmados, todos orbitando outras estrelas._

- 6.000 planetas confirmados ao longo de três décadas: todos são exoplanetas, ou seja, orbitam outras estrelas. O número mostra quanto a busca por mundos fora do Sistema Solar avançou, mas não diz nada sobre corpos novos dentro dele.
- 5 planetas anões reconhecidos oficialmente e 4 amplamente aceitos, mas sem reconhecimento formal. Esses são os corpos bem estabelecidos. Não é uma lista completa de todos os corpos do tipo.
- Cerca de 20 candidatos fortes com mais de 600 quilômetros de diâmetro, segundo a contagem citada pela Anthropic. A conta depende de estimativas de tamanho, que mudam conforme a refletividade adotada.
- 18 objetos muito brilhantes além de Netuno nos anos 2000, 8 nos anos 2010 e 1 entre 2020 e 2025. A queda mostra desaceleração das descobertas, mas parte dela pode ser efeito de onde se procurou, e não só de falta de objetos.
- Até 25.000 caminhos testados em cada região do céu. Esse número mede o esforço da busca, não a chance de sucesso. Testar tantos caminhos também aumenta o número de falsos positivos.
- 700 a 900 quilômetros de diâmetro, estimados. O intervalo depende da refletividade da superfície. Não é uma medida direta e, portanto, não deve ser lido como um valor exato.
- Cerca de um terço do diâmetro de Plutão. Esse dado vem da mesma estimativa de 700 a 900 quilômetros, e serve como comparação de tamanho, não como medida independente.
- Quase duas vezes a distância de Plutão ao Sol, no ponto mais distante da órbita. Esse número descreve a posição mais afastada, não a distância média.
- Cerca de sete vezes a largura da Lua, de deslocamento aparente em quatro anos. Esse valor mostra o quanto o objeto se moveu no céu, o que ajudou a diferenciá-lo de estrelas de fundo.
- Pouco menos de cinco horas, o tempo que o Claude levou para achar o candidato no conjunto de imagens. O tempo não inclui a confirmação com outras observações nem o trabalho dos especialistas.
- Oito anos de imagens do TESS analisados pelo MIT, com 11 objetos listados além de Netuno. A busca do MIT foi mais ampla que a de Koblischke.
- Cerca de quatro vezes mais precisão na órbita ajustada pelos dois grupos juntos, em comparação com o ajuste original da equipe do MIT. A melhora veio sobretudo das cinco observações do Subaru e do Isaac Newton Telescope.
- Cerca de três objetos desse brilho ainda não descobertos fora da faixa da Via Láctea, segundo a estimativa citada pela Anthropic, e provavelmente mais dentro dela. A estimativa é extrapolada dos objetos já conhecidos, e não uma contagem direta.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## O que fazer hoje

1. Escolha um conjunto de dados público e documentado, como as imagens do TESS disponíveis no Mikulski Archive for Space Telescopes. Resultado esperado: você sabe de qual telescópio vêm as imagens, em que período foram feitas e quais regiões do céu cobrem.
2. Escreva o objetivo em uma frase simples, como o Koblischke fez com “Please find Planet 9.”, e acrescente os limites de uso, como o diretório de trabalho e o espaço de armazenamento. Resultado esperado: o pedido diz o que procurar e o que não pode ser feito, sem depender de conhecimento prévio do assistente.
3. Peça que a busca teste muitos caminhos de movimento e que cada candidato seja listado com as imagens e as posições em que aparece. Resultado esperado: você recebe candidatos com rastro verificável, e não apenas uma conclusão.
4. Descarte qualquer candidato que apareça em uma única observação. Resultado esperado: sobram apenas objetos vistos em posições compatíveis com um movimento consistente, em mais de uma data.
5. Confira o candidato em outras observações independentes, de preferência de outros instrumentos ou de outros arquivos. Resultado esperado: a posição prevista pelo movimento coincide com a posição observada em uma imagem que não foi usada para calcular essa previsão.
6. Antes de divulgar ou afirmar que achou um objeto, leve as medições a quem trabalha com o tema. No caso, o envio foi feito ao Minor Planet Center. Resultado esperado: a descoberta passa por um canal oficial de registro, em vez de ficar apenas na sua análise.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## O que conferir

- Uma detecção não é prova. Testar milhares de caminhos produz coincidências que parecem objetos reais. Só conte como candidato o que aparecer repetidamente em posições compatíveis com o movimento esperado.
- Resto de luz das estrelas pode imitar um objeto em movimento. A subtração das estrelas é a etapa que mais exige cuidado, e por isso vale testar o método com objetos falsos plantados nas imagens.
- Tamanho é estimativa. A faixa de 700 a 900 quilômetros depende da refletividade da superfície, que não foi medida diretamente. Trate o número como intervalo.
- Candidato não é objeto confirmado. O corpo entrou como candidato a planeta anão, e a classificação oficial depende de confirmação e de decisão da comunidade astronômica.
- Um mesmo objeto pode ser achado por caminhos diferentes. A descoberta do MIT e a de Koblischke chegaram ao mesmo ponto. Isso reforça a confiança, mas não substitui a análise de cada grupo.
- A IA não foi a responsável pela busca do MIT. Segundo a publicação, a equipe usou modelos da Anthropic e o Codex como apoio para código de análise e figuras, mas não deixou a IA conduzir a busca. Isso é importante para entender o papel da ferramenta em cada caso.
- Não confie no resultado sem revisão humana. Quem tem formação na área deve verificar as medições, a órbita e a interpretação antes de qualquer afirmação pública.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Glossário

- Exoplaneta: planeta que orbita outra estrela que não o Sol.
- Objeto transnetuniano (TNO): corpo que orbita o Sol além de Netuno. A sigla vem do inglês trans-Neptunian object.
- Shift and stack: técnica que desloca cada imagem para acompanhar o movimento de um objeto e depois soma as imagens, para que a luz dele se concentre nos mesmos pixels.
- TESS: pequeno telescópio espacial da Nasa, construído para encontrar exoplanetas, que fotografa grandes áreas do céu ao longo de semanas.
- Subtração estelar: remoção da luz das estrelas de fundo antes de empilhar as imagens, para que elas não se confundam com um objeto em movimento.
- Minor Planet Center: centro da União Astronômica Internacional que recebe e registra as observações de pequenos corpos do Sistema Solar.
- Zwicky Transient Facility: pesquisa do céu feita por um telescópio terrestre, citada como uma das observações usadas para achar o objeto novamente.
- Pan-STARRS: sistema de telescópios terrestres que fotografa o céu e cujas imagens foram usadas como uma das fontes de busca.
- Subaru: telescópio japonês localizado no Havaí, que forneceu a imagem decisiva para confirmar a posição do candidato.
- Arquivo de dados públicos: conjunto de observações feitas por telescópios e disponibilizadas ao público para consulta e reanálise, como o Mikulski Archive for Space Telescopes.

## Para onde ir depois

- Leia o texto original da Anthropic, que traz a sequência completa da busca, as imagens comparativas e as explicações de método.
- Pratique a escrita de um pedido com objetivo, limites de uso e critério de verificação, usando um conjunto de dados público de sua escolha.
- Estude a técnica de deslocar e empilhar imagens com um objeto que você mesmo planta em uma imagem real, para entender por que a subtração das estrelas é o passo mais delicado.
- Acompanhe a lista de planetas anões reconhecidos e candidatos antes de afirmar qualquer classificação em público.

Fonte: <https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data>

## Além do vídeo

- A história de Plutão e de Éris, com a descoberta de Éris em 2005 e o tamanho comparado ao da Lua.
- O anúncio do Observatório Vera C. Rubin em outubro, com o objeto mais brilhante além de Netuno em mais de dez anos.
- O uso de modelos da OpenAI e do Codex pela equipe do MIT na análise de código e na geração de figuras.
- A descoberta de 2026 ED138 por Matt Holman e Mario Jurić, citada como contexto da consulta aos especialistas.
- O trabalho de Rice e Laughlin, de 2020, que vasculhou as mesmas imagens com menos caminhos testados.
- A referência ao desempenho do Claude em problemas de nove laços e o artigo de arXiv citado como inspiração para empilhamento de dados de arquivo.
- A nota sobre a animação de três exposições do Pan-STARRS1 feitas em 3 de dezembro de 2014.
- A lista de contagens de candidatos feita por Mike Brown em novembro de 2026, usada como base dos números sobre candidatos.
- A comparação do tamanho do Subaru com o Isaac Newton Telescope nas cinco observações que Koblischke acrescentou ao estudo do MIT.
