# Quem assina o erro quando o agente decide sozinho?

_2026-12-17 · noticia_

Em 15 de dezembro de 2026, a OpenAI publicou um relatório mostrando que o uso de IA nas empresas mais que dobrou em 2026 e que os produtos agênticos — ChatGPT Work, Codex e Dots — já responderam por 76% dos tokens de saída empresariais no fim de novembro, contra 3% um ano antes. Nesta apostila você entende o que esses números significam, quem são as empresas "fronteira" e por que a distância entre elas e as empresas típicas cresceu de 4,9× para 8,1× em seis meses. Você vê três casos reais — o time jurídico do BNY, os engenheiros da Asana e os agentes persistentes da Amplitude — e aprende o que cada um revela sobre supervisão humana. No fim, sai com os cinco passos que a própria OpenAI recomenda para quem quer preparar a organização para o trabalho com agentes, e com a lista do que conferir antes de confiar nos números.

## O fato

![Contador mostra os 76% dos tokens de saída empresariais vindos de produtos agênticos.](figuras/01-o-fato.png)

_Contador mostra os 76% dos tokens de saída empresariais vindos de produtos agênticos._

Em 15 de dezembro de 2026, a OpenAI publicou o relatório "AI use is accelerating. So is the gap between companies.", parte da sua pesquisa econômica de 2026. O documento mede como empresas que usam ChatGPT Enterprise distribuem o trabalho entre conversa e agentes de IA, usando uma métrica simples: a fatia de tokens de saída — o texto que os modelos geram — que vem de cada tipo de produto.

O número central é este: no fim de novembro de 2026, produtos agênticos, que incluem ChatGPT Work, Codex e Dots, responderam por 76% dos tokens de saída empresariais. Seis meses antes, essa fatia era de 38%. Um ano antes, era de apenas 3% — e tudo vinha do Codex. Em outras palavras, em doze meses a participação dobrou mais de duas vezes e meia, e o eixo do trabalho passou do modelo de conversa para o modelo de agente.

O relatório também afirma que o uso de IA pelas empresas típicas — as que estão perto da mediana — mais que dobrou no último ano. Ou seja: não foi só o topo da distribuição que cresceu; a base também subiu. E, ainda assim, a distância entre o topo e a base aumentou.

A publicação sai da OpenAI, que estuda o uso feito com seus próprios produtos empresariais. Isso explica parte do recorte e é o motivo de a própria empresa ressalvar, no texto, que a experiência dela funciona como um vislumbre do futuro, e não como uma regra geral para o mercado.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Por que isso importa

A mudança de 3% para 76% não é uma curiosidade estatística: ela descreve uma troca de modelo de trabalho. Quando um profissional pede a um chatbot que resuma um contrato, ele continua sendo quem decide, quem escreve e quem responde pelo resultado. Quando ele entrega a tarefa a um agente, o agente escolhe os passos, executa ao longo do tempo e produz o resultado. A responsabilidade, que até então estava com a pessoa, passa a ser compartilhada com um sistema que age.

Essa troca é o que o relatório chama de caminho para as "empresas agênticas" de 2027: organizações redesenharam o trabalho em torno de pessoas e agentes funcionando juntos, em que os funcionários definem a direção e agentes persistentes perseguem objetivos ao longo do tempo, identificando problemas e oportunidades por conta própria, sem que alguém peça explicitamente.

O problema prático aparece quando essa transição acontece mais rápido que a construção do controle. Um agente que revisa milhares de contratos, ou que roda em paralelo com outros três agentes migrando um sistema legado, produz decisões em volume e velocidade que nenhuma pessoa consegue acompanhar linha por linha. Se ninguém foi definido como aprovador, responsável e ponto de interrupção, a autoridade fica com a máquina e a responsabilidade fica sem dono.

Por isso o dado importa mesmo para quem não trabalha com IA todos os dias: ele mostra em que ponto o trabalho corporativo já delegate para agentes, e o relatório responde essa pergunta com números por indústria, por ocupação e por tamanho de empresa.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Agentes viraram maioria em todas as indústrias

A adoção agêntica deixou de ser um fenômeno do setor de tecnologia. Em novembro de 2026, produtos agênticos geraram mais da metade dos tokens de saída em todas as indústrias estudadas pela OpenAI, com uma faixa que vai de 62% em finanças e seguros até 82% em manufatura. Isso significa que, mesmo na indústria em que os agentes pesam menos, eles já produzem mais texto do que todo o resto somado.

A variação também é reveladora quando olhada por ocupação em vez de por indústria. A fatia de tokens agênticos varia 43 pontos percentuais entre ocupações — cerca do dobro da variação observada entre indústrias. Trabalhadores de computação, matemática e engenharia dependem fortemente de produtos agênticos; já em funções de negócios, administrativas e jurídicas, quase metade dos tokens de saída veio do ChatGPT, ou seja, do modelo de conversa.

Esse detalhe muda o desenho de governança. Se a variação entre ocupações é o dobro da variação entre indústrias, então a regra "o jurídico usa de um jeito, a engenharia de outro" é mais útil do que a regra por setor. Uma área em que o agente redige e executa precisa de um nível de supervisão diferente de uma área em que o profissional ainda conversa com o modelo e decide o que fazer com a resposta.

A própria OpenAI conclui o relatório dizendo que as empresas devem garantir que cada função de negócio esteja preparada para usar agentes de forma eficaz — não só a área de engenharia.

- Finanças e seguros: 62% dos tokens de saída vieram de produtos agênticos em novembro de 2026 — o piso da faixa entre as indústrias estudadas.
- Manufatura: 82% dos tokens de saída vieram de produtos agênticos em novembro de 2026 — o teto da faixa.
- Todas as indústrias estudadas: mais da metade dos tokens de saída em produtos agênticos.
- Variação entre ocupações: 43 pontos percentuais, cerca de duas vezes a variação entre indústrias.
- Negócios, funções administrativas e jurídicas: quase metade dos tokens de saída veio do ChatGPT, e não de produtos agênticos.
- Outros produtos, excluídos da medição agêntica: 3,5% dos tokens medidos em novembro de 2026.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## A distância entre empresas fronteira e empresas típicas

O relatório separa as empresas em dois grupos para comparar. As empresas fronteira são o top 10% das empresas, ranqueadas mês a mês por tokens de saída por usuário ativo. As empresas típicas são o meio da distribuição — organizações ChatGPT Enterprise entre o 45º e o 55º percentil de tokens de saída mensais por usuário ativo. É uma comparação entre o topo e a mediana, não entre o topo e a média geral.

Mesmo com a empresas típicas having mais que dobrado o uso no último ano, a lacuna aumentou. Ela passou de 4,9× em maio de 2026 para 8,1× em novembro de 2026 — uma ampliação de quase dois terços em seis meses. No gráfico da OpenAI, que usa como referência 1× as empresas típicas em setembro de 2025, as empresas fronteira chegam a 19,9× e as típicas a 2,5× em novembro de 2026. Ou seja: as empresas típicas cresceram, mas o topo cresceu muito mais rápido.

A tendência se mantém em todos os setores, em todas as regiões e em empresas de todos os tamanhos. Isso indica que não é apenas o setor de tecnologia que explica a diferença: é a forma como o trabalho é organizado.

Um dos sinais mais concretos dessa diferença é o tipo de tarefa delegada. Em uma empresa típica, um engenheiro pode pedir à IA que explique um código ou sugira uma correção. Em uma empresa fronteira, o mesmo engenheiro pode coordenar vários agentes para atacar um trabalho que antes era caro demais para ser feito. O uso regular de agentes para navegar sites e operar software era 7× mais comum nas empresas fronteira do que nas típicas.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Como funciona na prática: o jurídico do BNY

Na comparação entre o que se faz em uma empresa típica e o que se faz em uma fronteira, o relatório usa o jurídico como exemplo. Em uma empresa típica, um advogado pode pedir à IA que resuma um contrato. No BNY, o time jurídico usa um agente de IA para verificar as cláusulas de contratos contra as políticas internas do banco e contra exigências regulatórias que mudam com o tempo. São mais de 3.000 acordos com fornecedores revisados por ano, e o tempo de revisão jurídica caiu 75%.

O que torna o caso relevante para governança não é o percentual, e sim o desenho da tarefa. O agente não decide sozinho: ele compara, aponta e devolve. A verificação contra política interna e contra regulação em evolução é exatamente o tipo de trabalho repetitivo, com critério definido, que um agente executa bem — e é também o tipo de trabalho em que um erro tem consequência jurídica e contratual. O ganho de 75% vem de tirar do advogado a leitura mecânica das cláusulas, não de tirar dele a responsabilidade.

Imagine que você tenha um checklist de dez itens que precisa ser conferido em cada contrato de fornecedor. Um agente faz essa conferência em todos os contratos e devolve a lista com o que passou e o que divergiu. O que muda para quem revisa é o ponto de partida: em vez de ler 3.000 documentos do zero, você atua sobre os itens que o agente marcou.

- Mais de 3.000 acordos com fornecedores revisados por ano no BNY.
- Redução de 75% no tempo de revisão jurídica.
- O agente compara cláusulas com políticas internas do banco e com exigências regulatórias em evolução.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Como funciona na prática: a migração da Asana

A Asana, empresa de software de gestão de trabalho, é uma das empresas fronteira do estudo. Engenheiros dela usaram até quatro agentes Codex rodando em paralelo para substituir um sistema de testes desatualizado, que tornava o código da empresa mais difícil de atualizar. A expectativa era de que a troca levasse cerca de cinco anos no ritmo anterior; com os Codex em paralelo, a migração foi concluída em aproximadamente duas semanas.

O caso é o exemplo mais direto do salto de escala descrito no relatório: em vez de um agente fazendo uma tarefa, vários agentes dividem o trabalho ao mesmo tempo. E é justamente aqui que a pergunta de governança fica mais difícil. Quando quatro agentes atuam em paralelo sobre o mesmo sistema, ninguém está acompanhando as quatro trilhas de perto. Quem define o critério de "pronto", quem aceita o resultado e quem pode interromper no meio precisa ter sido definido antes.

Exemplo: se você paralelo quatro agentes para migrar testes de um sistema legado, cada um vai tocar arquivos diferentes e pode chegar a conclusões diferentes sobre o que considerar equivalente. Sem um critério único escrito antes, o resultado são quatro versões de "certa". O ganho de tempo só se sustenta se houver alguém com autoridade para revisar e recusar.

- Até quatro agentes Codex em paralelo no trabalho de migração.
- Estimativa anterior: cerca de cinco anos no ritmo normal da empresa.
- Resultado: migração concluída em cerca de duas semanas.
- Motivo da migração: um sistema de testes desatualizado que tornava o código mais difícil de atualizar.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Como funciona na prática: os agentes persistentes da Amplitude

A Amplitude, empresa de análise digital, é citada como o caso de agente persistente — um agente que assume responsabilidades contínuas, como um colega virtual, em vez de responder a um pedido pontual. O agente da empresa analisa continuamente como os clientes usam seus produtos, identifica oportunidades de melhoria e propõe soluções.

O relatório descreve o cenário de trabalho que isso produz: imagine uma equipe de produto voltando ao trabalho cada manhã e encontrando que os agentes investigaram problemas de clientes, desenvolveram soluções possíveis e avaliaram os resultados de experimentos durante a noite. A Amplitude estima que melhorias de produto que antes levavam um mês agora podem ser entregues em um ou dois dias.

Esse é o modelo que a OpenAI chama de empresa agêntica: o agente não espera instrução explícita, ele persegue um objetivo ao longo do tempo. É também o modelo que mais exige definição prévia deescopo. Um agente que age sem pedido precisa ter um objetivo claro, limites de acesso e alguém que revise as propostas antes que entrem em produção — caso contrário, ele avança sozinho sobre decisões que cabem a pessoas.

- Agente persistente que analisa continuamente o uso do produto pelos clientes.
- Identifica oportunidades de melhoria e propõe soluções.
- Estimativa da Amplitude: melhorias que levavam um mês passam a ser entregues em um ou dois dias.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## O que a OpenAI faz internamente — e por que isso não é regra geral

O relatório tem uma seção em que a própria OpenAI usa a si mesma como referência, e faz questão de ressalvar: a empresa opera sob restrições diferentes da maioria das companies, e a experiência dela é apenas um vislumbre do que é possível quando funcionários empurram os limites do que a IA de hoje faz. As diferenças observadas nas práticas internas podem refletir essas restrições próprias, e não um padrão de mercado.

Mesmo assim, os números mostram o quanto as capacidades já existentes estão subutilizadas. Mais de 75% dos funcionários da OpenAI usavam regularmente ferramentas de navegador ou computador; nas empresas fronteira, o uso regular de agentes para navegar sites e operar software era 7× mais comum do que nas típicas, e em empresas típicas a taxa é de apenas 2%. Quase 90% dos funcionários da OpenAI usavam regularmente plugins, que conectam agentes a informações e ferramentas da empresa; nas empresas fronteira, a fatia era de 23% — quatro vezes a taxa das típicas. Praticamente todos os funcionários da OpenAI usavam regularmente skills, que dão aos agentes instruções reutilizáveis para concluir tarefas; nas empresas fronteira, 42% — cerca de três vezes a taxa das típicas. A maioria dos funcionários da OpenAI também usa Dots regularmente.

O computer use — a capacidade de o agente navegar software, incluindo sistemas legados que não têm integração dedicada — é apontado como uma força dos modelos mais recentes da empresa, ligados ao lançamento do Skydive. O relatório conclui que essas lacunas sugerem que até as empresas líderes têm muito espaço para aprofundar a adoção de capacidades que já existem.

Dentro da OpenAI, essas capacidades já mudam a forma como times trabalham: times de finanças construíram ferramentas de previsão, times de suporte ao cliente melhoraram a forma como resolvem problemas, e times de produto encontraram insights que estavam enterrados em feedback de clientes. A empresa projeta que o que esses times fazem hoje pode se tornar comum em 2027, conforme as organizações extendem agentes para o resto do negócio.

A lição para quem lê é separar duas coisas. A capacidade existe e está disponível; a adoção é o que varia. Uma organização que quer sair da posição de empresa típica não precisa esperar tecnologia nova — precisa fazer com que agentes usem sistemas que já existem, com plugins e skills já disponíveis.

- Ferramentas de navegador ou computador: uso regular por mais de 75% dos funcionários da OpenAI, 15% nas empresas fronteira e 2% nas empresas típicas.
- Plugins: uso regular por quase 90% dos funcionários da OpenAI e por 23% nas empresas fronteira — quatro vezes a taxa das típicas.
- Skills: uso regular por praticamente todos os funcionários da OpenAI e por 42% nas empresas fronteira — cerca de três vezes a taxa das típicas.
- Dots: a maioria dos funcionários da OpenAI usa regularmente agentes persistentes.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## A linha do tempo até 2027

O relatório posiciona o momento atual como mais um passo de uma sequência que a OpenAI considera em grande parte previsível. Vale conhecer essa sequência porque ela explica por que a passagem de 3% para 76% em um ano não é vista pela empresa como um pico, e sim como continuação.

- 2022: lançamento do ChatGPT, que inicia a era dos chatbots de IA.
- 2024: a OpenAI apresenta modelos de raciocínio, capazes de resolver problemas complexos.
- 2025: agentes chegam à engenharia de software.
- 2026: agentes se tornam mainstream — no fim de novembro, 76% dos tokens de saída empresariais vêm de produtos agênticos.
- 2027: a OpenAI acredita que será o ano das empresas agênticas, em que as organizações redesenham o trabalho em torno de pessoas e agentes trabalhando juntos.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Os números

Cada número abaixo vem do relatório da OpenAI sobre uso de IA empresarial, com o recorte em que ele vale. Todos se referem a novembro de 2026, salvo indicação contrária.

- 76% dos tokens de saída empresariais vieram de produtos agênticos no fim de novembro de 2026 — a fatia do texto gerado por ChatGPT Work, Codex e Dots.
- 38% era a fatia agêntica seis meses antes — mostra que a mudança aconteceu em um semestre, não em vários anos.
- 3% era a fatia agêntica um ano antes, e todo esse uso vinha do Codex.
- 62% em finanças e seguros e 82% em manufatura — os extremos da faixa entre indústrias.
- 43 pontos percentuais de variação entre ocupações na fatia agêntica, cerca de duas vezes a variação entre indústrias.
- 3,5% dos tokens medidos em novembro de 2026 vieram de produtos excluídos da medição agêntica.
- Quase metade dos tokens de saída em funções de negócios, administrativas e jurídicas veio do ChatGPT.
- 8,1× é a distância entre empresas fronteira e empresas típicas em tokens de saída por usuário ativo em novembro de 2026, ante 4,9× em maio de 2026 — uma ampliação de quase dois terços em seis meses.
- 19,9× e 2,5× são os valores de empresas fronteira e empresas típicas em novembro de 2026 na escala do gráfico, que usa como referência 1× as empresas típicas em setembro de 2025.
- 7× é quantas vezes o uso regular de agentes para navegar sites e operar software era mais comum nas empresas fronteira do que nas típicas.
- Mais de 3.000 acordos com fornecedores por ano e 75% de redução no tempo de revisão jurídica no BNY.
- Cerca de cinco anos de estimativa e duas semanas de execução na migração de testes da Asana, com até quatro agentes Codex em paralelo.
- Um mês e um ou dois dias: o prazo de entrega de melhorias de produto antes e depois dos agentes persistentes da Amplitude, segundo estimativa da própria empresa.
- Mais de 75% dos funcionários da OpenAI usavam regularmente ferramentas de navegador ou computador, contra 15% nas empresas fronteira e 2% nas típicas.
- Quase 90% dos funcionários da OpenAI usavam plugins regularmente; nas empresas fronteira, 23%.
- 42% das empresas fronteira usavam skills regularmente; praticamente todos os funcionários da OpenAI usavam.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## O que muda para você

Se a sua organização é uma empresa típica — o meio da distribuição, entre o 45º e o 55º percentil de tokens por usuário ativo —, o relatório afirma que a maioria das organizações tem espaço para expandir o leque e a complexidade do trabalho que delega à IA. A diferença entre o que você faz hoje e o que as empresas fronteira fazem não é acesso a tecnologia: é o tipo de tarefa que se coloca para o agente.

Imagine que hoje você usa IA para resumir um relatório antes de uma reunião. Isso é conversa: o modelo produz texto, você decide. O passo seguinte, no padrão descrito pelas empresas fronteira, é entregar ao agente uma tarefa recorrente com objetivo definido — por exemplo, acompanhar o desempenho de um indicador toda semana e avisar quando sair do esperado. A diferença não é só automação: é que agora existe um agente com responsabilidade contínua, e portanto com necessidade de supervisão contínua.

O outro lado da moeda é o risco. Em uma empresa típica, o uso de agentes para navegar sites e operar software é de apenas 2% de forma regular. Isso significa que a maioria das pessoas ainda não delegate tarefas em que o agente mexe em sistemas. Quem decidir dar esse passo primeiro precisa definir, antes, o que o agente pode fazer sozinho, o que exige aprovação humana e quem responde pelo resultado — porque o volume de decisões que ele passa a tomar cresce junto com a autonomia.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## O que fazer hoje: os cinco passos da OpenAI

O relatório encerra com cinco passos que líderes empresariais podem tomar hoje para se preparar para a transição às empresas agênticas. Eles seguem uma ordem: primeiro redesenhar o trabalho, depois colocar agentes permanentes, depois dar a eles as condições de executar, depois preparar as pessoas e, por fim, construir governança e segurança desde o início.

1. Redesenhe o trabalho em torno de agentes. Pegue um fluxo de trabalho que você já conhece e pense como ele seria desenhado hoje, tendo agentes de IA em mente. Resultado esperado: um mapa do fluxo identificando onde os agentes podem assumir trabalho, onde o julgamento humano é mais valioso e quais passos podem deixar de ser necessários.
2. Implante agentes persistentes. Considere onde agentes sempre ligados, como o Dots, podem assumir responsabilidades contínuas. Identifique uma atividade recorrente — como acompanhar o desempenho do negócio ou monitorar movimentos da concorrência — dê a ela um objetivo claro e amplie as responsabilidades conforme o agente comprova que é confiável. Resultado esperado: um agente com escopo definido e expansão gradual baseada em confiabilidade comprovada.
3. Equipe os agentes para fazer o trabalho. Pense no que um novo funcionário precisaria para executar a mesma tarefa. Documente o processo, organize as informações relevantes e conecte os agentes às ferramentas de que eles precisam. Resultado esperado: o agente tem documentação, informação e acesso às ferramentas — o equivalente ao onboarding de uma pessoa.
4. Ajude as pessoas a colaborar com agentes. Dê aos funcionários acesso às capacidades mais recentes e tempo para experimentar. Compartilhe exemplos de como colegas estão usando agentes e ofereça orientação sobre como delegar trabalho e avaliar resultados. Resultado esperado: as pessoas sabem o que dá para delegar e como conferir o que o agente entregou.
5. Construa governança e segurança desde o início. Defina o que os agentes podem fazer de forma independente, quais ações exigem aprovação humana e quem é responsável pelos resultados. Dê a cada agente uma identidade própria, limite o acesso ao que ele realmente precisa e garanta que as equipes possam monitorar a atividade dele e intervir quando necessário. Resultado esperado: cada agente tem identidade distinta, acesso mínimo e um caminho de interrupção conhecido pelo time.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Quem aprova, quem responde e como interromper

A parte de governança do relatório é a mais concreta para quem vai operar agentes no dia a dia, e ela se resume a três perguntas que precisam ter resposta escrita antes de o agente ganhar autonomia: o que ele pode fazer sozinho, quais ações exigem aprovação humana e quem responde pelo resultado. Sem essas três respostas definidas, cada incidente vira uma discussão sobre quem deveria ter barrado.

O relatório acrescenta duas medidas técnicas que transformam essa responsabilidade em algo verificável. A primeira é dar a cada agente uma identidade própria: se todos os agentes compartilham as mesmas credenciais, não há como saber quem fez o quê quando algo dá errado. A segunda é limitar o acesso ao que o agente realmente precisa e garantir que as equipes possam monitorar sua atividade e intervir quando necessário — ou seja, existir um caminho de interrupção, não apenas um registro depois do fato.

Os casos do relatório mostram isso na prática. No BNY, o agente compara cláusulas contra políticas internas e regulação em evolução, mas a revisão jurídica continua sendo de uma pessoa. Na Asana, até quatro Codex trabalharam em paralelo na mesma migração, o que exige alguém com autoridade para revisar e recusar. Na Amplitude, o agente propõe soluções e avalia experimentos durante a noite, mas são pessoas que definem objetivos e decidem o que entra em produção. Em todos os três, o ganho de velocidade vem com o loop humano no meio — não apesar dele.

Vale registrar o que é fato e o que é expectativa. Os casos do BNY, da Asana e da Amplitude são exemplos descritos no relatório, com números informados por essas empresas. A afirmação de que 2027 será o ano das empresas agênticas é uma crença declarada pela OpenAI, não um dado confirmado.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## O que conferir antes de confiar nos números

Antes de usar esses dados em uma decisão, vale conhecer as limitações do recorte. A primeira é a metodologia: a OpenAI informa que, desde a última divulgação, revisou como calcula a lacuna entre empresas fronteira e típicas, com dados mais confiáveis. Números publicados antes dessa revisão podem ser diferentes dos atuais.

A segunda limitação é o que a métrica capta e o que ela não capta. O relatório usa o tipo de produto como proxy de como as pessoas usam IA: "usar agentes" inclui Codex, ChatGPT Work e Dots; "perguntar ou conversar" inclui o ChatGPT. Outros produtos foram excluídos da medição e responderam por 3,5% dos tokens medidos em novembro de 2026. Isso quer dizer que a fatia agêntica de 76% não é o total do uso de IA na empresa — é a fatia dentro do que foi medido.

A terceira é a definição dos grupos. Empresas fronteira são o top 10% das empresas, e empresas típicas são as do meio da distribuição, entre o 45º e o 55º percentil de tokens de saída mensais por usuário ativo. Comparar o topo com a mediana mostra desigualdade de uso; não diz nada sobre o desempenho, a qualidade ou o retorno de cada empresa.

A quarta é a própria ressalva da OpenAI: a empresa opera sob diferentes restrições da maioria das organizações, e sua experiência interna é apresentada como um vislumbre, não como padrão de mercado. Os números de uso de plugins, skills e ferramentas de computador entre funcionários da OpenAI refletem esse contexto.

A quinta é sobre acesso. Pela primeira vez, clientes empresariais podem entrar com a conta ChatGPT Enterprise para comparar sua organização com empresas fronteira em vários benchmarks. Essa comparação, no entanto, está disponível apenas para usuários selecionados do ChatGPT Enterprise com acesso ao Enterprise Signals aprovado por administrador — não é uma功能 aberta a qualquer conta.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Glossário

- Token de saída: unidade de texto gerada por um modelo de IA. No relatório, a fatia de tokens de saída mede quanto do texto que a empresa produz vem de cada tipo de produto.
- Produto agêntico: produto em que a IA executa tarefas com autonomia, em vez de apenas responder. Na medição da OpenAI, inclui Codex, ChatGPT Work e Dots.
- Codex: produto da OpenAI citado no relatório como o único responsável pelos 3% de tokens agênticos um ano antes de novembro de 2026, e usado pela Asana em até quatro agentes em paralelo.
- ChatGPT Work: produto agêntico incluído na medição de "usar agentes" pela OpenAI.
- Dots: agentes persistentes da OpenAI que assumem responsabilidades contínuas, como um colega virtual.
- Agente persistente: agente que assume uma responsabilidade contínua e persegue um objetivo ao longo do tempo, sem precisar de um pedido a cada ação.
- Empresa fronteira: as 10% melhores empresas, ranqueadas mês a mês por tokens de saída por usuário ativo.
- Empresa típica: organizações ChatGPT Enterprise entre o 45º e o 55º percentil de tokens de saída mensais por usuário ativo — o meio da distribuição.
- Gap frontier: a distância, em tokens de saída por usuário ativo, entre empresas fronteira e empresas típicas; passou de 4,9× em maio para 8,1× em novembro de 2026.
- Computer use: capacidade de o agente navegar software, incluindo sistemas legados sem integração dedicada.
- Plugin: capacidade que conecta agentes a informações e ferramentas da empresa.
- Skill: instrução reutilizável que dá ao agente um modo de concluir uma tarefa.
- Proxy: medida usada como substituta de algo que não dá para medir diretamente; no relatório, o tipo de produto substitui a forma como as pessoas usam a IA.
- Ponto percentual: diferença absoluta entre duas percentagens; a variação de 43 pontos percentuais entre ocupações é a distância entre a ocupação que mais usa agentes e a que menos usa.
- Enterprise Signals: recurso da OpenAI com benchmarks para comparação entre organizações; o acesso é liberado por administrador para usuários selecionados do ChatGPT Enterprise.

Fonte: <https://openai.com/index/enterprise-ai-in-2027/>

## Para onde ir depois

O caminho sugerido pelo próprio relatório começa pelo trabalho, não pela ferramenta: escolha um fluxo que você já domina e redesenhe-o tendo agentes em mente, marcando onde eles podem assumir, onde o julgamento humano é insubstituível e quais passos desaparecem. Esse é o passo que define todo o resto.

Depois, escolha uma atividade recorrente para um agente persistente — acompanhar desempenho do negócio ou monitorar a concorrência, por exemplo — dê a ela um objetivo claro e amplie as responsabilidades conforme ele comprova confiabilidade. Antes de ampliar, escreva as três respostas de governança: o que o agente faz sozinho, o que exige aprovação humana e quem responde pelo resultado.

Para conferir o que já existe dentro da sua organização, verifique se sua conta é ChatGPT Enterprise e se o acesso ao Enterprise Signals foi aprovado por um administrador; com isso, dá para comparar sua organização com os benchmarks de empresas fronteira. E para acompanhar as próximas publicações da OpenAI, incluindo os relatórios de pesquisa econômica e os lançamentos de produto, o endereço é openai.com/news/.

Na prática, o próximo passo desta semana é identificar um fluxo recorrente e escrever o desenho dele com agentes no centro — incluindo quem aprova cada ação crítica antes que qualquer agente execute.

Fonte: <https://openai.com/news/>

## Além do vídeo

- O produto Dots foi apresentado pela OpenAI em 29 de setembro de 2026.
- Entre as publicações recentes listadas em openai.com/news/ estão "Introducing GPT‑6.3 Astra" e "Introducing Images 2.6", ambas de 11 de dezembro de 2026, e "Meet Skydive", de 14 de dezembro de 2026.
