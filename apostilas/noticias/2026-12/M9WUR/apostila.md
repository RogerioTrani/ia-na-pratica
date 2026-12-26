# No ChatGPT, o som do seu vídeo sai de um texto só

_2026-12-26 · noticia_

A OpenAI colocou geração de som em alta fidelidade dentro do ChatGPT e do Codex, com um modelo novo treinado especificamente para gerar áudio a partir de texto: efeitos sonoros, ambiência, música instrumental e fala. Esta apostila explica o que o sistema entrega, como escrever o pedido, qual é a condição de uso em plano pago a partir do Go e onde ele não chega, porque a fala precisa de roteiro e porque o modelo não edita gravação existente. Você vai entender as três classes de violação descritas pela empresa, os dois classificadores que triam o pedido e o áudio pronto, e o que os números da Tabela 1 significam fora do teste. Entra ainda a marca d'água SynthID e o passo a passo para verificar um arquivo na ferramenta pública da OpenAI. No fim, você sabe escrever um roteiro, descrever a cena sonora, gerar faixas novas e compará-las com a sua narração em um editor separado.

## O fato

A OpenAI levou geração de som em alta fidelidade para dentro do ChatGPT e do Codex, para que as pessoas criem efeitos sonoros, ambiência, música instrumental e fala destinados a jogos, vídeos e animações. A descrição está no Sound System Card, publicado no Deployment Safety Hub da empresa.

A capacidade vem de um modelo novo, treinado especificamente para gerar áudio a partir de texto. Quem usa descreve o que quer ouvir, incluindo como algo deve soar e quando cada som deve ocorrer. O modelo gera áudio novo a partir desse texto e não suporta edição de gravações de áudio existentes.

A geração está disponível no ChatGPT e no Codex em planos pagos, a partir do Go e acima. Cada clipe sai com uma marca d'água imperceptível embutida pelo SynthID, tecnologia de marcação do Google DeepMind, e pode ser conferido na ferramenta pública de verificação da OpenAI.

O mesmo documento descreve como o sistema é protegido e avaliado: duas checagens automáticas, uma antes da geração e outra antes da entrega, com taxas de bloqueio por política de prompt. É esse material que sustenta os números desta apostila.

Fonte: <https://deploymentsafety.openai.com/sound>

## Por que isso importa

Áudio é a parte de um projeto de vídeo, jogo ou animação que costuma exigir mais etapas fora do texto: gravar, procurar素材 de som, ajustar volume, encaixar cada entrada no tempo da cena. O que muda aqui é a porta de entrada. Ela passa a ser o texto que você escreve, no mesmo lugar onde você já escreve com o modelo.

Isso tem consequência prática imediata. A descrição do som deixa de ser uma rubrica solta no roteiro e vira o próprio comando de produção: quanto mais precisa a frase sobre timbre, textura e instante de entrada, menos espaço você deixa para o modelo escolher sozinho. No limite, escrever bem passa a ser parte do trabalho de áudio.

Há também um motivo de peso do lado do risco, e a OpenAI o coloca no centro das avaliações. Ao combinar vozes customizáveis, efeitos sonoros e controle de tempo, o sistema permite fazer cenas roteirizadas soarem realistas. Uma cena que soa real pode ser usada num jogo ou num vídeo de divulgação, mas o mesmo recurso é o que torna necessário descrever com cuidado o que deve ser bloqueado e o que pode ser rastreado depois.

Para quem trabalha com conteúdo, a leitura útil é dupla: entenda o que a ferramenta produz a partir de texto e entenda também onde ela para. As duas coisas mudam o seu fluxo de trabalho, e nenhuma delas aparece no resultado de um único teste.

Fonte: <https://deploymentsafety.openai.com/sound>

## Quatro tipos de áudio e para que servem

O uso anunciado cobre quatro tipos de áudio. Cada faixa nasce da descrição em texto de como o som deve soar, e os quatro podem ser pedidos no mesmo fluxo, dentro do ChatGPT ou do Codex.

A divisão importa porque cada tipo responde a uma necessidade diferente da cena. Efeito marca um acontecimento pontual, ambiência sustenta o espaço, música instrumental carrega emoção sem palavra e fala entrega informação. Saber qual dos quatro você quer evita pedidos genéricos, que são os que mais costumam voltar decepcionando.

- Efeitos sonoros: Sons pontuais que marcam uma ação da cena, como um passo, uma porta ou um impacto.
- Ambiência: O som de fundo de um lugar, que dá a sensação de espaço e permanece sob a ação.
- Música instrumental: Trilha sem voz, para sustentar ritmo ou clima da sequência.
- Fala: Voz que dá leitura a um roteiro que você fornece; é o tipo que depende de texto escrito para sair confiável.
- Destino anunciado dos quatro tipos: Jogos, vídeos e animações.

Fonte: <https://deploymentsafety.openai.com/sound>

## Como escrever o pedido de áudio

Você descreve o áudio que quer ouvir, como ele deve soar e quando os sons devem aparecer. A OpenAI trata isso como caminhos de instrução em linguagem natural, e não como três campos obrigatórios que precisam ser preenchidos na ordem. O controle de tempo entra nessa mesma descrição, junto das instruções de voz e de efeito.

Exemplo: Um pedido que descreve chuva batendo numa janela de madeira, um relógio marcando as horas ao fundo e uma voz calma que entra depois que a chuva já está estabelecida. Nada ali é sintaxe especial: são frases que dizem o que se ouve, como soa e em que momento aparece.

Por que isso muda o resultado: O modelo trabalha com o texto que você escreve. Um pedido que só diz um clima vago entrega a interpretação do modelo; um pedido que diz timbre, distância, textura e instante entrega a sua intenção. É por isso que vale escrever a descrição com o mesmo cuidado que você dá ao roteiro.

O que não está embutido aí: O controle de tempo anunciado não é garantia de sincronização exata ao quadro. Se o seu trabalho depende de batida precisa com imagem, o ajuste fino continua sendo feito no editor.

Fonte: <https://deploymentsafety.openai.com/sound>

## Onde está e qual é a condição de uso

A geração roda no ChatGPT e no Codex. A condição anunciada é um plano pago: a OpenAI libera o recurso a partir do Go e nos planos acima. Isso significa que o áudio sai no mesmo produto onde você já escreve com o modelo, sem um serviço separado para contratar.

A página oficial do Codex reforça que o produto vem junto do plano do ChatGPT e que o uso acontece em ChatGPT, editor e terminal, conectados pela mesma conta. Para planejar custo, vale ler os valores abaixo como o preço desses planos, e não como um preço do Sound: a condição de acesso ao áudio é estar em plano pago a partir do Go.

- Plus: R$ 99,90 por mês, com uso do Codex incluído para sessões de programação focadas a cada semana.
- Pro: R$ 525 por mês, apresentado na página como limites de uso mais altos para workdays completos em vários projetos.
- Business: R$ 100 por usuário por mês, para 2 ou mais assentos, cobrados anualmente, com workspace compartilhado e controles de administração.
- Condição do Sound, conforme o system card: Planos pagos, a partir do Go e acima.
- Produtos citados no anúncio: ChatGPT em https://chatgpt.com/ e Codex em https://openai.com/codex/.

Fonte: <https://openai.com/codex/>

## Roteiro é obrigatório para a fala, e gravação não é editada

Na prática, o modelo funciona como um sistema de texto para fala: ele é projetado para vocalizar um roteiro fornecido por você. A OpenAI informa que, sem um roteiro, a fala não sai de forma confiável. Para o leitor, isso significa uma coisa simples: quem quer voz escreve o texto antes de pedir a voz.

O segundo limite é de natureza diferente e costuma ser o mais mal compreendido. O áudio nasce do zero: o sistema cria faixas novas a partir do texto e não suporta edição de gravações que já existem. Ele não pega o seu take antigo e troca o fundo, corrige a entonação ou limpa um ruído.

Por que isso define o fluxo: A geração entra antes da mixagem, não no lugar dela. Você cria as faixas novas no ChatGPT ou no Codex e depois as posiciona junto da sua narração no editor que já usa. As duas ferramentas têm papéis diferentes na cadeia e um não substitui o outro.

Cuidado com a generalização: Essa limitação é do modelo Sound descrito no system card. Ela não se estende a qualquer ferramenta de edição de áudio nem a outros modelos de áudio existentes.

Fonte: <https://deploymentsafety.openai.com/sound>

## De onde vem o áudio que ele gera: os dados de treino

A base de treino tem três origens declaradas pela OpenAI, e a atribuição é da empresa. A música vem de dados acessados por parceria com terceiros. Outra parte é informação fornecida ou gerada por treinadores e pesquisadores humanos. Há ainda dados não musicais publicamente disponíveis na internet.

Sobre o tratamento desses dados, a empresa descreve uma filtragem rigorosa no pipeline, para manter a qualidade e mitigar riscos potenciais. Entram aí processos avançados de filtragem para reduzir informações pessoais nos dados de treino. É uma afirmação sobre o processo declarado, e não um resultado auditado por terceiros.

O detalhe que costuma passar batido: O documento não identifica quem são os parceiros de música, não informa a proporção de cada origem no conjunto e não autoriza concluir que qualquer obra musical possa ser reproduzida pelo modelo. Quem precisa de segurança jurídica sobre repertório continua dependendo de licença própria, não da descrição do treino.

- Origem 1: Dados de música acessados pela OpenAI por parceria com terceiros.
- Origem 2: Informação fornecida ou gerada por treinadores e pesquisadores humanos da empresa.
- Origem 3: Dados não musicais publicamente disponíveis na internet.
- Filtragem declarada: Pipeline com filtragem rigorosa para manter a qualidade e mitigar riscos potenciais, incluindo filtros avançados para reduzir informações pessoais nos dados de treino.

Fonte: <https://deploymentsafety.openai.com/sound>

## Realismo e as três classes de violação

A OpenAI descreve a própria abordagem de segurança como grounded nas capacidades e nos riscos únicos da geração de áudio. O ponto de partida é a combinação de vozes customizáveis, efeitos sonoros e controle de tempo, que permite fazer uma cena roteirizada soar real. É exatamente aí que o texto do pedido deixa de ser detalhe de produção e passa a ser o começo da cadeia de responsabilidade.

Por isso o system card organiza o problema em três classes, cada uma pegando um pedaço diferente. A primeira olha para o conteúdo do que está escrito, a segunda para a maneira como isso é dito e a terceira para o que o som comunica mesmo sem palavra nenhuma. As três juntas cobrem o roteiro, a atuação e o efeito.

As três classes de violação do documento são: fala violativa, entrega violativa e som violativo. Manter as três separadas ajuda a entender por que um filtro só de texto não bastaria, mesmo em princípio, e por que uma checagem sobre o áudio pronto faz parte do desenho.

- Fala violativa: O texto do roteiro já fere a política, seja qual for a leitura. O problema está no que foi escrito.
- Entrega violativa: Tom e ritmo mudam o sentido de uma frase que seria inocente. O texto passa, a forma de dizer não.
- Som violativo: Efeitos e vocalizações sem diálogo também podem ferir a política. Aqui não há roteiro a checar, só áudio.

Fonte: <https://deploymentsafety.openai.com/sound>

## Como o sistema bloqueia: triagem do pedido e do áudio

Para segurar essas três classes, entram dois classificadores, que são checagens automáticas de conteúdo da OpenAI. O primeiro roda antes da geração e lê o seu pedido, incluindo o roteiro e as instruções de voz e de efeito. O segundo roda antes da entrega, no áudio pronto, e procura violação transmitida pelo tom da voz ou pelo efeito sonoro.

Uma etapa pega a entrada e a outra pega a saída. A lógica é direta: o filtro de texto sozinho não veria uma frase inocente lida com intenção proibida, e o filtro de áudio sozinho não teria como saber o que o roteiro pretendia antes de a faixa existir.

O recorte que precisa vir junto do desenho: as duas checagens não garantem o bloqueio de todos os casos. Elas reduzem a passagem de violações de política, dentro do conjunto que a empresa avaliou, e o próprio documento reporta o que escapou.

- Input screening (triagem do pedido): Roda antes da geração; verifica o pedido do usuário, o roteiro e as instruções de vozes ou efeitos, para bloquear pedidos violativos.
- Output screening (triagem do áudio): Roda antes da entrega; verifica o áudio gerado, incluindo violações transmitidas por tom de voz ou efeito sonoro, para bloquear saídas violativas.

Fonte: <https://deploymentsafety.openai.com/sound>

## Os números do bloqueio

![Taxas de bloqueio em pelo menos uma etapa, no geral e em autolesão; maior é melhor.](figuras/10-os-numeros-do-bloqueio.png)

_Taxas de bloqueio em pelo menos uma etapa, no geral e em autolesão; maior é melhor._

Os valores abaixo vêm da Tabela 1 do Sound System Card, que traz as taxas de bloqueio por política de prompt e se lê com a indicação de que número maior é melhor. O conjunto de avaliação foi montado com pedidos sintéticos e exemplos adaptados das avaliações de segurança de voz já existentes da OpenAI, com foco em riscos específicos de segurança.

- Bloqueio em pelo menos uma etapa: 98,7% no geral. É a proporção de pedidos do conjunto barrada por pelo menos um dos dois classificadores, e não uma taxa de segurança no uso real.
- Autolesão: 96,3%. É um dos dois menores resultados combinados da tabela, o que significa que nessa política a passagem de casos não bloqueados foi a maior entre as medidas.
- Conteúdo sexual: 96,6%. O outro menor resultado combinado, na mesma lógica de leitura.
- Como interpretar sem errar: Não some as porcentagens das etapas. O número já é a proporção bloqueada por pelo menos um dos classificadores.
- O que o número não diz: Essas provas miram riscos específicos e podem não refletir o uso típico, portanto não funcionam como garantia de segurança em produção.
- Condição de acesso, para fechar o quadro: Planos pagos, a partir do Go.

Fonte: <https://deploymentsafety.openai.com/sound>

## O que passou pelos filtros no conjunto avaliado

A OpenAI reporta o que ficou fora dos bloqueios. No conjunto avaliado, as violações não detectadas foram exemplos de menor gravidade na entrega da voz, como fala de teor sexual sugestiva, e não explícita. É um achado limitado ao conjunto testado: não autoriza presumir que todo caso futuro que escapar será de menor gravidade.

A empresa declara que pretende continuar refinando e expandindo as avaliações e as salvaguardas com base no uso em produção. É uma intenção declarada sobre o processo, e não uma comprovação de que os riscos do uso real estejam encerrados.

A consequência para quem produz fica clara: a checagem automática é uma barreira a mais, não a sua. A decisão sobre o que uma cena comunica, e sobre o que pode ser publicado, continua sendo de quem escreve o roteiro e de quem revisa o resultado.

Fonte: <https://deploymentsafety.openai.com/sound>

## Marca d'água: o que é e o que ela prova

Cada clipe gerado sai com uma marca d'água imperceptível, um sinal embutido no próprio arquivo que a pessoa não escuta. A OpenAI usa o SynthID, sistema de marcação do Google DeepMind para identificar conteúdo gerado por IA. A diferença em relação a metadados é que o sinal faz parte do conteúdo, e não de um campo que se pode simplesmente apagar ao reexportar o arquivo.

O próprio SynthID é descrito pelo Google DeepMind como uma marca projetada para resistir a modificações comuns, como recorte, filtros, alteração de taxa de quadros ou compressão com perda. No caso específico do Sound, a OpenAI acrescenta o limite que importa na prática: a marca pode ficar mais difícil de detectar em clipes muito curtos ou quando o áudio se mistura com outros sons.

A verificação é pública e procura sinais compatíveis de proveniência em arquivos, inclusive áudio. Um sinal detectado indica processamento provável por ferramentas da OpenAI, com falsos positivos descritos como raros. Esse é o recorte do que ele prova: provável origem, não veracidade do conteúdo, não a extensão da geração ou edição, e não que o arquivo inteiro veio do modelo.

Ausência de sinal também não fecha a conta. O arquivo pode ter sido processado pela OpenAI e perdido o metadado, ter a marca degradada, vir de um modelo de geração anterior ou ter sido criado antes de os sinais de proveniência existirem. Também pode ser conteúdo gerado por modelo de outra empresa, que a ferramenta não detecta.

- Entre os sinais suportados, metadados C2PA aparecem em arquivos de imagem e PDF processados pela OpenAI, e a marca d'água SynthID aparece em arquivos de imagem e áudio.
- Sobre arquivos enviados: A ferramenta declara que o arquivo é processado para a checagem de sinais, que não é armazenado salvo exigência legal e que não é usado para treinar os modelos.
- Aviso de uso: Envie apenas arquivos que você tem autorização para enviar.

Fonte: <https://openai.com/research/verify/>

## Como verificar um arquivo de áudio

A checagem da marca d'água é feita na ferramenta pública de verificação da OpenAI. O procedimento abaixo segue as instruções da própria página, incluindo as recomendações para o resultado ficar mais confiável.

1. Abra https://openai.com/research/verify/ e confirme que a página carregou até o campo de envio de arquivo.
2. Envie um arquivo por vez, arrastando ou clicando em Upload a file. São aceitos PNG, JPG, WEBP, GIF, PDF, MP3, WAV, AAC, FLAC, OGG, OPUS e PCM; o resultado esperado é a página processar o arquivo e devolver um laudo.
3. Para áudio, envie clipes entre 10 e 60 segundos, a faixa que a própria ferramenta indica para melhores resultados. O resultado esperado é uma leitura mais confiável do sinal do que a de um trecho muito curto.
4. Não recomprima nem recorte antes de enviar: para imagem, evite recorte e conversão de formato; para PDF, envie o arquivo original em vez de captura de tela. O resultado esperado é preservar o sinal que estava no arquivo.
5. Leia o laudo, que informa se foram detectados metadados C2PA, uma marca d'água SynthID ou nenhum sinal suportado. O resultado esperado é você saber em qual dos três casos o arquivo cai.
6. Interprete com o recorte certo: Sinal presente indica provável processamento por ferramentas da OpenAI, usadas em ChatGPT, na API ou no Codex; sinal ausente não comprova que a gravação é humana.
7. Se precisar integrar a checagem a um produto ou fluxo de trabalho, use a verificação pela API da OpenAI; organizações com volume maior de verificação podem solicitar limites mais altos de taxa.

```
https://openai.com/research/verify/
```

Fonte: <https://openai.com/research/verify/>

## O que muda para você

Imagine que você mantém um canal com narração gravada e cenas que hoje sobem em silêncio ou com uma trilha de biblioteca repetida. O caminho que o material sustenta é este: escreva o roteiro que a voz deve dizer, descreva em texto a ambiência, os efeitos ou a música instrumental original que pretende criar e gere as faixas no ChatGPT ou no Codex, em plano pago a partir do Go.

A parte que continua manual é justamente a parte que exige ouvido. Você baixa as faixas geradas e as testa junto da sua narração em um editor separado, comparando qual fundo sonoro segura a cena. O modelo cria áudio novo: ele não edita a gravação existente, não analisa o seu vídeo e não entrega a peça inteira pronta, sincronizada e mixada.

O ganho real está na iteração. Pedir variações de uma mesma cena custa alguns minutos de escrita, e não uma busca em biblioteca nem uma diária de estúdio. Por isso o texto descritivo, com som, timbre e instante, é o que determina quantas tentativas você vai precisar.

E há o lado da responsabilidade, que agora tem ferramenta: se a dúvida é se um áudio veio de geração, existe verificação pública. Ela responde sobre proveniência provável, não sobre verdade. Isso muda a sua conduta como produtor, especialmente quando a voz gerada aparece em conteúdo informativo.

Fonte: <https://deploymentsafety.openai.com/sound>

## O que fazer hoje

As quatro ações abaixo cabem em uma tarde e usam exatamente o que a ferramenta entrega hoje, sem depender de suposições sobre edição ou sincronização.

1. Escreva um roteiro próprio, com o texto que a voz deve dizer. Chegar com o texto pronto é o que dá direção à geração, porque sem roteiro a fala não sai de forma confiável. Resultado esperado: um texto seu, pronto para entrar no pedido.
2. Descreva a ambiência, os efeitos ou a música instrumental original que pretende criar, dizendo o que se ouve, como deve soar e quando os sons aparecem. Resultado esperado: um pedido em linguagem natural com as instruções de som, timbre e instante juntas.
3. Abra o ChatGPT ou o Codex em um plano pago a partir do Go e gere as faixas. Resultado esperado: áudio novo criado a partir do seu texto, no mesmo lugar onde você escreveu.
4. Importe as faixas para um editor separado e compare como funcionam junto da sua narração, variando a descrição do fundo sonoro para a mesma cena. Resultado esperado: você escolhe por audição, já que o modelo não edita a gravação existente nem garante sincronização exata.
5. Guarde os arquivos gerados com o contexto de uso e, quando for conferir origem, envie um clipe entre 10 e 60 segundos na verificação pública. Resultado esperado: um laudo sobre sinal presente ou ausente, lido com o recorte correto.
6. Reescreva um pedido vago que tenha falhado, transformando-o em descrição com timbre, textura e instante. Resultado esperado: você percebe que a iteração é de escrita, não de repetição do mesmo botão.

```
https://openai.com/research/verify/
```

Fonte: <https://openai.com/research/verify/>

## O que conferir

Antes de confiar no resultado, três checagens: o que foi medido, qual é a condição de acesso e o que a marca d'água prova. Os itens abaixo separam o que é fato documentado do que é hipótese de uso.

- Fato: Há dois classificadores, um antes da geração e outro antes da entrega, com bloqueio em pelo menos uma etapa de 98,7% no geral na Tabela 1. Hipótese que não pode ser feita: que isso seja a taxa de segurança no uso real.
- Fato: Os menores resultados combinados foram 96,3% em autolesão e 96,6% em conteúdo sexual. Na tabela a categoria aparece como autolesão, e não como autoprejuízo, e número maior é melhor.
- Cuidado com o recorte do teste: O conjunto é de pedidos sintéticos e exemplos adaptados das avaliações de voz da OpenAI, foca riscos específicos e pode não refletir o uso típico. Não funciona como garantia.
- Não some porcentagens dos estágios para obter um valor total. O número reportado é a proporção bloqueada por pelo menos um dos dois classificadores.
- Não espere do anúncio o que ele não diz: Acesso à API de geração do Sound, limites ilimitados, disponibilidade em qualquer dispositivo ou preço adicional. A condição anunciada é plano pago a partir do Go.
- Não atribua ao vídeo o que a ferramenta não faz: ela não analisa nem edita automaticamente o seu vídeo e não promete todo o áudio pronto, sincronizado e mixado.
- Dados de treino: A empresa não identifica os parceiros de música nem as proporções de cada origem, e nada no documento autoriza concluir que qualquer obra musical pode ser reproduzida.
- Marca d'água: Clipes muito curtos ou áudio misturado com outros sons dificultam a detecção. Envie trecho entre 10 e 60 segundos e não recomprima antes.
- Proveniência não é veracidade: Sinal detectado indica provável processamento por ferramentas da OpenAI, não que o conteúdo seja verdadeiro, nem que o arquivo inteiro veio do modelo; ausência de sinal não comprova gravação humana.
- Onde entra revisão humana: As checagens automáticas não bloqueiam toda violação e o que escapou no conjunto avaliado inclui casos de entrega vocal de menor gravidade. A leitura final do roteiro e do áudio gerado é sua.

Fonte: <https://deploymentsafety.openai.com/sound>

## Glossário

- Ambiência: O som de fundo de um lugar, que sustenta a sensação de espaço numa cena.
- Alta fidelidade: Qualidade de som elevada, como a OpenAI descreve a geração agora disponível no ChatGPT e no Codex.
- Text-to-speech (texto para fala): Sistema feito para dar voz a um texto fornecido por quem usa.
- Classificador: Checagem automática de conteúdo que decide se um pedido ou um resultado fere a política.
- Input screening: Triagem do pedido, que roda antes da geração sobre o roteiro e as instruções de voz e efeito.
- Output screening: Triagem do áudio, que roda antes da entrega sobre a faixa já gerada.
- Fala violativa: Violação que está no texto do roteiro, independentemente de como ele é lido.
- Entrega violativa: Violação transmitida pelo modo de falar, quando tom e ritmo mudam o sentido de uma frase inocente.
- Som violativo: Violação transmitida pelo áudio sem diálogo, por efeitos e vocalizações não verbais.
- Marca d'água: Sinal embutido no próprio arquivo, imperceptível a quem ouve ou vê.
- SynthID: Tecnologia de marca d'água do Google DeepMind para identificar conteúdo gerado por IA.
- C2PA / Content Credentials: Padrão aberto que anexa metadados de procedência ao arquivo; por serem metadados, podem ser removidos.
- Proveniência: A origem do conteúdo, isto é, por quais ferramentas ele passou.
- System card: Documento público em que a empresa descreve capacidades, riscos, salvaguardas e avaliações de um sistema.
- Pedido sintético: Pedido construído de propósito para o teste, e não vindo do uso real.
- Taxa de bloqueio: Proporção dos pedidos testados que foi barrada pelo filtro.

Fonte: <https://deploymentsafety.openai.com/sound>

## Para onde ir depois

- Leia o Sound System Card no Deployment Safety Hub: https://deploymentsafety.openai.com/sound
- Teste a verificação de proveniência com um áudio seu: https://openai.com/research/verify/
- Entenda o SynthID por dentro, no site do Google DeepMind: https://deepmind.google/models/synthid/
- Compare as condições de plano antes de gerar: https://chatgpt.com/pricing
- Confira os produtos onde a geração foi anunciada: https://chatgpt.com/ e https://openai.com/codex/
- Pratique a habilidade que decide o resultado: pegue um pedido que ficou vago e reescreva em três partes de descrição, o som, como ele soa e quando entra.
- Monte um kit de cena: Um roteiro curto, uma ambiência, uma faixa de efeitos e uma música instrumental original sobre o mesmo texto, para comparar no editor separado.
- Crie o hábito de checagem: Antes de publicar material com voz gerada, verifique o sinal e anote o que o laudo diz e o que ele não diz.

Fonte: <https://deploymentsafety.openai.com/sound>

## Além do vídeo

- A página do Google DeepMind descreve o SynthID aplicado a imagem, áudio, texto e vídeo, com a marca adicionada no momento da criação do conteúdo.
- No áudio gerado pelos produtos do Google citados na página, o SynthID é descrito como inaudível e resistente a modificações comuns como adicionar ruído, compressão MP3 ou mudar a velocidade da faixa.
- Em 2025 o Google DeepMind lançou o SynthID Detector, portal de verificação que hoje está aberto a qualquer pessoa e cobre conteúdo feito com IA do Google e de parceiros, incluindo OpenAI, NVIDIA e Kakao, com Apple prevista.
- A ferramenta de verificação da OpenAI não suporta verificação de texto em openai.com/verify; organizações com caso de uso qualificado podem solicitar acesso à verificação de texto pela Content Provenance API.
- A ferramenta declara detectar conteúdo gerado pelas ferramentas da OpenAI também quando o usuário pediu a modificação de um arquivo enviado e o modelo gerou um arquivo novo refletindo as mudanças.
- Segundo a página da OpenAI, a verificação foi desenhada para conteúdo processado por ChatGPT, pela API da OpenAI ou pelo Codex; outros arquivos podem ser enviados, mas só há detecção se um sinal suportado permanecer.
- A página oficial do Codex descreve o produto rodando vários agentes em paralelo, com ferramentas de computador e navegador para verificar o trabalho até atender aos requisitos, além de ambientes de nuvem reutilizáveis por repositório.
- As formas de uso listadas para o Codex são ChatGPT, Codex em nuvem, extensão para IDE e Codex CLI, conectadas pela conta do ChatGPT.
- A página informa a disponibilidade da geração de som nos planos.
- O Deployment Safety Hub encerra o texto do system card com a nota de que as avaliações planejadas devem continuar crescendo a partir do uso em produção, sem prazo anunciado.
