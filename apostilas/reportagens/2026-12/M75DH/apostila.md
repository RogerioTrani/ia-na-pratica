# O bug do milênio tinha data. Seu agente não

_2026-12-28 · reportagem_

O bug do milênio teve uma data no calendário, uma mobilização mundial e um padrão antigo de representação de datas que deu trabalho para ser caçado. Os agentes de IA carregam um risco de outra natureza: eles agem pelas ferramentas e pelas permissões que recebem, e o conteúdo que leem vem de fora. Depois de ler esta apostila você vai saber o que é injeção de prompt, o que o termo zero-day define de verdade, como ler uma nota de gravidade sem transformá-la em catástrofe, e vai conseguir montar sua rotina de revisão de acessos, supervisão e validação. Os números da auditoria americana sobre os sistemas críticos ficam explicados com o recorte exato de onde eles vêm. No fim você tem uma checklist de quatro pontos e um próximo passo prático para aplicar hoje.

## O fato: dois sustos, duas naturezas de risco

Antes de 2000, dois zeros no fim do ano colocaram o mundo inteiro em cima das máquinas. Foi mobilização em escala real, com uma vantagem que raríssimos problemas de tecnologia têm: data marcada no calendário. Todo mundo sabia o dia exato em que o problema se tornaria visível, e isso permitiu planejar, testar e coordernar esforços entre governos e empresas.

O susto de hoje tem outro nome: Agente de IA. É o programa que recebe uma ordem, consulta as ferramentas e as permissões que tem e executa a tarefa sozinho, sem que alguém precise aprovar cada passo no meio do caminho. Ele não chega com data marcada. Não existe um dia no calendário em que o risco dele se materializa, e é essa diferença, mais do que semelhança técnica, que merece atenção.

A comparação entre os dois episódios nasce da prática histórica de representar datas com dois dígitos, tema do material de referência 2 Zeros CUSTARAM Bilhões ao Mundo Inteiro. Vale dizer de saída onde ela funciona e onde quebra: os dois casos compartilham o problema de confiar em algo que vem de fora do programa, mas os mecanismos são diferentes. Nesta apostila, os fatos históricos vêm da auditoria do Congresso americano (GAO), os riscos de agentes vêm da OWASP e dos registros oficiais dos fornecedores.

Fonte: <https://www.gao.gov/assets/aimd-00-290.pdf>

## A raiz técnica: o ano guardado com dois dígitos

Durante décadas, muitos sistemas guardaram e mostraram o ano com dois dígitos, escrevendo 99 no lugar de 1999. Isso não foi uma decisão tomada num ano específico e announced por uma empresa: era simplesmente assim que muita coisa representava a data, por economia de espaço em uma época em que memória de computador custava caro.

A consequência prática aparece na virada. Quando 99 passava a 00, o programa podia ler aquele 00 como 1900, porque as duas formas de escrever o ano ficavam indistinguíveis dentro do mesmo par de dígitos. Não havia sinal algum dizendo qual das duas interpretações valia. Cada programa tinha a sua regra interna, e era essa regra que decidia o resultado.

É essa prática antiga que serve de ponto de partida para pensar nos agentes de IA. O que se aproxima não é a técnica, que é completamente diferente entre dois dígitos de ano e um modelo de linguagem. O que se aproxima é a confiança depositada em texto ou em dado que vem de fora do programa e que o sistema trata como se fosse legítimo.

Fonte: <https://www.gao.gov/assets/aimd-00-125.pdf>

## Os números da auditoria: 21% e 99,9%

A GAO é o escritório de auditoria do Congresso americano, e a responsabilidade dela é verificar como o governo está lidando com um problema. No caso do ano 2000, o recorte dos números que aparecem por aí são os sistemas críticos à missão dos 24 principais departamentos e órgãos federais dos Estados Unidos. É um recorte importante de entender antes de repetir qualquer percentual.

Os percentuais não vieram de uma medição de todos os computadores do país. Vieram do próprio OMB, o escritório que coordena o orçamento federal, e refletem a conformidade declarada pelos próprios órgãos. Declarei não é a mesma coisa que auditado: cada órgão dizia o quanto já tinha tratado os seus sistemas críticos, e a auditoria registrou essa evolução.

Ainda assim, a curva conta uma história clara sobre o que mobilização com prazo faz. Em maio de 1997, a conformidade declarada estava em 21%. Em dezembro de 1999, um mês antes da virada, ia a 99,9%.

- 21% (maio de 1997): conformidade declarada dos sistemas críticos à missão dos 24 principais departamentos e órgãos federais dos EUA. Significa que, mais de dois anos e meio antes da virada, a maior parte desses sistemas ainda não era tida como tratada. Fonte do número: o próprio OMB, conforme o relatório da GAO.
- 99,9% (dezembro de 1999): o mesmo indicador, um mês antes da virada. Mostra o efeito de ter um prazo público e obrigatório, e de uma auditoria acompanhando o progresso órgão por órgão.
- 24: o número de principais departamentos e órgãos federais americanos incluídos no recorte. Não é o total de computadores dos Estados Unidos nem do mundo, e nada se conclui sobre outros países a partir dele.
- 00 lido como 1900: nos sistemas afetados, era a interpretação possível do ano, porque 1900 e 2000 ficavam indistinguíveis nos dois dígitos guardados. Não é o que todos os sistemas faziam: cada programa tinha a sua regra.

Fonte: <https://www.gao.gov/assets/aimd-00-290.pdf>

## O exemplo do risco: idade negativa em sistema de benefícios

O relatório da GAO traz um exemplo do que podia acontecer, e é importante ler isso como exemplo do risco, não como um erro contado e confirmado em produção. O caso descrito é o de um sistema de benefícios: alguém nascido em 1925 completaria 75 anos em 2000, e o sistema poderia calcular a idade de forma errada, chegando a um valor negativo, caso interpretasse o ano como 1900 em vez de 2000.

O exemplo é útil porque mostra a natureza do problema: não era um erro que aparecia igual em todo lugar. Um sistema de benefícios, um sistema de cobrança e um sistema de agenda podiam tratar o mesmo par de dígitos de maneiras diferentes e produzir resultados diferentes. Por isso a revisão teve de ser feita sistema por sistema, e não de uma vez só.

Para quem opera qualquer sistema hoje, a lição é de método: você não descobre o comportamento de um componente lendo a especificação. Você descobre testando o caso-limite. Em um agente de IA, o caso-limite é o pedido que chega embutido num texto que o agente leu.

Fonte: <https://www.gao.gov/assets/aimd-00-125.pdf>

## O que segurou a virada: inventário, testes, coordenação e contingência

Vale listar o que tornou esse risco administrável, porque cada item dessa lista reaparece, com outro nome, na rotina de quem opera agentes de IA. Primeiro ponto: era um padrão que dava para caçar linha por linha em cada sistema.

O trabalho incluiu inventário de sistemas, análise, testes de datas e mapeamento das aplicações dependentes. O inventário é o passo que vem antes de qualquer correção, e ele existe por um motivo simples: ninguém corrige o que não sabe que existe. Só depois de saber quais sistemas existiam deu para decidir o que revisar.

Somaram-se a isso coordenação entre órgãos, plano de contingência e a data marcada no calendário. A coordenação resolveu um problema que nenhuma equipe resolve sozinha: quando milhares de sistemas trocam dados entre si, corrigir o seu não basta, é preciso que o outro também esteja corrigido. O plano de contingência foi o reconhecimento de que parte ia falhar e que era preciso saber o que fazer quando falhasse.

- Inventário de sistemas: Levantar o que existe antes de tentar corrigir. Sem essa lista, o trabalho de correção cobre só o que está documentado.
- Análise e testes de datas: Verificar o comportamento de cada sistema no caso-limite, não confiar na documentação, que era incompleta.
- Mapeamento de aplicações dependentes: Identificar quais sistemas dependiam de outros, porque um só corrigido não resolve dependência.
- Coordenação entre órgãos: Alinhar prazos e critérios, já que os sistemas trocam dados entre si.
- Plano de contingência: Prever o que fazer quando algo falhar na virada, em vez de assumir que tudo seria corrigido.

Fonte: <https://www.gao.gov/assets/aimd-00-290.pdf>

## O risco de hoje: o texto lido não vira autorização

O salto para o presente, e a comparação é de princípio, não de técnica. Um agente recebe uma ordem, consulta as ferramentas e as permissões que tem, e executa a tarefa sozinho. A OWASP chama o risco central desse arranjo de injeção de prompt, catalogado como LLM01:2025 na lista de riscos de aplicações com modelos de linguagem: conteúdo não confiável pode alterar o comportamento esperado da aplicação.

O mecanismo é conceitualmente simples. Um agente precisa ler coisas que não escreveu: e-mails, páginas, documentos, respostas de outras ferramentas. Ele não tem um canal separado e verificável para saber o que é instrução legítima do dono e o que é texto qualquer que apareceu no meio da leitura. Para o sistema, aquilo que chegou é conteúdo, e o que ele faz com esse conteúdo depende de como a aplicação foi construída.

É preciso uma ressalva que evita dois excessos. Não é toda influência que vira ataque: quando você pede que o agente leia um documento e faça um resumo, a leitura influenciou o resultado exatamente como esperado. O ataque existe quando conteúdo de origem não confiável muda a ação que o agente toma, sobretudo se essa ação passa por permissões amplas. A lição prática é separar o que ele leu das autorizações com que ele age: ler é uma coisa, executar é outra, e a permissão para executar precisa estar do lado de quem executa.

Fonte: <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>

## Quando isso aparece em produto real: a nota 9,3 e o que ela não prova

![Microsoft 365 Copilot: CVE-2025-32711, nota 9,3 de 10 (CVSS base): gravidade potencial](figuras/07-quando-isso-aparece-em-produto-real-a-no.png)

_Microsoft 365 Copilot: CVE-2025-32711, nota 9,3 de 10 (CVSS base): gravidade potencial_

Esse tipo de risco não fica restrito a pesquisa. A Microsoft registrou a CVE-2025-32711 como vulnerabilidade de divulgação de informações no Microsoft 365 Copilot, publicada em 11/06/2025, classificada como crítica, com nota de gravidade 9,3 de 10 na escala CVSS base. É um caso real, num produto de prateleira, o que serve para lembrar que a questão não é teórica.

Agora é preciso ler o número corretamente, porque nota de gravidade é a coisa mais mal interpretada em segurança. A nota mede gravidade potencial da vulnerabilidade. Ela não prova ataque consumado, não mede prejuízo e não diz nada sobre a configuração de acesso de quem usa o produto. O registro consultado informa exploração conhecida como ausente, ou seja, não há indicação de que alguém tenha usado a falha dessa maneira. Não dá para transformar 9,3 em catástrofe acontecida.

O que se tira daí é prático e cabe no seu dia: acompanhe os comunicados de segurança do fornecedor que você usa e confirme se existe correção aplicável ao seu caso. Um número alto é um sinal de que vale olhar a configuração e as permissões do seu ambiente, não um motivo para pânico.

- CVE-2025-32711: Identificador público da vulnerabilidade registrada pela Microsoft, útil para localizar o aviso específico no guia de correções.
- 11/06/2025: data de publicação do registro, e não a data de um ataque.
- 9,3 de 10 (CVSS base): nota de gravidade potencial. Compara o quão sério o defeito pode ser, não o que aconteceu.
- Classificação crítica: O rótulo de gravidade atribuído no registro oficial.
- Exploração conhecida: Ausente no registro consultado. O que significa que a falha foi registrada sem indicação de uso malicioso conhecido.

Fonte: <https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability/CVE-2025-32711>

## O relato da Anthropic: mais autonomia pede mais supervisão

Há também o relato que a própria Anthropic publicou. A empresa diz ter detectado atividade suspeita em meados de setembro de 2025 e a atribui, com alta confiança, a um grupo patrocinado pelo Estado chinês. É importante manter o recorte: isso é a avaliação da empresa sobre o que ela observou no ambiente dela, não uma confirmação independente e não uma medição do que acontece no mundo.

Esse recorte importa porque muda o que você pode concluir. O relato sustenta a existência de um episódio concreto que a empresa investigate e descreveu. Ele não sustenta uma taxa geral de ataque a agentes de IA, nem serve como base para dizer o que acontece com a sua configuração específica.

A lição é defensiva e é a mesma que a lista da OWASP aponta: mais autonomia exige monitoramento, limites de permissão e supervisão que acompanhem o ritmo. Quanto mais um sistema executa sem aprovação passo a passo, mais dependente ele fica de registro do que fez e de alguém que confira os registros. Autonomia sem observabilidade é autonomia não verificada, portanto não pode ser considerada segura.

Fonte: <https://www.anthropic.com/news/disrupting-AI-espionage>

## Onde o paralelo com 1999 quebra

O paralelo com 1999 se quebra em um ponto central, e é bom nomeá-lo para não levar a metáfora longe demais. A analogia promete que qualquer e-mail pode ser o primeiro de janeiro. Isso é metáfora, não prova de que qualquer frase provoca um incidente. Tratar metáfora como previsão leva a duas atitudes ruins: pânico com mensagem recebida, e descrença quando nenhum incidente aparece.

Na prática, o risco de um agente depende do contexto, dos acessos que ele recebeu e das integrações ligadas nele. Um agente sem acesso a nada valioso tem pouco o que perder. O mesmo agente com caixa de entrada, pasta compartilhada e permissão de escrita tem um raio de dano muito maior diante da mesma leitura. É por isso que a variável de controle está do seu lado: o que você conecta e o que você libera.

A segunda quebra é o prazo. Não existe um dia único em que o risco se concentra, então não existe a sensação de que depois da virada passou. O conteúdo externo precisa ser tratado como não confiável todo dia, e os controles precisam ser contínuos, não pontuais. A substituição é direta: no lugar da véspera marcada, entra rotina.

Fonte: <https://genai.owasp.org/llmrisk/llm01-prompt-injection/>

## Zero-day: o que o termo define de verdade

Um termo que vai aparecer muito nos avisos de segurança é zero-day. O NIST, National Institute of Standards and Technology, define ataque zero-day como a exploração de uma vulnerabilidade antes desconhecida de hardware, firmware ou software. A palavra também serve para a vulnerabilidade em si, e não só para o ataque.

O detalhe que confunde é que zero-day não é sinônimo de sem correção. O que define o termo é o desconhecimento anterior: a falha era ignorada por quem a descobre e, por isso, não havia defesa preparada. Ausência de correção pode acontecer em qualquer falha, inclusive numa que já é pública há meses. Desconhecimento e falta de patch se parecem no dia a dia, mas não são definições intercambiáveis.

É por isso que a palavra gruda em aviso de segurança e não em novidade de produto. Quando você lê zero-day num comunicado, a informação relevante é que existe uma falha que estava sendo explorada ou podia ser explorada sem que ninguém soubesse, e que a reação esperada é verificar se há correção aplicável ao seu caso. Não é um selo de gravidade nem um indicador de que o seu ambiente foi alvo.

Fonte: <https://csrc.nist.gov/glossary/term/zero_day_attack>

## A rotina de fornecedor: onde olhar e o que não esperar

A recomendação prática é curta e executável: acompanhe os comunicados de segurança do fornecedor que você usa e confirme se existe correção aplicável ao seu caso. No caso da Microsoft, o Security Update Guide em msrc.microsoft.com/update-guide é o lugar onde os avisos e a mitigação são listados, e é ali que você localiza o aviso específico da CVE que te interessa. A página do produto, em microsoft.com/en-us/microsoft-365/copilot, descreve o que o Copilot faz; ela não substitui o aviso específico da vulnerabilidade.

A distinção parece burocrática e não é. Se você acompanhar só a página do produto, você vai saber o que ele promete, não o que está quebrado. Se você acompanhar só o guia de correções, você vê falhas de todo o portfólio e precisa filtrar o que se aplica ao seu ambiente. As duas fontes respondem perguntas diferentes, e a resposta correta para o seu caso vem da combinação das duas.

Um segundo cuidado é sobre painel tudo verde. Não dá para depender do painel de segurança da sua ferramenta como se ele fosse uma foto completa do ambiente, porque ele mostra só o que a ferramenta sabe medir. O que a ferramenta não enxerga, por permissão, por integração ou por escopo, não aparece como alerta. O painel é insumo, não veredito.

Sobre anúncio de recurso, vale o mesmo rigor. No Ignite 2026, a Microsoft anunciou no Book of News atualizações na visão geral de inteligência de ameaças e nos artigos de análise de ameaças, com um novo widget de zero-day e uma visão de ameaças recentes, que destacam pesquisa de zero-day e ameaças emergentes da Microsoft Security Research. Os itens aparecem no texto em tempo futuro, o que os torna anúncio, não função entregue. Ao ler esse tipo de comunicado, confira três coisas: se está em prévia ou em disponibilidade geral, a qual produto pertence e em que endereço oficial ele está descrito.

- Msrc.microsoft.com/update-guide: Security Update Guide, onde os avisos de segurança e a mitigação são listados. Use para checar se uma CVE específica já tem correção publicada.
- Microsoft.com/en-us/microsoft-365/copilot: página oficial do Microsoft 365 Copilot. Serve para entender o produto, não substitui o aviso específico.
- News.microsoft.com/events/ignite/2026/book-of-news/: Book of News do Ignite 2026, com artigos atualizados de threat intelligence overview e threat analytics.
- Threat intelligence overview e threat analytics: os artigos em que o widget de zero-day e a visão de latest-threats são anunciados, ainda em tempo futuro no documento.

Fonte: <https://msrc.microsoft.com/update-guide>

## Rotina de acessos: a lista de permissões é o seu inventário

Começa pelo acesso, e há um paralelo direto com 1999 que aqui funciona bem: no bug do milênio o trabalho começou pelo inventário, porque ninguém corrige o que não sabe que existe. Com agentes, a lista de ferramentas e permissões é esse inventário. Enquanto você não sabe o que o agente pode tocar, qualquer decisão sobre o que confiar é chute.

Recomendamos inventariar as funções do agente e limitar as permissões ao mínimo que a tarefa pede. Trata-se de uma orientação específica para agentes, distinta de qualquer exigência histórica do bug do milênio, e vale manter as duas coisas separadas quando você explicar o assunto para alguém.

Na prática, a revisão é sobre ociosidade. Integrações ligadas uma vez e esquecidas continuam com token válido. Caixas de entrada antigas conectadas por conveniência continuam oferecendo leitura. Pastas compartilhadas liberadas para um projeto que terminou continuam sendo caminho. Cada um desses itens amplia o que um conteúdo lido pode resultar em ação, e nenhum deles está sendo usado no dia a dia. Permissão mínima é higiene de quem opera sistema sério, e o custo de cortá-la é quase nulo: se a tarefa precisar daquele acesso, você libera quando precisar.

- Inventarie as funções que o seu agente executa hoje: leitura de e-mail, escrita em arquivos, acesso a pastas, chamadas a serviços externos.
- Para cada função, verifique qual permissão ela usa e se essa permissão é a mínima que a tarefa pede.
- Revise as integrações antigas, priorizando as que você não lembra de ter ligado.
- Revogue acessos ociosos: Conta velha, pasta compartilhada, integração de projeto encerrado.
- Guarde a lista do que você cortou, para conseguir reverter com clareza se alguma tarefa futura precisar do acesso.

Fonte: <https://genai.owasp.org/llmrisk/llm062025-excessive-agency/>

## Rotina de supervisão: confirmação humana para mudanças

Depois do acesso vem a supervisão, e ela começa com uma separação simples: o que o agente apenas lê, versus o que ele mexe em alguma coisa. Leitura errada produz resposta ruim. Escrita errada produz dano que precisa ser desfeito. São dois níveis de consequência e merecem dois níveis de controle.

Recomendamos que a autorização esteja no sistema que executa a ação, com a regra que segura o agente fora do modelo. Essa é a parte tecnicamente mais importante de toda a rotina: se a decisão de permitir passa a depender do texto que o próprio agente leu, o controle caiu no mesmo lugar do risco. Uma instrução escrita dentro do conteúdo lido não pode ter autoridade para liberar uma ação.

Na prática isso se traduz em exigir confirmação humana para apagar, sobrescrever, publicar ou enviar algo em seu nome, e em tratar como alto impacto também as ações privilegiadas ou irreversíveis. Sobre registros, recomendamos manter trilhas de auditoria protegidas e registrar os fatos que importam para investigar, não copiar todo e-mail indiscriminadamente. Proteção importa pelo mesmo motivo do registro: um log que o próprio agente pode editar não é evidência. O pedido que ele acabou de ler não pode ser o seu fiscal.

- Separe as tarefas em leitura e em escrita, e aplique controle mais forte ao grupo de escrita.
- Mantenha a autorização no sistema que executa a ação, fora do modelo, para que o conteúdo lido não possa liberar nada.
- Exija confirmação humana antes de apagar, sobrescrever, publicar ou enviar algo em seu nome.
- Trate como alto impacto qualquer ação privilegiada ou irreversível, mesmo que o pedido pareça rotina.
- Proteja as trilhas de auditoria contra edição pelo próprio agente.
- Registre os fatos relevantes para investigação, sem copiar conteúdo sensível que não é necessário.

Fonte: <https://genai.owasp.org/llmrisk/llm062025-excessive-agency/>

## A rotina em quatro pontos, com o calendário

Juntando as peças, a rotina tem quatro pontos: acessos, supervisão, validação e agenda. Cada um deles já foi explicado acima, e a ordem importa porque o inventário vem antes de qualquer decisão sobre o que confiar.

Sobre a frequência, é preciso ser honesto: 30 dias é uma sugestão editorial para revisão periódica de acessos neste canal, não um prazo de segurança universal e não substituto de alertas e correções imediatas. Os controles de confirmação humana, controle independente do modelo e monitoramento são contínuos, não mensais. O que o ciclo de 30 dias cobre é a revisão de permissões e do que os agentes leram e alteraram.

- Dia 1: Abra a lista de ferramentas e permissões do seu agente e anote tudo o que ele pode tocar hoje, sem cortar nada ainda. Resultado esperado: uma lista completa, mesmo com itens que você não lembra de ter ligado.
- Dia 2: Para cada item da lista, decida se a tarefa atual ainda precisa daquilo. Corte o que ele não usa e revogue as integrações ociosas. Resultado esperado: menos acessos do que você tinha, e nenhum acesso cortado por engano.
- Dia 3: Marque quais ações exigem confirmação humana sua, priorizando apagar, sobrescrever, publicar e enviar. Resultado esperado: uma regra clara e aplicada no sistema que executa a ação, não no prompt.
- Dia 4: Confirme que a validação e a autorização não dependem do próprio modelo e que as trilhas de auditoria estão protegidas contra edição pelo agente.
- Dia 5: Verifique nos comunicados do seu fornecedor se há aviso de segurança com correção aplicável ao seu caso.
- Dia 30: Repita o ciclo do Dia 1 ao Dia 5 e revise o que os agentes leram e o que eles alteraram no período. Resultado esperado: você consegue reconstruir o que aconteceu, porque existe registro.

Fonte: <https://genai.owasp.org/llmrisk/llm062025-excessive-agency/>

## Erros comuns e o que conferir antes de confiar

Os erros mais caros aqui são de leitura, não de operação. Eles fazem você tomar decisão errada com base em um número ou num anúncio lido depressa. A lista abaixo reúne os pontos em que a interpretação se perde.

Vale repetir o que é fato e o que é hipótese. Fato: a GAO registra percentuais de conformidade declarada para os sistemas críticos dos 24 principais órgãos federais dos EUA, com número informado pelo OMB; a Microsoft registrou a CVE-2025-32711 como vulnerabilidade de divulgação de informações do Microsoft 365 Copilot, crítica, CVSS base 9,3, publicada em 11/06/2025, com exploração conhecida indicada como ausente; a Anthropic relata atividade suspeita de meados de setembro de 2025 atribuída com alta confiança a um grupo patrocinado pelo Estado chinês; a OWASP cataloga injeção de prompt como LLM01:2025 e recomenda limitação de permissões e autorização fora do modelo; o NIST define ataque zero-day como exploração de vulnerabilidade antes desconhecida. Hipótese: a comparação entre o risco do ano 2000 e o risco de agentes de IA, que é de princípio e não de técnica.

- Tratar 21% e 99,9% como se fossem a medição de todos os computadores do país: são dados informados pelo OMB sobre os sistemas críticos à missão dos 24 principais departamentos e órgãos federais dos EUA, e reflectem conformidade declarada.
- Dizer que o erro de idade aconteceu efetivamente: o caso de alguém nascido em 1925 é um exemplo hipotético do risco trazido pelo relatório da GAO.
- Achar que o padrão de dois dígitos era fácil de localizar: a GAO registra linguagens e sistemas variados com documentação incompleta, o que exigiu análise, testes de datas e mapeamento de aplicações dependentes.
- Transformar a nota 9,3 em ataque consumado ou em prejuízo: a nota mede gravidade potencial, e o registro consultado informa exploração conhecida como ausente.
- Atribuir o widget de zero-day ao Copilot ou tratá-lo como função entregue: o item foi anunciado no Book of News do Ignite 2026, nas atualizações de inteligência de ameaças, em texto em tempo futuro.
- Ler qualquer frase como um possível incidente: a ideia de que qualquer e-mail pode ser o primeiro de janeiro é metáfora; o risco depende do contexto, das permissões e das integrações.
- Usar zero-day como sinônimo de sem correção: o que define o termo, na definição do NIST, é o desconhecimento anterior da vulnerabilidade.
- Confundir recomendação para agentes com exigência histórica do bug do milênio: a limitação de permissões vem da OWASP para agentes, e o inventário do ano 2000 foi uma necessidade de outro contexto.
- Confiar em painel tudo verde: Ele mostra só o que a ferramenta sabe medir, não o estado completo do seu ambiente.
- Tratar 30 dias como prazo de segurança universal: é o ritmo sugerido por este canal para revisão, não substituto de alerta e correção imediatos, e não garante prevenção de incidentes.

Fonte: <https://www.gao.gov/assets/aimd-00-290.pdf>

## Glossário

- Agente de IA: Programa que recebe uma ordem, consulta as ferramentas e as permissões que tem e executa a tarefa sozinho, sem aprovação passo a passo.
- Injeção de prompt (LLM01:2025): risco catalogado pela OWASP em que conteúdo não confiável pode alterar o comportamento esperado de uma aplicação com modelo de linguagem.
- Excessive Agency (LLM06:2025): risco catalogado pela OWASP ligado a agente com permissões e funções além do necessário para a tarefa.
- Zero-day: Termo definido pelo NIST como exploração de vulnerabilidade antes desconhecida de hardware, firmware ou software; também usado para a vulnerabilidade em si.
- CVSS: Escala de nota de gravidade que a Microsoft usa nos registros de vulnerabilidade; a CVE-2025-32711 recebeu CVSS base 9,3.
- CVE: Identificador público de uma vulnerabilidade específica, usado para localizar o aviso oficial correspondente.
- GAO: Government Accountability Office, o escritório de auditoria do Congresso americano.
- OMB: Escritório do governo federal dos EUA que informou os percentuais de conformidade registrados pela GAO sobre os sistemas críticos.
- Threat intelligence: Conjunto de informações sobre ameaças; no Book of News do Ignite 2026, a Microsoft anuncia um novo widget de zero-day.
- Prévia (preview): Capacidade anunciada e disponível em versão experimental, sem disponibilidade geral declarada.
- Trilha de auditoria (log): Registro do que foi feito, usado para reconstruir o que aconteceu; precisa ser protegido contra edição pelo próprio agente.
- Permissão mínima: Princípio de liberar apenas o acesso que a tarefa pede, recomendado pela OWASP para agentes.

Fonte: <https://csrc.nist.gov/glossary/term/zero_day_attack>

## Para onde ir depois

O que a comparação ensina é que o trabalho não foi resolvido pela data no calendário. A GAO aponta liderança e coordenação, testes e contingência, e registra que parte dos problemas de ano 2000 foi mitigada. Com agentes não existe véspera marcada, existe rotina, e essa rotina começa por uma ação concreta.

Abra hoje a lista de ferramentas e permissões do seu agente e corte o que ele não usa. Depois marque um dia para revisar o que foi lido e o que foi alterado. Trinta dias é o ritmo deste canal, não uma garantia de proteção, e é um preparo que continua valendo quando o próximo modelo sair.

Depois da revisão de acessos, os próximos passos naturais são os que já aparecem nesta apostila: confirmar que a autorização e a validação ficam fora do modelo, exigir confirmação humana para apagar, sobrescrever, publicar e enviar, proteger as trilhas de auditoria e incluir o alerta de segurança do seu fornecedor na mesma agenda de revisão.

- Passo 1, hoje: Listar tudo o que o seu agente pode tocar e revogar o que ele não usa.
- Passo 2, esta semana: Definir quais ações exigem confirmação humana e conferir onde essa regra está implementada.
- Passo 3, esta semana: Verificar no Security Update Guide do seu fornecedor se existe correção aplicável ao seu caso.
- Passo 4, a cada 30 dias: Revisar acessos, o que foi lido e o que foi alterado.

Fonte: <https://www.gao.gov/assets/aimd-00-290.pdf>

## Além do vídeo

- A GAO registra que parte dos problemas de ano 2000 foi mitigada, o que aparece apenas como menção rápida no fechamento.
- O recorte de 24 principais departamentos e órgãos federais dos EUA vem de dado informado pelo próprio OMB, e não de uma medição dos computadores do país.
- A CVE-2025-32711 foi publicada em 11/06/2025 e classificada como vulnerabilidade de divulgação de informações no Microsoft 365 Copilot.
- O widget de zero-day e a visão de latest-threats são anunciados nos artigos de threat intelligence overview e threat analytics do Book of News do Ignite 2026.
- O texto do Book of News formula o item em tempo futuro, o que confirma que se trata de anúncio e não de recurso entregue.
- A OWASP mantém um catálogo numerado de riscos para aplicações com modelos de linguagem, com LLM01:2025 para injeção de prompt e LLM06:2025 para agência excessiva.
- A recomendação de registrar fatos relevantes para investigação inclui não copiar conteúdo sensível desnecessariamente.
- A proteção das trilhas de auditoria contra edição pelo próprio agente é condição para que o registro sirva como evidência.
- A distinção entre desconhecimento anterior e ausência de correção aparece como ponto conceitual próprio.
- A confirmação humana deve cobrir também ações privilegiadas ou irreversíveis, além das quatro ações citadas.
- Os controles contínuos de monitoramento e validação independente do modelo não são substituídos pelo ciclo mensal de revisão.
- A página oficial do Microsoft 365 Copilot descreve o produto, mas não substitui o aviso específico de vulnerabilidade.
