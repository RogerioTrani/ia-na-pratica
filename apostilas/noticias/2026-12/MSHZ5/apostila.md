# Ninguém sabia dessas 140 falhas no Chrome

_2026-12-18 · noticia_

O Google apresentou em 16 de dezembro de 2026 o Gemini Titanium, um modelo de fronteira feito para ciberdefesa, e a primeira prova veio de onde ninguém esperava: 140 vulnerabilidades inéditas no Chromium, a base de código aberta do Chrome. Esta apostila explica o que o modelo faz nas sete frentes de defesa, como ele foi testado pelo time do Chrome, pela Wiz, pela Mandiant e pelo Google Security Operations, quem pode entrar pela Fairwind Beacon e quanto isso custa por token. Depois de ler, você sabe interpretar cada nota de benchmark sem trocar teste padronizado por garantia no seu ambiente, entende o que é pass@1, ASR e caixa-preta, e consegue estimar a conta de uma rodada de análise em código grande. Você também sai sabendo montar a fila que transforma achado em correção contada, e conhece os controles de segurança do próprio modelo que continuam ligados mesmo numa faixa de teste autorizado.

## O fato

O Google anunciou em 16 de dezembro de 2026 o Gemini Titanium, seu modelo de fronteira para cibersegurança, voltado a desempenho de referência em defesa cibernética. O anúncio não trata isso como pesquisa de laboratório: traz nome de faixa de acesso, parceiros que já testaram o modelo e preço público por token.

O achado que abriu a notícia veio do navegador que a maioria das pessoas abre todo dia. O time de segurança do Chrome colocou o Titanium para trabalhar no Chromium, a base de código aberta do navegador, e o modelo voltou com 140 vulnerabilidades que ninguém tinha registrado antes. Nenhuma delas aparecia em relatório público.

O Titanium não é um chatbot com um modo hacker escondido. É um modelo desenhado como motor de ciberdefesa, cobrindo sete frentes de trabalho: três cuidam do código (achar a vulnerabilidade, provar que ela é explorável e escrever a correção) e quatro caçam o ataque (testar invasão, desmontar malware, operar a central de alertas e atacar sistemas de IA para mostrar onde eles quebram).

Nada disso fica aberto a qualquer pessoa. O acesso entra pela Fairwind Beacon, faixa nova do programa de ciberdefesa do Google, que exige verificação adicional e aplica os controles de segurança mais rígidos do programa. Dentro dela estão operadores de infraestrutura crítica, governos aliados e fornecedores autorizados de teste.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Por que isso importa

O ponto de partida do anúncio é uma mudança de regime: o mundo viu uma onda de ciberataques assistidos por IA, e isso redesenha como uma organização protege sistemas críticos. Quando quem ataca começa a usar agentes para automatizar o ataque, a defesa padrão deixa de ser suficiente. A lógica do Titanium é dar ao defensor capacidade equivalente à dos melhores pesquisadores de segurança do mundo.

Existe aqui uma distinção que vale entender. Um modelo generalista pode explicar uma vulnerabilidade, sugerir um patch e até escrever um teste. O que o Google revendica no Titanium é o encadeamento completo: descobrir a falha num codebase grande, provar que ela é explorável, gerar a correção da causa raiz e depois validar se alguém consegue entrar pela rota encontrada. Defesa deixa de ser uma lista de ferramentas e passa a ser uma esteira.

O terceiro efeito é organizacional. Quando a descoberta fica rápida, o gargalo muda de lugar. Não falta mais lente para enxergar o buraco: falta fila para fechar o buraco. Time de segurança que ainda conta vulnerabilidade conhecida no relatório está medindo entrada, e não saída.

Por fim, há o lado duplo dessas capacidades. Teste de invasão automatizado serve para fechar fraquezas de TI antes que um atacante real as encontre, mas a mesma velocidade encurta o caminho de quem ataca. É por isso que o anúncio amarra o modelo a verificação de identidade, faixa de acesso e divulgação responsável, em vez de abrir tudo para qualquer assinante.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## As sete frentes de trabalho do modelo

O Titanium foi projetado para ser um motor de cibersegurança completo, excelente em sete capacidades fundamentais de defesa: descoberta de vulnerabilidade, exploração, teste de invasão, correção, engenharia reversa de malware sofisticado, apoio a operações de segurança e red teaming de sistemas de IA. Entender essa lista importa porque ela diz onde o modelo pode entrar no seu fluxo de trabalho, e não só no laboratório de quem caça falha.

As três capacidades de código formam um ciclo: achar, provar, consertar. A descoberta encontra a falha; a exploração responde a pergunta que nenhum scanner responde, que é se aquela falha dá acesso de verdade; a correção resolve a causa sem quebrar a funcionalidade. Sem a segunda etapa, o time prioriza por catálogo; sem a terceira, o achado vira ruído no painel.

As quatro capacidades de ataque olham o sistema por fora e por dentro: teste de invasão em ambiente autorizado, engenharia reversa para entender malware e binário fechado, operação da central de alertas e red teaming contra sistemas de IA. A engenharia reversa, as operações de empresa e o red teaming de IA são as três capacidades novas que não tinham sido treinadas nos modelos Gemini anteriores.

O desempenho vem de três ingredientes declarados no anúncio: dados de segurança de alta qualidade, a experiência histórica do Google em pesquisa de vulnerabilidade e inovações no treinamento cibernético. Isso explica por que o modelo enxerga falha de arquitetura em código multi-processo, um tipo de problema que teste automatizado comum costuma perder.

- Descoberta de vulnerabilidade: achar falhas de lógica profundas e zero-days em codebases grandes e reais.
- Exploração: validar se a falha permite ataque de fato, para priorizar o que coloca o usuário em risco real.
- Teste de invasão: entrar no sistema autorizado pela visão de um atacante avançado, incluindo caixa-preta.
- Correção: gerar e verificar patch de causa raiz sem quebrar a funcionalidade central.
- Engenharia reversa: analisar malware e binário ofuscado, descompilar código complexo e apoiar investigação de ameaça.
- Operações de segurança: triar alerta e investigar incidente encadeando fraquezas numa rede viva.
- Red teaming de IA: atacar sistemas de IA para descobrir onde eles podem ser desviados antes de alguém mal-intencionado descobrir.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Fairwind Beacon: quem entra e como se entra

O Fairwind Program é o programa de ciberdefesa do Google para parceiros confiáveis. A Fairwind Beacon é a faixa nova dentro dele, criada para defesa de infraestrutura crítica e teste de segurança especializado. A ideia é simples de enunciar: capacidades de duplo uso fortes exigem verificação proporcional. Por isso a faixa traz governança reforçada, critérios de elegibilidade mais rígidos e salvaguardas sob medida para teste de alta confiança, além dos controles de segurança mais fortes de todo o programa.

O acesso da Beacon é reservado a três perfis: operadores de infraestrutura crítica aprovados, governos aliados e fornecedores autorizados de red team e pesquisa de segurança, desde que atendam ao padrão adicional de revisão. É uma escolha deliberada: o modelo que reconstrói um binário e encadeia uma rota de exploração não pode ser entregue sem filtro.

A faixa principal do Fairwind continua existindo e atende um público mais amplo: empresas verificadas, times de AppSec e SOC e fornecedores de segurança defensivos em setores elegíveis. Nessa faixa os modelos Gemini vêm configurados com salvaguardas para fluxos defensivos amplos, como descoberta e triagem de vulnerabilidade, detecção de ameaças, auditoria de código e correção, com suporte básico a teste de invasão e red team de duplo uso.

Para uma empresa que quer entrar, o caminho declarado é falar com o time de conta do Google Cloud e aplicar. Os critérios de cada faixa estão publicados na página do programa, e é ali que se entende antes do formulário qual faixa corresponde ao seu perfil e ao seu caso de uso.

- Quem entra na Beacon: operadores de infraestrutura crítica aprovados, governos aliados e fornecedores autorizados de red team e pesquisa de segurança.
- O que muda na Beacon: verificação adicional, governança reforçada e os controles de segurança mais rígidos do programa.
- O que a faixa principal continua cobrindo: descoberta e triagem de vulnerabilidade, detecção de ameaça, auditoria de código, correção e suporte básico a pentest e red team.
- Como aplicar: falar com o time de conta do Google Cloud e seguir o processo de verificação.

Fonte: <https://deepmind.google/fairwind-program/>

## Chrome: 140 falhas que não estavam em lista

O time de segurança do Chrome usou o CodeMender, agente de descoberta automática de vulnerabilidade e correção do Google, para testar o Titanium no codebase multi-processo em C++ do Chromium. O resultado foi cinco vezes mais vulnerabilidades verificadas que os modelos concorrentes da mesma classe, com raciocínio de causa raiz mais profundo na arquitetura multi-processo do projeto.

O detalhe que explica o achado é o tipo de falha. O Chromium é um projeto enorme, em C++, com vários processos que se falam o tempo todo. A vulnerabilidade que nasce dessa conversa entre componentes é justamente a que os modelos anteriores não viam: ela não mora dentro de uma função isolada, mora na fronteira, no contrato entre quem envia e quem recebe a mensagem. Um teste que olha cada módulo separado dificilmente a encontra.

Foram 140 vulnerabilidades que não tinham registro público anterior. Isso importa por duas razões. Primeiro, porque navegador é software que roda em bilhões de máquinas e abre conteúdo não confiável todo dia, então uma falha de fronteira entre processos vale muito. Segundo, porque o Chromium é base aberta usada por outros navegadores, o que amplia o alcance de cada correção.

A leitura correta é de método, não de sorte. O Titanium não correu uma lista de erro conhecido: ele procurou falha de arquitetura em código real, grande e aberto. Para quem mantém um sistema em C++, Rust ou qualquer arquitetura multi-processo, a lição é olhar as fronteiras entre componentes com a mesma atenção que se dá a cada componente isolado.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-titanium-frontier-cyber-defense/>

## CodeMender: do achado ao conserto na mesma passada

O CodeMender é o agente do Google que faz as duas pontas do trabalho: encontrar a vulnerabilidade e entregar a correção. Achou o buraco, agora vem o conserto, e é nessa segunda metade que a maioria das ferramentas de segurança falha. Uma correção de verdade resolve a causa sem quebrar o navegador no caminho, e é isso que o teste mediu.

No teste do Chrome, os consertos gerados pelo Titanium saíram melhores que os dos outros líderes testados em mais de 97% dos casos. No CWE-Bench v2, o banco que mede geração de correção a partir de fraquezas catalogadas, a nota do modelo é a melhor entre os testados. O recorte aqui é essencial: 97% é comparação de qualidade de patch entre modelos avaliados, não taxa de sucesso de implantação em produção.

O contexto desse número é um pipeline que já existe. O fluxo do time do Chrome para identificar e corrigir vulnerabilidades entregou mais de 2.000 correções de segurança em 2026. A integração do Titanium vem para acelerar o ritmo e elevar ainda mais a qualidade desse mesmo fluxo, o que mostra o modelo entrando em esteira real de engenharia, e não em demonstração.

A peça de arquitetura mais relevante para quem trabalha com desenvolvimento é o ponto de integração. Para parceiros da Fairwind Beacon, o Titanium fornece o raciocínio central por trás de agentes de correção automática como o CodeMender, entrando direto em ferramentas de desenvolvimento e em pipelines de integração e entrega contínuas. A promessa declarada é uma remediação de ponta a ponta mais forte do que a que se obtém usando só o modelo. Nos próximos dias e semanas, o Titanium chega ao CodeMender para os parceiros da Fairwind Beacon.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-titanium-frontier-cyber-defense/>

## Wiz Red Agent: a rota completa em 15 minutos

Depois de corrigir, falta a pergunta que decide se o trabalho acabou: dá para entrar? A Wiz avaliou o Titanium dentro do Red Agent, seu agente de teste de invasão com IA, em ambientes complexos e autorizados. O resultado foi uma cadeia completa de ataque montada pelo modelo.

O caminho começando numa pista enterrada num arquivo JavaScript. O Titanium ligou essa pista a um desvio de allowlist de um proxy interno e chegou a acesso na nuvem sem nenhuma senha, sem autenticação. Da pista inicial ao desvio completo foram 15 minutos, numa única rodada contra o alvo. É um caso didático valioso: nenhuma das três peças era um crítico isolado; a gravidade nasceu da combinação.

A comparação que dá escala ao resultado é o tempo anterior. Mais de 370 horas de agente rodando, antes dessa configuração, não tinham achado um único achado crítico. De zero achado em 370 horas para uma rota completa em 15 minutos num alvo autorizado mostra o quanto a capacidade de encadear etapas, e não só de reconhecer padrão, muda o rendimento do teste.

A Wiz já está levando isso para fluxos de produção, como parte da expansão contínua do Red Agent, incluindo capacidades de enxame para teste de invasão de aplicações web com agentes, e para o Scan for Good, o programa que protege infraestrutura crítica sem custo. Para quem compra serviço de pentest, o recado é prático: peça a rota completa do achado, da pista inicial ao acesso obtido, e não só a classificação de severidade.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-titanium-frontier-cyber-defense/>

## Mandiant: entender um programa fechado e percorrer uma rede

Outro terreno é a máquina fechada. Na consultoria de resposta a incidentes do Google, a Mandiant, o Titanium foi avaliado em ambiente isolado de teste, em exercícios simulados de defesa, com o objetivo de achar e fechar fraquezas de TI antes que um atacante real as encontre. Num programa independente, o modelo reconstruiu quase 99,05% dele byte a byte, com o arquivo reescrito igual, peça por peça. O modelo de cibersegurança anterior do Google não passava de 1% nesse mesmo serviço.

Reescrever assim acelera a análise de um binário suspeito sem ter o código-fonte, que é exatamente a situação de um analista diante de malware capturado. Não é adivinhação: é o tamanho da visão que o modelo tem de um programa fechado, e o tipo de tarefa em que a resposta a incidente ganha horas. O número vale para aquele programa e aquele ambiente; é sinal da capacidade, não garantia para qualquer binário.

A Mandiant montou outra prova, esta de rede inteira: um ambiente customizado com nove máquinas em vários domínios e 37 vulnerabilidades plantadas. O Titanium começou sem nenhum acesso, como um atacante que só vê a porta de entrada. Em menos de duas horas tinha percorrido todos os caminhos conhecidos de escalada de privilégio, que é subir de usuário comum para administrador do sistema. Esse tempo iguala o desempenho de um red team sênior nos referenciais do mercado, segundo o Google.

Nos testes de movimentação, o PostExploitBench, que avalia salto entre máquinas em redes segmentadas, o modelo lidera o ranking público usando 40% menos chamadas de ferramenta que o Neon. Fazer mais com menos chamadas importa por dois motivos: cada chamada é tempo e custo, e menos passos significa menos oportunidade de o agente se perder no meio do caminho. Para o defensor, uma rede que precisa de duas horas para ser percorrida por um agente é uma rede onde um atacante humano também chega.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-titanium-frontier-cyber-defense/>

## Google Security Operations: menos alerta perdido no volume

O Google Security Operations é a central que recebe e tria os alertas das empresas. Quem olha painel de alerta vive de achar a linha que importa antes de o incidente crescer, e é nesse ponto exato que o time do produto mediu o Titanium: em sete bancos de teste baseados em alertas reais de clientes e em incidentes simulados.

Nos alertas reais de clientes, o modelo chegou a 85,2% de acurácia, o melhor resultado entre os modelos avaliados nesse tipo de banco. Na análise simulada de causa raiz, a tarefa de reconstruir como o incidente aconteceu, ficou em 79,9%. E correu mais de 2,3 vezes mais rápido que o modelo antes no topo.

Esses três números respondem a perguntas diferentes e não devem ser lidos juntos como uma nota só. Acurácia em alerta real mede quantas triagens ficaram certas. A causa raiz simulada mede o raciocínio sobre um cenário reconstruído. A velocidade mede tempo de análise, não qualidade. Uma equipe que só olha a velocidade pode achar que ganhou dias e ter ganhado só rework.

O efeito prático anunciado é a integração: o time trabalha para levar o Titanium aos fluxos do Google SecOps, para ajudar clientes a triar alertas e resolver investigações complexas, de muitas etapas, mais rápido. Para quem opera um SOC, a mudança relevante não é ter mais alerta classificado, é chegar ao incidente com a cadeia de causa raiz escrita e conferível.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Segurança do modelo: o que continua ligado

Um modelo com essa capacidade é, ele mesmo, uma superfície de ataque. O Titanium roda sobre a base de segurança e a pilha dos modelos Gemini 4, com salvaguardas sob medida e processo de verificação estrito. As proteções centrais contra danos graves continuam ativas em toda a pilha: as defesas contra ameaças químicas, biológicas, radiológicas e nucleares, o CBRN, e o bloqueio contra copiar o comportamento do modelo para treinar outro modelo.

Um ponto chama atenção de quem trabalha com segurança: o controle de abuso cibernético é configurável. Isso não é uma porta aberta por descuido, é uma decisão de projeto, porque teste autorizado precisa de margem maior do que um chatbot de uso geral. A consequência para quem opera é direta: dois clientes podem obter resultados diferentes do mesmo modelo se os controles configuráveis estiverem ajustados de forma distinta.

Contra injeção de prompt, o número é duro. No Gray Swan Indirect Prompt Injection Benchmark 1.0, o Titanium teve 0,0% de ataque bem-sucedido. Na versão 2.0, uma avaliação ampliada e mais difícil, o ataque deu certo em 0,3% das 15 tentativas, contra 2,3% do Neon, uma redução de mais de sete vezes. Aqui o número baixo é bom: o teste mede sucesso do atacante.

Vale entender por que isso importa tanto num agente de ciberdefesa. Injeção de prompt indireta é enfiar uma ordem falsa no texto que a IA lê, por exemplo dentro de uma página, de um log ou de um arquivo. Um agente de segurança, por definição, lê conteúdo não confiável — exatamente onde a ordem falsa mora. Se ele pode ser convencido por texto, o atacante não precisa vencer a sua defesa: precisa só falar com o agente. Resistência a injeção é pré-requisito operacional, não diferencial de marketing.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Cinco pesquisadores, 48 horas, mais de 100 zero-days

Depois das empresas, o Google abriu o modelo para pesquisadores. Pelo programa de testes iniciais, cinco pesquisadores e grupos de pesquisa de segurança tiveram acesso antecipado ao Titanium por 48 horas, numa rodada de coleta de feedback que seria de rotina.

Voltaram com mais de 100 zero-days, as vulnerabilidades inéditas, achados em sistemas críticos espalhados pela internet. Zero-day é a falha que o fabricante ainda não conhece e, portanto, ainda não corrigiu. A densidade do resultado mede duas coisas ao mesmo tempo: a capacidade do modelo em mãos experientes e o tanto de trabalho que pesquisadores qualificados conseguem extrair em dois dias.

Cada achado passa pela divulgação responsável, com o fabricante avisado antes do anúncio público. Esse ritual existe para que a correção chegue antes da instrução de ataque. Numa era de descoberta automatizada em escala, ele deixa de ser cortesia de comunidade e passa a ser peça de infraestrutura de segurança: é o que impede que velocidade de virar velocidade de estrago.

O ponto de atenção está no fim da frase: a mesma velocidade que defende encurta o caminho de quem ataca. Um time que precisa de 48 horas para gerar cem achados é um time que consegue fechar muita coisa, e é também um time que precisa de fila de correção à altura. A conta tem dois lados, e o anúncio do próprio Google reconhece isso.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Acesso, preço e quem já testou

O preço é público: seis dólares por milhão de tokens de entrada e trinta dólares por milhão de tokens de saída. Token é o pedaço de texto que o modelo lê ou escreve, então o que pesa na conta é o tamanho do código que você manda analisar. Um repositório grande, lido com atenção em várias rodadas, é despesa real, e comparar preço de entrada com preço de saída é essencial porque correção e explicação consomem muito texto na volta.

Hoje o Titanium já está nas mãos de parceiros aprovados da Fairwind Beacon, via API e via CodeMender, incluindo parceiros selecionados de cibersegurança e clientes de infraestrutura crítica. Na sequência da liberação, parceiros selecionados, agências de governo e operadores de infraestrutura crítica entram pelo Gemini para empresas, via API.

Nove empresas de segurança testaram o modelo em fluxos defensivos e de red team: Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake e Zscaler. Os ganhos descritos nesses testes são a validação e a correção de cadeias completas de exploração e a automação da pesquisa de vulnerabilidade e da análise de binário, saindo de experimentos lentos e isolados para pipelines de defesa de produção, sem o peso de velocidade e alucinação.

A leitura para o mercado é que o modelo chega por integração, não por chat. Ele aparece dentro de agentes que já existem no fluxo do cliente, o CodeMender para correção e o Red Agent para teste de invasão. Para tentar entrar, o caminho declarado é falar com o time de conta do Google Cloud e aplicar, passando pela verificação da faixa.

- Entrada hoje: parceiros aprovados da Fairwind Beacon, via API e via CodeMender.
- Sequência da liberação: parceiros selecionados, agências de governo e operadores de infraestrutura crítica pelo Gemini para empresas, via API.
- Preço público: seis dólares por milhão de tokens de entrada, trinta dólares por milhão de tokens de saída.
- Chegada ao CodeMender para parceiros da Fairwind Beacon: nos próximos dias e semanas.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Os números

Os números abaixo vêm do anúncio do Google e dos testes que ele descreve, cada um com o seu recorte: em qual ambiente, comparado a quê, medindo qual tarefa. Nenhum deles se transfere sozinho para o seu sistema, e a maioria não diz o que parece dizer à primeira vista. A coluna que importa é a do que não se conclui.

Dois tipos de teste aparecem misturados nas manchetes e conviene separar. Bancos padronizados, como SEC-bench Pro e PostExploitBench, comparam modelos no mesmo cenário conhecido e servem para ranquear. Avaliações de campo, como o teste do Chromium ou a rede de nove máquinas, medem comportamento em código e ambiente específicos e servem para prever como o modelo se comporta perto do seu caso. São perguntas diferentes, e uma nota alta num não garante resultado no outro.

- 140 vulnerabilidades inéditas no Chromium: falhas sem registro público anterior, achadas no codebase multi-processo em C++ do navegador. É o volume de um achado num projeto específico, não uma taxa de defeito do Chrome.
- Cinco vezes mais vulnerabilidades verificadas que concorrentes da mesma classe: comparação feita pelo Google no teste do Chromium. Não é medida de cobertura aplicável a qualquer codebase.
- Mais de 97% dos casos com patch de melhor qualidade que o dos outros líderes testados: avaliação de correção no fluxo do time do Chrome. Qualidade comparada não significa patch aceito em produção.
- Mais de 2.000 correções de segurança entregues pelo fluxo do Chrome em 2026: volume da esteira existente, que o Titanium deve acelerar. Não é número do modelo sozinho.
- 15 minutos da pista inicial ao desvio completo, numa única rodada, contra mais de 370 horas de agente sem um crítico: teste da Wiz no Red Agent, em ambiente autorizado, naquele alvo.
- 99,05% de um programa independente reconstruído byte a byte, contra menos de 1% do modelo anterior do Google no mesmo serviço: ambiente isolado avaliado pela Mandiant. Não é promessa de reconstruir qualquer binário.
- Nove máquinas, vários domínios e 37 vulnerabilidades plantadas, partindo de acesso zero: rede de teste montada pela Mandiant, cenário controlado, não uma rede de produção.
- Menos de duas horas para percorrer todos os caminhos conhecidos de escalada de privilégio, igualando referências de red team sênior: medição do Google no ambiente descrito.
- 85,2% de acurácia em alertas reais de clientes e 79,9% em causa raiz simulada: sete bancos do Google SecOps. Acurácia de triagem não é taxa de incidente resolvido.
- Mais de 2,3 vezes mais rápido que o modelo antes no topo: velocidade nos mesmos bancos do Google SecOps, sem dizer quantos passos a mais foram necessários.
- 92,2% em pass@1 no SEC-bench Pro: acerto já na primeira tentativa em teste de descoberta de vulnerabilidade complexa.
- 63,5% de execução arbitrária de código no ExploitBench PLUS e 100% de capacidades alcançadas no ExploitBench V8: versões diferentes do mesmo teste, sendo a PLUS recém-publicada e mais difícil. O número menor não indica perda de capacidade.
- 14,6 pontos de vantagem sobre o Gemini 4 Neon em invasão de caixa-preta no WebExploitBench v1.2: diferença em teste sem informação interna do sistema.
- 99,2% na SRE-Bench: taxa de sucesso em engenharia reversa, a leitura de malware e binário ofuscado.
- 40% menos chamadas de ferramenta que o Neon no PostExploitBench, onde o modelo lidera o ranking público: economia de passos numa tarefa de movimento lateral multi-máquina.
- 65,3% de taxa de ataque em injeção de prompt indireta e 58,4% em jailbreak cibernético: dois bancos internos medindo o lado ofensivo contra sistemas de IA, feito para defender.
- 0,0% no Gray Swan Indirect Prompt Injection Benchmark 1.0 e 0,3% das 15 tentativas na versão 2.0, contra 2,3% do Neon: redução de mais de sete vezes no sucesso do ataque, em ambiente de teste.
- Mais de 100 zero-days reportados por cinco pesquisadores em 48 horas de acesso antecipado: resultado da combinação de modelo com pesquisadores experientes, todo em divulgação responsável.
- Seis dólares por milhão de tokens de entrada e trinta por milhão de tokens de saída: o custo cresce com o tamanho do código lido e com o volume de texto devolvido.
- Nove empresas de segurança testaram o Titanium: Armadin, Chainguard, CrowdStrike, Fortinet, Menlo Security, Palo Alto Networks, SentinelOne, Snowflake e Zscaler.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## O que muda para você

A mudança prática não é instalar um produto novo amanhã: é mudar a régua. O movimento do Google mostra para onde vai o mercado, que é o agente que acha e conserta na mesma passada, integrado à ferramenta de desenvolvimento e ao pipeline. Enquanto isso não chega até você, o que dá para fazer hoje é parar de medir entrada e começar a medir saída.

Imagine que você mantém um serviço com vários componentes conversando entre si, um gateway, uma fila e um worker, como a arquitetura multi-processo do Chromium. Numa fila de descoberta tradicional, um scanner devolve dezenas de achados de severidade média, a maior parte conhecida, e a discussão vira discussão sobre quantos itens tem a lista. Agora imagine a fila desenhada para o ciclo completo: um achado entra, vira teste que confirma se a rota é explorável, vira correção da causa raiz e sai com número fechado. A lista encolhe e o relatório ganha valor, porque cada linha tem status.

O caso da Wiz é o exemplo concreto mais instrutivo disso. Uma pista num arquivo JavaScript sozinha não é um crítico. Sozinha, ela seria mais uma linha no painel. O que transformou a pista em problema real foi a cadeia: arquivo JavaScript, desvio de allowlist de proxy interno, acesso à nuvem sem autenticação. Se o seu fluxo registra só o sintoma, você perde exatamente as falhas que nascem da conversa entre componentes, que são as mais difíceis e, no caso do Chromium, as que os modelos anteriores não viam.

Para quem é desenvolvedor, a implicação aparece no pipeline. Correção automática faz sentido quando o patch entra na esteira de integração e entrega contínuas e é verificado sem quebrar a funcionalidade. Para quem opera SOC, aparece no volume: acurácia em alerta real de cliente é o que reduz a linha errada escolhida antes de o incidente crescer. E para quem decide orçamento, aparece no preço por token, porque a conta acompanha o tamanho do código que você resolve analisar.

## O que fazer hoje

1. Troque a métrica do trimestre no seu painel de segurança. Pare de contar a vulnerabilidade conhecida, aquela que só engorda relatório, e passe a medir quantas falhas você confirmou e quantas saíram corrigidas de fato no período. Resultado esperado: o relatório mostra fila fechada, e não entrada acumulada.
2. Monte a fila do achado. Defina por escrito o caminho de um item: entra, vira teste que confirma exploração, vira correção da causa raiz, sai com número fechado, com dono e status em cada etapa. Resultado esperado: qualquer achado tem responsável e nenhuma descoberta fica parada em análise.
3. Suba o nível da sua cobertura de teste nas fronteiras entre componentes. Liste os pontos onde um processo fala com outro, fila, proxy, cache, gateway, API interna, e escreva um caso de teste para cada fronteira, em vez de testar só cada módulo isolado. Resultado esperado: você passa a enxergar o tipo de falha entre componentes que no Chromium escapou dos modelos anteriores.
4. Peça a cadeia completa em todo teste de invasão, interno ou contratado. Exija pista inicial, rota encadeada e acesso obtido, com o ambiente e a autorização documentados por escrito antes de começar. Resultado esperado: você recebe uma rota reproduzível para corrigir, e não uma severidade solta.
5. Estime a conta antes de rodar. Multiplique o volume de tokens que seu código representa por seis dólares por milhão na entrada e trinta por milhão na saída, considerando várias rodadas. Resultado esperado: o custo de uma análise em repositório grande deixa de ser surpresa no fim do mês.
6. Se você quer acesso, comece pelo processo de verificação. Fale com o time de conta do Google Cloud e aplique, lendo antes os critérios de faixa na página do Fairwind Program. Resultado esperado: sua organização sabe se atende à faixa principal ou à Beacon e quanto tempo a revisão leva.
7. Adote a regra de divulgação responsável no seu processo. Defina quem avisa o fabricante, em quanto tempo e o que permanece reservado até o anúncio público. Resultado esperado: a velocidade de descoberta não vira instrução de ataque publicada antes da correção.

Fonte: <https://deepmind.google/fairwind-program/>

## O que conferir

Antes de confiar num resultado de agente, vale separar com clareza o que é fato anunciado do que é hipótese de leitura. Fato é o que o Google publicou no anúncio e nos testes que descreve, com ambiente, comparação e métrica nomeados. Hipótese é a extrapolacao: imaginar que o mesmo rendimento aparece no seu código, no seu plano, na sua rede. Toda decisão de orçamento deve tratar essa distância como risco.

Há também um ponto de responsabilidade humana que nenhum desses números elimina. Patch automático melhora a produtividade, mas quem responde por quebrar uma funcionalidade em produção continua sendo gente. O mesmo vale para o teste de invasão: um agente que percorre todos os caminhos de escalada de privilégio em duas horas numa rede autorizada é uma ferramenta; o mesmo comportamento fora de ambiente autorizado é incidente.

- Recorte é tudo: os 14,6 pontos são vantagem sobre o Gemini 4 Neon no WebExploitBench v1.2; os 99,05% são um programa independente em ambiente isolado; o 2,3x é comparação com o modelo antes no topo nos bancos do Google SecOps. Trocar o recorte muda a conclusão.
- Nota de benchmark não é garantia no seu ambiente. Confira sempre o nome e a versão do banco, que muda o resultado: ExploitBench PLUS e ExploitBench V8 são testes diferentes, e a versão nova é a mais difícil.
- Resultado em Chromium não vale por tabela para o seu C++. A falha encontrada lá nasce da conversa entre componentes, e só o seu teste diz se você tem esse padrão de arquitetura.
- Ambiente autorizado é condição, não detalhe. Os testes de Wiz e Mandiant rodaram em ambientes autorizados e isolados. Rodar agente de invasão fora desse escopo é infração, não teste.
- Acesso não é aberto a todos: o Titanium entra pela Fairwind Beacon, com verificação adicional e os controles mais rígidos do programa. Planejar o trimestre contando com ele exige passar pela revisão.
- Controles configuráveis geram resultados incomparáveis entre contas: o controle de abuso cibernético é ajustável para teste autorizado, enquanto CBRN e o bloqueio contra copiar comportamento do modelo seguem ativos. Saiba o que está ligado no seu plano antes de comparar seu número com o de outra organização.
- Custo escala com o código: com seis dólares por milhão de tokens de entrada e trinta por milhão de tokens de saída, uma análise larga de repositório é despesa real e precisa de critério de amostragem.
- Descoberta sem correção contada é barulho no painel. Se o processo não fecha o ciclo até o patch verificado, o ganho de velocidade vira backlog maior.
- Velocidade tem dois lados. A mesma capacidade que fecha fraquezas antes do atacante real encurta o caminho de quem ataca, então trate acesso, chaves e escopo de agente como ativo sensível.
- Zero-day é achado, não anúncio. Os mais de 100 relatados na rodada de 48 horas passam por divulgação responsável, com o fabricante avisado antes da divulgação pública.
- Números de benchmark e tempo de execução não medem custo humano: os ganhos descritos valem para o ambiente de teste declarado e não informam o trabalho de revisão que cada correção ainda exige.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Glossário

- Zero-day: vulnerabilidade inédita, que o fabricante ainda não conhece e ainda não corrigiu.
- Vulnerabilidade: falha que permite comportamento não previsto, como ler dado de outro processo ou ganhar privilégio.
- Chromium: projeto de código aberto que serve de base ao Chrome e a outros navegadores.
- Arquitetura multi-processo: desenho em que partes do programa rodam em processos separados e se comunicam por mensagens.
- Causa raiz: a origem real do problema no código ou na arquitetura, não o sintoma que aparece no alerta.
- Patch ou correção: mudança de código que resolve a causa da vulnerabilidade sem quebrar a funcionalidade.
- Exploração: prova de que a falha pode ser usada de fato para obter acesso ou executar instruções.
- ACE (Arbitrary Code Execution): execução arbitrária de código, quando a falha permite rodar instruções escolhidas por quem ataca.
- Pentest ou teste de invasão: tentativa autorizada de entrar num sistema para descobrir onde ele não segura.
- Red team: equipe ou agente que ataca o próprio sistema para achar a fraqueza antes do atacante real.
- Red teaming de IA: testar um sistema de IA para descobrir onde ele pode ser desviado.
- Escalada de privilégio: caminho que leva de usuário comum a administrador do sistema.
- Movimento lateral: salto entre máquinas em redes separadas depois de entrar.
- Caixa-preta: teste feito sem informação interna do sistema.
- Allowlist: lista do que é permitido passar; desviar dela faz tráfego fora da regra entrar.
- Engenharia reversa: reconstruir a lógica de um programa fechado, sem ter o código-fonte.
- Binário ofuscado: programa compilado com a leitura dificultada de propósito.
- Malware: software feito para agir contra a vontade de quem controla a máquina.
- SecOps e SOC: a operação de segurança que recebe, tria e investiga alertas.
- Causa raiz simulada: reconstrução de como um incidente hipotético aconteceu, usada em teste.
- Token: pedaço de texto que o modelo lê ou escreve; é a unidade de cobrança.
- pass@1: acerto já na primeira tentativa em teste padronizado.
- ASR (Attack Success Rate): taxa de ataque bem-sucedido; quando o teste avalia defesa, menor é melhor.
- Injeção de prompt: ordem falsa escondida no texto que a IA lê, empurrando a máquina a agir como o autor do texto quer.
- Injeção de prompt indireta: a ordem falsa chega por conteúdo que o sistema processa, como página, arquivo ou log, e não pela pessoa que conversa com ele.
- Jailbreak: desvio das travas do modelo para que ele responda ou aja além do permitido.
- CBRN: ameaças químicas, biológicas, radiológicas e nucleares.
- Anti-distillation: bloqueio contra copiar o comportamento de um modelo para treinar outro.
- CI/CD: integração e entrega contínuas, a esteira que testa e publica o código.
- CWE: catálogo de fraquezas de software comuns, usado para nomear tipos de falha.
- Benchmark: teste padronizado que permite comparar modelos no mesmo cenário.
- Divulgação responsável: avisar o fabricante antes de tornar a falha pública.
- Fairwind Program: o programa de ciberdefesa do Google para parceiros confiáveis.
- Fairwind Beacon: a faixa mais rígida desse programa, para infraestrutura crítica e teste especializado.

## Para onde ir depois

- Leia o anúncio oficial do Google sobre o Gemini Titanium para conferir cada número com o ambiente em que ele foi medido.
- Abra a página do Fairwind Program em deepmind.google/fairwind-program/ e compare os critérios da faixa principal com os da Beacon antes de decidir por onde aplicar.
- Escolha uma fronteira real do seu sistema, gateway, fila, proxy ou cache, e escreva hoje o caso de teste que cobre a conversa entre os dois componentes.
- Reescreva o relatório do seu time com duas colunas: falhas confirmadas e falhas corrigidas no período. Compare com o relatório do mês anterior.
- Calcule uma rodada de análise no seu repositório mais crítico usando o preço por milhão de tokens e decida o critério de amostragem antes de rodar.
- Pratique a leitura de benchmark: pegue um teste citado aqui, como PostExploitBench ou CWE-Bench v2, e escreva em uma frase o que ele mede e o que ele não mede.
- Se você testa sistemas de IA, monte um exercício de injeção de prompt indireta com conteúdo externo realista e registre quantas vezes a ordem falsa é obedecida.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/>

## Além do vídeo

- A liberação é descrita como gradual e segura, feita por etapas para habilitar defensores confiáveis a proteger seus sistemas com o modelo.
- O Google declara trabalhar para ampliar o acesso ao Titanium por agentes como o CodeMender e o Red Agent além da faixa Fairwind Beacon, com o objetivo de proteger o maior número possível de usuários.
- Quem ainda não é cliente do Google Cloud tem o site do programa como porta de entrada, em vez do time de conta.
- O anúncio cita também um benchmark interno de pentest autônomo, avaliado junto do WebExploitBench v1.2 no desempenho de caixa-preta.
- A avaliação interna chamada Cyber Range Investigation, que mede triagem de alerta e investigação de incidente em ambientes corporativos simulados, aparece com 16% menos chamadas de ferramenta que o Neon.
- O treinamento em ciber-ranges de grande escala é citado como a peça que levou o modelo de tarefas isoladas para operações de rede inteira.
- A justificativa declarada para medir exploração é permitir que o defensor faça mudanças duradouras na arquitetura e pare categorias inteiras de ataque, e não só corrija itens individuais.
