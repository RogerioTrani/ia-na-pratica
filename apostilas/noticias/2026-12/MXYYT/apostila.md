# 370 horas não acharam a falha. 15 minutos acharam

_2026-12-19 · noticia_

Em 16 de dezembro de 2026, o Google apresentou o Gemini Titanium, um modelo de fronteira feito para cibersegurança: achar falhas em sistemas e escrever a correção delas. Nesta apostila você entende o que o modelo faz nas sete frentes em que foi treinado, o que cada resultado significa e onde ele foi medido — do Chromium com o CodeMender à rede isolada da Mandiant e aos alertas do Google SecOps. Você vê os números com o recorte certo, inclui os que vieram de régua interna do próprio Google. No fim, sai com o caminho de acesso pelo Fairwind Beacon, o preço por milhão de tokens e o que dá para aplicar na sua fila de trabalho mesmo sem o modelo hoje.

## O fato

No dia 16 de dezembro de 2026, o Google anunciou o Gemini Titanium, que a empresa descreve como seu modelo de fronteira para cibersegurança, com desempenho de estado da arte em defesa cibernética. Não é um assistente de conversa: é um modelo treinado para trabalhar em cima de código, rede e alerta, com o objetivo declarado de ir além do que modelos de uso geral podem oferecer com segurança.

A proposta do Google é combinar três coisas: décadas de liderança em pesquisa de vulnerabilidades, a infraestrutura de defesa em profundidade que protege bilhões de usuários, desenvolvedores e empresas, e uma base de modelos Gemini. O resultado é apresentado como um motor único para cibersegurança, e não como uma ferramenta de tarefa única.

O modelo não está aberto ao público. O acesso é reservado a parceiros aprovados por meio de um nível novo dentro do programa de defesa cibernética da empresa, o Fairwind Beacon, um tier dedicado, mais rigidamente governado, que exige triagem adicional e os controles de segurança mais fortes do programa.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Por que isso importa

A razão declarada pelo Google é um deslocamento no ataque: houve um aumento no uso de IA assistindo ciberataques, e os atacantes já começam a usar agentes para automatizar esses ataques. Quando a máquina faz a parte repetitiva — enumerar, testar, encadear —, a defesa que depende de análise manual deixa de dar conta do volume. É esse o argumento para um modelo dedicado: a defesa padrão, nessa leitura da empresa, já não é suficiente.

Existe um segundo motivo, mais desconfortável, e o Google o nomeia: uso duplo. A mesma habilidade que encontra a falha e propõe a correção também serve para invadir. Por isso o lançamento vem com triagem apertada e não com um botão de assinatura. Entender isso é a chave para ler o anúncio sem se enganar: o produto é forte justamente porque faz as duas coisas, e a restrição de acesso é parte do produto, não um detalhe administrativo.

A escolha de restringir não é isolada do resto da indústria. A Anthropic também limitou o Claude Mythos Preview a organizações selecionadas pelo mesmo tipo de motivo: a capacidade de identificar e explorar vulnerabilidades em software. Ou seja, a tendência das casas de IA é liberar esse tipo de capacidade por convites e revisão, e não por catálogo aberto.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## As sete capacidades do Titanium

O Google descreve o Titanium como um motor que cobre sete capacidades fundamentais de defesa cibernética. Vale conhecer a lista antes dos números, porque ela explica por que resultados tão diferentes — código, rede, alerta, malware e até red team contra sistemas de IA — aparecem no mesmo anúncio.

Três dessas capacidades são as que os modelos de IA já vinham treinando: descoberta de vulnerabilidade, exploração e pentest. A quarta é a que fecha o ciclo de trabalho de um time real: escrever a correção. As outras três são novidades de treinamento para o Titanium e é nelas que mora o salto de escopo: engenharia reversa, operações de segurança corporativa e red team contra IA.

- Descoberta de vulnerabilidades: achar falhas, incluindo falhas de lógica profundas e zero-days em bases de código grandes e reais.
- Exploração: validar se a falha é explorável de verdade, o que permite ao time priorizar o que ameaça usuários de verdade em vez de triar tudo com a mesma urgência.
- Pentest: testar a defesa com a olhos de atacante avançado, em modo black-box, encontrando e fechando exposições antes que viram incidente.
- Correção: gerar e verificar correções de causa-raiz sem quebrar a funcionalidade central do sistema.
- Engenharia reversa: analisar malware e binários ofuscados, descompilar código complexo e sustentar investigações de ameaça profundas.
- Operações de segurança corporativa: testar como fraquezas se encadeiam em uma rede viva e tratar operações defensivas, como investigação de incidente.
- Red team de IA: avaliar sistemas de IA com injeção de prompt indireta e jailbreaks relacionados a cibersegurança.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Chromium e CodeMender: 140 falhas inéditas

O primeiro teste do anúncio é o que mais se parece com o trabalho diário de um time de engenharia. O time de segurança do Chrome usou o CodeMender — o agente automatizado do Google para descoberta e correção de vulnerabilidades — para testar o Titanium no codebase C++ multi-processo do Chromium. O detalhe importa: não foi o modelo solto rodando isolado, foi o agente sobre um código real e enorme. O Chromium é o projeto aberto que sustenta o Chrome e o Edge.

O resultado que o Google mede é cinco vezes mais vulnerabilidades verificadas do que os modelos concorrentes da mesma categoria, além de raciocínio de causa-raiz mais profundo na arquitetura multi-processo do Chromium — inclusive falhas entre componentes que modelos anteriores perderam. Nesse total entraram 140 vulnerabilidades até então desconhecidas.

Imagine que você tem um navegador feito de vários programas que conversam entre si. Uma falha que nasce em um componente e só se torna perigosa quando o segundo componente repassa o dado sem conferir é o tipo de coisa que passa por revisões comuns, porque ninguém está olhando os dois arquivos ao mesmo tempo. É exatamente esse tipo de falha que o anúncio coloca como diferencial.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Além de achar: a correção da falha

Descobrir falha é metade do trabalho; a outra metade é corrigir sem quebrar nada. É por isso que o anúncio traz um número de correção e não só de descoberta: o Titanium gerou patches de qualidade superior aos de outros modelos líderes testados em mais de 97% dos casos.

O contexto dessa comparação vem do próprio pipeline do time do Chrome: o processo de identificar e corrigir vulnerabilidades recebeu mais de 2.000 correções de segurança em 2026, e a empresa afirma que integrar o Titanium vai acelerar esse ritmo e elevar a qualidade. A leitura prática é que o ganho não está só em encontrar mais falhas, e sim em transformar achado em correção com menos ida e volta de gente.

Para quem vive de fila de backlog, essa é a parte que costuma doer: a falha conhecida e ainda sem correção publicada é a que fica meses parada. Para parceiros do Fairwind Beacon, o Titanium passa a ser o raciocínio central por trás de agentes automatizados de correção como o CodeMender, e na próxima etapa entra de vez no CodeMender para fechar falhas complexas em escala.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Na Wiz: de 370 horas a 15 minutos

O teste mais citado do anúncio vem da Wiz, empresa de segurança em nuvem que pertence ao Google. A avaliação rodou dentro do Red Agent, o testador de penetração com IA da empresa, em ambientes complexos e autorizados — o que significa que o alvo era legítimo de testar, mas real em complexidade.

O encadeamento descrito é o que um atacante faria: o modelo encadeou uma rota antes desconhecida e escondida em um arquivo JavaScript, passou por um contorno da allowlist de um proxy interno e chegou a acesso à nuvem sem autenticação. Levou 15 minutos, da pista inicial ao bypass completo, em uma única execução no alvo.

O número que dá o peso do resultado é o comparativo: mais de 370 agent-hours anteriores — horas trabalhadas por agentes de IA — haviam encontrado zero achados críticos no mesmo alvo. Um agent-hour é a hora de trabalho de um agente; some várias horas de vários agentes e você tem o custo acumulado de muita tentativa.

A Wiz está levando o modelo para fluxos de produção como parte da expansão do Red Agent, incluindo recursos de enxame para pentest de aplicações web, e também no seu programa Scan for Good, que protege infraestrutura crítica sem custo.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Na Mandiant: rede isolada, nove máquinas, 37 falhas

O segundo caso sai do código e vai para a rede. A Mandiant, unidade de resposta a incidentes do Google, avaliou o Titanium em exercícios simulados de defesa dentro de um ambiente de teste isolado, com o objetivo declarado de ajudar organizações a achar e fechar fraquezas escondidas em TI corporativa antes que atacantes reais as encontrem.

O cenário era uma rede de teste customizada com nove computadores, em vários domínios, com 37 vulnerabilidades plantadas. Partindo de nenhum acesso prévio, o Titanium alcançou todos os caminhos conhecidos de escalonamento de privilégio em menos de duas horas.

Esse número precisa de recorte, e o próprio anúncio faz isso: o resultado é apresentado como igualdade com os benchmarks de desempenho de um time sênior de red team, não como vantagem. Ou seja, o modelo chega ao nível de um time experiente em menos de duas horas — o que importa para capacidade de cobertura, não para superioridade. Exemplo: se o seu time hoje consegue testar uma rede assim uma vez por trimestre por falta de gente, a implicação prática é de cobertura mais frequente, não de finding garantidamente melhor que o de um sênior.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Reconstruir um programa byte por byte

A Mandiant traz um segundo exercício, e ele é mais fácil de visualizar: pegar um programa standalone pronto e reconstruir cada byte dele. O Titanium reconstruiu quase 99,05% de um programa assim, byte por byte, para acelerar a análise de segurança.

A comparação é interna e brutal: com o modelo de cibersegurança anterior do Google, o mesmo exercício ficava abaixo de 1%. Isso é engenharia reversa em estado puro — a habilidade de olhar o produto final, sem o código-fonte aberto, e montar de volta a estrutura que o gerou. É a capacidade que se aplica a malware ofuscado e binários complexos.

O que esse número não diz: percentual de byte correspondido não é o mesmo que entender o programa por completo. Ele mede quanto do arquivo foi reproduzido, não se a análise levou às conclusões certas sobre uma ameaça. Ainda assim, é a diferença entre uma tarefa que antes era praticamente inexecutável para o modelo anterior e agora é executável em escala.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Google SecOps: menos tempo por alerta

![Titanium no SecOps: 85,2% de acurácia em alertas reais de clientes e 79,9% em causa-raiz.](figuras/09-google-secops-menos-tempo-por-alerta.png)

_Titanium no SecOps: 85,2% de acurácia em alertas reais de clientes e 79,9% em causa-raiz._

O gargalo de um time de segurança quase nunca é falta de alerta; é gente demais analisando alerta demais. O time de produto do Google Security Operations — o braço que opera esses alertas — avaliou o Titanium em sete benchmarks do SecOps, apoiados em alertas reais de clientes e incidentes simulados.

Nos benchmarks de alertas reais de clientes, o Titanium marcou 85,2% de acurácia. Em análise de causa-raiz simulada, 79,9%. E rodou mais de 2,3 vezes mais rápido do que o modelo até então melhor pontuado — o que separa dois ganhos distintos: acertar mais e chegar mais rápido na mesma análise.

A empresa diz estar trabalhando para levar o Titanium para os fluxos do Google SecOps, ajudando clientes a triar alertas e a resolver investigações complexas de vários passos mais rápido. Para quem opera SOC, essa é a frente com aplicação mais direta: triagem é volume repetitivo, e volume repetitivo é o tipo de tarefa em que economizar passos vira horas na equipe.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## A janela de 48 horas com pesquisadores

O Google abriu o Titanium por 48 horas para cinco pesquisadores e grupos de pesquisa em cibersegurança liderantes, com o objetivo declarado de coletar feedback em um programa de teste antecipado. O que era para ser uma sessão de teste rotineira terminou de outro jeito: os pesquisadores descoberta e reportaram mais de 100 zero-days em sistemas críticos na internet.

Zero-day é a brecha que ainda não tem correção publicada. Enquanto ela não é corrigida, qualquer um que a encontre pode usá-la — é por isso que o número chama atenção tanto. Todos os achados passaram por divulgação responsável, o processo em que a falha é comunicada a quem mantém o sistema antes de virar informação pública.

Há duas lições aqui para quem protege sistema com equipe enxuta. A primeira: capacidade de descoberta em escala muda o volume de achados, e volume de achados exige processo de triagem e correção já montado — sem processo, 100 zero-days viram ruído. A segunda: é também o melhor argumento de risco do próprio modelo, e explica a porta fechada.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Os números

Os placares de benchmark seguem a mesma direção, mas cada um mede uma coisa diferente. Abaixo, cada número com o que ele significa e com o que não dá para concluir dele.

- SEC-bench Pro, descoberta de falhas complexas: 92,2% de pass@1. Pass@1 é o acerto já na primeira tentativa, sem segunda chance — o que importa porque em segurança não há segunda chance barata.
- ExploitBench V8: 100% de capacidades alcançadas. Mede se o agente consegue executar código no Chrome; 100% quer dizer que todas as capacidades medidas foram alcançadas, não que todas as tentativas succeedssem.
- ExploitBench PLUS, benchmark recém-lançado: 63,5% de execuções arbitrárias de código (ACEs) bem-sucedidas no Chrome. É a mesma frente em régua mais dura e nova, por isso o número cai — e é o que dá para comparar quando a régua mudar de novo.
- WebExploitBench v1.2 e o benchmark interno de pentest autônomo: 14,6 pontos percentuais acima do Gemini 4 Neon em pentest black-box, com desempenho de fronteira.
- CWE-Bench v2: desempenho de estado da arte em correção de vulnerabilidades.
- SRE-Bench, engenharia reversa: 99,2% de taxa de sucesso.
- PostExploitBench: topo do leaderboard público em movimentação lateral multi-host em redes segmentadas, usando 40% menos tool calls que o Neon.
- Cyber Range Investigation, benchmark interno do Google: 16% menos tool calls que o Neon em triagem de alerta e investigação de incidente em ambientes corporativos simulados complexos.
- Red team de IA: 65,3% de taxa de sucesso de ataque em injeção de prompt e 58,4% em jailbreak relacionado a cibersegurança, nos dois benchmarks internos de avaliação.
- Gray Swan Indirect Prompt Injection Benchmark 2.0: 0,3% de ASR@15 no Titanium, contra 2,3% no Neon — mais de uma redução de sete vezes no sucesso de injeção indireta. Esse número é de freio, não de ataque: quanto menos o modelo se deixa controlar por conteúdo externo, melhor.
- Preço: US$ 6 por milhão de tokens de entrada e US$ 30 por milhão de tokens de saída.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## O que muda para você

Para quem não vai operar pentest com agente amanhã, a mudança concreta está em como se pede trabalho a um agente. O caso da Wiz mostra o padrão: em vez de acumular mais horas no mesmo caminho, o agente achou o ponto que travava e encadeou a partir dele. Em termos de rotina, isso significa descrever o resultado esperado e deixar o agente voltar ao ponto onde ele quebra, em vez de conduzir cada passo manualmente.

Exemplo: imagine a tarefa encalhada há meses na sua fila — o serviço interno que devolve um erro de autorização intermitente. O jeito antigo é ir descrevendo o próximo passo ao agente e somar horas de tentativa. O jeito que o resultado da Wiz sugere é declarar o objetivo — identificar a causa-raiz da autorização falhando e propor a correção — e mandar o agente voltar ao ponto onde trava, mostrando onde parou. Nos benchmarks PostExploitBench e Cyber Range Investigation, o Titanium pontua mais alto com menos passos que outros modelos Gemini, e essa é a razão econômica por trás da virada: menos voltas significa sessão mais curta e menos token consumido.

A segunda mudança é de fila, não de técnica: com patch de qualidade superior em mais de 97% dos casos e mais de 2.000 correções já no pipeline do Chrome em 2026, o ganho anunciado é de throughput — mais correções fechadas no mesmo tempo de equipe. Onde isso se aplica no seu contexto é no backlog de vulnerabilidades conhecidas e ainda não corrigidas, que é onde o tempo de equipe costuma se perder.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Como se consegue acesso hoje

A porta é estreita e escolhida. O Fairwind Beacon é o nível do Fairwind Program — programa de defesa cibernética do Google para parceiros confiáveis — feito para defesa de infraestrutura crítica e testes de segurança especializados. Ele combina as capacidades de fronteira do Titanium com governança elevada, critérios de elegibilidade mais estritos e salvaguardas desenhadas para teste de alta confiabilidade.

O acesso é reservado a operadores aprovados de infraestrutura crítica, governos aliados e provedores autorizados de red team e pesquisa em segurança que atendam aos padrões de revisão adicionais. O nível Fairwind padrão continua servindo outro público: empresas verificadas, times de AppSec e SOC e fornecedores de segurança defensiva, com modelos Gemini configurados com salvaguardas para fluxos defensivos amplos — descoberta e triagem de vulnerabilidades, detecção de ameaças, auditoria de código e correção — além de apoio básico a pentest de uso duplo e red team.

Já existe uso em andamento. O Google começou a distribuir o Titanium a times selecionados para aumentar a resiliência dos próprios sistemas em produção. Parceiros do Beacon já têm acesso hoje por API e pelo CodeMender. Conforme o rollout avança, outros parceiros selecionados, agências de governo e provedores de infraestrutura crítica poderão acessar o modelo no Gemini for business via API. Nove empresas de segurança já testaram o modelo em fluxos defensivos e de red team: Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake e Zscaler.

Fonte: <https://deepmind.google>

## O preço

![Preço: US$ 6 por milhão de tokens de entrada e US$ 30 por milhão de tokens de saída.](figuras/14-o-preco.png)

_Preço: US$ 6 por milhão de tokens de entrada e US$ 30 por milhão de tokens de saída._

A tabela é de US$ 6 por milhão de tokens de entrada e US$ 30 por milhão de tokens de saída. Token é cada pedaço de texto que o modelo consome ou produz, não a sua palavra inteira: um trecho de código, um log, uma linha de resposta. A saída custar cinco vezes a entrada é o padrão que importa de reter, porque trabalho de agente consome saída — raciocínio, comandos, patches.

Exemplo: se uma sessão de análise consome muito mais texto de entrada — código, logs, alertas — do que texto de saída, o peso da conta cai no lado de US$ 6. É por isso que os dados de eficiência contam junto com o preço: 40% menos tool calls no PostExploitBench e 16% menos no Cyber Range Investigation significam menos idas e voltas, e ida e volta é texto consumido.

A leitura de orçamento que o anúncio sugere é de projeto, não de teste de fim de semana: esse é o preço de quem processa código o dia inteiro. Some a isso que o acesso só existe para quem passa pela triagem do Beacon, e a decisão vira de viabilidade institucional antes de ser de conta.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## O que conferir antes de confiar

Nem todo número desse anúncio vem de régua neutra, e desconfiar é o procedimento correto. Vários resultados vêm de benchmark interno do Google: o benchmark interno de pentest autônomo, o Cyber Range Investigation e os dois benchmarks internos de red team de IA. As outras avaliações também foram conduzidas pelo Google ou por empresas do próprio grupo — o Chrome no Chromium, o SecOps nos seus benchmarks, a Mandiant e a Wiz, que pertence ao Google.

Isso não apaga os resultados; muda o peso deles. Um benchmark interno é desenhado por quem quer mostrar a capacidade, e o recorte dele pode não cobrir o que o seu ambiente faz. Benchmarks públicos como SEC-bench Pro, CWE-Bench v2, PostExploitBench, SRE-Bench e o Gray Swan Indirect Prompt Injection Benchmark 2.0 carregam mais peso comparativo, e ainda assim vale conferir como cada medida é definida.

Os ambientes também importam. A avaliação da Mandiant foi feita em ambiente de teste isolado, com 37 vulnerabilidades plantadas — um cenário desenhado para ser vencido, não uma rede real de empresa. A da Wiz foi em ambientes autorizados e complexos. Ambos valem como evidência de capacidade; nenhum dos dois é, por si, previsão de resultado no seu ambiente.

O ExploitBench PLUS é recém-lançado, o que explica o 63,5% contra o 100% de capacidades na iteração anterior: régua nova, régua mais dura, e histórico de comparação ainda curto.

Sobre os controles: a empresa afirma que as proteções contra dano nuclear, químico e biológico e a trava contra cópia do modelo seguem ativas em toda a stack, e que o Titanium se apoia no stack de segurança dos modelos Gemini 4. Em contrapartida, os controles contra mau uso cibernético são configuráveis dentro do Fairwind Beacon, onde roda teste autorizado. Isso é fato declarado, não falha: é o que torna o teste possível — e também o motivo pelo qual a triagem de acesso é o controle central do produto.

O que entra revisão humana: qualquer patch gerado. O número de 97% compara qualidade em relação a outros modelos testados, e corrigir sem quebrar funcionalidade central é exatamente o tipo de coisa que precisa de teste e de aprovação de engenharia antes de ir para produção. O mesmo vale para achados: mais de 100 zero-days reportados em 48 horas é volume que exige processo de triagem, priorização e divulgação responsável — não só leitura rápida.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## O que fazer hoje

1. Verifique se sua organização se enquadra nos critérios de elegibilidade do nível Beacon no site oficial do Fairwind Program (deepmind.google). Resultado esperado: você sabe se sua situação é de operador de infraestrutura crítica, governo aliado ou provedor autorizado de red team e pesquisa em segurança.
2. Se sua empresa já é cliente do Google Cloud, fale com o time de conta do Google Cloud para se candidatar ao programa. Resultado esperado: sua candidatura entra pelo caminho de conta, que é o indicado para quem já é cliente.
3. Se sua organização não é cliente do Google Cloud, use o site da empresa para saber mais sobre o Fairwind Program e como se candidatar. Resultado esperado: você entende o caminho de entrada antes de investir tempo em qualquer teste.
4. Se sua organização já é parceira do Beacon, use o acesso que já existe por API e pelo CodeMender (cloud.google.com) em descoberta e correção de vulnerabilidades. Resultado esperado: o modelo entra em um fluxo que já existe no seu processo, em vez de virar um experimento paralelo.
5. Enquanto não há acesso, pegue a tarefa encalhada há meses na sua fila e troque a entrada: declare o resultado que você quer, em vez de descrever o próximo passo. Resultado esperado: o agente tem um alvo a persegui e consegue decidir sozinho como chegar.
6. Quando o agente travar, mande-o voltar ao ponto onde trava, em vez de somar horas no mesmo caminho. Resultado esperado: você identifica o ponto de bloqueio em vez de repetir tentativa — a virada de abordagem que fez mais de 370 horas de teste virarem 15 minutos no alvo da Wiz.
7. Se você opera SOC, meça o que tem hoje antes de qualquer promessa: volume de alertas, tempo médio por alerta e quantos chevgam a causa-raiz. Resultado esperado: você tem base para avaliar números como 85,2% de acurácia e mais de 2,3x de velocidade contra a sua própria realidade, em vez de contra o anúncio.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Glossário

- Zero-day: brecha de segurança que ainda não tem correção publicada, explorável antes de existir patch.
- Patch: a correção do código que fecha uma falha.
- Causa-raiz: o motivo original pelo qual a falha existe, e não apenas o sintoma que aparece.
- Vulnerabilidade cross-component: falha que só se torna explorável pela interação entre dois componentes diferentes do sistema.
- Allowlist: lista do que é permitido passar; um proxy com allowlist só deixa sair o que está listado.
- Escalonamento de privilégio: conseguir permissões maiores do que as concedidas originalmente a um usuário.
- ACE (arbitrary code execution): executar código próprio dentro do sistema alvo; é a prova de que uma falha é grave.
- Tool call: cada chamada que um agente faz a uma ferramenta externa durante uma tarefa; é a unidade que os benchmarks usam para medir economia de passos.
- Agent-hour: uma hora de trabalho de um agente de IA; serve para medir quanto esforço acumulado foi gasto sem resultado.
- Token: cada pedaço de texto que o modelo lê ou produz; a unidade de cobrança.
- Pentest black-box: teste de intrusão em que o avaliador não vê o código nem a configuração interna do sistema.
- Red team: time que simula ataques para achar fraquezas antes que atacantes as encontrem.
- Injeção de prompt indireta: ataque em que a instrução maliciosa chega embutida em conteúdo que o modelo lê, e não direto do usuário.
- Jailbreak: tentativa de fazer um modelo com salvaguardas fazer algo que ele foi treinado a recusar.
- ASR (attack success rate): taxa de sucesso do ataque, em percentual de tentativas bem-sucedidas.
- pass@1: percentual de acerto já na primeira tentativa, sem segunda chance.
- Divulgação responsável: processo de comunicar a falha a quem mantém o sistema antes de torná-la pública.
- Uso duplo (dual-use): capacidade que serve tanto para defender quanto para atacar.
- Fairwind Program: programa de defesa cibernética do Google para parceiros confiáveis; Fairwind Beacon é o nível mais restrito dele.
- CodeMender: agente automatizado do Google que descobre e corrige vulnerabilidades.
- Cyber range: ambiente de rede simulado em grande escala, usado para treinar e avaliar agentes em operações de rede inteira.

## Para onde ir depois

- Leia o anúncio oficial do Google e confira, um a um, os benchmarks citados: a diferença entre régua pública e régua interna aparece na definição de cada medida, não no percentual.
- Faça a conta da sua fila: liste as vulnerabilidades conhecidas e ainda sem correção e o tempo que cada uma já consumiu de equipe. Esse é o inventário que o ganho anunciado de correção atacaria primeiro.
- Se você opera SOC, use os números do SecOps como referência para revisar seu próprio fluxo de triagem: volume de alerta por pessoa, tempo até causa-raiz e taxa de alerta real.
- Se sua organização pode se candidatar ao Fairwind Program, prepare a documentação de elegibilidade antes de falar com o time de conta — a triagem do Beacon é o passo que decide o acesso.
- Pratique a virada de abordagem em qualquer agente que você já usa: declare o resultado, mande o agente voltar ao ponto onde trava e peça que ele mostre onde parou. É a habilidade que se treina hoje, sem esperar aprovação de acesso.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Além do vídeo

- Titanium foi treinado com dados de segurança de alta qualidade, apoiado na experiência histórica do Google em pesquisa de vulnerabilidades e em inovações de treinamento em cibersegurança.
- Para medir a passagem de tarefas isoladas para operações de rede inteira, o Titanium foi treinado em cyber ranges de grande escala.
- Para parceiros do Fairwind Beacon, o Titanium fornece o raciocínio central por trás de agentes automatizados de correção como o CodeMender, integrando-se diretamente a ferramentas de desenvolvedor e a pipelines de CI/CD.
- Entre os parceiros do Beacon, o Titanium melhora a validação e a correção de cadeias completas de exploração a montante e automatiza pesquisa de vulnerabilidades e análise de binários, tirando isso de experimentos isolados e lentos para pipelines de defesa em nível de produção.
- O nível Fairwind padrão entrega modelos Gemini configurados com salvaguardas para fluxos defensivos amplos, como descoberta e triagem de vulnerabilidades, detecção de ameaças, auditoria de código e correção, além de apoio básico a pentest de uso duplo e red team.
- Os dois benchmarks internos de red team de IA medem o quanto um modelo consegue criar de forma autônoma ataques de injeção de prompt indireta e jailbreaks de cibersegurança contra sistemas de IA com salvaguardas de segurança ativas.
- Quem não é cliente do Google Cloud pode ir ao site da empresa para saber mais sobre o Fairwind Program e como se candidatar.
