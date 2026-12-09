# Mythos 5.2 e Opus 5.5 barram busca de falhas em criptografia

_2026-12-09 · noticia_

Esta apostila explica a nova trava da Anthropic que impede o Claude de ajudar na pesquisa para quebrar criptografia amplamente usada, incluindo o Mythos 5.2, o Opus 5.5 e o Fable 5.2. Você vai entender quais tipos de pesquisa ficam bloqueados, por que o bloqueio vale até para profissionais verificados e por que a decisão veio logo depois de alertas da NSA e de um achado sobre criptografia de curva elíptica. Também vai ver o que continua liberado, onde a trava pode errar e como conferir cada informação na fonte. No fim, você sabe separar o que é fato confirmado do que ainda é relato indireto.

## O fato

A Anthropic, empresa que desenvolve o Claude, passou a proibir o uso de seus modelos para pesquisar vulnerabilidades em algoritmos de criptografia amplamente usados. A empresa afirmou que as novas salvaguardas estão em vigor no Mythos 5.2, no Opus 5.5 e no Fable 5.2, e que valem para todos os usuários.

A informação foi publicada pelo TechCrunch em 8 de dezembro de 2026. A empresa se manifestou em uma atualização do próprio site, e a reportagem cita a declaração em que ela descreve o alcance da trava.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## Por que isso importa

A criptografia é o conjunto de técnicas que protege mensagens, dados e transações contra quem não deveria lê-los. Ela funciona com base em algoritmos padrão, que são conhecidos, testados e usados por muitos serviços ao mesmo tempo. Por isso, uma falha em um desses algoritmos pode afetar um número muito grande de sistemas de uma vez.

Pesquisadores de segurança estudam esses algoritmos justamente para encontrar falhas antes que alguém mal-intencionado as explore. Quando um modelo de IA passa a ajudar nessa busca, ele vira uma ferramenta de pesquisa poderosa, e também uma possível arma. Esse é o equilíbrio que a decisão da Anthropic tenta ajustar.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## O que a trava bloqueia

![A trava cobre algoritmos padrão, substitutos pós-quânticos e protocolos seguros.](figuras/03-o-que-a-trava-bloqueia.png)

_A trava cobre algoritmos padrão, substitutos pós-quânticos e protocolos seguros._

A trava atinge a pesquisa que busca novas formas de quebrar criptografia amplamente usada. Segundo a Anthropic, isso inclui ataques aos algoritmos padrão de hoje, ataques aos seus substitutos pós-quânticos e o desenho de protocolos de comunicação segura.

Criptografia pós-quântica é o conjunto de algoritmos desenhados para resistir a computadores quânticos, que, no futuro, poderiam quebrar os métodos atuais. Ao incluir esses substitutos na trava, a Anthropic bloqueia tanto a pesquisa sobre o presente quanto a preparação para o que vem depois.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## Quem é afetado

A trava vale para o Mythos 5.2, o Opus 5.5 e o Fable 5.2, e para todos os usuários desses modelos. Ela também alcança o Cyber Verification Program, grupo de profissionais de segurança verificados que tinha acesso bem mais livre aos modelos para pesquisa.

Isso quer dizer que a verificação não muda a regra. Mesmo quem está no programa esbarra na trava quando a pesquisa busca quebrar algoritmos amplamente usados. Quem pergunta não altera a resposta do modelo para esse tipo de pedido.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## O que continua liberado e onde a trava pode errar

A Anthropic diz que as novas regras não foram desenhadas para bloquear outros tipos de trabalho com criptografia, desde que eles não busquem quebrar algoritmos amplamente usados. Ou seja, o tema criptografia não está proibido em si. O recorte é a tentativa de quebrar.

A própria empresa admite que a trava pode bloquear trabalho legítimo, como certas pesquisas de matemática que se sobrepõem à criptografia. Ela afirmou que vai trabalhar para que isso aconteça com menos frequência. Quem usa o Claude em trabalho desse tipo pode ser barrado sem ter feito nada errado.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## A semana que antecedeu a decisão

A decisão veio no fim de uma semana de movimentações. Em 2 de dezembro, a NSA, agência de segurança dos Estados Unidos, emitiu um alerta descrito como preocupante, mas vago. Ele pedia que empresas adotassem algoritmos de criptografia pós-quântica.

No dia seguinte, 3 de dezembro, um grupo de empresas de tecnologia publicou comunicado próprio pedindo que o setor seguisse a orientação do governo. Esse conjunto de alertas formou o contexto em que a Anthropic anunciou a trava.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## O achado em criptografia de curva elíptica

Em 5 de dezembro, a Anthropic e a OpenAI divulgaram um comunicado conjunto. Nele, explicaram que pesquisas de criptografia feitas com seus modelos tinham acendido alertas em órgãos federais dos Estados Unidos.

Segundo o TechCrunch, citando o New York Times, as duas empresas identificaram uma vulnerabilidade na criptografia de curva elíptica. Essa criptografia é uma forma de criptografia de chave pública muito usada e sustenta a defesa de muitos serviços e aplicações. A Anthropic teria encontrado a falha em outubro, e a OpenAI teria reproduzido o achado em novembro.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## Os números

![Da falha encontrada em outubro ao comunicado conjunto de 5 de dezembro.](figuras/08-os-numeros.png)

_Da falha encontrada em outubro ao comunicado conjunto de 5 de dezembro._

- 3 modelos: Mythos 5.2, Opus 5.5 e Fable 5.2. São os três modelos da Anthropic em que a trava está em vigor.
- 2 de dezembro: data do alerta da NSA pedindo migração para criptografia pós-quântica.
- 3 de dezembro: dia em que empresas de tecnologia publicaram comunicado pedindo que o setor seguisse a orientação.
- 5 de dezembro: data do comunicado conjunto da Anthropic e da OpenAI sobre os alertas em órgãos federais.
- Outubro e novembro: meses em que a Anthropic teria encontrado a falha e a OpenAI, segundo relato, a teria reproduzido. Os números indicam a ordem dos fatos, não a gravidade da falha.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## O que muda para você

Imagine que você faz pesquisa de segurança e quer ajuda do Claude para encontrar uma falha em um algoritmo padrão de criptografia. Esse pedido está barrado pela trava, para qualquer usuário, inclusive verificado.

Agora imagine que você estuda criptografia para entender como um protocolo de comunicação segura funciona, sem buscar quebrá-lo. Segundo a Anthropic, esse tipo de trabalho não foi desenhado para ser bloqueado. Se o seu tema for matemática que se sobrepõe à criptografia, vale ficar atento, porque a trava pode barrar por engano.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## O que conferir

- Fato confirmado pela empresa: a trava está em vigor no Mythos 5.2, no Opus 5.5 e no Fable 5.2, para todos os usuários, incluindo o Cyber Verification Program.
- Fato confirmado pela empresa: a trava pode bloquear trabalho legítimo, e a Anthropic diz que vai reduzir esses casos.
- Relato indireto: a falha em criptografia de curva elíptica chega por reportagem que cita o New York Times. A descoberta pela Anthropic em outubro e a reprodução pela OpenAI em novembro são descritas com a palavra teria, por isso são informações a acompanhar, não conclusões definitivas.
- Recorte: a trava cobre pesquisa que busca quebrar algoritmos amplamente usados. Não cobre, segundo a empresa, outros trabalhos com criptografia que não tenham esse objetivo.

Fonte: <https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/>

## Glossário

- Criptografia: técnicas que protegem informações para que só quem tem a chave certa consiga lê-las.
- Algoritmo padrão: método de criptografia amplamente conhecido e adotado por muitos sistemas.
- Criptografia de curva elíptica: tipo de criptografia de chave pública muito usado para proteger serviços e aplicações.
- Criptografia pós-quântica: algoritmos desenhados para resistir a ataques de computadores quânticos.
- Protocolo de comunicação segura: conjunto de regras que define como duas partes trocam dados de forma protegida.
- Cyber Verification Program: programa da Anthropic que reúne profissionais de segurança verificados, com acesso mais amplo aos modelos para pesquisa.
- NSA: Agência de Segurança Nacional dos Estados Unidos, responsável pela segurança de informações do governo.

## Para onde ir depois

- Leia a reportagem completa do TechCrunch no link da fonte, para ver a declaração da empresa e o contexto do New York Times.
- Se você faz pesquisa de segurança, separe o que é pesquisa de quebra de algoritmo, que está bloqueada, do que é estudo de criptografia sem esse objetivo, que segue liberado.
- Acompanhe as próximas atualizações da Anthropic sobre a trava, já que a empresa disse que vai reduzir os bloqueios indevidos.

## Além do vídeo

- A reportagem do TechCrunch é de 8 de dezembro de 2026, e a Anthropic fez o anúncio em uma terça-feira.
- A Anthropic publicou a descrição da trava em uma atualização do próprio site.
- A empresa definiu a trava como cobrindo pesquisa que busca novas formas de quebrar criptografia, sem citar outros usos da tecnologia como alvo.
- Um grupo de empresas de tecnologia pediu ao setor que seguisse a orientação da NSA, em comunicado próprio publicado um dia depois do alerta do governo.
