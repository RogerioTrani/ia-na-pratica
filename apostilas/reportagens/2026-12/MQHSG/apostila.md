# O modelo do Bedrock em Legacy ganha dia para sair

_2026-12-30 · reportagem_

O Amazon Bedrock publica o ciclo de vida de cada foundation model em três estados, e o relógio da aposentadoria começa no lançamento do modelo, não no dia do aviso. Esta apostila explica como ler esse estado no console, na ficha pública e pela API, região por região, e como montar o inventário de modelos que a sua aplicação chama. Depois de ler, você sabe rodar a consulta que devolve status, Legacy e EOL em cada região, externalizar o ID do modelo em configuração, manter um golden set de testes que responde sobre um candidato em dias e registrar um reserva com disponibilidade regional, residência de dados e data de saída posterior à do modelo principal. Sabe também onde a janela de aviso encolhe para 45 dias, o que fecha no dia em que o modelo vira Legacy e como o custo muda de lado quando a retaguarda é self-hosted.

## O contexto: um modelo com dia marcado

O Amazon Bedrock reúne foundation models de várias empresas atrás de um mesmo caminho de chamada: sua aplicação escolhe um identificador de modelo e chama. O que passa despercebido é que cada um desses modelos tem um ciclo de vida publicado em três estados, e uma data de saída. Uma peça do seu sistema pode ganhar dia marcado para deixar a plataforma, e essa peça pode ser exatamente o modelo atrás do chat do seu site.

O post da AWS sobre gestão de end-of-life descreve o cenário de um time rodando um workload conversacional voltado ao cliente em mais de 20 regiões da AWS, servindo milhões de usuários e preso ao mesmo foundation model havia mais de dois anos. A aplicação funciona, o modelo se comporta de forma previsível e ninguém mexe no ID do modelo há muito tempo. Aí chega um aviso de deprecation pelo AWS Health: a versão virou Legacy e vai chegar ao End-of-Life mais cedo do que o time esperava. A migração não planejada sobrecarrega a engenharia, que passa a remar região por região para reapontar o código, e alguém pede análise de causa raiz pelo pouco aviso, embora o modelo estivesse disponível havia mais de dois anos e o relógio tivesse corrido esse tempo inteiro.

A AWS relata ter visto versões desse padrão com workloads empresariais reais recentemente, e o padrão é sempre o mesmo: o foundation model tratado como dependência fixa, e não como componente versionado, com ciclo de vida. O incômodo é que nada disso deveria ser surpresa.

A régua que a AWS usa para enquadrar o problema é de infraestrutura, não de IA. A mecânica do ciclo de vida dos modelos no Bedrock não é materialmente diferente do calendário de versões do Kubernetes no Amazon EKS nem dos calendários de lançamento do Amazon RDS for PostgreSQL, coisas que o time de plataforma já planeja em cadência regular. Falta aos modelos a disciplina operacional que já existe para clusters e bancos.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## Os três estados: Active, Legacy e End-of-Life

Todo modelo no Amazon Bedrock está em um de três estados: Active, Legacy ou End-of-Life (EOL). Os três aparecem no console, nos model cards e no campo modelLifecycle das respostas das APIs GetFoundationModel e ListFoundationModels. Isso importa porque o estado não é uma opinião sobre o modelo: é um dado que a sua aplicação pode ler.

No Active, o provedor mantém ativamente aquela versão. É onde as dependências de produção devem ficar. Enquanto o modelo está Active, você faz inferência pelas APIs de chamada, customiza quando o modelo suporta customização e pede aumento de quota pelo AWS Service Quotas. Na prática, é o único estado em que o modelo se comporta como peça estável do seu sistema. Antes de usar um modelo, a documentação manda abrir o model card e ler a política de EOL dele, incluindo quanto aviso você vai receber antes da descontinuação.

No Legacy, o modelo está agendado para aposentadoria e passa a ter uma data de EOL publicada, que entra no model card no início desse período. Você continua podendo chamá-lo, mas as restrições começam imediatamente, e é aí que mora o erro mais caro: interpretar "ainda responde" como "ainda posso depender".

No End-of-Life, a remoção: Passada a data, a AWS retira o modelo e as requisições daquele lugar falham. A consulta de metadados falha junto, então um caminho de código apontando para aquele identificador quebra do mesmo jeito que uma chamada de inferência quebraria. O mesmo modelo, em estados diferentes, dependendo de onde você chama.

Fonte: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html>

## Do Legacy ao extended access: o espaço que fecha

No dia do anúncio o relógio começa a contar e o espaço operacional diminui. Durante o período Legacy, novos clientes não podem adotar o modelo: ele continua servindo quem já usa, mas fica fechado para quem chega depois. Não dá para criar um novo Provisioned Throughput, a capacidade reservada paga para garantir vazão, e a customização do modelo com dados próprios (fine-tuning) fica restrita. E há a trava que mais pega time de sobreaviso: workloads existentes podem perder acesso depois de 15 dias sem chamar o modelo.

Os 15 dias de inatividade são o problema real para um modelo de reserva ou de disaster recovery chamado só ocasionalmente. Justamente a alternativa que você mantém parada para usar em emergência é a que pode ficar inacessível no momento em que mais importa. A leitura da AWS para essa fase é direta: "it still works" não é o mesmo que "it is safe to depend on". Em Legacy, a pista é fixa, encolhe, e a lista do que não dá mais para fazer só cresce.

Nessa fase, pedido de aumento de quota geralmente não é aprovado. Ou seja: não dá para assumir escala na saída. Migrar tarde custa mais e entrega menos, e o preço do extended access é um argumento financeiro para abrir a migração no primeiro dia do Legacy, e não no trigésimo.

Fonte: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html>

## Dois calendários de aviso: 6 meses, 45 dias e a regra antiga

A contagem começa no lançamento do modelo, e existe um corte de política em 7 de setembro de 2026. Para modelos lançados no Bedrock nessa data ou depois dela, o model card mostra duas coisas: uma data "EOL no sooner than", o dia mais cedo em que o modelo pode sair, porque antes dele o Bedrock não remove o modelo, e o período de aviso Legacy, que é a janela entre o anúncio e o fim. Há dois períodos de Legacy: 6 meses e 45 dias. A maioria dos modelos recebe 6 meses, mas alguns recebem 45 dias.

Essa janela é um piso, e é mais curta do que a maioria dos times assume. Uma janela de 45 dias não é tempo suficiente para avaliar um substituto, reengenharia de prompts, rodar teste de regressão, garantir quota e fazer rollout em várias regiões num workload grande. Se o seu playbook de migração parte da premissa de que sempre haverá seis meses, existe ali um risco operacional latente: premissa falsa, sem alarme, com prazo curto.

Quem chegou antes segue a regra antiga. Para modelos lançados antes de 7 de setembro de 2026, o modelo fica no Amazon Bedrock por no mínimo 12 meses antes da data de EOL e passa por no mínimo 6 meses no estado Legacy. É uma diferença de escala, não de natureza: nos dois calendários o aviso tem tamanho definido por política e publicado por modelo, e nos dois o plano precisa existir antes do anúncio.

O que não dá para concluir desses números é o prazo do seu projeto. 6 meses e 45 dias dizem quando o modelo sai, não quanto tempo o seu ciclo de avaliação, teste e rollout leva. Essa segunda medida é sua, e só aparece se você montar a bateria de testes antes de precisar dela.

Fonte: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html>

## Região por região: a matriz de datas e o caso do Claude 3 Haiku

O estado do modelo é região por região. O mesmo modelo pode ter datas de Legacy e de EOL diferentes em lugares diferentes, e pode estar Active numa região e agendado para EOL em outra. Para um workload multi-região, a pergunta "quando este modelo se aposenta" deixa de ser uma data e vira uma matriz de datas. É por isso que uma migração que parecia pronta em us-east-1 pode virar incêndio em eu-west-2 ou ap-southeast-1.

O endereço pelo qual a chamada entra também muda de um lugar para outro. O endpoint pode diferir por região conforme necessidades de soberania, disponibilidade do modelo-alvo e opções de cross-Region inference. Trocar de região não é só trocar uma string de configuração: é trocar de calendário e, às vezes, de topologia de acesso.

Há ainda uma divergência de fonte que confunde planejamento: as datas de ciclo de vida do Amazon Bedrock são específicas do Bedrock e podem ser diferentes das datas publicadas pelos provedores de modelos, como Anthropic e Cohere. Para uso no Bedrock, valem as datas da ficha do modelo no Bedrock.

Use an active model version instead." (https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-3-haiku.html). Depois disso, chamar o GetFoundationModel daquele modelo devolve exatamente esse erro, e até a consulta de metadados falha, o que quebra o código que aponta para aquele identificador.

A lição do caso não é sobre o Claude 3 Haiku. É que data de aposentadoria se consulta por região na ficha e na API do Bedrock, e não se depreende de anúncio, de notícia ou da página do provedor. Quem anota uma data única para um workload que roda em três regiões já escreveu um plano errado.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## A consulta que devolve o estado, não o anúncio

O jeito confiável de acompanhar o ciclo de vida é puxar o estado por programa, em vez de ler anúncio na mão. O bloco abaixo é o exemplo do post da AWS: percorre três regiões, us-east-1, eu-central-1 e ap-southeast-2, consultando o Claude Sonnet 5.5 e pedindo apenas os campos de ciclo de vida, em JSON.

No exemplo, para um modelo corrente como o Claude Sonnet 5.5, a resposta devolve status ACTIVE com os campos de data vazios nas três regiões: é o estado de quem ainda pode depender do modelo com segurança. Quando o modelo passa a Legacy, o campo status vira LEGACY e os campos legacyTime e endOfLifeTime são preenchidos, região por região. A data contra a qual você planeja vem direto da API, sem depender de alguém ter lido o e-mail.

O post manda rodar isso em agenda, guardar o resultado junto dos outros inventários de dependência e disparar alerta quando qualquer modelo usado pelos seus workloads virar LEGACY ou ganhar uma data de EOL. É essa consulta que transforma "a gente fica de olho" em "a gente é avisado".

Copie o bloco inteiro: As duas primeiras linhas definem o modelo e o filtro de campos, o laço percorre as regiões e cada iteração imprime o cabeçalho da região antes da resposta.

- Copie o bloco para um script e rode com credenciais AWS válidas; resultado esperado: três blocos JSON, um por região, cada um com status, legacy e eol.
- Para um modelo ainda Active, cada bloco devolve status ACTIVE com legacy e eol nulos; resultado esperado: nenhuma data para planejar naquela região.
- Quando o modelo virar Legacy, o mesmo script devolve status LEGACY com legacyTime e endOfLifeTime preenchidos; resultado esperado: datas por região, sem precisar abrir o console.

```
MODEL="anthropic.claude-sonnet-5-5"
QUERY='modelDetails.modelLifecycle.{status:status,legacy:legacyTime,eol:endOfLifeTime}'
for region in us-east-1 eu-central-1 ap-southeast-2; do echo "== $region =="
aws bedrock get-foundation-model --region "$region" --model-identifier "$MODEL" \
--query "$QUERY" --output json
done
```

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## O ID do modelo vive fora do código

Se um identificador de modelo está compilado no código de uma dezena de serviços, cada aposentadoria vira um exercício coordenado de mudança de código e deploy em todos eles. A saída é externalizar o ID do modelo e o inference profile em configuração que a aplicação lê em tempo de execução.

O objetivo declarado no post é que trocar de modelo seja uma mudança de configuração validada pelo pipeline, e não uma caçada a linha de código espalhada por repositórios. É esse passo que converre a correria região por região em rollout controlado: a mesma troca que hoje exigiria doze deploys passa a ser uma alteração de configuração testada e promovida ambiente por ambiente.

Isso também muda quem decide. Com o ID em configuração, a troca deixa de ser um projeto de engenharia com janela de release e vira uma operação com prazo, que pode ser agendada, revisada e revertida. O pré-requisito técnico é pequeno; o trabalho real é a disciplina de varrer os repositórios uma vez e não permitir que o ID volte para o código.

Um ponto de atenção: Externalizar o ID sem ter reserva qualificado apenas transfere a decisão para um arquivo de configuração no dia do incêndio. O valor da configuração externalizada aparece quando existe um substituto já testado para colocar nela.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## A bateria de testes: evaluation harness com golden set

Migração de última hora é perigosa porque você não consegue provar rapidamente que um modelo substituto é bom o suficiente. Trocar de modelo não é como atualizar uma biblioteca: um modelo mais novo pode responder diferente aos mesmos prompts, mudar formatos de saída e alterar latência e consumo de tokens. A correção é manter uma bateria de testes reutilizável, o que a AWS chama de evaluation harness.

O harness é composto por um golden set de entradas representativas para cada caminho crítico, as saídas esperadas ou o critério de pontuação, e as métricas do negócio que importam: conclusão de tarefa, taxa de escalonamento, latência e custo por request. O golden set não é um punhado de prompts soltos: é a amostra do tráfego real que representa o que o seu usuário faz, organizada por caminho crítico.

Com o harness em pé, quando aparece um candidato você roda a bateria e recebe uma resposta baseada em evidência em dias, não em semanas. A analogia que o post usa é a de teste de upgrade em cluster de staging que os times de EKS rodam antes de cada bump de versão: o teste não é improvisado na hora da dor, existe antes.

Há um efeito colateral agradável. O Amazon Bedrock adiciona modelos novos com frequência, e um modelo mais novo pode ser melhor opção em capacidade, latência ou custo. Com um harness confiável, você descobre se existe benefício de negócio em migrar antes mesmo de qualquer anúncio de Legacy, e para de decidir por alarme.

Sem harness, a avaliação feita sob pressão de prazo vira chute. E chute em caminho voltado ao cliente corrói confiança rápido: o risco de uma migração apressada é de qualidade, não só de cronograma.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## O reserva escolhido no design, com retaguarda self-hosted

A peça central da disciplina é escolher o reserva ainda no design. Para cada dependência de produção, a AWS manda identificar e validar levemente ao menos uma alternativa que o workload possa usar, e registrar essa escolha no desenho da solução. Fazer isso adiantado revela as travas duras enquanto ainda há tempo de projetar em volta delas.

A primeira trava é a disponibilidade regional: o substituto existe em todas as regiões onde o workload roda? Como as datas de EOL divergem por região, a resposta do post é que frequentemente é "ainda não". A segunda é residência de dados e soberania: se o workload é contratualmente obrigado a fazer inferência dentro da região, cross-Region inference não é fallback válido, e o substituto precisa existir naquela região, justamente nas regiões com restrição as opções costumam ser mais limitadas, onde há menos margem de manobra. A terceira é independência de ciclo de vida: o reserva não pode se aposentar junto com o principal. Prefira um modelo mais recente e, quando o model card traz a data "EOL no sooner than", escolha um reserva cuja data seja posterior à do modelo primário.

A escolha do reserva não é permanente. Modelos novos são lançados e o alternativo envelhece junto com o principal. A cadência do post: requalificar cada reserva no evaluation harness a cada 6 meses, e requalificar imediatamente quando qualquer um dos dois modelos entrar em Legacy ou quando surgir candidato novo nas suas regiões.

Quando a capacidade gerenciada está restrita ou não existe substituto gerenciado na região, entra a retaguarda de pesos abertos: modelos como Llama, Mistral, Qwen e Gemma podem ser self-hosted em Amazon EC2, Amazon EKS ou Amazon SageMaker AI. É uma decisão de arquitetura com consequência de custo e de operação, e por isso pertence ao desenho desde o início, não ao post-mortem.

Uma limitação dura: Um modelo com pesos fechados não pode ser self-hosted. Se o seu principal é closed-weight, o reserva open-weight precisa de qualificação separada na bateria de testes, porque comportamento diferente em pesos diferentes é exatamente o que o harness existe para medir. E se você mantém um reserva raramente chamado, mantenha-o quente com tráfego sintético, sem isso, os 15 dias de inatividade do Legacy podem desligar a sua saída de emergência.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## Onde o custo muda e o que a segurança exige

A conta de uma aposentadoria tem três lados. Primeiro, na fase pública de extended access o preço pode subir para as taxas definidas pelo provedor, e pedidos de aumento de quota geralmente não são aprovados: a saída atrasada sai mais cara e escala menos. Segundo, modelos mais novos mudam com frequência as características de consumo de tokens e de latência, então o custo por request precisa ser remedido contra o seu próprio tráfego, sem assumir paridade com o modelo atual. Terceiro, um reserva self-hosted desloca a despesa de valor por token para capacidade de GPU que você provisiona e opera, o que só fecha a conta com planejamento.

A AWS trata qualquer figura específica de custo como algo a validar para o seu workload. Isso significa que a comparação honesta não é "o modelo novo custa X por token", é "no meu tráfego, com os meus prompts, o custo por request ficou em Y". Sem o harness medindo latência e custo por request, a economia declarada é hipótese.

Do lado de segurança e compliance, o post é explícito: migração apressada é onde controles são pulados. Pré-qualificar alternativas no design significa que o reserva já passou pela mesma revisão de tratamento de dados, guardrails e compliance que o modelo principal. Um reserva que não passou por essa revisão não é alternativa: é uma mudança de política de segurança disfarçada de troca de modelo.

Mantenha os limites de residência de dados explícitos no inventário, para que nenhum caminho de failover leve tráfego regulado para fora da fronteira que ele não pode cruzar. E se o reserva é self-hosted, ele tem de atender ao mesmo padrão de segurança do serviço gerenciado que substitui, a responsabilidade por isolamento, patches e controle de acesso muda de lado junto com o custo.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## Os canais do aviso

O aviso de aposentadoria chega por três caminhos. O primeiro é o AWS Health, a central que mostra o que muda na sua conta: a notice de que o modelo virou Legacy chega por ali. Depois vêm os alertas no console e as notificações por e-mail de deprecation de modelos. O AWS Health Dashboard é a referência que a AWS cita para acompanhar as datas.

A recomendação operacional é que essas mensagens caiam numa lista de distribuição monitorada, e não na caixa não vigiada da conta raiz. Um aviso de Legacy que chega numa caixa que ninguém lê tem o mesmo efeito prático de um aviso que não chegou, com a diferença de que depois ninguém consegue explicar o silêncio.

Cada canal tem um limite próprio, e é por isso que o post manda fazer o cross-check. O e-mail depende de quem configurou o endereço; o console depende de alguém abrir o console; o dashboard depende de estar ligado ao tooling de operação. Só a consulta programática ao campo modelLifecycle devolve o estado de cada região de forma repetível, e é ela que deve estar na agenda.

Imagine que o modelo do seu chat vira Legacy em eu-west-2 enquanto continua Active em us-east-1. Nenhum dos três canais foi desenhado para gritar isso numa escala. O script que percorre as regiões e registra a resposta, sim.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## Como funciona na prática

Imagine que o chat do seu site roda em us-east-1, eu-central-1 e ap-southeast-2, com o mesmo ID de modelo fixado no código de alguns serviços. Hoje, o script que consulta o campo modelLifecycle devolve status ACTIVE com as datas nulas nas três regiões: não há data para planejar, e é exatamente nesse momento que a disciplina precisa ser construída, porque depois do anúncio as opções começam a fechar.

Num dia qualquer, a consulta por agenda devolve status LEGACY em eu-central-1, com legacyTime e endOfLifeTime preenchidos, enquanto as outras duas regiões seguem ACTIVE. A partir desse dia, naquela região, novos clientes não adotam o modelo, não dá para criar novo Provisioned Throughput, a customização fica restrita e um workload parado pode perder acesso em 15 dias. A janela até o fim é a que a ficha daquele modelo publica, 6 meses na maioria dos casos, 45 dias em alguns.

O time que tem inventário e harness não abre projeto: abre uma tarefa no change management com a data de EOL como prazo. Roda o golden set contra o reserva pré-qualificado que já está registrado no desenho, confirma conclusão de tarefa, escalonamento, latência e custo por request no tráfego real, checa se o substituto existe em eu-central-1 e se respeita a exigência de inferência dentro da região, e troca o valor de configuração. O pipeline valida e o rollout acontece por região, com reversão.

O time que não tem nada disso descobre a data pelo e-mail, começa a procurar IDs de modelo em repositórios, pede quota que não será aprovada porque já está no extended access, e avalia candidato sob pressão de prazo, o cenário que o post descreve como risco de qualidade, não só de cronograma. A diferença entre os dois não é sorte nem aviso antecipado: é o trabalho que foi feito no estado Active.

Exemplo: Numa região com requisito de soberania que não aceita cross-Region inference, a escolha registrada no design pode ser o backstop de pesos abertos em Amazon EC2, Amazon EKS ou Amazon SageMaker AI. Nesse caso, a requalificação do reserva é dupla, qualidade de resposta no golden set e o novo padrão de segurança que o self-hosted precisa atender, e o custo deixa de ser por token para ser a GPU provisionada e operada.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## Linha do tempo

![Os marcos da política: regra antiga, 1º de fevereiro e 7 de setembro de 2026.](figuras/13-linha-do-tempo.png)

_Os marcos da política: regra antiga, 1º de fevereiro e 7 de setembro de 2026._

- Antes de 7 de setembro de 2026, modelos lançados nessa janela seguem a política antiga: no mínimo 12 meses no Amazon Bedrock antes do EOL e no mínimo 6 meses em Legacy.
- 1º de fevereiro de 2026, marco de data de EOL: para modelos com EOL posterior a esta data existe a fase pública de extended access dentro do Legacy, começando após pelo menos 3 meses em Legacy e durando no mínimo 3 meses.
- 7 de setembro de 2026, corte de política: modelos lançados nesta data ou depois trazem no model card a data "EOL no sooner than" e um período Legacy de 6 meses ou 45 dias.
- Dia do anúncio do Legacy, o relógio começa a contar, a data de EOL entra no model card e as restrições passam a valer: adoção bloqueada para novos clientes, sem novo Provisioned Throughput, customização restrita, acesso sujeito a cair após 15 dias de inatividade.
- Novembro de 2026, data de EOL do Claude 3 Haiku usada como exemplo no post da AWS sobre gestão de end-of-life no Bedrock.
- Mensal, cadência de revisão do inventário modelo-por-região.
- A cada 6 meses, cadência de requalificação de cada reserva no evaluation harness, além da requalificação imediata quando um modelo entra em Legacy ou surge candidato novo na região.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## Quem ganha e quem perde

Perde quem fixou o ID do modelo no código e nunca montou inventário, calendário ou caminho de upgrade. Para esse time, cada aposentadoria vira mutirão de deploy multi-região com prazo que encolhe, quota que não sobe e preço que sobe na saída. O post resume o perfil: são os times que hardcoded a model ID e trataram o modelo como peça permanente.

Ganha quem trata o EOL de modelo como qualquer deprecation de dependência versionada: inventariado, agendado e ensaiado. Para um time de plataforma bem operado, uma data de aposentadoria não é incidente, é uma data no roadmap. E quem tem harness confiável ganha uma opção a mais: avaliar se um modelo novo é melhor em capacidade, latência ou custo antes de qualquer aviso, porque a pergunta passa a ter resposta em dias.

Perdem também, de forma específica, dois grupos. Quem roda em regiões com restrição de capacidade ou requisito de residência de dados tem menos opções de substituto justamente onde tem menos margem de manobra. E quem mantém um reserva raramente chamado é o alvo direto da trava de 15 dias de inatividade: o plano B é o primeiro a ficar indisponível.

Quem ganha com a mudança estrutural é a operação que já vive de calendário. O Amazon Bedrock adiciona modelos novos com frequência, e a mesma rotina que revisa versões do EKS e datas de fim de suporte do RDS absorve o calendário de modelos sem esforço extra. A comparação com EKS e RDS serve para isso: o trabalho é rotineiro porque é esperado e agendado, não porque o upgrade seja trivial.

Um workload preso a um único modelo, em configuração de região única e um conjunto de prompts, vai acabar tendo um mês ruim. A escolha prática não é evitar essa exposição por completo, é reduzir quantos componentes do seu sistema compartilham o mesmo calendário de saída.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## O que ainda não se sabe

- Qual janela de aviso vale para o seu modelo: é 6 meses ou 45 dias, e isso está na ficha de cada modelo. Não existe valor padrão para assumir, tratar 6 meses como certo é premissa, não fato.
- Se o substituto existe em todas as regiões do seu workload: a resposta mais frequente apontada no post é "ainda não". Confirme região por região antes de registrar o reserva como plano.
- Qual será o preço no extended access: A taxa é definida pelo provedor e só vale para a fase pública de extended access, depois de pelo menos 3 meses em Legacy e para EOL posterior a 1º de fevereiro de 2026. Não há número publicado para assumir no orçamento.
- Quanto o modelo novo custa no seu tráfego: Consumo de tokens e latência mudam com frequência, então o custo por request precisa ser remedido contra o seu tráfego, sem assumir paridade com o modelo atual.
- Se o seu workload é multi-região: Uma data única não representa a realidade. O que existe é uma matriz de datas, e o recorte de cada região é o que vale para o seu plano.
- Datas do provedor versus datas do Bedrock: As datas de ciclo de vida do Bedrock podem ser diferentes das publicadas por provedores como Anthropic e Cohere. Para uso no Bedrock, só valem as datas da ficha do modelo no Bedrock.
- O cenário de mais de 20 regiões e milhões de usuários é o exemplo de abertura do post da AWS, usado para descrever o padrão. O número de regiões, o volume e o tempo de fixação que importam são os do seu inventário.
- Se a migração está sendo avaliada sob pressão de prazo: avaliação comprimida contra deadline vira chute, e o risco é de qualidade em caminho voltado ao cliente. Onde houver decisão de produto envolvida, a revisão humana do golden set e do critério de pontuação é parte do teste, não um passo opcional.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## O que você pode fazer hoje

1. Monte o inventário de modelo por região: Liste todo modelo que seus workloads chamam, em cada região, ligado à aplicação e ao caminho de código responsável. Resultado esperado: um mapa em que cada linha tem modelo, região, aplicação e onde o ID é lido.
2. Rode a consulta de estado em cada região e anote a resposta do campo modelLifecycle. Resultado esperado: status, data de Legacy e data de EOL por região, vindos da API e não de leitura manual de anúncio.
3. Coloque a consulta em agenda e configure alerta para duas condições: qualquer modelo usado virar LEGACY ou ganhar uma data de EOL publicada. Resultado esperado: o alerta dispara antes de alguém precisar lembrar de procurar.
4. Confirme que as notificações de deprecation caem numa lista de distribuição monitorada e que o AWS Health Dashboard está integrado ao tooling de operação. Resultado esperado: nenhum aviso crítico depende de uma caixa não vigiada da conta raiz.
5. Externalize cada ID de modelo e cada inference profile em configuração lida pela aplicação em tempo de execução. Resultado esperado: trocar modelo passa a ser mudança de configuração validada pelo pipeline.
6. Construa o golden set do evaluation harness para cada caminho crítico, com as saídas esperadas, o critério de pontuação e as métricas de negócio: conclusão de tarefa, taxa de escalonamento, latência e custo por request. Resultado esperado: um candidato recebe resposta baseada em evidência em dias.
7. Registre no desenho, para cada dependência de produção, ao menos uma alternativa validada, com disponibilidade regional e residência de dados checadas. Resultado esperado: o reserva existe antes da necessidade, com as travas conhecidas.
8. Decida no design se um modelo open-weight self-hosted é a sua retaguarda para regiões restritas ou soberanas, e qualifique esse reserva separadamente se o seu principal tem pesos fechados. Resultado esperado: a alternativa existe onde não há substituto gerenciado, com custo de GPU planejado.
9. Abra a migração no day one do Legacy, requalifique cada reserva a cada 6 meses e revise o inventário todo mês, na mesma cadência do planejamento de versões do EKS e das datas de suporte do RDS. Resultado esperado: a aposentadoria de um modelo corre como upgrade de versão, e não como incidente.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## Glossário

- Amazon Bedrock: Serviço da AWS que reúne foundation models de várias empresas, acessados pelo mesmo caminho de chamada.
- Foundation model (FM): Modelo de IA genérico e pronto para uso, que sua aplicação chama por identificador.
- Model ID: O identificador que a aplicação usa para chamar um modelo, como anthropic.claude-sonnet-5-5.
- Active: Estado em que o provedor mantém ativamente a versão; é onde as dependências de produção devem ficar.
- Legacy: Estado em que o modelo tem aposentadoria marcada e data de EOL publicada, continuando chamável sob restrições.
- End-of-Life (EOL): Data depois da qual o modelo é removido e as requisições a ele falham.
- Model card: Ficha pública do modelo, onde aparecem a política de EOL, a data de aviso e as datas de Legacy e EOL.
- "EOL no sooner than": data mais cedo em que o modelo pode sair; antes dela o Bedrock não remove o modelo.
- Período Legacy: Janela de aviso entre o anúncio e o fim; 6 meses ou 45 dias para modelos de 7 de setembro de 2026 em diante.
- Extended access público: Fase dentro do Legacy que começa após pelo menos 3 meses em Legacy, com preço definido pelo provedor.
- Provisioned Throughput: Capacidade reservada paga para garantir vazão em um modelo; não pode ser criada no Legacy.
- Fine-tuning (customização de modelo): Ajuste do modelo com dados próprios; fica restrito durante o Legacy.
- Inference profile: Nome de roteamento de inferência que acompanha o model ID e que o post manda externalizar em configuração lida em tempo de execução.
- Evaluation harness: Bateria de testes reutilizável que roda o golden set contra um modelo e devolve comparação de qualidade e custo.
- Golden set: Conjunto de entradas representativas por caminho crítico, com as saídas esperadas ou o critério de pontuação.
- Custo por request: Despesa medida por chamada no seu tráfego real, remediata a cada troca de modelo.
- Endpoint: O endereço por onde a chamada entra; pode diferir por região conforme soberania e disponibilidade do modelo-alvo.
- Cross-Region inference: Inferência executada fora da região de origem; não vale como reserva quando o contrato exige inferência dentro da região.
- Residência de dados: Exigência de que os dados fiquem dentro de uma jurisdição, o que limita as regiões do substituto.
- Open-weight e closed-weight: Modelo com pesos abertos pode ser self-hosted em EC2, EKS ou SageMaker AI; com pesos fechados não pode.
- AWS Health e AWS Health Dashboard: Central que mostra o que muda na sua conta e referência citada pela AWS para acompanhar datas.
- CloudTrail: Serviço que registra eventos de chamada, usados para cruzar InvokeModel, Converse e ConverseStream com código e infraestrutura-as-código.
- Tráfego sintético: Chamadas de manutenção usadas para manter quente um reserva raramente chamado.
- Force-upgrade: O que o Amazon EKS aplica a versões do Kubernetes que saem do calendário de suporte.

Fonte: <https://docs.aws.amazon.com/bedrock/latest/APIReference/API_FoundationModelLifecycle.html>

## Para onde ir depois

- Leia a política de ciclo de vida para modelos lançados em ou após 7 de setembro de 2026: https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html
- Consulte a política antiga, que rege os modelos lançados antes de 7 de setembro de 2026, com as datas publicadas por modelo: https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle-legacy.html
- Veja a estrutura do campo devolvido pela API, com status, legacyTime e endOfLifeTime: https://docs.aws.amazon.com/bedrock/latest/APIReference/API_FoundationModelLifecycle.html
- Percorra a explicação dos três estados e do planejamento de migração com extended access: https://aws.amazon.com/blogs/machine-learning/understanding-amazon-bedrock-model-lifecycle/
- Comece pela página Regional availability da documentação do Bedrock, que lista os modelos Active e as regiões suportadas, e pelos model cards, para os detalhes por modelo.
- Automatize o inventário cruzando os eventos de chamada InvokeModel, Converse e ConverseStream do AWS CloudTrail com o seu código e a sua infraestrutura-as-código, para que o mapa modelo-por-região se mantenha sozinho.
- Ligue os alertas de ciclo de vida ao seu sistema de change management, de modo que a virada para Legacy abra automaticamente uma tarefa de migração rastreada, com a data de EOL como prazo de vencimento.
- Transforme a bateria de testes em serviço compartilhado, para que todos os times qualifiquem substitutos contra o mesmo critério auditável.
- Na saída de prática: Reserve uma tarde para listar cada modelo, cada região e a aplicação que chama, rode a consulta em cada região e anote a data que a resposta devolve, inclusive para o chat do site e para a rotina interna que ninguém lembra.

Fonte: <https://aws.amazon.com/blogs/machine-learning/design-for-fast-changing-models-managing-foundation-model-end-of-life-on-amazon-bedrock/>

## Além do vídeo

- Amazon RDS e Amazon Aurora publicam as datas de end-of-standard-support dos engines; o vídeo citou apenas o Amazon RDS for PostgreSQL.
- O post enquadra o modelo como um entre vários tipos de dependência versionada que a AWS mantém com data de saída publicada: imagens de sistema operacional, container runtimes, engines de banco gerenciado, versões do Kubernetes, runtimes de linguagem em funções serverless e versões de API.
- Meta declarada no post: A chegada de um modelo ao EOL deve parecer para o time tão rotineira quanto um upgrade de versão menor do Kubernetes.
- A AWS recomenda deixar o AWS Health Dashboard integrado ao tooling de operação, e não apenas consultado manualmente.
- A página de política antiga descreve que, com o lançamento de novas versões de modelos, dá para testá-las pelo console ou pela API do Amazon Bedrock antes de migrar a aplicação.
- O post sugere que a bateria de testes seja um serviço compartilhado entre times, com barra de qualificação consistente e auditável.
- Em Legacy, o time ainda pode chamar o modelo, mas a customização (fine-tuning) fica restrita e, no acesso estendido público, aumentos de quota em geral não são aprovados.
