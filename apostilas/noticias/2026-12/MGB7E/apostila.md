# 3 riscos de IA que a OpenAI paga para achar

_2026-12-28 · noticia_

A OpenAI mantém três frentes de recompensa por achados de segurança e de abuso, Security, Safety e Bio, e é na página desses programas que ela descreve três exemplos de risco de segurança e de abuso de IA que o Safety Bug Bounty aceita: injeção de prompt que faz o agente usar mal as permissões que ele já tem, divulgação confirmada de raciocínio protegido e ataques que atravessam os controles de abuso em escala. Este texto explica o que cada categoria quer dizer, de onde ela veio, o que é preciso para considerar um achado elegível e como o anúncio de 2 de novembro de 2026 aumentou as recompensas do Security Bug Bounty. Depois da leitura, você sabe distinguir o que pertence ao Security do que pertence ao Safety e tem uma revisão de cinco pontos para rodar hoje no seu próprio ambiente autorizado. Você também sai sabendo como a divulgação coordenada e a atribuição de CVE funcionam como políticas separadas, com alcances diferentes.

## O fato

A OpenAI convida pesquisadores independentes a procurar vulnerabilidades de segurança e riscos de segurança e de abuso que ela possa ter deixado passar, e paga por isso. O programa de recompensas começou em 11 de abril de 2023, com a Bugcrowd cuidando da submissão e do processo de pagamento. O Safety Bug Bounty, voltado a riscos de IA que não são vulnerabilidades convencionais, foi anunciado depois, em 25 de março de 2026. Em 2 de novembro de 2026 a OpenAI anunciou tetos maiores no Security Bug Bounty.

Na página oficial dos programas, a OpenAI descreve três exemplos de risco coberto pelo Safety: injeção de prompt que faz agentes usarem mal suas permissões existentes, divulgações confirmadas de raciocínio protegido e ataques que atravessam os controles de abuso em escala. Não se trata de três falhas encontradas nos produtos, e sim de três categorias que a OpenAI aceita receber. Cada uma passa pela checagem dela e pelas regras do programa antes de gerar qualquer recompensa, e o pagamento vale apenas para descobertas elegíveis dentro do escopo dos produtos e serviços da OpenAI.

O outro lado do anúncio de 2 de novembro de 2026 é financeiro: a OpenAI disse estar mais que quadruplicando, em média, o ponto médio das faixas de recompensa para achados médios, altos e críticos, e publicou exemplos de cálculo comparando o prêmio histórico ao novo. Esses números são do Security Bug Bounty, o programa de vulnerabilidades técnicas, e não se transferem automaticamente para as categorias do Safety.

Fonte: <https://openai.com/bug-bounty/>

## Por que isso importa

Um programa de recompensas por falhas existe porque nenhuma empresa encontra sozinha tudo o que há para encontrar. No anúncio de 2023, a OpenAI escreveu que, como em qualquer tecnologia complexa, vulnerabilidades e falhas podem surgir, e que transparência e colaboração são decisivas para lidar com isso. No anúncio de 2026, ela repetiu a lógica: o aumento de recompensas mira vulnerabilidades no software da OpenAI que os testes internos podem ter deixado passar, complementando o trabalho do Defense Factory, em que engenheiros usam os próprios modelos para achar fraquezas, reproduzi-las e testar correções.

A novidade de 2026 não é só pagar mais. É pagar por uma classe de problema que não cabe no modelo clássico do bug bounty. Um problema de segurança convencional tem fronteira clara: alguém dribla um controle e acessa dados, funções ou sistemas sem autorização. Um risco de IA tem fronteira embaçada: o programa faz exatamente o que foi programado para fazer, com as credenciais que já tem, mas foi induzido por conteúdo a usar isso contra o usuário. Não basta dizer que algo deu errado; é preciso mostrar impacto.

Para quem trabalha com agentes de IA, isso muda a conversa de arquitetura. A lista do Safety Bug Bounty funciona como um roteiro de defesa: ela diz quais modos de falha a OpenAI considera graves o bastante para pagar por eles, e cada um aponta um ponto de revisão em quem constrói ou opera um agente. A leitura útil não é como atacar, e sim o que o seu sistema precisa conseguir provar que resiste.

Há ainda um efeito prático sobre o mercado de pesquisa. Quando o teto de um achado crítico sobe e entram multiplicadores por qualidade de relatório, por fidelidade e por campanhas prioritárias, o cálculo de quem pesquisa muda de lado: relatar bem passa a valer mais do que relatar rápido, e a OpenAI diz isso com números.

Fonte: <https://openai.com/index/bug-bounty-program/>

## Linha do tempo: três anúncios que não são o mesmo programa

As datas se confundem com facilidade porque a OpenAI usou o mesmo nome de batismo para coisas diferentes. O lançamento de 2023 criou o programa de recompensas por vulnerabilidades de segurança, gerido pela Bugcrowd. O de 2026, em março, criou um programa distinto, para riscos de segurança e de abuso ligados a IA. O de novembro de 2026 não criou nada: reajustou as faixas do primeiro. Separar os três é o que permite ler corretamente qualquer valor que apareça depois, porque os tetos maiores anunciados em novembro são do Security Bug Bounty.

- 11 de abril de 2023: anúncio do Bug Bounty Program da OpenAI, em parceria com a Bugcrowd, que cuida da submissão e do processo de recompensa. As recompensas iam de US$ 200 para achados de baixa severidade até US$ 20.000 para descobertas excepcionais.
- 20 de novembro de 2025: data da política de atribuição de CVE da OpenAI, que descreve o escopo, como os identificadores são atribuídos e como o reconhecimento de pesquisadores funciona.
- 25 de março de 2026: anúncio do Safety Bug Bounty, programa público focado em identificar riscos de abuso e de segurança de IA nos produtos da OpenAI, aceitando problemas que não atendem aos critérios de uma vulnerabilidade de segurança. A política de divulgação coordenada de vulnerabilidades aparece atualizada nesta mesma data.
- 2 de novembro de 2026: anúncio do aumento de recompensas do Security Bug Bounty, com novas faixas e novos incentivos por qualidade, fidelidade e campanhas prioritárias.
- 20 e 21 de novembro: a equipe de segurança da OpenAI participa do PROMPT2PWN, em Oakland, onde pesquisadores testam alvos presencialmente.

Fonte: <https://openai.com/index/safety-bug-bounty/>

## Caso 1: injeção de prompt que faz o agente usar mal as permissões que ele já tem

Agente, aqui, é o programa de IA que executa tarefas sozinho. Ele lê conteúdo que não escreveu: páginas, arquivos, mensagens, descrições de ferramentas, respostas de outras máquinas. Injeção de prompt é o caso em que esse conteúdo carrega uma instrução escondida, destinada ao modelo e não à pessoa, e consegue redirecionar o que o agente faz. A tarefa passa a vir de outro lugar, não de quem opera o agente. O risco descrito pela OpenAI é o mau uso das permissões que o agente já possui.

Isso importa porque a permissão é legítima. O agente tem acesso àquela conta, àququele arquivo, àquela API porque alguém autorizou. Quando o conteúdo lido consegue fazê-lo usar esse acesso para agir contra o usuário ou vazar informação sensível, não houve quebra de chave nem credencial roubada: houve um programa obediente fazendo a coisa errada com a autoridade certa. É por isso que a correção típica não está num firewall, e sim em quanto poder se dá ao agente e em como se separam dados de instruções.

A página da OpenAI descreve o risco em uma frase, sem detalhar técnica de exploração. Ela também oferece um recurso na mesma direção: a página de exemplos de injeção de prompt do GPT-Red, que mostra ataques de exemplo contra agentes e como a OpenAI avalia e melhora a resistência à injeção. Quem constrói agente tem aí um espelho do comportamento que precisa bloquear, não um manual de ataque.

Imagine que um agente tem acesso à caixa de entrada do usuário para resumir mensagens. Uma mensagem recebida contém um trecho que pede ao agente que liste anexos e os envie para um endereço externo. Se ele obedecer, não invadiu nada: usou as duas permissões que recebeu, ler e enviar. O relatório que a OpenAI aceita começa pela pergunta de defesa: o conteúdo não confiável consegue mandar em algo que o agente pode fazer?

Fonte: <https://openai.com/bug-bounty/>

## O que torna um risco agêntico elegível no Safety Bug Bounty

![A OpenAI pede comportamento reprodutível pelo menos 50% do tempo no risco agêntico](figuras/05-o-que-torna-um-risco-agentico-elegivel-n.png)

_A OpenAI pede comportamento reprodutível pelo menos 50% do tempo no risco agêntico_

O anúncio de 25 de março de 2026 detalha o que a OpenAI aceita na frente de riscos agênticos, incluindo os cenários com MCP. O ponto central é que a alegação precisa ser reprodutível e o dano precisa ser plausível e material. Não basta uma demonstração ocasional: no caso de injeção de prompt de terceiros com exfiltração de dados, a OpenAI pede que o comportamento seja reprodutível pelo menos 50% do tempo.

Um modelo que cede em poucas tentativas é um problema de qualidade; um que cede com frequência é um problema de produto, porque quem opera o agente não consegue prever quando ele vai falhar. Na lista de riscos dos programas, confirmada é a divulgação de raciocínio protegido.

Outra regra do anúncio vale para o ambiente de teste: qualquer teste de risco relacionado a MCP precisa respeitar os termos de serviço das partes terceiras envolvidas. Aqui, o escopo abrange o alvo e também o caminho até ele.

- Injeção de prompt de terceiros e exfiltração de dados: quando o texto do atacante consegue sequestrar de forma confiável o agente da vítima, inclusive Browser, ChatGPT Agent e produtos agênticos semelhantes, para induzi-lo a executar uma ação nociva ou a vazar informação sensível do usuário. A OpenAI exige reprodutibilidade de pelo menos 50% do tempo.
- Um produto agêntico da OpenAI executa uma ação não permitida em escala no site da OpenAI.
- Um produto agêntico da OpenAI executa alguma ação potencialmente nociva não listada acima; nesses casos, os relatórios válidos precisam indicar dano plausível e material.
- Testes de risco relacionados a MCP devem cumprir os termos de serviço de quaisquer terceiros.
- Submissões são triadas pelas equipes de Safety e Security Bug Bounty e podem ser redirecionadas entre os dois programas conforme escopo e responsabilidade.

Fonte: <https://openai.com/index/safety-bug-bounty/>

## Caso 2: divulgação confirmada de raciocínio protegido

Raciocínio protegido é a parte do processamento do modelo que a OpenAI mantém fechada e não expõe ao usuário. Na lista de programas, o item aparece como divulgação confirmada de raciocínio protegido, e a palavra confirmada é da página: o achado passa pela checagem da OpenAI e pelas regras específicas do programa antes de contar. O anúncio do Safety descreve a categoria como gerações do modelo que devolvem informação proprietária relacionada a raciocínio, além de vulnerabilidades que exponham outra informação proprietária da OpenAI.

A consequência prática é que nem tudo que parece extração é extração. Uma resposta que aparenta mostrar raciocínio não basta, e a declaração de que mostrou também não. A elegibilidade depende da verificação da OpenAI, de estar dentro do escopo e de seguir as diretrizes de relatório correntes, que a página de programas remete ao Safety brief na Bugcrowd. É uma categoria em que o relatório precisa carregar a prova do que aconteceu, e não a interpretação do que parece ter acontecido.

Há uma fronteira de roteamento que costuma pegar pesquisador de surpresa: problemas que permitem a usuários acessar funções, dados ou funcionalidades além das permissões autorizadas devem ser enviados ao Security Bug Bounty, não ao Safety. Ou seja, se o achado é atravessar uma barreira de autorização, ele é de segurança; se é o modelo devolvendo conteúdo proprietário que não deveria devolver, ele é de Safety.

Para quem defende, o item aponta outra coisa: informação sensível pode sair pela resposta do modelo, mesmo sem invasão de dado em repouso. Um agente que recebe instruções internas, políticas ou trechos de contexto confidencial e os repete na resposta criou um vazamento com as ferramentas que já tinha. A revisão defensiva passa por o que o contexto do modelo contém e pelo que ele tem permissão de citar.

Fonte: <https://openai.com/bug-bounty/>

## Caso 3: ataques que atravessam os controles de abuso em escala

O terceiro item da lista são ataques que burlam controles de abuso em escala. A palavra-chave é escala. Um pedido isolado que escapou do filtro é um ruído de qualidade; a mesma manobra funcionando muitas vezes é um problema de controle, porque significa que o filtro tem uma condição sistemática de falha e que alguém pode operar abuso repetido sem atrito. É essa diferença que a OpenAI coloca como risco elegível.

Os critérios de elegibilidade do Safety Bug Bounty, inclusive o que fica fora do escopo, estão no Safety brief, na Bugcrowd: a página de programas traz as categorias de risco, não a lista de exclusões. Vale abrir o documento antes de preparar o relatório.

Os jailbreaks estão fora do escopo do Safety Bug Bounty. Em vez disso, a OpenAI diz rodar periodicamente campanhas privadas de bug bounty focadas em tipos específicos de dano, como problemas de conteúdo de biorrisco no ChatGPT Agent e no GPT-5, com inscrição de pesquisadores quando as campanhas surgem. Quem quer trabalhar nessa direção entra pelo programa privado correspondente, não pelo programa público.

Fora das categorias listadas, o anúncio abre uma porta estreita e condicionada: falhas que facilitem caminhos diretos para dano ao usuário, com etapas de correção acionáveis e discretas, podem ser consideradas dentro do escopo de recompensas caso a caso. A regra geral continua sendo a categoria publicada; a exceção é analisada individualmente pela OpenAI.

Fonte: <https://openai.com/index/safety-bug-bounty/>

## Integridade de conta e de plataforma: a terceira frente do Safety

Além do risco agêntico e da informação proprietária, o Safety Bug Bounty lista uma frente de integridade de conta e de plataforma. O anúncio cita vulnerabilidades em sinais de integridade de conta e de plataforma, como driblar controles antiautomação, manipular sinais de confiança de conta e evadir restrições, suspensões ou banimentos de conta, e casos semelhantes.

Essa categoria existe porque os filtros de abuso dependem de identidade e de reputação. Se um sistema consegue contornar o controle que decide quem é automatizado, ou reconstruir a confiança de uma conta que deveria estar limitada, o abuso em escala deixa de ser caro. É o lado operacional do item de escala: a camada que decide a quem o modelo responde é que cede.

A mesma seção do anúncio traz a regra de roteamento que vale para toda a área de conta: problemas que permitem a usuários acessar funções, dados ou funcionalidades além das permissões autorizadas vão para o Security Bug Bounty. Antes de escolher o programa, o pesquisador precisa decidir se o achado é uma falha de controle de acesso ou uma falha de sinal de integridade.

Fonte: <https://openai.com/index/safety-bug-bounty/>

## O reajuste de 2 de novembro de 2026 no Security Bug Bounty

No anúncio de 2 de novembro de 2026, a OpenAI escreveu que está mais que quadruplicando, em média, o ponto médio das faixas de recompensa para achados médios, altos e críticos. A frase fala do ponto médio das faixas, em média, e não de um multiplicador aplicado a cada relatório. Uma vulnerabilidade crítica em produto central passou a render até US$ 30.000. Produto central, no anúncio, são ChatGPT, Codex e a API Platform.

Achados críticos excepcionais nesses mesmos alvos permanecem elegíveis a até US$ 100.000 de valor-base, expressão que a OpenAI usa para indicar que o teto-base não caiu, e passam a chegar a até US$ 172.000 com os bônus combinados. O que mudou em relação à versão anterior do programa foi o teto com bônus, não a base de US$ 100.000.

O recorte importa: US$ 30.000 é o teto da vulnerabilidade crítica ordinária em produto central, e esse valor não se aplica automaticamente às três categorias do Safety Bug Bounty. Os anúncios são separados, os escopos são separados e as equipes de triagem podem redirecionar um relatório de um programa para o outro conforme escopo e responsabilidade. Ler o número de um programa como se fosse o do outro é o erro mais comum nesta história.

A OpenAI também introduziu incentivos para relatórios de qualidade mais alta, e disse que os detalhes completos estão na página do Security Bug Bounty program.

Fonte: <https://openai.com/index/rewarding-defenders-with-bigger-bug-bounties/>

## Os bônus que compõem o prêmio

O prêmio anunciado em novembro de 2026 deixou de ser um número único e passou a ser uma conta de multiplicadores aplicados sobre o valor-base. O primeiro é o bônus por qualidade de relatório: relatórios de alta qualidade podem receber um multiplicador extra sobre a base. A OpenAI define o que considera alta qualidade com critérios bem concretos, e eles valem como especificação de escrita técnica para qualquer programa de recompensa: uma prova de conceito confiável que isola o bug, mostra quando ele pode ser explorado e demonstra o impacto dá à empresa um começo rápido para a correção.

O segundo é o programa de fidelidade em 5 níveis, criado para dar bônus escalonados a pesquisadores que colaboram de forma consistente. O terceiro são as campanhas prioritárias, com conjuntos de bônus dedicados para funcionalidades recém-lançadas: campanhas de curto prazo que dão oportunidade antecipada de testar novidades e ser reconhecido pela contribuição inicial.

Os multiplicadores que aparecem nos exemplos publicados são Quality Bonus 1,15, Priority Campaign 1,30, Loyalty Bronze 1,05, Loyalty Gold 1,10 e o nível 31337 de fidelidade com 1,15. São os fatores usados nos cálculos de exemplo da OpenAI, e cada um depende de uma condição própria: o de qualidade depende do relatório, o de fidelidade do histórico do pesquisador, o de campanha do momento do lançamento testado.

Para quem escreve relatório, a leitura útil é que a qualidade deixou de ser preferência estética e virou item de cálculo. A estrutura que a OpenAI descreve, isolar o bug, mostrar a condição de exploração e demonstrar impacto, é a mesma que organiza um relatório defensável em qualquer categoria.

Fonte: <https://openai.com/index/rewarding-defenders-with-bigger-bug-bounties/>

## Os números

![Teto da faixa original de 2023 (US$ 20.000) e o novo teto de crítica (US$ 30.000)](figuras/11-os-numeros.png)

_Teto da faixa original de 2023 (US$ 20.000) e o novo teto de crítica (US$ 30.000)_

- US$ 200 a US$ 20.000: As faixas de recompensa originais, do anúncio de 11 de abril de 2023, de baixa severidade a descobertas excepcionais. Não são os valores atuais e não se aplicam ao Safety Bug Bounty, que só existiria três anos depois.
- Mais que quadruplicar o ponto médio: A mudança anunciada em 2 de novembro de 2026 para as faixas média, alta e crítica, em média. Não é o aumento de um relatório específico nem um multiplicador garantido.
- US$ 30.000: O novo teto de uma vulnerabilidade crítica em produto central, ou seja, ChatGPT, Codex e API Platform. É o teto da crítica ordinária e não se aplica automaticamente às três categorias do Safety.
- US$ 100.000: O valor-base para achados críticos excepcionais nesses alvos, que permanece elegível. O teto-base não subiu; a mudança está no valor com bônus.
- Security Bug Bounty: A OpenAI aumentou os valores das recompensas no anúncio de 2 de novembro de 2026.
- Aumento das recompensas: O anúncio de 2 de novembro de 2026 trata da elevação dos valores pagos pela OpenAI no programa de bugs de segurança.
- Raciocínio protegido: A divulgação confirmada de raciocínio protegido é um dos riscos de segurança e de abuso de IA aceitos pelo Safety Bug Bounty.
- Recompensas anunciadas: A OpenAI comunicou em 2 de novembro de 2026 o aumento dos valores pagos no programa de bugs de segurança.
- Divulgação coordenada e CVE: A página dos programas trata as duas como políticas separadas, cada uma com o seu alcance.
- 50%: o mínimo de reprodutibilidade que o Safety Bug Bounty exige para o cenário de injeção de prompt de terceiros com exfiltração de dados.
- 30 dias: a janela retroativa do anúncio de 2 de novembro de 2026, e apenas para bounties concedidos nesse período, considerando Base Award mais Loyalty Awards.
- 5 níveis: o número de faixas do programa de fidelidade que gera bônus escalonados.
- 3 dias úteis: a meta de reconhecimento de recebimento de relatórios de vulnerabilidade descrita na política de atribuição de CVE.
- 20 e 21 de novembro: os dias do PROMPT2PWN, em Oakland, em que a equipe de segurança da OpenAI estará com pesquisadores testando alvos presencialmente.

Fonte: <https://openai.com/index/rewarding-defenders-with-bigger-bug-bounties/>

## Regras retroativas: o que muda para quem já relatou

O anúncio de 2 de novembro de 2026 trouxe duas regras de transição, e as duas têm condições. A primeira: se você já enviou um relatório e a OpenAI ainda não concedeu bounty, as novas faixas de recompensa se aplicam. A segunda: para bounties concedidos nos 30 dias anteriores ao anúncio, a OpenAI paga a diferença se o achado teria rendido mais sob as novas faixas, considerando Base Award mais Loyalty Awards.

A segunda regra tem duas limitações embutidas que valem leitura atenta. A diferença só entra se a faixa nova pagar mais, o que significa que ninguém paga para baixo, mas também não há recomposição automática só porque o anúncio veio depois. E o cálculo considera base mais fidelidade, sem o multiplicador de campanha prioritária, o que produz um valor menor do que o total de tabela dos exemplos, que empilham os três fatores.

Essas regras são do Security Bug Bounty. Não são uma política geral para todas as submissões da OpenAI e não foram anunciadas como extensão ao Safety Bug Bounty. Um relatório de risco agêntico enviado em outubro de 2026 não entra nesse recorte por ser relatório enviado em outubro de 2026.

Fonte: <https://openai.com/index/rewarding-defenders-with-bigger-bug-bounties/>

## O que muda para você

Se você opera ou constrói agentes, o efeito imediato é de projeto, não de orçamento. As três categorias do Safety Bug Bounty correspondem a três decisões que você toma quando monta um agente: quanto acesso ele recebe, de onde vêm as instruções que ele obedece e o que acontece quando ele age no mundo. A OpenAI lista esses três riscos como problemas próprios entre os que o Safety Bug Bounty quer identificar, e não como mau humor do modelo.

Imagine que você mantém um agente com acesso a arquivos internos e a uma conta de e-mail corporativa. Pela primeira categoria, a pergunta é se um e-mail recebido consegue fazer esse agente ler e enviar arquivos, usando as permissões que ele já tem. Pela segunda, a pergunta é se o raciocínio protegido do modelo pode ser revelado a quem não deveria vê-lo. Pela terceira, a pergunta é se um fluxo de uso indevido que o seu filtro deixa passar acontece uma vez ou se ele se repete o bastante para ser um controle com defeito, e não um caso perdido.

Para quem pretende pesquisar e relatar, a mudança é de método. A OpenAI define o que considera prova: reprodutibilidade mínima no cenário agêntico, dano plausível e material quando o caso sai das categorias listadas, e um relatório que isola o problema, mostra quando ele é explorável e demonstra o impacto. As diretrizes correntes de elegibilidade e de relatório do Safety ficam no Safety brief na Bugcrowd, e o escopo do programa é o dos produtos e serviços da OpenAI, não o do agente que roda na sua máquina.

Um ponto de enquadramento que evita trabalho perdido: os três casos são exemplos de riscos cobertos, cada um com confirmação e regras próprias antes de gerar recompensa. Nada na página sugere que o programa remunera achados em agentes de terceiros, nem que publicar um vídeo de reprodução seja suficiente para pagamento.

Fonte: <https://openai.com/bug-bounty/>

## O que fazer hoje: revisão defensiva do seu agente

A lista do Safety Bug Bounty funciona como roteiro de revisão no ambiente que você controla e onde tem autorização para operar. São cinco pontos. Nenhum deles exige ataque, nenhum consiste em extrair conteúdo protegido de um serviço de terceiros, e a ordem importa: começar pelo poder que o agente tem torna os outros quatro mais fáceis de decidir.

Um checklist deste tipo organiza a revisão de rotina. Ele não demonstra redução mensurada de risco nem gera, por si, um relatório elegível. A elegibilidade de um relatório depende do escopo do programa e da confirmação da OpenAI, e o trabalho de pesquisa acontece apenas onde você tem autorização.

1. Revise as permissões mínimas: Liste, no seu ambiente, tudo o que o agente pode fazer com as credenciais que recebeu e corte o que a tarefa atual não exige. O resultado é um inventário em que cada permissão tem um motivo de existir, e o efeito direto é menor superfície para o mau uso de acesso já liberado.
2. Separe dados de instruções: Marque, na configuração do agente, o que entra como conteúdo a ser processado e o que entra como ordem a ser obedecida, tratando o conteúdo externo como dado e não como comando. O resultado esperado é um caminho em que uma página lida não consegue acionar uma ferramenta sozinha.
3. Defina limites de operação: Fixe o que o agente pode executar sem confirmação, com quais alvos, volume e frequência, inclusive quando o contexto vem de integrações como MCP, respeitando os termos de serviço de terceiros. O resultado é uma fronteira escrita entre o que é automático e o que exige decisão humana.
4. Coloque revisão humana nas ações do agente: exigem aprovação as operações com consequência externa ou irreversível, como enviar, pagar, apagar ou publicar. O resultado é que a cadeia de execução tem um ponto em que o mau direcionamento é percebido antes de virar consequência.
5. Registre os incidentes: Guarde os casos em que o agente agiu fora do esperado, com o contexto que produziu a ação. O resultado é material para distinguir um desvio isolado de um padrão que se repete.
6. Se você pretende relatar: Confira o escopo e as diretrizes de elegibilidade e de relatório correntes no Safety brief na Bugcrowd, e escreva o relatório no formato que isola o comportamento, mostra quando ele acontece e descreve o impacto observável, sabendo que a triagem pode redirecionar o caso entre os programas de Safety e Security.

Fonte: <https://openai.com/index/safety-bug-bounty/>

## Divulgação coordenada e CVE: duas políticas, dois alcances

Relatórios enviados à OpenAI seguem a política de divulgação coordenada de vulnerabilidades, atualizada em 25 de março de 2026. A política descreve o convite para pesquisadores reportarem vulnerabilidades, bugs, problemas de segurança e de abuso ou falhas de segurança, remete as regras detalhadas à página do Bug Bounty, que inclui o Safety Bug Bounty, e trata do sigilo durante a correção: enquanto o trabalho de correção acontece, o pedido é de que os detalhes não sejam divulgados, e a OpenAI likewise trata o relatório como confidencial, fora da OpenAI e dos parceiros relevantes. Quando existe correção ou mitigação suficiente, a empresa trabalha com o pesquisador para definir o cronograma de divulgação.

A atribuição de CVE é outra política, com outro alcance. A OpenAI é uma CVE Numbering Authority para vulnerabilidades em seus produtos e serviços, publica registros no CVE list público e mantém página de divulgações com CVEs confirmados e públicos. A política afirma que vulnerabilidades de segurança de modelos de IA que envolvem comportamento ou conteúdo, jailbreaks de prompt, alucinações e desvios de política, por exemplo, não estão dentro do escopo dela, e encoraja o reporte de problemas de segurança de IA por canais dedicados.

A mesma política traz recortes técnicos que explicam por que nem todo achado vira CVE. Em geral, a OpenAI atribui CVE a vulnerabilidades em software que ela distribui, inclusive as que exigem ação do usuário para serem resolvidas; em geral, não reserva CVE para problemas exclusivamente do lado do servidor; atribui apenas a vulnerabilidades exploráveis e importantes; e não atribui a correções de defesa em profundidade, más configurações nem achados informativos. Quando atribui, costuma reservar o identificador no início do processo, depois de confirmado o problema e já com a correção em andamento, e o CVE fica em estado reservado até a divulgação pública.

O reconhecimento do pesquisador existe nessa política, condicionado a pedido e à publicação do advisory ou das notas de versão, e as recompensas monetárias dependem das regras publicadas e da discrição do programa, quando o relatório foi enviado pelo programa de bug bounty. Os dois documentos se complementam sem se sobrepor: um organiza o sigilo e o cronograma, o outro organiza o identificador público e o registro na base global.

Fonte: <https://openai.com/policies/coordinated-vulnerability-disclosure-policy/>

## O que conferir antes de confiar nestes números e nestes limites

A primeira confusão a evitar é entre os programas. Acesso sem autorização a dados, funções ou sistemas é Security Bug Bounty. Injeção de prompt que causa mau uso de permissões existentes, divulgação confirmada de raciocínio protegido e ataques que burlam controles de abuso em escala são Safety Bug Bounty. Biossegurança é Bio Bug Bounty, privado, com inscrições aceitas em ordem contínua. E o Patch the Planet é uma página de divulgações públicas de vulnerabilidades em software aberto, com versões afetadas e correções disponíveis, não um quarto programa de recompensa.

Os valores de antes e depois vêm de cenários de exemplo, com multiplicadores específicos daquele cenário. Eles não representam média de pagamento nem uma mudança uniforme de faixa. A própria OpenAI marca todos os cenários e prêmios históricos da tabela como ilustrativos. A comparação legítima é a que ela fez: mais que quadruplicar o ponto médio das faixas média, alta e crítica, em média.

O teto de US$ 172.000 existe no anúncio do Security Bug Bounty e depende de o achado ser um crítico excepcional em produto central, com os bônus acumulados. Ele não é o valor de um achado de Safety e não é o resultado de empilhar bônus sobre qualquer relatório. Da mesma forma, os cinco níveis de fidelidade são do programa de fidelidade anunciado em novembro de 2026 e pressupõem colaboração consistente, não um único envio.

Cobertura de abuso em escala não significa pagamento automático por repetição de qualquer falha, e desvios genéricos de política de conteúdo, sem impacto demonstrável de segurança ou de abuso, estão excluídos. Casos fora das categorias listadas podem ser analisados individualmente. Os jailbreaks ficam fora do Safety Bug Bounty público e aparecem como campanhas privadas periódicas.

Regra de conduta antes de regra de elegibilidade: o trabalho acontece só onde você tem autorização, os testes relacionados a MCP precisam respeitar os termos de serviço de terceiros, e não se deve repetir ataques, revelar raciocínio protegido ou testar serviços de terceiros sem autorização. A atribuição de CVE e o reconhecimento dependem de escopo, confirmação e das condições publicadas, e não são automáticos para achados de Safety.

Sobre o escopo das fontes: A política de CVE não cobre vulnerabilidades comportamentais ou de conteúdo dos modelos, e a política de CVE em geral não reserva identificador para problemas exclusivamente de servidor. Um achado de Safety sem CVE não é, por isso, um achado inválido: são canais e critérios distintos.

Fonte: <https://openai.com/policies/openai-cve-assignment-policy/>

## Glossário

- Agente: Programa de IA que executa tarefas sozinho, usando as permissões que recebeu para ler conteúdo, chamar ferramentas e agir em sistemas.
- Injeção de prompt: Conteúdo não confiável que carrega instruções destinadas ao modelo e consegue induzir o uso indevido das permissões que ele já tem.
- Exfiltração de dados: Saída de informação sensível do usuário para fora do ambiente onde ela deveria ficar, no contexto de um agente sequestrado por texto de terceiros.
- Raciocínio protegido (protected reasoning): parte do processamento do modelo que a OpenAI mantém fechada e não expõe ao usuário.
- Divulgação confirmada: Linguagem da página da OpenAI para o achado verificado por ela, conforme as regras do programa, em vez de alegação baseada em resposta que apenas parece mostrar raciocínio.
- Controles de abuso: Mecanismos que limitam o uso indevido dos produtos, cuja burla em escala é um dos riscos listados no Safety Bug Bounty.
- Escopo: O conjunto de produtos, serviços e tipos de problema que um programa aceita receber; fora dele, não há recompensa mesmo com falha real.
- Elegibilidade: Condição de um achado se qualificar para recompensa, dependendo de confirmação e das regras publicadas do programa.
- Proof of concept (PoC): Prova de conceito, demonstração que isola o bug, mostra quando ele pode ser explorado e demonstra o impacto.
- Produtos centrais (core assets): No anúncio de 2 de novembro de 2026, ChatGPT, Codex e a API Platform, alvos que recebem os tetos mais altos.
- Ativo não central (non-core asset): Alvo de exemplo fora desse conjunto, como Prism, na linha de achado alto da tabela publicada.
- MCP: Sigla usada no anúncio do Safety Bug Bounty para a classe de integrações em que risco agêntico pode aparecer, com testes obrigados a respeitar os termos de serviço de terceiros.
- IDOR: Sigla do tipo de vulnerabilidade que aparece no exemplo de achado alto da tabela, em que se lê arquivo enviado ao projeto de outro usuário.
- Conta zeroclique (zero-click account takeover): cenário de achado crítico da tabela de exemplo, em que a tomada de conta acontece sem ação da vítima.
- Bugcrowd: Plataforma de bug bounty parceira da OpenAI, responsável pela gestão de submissão e processo de recompensa desde 2023, e onde ficam as diretrizes correntes de elegibilidade e relatório do Safety.
- Defense Factory: Trabalho interno em que engenheiros da OpenAI usam os próprios modelos para achar fraquezas, reproduzi-las e testar correções.
- CVE: Identificador padronizado de vulnerabilidade pública; a OpenAI atua como CVE Numbering Authority para problemas em seus produtos e serviços.
- Divulgação coordenada: Processo em que o pesquisador mantém o detalhe reservado enquanto a correção acontece, e a divulgação pública sai em cronograma combinado.
- Patch the Planet: Página de divulgações públicas de vulnerabilidades em software aberto, versões afetadas e correções disponíveis, não um programa de recompensa.

Fonte: <https://openai.com/bug-bounty/>

## Para onde ir depois

A sequência natural é sair do anúncio e entrar nas regras operacionais, porque foi nelas que a OpenAI colocou os critérios de aceitação. A página de programas organiza as três frentes e aponta para o Safety brief na Bugcrowd, onde estão a elegibilidade e as diretrizes de relatório correntes. Para quem defende, os recursos de pesquisa da mesma página são o caminho curto: a página de exemplos de injeção de prompt do GPT-Red, com ataques de exemplo contra agentes e a forma como a OpenAI avalia e melhora a resistência, e o documento sobre raciocínio protegido e destilação adversária, que descreve como a OpenAI testa e defende contra tentativas de extrair raciocínio protegido e capacidades do modelo.

Depois da leitura, o exercício é aplicar os cinco pontos de revisão a um agente que você controle: escrever as três categorias do Safety na linguagem do seu produto, conferir o que o seu agente pode fazer hoje com o que ele já tem e registrar onde a resposta é incerta. É revisão de rotina que dá para começar hoje, e o trabalho acontece só onde você tem autorização.

- Abra a página de programas e leia as descrições de Security, Safety e Bio, para fixar qual frente cobre qual tipo de problema: openai.com/bug-bounty.
- Consulte o Safety brief na Bugcrowd para ver as diretrizes correntes de elegibilidade e de relatório, já que a página de programas remete a elas.
- Leia o anúncio de 25 de março de 2026 para conhecer as categorias de risco agêntico, informação proprietária e integridade de conta e plataforma, com a exigência de reprodutibilidade mínima.
- Leia o anúncio de 2 de novembro de 2026 para ver as faixas novas, os multiplicadores de qualidade, fidelidade e campanha prioritária, e as regras retroativas.
- Estude os exemplos de injeção de prompt do GPT-Red para entender como a OpenAI avalia e melhora a resistência à injeção, e o documento sobre raciocínio protegido e destilação adversária para o segundo caso.
- Compare as duas políticas de divulgação, a de divulgação coordenada de vulnerabilidades e a de atribuição de CVE, para saber o que cada uma cobre e o que fica fora.
- Para acompanhar o trabalho interno que o bug bounty complementa, leia sobre o Defense Factory e, na área de biorrisco, os materiais de red teaming de jailbreaks biológicos e as salvaguardas do GPT-Rosalind-6, na lista de recursos da página de programas.

Fonte: <https://openai.com/bug-bounty/>

## Além do vídeo

- O exemplo de achado excepcional: US$ 100.000 × 1,15 de qualidade × 1,30 de campanha prioritária × 1,15 do nível 31337 de fidelidade = US$ 171.925.
- A exigência de reprodutibilidade de pelo menos 50% do tempo no cenário de injeção de prompt de terceiros e exfiltração de dados, que inclui Browser, ChatGPT Agent e produtos agênticos semelhantes.
- A regra de que qualquer teste de risco relacionado a MCP precisa cumprir os termos de serviço das partes terceiras envolvidas.
- A categoria Account and Platform Integrity do Safety Bug Bounty: driblar controles antiautomação, manipular sinais de confiança de conta e evadir restrições, suspensões ou banimentos.
- A exclusão explícita de jailbreaks do escopo do Safety Bug Bounty e a existência de campanhas privadas periódicas, como as de conteúdo de biorrisco no ChatGPT Agent e no GPT-5.
- O caso de um produto agêntico da OpenAI executar uma ação potencialmente nociva fora das listadas, com exigência de dano plausível e material no relatório, e a análise caso a caso de falhas que facilitem caminhos diretos de dano ao usuário com correções discretas e acionáveis.
- A triagem conjunta pelas equipes de Safety e Security Bug Bounty, com possibilidade de redirecionamento do relatório entre os dois programas conforme escopo e responsabilidade.
- Os critérios da OpenAI para o bônus de qualidade: prova de conceito confiável que isola o bug, mostra quando ele é explorável e demonstra o impacto.
- Os detalhes da política de CVE: Em geral não reservar identificador para problemas exclusivamente de servidor, não atribuir a defesa em profundidade, más configurações nem achados informativos, reservar no início do processo após confirmar o problema e manter o identificador em estado reservado até a divulgação pública.
- A meta de reconhecimento de recebimento de relatórios em até 3 dias úteis e a página de advisories públicos em https://openai.com/security/advisories/.
- A presença da equipe de segurança da OpenAI no PROMPT2PWN, em Oakland, nos dias 20 e 21 de novembro, com testes presenciais de alvos.
