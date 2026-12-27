# Troque o dado da pessoa pelo padrão da conversa

_2026-12-27 · reportagem_

A Meta publicou um framework de seis etapas para transformar texto de plataforma em dado de treino sem levar a vida de quem escreveu. Esta apostila explica cada etapa em detalhe: o que é removido, como o detector PriNER encontra o trecho pessoal, qual régua decide o que é risco de verdade, por que a empresa substitui em vez de apagar, e como ela mede o risco que sobrou até aceitar chamar um conjunto de anônimo. Você vai entender os números, 31 tipos de dado em 63 idiomas, grupo de cem ou menos, risco residual de 1%, recall exigido de 92,52% a 98,36%, e o que cada um significa e do que não se conclui. No fim, há um exercício para aplicar a mesma separação entre padrão e pessoa numa base parada da sua operação, além de cuidados, glossário e para onde ir depois.

## Como usar esta apostila

Esta apostila descreve o framework que a Meta publicou no blog Engineering at Meta para anonimizar dados não estruturados, hoje o texto livre das plataformas, antes de usá-lo no treino de modelos de IA; a empresa pretende aplicar o mesmo framework à imagem, ao áudio e ao vídeo, com aplicação que varia por tipo de dado. Cada seção cobre uma peça desse framework ou uma decisão que a empresa toma em volta dele: o que a peça faz, por que ela existe, quando é aplicada e o que muda para quem opera dados.

As peças se ligam em ordem, e essa ordem não é decoração. Você não consegue medir o risco que sobrou sem ter detectado e substituído antes, e não consegue dizer que um conjunto é anônimo sem ter medido. Ler na sequência dá a cadeia completa; pular para uma seção isolada serve quando você só precisa consultar um ponto específico.

Cada seção traz o que a peça faz, o exemplo que a própria Meta usa para ilustrá-la e, quando existe ferramenta de fora, o repositório oficial onde ela está publicada.

- Por onde começar: Leia as duas primeiras seções de explicação, que definem o problema e listam as seis etapas; é essa lista que organiza todo o resto.
- Se você trabalha com base de dados própria, vá direto para 'Como aplicar a ideia na sua operação' e depois para 'Cuidados'.
- Se algum termo aparecer antes de você conhecer, o glossário no fim define cada um em uma linha.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## O que a Meta anunciou e por que isso importa

A Meta descreveu, no blog de engenharia da empresa, um framework de anonimização para dados não estruturados: o conjunto de técnicas que a empresa construiu nos últimos mais de dois anos para encontrar e remover informação pessoal antes do treino, de modo que os modelos fiquem expostos apenas à informação de que precisam. O objetivo declarado é reduzir a identificabilidade do texto transformado de forma que a possibilidade de reidentificação, por um invasor externo ou por uma tentativa interna de reverter o processo, seja muito baixa.

A motivação é o produto. A Meta diz que sua visão é construir uma superinteligência pessoal que funcione para todo mundo, e que para isso os produtos de IA generativa precisam entender e interagir com pessoas do mundo inteiro: falar mais idiomas, com entendimento profundo de dialetos regionais e contextos culturais, e sustentar agentes como o Muse. Uma das formas de instalar essas capacidades nos produtos é o dado usado no treino.

Parte do dado mais eficaz vem dos apps e dos serviços da empresa. Isso inclui posts feitos em grupos do Facebook, que a empresa descreve como ricos em idiomas globais e em sintaxe conversacional regional, e que trazem as perguntas práticas do dia a dia: consertar um carro barulhento, saber a moda do momento, achar um presente adequado à idade. Esse tipo de conteúdo tem exatamente os padrões que a empresa quer que o modelo aprenda, mas também pode conter informação pessoal que ela não quer que o modelo treine.

O ponto de atrito é a expectativa de quem publica. Quando alguém escreve numa plataforma, compartilha detalhes sobre si, sobre amigos e sobre a família, esperando que aquilo chegue apenas à audiência que escolheu. Para o treino, esses detalhes não têm valor prático: a empresa quer que o modelo aprenda padrões úteis, não a vida de quem escreveu. Daí a decisão de tratar a informação pessoal como um problema a resolver antes do treino, e não como um risco a administrar depois.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Por que anonimizar texto é mais difícil que anonimizar tabela

Anonimizar tem definição legal, e ela é mais dura do que parece. Quando uma organização afirma que um dado é anônimo, precisa atender a padrões específicos de privacidade: sob muitas leis de proteção de dados, anonimizar significa transformar o dado de modo que uma pessoa não possa mais ser identificada por meios razoavelmente prováveis de serem usados, seja a partir dos dados sozinhos, seja em combinação com outras informações disponíveis. Some informações que existem fora do conjunto, e o padrão continua valendo.

Isso já é prática estabelecida em áreas como saúde e finanças. O obstáculo é que a maioria das técnicas padrão foi construída para dado estruturado, que chega em tabelas com campos e valores claramente esquematizados: planilha de folha de pagamento, dados demográficos de censo, informação de saúde de pacientes de clínica. Nesses casos, cada informação está num campo nomeado, e dá para aplicar regra sobre campo. Um post solto não tem campo nenhum.

Aplicadas a dado não estruturado, texto livre, imagens, áudio e vídeo, que é o tipo de dado que existe nas plataformas —, as técnicas e os padrões da indústria são muito menos maduros. Os atributos que tornam um texto identificável são mais variados, mais difíceis de detectar com ferramentas padrão em escala, e podem ser influenciados por atributos contextuais não óbvios escondidos no próprio conteúdo.

A consequência é direta: Dado não estruturado não pode ser anonimizado com 100% de acurácia. É preciso medir para mostrar que um invasor razoavelmente não conseguiria encontrar informação pessoal, mesmo tivesse acesso ao dado transformado. Foi para resolver esse impasse que a Meta montou um framework com duas partes: um conjunto de transformações que reduzem a identificabilidade mantendo os padrões úteis, e uma forma de medir o quanto os dados resistem a esforços de reidentificação depois da transformação.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## As seis etapas do framework

O framework é implementado como um processo de seis etapas, e a aplicação exata varia um pouco conforme o tipo de dado não estruturado. A própria empresa espera que o método evolua junto com a IA: à medida que a capacidade dos modelos avança, tanto as técnicas de mitigação quanto as ferramentas disponíveis a um invasor motivado melhoram, e a medição, os modelos de ataque e a altura da barra acompanham.

A ordem das etapas é o que dá segurança ao processo. Primeiro você corta a ponte com a conta, para que nada depois possa ser desfeito por dentro. Depois detecta, avalia o risco de cada detecção, remove ou substitui, e só então mede o que sobrou, porque medir antes de transformar não mede nada. Por fim, isola o resultado, porque um dado irreversível sozinho ainda pode ser desfeito por fora.

A descrição e os exemplos da publicação focam em dado textual, que é o caso mais fácil de mostrar: dá para ver o trecho marcado e o trecho substituído.

```
Remove Structured Metadata
Detect potential identifiers
Identifiability risk assessment
Remove or replace identifiable information
Measure residual identifiability
Ring-fence the anonymized data
```

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Etapa 1 — Remover metadados estruturados

Antes de transformar o conteúdo não estruturado, a Meta retira toda a informação estruturada e todo metadado que possa ligar aquele conteúdo a uma conta, como o nome ou o ID da conta no Instagram ou no Facebook. O que sobra é conteúdo isolado, sem elo com o ecossistema da empresa.

Esse passo vem primeiro porque ele fecha a porta interna. Se os identificadores estruturados continuassem no registro, um mapeamento interno de ID ou qualquer outro metadado poderia ser usado para reconectar o dado transformado ao dono original ou a outros usuários, inclusive por quem já tem acesso à base, sem precisar de nenhum ataque externo.

No exemplo da empresa, o post do grupo do Facebook e a conta da pessoa que o publicou são desassociados do texto, junto com os identificadores estruturados que existiam nos sistemas internos. O resultado é um conteúdo que ainda diz tudo o que dizia, mas que não aponta para ninguém dentro da plataforma.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Etapa 2 — Detectar identificadores diretos e indiretos

Depois de isolar o conteúdo, a empresa faz uma varredura em busca de qualquer coisa que poderia ajudar a identificar um indivíduo, encontrando e marcando o que chama de identificadores. A distinção entre os dois tipos é o conceito central de todo o resto do processo, e ela é simples de enunciar: o identificador direto identifica sozinho; o indireto não identifica sozinho, mas pode se tornar identificável em combinação ou em contexto.

Entram como identificadores diretos, por exemplo, nome completo, número de telefone e endereço de e-mail. Entram como indiretos nomes parciais, localizações imprecisas, datas de nascimento e idades, cada um isolado não entrega ninguém, e o perigo deles só aparece quando somam.

A varredura usa um conjunto de soluções de aprendizado de máquina e de modelos de linguagem, algumas desenvolvidas internamente. Para qualquer base específica, a empresa configura o melhor conjunto disponível conforme o tipo de dado, e o mais comum é o uso de uma ferramenta interna chamada PriNER. No exemplo que acompanha a publicação, as ferramentas marcam oito identificadores diretos, nomes, telefones e e-mails, e mais identificadores indiretos, incluindo idade, empregador e localização imprecisa.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## PriNER: o modelo que lê o contexto da palavra

PriNER, a abreviação de Privacy Named Entity Recognition, é o modelo que faz a maior parte desse trabalho de marcação. Ele é um GLiNER ajustado especialmente, com um backbone mmBERT, um modelo de linguagem encoder-only, ou seja, que só lê texto, treinado em mais de 1.800 idiomas, e sua função é identificar e rotular trechos exatos de texto potencialmente identificável.

A vantagem desse desenho é a leitura de contexto. Em vez de depender só de padrões fixos, como o formato de um número de telefone, o PriNER usa o redor do trecho para avaliar se aquilo corresponde a um dos identificadores da lista. Isso importa porque muita informação pessoal não tem formato: um apelido, uma cidade e uma profissão só viram problema quando combinados. A segunda vantagem é de custo, o modelo consome bem menos computação do que rodar inferência de um grande modelo de linguagem para a mesma tarefa.

Os dados de treino e avaliação combinam texto real anotado por humanos com exemplos sintéticos, e essa mistura existe para melhorar a cobertura de identificadores infrequentes, como número de passaporte e número de segurança social. A empresa continua expandindo os idiomas e os tipos de identificador cobertos, e ajustando o modelo em documentos complexos: textos mais longos, conversas de vários turnos e texto associado a mídia multimodal, como legendas de imagem, extrações de OCR e transcrições de áudio.

Hoje, a solução detecta 31 tipos granulares de identificador pessoal em 63 idiomas. Em comparação com ferramentas líderes de detecção de identificadores, feita com conteúdo real gerado por usuários de Facebook e Instagram, a empresa afirma que seu modelo vai tão bem quanto ou melhor, na maioria dos idiomas e casos de uso.

Fonte: <https://github.com/urchade/GLiNER>

## Quatro camadas de detecção no mesmo dado

Nenhuma ferramenta dá conta sozinha, e a empresa monta um sistema flexível em volta do PriNER para garantir que a configuração certa seja usada em cada tipo de dado. Além do modelo interno, entram uma versão ajustada do Privacy Filter da OpenAI, treinada no estilo próprio de dado da Meta; bibliotecas internas de expressões regulares, que são regras fixas de texto; e modelos de detecção baseados em LLM, que podem ser usados em combinação com o PriNER.

A combinação muda conforme o tipo de dado, e as diferentes configurações de detecção são avaliadas continuamente para manter o desempenho em nível de referência. A escolha não é fixa: um texto com muitos números de conta pede uma camada diferente de um texto de conversa informal.

Esse detalhe é importante para quem lê os números do processo com ceticismo. O patamar de acerto citado pela Meta se refere ao PriNER avaliado isoladamente, comparado a ferramentas líderes de detecção em conteúdo real.

Fonte: <https://github.com/openai/privacy-filter>

## Os 31 tipos de dado pessoal, em oito grupos

![A lista cobre 31 tipos granulares de identificador pessoal, em oito grupos.](figuras/09-os-31-tipos-de-dado-pessoal-em-oito-grup.png)

_A lista cobre 31 tipos granulares de identificador pessoal, em oito grupos._

A lista que o processo cobre tem 31 tipos granulares de identificador pessoal, organizados em oito grupos. Conhecer os grupos ajuda a entender por que a detecção não se resolve com um formato de expressão regular: parte do que importa não tem forma reconhecível e só aparece no contexto.

Cada grupo abaixo traz os exemplos que a própria publicação lista dentro dele. Repare que o último grupo existe justamente para guardar o que não identifica sozinho, é a matéria-prima dos identificadores indiretos que a etapa seguinte vai medir.

- Nomes e dados de contato: Nomes completos, endereços de e-mail, números de telefone.
- Contas e autenticação: Identificadores de produtos Meta; nomes de usuário e handles fora da Meta; segredos de autenticação, como senhas, chaves de API e tokens de acesso.
- Identificadores de governo: Números de carteira de motorista; documentos emitidos pelo governo; CPF e identificadores fiscais individuais; números de passaporte; números de registro de residente (RRN); números de segurança social.
- Identificadores financeiros: Números de conta bancária; números de cartão de pagamento; números de roteamento bancário; identificadores de criptomoeda; números internacionais de conta bancária (IBAN).
- Aparelhos e redes: Endereços IP; endereços MAC; identidades de equipamento móvel (IMEI); números de identificação móvel (MIN); identificadores únicos de dispositivo (UDID).
- Endereços e veículos: Endereços de rua; localizações GPS; números de placa; números de identificação do veículo (VIN).
- Detalhes pessoais: Nomes parciais; idades; datas de nascimento.
- Localizações gerais e detalhes de veículo: Localizações imprecisas, como uma cidade; identificadores gerais de veículo, como marca ou modelo.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Etapa 3 — Avaliar o risco de identificabilidade

Marcar não é o mesmo que ser risco. Depois da detecção, é preciso verificar se cada marcação está correta, porque há falso positivo e há informação pessoal que não identifica ninguém. Um nome de lugar público pode conter um nome de pessoa dentro, o exemplo da empresa é o Aéroport de Paris-Charles de Gaulle, e isso não é dado pessoal. Do mesmo modo, chamar alguém só pelo primeiro nome, como 'John', não estreita a identidade de um indivíduo de forma significativa, assim como dizer 'um médico em Nova York' não leva a nenhum médico nem a nenhum paciente específico.

A régua que decide é um critério de bolso alinhado ao k-anonimato das tabelas estruturadas: se a combinação de identificadores num conteúdo puder ser usada para reduzir alguém a menos de 100 pessoas, o identificador precisa ser removido ou substituído. Grupo com mais de 100 é risco baixo; grupo de 100 ou menos é risco alto. A ideia por trás é limitar quantos candidatos restam para quem quer descobrir quem é a pessoa.

Esse cálculo é inherentemente impreciso, porque medir o tamanho exato da população de cada combinação aberta de informação pessoal é inviável. Por isso a empresa usa modelos de linguagem para raciocinar sobre o tamanho do grupo, avaliando o conteúdo inteiro. Isso permite operar a avaliação em escala, mas exige teste contínuo da eficácia desse tipo de checagem em avaliações offline.

A empresa também trata informação inerentemente pública como caso à parte: informações sobre figuras públicas em contexto público, de mídia amplamente disponível ou sobre uma empresa. Quando esse conteúdo já está disponível publicamente fora das plataformas da Meta, incluí-lo no conjunto não é considerado perda de privacidade, e ele permanece no texto sem remediação.

No exemplo da publicação, 14 trechos foram detectados e 8 foram julgados identificáveis. Nomes e dados de contato exigem remediação automaticamente; local de moradia e emprego podem identificar em combinação e também precisam ser tratados. Depois que esses detalhes saem ou são trocados, 'Houston' e '34' podem ficar, porque a remediação dos outros identificadores torna esses dados genéricos demais para apontar o autor do post. Já informação de foro e de clube, como '200 Elm Avenue', '(713) 555-0123' e o e-mail correspondente, é informação pública e permanece.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Etapa 4 — Substituir em vez de apagar

Com a avaliação pronta, a empresa remove tudo que foi marcado como risco alto, geralmente substituindo por dado sintético, embora também possa apagar ou redigir. A substituição é a preferida por dois motivos. Primeiro, porque mantém o dado realista para treino: um buraco no meio da frase ensina mal o modelo. Segundo, porque, na unlikely hipótese de algum dado pessoal passar pela avaliação de risco, a substituição o esconde no meio dos dados falsos, ficando em geral indistinguível para quem lê.

Nenhuma informação pessoal real de ninguém é usada como substituto, então qualquer coincidência com uma pessoa real é casual. E depois da substituição, o mapeamento de volta ao trecho original é deletado, de modo que a troca não possa ser revertida.

Substituir mantendo os padrões do original é a parte difícil. É preciso cuidado para não trocar um nome masculino por um feminino, por exemplo, e para não introduzir um erro factual que acabaria alimentando desinformação nos dados de treino. A empresa acompanha esse trabalho medindo as substituições em eixos de qualidade.

- Context Preservation: A substituição cabe no cenário; um endereço de Lagos continua com cara de Lagos, e 'meu médico' não vira 'meu professor'. Se nomes e lugares regionais escaparem para um padrão genérico, o modelo deixa de aprender um conjunto diverso de padrões regionais.
- Semantic Consistency: Referências à mesma pessoa andam juntas, nome, apelido, usuário e pronomes. Substituir de forma inconsistente faz o texto perder o sentido.
- Factuality: Datas, idades e lugares continuam coerentes, e fatos conhecidos não são trocados por errados. Anonimizar deve remover quem é a pessoa, não corromper o que é verdadeiro e público.
- Coherence: Gramática e tom ficam intactos; um número de telefone continua com forma de número de telefone. Texto danificado aparece depois como saída travada ou malformada.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Etapa 5 — Medir o risco residual antes de chamar de anônimo

As quatro etapas anteriores são imperfeitas por natureza: até o melhor modelo de detecção não pega 100% dos identificadores, um LLM pode errar o julgamento de risco em caso de borda, e a substituição pode deixar passar algo ou produzir uma troca tão óbvia que não esconde o dado real. Por isso a empresa roda um teste independente, que estima o Risco Residual de Identificabilidade (RIDR) e exige que ele fique abaixo de um limite.

A lógica da medição é modelar um invasor motivado. Assume-se que ele obteve o conjunto anonimizado inteiro, improvável na prática, e justamente por isso escolhido para segurar um padrão muito alto. Ele sabe que o dado passou pela transformação e que parte da informação é fabricada, mas não sabe quais peças são fabricadas, quais registros ainda descrevem uma pessoa real, nem quantos são esses. Ele lê os registros em ordem aleatória e na íntegra, usa a melhor tecnologia disponível (um LLM de fronteira, porque verificar tudo na mão não cabe na escala), julga cada candidato como real ou falso, e tudo o que julga real ele tenta verificar, o que exige corroboração de fora do conjunto e custa tempo e dinheiro de verdade. Se a tentativa mostra que era falso, o esforço foi desperdiçado do mesmo jeito. Ele não tem paciência infinita: num registro, tolera só um número limitado de tentativas falhas antes de passar adiante; no conjunto, abandona o ataque se a maioria dos registros só contiver informação falsa.

Há uma premissa muito forte nesse modelo: Assume-se detecção perfeita de identificadores, em que o invasor acha todos os identificadores, reais ou sintéticos, e nunca acha o que não é identificador. A própria empresa chama isso de premissa muito irreal e conservadora, que torna o ataque mais forte e simplifica o tratamento do problema.

Para estimar as duas grandezas que vêm dos dados, a quantidade de informação identificável real que sobrou e a quantidade de substituição sintética bem-sucedida —, a empresa amostra o dado transformado e avalia a identificabilidade por um juiz LLM, calibrado contra um conjunto dourado anotado por humanos. A amostragem permite usar o método de maior computação disponível, em geral o LLM de fronteira, para replicar a avaliação de um humano bem informado, e a calibração corrige vieses conhecidos em relação à verdade humana. O juiz é informado do que já foi substituído, para não confundir dado sintético com identificador real que sobrou.

A barra é fixa: RIDR menor ou igual a 1% é o ponto em que, segundo a empresa, um ataque bem-sucedido aos dados se torna imprático. O que essa barra faz na prática é exigir que a taxa de recall nas etapas de detecção, avaliação e remediação seja alta o bastante, recall alto é o que necessarily resulta em pouca informação real sobrando e muita sintética, que é o que derruba o RIDR.

A quantidade de recall exigida muda conforme o quão prevalente é a informação identificável no conjunto. Em prevalência baixa, ela já é rara o bastante e não se exige recall tão alto; em prevalência alta, a exigência sobe muito, e 1% costuma pedir recall acima de 95% nos níveis mais altos. Os números abaixo são da tabela da publicação, com as premissas fixas indicadas.

- RIDR ≤ 1%: O limite usado para considerar um conjunto anônimo; abaixo dele, o ataque é considerado imprático.
- P = 20%: A paciência do invasor, expressa como fatia do conjunto. Ele abandona o ataque depois de desperdiçar tentativas de verificação em 20% dos registros. Se a taxa de queima de paciência for menor que P, por exemplo 10% com P = 20% —, assume-se que ele vai até o fim do conjunto e acha toda a informação identificável possível.
- K = 1: número de tentativas de verificação falhas toleradas dentro de um documento antes de passar ao próximo; com k = 1 a aproximação do modelo é exata, porque nada foi consumido ainda.
- A_real = 75% e A_synth = 75%: Taxa com que o invasor reconhece corretamente como real uma informação pessoal real, e como falsa uma informação sintética, antes de gastar verificação.
- Cerca de 3 instâncias identificáveis por registro que tem ao menos uma, seguindo distribuição de Poisson.
- Recall exigido para passar na barra de 1%: 92,52% quando 10% dos registros carregam informação identificável; 96,36% com 20%; 97,60% com 30%; 98,36% com 50%.
- Na mesma tabela, com 10% de prevalência, 90% de recall produz RIDR de 1,3133% (não passa) e 95% de recall produz 0,6801% (passa). Com 50% de prevalência, 95% de recall ainda deixa 3,1579%, só passa acima de 98,36% de recall, quando 99% já dá 0,6061%.
- O cálculo do RIDR depende de seis variáveis: n_real e n_synthetic, que são resultados medidos no próprio dado, e A_real, A_synth, P e k, que são premissas sobre a habilidade e o comportamento do invasor.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Etapa 6 — Isolar o dado anonimizado

Nesse ponto, as substituições são irreversíveis em relação ao conjunto isolado: todo metadado estruturado foi removido, impossibilitando rastrear um registro de volta a quem o publicou ou ao grupo onde foi feito, e o mapeamento do identificador original para o dado substituto foi deletado. Ainda assim, a anonimização pode ser desfeita olhando para o dado original, que continua retido nos sistemas da empresa, separado do dado anônimo.

Isso cria dois riscos que precisam ser tratados antes de considerar o dado plenamente anônimo: o processo que atua sobre o dado anônimo poder ser contaminado com o dado original, e as pessoas com acesso ao dado anônimo poderem consultar os originais para descobrir identidades verdadeiras. A empresa responde com uma combinação de controle técnico e de política.

Quando o framework é usado para anonimizar dado de treino, o dado passa por uma plataforma de conformidade desenhada para garantir que só passe o conteúdo que cumpriu as mitigação planejadas, neste caso, entra somente depois de certificado como apto à barra de RIDR. Dado que não atinge a barra não é considerado conforme por padrão e não pode entrar no pool de treino. Antes da ingestão nessa plataforma, rodam checagens direcionadas de linhagem de tabela, procurando junções que possam tentar reconectar o dado transformado aos registros originais.

Do lado da política, o objetivo é garantir que funcionários não acessem os originais para consultar identidades verdadeiras, e as políticas de dados da empresa proíbem explicitamente a reidentificação. O acesso a todas as tabelas, registros originais, tabelas temporárias e intermediárias e o dado anônimo resultante, é governado por permissões impostas pelo sistema e exige propósito de negócio documentado e aprovação nas regras de acesso aplicáveis. Esses controles se somam às proteções de segurança que já valem para toda a empresa, contra acesso não autorizado ou abuso por atores internos e externos maliciosos.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Os três caminhos e o custo de cada um

Mesmo a melhor tecnologia que detecta e remove informação pessoal de texto não é 100% acurada, e é isso que cria o problema central da operação: insistir na perfeição leva à sobrecoreção, ou seja, substituir entidades que não deveriam ser substituídas, e sobrecoreção prejudica a utilidade do dado para o treino. Cada caso, portanto, pesa três pratos ao mesmo tempo: o escopo da remoção de informação pessoal, o impacto na qualidade do dado de treino e o custo de computação.

A empresa navega esse equilíbrio aplicando frameworks diferentes conforme a probabilidade de dano do dado envolvido. Na prática, escolhe entre o framework descrito na publicação e duas técnicas variantes. A tabela abaixo resume o que a publicação compara, com o impacto sobre a qualidade e o custo de cada caminho.

- Remoção de identificador direto: Indicada para dado menos relevante do ponto de vista de privacidade, por exemplo, dado das plataformas em que os usuários já esperam que ele seja usado no treino, mas que pode conter informação pessoal que não se quer que o modelo aprenda. Aplica remoção de dado estruturado e substituição de identificador direto. Impacto na qualidade dos dados para treino: pequeno, porque remover ou substituir identificador direto de indivíduos não públicos raramente causa perda de qualidade e identificadores numéricos são estruturalmente fáceis de trocar. Custo de computação: médio.
- Anonimização (o framework descrito): Indicada para dado mais relevante do ponto de vista de privacidade, o que não pode ser usado na forma original e exige transformação abrangente para servir ao treino. Aplica remoção de dado estruturado, substituição de identificador direto, avaliação de risco de identificabilidade, substituição de identificador indireto e medição de RIDR. Impacto na qualidade: médio, porque mais substituições são mais difíceis de manter consistentes no contexto e na gramática, e normalmente se observa regressão de qualidade maior quando a anonimização é aplicada. Custo de computação: alto.
- Geração de dado sintético: Indicada para o dado mais relevante do ponto de vista de privacidade, em que a Meta não acessa e não usa o conteúdo original; em vez disso, os processos de treino e de avaliação são aumentados com dado sintético. Impacto na qualidade: alto, porque os conjuntos só se parecem de forma direcional com o dado original, com grandes mudanças de distribuição. Custo de computação: muito alto.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Como aplicar a ideia na sua operação

O que transfere para quem não é o modelo da Meta, e sim o corte que ela faz: de um lado o padrão da conversa, do outro a vida de quem escreveu. Abaixo, o mesmo exercício em uma base parada de operação, sem inventar ferramenta nem processo que não exista no seu caso.

1. Pegue uma base parada da sua operação, chamados, ordens de serviço, avaliações, mensagens de clientes, e separe as duas metades: o que é padrão de conversa e o que é informação da pessoa. O resultado esperado é você conseguir dizer, por registro, o que ali ensina conversa e o que ali pertence a alguém.
2. Siga a ordem das seis etapas antes de qualquer teste: corte primeiro o que liga o texto à conta, depois detecte, avalie o risco, substitua e só então meça o que sobrou. O resultado esperado é um processo em que a medição final avalia o dado já transformado, e não o original.
3. Use a metade do padrão para montar sua base de consulta e testar prompt sem carregar a vida de ninguém. O resultado esperado é um conjunto em que dá para consultar e experimentar sem que nenhum registro aponte para uma pessoa.
4. Mande a outra metade para arquivo morto. O resultado esperado é que a experiência acumulada pela equipe continue existindo como histórico, sem o nome junto.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Cuidados

Antes de confiar em qualquer número de anonimização, vale saber onde a medida da Meta é conservadora, e por que ela pune a própria empresa. A empresa assume que o invasor teria 75% de acerto em reconhecer dado sintético antes de verificar, o que ela mesma considera provavelmente exagerar a capacidade do atacante, particularmente para nomes. Assume também recall perfeito na detecção de toda a informação pessoal que sobrou, quando justamente o que sobrou é o mais difícil de achar e exigiria meios caríssimos para ser encontrado por completo.

- O RIDR trata instâncias identificáveis como binárias e não considera variação no tamanho do grupo: muita informação identificável que um invasor encontraria revelaria um grupo de até 100 candidatos que exigiria verificação e custo adicionais, o que não entra na conta.
- O RIDR também não considera a oportunidade de dano real: um nome verdadeiro encontrado sem informação adicional nem contexto privado não oferece nada para explorar. Somado à barra alta de recall, isso significa que o risco residual ponderado por dano é estritamente menor do que o medido.
- Forçar perfeição custa utilidade: Como nenhum detector chega a 100%, sobrecoreção troca o que não devia e texto remendado demais perde valor para o treino. Todo caso pesa escopo da remoção, qualidade do dado e custo de computação.
- A aplicação exata do framework varia por tipo de dado não estruturado, e a empresa espera que ele evolua junto com a IA. A intenção declarada é aplicar o mesmo framework a imagem, áudio e vídeo, e voltar ao assunto quando as técnicas amadurecerem.
- O modelo de invasor escolhido é um entre outros que poderia ser testado: ataque aleatório e em escala, com acesso razoável a fontes externas amplamente disponíveis, invasor sem habilidade de investigação ou detetive, recursos finitos e sem alvos predefinidos, atacando pela busca de informação identificável e não por inferência de estilo de escrita. A empresa acredita que dados que resistem a esse ataque tendem a resistir a outros, e quer testar ativamente essa hipótese.
- Onde entra revisão humana: O juiz que estima o que sobrou é calibrado contra um conjunto dourado anotado por humanos, e a avaliação de risco feita por LLM precisa ser testada continuamente em avaliações offline. Quem aplica isso numa base própria precisa manter esse olho humano no ciclo, porque a avaliação automática erra em caso de borda.
- Antes de tratar um conjunto como pronto para treino, confira três coisas que a publicação trata como condição e não como sugestão: que o risco residual foi medido depois da transformação e não antes, que o mapeamento entre original e substituto foi deletado, e que o acesso ao original e ao transformado tem propósito documentado e aprovação.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Glossário

- PII (informação pessoal identificável): Qualquer informação no texto que Ajude a identificar um indivíduo.
- Dado não estruturado: Texto livre, imagem, áudio e vídeo, dado sem campos esquematizados, ao contrário de uma tabela.
- Identificador direto: Dado que identifica alguém sozinho, como nome completo, telefone ou e-mail.
- Identificador indireto: Dado que não identifica sozinho, mas identifica em combinação ou contexto, como idade, cidade ou data de nascimento.
- K-anonimato: técnica de dado estruturado que limita quantos candidatos restam para uma pessoa; aqui serve de referência para a régua de grupo de 100 ou menos.
- Recall: Proporção entre os dados pessoais que de fato existem e os que o processo acha e corrige.
- RIDR (risco residual de identificabilidade): estimativa de quantas vezes um invasor motivado identificaria pessoas reais no conjunto já transformado.
- Invasor motivado: Modelo de ataque usado na medição, alguém com o conjunto inteiro, sem saber quais partes são falsas, que gasta tempo e dinheiro para verificar suspeitas e desiste quando o custo passa da paciência disponível.
- Paciência (P): Fatia do conjunto em que o invasor tolera desperdiçar verificação antes de abandonar o ataque.
- GLiNER: Modelo de detecção de entidades que serve de base ao PriNER.
- MmBERT: modelo de linguagem encoder-only, treinado em mais de 1.800 idiomas, usado como backbone do PriNER.
- Encoder-only: Modelo de linguagem que apenas lê e representa texto, sem gerá-lo.
- Privacy Filter (OPF): Ferramenta da OpenAI de filtragem de informação pessoal, aqui usada em versão ajustada ao estilo de dado da Meta.
- Expressão regular: Regra fixa de texto que casa padrões conhecidos, como o formato de um número de telefone.
- Juiz LLM: Modelo de linguagem usado para avaliar amostras do dado transformado e estimar quanto de informação identificável sobrou.
- Conjunto dourado: Amostra anotada por humanos usada para calibrar o juiz LLM e corrigir vieses conhecidos.
- Linhagem de tabela: O rastro de onde cada dado veio; checagens de linhagem procuram junções que reconectem o dado transformado ao original.
- Dado sintético: Informação inventada usada como substituto, sem relação com pessoa real.
- OCR (reconhecimento óptico de caracteres): Extração de texto a partir de imagem.
- Muse: Agente de IA citado pela Meta como exemplo da capacidade que seus modelos precisam sustentar.

## Para onde ir depois

- Leia o texto oficial publicado no Engineering at Meta: ele traz os exemplos de post, de marcação de identificadores e de substituição que sustentam as etapas descritas aqui.
- Abra os repositórios de GLiNER e do Privacy Filter para entender de perto as duas peças de detecção que a empresa combina com as suas próprias ferramentas.
- Aplique o exercício das duas metades numa base parada da sua operação e meça o que sobrou de identificável antes de usar esse dado em qualquer teste de prompt.
- Acompanhe o desdobramento anunciado pela empresa: a intenção é aplicar o mesmo framework a imagem, áudio e vídeo e voltar ao assunto quando as técnicas amadurecerem, porque a régua de medição e as ferramentas do atacante evoluem junto.

Fonte: <https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/>

## Além do vídeo

- Um segundo gráfico da publicação mostra que reduzir a tolerância do invasor à verificação falhada não derruba significativamente a barra de recall exigida: as curvas se sobrepõem até o orçamento de paciência limitar a busca, e então o recall exigido se estabiliza.
- Os detalhes de como o modelo trata as tentativas de verificação como uma corrida de Bernoulli, cada tentativa independente, com probabilidade fixa de sucesso, e por que isso é exato quando k = 1 e converge conforme os registros guardam mais identificadores.
- A observação de que tratar as tentativas como independentes é uma aproximação, já que um esforço gasto verificando uma substituição elimina essa opção do pool de identificadores restantes, tornando o que sobra potencialmente mais rico.
