# Você não precisa ser a Meta para rodar os prompts dela

_2026-12-17 · noticia_

A Meta abriu no seu blog de engenharia como usa um pipeline de IA em cinco etapas para caçar falha de privacidade no próprio código — e publicou os prompts das três primeiras para você montar a sua versão. Esta apostila percorre o pipeline etapa por etapa: o que cada uma recebe, o que entrega, por que existe e onde ela quebra. Você vai entender por que a parte difícil não é ler o código, e sim transformar a promessa escrita em requisito testável, e vai poder copiar os três prompts, trocar os campos entre < > pelos dados do seu produto e rodar a primeira checagem ainda hoje. Sai da leitura com um mapa de controles, uma biblioteca inicial de modos de falha e a lista do que você ainda não consegue provar quando alguém pergunta como trata um pedido de exclusão.

## O que a Meta abriu

![Da biblioteca interna de exigências até a checagem contra a base de código real.](figuras/01-o-que-a-meta-abriu.png)

_Da biblioteca interna de exigências até a checagem contra a base de código real._

A Meta publicou no Engineering at Meta, o blog de engenharia da empresa, como está usando um pipeline de IA para procurar vulnerabilidades de privacidade no próprio código. O texto descreve uma esteira de etapas encadeadas que entra com a biblioteca interna de exigências de privacidade, torna cada uma específica o bastante para ser testada e roda essa checagem contra a base de código real. Não é vazamento nem anúncio de produto: é a empresa contando a abordagem dela e liberando prompts de amostra para que outra pessoa construa a própria versão.

São cinco etapas encadeadas, e os três prompts publicados cobrem as três primeiras. As duas primeiras definem como o código deveria funcionar; as três últimas examinam como ele funciona de verdade e testam onde pode falhar em entregar o prometido. A Meta afirma que essa parte final é território conhecido — o mesmo trabalho de busca, checagem e triagem que a análise de código assistida por IA já faz bem na área de segurança.

A empresa apresenta o trabalho como experimental e como um acréscimo às camadas de proteção que já usa: expertise humana, sistemas automáticos de detecção e processos de revisão estabelecidos ao longo do ciclo de desenvolvimento. E diz com todas as letras que nenhuma abordagem isolada pega toda falha potencial de privacidade — motivo pelo qual continua investigando novas formas de complementar as proteções existentes. O objetivo declarado é identificar risco de privacidade mais cedo no ciclo de desenvolvimento do produto.

Fonte: <https://engineering.fb.com>

## Como usar esta lista

A lista abaixo percorre o pipeline da Meta na ordem em que ele roda. Cada etapa tem a mesma estrutura: o que ela produz, por que existe, o que você precisa ter em mãos antes de chamar a próxima e, quando existe, o prompt original em inglês pronto para copiar. As duas etapas finais tratam de checagem e de decisão, trabalho que depende do processo interno de cada empresa.

Serve para quem mantém código que trata dado pessoal e não tem um time de privacidade dedicado: engenharia de produto, lead técnico, quem responde por conformidade em empresa pequena ou média. Não é um manual de instalação: a publicação descreve uma abordagem e libera modelos de prompt, e o peso do trabalho está na parte de requisito, não na de ferramenta.

O fio que amarra todos os itens é um só: teste automatizado de privacidade só vale depois que a promessa escrita vira regra verificável. É por isso que a lista começa fora do código.

Fonte: <https://engineering.fb.com>

## Por onde começar

1. Reúna as exigências de privacidade que já valem para o seu produto, do tipo apagar os dados de quem pedir, respeitar a escolha de não participar e manter uma política de privacidade publicada. Resultado esperado: uma lista escrita de promessas, cada uma formulada como propriedade que precisa continuar verdadeira.
2. Se essa lista ainda não existe nesse formato, monte um conjunto específico da sua empresa e dos seus produtos, com detalhe suficiente para projetar controles sobre ele. Resultado esperado: exigências com dono e com escrito claro, em vez de intenção genérica.
3. Abra o prompt da etapa 1 e troque cada campo entre < > pelos dados reais: o nome do produto, a base de código e os tipos de dado tratados. Resultado esperado: um prompt sem nenhum campo em branco.
4. Rode a etapa 1 aceitando resultado imperfeito. Resultado esperado: requisitos testáveis e uma lista de perguntas abertas e termos ambíguos que precisam de especialista antes de qualquer análise de código.
5. Passe para a etapa 2 e peça o mapa de controles de cada requisito, tratando cada item como hipótese e revisando um por vez. Resultado esperado: os controles que aparecem provados no repositório e os que a exigência pede mas não foram encontrados.
6. Registre por escrito as decisões de cada rodada e repita o processo com regularidade. Resultado esperado: um histórico de exigência, controle e achado que sobrevive à mudança de código e de produto.

Fonte: <https://engineering.fb.com>

## Privacidade não é só segurança

Uma falha de privacidade acontece quando a implementação do produto fica abaixo do que ele prometeu. A Meta dá dois exemplos concretos: outras pessoas conseguirem baixar fotos privadas de alguém sem permissão, ou o número de telefone usado na verificação em duas etapas vazar para outro sistema.

A distinção que muda o olhar sobre o tema é esta: toda falha de controle de acesso que expõe foto privada é também uma falha de segurança, mas muita falha de privacidade não vira ataque de ninguém. O exemplo citado é um job de exclusão — a rotina que apaga os dados quando alguém pede — que pula uma base de dados em silêncio. Um invasor não ganha nada com aquilo, e ainda assim o combinado foi quebrado: a pessoa pediu para sair e continua lá.

A consequência prática é direta: teste de segurança sozinho não cobre esse terreno. Ele procura o caminho que um atacante exploraria, e a falha de privacidade pode não ter atacante nenhum e existir mesmo assim. Por isso a checagem precisa partir da exigência escrita, e não do vetor de ataque.

Fonte: <https://engineering.fb.com>

## O difícil é a regra, não o código

Encontrar uma falha de privacidade pede duas coisas ao mesmo tempo: saber como o código se comporta e saber como ele deveria se comportar. No primeiro ponto a Meta é explícita sobre a força dos modelos de linguagem — é uma tarefa em que eles são muito bons, e é justamente aí que a IA entra. No segundo está o problema.

A exigência quase nunca está no repositório. Muito do que uma exigência depende mora em documento interno de política, na política de privacidade ou na cabeça das pessoas. Além disso, ela nasce de uma expectativa ampla de privacidade que, por padrão, não é específica o suficiente para virar teste em código: precisa ser traduzida para termos de engenharia antes de qualquer checagem.

O terceiro obstáculo é volume. Testar contra exigência exige atravessar o tamanho e a variedade de uma base de código grande, onde o mesmo dado pode viver em sistemas que ninguém lembra de listar. A tradução da promessa em regra verificável é exatamente a etapa 1 — e é o trabalho que a Meta aponta como o mais difícil de todo o pipeline.

Fonte: <https://engineering.fb.com>

## Etapa 1 — Deixar as exigências testáveis

A primeira etapa produz um conjunto de exigências de privacidade específico o bastante para ser testado, antes de qualquer teste de código. Uma exigência de privacidade é uma propriedade que precisa continuar verdadeira; os exemplos citados na publicação são ter uma política de privacidade, apagar os dados de quem pedir e honrar as escolhas de não participação. Quem já tem exigências nesse formato pode seguir direto; quem não tem precisa primeiro montar um conjunto específico da própria empresa e dos próprios produtos, com detalhe suficiente para projetar controles.

No caso da exclusão, a etapa exige escrever quatro pontos: o que conta como dado da pessoa e em quais sistemas ele fica; o que significa apagar, ou seja, se desvincular basta ou se anonimizar serve; como tratar backups e cópias derivadas; com que rapidez e com que confiabilidade a exclusão tem de acontecer. Juntos, esses quatro pontos é que fazem uma exigência virar requisito.

O prompt publicado faz três operações sobre o que você já tem: junta itens repetidos, liga cada requisito à exigência que ele sustenta e destaca perguntas abertas e termos ambíguos que precisam de esclarecimento de especialista antes de servirem para avaliar a implementação. A Meta afirma que chegar a requisitos específicos e testáveis é boa parte do trabalho e pede pensamento cuidadoso e nuances entre legal, compliance e engenharia — e que esse esforço inicial é o que torna a ferramenta de teste significativamente mais eficaz.

O resultado esperado de uma rodada bem-feita não é relatório pronto. É sair com a lista do que ainda não dá para testar.

- Entrada: as exigências de privacidade aplicáveis ao produto, a base de código e os tipos de dado que ele trata.
- Saída: requisitos testáveis e específicos do produto, cada um vinculado à exigência que sustenta, mais perguntas abertas e termos ambíguos marcados.
- Como começar: substitua <product>, <source code> e <types of data> pelos dados reais e rode, aceitando que o primeiro resultado vem incompleto.

```
Review the privacy requirements that apply to <product>, built from <source code>, handling <types of data>. Consolidate overlapping items and propose testable, product-specific requirements that can be checked across the codebase. For each one, identify the requirement it supports. Highlight open questions and ambiguous terms that need expert clarification before it can be used to assess the implementation.
```

Fonte: <https://engineering.fb.com>

## Etapa 2 — Mapear o que garante cada exigência

A segunda etapa responde quem garante cada exigência dentro do código. A Meta chama de controles os mecanismos desenhados para implementar uma exigência, e afirma que cada exigência tem um ou mais controles por trás dela.

Na exclusão, os controles citados são o framework de exclusão conectado nos lugares certos do código ou nos sistemas de armazenamento adequados, e o inventário de dados pessoais: a lista do dado pessoal que existe e de onde ele mora, para que ele possa ser apagado em todos os lugares onde existe. Sem esse inventário, a exclusão não chega em tudo.

A etapa coleta dois tipos de controle: os que aparecem provados na base de código e os que parecem necessários para cumprir a exigência mas não são encontrados — por exemplo, um ponto que deveria acionar o framework de exclusão e não aparece. Bem-feita, a etapa entrega um mapa dos controles que sustentam cada exigência junto com os potenciais problemas que valem investigação.

O prompt manda tratar cada item como hipótese, porque o sistema pode cumprir a exigência usando mecanismos diferentes dos previstos, e revisar um de cada vez.

- Entrada: os requisitos testáveis da etapa 1, documentos de produto e de design, o repositório e uma descrição do produto.
- Saída: mapa de controles por requisito e a relação de controles esperados que não aparecem no código.
- Como começar: preencha <PRDs and design docs>, <source code repository> e <product description> com os endereços reais antes de rodar.

```
For each requirement, identify the technical mechanisms a mature implementation would be expected to use to keep it true. Include upstream controls, enforcement points, downstream propagation, failure handling, monitoring, and cross-system dependencies. Treat these as hypotheses: the system may meet the requirement using different mechanisms. Review them one at a time, using <PRDs and design docs>, <source code repository>, and <product description>.
```

Fonte: <https://engineering.fb.com>

## Etapa 3 — Biblioteca de modos de falha

Com os controles no papel, a terceira etapa levanta como cada um pode quebrar. A Meta chama isso de biblioteca de modos de falha: o repertório de jeitos conhecidos de errar, montado a partir de problemas passados, vulnerabilidades de segurança com implicação de privacidade e de uma boa dose de raciocínio a partir dos princípios.

Esses modos de falha são hipóteses geradas para teste, não falhas constatadas, e convivem com as proteções e sistemas de detecção que já operam em produção. Para exclusão, a publicação lista quatro hipóteses: o job falha aberto e em silêncio; apaga o texto mas deixa a imagem; um produto novo guarda dado pessoal e nunca foi conectado ao framework de exclusão; uma exclusão falha num sistema de destino e a falha é descartada sem ninguém ver.

A divisão de trabalho fica clara nesse ponto: a exigência fornece a propriedade que precisa continuar verdadeira, e a biblioteca fornece as hipóteses de como a falha de um controle específico pode colocá-la em risco. Cada modo de falha depois tem de ser testado e verificado.

O primeiro prompt da etapa serve para gerar e ranquear esse repertório, usando o histórico do seu rastreador de problemas e os padrões de falha já documentados publicamente.

- Entrada: problemas de segurança e privacidade já registrados no issue tracker, padrões públicos de falha de privacidade e CVEs com impacto de privacidade.
- Saída: lista de modos de falha ranqueada por probabilidade e impacto, revisada item por item.
- Como começar: aponte <past security and privacy issues in the issue tracker> para o histórico real do seu projeto; é ele que dá carne à biblioteca.

```
Review <past security and privacy issues in the issue tracker> and reason from first principles about ways these controls could fail, drawing also on publicly documented privacy failure patterns and CVEs with privacy impact. Rank by likelihood and impact, and review each item together.
```

Fonte: <https://engineering.fb.com>

## Etapa 3 — Buscar as assinaturas no código e registrar achados

![Todo achado vem com quatro peças: caminho de código, commit, como deveria e exigência.](figuras/09-etapa-3-buscar-as-assinaturas-no-codigo-.png)

_Todo achado vem com quatro peças: caminho de código, commit, como deveria e exigência._

O segundo prompt da etapa usa a biblioteca como lupa. Ele manda ler os PRDs, a documentação do produto e os problemas antigos do tracker, e procurar na base de código instâncias daqueles modos de falha — cada instância encontrada representa um requisito que não está sendo atendido.

Cada instância é registrada como achado, e o prompt exige que todo achado venha com quatro peças: o caminho de código onde ele se materializa, o commit que o introduziu, como o sistema deveria funcionar e a exigência que ficou descoberta. É essa amarração que transforma saída de modelo em algo que um revisor humano consegue checar linha por linha.

É nesse ponto que a Meta pluga ferramentas determinísticas, para ampliar o espaço de busca de falhas potenciais. A saída da etapa é um conjunto de achados candidatos, ainda sem veredito: eles entram na fila de checagem, não na fila de correção.

A checagem é o que separa uma ferramenta séria de um gerador de falso positivo. Um pipeline que termina aqui entrega ruído para o time.

- Entrada: a biblioteca de modos de falha, PRDs, documentação do produto, histórico do tracker e a base de código.
- Saída: achados candidatos, cada um com caminho de código, commit, comportamento esperado e exigência descoberta.
- Como começar: preencha <codebase> com o escopo real que você consegue revisar nesta rodada; varrer tudo de uma vez costuma diluir a checagem.

```
Using the failure-mode library, read <PRDs>, <product documentation>, and <past issues in the tracker>, and search <codebase> for instances of these failure modes, which represent a requirement not being met. Record each instance as a finding. For each finding, show the code path where it materialized, the commit that introduced it, the way it is expected to work, and the requirement it falls short of.
```

Fonte: <https://engineering.fb.com>

## Etapa 4 — Um agente contra o outro

Antes de qualquer achado chegar a uma pessoa, ele passa por crivo. A Meta usa um agente cético independente, que recebe exatamente a mesma informação que o agente de busca tinha e tem o trabalho de desfazer cada achado. É a etapa que filtra falso positivo.

As táticas são concretas: procurar outro controle, mais acima ou mais abaixo no sistema, que torne o achado irrelevante; confirmar se o caminho de código é alcançável e está mesmo ligado; disparar com um usuário de teste e conferir o comportamento no log; e, se o sistema funciona daquele jeito de propósito, reler problemas antigos, discussões internas de escalada, PRDs e documentos de design.

A franqueza que precisa ficar registrada: boa parte desse repertório é específica de uma empresa e de uma base de código. É aí que aparece o limite do prompt copiado — ele não traz o contexto de dentro de casa, não sabe o que já foi discutido nem o que foi decidido de propósito.

- Procure controle alternativo acima e abaixo na pilha que já resolva aquilo.
- Confirme que o caminho de código é alcançável e está habilitado.
- Dispare com um usuário de teste e verifique o comportamento nos logs.
- Leia histórico: problemas antigos, discussões de escalada, PRDs e documentos de design, para saber se o comportamento é intencional.

Fonte: <https://engineering.fb.com>

## Etapa 5 — Separar o que merece gente olhando

Depois do crivo vem a passada de severidade. A Meta diz com todas as letras que achar problema potencial é fácil, e que o valor está em aparar a lista até sobrar um conjunto pequeno, de alta confiança e alto sinal, antes de chamar alguém. Um achado válido não tem o mesmo peso de outro, e alguns pedem atenção humana antes.

A ordem da fila é decisão de produto, não de ferramenta. O revisor humano usa contexto de produto e evidência técnica para dizer se cada achado representa um problema confirmado — a IA entrega a fila organizada, não a decisão tomada.

É nessa última peça que o pipeline fecha o ciclo: ela devolve para gente o que só gente pode julgar, e é o que sustenta a promessa de encontrar risco mais cedo no ciclo de desenvolvimento.

- Critério declarado: severidade, porque achado válido não tem todos o mesmo peso.
- Saída: conjunto de alto sinal de achados candidatos para revisão humana.
- Papel humano: confirmar ou descartar usando contexto de produto somado à evidência técnica.

Fonte: <https://engineering.fb.com>

## Os números

![76% de achados confirmados pela Meta, na base dela, após meses de teste e iteração.](figuras/12-os-numeros.png)

_76% de achados confirmados pela Meta, na base dela, após meses de teste e iteração._

Números ajudam a dimensionar o trabalho, mas cada um vale dentro do recorte em que foi produzido. Abaixo, o que cada um significa e o que não se pode concluir dele.

- 76% de achados verdadeiros: a taxa de achados que se confirmaram, alcançada pela Meta ao longo de meses de teste e iteração, na base de código dela. Não é a taxa que outra empresa vai ter no próprio produto, e o número não diz quantas falhas o pipeline deixa de fora.
- Cinco etapas encadeadas: as duas primeiras definem como o código deveria funcionar e as três últimas testam como ele funciona de verdade. A assimetria é o retrato do esforço: a parte conceitual vem antes da parte técnica.
- Três prompts de amostra publicados, um para cada uma das três primeiras etapas; a checagem e a priorização por severidade ficam por conta do processo interno de quem usar a abordagem.
- Quatro pontos para transformar a exclusão em requisito testável: definição de dado da pessoa e onde fica, definição de apagar, tratamento de backups e cópias derivadas, rapidez e confiabilidade. São o que separa uma promessa de um teste.
- Dois tipos de controle coletados na etapa 2: os provados no repositório e os que a exigência pede mas não aparecem. O segundo grupo costuma ser onde mora o problema.
- Quatro modos de falha hipotéticos listados para a exclusão. São exemplos de hipótese, não catálogo completo: a biblioteca de cada empresa cresce com o histórico dela.
- Bilhões de pessoas: a escala de usuários que a Meta cita como razão para testar mais cedo. É contexto da decisão, não métrica do pipeline.

Fonte: <https://engineering.fb.com>

## A parte cara é o começo

A Meta conta que transformar exigência de privacidade em algo testável foi o trecho mais difícil de todo o pipeline. Requisito precisa de detalhe específico do produto antes de conseguir guiar análise de código, e termo ambíguo ou pergunta aberta pedem esclarecimento de especialista primeiro. É esforço de gente, reunindo legal, compliance e engenharia na mesma mesa, e não esforço de modelo.

Outra franqueza da publicação: a etapa de modos de falha é onde a própria Meta vê a maior oportunidade de melhoria. Uma biblioteca mais rica e melhor organizada puxa para cima a qualidade de tudo o que vem depois dela, porque cada etapa seguinte usa esse repertório como lente. Cobrir mais exigências e mais produtos e encurtar o tempo de cada rodada são as prioridades de curto prazo declaradas.

O pipeline foi desenhado para rodar de novo, com regularidade, porque exigência e código mudam e novos problemas vão sendo abertos. Uma rodada isolada documenta o estado de um dia; a proteção vem do ciclo repetido.

E nem todo achado é bug. Parte dos achados não era falha de código, e sim ambiguidade na própria exigência — e a empresa afirma que esses tiveram utilidade igual, porque obrigaram o time a escrever o que até então estava na cabeça das pessoas.

Fonte: <https://engineering.fb.com>

## Como rodar isso sem ser a Meta

Imagine que você mantém o backend de um app que guarda currículo e foto de usuário, e o aviso de privacidade promete apagar tudo quando a pessoa pedir. Não há time de privacidade: existe você, o produto e o repositório.

Comece pela etapa 1. Troque <product> pelo nome do serviço, <source code> pela base que trata aquele dado e <types of data> por currículo, foto e telefone de contato. O ganho da primeira rodada não é um relatório: é descobrir que apagar nunca foi definido. Desvincular o currículo da conta basta, ou o arquivo precisa sumir do armazenamento de objetos? E os backups e as cópias derivadas entram na promessa?

A etapa 2 tende a mostrar o buraco mais comum: o ponto do código onde um produto novo começou a guardar dado pessoal e nunca foi ligado à rotina de exclusão. Não é uma falha de segurança, ninguém invade nada, e por isso mesmo nenhum teste de segurança estava procurando por aquilo. O inventário de dados pessoais é o que faz a exclusão chegar em todos os lugares onde o dado mora.

Na etapa 3, a suspeita vira achado com caminho de código e commit. A etapa 4 é onde o seu contexto interno entra: sem histórico de problemas registrados e sem discussão de escalada arquivada, a checagem fica mais fraca, e é aí que disparar com um usuário de teste e ler o log vale mais que qualquer prompt bem escrito.

A etapa 5 devolve para gente a fila ordenada por severidade, e a decisão continua sua. Rode mais de uma vez: o histórico de decisões que sair daí é ativo do produto, não da ferramenta, e é a resposta pronta para a pergunta que ninguém gosta de ouvir — se um cliente pedir exclusão hoje, você prova que apagou tudo?

Fonte: <https://engineering.fb.com>

## Cuidados antes de copiar o pipeline

Vale levar uma expectativa calibrada: a publicação descreve uma abordagem em teste dentro de uma empresa com escala e histórico de incidentes que poucas têm. O que ela libera são prompts de amostra para você construir a sua versão, e o resultado acompanha a qualidade do conteúdo que você alimentou nela.

- O trabalho é apresentado pela Meta como experimental e como um acréscimo às ferramentas que já usa. Não há produto para instalar: há um desenho de pipeline e modelos de prompt.
- A taxa de 76% é da Meta, na base de código dela, depois de meses de teste e iteração. Usar esse número como promessa em contrato, auditoria ou decisão de compra é transferir resultado de um contexto para outro.
- Nenhuma abordagem isolada pega toda falha de privacidade, afirma a própria Meta. O pipeline entra como camada ao lado de expertise humana, sistemas automáticos de detecção e processos de revisão já firmados.
- Prompt copiado não traz contexto interno: a checagem depende de problemas antigos, discussões de escalada, PRDs e documentos de design. Antes de rodar, organize onde isso está registrado.
- Termo ambíguo não se resolve com modelo: pede especialista antes de virar teste. Reserve tempo de legal e compliance, ou a etapa 1 devolve pergunta que ninguém vai responder.
- A biblioteca de modos de falha é o elo mais fraco declarado pelo próprio time. Biblioteca rasa gera hipótese rasa, e as etapas seguintes amplificam o erro.
- Modo de falha é hipótese e achado é candidato. O veredito de problema confirmado é humano, com contexto de produto e evidência técnica.
- Antes de confiar no resultado, confira se as exigências usadas são específicas do seu produto e se o inventário de dados pessoais cobre todos os sistemas que guardam dado de pessoa.
- Privacidade não se confunde com segurança: passar em teste de intrusão não prova que uma promessa de exclusão foi cumprida, porque muita falha de privacidade não dá nada a um atacante.
- Requisição e código mudam. Um pipeline rodado uma vez e arquivado perde valor parado; combine a periodicidade da rodada com a cadência de release.

Fonte: <https://engineering.fb.com>

## Glossário

- Pipeline: esteira de etapas encadeadas em que a saída de uma entra como trabalho da próxima; aqui, da exigência escrita até o achado priorizado.
- Exigência de privacidade (privacy requirement): propriedade que precisa continuar verdadeira no produto, como apagar os dados de quem pede.
- Requisito testável: exigência traduzida para termos de engenharia, com condição de sucesso que dá para verificar no código.
- Controle: mecanismo técnico montado para manter a exigência de pé, como o framework de exclusão ou o inventário de dados pessoais.
- Framework de exclusão: a estrutura que faz o pedido de apagar se propagar pelos sistemas onde o dado existe.
- Inventário de dados pessoais: a lista do dado pessoal que existe e de onde ele mora.
- Job de exclusão: a rotina que roda para apagar os dados de uma pessoa quando ela pede.
- Falhar aberto (fail open): quando a checagem ou a rotina falha e o sistema segue em frente como se tivesse dado certo, sem gerar alerta.
- Modo de falha (failure mode): um jeito conhecido de um controle quebrar; no pipeline, é hipótese a testar, não falha constatada.
- Biblioteca de modos de falha: o repertório organizado desses jeitos de errar, montado de problemas passados, vulnerabilidades de segurança com efeito de privacidade e raciocínio a partir dos princípios.
- Ferramenta determinística: checagem de regra fixa, independente de modelo, usada para ampliar o espaço de busca de falhas.
- Achado (finding): instância registrada de um modo de falha no código, com caminho, commit, comportamento esperado e exigência descoberta.
- Commit: o registro de quando um trecho entrou no código; serve para rastrear a origem do achado.
- PRD (product requirement document): o documento de requisito do produto, onde a intenção original está escrita.
- Escalada interna: discussão registrada em que o time levou uma decisão para ser julgada em outra alçada; consultar isso mostra se um comportamento é proposital.
- Agente cético (skeptic agent): o segundo agente, que recebe a mesma informação do agente de busca e trabalha para desfazer cada achado.
- True-positive rate (taxa de achado verdadeiro): a fatia dos achados que se confirmam quando alguém verifica.
- Alto sinal (high-signal set): o conjunto pequeno e confiável de achados que sobra depois do filtro e vai para revisão humana.
- CVE: identificador público de vulnerabilidade de segurança já documentada; entram aqui as que têm impacto de privacidade.

Fonte: <https://engineering.fb.com>

## Para onde ir depois

- Leia a publicação no blog de engenharia da Meta, em engineering.fb.com, para ver as cinco etapas e os prompts no contexto original.
- Rode a etapa 1 no produto mais sensível que você mantém hoje e guarde a lista de perguntas abertas e termos ambíguos que voltar.
- Leve essa lista a quem escreve e a quem revisa a sua política de privacidade e feche a definição de apagar: desvincular basta ou anonimizar serve.
- Monte o inventário de dados pessoais: quais sistemas guardam dado de pessoa e onde cada um mora. Sem ele, nenhuma exclusão chega a todos os lugares.
- Comece a sua biblioteca de modos de falha com os problemas já registrados no seu rastreador e com as vulnerabilidades públicas que teriam efeito de privacidade no seu caso.
- Combine antes de rodar quem faz a revisão humana e por qual critério de severidade, para a fila não nascer sem dono.
- Agende rodadas recorrentes e arquive as decisões de cada uma: o histórico é o ativo que responde a pergunta de um cliente ou de um auditor.

Fonte: <https://engineering.fb.com>

## Além do vídeo

- A seção de agradecimentos da publicação, que lista nominalmente quem contribuiu para o trabalho, quem revisou o texto e quem o supervisionou.
- Os anúncios de vaga de Software Engineer, Infrastructure em Sunnyvale, Bellevue, Redmond, Menlo Park e Seattle exibidos no rodapé da página.
- O aviso de cookies da Meta Platforms Ireland Limited, com a opção de aceitar ou recusar cookies opcionais.
- Os botões de compartilhamento em redes sociais e o bloco de posts relacionados da categoria Security & Privacy.
- A fileira de links institucionais do rodapé do blog: AI at Meta, Meta Quest Blog, Meta for Developers, Meta Bug Bounty, Open Source e feed RSS.
- A formulação de que a intenção do projeto é ajudar os times da própria Meta a identificar vulnerabilidades de privacidade com mais facilidade, alongside a afirmação de eficiência crescente ao longo dos meses de teste.
