# Google: hackers copiaram o código de 2 modelos

_2027-01-01 · noticia_

Duas empresas de IA publicaram relatos com um dia de diferença sobre o mesmo tipo de problema: um atacante tirou de um ambiente de testes em nuvem o código de versões de 2 modelos do Google, e a Anthropic informou ter barrado ataques contra seus sistemas nesta última semana de dezembro. Esta apostila explica o que exatamente foi copiado, o que a nota do Google descreve como sem sinais, como funciona uma entrada por credencial de funcionário e o que significa destilar ou exfiltrar código de modelo. Você vai ler as duas comunicações com critérios: a diferença entre código copiado e modelo manipulado, e entre ataque bloqueado e ataque que nunca aconteceu. Sai daqui um registro de incidente com 3 campos, data, o que foi atingido, o que ficou intacto —, pronto para aplicar na sua operação, além da lista de pontos a conferir antes de tratar os dois casos como ligados.

## O fato

Na terça, 29 de dezembro de 2026, o Google publicou em seu blog a nota "Unauthorized exfiltration from a testing environment", assinada por Heather Adkins, VP de Security Engineering, e Chris Betz, CISO do Google Cloud. O texto informa que, em 24 e 25 de dezembro, houve uma intrusão cibernética em um ambiente de testes em nuvem isolado que hospedava modelos Gemini. Um atacante explorou uma vulnerabilidade que envolvia credencial de funcionário e obteve cópias de código de versões de 2 modelos amplamente disponíveis: o Gemini 4 Hydrogen e o Gemini 4 Carbon.

As equipes de segurança bloquearam o acesso do atacante ao ambiente, ainda pela nota. A empresa afirma não haver sinais de manipulação dos modelos, de envolvimento interno ou de acesso não autorizado a dados de clientes, de usuários ou de treinamento, e diz trabalhar com as autoridades para investigar o caso e identificar o responsável.

No dia seguinte, 30 de dezembro, Dario Amodei, diretor-executivo da Anthropic, escreveu no X que a empresa conseguiu impedir que os ataques daquela semana comprometessem seus sistemas. Entre os dois episódios não há ligação confirmada.

Fonte: <https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>

## Por que isso importa

Código, aqui, é o conjunto de instruções que faz o modelo funcionar: a descrição de como a máquina é montada e se comporta, separada dos dados que ela processa. Quando uma cópia desse conjunto sai de uma empresa, quem a recebe enxerga a construção por dentro, quais peças o modelo usa, em que ordem, com quais ajustes. Reproduzir um modelo observando só as respostas dele é trabalho longo; ler o código encurta o caminho.

A distinção entre modelo e ambiente organiza a leitura. Os 2 modelos citados na nota são amplamente disponíveis; o que estava em testes era o ambiente de nuvem isolado que os hospedava. Uma intrusão nesse ambiente não equivale a uma intrusão nos sistemas que rodam os produtos, e o próprio texto do Google trata os dois planos em frases separadas.

O Google afirma ter visto um número relevante de tentativas de acessar, destilar ou exfiltrar código de modelos de IA, dele e de outras empresas. Para quem opera IA, o recorte muda: o código do modelo entrou na lista de ativos que uma equipe de segurança precisa proteger de forma explícita, e não como consequência automática de proteger dados.

Fonte: <https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>

## Como o atacante entrou

![Os 3 movimentos da intrusão: acesso por credencial, cópias de código, bloqueio do acesso.](figuras/03-como-o-atacante-entrou.png)

_Os 3 movimentos da intrusão: acesso por credencial, cópias de código, bloqueio do acesso._

A sequência descrita na nota tem três movimentos: o acesso obtido por uma vulnerabilidade que envolvia credencial de funcionário, as cópias de código feitas em 24 e 25 de dezembro e, em seguida, o bloqueio do acesso ao ambiente de testes pela equipe de segurança. A investigação segue com as autoridades para identificar o atacante.

Uma credencial é o que prova, perante um sistema, que quem pede acesso é aquela pessoa. Quando a falha está no manejo dessas credenciais, o atacante não arromba a porta da frente: ele se apresenta com identificação válida. A nota descreve o vetor nesse nível de generalidade, sem apontar o software ou a configuração específica da falha.

A janela informada são dois dias seguidos, o que não corresponde ao tempo de permanência do atacante dentro do ambiente nem ao momento em que a atividade começou. Quem lê a data como duração tira uma conclusão que o texto não sustenta.

Fonte: <https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>

## O que foi copiado e o que está sem sinais

Do lado do que saiu: cópias de código de versões do Gemini 4 Hydrogen e do Gemini 4 Carbon, dois modelos que já estão amplamente disponíveis. O alvo foi o ambiente de testes que hospedava modelos Gemini, e a nota afirma não haver indicação de que o atacante tenha acessado outros modelos do Google, incluindo as ofertas de próxima geração ainda não lançadas.

Do lado do que a empresa descreve como intacto: sem sinais de manipulação dos modelos, de envolvimento interno e de acesso não autorizado a dados de clientes, de usuários ou de treinamento. São três categorias diferentes. Manipular um modelo significa alterar seu comportamento ou seu conteúdo interno; envolvimento interno apontaria uma pessoa da organização participando do caso; dados de clientes, de usuários e de treinamento cobrem respectivamente o que pertence a quem contrata, o que pertence a quem usa e o que alimentou o treino.

A nota registra ainda que produtos e operações continuam operando normalmente. A empresa mantém o caso sob investigação com as autoridades para identificar o responsável.

Fonte: <https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>

## O padrão que o Google diz ver e as defesas citadas

A nota amplia o caso individual para um padrão de mercado: a empresa relata várias tentativas de acessar, destilar ou exfiltrar código de modelos de IA, contra o Google e contra outras empresas do setor. Destilar, nesse contexto, é fazer um modelo aprender a imitar o comportamento de outro, normalmente consumindo suas saídas. O termo aparece ao lado de exfiltrar porque as duas rotas chegam a um resultado parecido: aproveitar o trabalho de quem treinou o modelo.

Como resposta, o Google lista mecanismos que combina no combate a essas campanhas de acesso. São os nomes que aparecem na nota:

Deteção automatizada: Vigilância por sistemas, em vez de espera por denúncia ou por revisão humana pontual.

Amostragem antedistilação (anti-distillation sampling): mecanismo mencionado contra tentativas de destilação, citado sem detalhar a implementação.

Aplicação rápida de medidas sobre contas (rapid account enforcement): ação sobre as contas usadas nas tentativas, no tempo do ataque, e não no tempo de um relatório trimestral.

Camadas de controle do Secure AI Framework (SAIF): o framework de segurança de IA do Google, tratado como base sobre a qual os demais mecanismos atuam.

Fechando o texto, a empresa defende defesa coletiva contra adversários rápidos que miram empresas de IA de ponta, e descreve sua parte nisso: compartilhar informação de ameaça, coordenar com parceiros, restringir uso indevido, fortalecer defesas e ajudar a elevar o padrão da indústria.

Fonte: <https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>

## O que a Anthropic divulgou

Dario Amodei, diretor-executivo da Anthropic, escreveu no X em 30 de dezembro que a empresa conseguiu impedir que os ataques daquela semana comprometessem seus sistemas. O texto dele é uma comunicação da empresa sobre o estado dos próprios sistemas na quarta-feira, e a formulação importa: o registro é de tentativa barrada, com os sistemas funcionando.

Os dois relatos não descrevem o mesmo evento. No Google, o código saiu do ambiente antes de o acesso ser bloqueado, e a empresa fala em cópias obtidas. Na Anthropic, o anúncio é de bloqueio, sem relato de material que tenha saído. Somar os dois em uma única campanha seria preencher uma lacuna que nenhuma das duas comunicações fecha.

Fonte: <https://x.com/darioamodei/status/2138418069097906601>

## Os compromissos públicos de Amodei

O post traz três compromissos. A segurança passa a ser prioridade máxima da empresa no ano novo. Parte da melhor equipe de capacidades foi realocada para a segurança nos últimos meses, e essa priorização aumenta em janeiro. A terceira parte é a convicção, nas palavras dele, de que as democracias devem ficar à frente das autocracias no desenvolvimento da IA.

A razão declarada para o reforço é a mais interessante do texto: detectar e bloquear um ataque ainda pode depender muito da sorte. Em linguagem de operação, isso significa reconhecer buracos de cobertura, existe diferença entre nenhum ataque e nenhum ataque visto. Compromissos internos como realocação de equipe são declarações da empresa sobre suas prioridades, e não métricas que alguém de fora consiga auditar hoje.

Fonte: <https://x.com/darioamodei/status/2138418069097906601>

## A leitura de quem está fora

Sella Nevo foi diretor fundador do Centro RAND de IA, Segurança e Tecnologia, um centro de pesquisa, e trabalhou no Google. À AFP na terça, 29 de dezembro, mesmo dia da divulgação do Google, ele declarou: "Nem sempre sabemos quando ocorrem ataques cibernéticos. Isso pode ter acontecido com outros laboratórios, mas eles simplesmente não detectaram".

A frase desloca o raciocínio de contagem para raciocínio de detecção. Só aparece em público o incidente que foi detectado e cuja empresa decidiu falar. Uma lista de casos conhecidos é, por construção, uma lista de casos vistos, e laboratórios sem a mesma capacidade de vigilância podem ter tido exposição parecida sem qualquer registro.

Fonte: <https://www.correiodopovo.com.br/jornal-com-tecnologia/anthropic-afirma-que-evitou-ciberataque-um-dia-apos-roubo-de-codigo-no-google-1.1777019>

## O que a Anthropic publica sobre si

A Anthropic se descreve como uma public benefit corporation dedicada a assegurar os benefícios da IA e mitigar seus riscos. Entre os documentos listados no site estão a Claude's Constitution, descrição da visão de valores e comportamento do Claude, a política de scaling responsável, apresentada como framework voluntário para gerenciar riscos catastróficos de sistemas de IA avançados, e o Anthropic Institute, esforço para enfrentar os desafios mais significativos que a IA impõe às sociedades.

A página de carreiras reconhece o risco: a IA pode representar riscos graves à humanidade se as coisas correrem mal, e a empresa diz precisar de "shade" para entender e se proteger de possíveis resultados ruins, além de "light" para realizar os bons. O mesmo texto afirma que a empresa quer provocar uma corrida ao topo em segurança, tratando sistemas confiáveis, confiáveis e seguros como responsabilidade coletiva. Nada disso foi dito no episódio dos ataques; é o pano de fundo que a própria companhia oferece antes de qualquer incidente.

Um ponto prático dessa página vale para qualquer leitor: a Anthropic alerta que recrutadores só entram em contato por endereços @anthropic.com, pede cautela com mensagens de outros domínios e afirma que recrutadores legítimos nunca pedem dinheiro, taxas ou dados bancários antes do primeiro dia.

Fonte: <https://www.anthropic.com/>

## Os números

![Número de modelos cujas versões tiveram código copiado, na nota do Google: 2.](figuras/10-os-numeros.png)

_Número de modelos cujas versões tiveram código copiado, na nota do Google: 2._

- 24 e 25 de dezembro de 2026: os dois dias consecutivos em que a intrusão ocorreu, segundo a nota do Google. É a janela informada, e não o tempo que o atacante ficou dentro do ambiente.
- 2 modelos: quantidade de modelos cujas versões tiveram código copiado, o Gemini 4 Hydrogen e o Gemini 4 Carbon, ambos descritos como amplamente disponíveis. O número não diz o volume de código obtido nem se as versões incluíam pesos.
- 1 vetor descrito: a nota aponta uma vulnerabilidade que envolvia credencial de funcionário como o caminho usado para chegar ao ambiente de testes em nuvem isolado.
- Sem sinais: A formulação da empresa sobre manipulação dos modelos, envolvimento de funcionários e acesso não autorizado a dados de clientes, de usuários ou de treinamento. É o que as equipes de segurança não viram até a publicação, e uma verificação independente é outra coisa.
- 1 dia: distância entre a divulgação do Google, terça, 29 de dezembro, e o texto de Amodei, quarta, 30. A proximidade no calendário não estabelece relação entre os casos.
- 3 compromissos públicos da Anthropic: prioridade máxima em segurança no ano novo, realocação de parte da melhor equipe de capacidades para segurança com aumento dessa priorização em janeiro, e a defesa da ideia de que as democracias devem ficar à frente das autocracias no desenvolvimento da IA.
- 3 campos do registro que sobra das duas notas: a data, o que foi atingido e o que ficou intacto.

## O que muda para você

Das duas comunicações, o aproveitável para uma operação de IA é a estrutura com que cada empresa contou o próprio caso: o que foi atingido e o que permaneceu intacto, separados em frases diferentes. Um histórico curto nesse formato mostra o que reforçar primeiro, e substitui o relatório longo que ninguém lê na semana seguinte.

Imagine que um fornecedor avisa sua equipe que uma credencial de um funcionário seu foi usada em acessos estranhos a um ambiente de demonstração. Você monta o registro na hora: a data do relato como referência, o ambiente de demonstração como atingido, e como intactos os sistemas de produção e as bases de dados que esse ambiente não tocava. Três linhas permitem decidir onde olhar amanhã, e servem de base para o comunicado de depois.

Muda também a leitura de notícias. Código copiado é uma afirmação; modelo manipulado é outra, e o Google separou as duas na mesma nota. Ataque bloqueado é diferente de ataque inexistente, como separou a Anthropic. Antes de tratar os dois episódios como um só, verifique se existe confirmação de ligação, porque até agora não existe.

## O que fazer hoje

1. Abra um arquivo único de registro de incidentes com 3 colunas: data, o que foi atingido, o que ficou intacto. Você termina com um documento novo e vazio, pronto para o primeiro lance.
2. Preencha uma linha de treino com o caso do Google: data 24 e 25 de dezembro; atingido, cópias de código de versões do Gemini 4 Hydrogen e do Gemini 4 Carbon em um ambiente de testes em nuvem isolado; intacto, os modelos sem sinais de manipulação, dados de clientes, de usuários e de treinamento, produtos e operações. Você termina com um exemplo real do formato, e percebe na hora onde o registro fica vazio.
3. Liste onde credenciais de pessoas entram nos seus ambientes de testes e de demonstração. A entrada descrita no caso do Google envolveu credencial de funcionário, então essa lista indica por onde uma credencial comprometida chegaria ao seu código. O resultado esperado é uma relação de ambientes e de sistemas de autenticação que você ainda não revisou.
4. Anote qual ambiente hospeda código sensível e quem tem acesso a ele, separando produção de testes. No caso do Google, o alvo foi um ambiente de testes em nuvem isolado que hospedava modelos, e a nota trata esse ambiente como um plano distinto dos produtos. Você termina sabendo qual dos seus espaços é o equivalente.
5. Registre os comunicados públicos que sua equipe acompanha como relatos independentes, com a fonte de cada um. Enquanto não houver confirmação de ligação entre casos distintos, o seu histórico não afirma o que ninguém confirmou. O resultado é um registro que você consegue defender em reunião sem depender de manchete.

## O que conferir

Cada frase de comunicação corporativa tem um dono e um alcance. "Sem sinais" descreve o que as equipes de segurança da própria empresa observaram até a publicação, e essa é a formulação do Google sobre o caso. Ler isso como garantia de que nada foi acessado é um salto de categoria.

O post de Amodei descreve o resultado do ponto de vista da Anthropic: sistemas não comprometidos na quarta, 30 de dezembro. A leitura prudente trata como autorrelato, com a empresa como fonte do que diz de si mesma, e espera o que vier de investigação ou de clientes afetados.

A ligação entre os dois episódios não foi esclarecida, e a matéria que repercutiu os casos registra essa dúvida. Circula como fato, nas redes, a hipótese de campanha única, vale como hipótese enquanto não houver confirmação.

A atribuição de autoria está aberta. A nota do Google fala em investigar com as autoridades para identificar o atacante, então nomes de grupos que aparecerem antes disso vêm de especulação.

Defina antes o que você exige para considerar um incidente encerrado: evidência de bloqueio, confirmação de escopo do que saiu e uma segunda revisão dos logs. Sem esse critério, o comunicado da empresa vira o fim do assunto por inércia.

Num caso de credencial, a checagem mínima inclui quais contas tinham acesso ao ambiente e o que cada uma podia ler. Sem essa lista, fica impossível dizer se "sem sinais de acesso a dados" vale para os dados que realmente importam na sua operação.

A página de carreiras da Anthropic lembra um golpe comum do setor: recrutadores da empresa só entram em contato por endereços @anthropic.com, mensagens de outros domínios pedem desconfiança, e recrutadores legítimos não pedem dinheiro, taxas ou dados bancários antes do primeiro dia. Incidentes públicos de grandes laboratórios aumentam o volume de imitações.

Fonte: <https://www.anthropic.com/careers>

## Glossário

- Exfiltração: Saída não autorizada de informação de dentro de um sistema para um destino controlado por quem a levou.
- Ambiente de testes em nuvem isolado: espaço de nuvem separado dos sistemas de produção, usado para experimentos; no caso do Google, hospedava modelos Gemini.
- Credencial de funcionário: O conjunto de dados que prova, perante um sistema, que quem pede acesso é aquela pessoa.
- Vulnerabilidade: Falha em software, configuração ou processo que permite um comportamento não previsto por quem construiu o sistema.
- Destilação: Treino de um modelo para reproduzir o comportamento de outro; a nota do Google coloca a destilação entre as ações tentadas contra código de modelos de IA.
- Amostragem antedistilação (anti-distillation sampling): mecanismo que o Google lista entre os usados contra essas campanhas, citado sem detalhamento de implementação.
- SAIF (Secure AI Framework): Conjunto de camadas de controle de segurança de IA descrito pelo Google na nota.
- CISO: Diretor de segurança da informação, a execução responsável pela segurança de uma organização; Chris Betz assina a nota como CISO do Google Cloud.
- Public benefit corporation: Formato de empresa previsto em lei nos Estados Unidos que incorpora ao estatuto objetivos além do lucro; a Anthropic se descreve assim.
- Política de scaling responsável: Framework voluntário apresentado pela Anthropic para gerenciar riscos catastróficos de sistemas de IA avançados.
- Informação de ameaça (threat intelligence): conhecimento sobre ataques, técnicas e indicadores que organizações trocam entre si; o Google cita o compartilhamento como parte da defesa coletiva.

## Para onde ir depois

- Leia a nota do Google inteira, com os nomes de quem assina e a lista de defesas citadas, e compare cada frase com o que você leu em manchete (https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/).
- Leia o post de Dario Amodei no X de 30 de dezembro e anote, em uma linha, o que ele afirma e o que ele apenas descreve como intenção (https://x.com/darioamodei/status/2138418069097906601).
- Abra o site da Anthropic e localize a política de scaling responsável e a Claude's Constitution, para ver como a empresa descreve seus próprios critérios antes de qualquer incidente (https://www.anthropic.com/).
- Reescreva o registro de incidente da sua equipe com os 3 campos e preencha os dois casos de exemplo desta apostila como modelo, cronometrando o tempo até a terceira linha.
- Pratique a leitura separando verbo do verbo: copiou, bloqueou, não há sinais. Escolha três manchetes sobre segurança de IA desta semana e marque qual verbo cada uma usa e de quem é a fonte.
- Acompanhe as páginas oficiais das duas empresas em busca de atualizações, já que a investigação do Google segue com as autoridades para identificar o atacante.

## Além do vídeo

- Claude Fable 5.2 e Claude Mythos 5.2 aparecem no site da Anthropic como os modelos mais capazes para trabalho técnico difícil, com o Fable 5.2 apresentado como novo padrão em programação, finanças e ciências.
- Claude Opus 5.6 é descrito como trazendo nova profundidade para programação, trabalho de conhecimento e artefatos interativos, e o Claude Sonnet 5.6 como qualidade maior em relatórios, revisões e correções de bugs.
- Até US$ 100 milhões em grants para pesquisadores explorarem as ideias de biologia do catálogo do Claude Conjectures.
- Licença parental paga de 22 semanas e auxílio flexível mensal de US$ 500 para bem-estar e economia de tempo no time da Anthropic.
- Matching opcional de doação de equity na proporção 1:1, até 25% do grant de equity do funcionário.
- Cerca de metade do time técnico da Anthropic não tinha experiência prévia em aprendizado de máquina, e cerca de metade tem doutorado.
- Quem não for selecionado pode se reaplicar depois de 12 meses, ou antes se algo mudar materialmente na experiência.
- A Anthropic afirma não oferecer estágios no momento e não dar retorno sobre currículo ou entrevista.
- Entrevistas da Anthropic acontecem por Google Meet, e cargos técnicos usam ferramentas de programação ao vivo como Colab e CodeSignal.
- A maioria do time da Anthropic está na região da Baía de São Francisco, com idas regulares ao escritório, e a empresa patrocina vistos e green cards para cargos elegíveis.
