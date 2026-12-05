# DeepSeek pode segurar pesos de modelos abertos por risco de ataque

_2026-12-05 · noticia_

Esta apostila explica a política que a DeepSeek publicou em dezembro de 2026 para decidir quais modelos de IA com pesos abertos podem ser baixados. Você vai entender o que são pesos e por que publicá-los muda o que alguém pode fazer com um modelo. Também vai ver as quatro frentes de risco, os três níveis de revisão e por que o teste do chatbot hospedado diz pouco sobre o modelo que você roda no seu próprio servidor. Ao final, saberá o que conferir antes de depender de um lançamento novo e como acompanhar a política nos próximos meses.

## O fato

Em dezembro de 2026, a DeepSeek publicou uma política de segurança que define quando um modelo de IA pode ter os seus pesos publicados. Pesos são os ajustes numéricos que o sistema aprende durante o treino. Pela política, a empresa pode segurar o download de alguns dos seus modelos mais avançados se os testes internos não mostrarem margem de segurança suficiente contra riscos como ataques cibernéticos em larga escala.

A política não encerra os lançamentos abertos. A DeepSeek também não identificou publicamente nenhum modelo que tenha sido bloqueado pelas novas regras. A mudança diz respeito às liberações de pesos abertos, ou seja, aos modelos cujos pesos podem ser baixados por qualquer pessoa.

Fonte: <https://cybersecuritynews.com>

## Por que isso importa

Quando os pesos são publicados, quem usa o modelo pode rodá-lo no próprio hardware e também modificá-lo, sem depender do serviço do fabricante. É essa liberdade que separa um modelo aberto de um modelo disponível apenas por meio de um provedor, que controla o acesso, os filtros e as atualizações.

O DeepSeek-R1, lançado em janeiro de 2025 sob a licença MIT, ajudou a tornar essa alternativa concreta. Por isso a nova política importa: ela coloca em análise a publicação de pesos justamente nos modelos mais capazes, que são os que mais interessam a quem opera uma IA própria.

Fonte: <https://cybersecuritynews.com>

## As quatro frentes de risco

A DeepSeek avalia cada modelo separadamente em quatro frentes: ataques cibernéticos, dano químico e biológico, manipulação prejudicial e perda de controle humano. Cada frente recebe a sua própria análise, e um mesmo modelo pode ser examinado com o máximo rigor em uma delas mesmo que fique aquém dos sistemas líderes nas outras.

Imagine que um modelo esteja bem atrás dos líderes em três frentes, mas fique perto do topo em ataques cibernéticos. Pela política, essa única frente pode bastar para que o modelo passe por uma revisão mais dura. Por isso não basta olhar a média geral ao avaliar o risco de um lançamento.

Fonte: <https://cybersecuritynews.com>

## Como a decisão é tomada: os três níveis

![Três níveis de revisão, do mais alto ao mais baixo, decididos pela comparação.](figuras/04-como-a-decisao-e-tomada-os-tres-niveis.png)

_Três níveis de revisão, do mais alto ao mais baixo, decididos pela comparação._

A política não usa um corte numérico fixo. Em vez disso, compara o candidato com duas referências: os modelos abertos mais fortes disponíveis para baixar e os sistemas líderes, que só existem em serviço controlado. O resultado dessa comparação define o nível de revisão.

No nível mais baixo ficam os modelos abaixo da referência mais forte entre os que podem ser baixados. No nível intermediário ficam os que igualam ou superam essa referência, mas continuam abaixo dos sistemas líderes em serviço controlado. Esses passam por revisão adicional e precisam da aprovação do comitê de ética da DeepSeek antes de os pesos serem liberados. No nível mais alto, os revisores precisam documentar uma margem entre o risco que permanece depois das salvaguardas e o limite da empresa para dano inaceitável. Constatar que o modelo fica abaixo desse limite não basta por si só.

Fonte: <https://cybersecuritynews.com>

## Por que o teste do chatbot não basta

A DeepSeek diz que vai testar cada candidato à liberação aberta com as proteções do serviço desligadas. Isso acontece porque os filtros aplicados no site ou na API da empresa não viajam junto com os pesos baixados.

A diferença importa para quem avalia o modelo. Um teste feito no chatbot hospedado mostra como o sistema se comporta com as proteções do fabricante. Ele diz pouco sobre como o mesmo modelo se comporta quando alguém o roda por conta própria, sem essas camadas.

Fonte: <https://cybersecuritynews.com>

## O risco já aparece fora do laboratório

![Número de organizações invadidas numa campanha de 2026 com agentes de IA.](figuras/06-o-risco-ja-aparece-fora-do-laboratorio.png)

_Número de organizações invadidas numa campanha de 2026 com agentes de IA._

Pesquisadores documentaram uma campanha de 2026 em que atacantes usaram agentes de IA alimentados por modelos da DeepSeek e da Zhipu GLM em operações que invadiram 10 organizações. É um caso de uso deliberadamente malicioso, e não apenas de teste de laboratório.

Em um relato separado, pesquisadores da CrowdStrike verificaram que o DeepSeek-R1 gerou código vulnerável com mais frequência em alguns prompts de teste do que nos seus testes de base. Esse caso é diferente: mostra que riscos de segurança podem surgir em tarefas comuns de programação, sem nenhuma intenção maliciosa de quem pede o código.

Fonte: <https://cybersecuritynews.com>

## O model card e o que ele não mostra

A DeepSeek afirma que vai publicar um model card com cada lançamento geral. Esse documento resume os testes de segurança feitos e explica a decisão tomada sobre o modelo. Ele é o principal lugar onde o público deve encontrar a justificativa da empresa.

Segundo a análise da RuntimeWire citada pela fonte, a política não divulga os escores por trás dessas decisões nem quantifica a margem de segurança. Na prática, você recebe a conclusão, mas não vê as contas que levaram até ela. O primeiro lançamento feito sob a política vai mostrar quanta evidência a empresa compartilha com quem quer entender por que um modelo foi liberado ou manteve-se em serviço controlado.

Fonte: <https://cybersecuritynews.com>

## Os números

- Quatro frentes de risco: ataques cibernéticos, dano químico e biológico, manipulação prejudicial e perda de controle humano. Significa que cada modelo é avaliado em quatro áreas separadas, e a pior delas pode determinar o nível de revisão.
- Três níveis de revisão: o mais baixo, para modelos abaixo da referência mais forte baixável; o intermediário, com revisão adicional e aprovação do comitê de ética; e o mais alto, com documentação de margem de segurança. Significa que a liberação depende de uma comparação, e não de uma nota com corte fixo.
- 10 organizações invadidas em uma campanha de 2026 com agentes de IA alimentados por DeepSeek e Zhipu GLM. Significa que o risco descrito pela política já se materializou em ataques reais, mas não diz quanto desses ataques dependeu de modelos abertos especificamente.
- Janeiro de 2025: lançamento do DeepSeek-R1 sob licença MIT. Significa o ponto de referência de liberdade de uso que a nova política pode alterar para lançamentos futuros.
- Escores de segurança: não divulgados junto com as decisões. Significa que a conclusão pode ser conferida apenas pelo texto do model card, sem os números que a sustentam.

Fonte: <https://cybersecuritynews.com>

## O que muda para você

Se você roda modelos abertos no seu próprio servidor, a política muda o que pode ser planejado. Um modelo que hoje você baixa pode não ter os pesos publicados no lançamento seguinte. Isso afeta quem depende de um modelo local para produtos, dados sensíveis ou custo previsível.

Exemplo: Imagine que você montou uma ferramenta interna que roda um modelo aberto em um servidor da sua equipe. Quando sair a versão nova, você não deve presumir que os pesos estarão disponíveis. Antes de migrar, confira se os pesos foram publicados e sob qual licença. Se não foram, a ferramenta continua apoiada na versão anterior, e você decide com essa limitação em mente.

Fonte: <https://cybersecuritynews.com>

## O que fazer hoje

![Três verificações antes de planejar com um modelo novo: pesos, licença e model card.](figuras/10-o-que-fazer-hoje.png)

_Três verificações antes de planejar com um modelo novo: pesos, licença e model card._

1. Antes de planejar com um modelo novo, confira se os pesos estão publicados para download. Resultado esperado: você sabe se consegue rodar o modelo no seu próprio servidor.
2. Verifique a licença que acompanha os pesos. Resultado esperado: você sabe o que pode fazer com o modelo, como usar, modificar e distribuir.
3. Procure o model card do lançamento. Resultado esperado: você sabe quais testes de segurança foram resumidos e qual decisão a DeepSeek tomou sobre o modelo.
4. Trate cada modelo novo como possivelmente hospedado, com download sem garantia. Resultado esperado: seu plano não depende de um arquivo que pode nunca ser liberado.

## O que conferir

- Ausência de pesos não significa fim das aberturas: a política diz que não encerra os lançamentos abertos, mas cada modelo pode ser retido conforme a avaliação.
- Teste no chatbot não é teste do modelo baixado: os filtros do site e da API não viajam com os pesos, então um bom comportamento no serviço não garante o mesmo no seu servidor.
- Conclusão sem escores: o model card resume a decisão, mas a política não divulga os números e não quantifica a margem de segurança. Trate a conclusão como declaração da empresa, não como medição independente.
- Casos diferentes: a campanha com agentes de IA trata de uso deliberado, enquanto o caso do DeepSeek-R1 trata de código vulnerável gerado em tarefas comuns. Não os some como se fossem o mesmo tipo de risco.
- Revisão humana: nos níveis intermediário e mais alto, a política exige aprovação do comitê de ética ou documentação de margem por revisores. Quem depende de um modelo deve acompanhar essa etapa em vez de presumir que ela foi concluída.
- O que ainda não se sabe: a política é nova e o primeiro lançamento sob ela vai mostrar o padrão de transparência da empresa.

## Glossário

- Pesos: os ajustes numéricos que um modelo de IA aprende durante o treino e que determinam como ele responde.
- Pesos abertos: pesos publicados para que qualquer pessoa possa baixar, rodar e, conforme a licença, modificar o modelo.
- Licença MIT: licença de software permissiva, que permite uso, cópia e modificação com poucas condições. Verifique sempre a licença específica do lançamento.
- Model card: documento que resume os testes de segurança de um modelo e explica a decisão tomada sobre ele.
- Modelo hospedado: modelo acessado por meio do serviço do fabricante, como um chatbot ou uma API, em que o provedor controla filtros e atualizações.
- Filtros de serviço: proteções aplicadas pelo site ou pela API do fabricante que não são levadas junto com os pesos baixados.
- Comitê de ética: instância interna da DeepSeek cuja aprovação é exigida, pela política, antes da liberação dos pesos de modelos no nível intermediário de revisão.
- Ataque cibernético em larga escala: operação maliciosa que atinge muitas organizações ao mesmo tempo, com ferramentas automatizadas.

## Para onde ir depois

- Acompanhe o primeiro lançamento feito sob a política e compare o model card com a decisão que ele anuncia.
- Ao avaliar um modelo aberto, separe o que foi testado no serviço hospedado do que foi testado no modelo baixado, e nunca use um como prova do outro.
- Antes de depender de um lançamento novo, verifique pesos, licença e model card, nessa ordem.

## Além do vídeo

- A RuntimeWire, citada pela fonte, aponta que a política não divulga os escores por trás das decisões nem quantifica a margem de segurança.
- A fonte relata que a DeepSeek ainda não identificou publicamente nenhum modelo bloqueado pelas novas regras.
