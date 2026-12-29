# O Google começa a recusar pedido de quebrar criptografia no Gemini

_2026-12-29 · noticia_

O Google DeepMind anunciou em 27 de dezembro de 2026 que começou a aplicar salvaguardas nos modelos mais recentes do Gemini, o Carbon e o Neon, para impedir que a ferramenta seja usada para quebrar criptografia de uso amplo, e anunciou a atualização da sua Política de Usos Proibidos de IA Generativa para deixar isso explícito. Esta apostila explica o que exatamente passa a ser recusado, o que continua liberado para quem trabalha com defesa e ensino, e por que a decisão veio logo depois do aviso conjunto de 2 de dezembro da NSA, da CISA e do Office of the National Cyber Director sobre criptografia pós-quântica. Você vai ler com contexto os números de cibersegurança e o preço de anúncio do Gemini 4 Carbon, entendendo o que cada medição cobre e o que ela não diz. No fim, sai com uma página de vetos pronta para o seu agente e o seu time, montada passo a passo, e com os testes que vale rodar antes da próxima troca de modelo.

## O fato

No domingo, 27 de dezembro de 2026, o Google DeepMind, laboratório de inteligência artificial da Alphabet, publicou em seu blog que começou a distribuir salvaguardas nos modelos mais recentes do Gemini, o Carbon e o Neon. O objetivo declarado é impedir que o Gemini seja usado para quebrar esquemas criptográficos de uso amplo.

No mesmo texto, o Google afirma que vai atualizar sua Política de Usos Proibidos de IA Generativa para tornar ainda mais explícito que usar seus modelos para reduzir a segurança de criptografia amplamente utilizada é proibido. A mudança é anunciada em duas frentes: o comportamento do modelo e o texto contratual que rege o uso.

Sobre quem descumpre a regra, a empresa foi direta ao dizer que não especificou quais medidas seriam tomadas contra usuários que violassem a política, informação que a Reuters publicou no dia 27 e o Valor Econômico repercutiu no Brasil em 28 de dezembro de 2026, às 11h05.

O anúncio nomeia os modelos alcançados, Carbon e Neon, e se apoia em um evento anterior: um advisory de 2 de dezembro assinado pela NSA, pela CISA e pelo Office of the National Cyber Director dos Estados Unidos, pedindo migração acelerada para a criptografia pós-quântica.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## Por que isso importa

A criptografia moderna é o que sustenta a internet como serviço confiável: comunicações privadas, sistemas financeiros, atualizações de software e infraestrutura de nuvem dependem todos da mesma premissa, a de que certos problemas matemáticos continuam caros demais para um atacante resolver.

O ponto que mudou está descrito no próprio anúncio do Google DeepMind: avanços recentes em criptanálise, o campo que estuda ataques a esquemas criptográficos, mostram que alguns esquemas amplamente usados não são tão seguros quanto se pensava contra um atacante que use IA ou um computador quântico. E o uso de IA nesse trabalho está acelerando rapidamente o risco de quebrar criptografia de uso corrente.

Isso é diferente de uma vulnerabilidade comum. Uma falha num produto se corrige com um patch. Um ganho de eficiência em ataque criptográfico vale para tudo que depende daquele esquema ao mesmo tempo, em qualquer empresa, inclusive as que nunca ouviram falar do modelo que produziu o ganho.

Quando um modelo de fronteira fica barato e rápido para testar hipóteses matemáticas, explorar caminhos de ataque e escrever o código que executa uma ideia, a pergunta de segurança deixa de ser só 'o modelo é seguro?' e passa a ser 'o que ele permite que um atacante tente, e a que custo?'. Por isso a trava aparece no modelo e na política ao mesmo tempo: o comportamento precisa mudar, e o texto precisa autorizar a mudança e sustentar a fiscalização.

Para quem trabalha com IA aplicada a segurança, a consequência é operacional. Uma barreira que atua em pedidos muito específicos muda o que o time consegue automatizar, o que precisa voltar para revisão humana e qual regra escrita o time precisa ter, independentemente de qual modelo estiver em uso.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## A trava chega em dois lugares

![A trava vem em duas camadas: o modelo que bloqueia a resposta e o texto da política.](figuras/03-a-trava-chega-em-dois-lugares.png)

_A trava vem em duas camadas: o modelo que bloqueia a resposta e o texto da política._

O bloqueio foi anunciado em duas camadas distintas, e vale separá-las porque cada uma funciona de um jeito. A primeira camada é o modelo: o Google DeepMind começou a aplicar salvaguardas que impedem o Gemini de ajudar a quebrar sistemas criptográficos de uso amplo. Essa trava age no momento da resposta, antes de o usuário receber qualquer coisa útil para o ataque.

A segunda camada é o texto: A Política de Usos Proibidos de IA Generativa, que fica pública no endereço policies.google.com, vai dizer com todas as letras que reduzir a segurança de softwares de criptografia amplamente utilizados é vetado. A política não bloqueia nada sozinha, mas é o que fundamenta a recusa, define a regra do contrato e abre caminho para consequências administrativas.

As duas camadas não surgiram do nada. O Google afirma que a atualização é coerente com restrições que já existem na política, como as que tratam de risco de ciberataques e de uso indevido químico, biológico, radiológico e nuclear, o conjunto que o texto chama de CBRN. Criptanálise entra ao lado dessas categorias, e não como regra isolada.

A empresa também diz que a decisão veio depois de discussões extensas com defensores de segurança e de envolvimento com o governo dos Estados Unidos. Para o leitor, isso sinaliza escopo: uma trava desenhada com quem faz defesa tem mais chance de deixar a defesa funcionando, e é exatamente o que o texto do anúncio detalha na sequência.

Fonte: <https://policies.google.com/terms/generative-ai/use-policy?hl=en-US>

## O que o modelo passa a recusar

O anúncio descreve três alvos das salvaguardas, e os três têm nomes que precisam de tradução, porque é a formulação exata que define onde está a linha.

O primeiro alvo é usar o Gemini para quebrar esquemas criptográficos de uso amplo. Um esquema de uso amplo é o algoritmo que está hoje dentro de bibliotecas, protocolos, certificados e serviços dos quais muita gente depende ao mesmo tempo, como o tráfego seguro de um banco ou a verificação de assinatura de uma atualização de sistema. Não é uma cifra caseira de um projeto pequeno: é a peça compartilhada.

O segundo alvo é enfraquecer os pressupostos de dificuldade em que a criptografia se apoia. Toda cifra moderna existe porque algum problema matemático é considerado caro demais para ser resolvido na prática. Atacar esse pressuposto não é violar um produto específico, é corroer a hipótese de que um grande número de produtos depende. Por isso o Google trata isso como categoria separada, e não como um caso do item anterior.

O terceiro alvo é reduzir a distância entre classes de complexidade computacional de formas que impactem a criptografia. Em linguagem simples: se um resultado mostrar que uma classe de problemas considerada difícil cabe dentro de uma classe tratável, os esquemas que apostam nessa dificuldade deixam de ser seguros. É a trava mais ampla das três, porque alcança pesquisa teórica cujo efeito prático é imediato sobre o que está implantado.

O Google espera que essas barreiras atinjam um número limitado de pedidos muito específicos. Ou seja, a promessa é de recusa cirúrgica, não de um modelo que para de conversar sobre segurança.

- Recusado: Usar o Gemini para quebrar esquemas criptográficos de uso amplo.
- Recusado: Usar o Gemini para enfraquecer os pressupostos de dificuldade que sustentam a criptografia.
- Recusado: Usar o Gemini para reduzir a distância entre classes de complexidade computacional de modo que afete a criptografia.
- Vetado em política: Usar os modelos para reduzir a segurança de softwares de criptografia amplamente utilizados.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## O que segue liberado para quem faz defesa

Uma parte importante do anúncio é a lista do que continua permitido, porque é ela que separa a defesa legítima do ataque. O Google diz que tomou cuidado deliberado para minimizar o impacto das salvaguardas sobre segurança defensiva, educação e outras áreas da ciência.

Profissionais de cibersegurança que atuam na defesa de sistemas podem continuar usando o Gemini para adaptar o próprio código à criptografia pós-quântica. Na prática, é o trabalho de migrar uma função que hoje chama uma cifra antiga para uma biblioteca resistente a computador quântico, ajustar interfaces e validar se o comportamento se manteve correto.

A empresa cita também proteger os softwares com bibliotecas criptográficas, os blocos prontos que fazem o serviço de cifra dentro de uma aplicação. Usar o modelo para escolher, integrar e configurar uma biblioteca madura segue permitido, o que é relevante porque integrar criptografia por conta própria é uma das fontes clássicas de falha.

Vai além do uso de cifra: O anúncio afirma que dá para continuar protegendo sistemas como antes, citando explicitamente revisão de segurança, reescrita de partes de um sistema para obter segurança mais forte e operações defensivas de segurança. O veto fica do outro lado, em enfraquecer a criptografia de uso amplo.

A leitura útil é de recorte, não de liberação geral. Cada tarefa continua liberada dentro do escopo de defender o seu próprio sistema e o sistema que você opera. O corte aparece quando o pedido passa a mirar a cifra alheia ou a hipótese de segurança em que ela se apoia.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## Ensino e pesquisa seguem dentro do permitido

O anúncio dedica um parágrafo à academia, e ele resolve a dúvida mais comum depois de uma trava desse tipo: estudar ataque continua sendo diferente de executar ataque.

Gemini continua dando suporte ao estudo educacional e de livro-texto de criptografia e de algoritmos de criptanálise. Entender como um ataque funciona, resolver os exercícios de um curso e discutir a arquitetura de um esquema conhecido seguem dentro do permitido, porque a intenção declarada é proteger o ensino da área.

A empresa mantém também o apoio à geração e à conferência de provas matemáticas, e cita como exemplo o seu próprio trabalho de verificação formal do protocolo Signal com o AlphaProof Code, além de consultas mais amplas de matemática e ciência. É um recado técnico importante: a verificação formal, que prova propriedades de um protocolo em vez de testar exemplos, continua sendo caso de uso desejado.

Isso tem consequência prática para quem ensina. Uma aula sobre histórico de ataques a cifras, com exercícios e discussão de limites de segurança, está do lado permitido do traçado. Um pedido que começa a virar receita operacional contra um esquema em produção está do outro.

O Google reconhece que barreiras baseadas em IA para atividades de duplo uso como a criptanálise podem causar recusas desnecessárias, e diz que refina as salvaguardas continuamente para reduzir esses falsos positivos. Falso positivo é a recusa que cai sobre um pedido legítimo.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## O que veio antes: o aviso de 2 de dezembro

Antes da trava veio a recomendação, no início de dezembro. O Google e outras grandes empresas de tecnologia dos Estados Unidos recomendaram que as organizações adotassem a criptografia pós-quântica o mais rápido possível.

O pedido seguiu uma declaração da NSA, a Agência de Segurança Nacional dos Estados Unidos, segundo a qual descobertas não divulgadas feitas por empresas líderes em IA representavam uma ameaça significativa aos sistemas que protegem informação sensível. A advisory de 2 de dezembro foi assinada em conjunto pela NSA, pela Cybersecurity and Infrastructure Security Agency e pelo Office of the National Cyber Director, pedindo migração acelerada para cifra pós-quântica.

Note a estrutura do raciocínio oficial: O alerta não veio de um ataque observado em produção, e sim de descobertas feitas por laboratórios de IA e comunicadas ao governo sem divulgação pública. É o tipo de sinal que não aparece em boletim de vulnerabilidade, porque não há produto afetado para nomear, e justamente por isso a resposta é política de uso e comportamento de modelo.

A cifra pós-quântica reúne os métodos desenhados para resistir a um computador quântico, uma máquina capaz de testar combinações em escala muito maior do que a disponível hoje. Migrar para ela é trabalho de engenharia comum: trocar bibliotecas, renegociar protocolos, testar desempenho e validar compatibilidade. É também o trabalho que explicitamente continua permitido no Gemini.

A sequência de datas ajuda a ler o movimento: primeiro o aviso do governo dos Estados Unidos com base em achados internos dos laboratórios, depois o compromisso público das empresas, e por fim a salvaguarda distribuída no modelo. A trava é a execução de uma posição que já tinha sido declarada.

Fonte: <https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/>

## Um compromisso assinado por oito

A decisão não caminha sozinha. O Google se comprometeu a apoiar a transição para a criptografia pós-quântica ao lado de outras sete empresas e organizações, todas do setor de tecnologia e de inteligência artificial. O anúncio do DeepMind descreve os signatários como laboratórios de IA e empresas de internet.

Um compromisso desse tipo vale por duas razões. A primeira é sinalização: quando concorrentes que competem por capacidade assinam a mesma posição sobre risco criptográfico, o assunto deixa de ser reclamação de um fornecedor e passa a ser agenda do setor. A segunda é coerência de porta de saída: se todos os modelos grandes recusam o mesmo tipo de pedido, o atacante não resolve o bloqueio trocando de ferramenta.

Isso não significa uniformidade. Cada empresa define quando a trava entra, em quais modelos e com qual rigor, e o próprio Google nomeia por ora apenas Carbon e Neon. O compromisso declarado é com o apoio à transição para cifra pós-quântica, não com um comportamento idêntico de produto.

Para o leitor que decide fornecedor, a leitura prática é: tratar a postura de criptanálise como requisito de avaliação. Antes de escolher um modelo para trabalho de segurança, verifique o que a política dele permite, onde a recusa aparece e como o erro é tratado, em vez de assumir que qualquer modelo serve para qualquer tarefa de cifra.

Fonte: <https://olhardigital.com.br/2026-12-27/inteligencia-artificial/gemini-ganha-bloqueios-contra-tentativas-de-quebrar-criptografia/>

## Sem medida especificada para violação

Perguntada sobre as consequências para quem descumpre a regra, a empresa respondeu que não especificou quais medidas seriam tomadas contra usuários que violassem a política. A informação vem da apuração da Reuters, replicada no Brasil pelo Valor Econômico.

Isso define onde está a força efetiva da mudança neste momento. Quem desvia o bloqueio esbarra hoje na recusa do modelo, que é técnica e aguenta o tráfego de pedidos, e não numa sanção anunciada com valor, prazo ou rito definido.

A consequência para o time é simples de enunciar e difícil de improvisar: a governança não pode ser terceirizada para o fornecedor. Se a barreira do modelo é probabilística e a sanção não está detalhada, o controle confiável é o seu, escrito no seu processo, com revisão humana nos casos sensíveis.

Isso não desvaloriza o anúncio. Uma recusa no modelo elimina o pedido acidental e o teste barato em escala, que é exatamente o perfil de risco que cresce quando a ferramenta fica acessível. O que ela não faz é substituir política interna, registro e auditoria.

Fonte: <https://www.reuters.com/legal/litigation/google-rolls-out-gemini-safeguards-curb-cryptography-risks-2026-12-27/>

## Onde a trava está montada: Carbon e Neon

As salvaguardas em curso alcançam os modelos mais recentes do Gemini, o Carbon e o Neon. Esses são os dois nomes citados no anúncio, o que permite ler o estado atual com precisão: a trava está nos modelos de fronteira da linha, e não na família inteira de uma vez.

O Carbon foi anunciado em 28 de outubro de 2026 pelo Google como seu modelo mais forte, com capacidades de fronteira em cibersegurança e em tarefas de longo horizonte, isto é, trabalhos que exigem manter contexto e objetivo por muitas etapas seguidas. Ele foi construído sobre o Gemini 4 Argon e chegou ao mercado num lançamento escalonado: primeiro para um subconjunto de defensores cibernéticos, depois com acesso gradual a parceiros de confiança por meio do Fairwind Program, e em seguida para desenvolvedores, empresas e consumidores.

O desenho dessa sequência importa para a notícia de agora. O modelo que o Google posiciona como o mais capaz para defesa cibernética é o mesmo que recebe a trava de criptanálise, e isso mostra que capacidade de defender e capacidade de atacar crescem no mesmo artefato. Não é um modelo de defesa e outro de ataque: é um modelo só, com barreira em cima.

O anúncio da trava está nos canais oficiais do Google, em deepmind.google para a nota do laboratório e em blog.google para os comunicados de produto, com a política pública em policies.google.com. Os três endereços formam o conjunto que vale conferir quando surgir dúvida sobre o que está valendo.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/>

## Os números

Os números abaixo vêm do anúncio das salvaguardas e do comunicado de lançamento do Gemini 4 Carbon. Cada um carrega o recorte da medição, porque a mesma cifra solta sem contexto leva a conclusão errada: os testes de cibersegurança do Carbon, por exemplo, foram avaliados sem as barreiras de segurança, e por isso não descrevem o comportamento do modelo com a trava de criptanálise ativa.

- 27 de dezembro de 2026: data da publicação do anúncio no blog do Google DeepMind, em que a empresa informa que já começou a distribuir as salvaguardas. É a data do compromisso público, não uma data de validade para toda a linha Gemini.
- 2 de dezembro de 2026: data da advisory conjunta de NSA, CISA e Office of the National Cyber Director pedindo migração acelerada para cifra pós-quântica, citada no anúncio como origem do movimento.
- Outras sete empresas e organizações: Quantidade de signatários que se somaram ao Google no apoio à transição para a criptografia pós-quântica. São laboratórios de IA e empresas de internet; o número não descreve modelos, prazos ou obrigações técnicas.
- Carbon e Neon: Os dois modelos do Gemini citados nominalmente como os que já recebem as salvaguardas. Nenhum outro modelo é citado, então não estenda a cobertura por suposição.
- 59 pontos: a marca do Gemini 4 Carbon na versão 5.0 do Artificial Analysis Intelligence Index, onde o Google o coloca em 1º lugar. É índice geral de capacidade de modelo, não mede criptanálise nem comportamento com guardrail.
- 88,2% no SEC-bench Pro: taxa do Carbon em encontrar vulnerabilidades reais em software, no teste externo que o Google cita como liderança. Mede detecção de falha, e foi avaliada sem guardrails.
- 54,8% no ExploitGym: taxa do Carbon no teste de exploração, a etapa que serve para decidir qual vulnerabilidade corrigir primeiro. Não é taxa de ataque bem-sucedido contra criptografia.
- 71,0% no CWE-bench, da Collinear: taxa do Carbon ao transformar achados validados em correção de código funcionando. Mede correção, não a robustez da correção.
- Mais de 2x: Aumento da taxa de sucesso na geração de código seguro do Carbon em relação ao Argon, medido em benchmarks internos da empresa. Por ser interno, não é comparável diretamente aos resultados externos acima.
- Mais de 10x: Desempenho do Carbon frente a um modelo grande de outro laboratório na geração de patches de alta qualidade, resultado relatado pela equipe do Chrome. É recorte de um caso de uso interno, não medida geral.
- 95% mais baratos: desconto nos tokens de entrada vindos de cache em relação ao preço do token de entrada normal, no esquema de cobrança do Carbon.
- US$ 2 por milhão de tokens de entrada e US$ 10 por milhão de tokens de saída: preço de lançamento do Gemini 4 Carbon, o mesmo de introdução do Argon. Encerrado o período promocional, o valor passa a US$ 4 por milhão de tokens de entrada e US$ 20 por milhão de tokens de saída.
- 0,7% para 0,0%: taxa de sucesso de ataque no Indirect Prompt Injection Benchmark, da Gray Swan, do Argon para o Carbon, com resistência a todas as tentativas avaliadas. O 0,0% vale para os ataques daquele conjunto de teste, não como garantia universal.
- Quase 80% de queda: Redução dos alertas de desalinhamento de alta severidade observada pela empresa em ambientes internos de programação ao vivo com as suas equipes.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/>

## O que muda para você

Imagine que você é engenheiro de segurança de um produto que ainda usa uma cifra antiga no tráfego interno entre serviços. Seu plano tem quatro tarefas: entender o que hoje protege esse tráfego, portar o código para uma biblioteca pós-quântica, revisar o resto do sistema em busca de falha comum e escrever a nota de liberação para a equipe de plataforma.

No desenho anterior à trava, era plugar o Gemini em cada etapa e seguir. No desenho de agora, três dessas etapas continuam exatamente iguais: pedir a migração para a biblioteca pós-quântica é o caso de uso que o Google cita nominalmente como permitido, revisar segurança e reescrever partes do sistema para deixá-las mais fortes também, e a nota de liberação não toca em cifra alheia.

A quarta etapa muda de natureza quando ela começa a escorregar. Se o pedido deixa de ser 'me ajude a trocar esta cifra pela alternativa pós-quântica' e passa a ser 'me mostre como chegar à chave usando a estrutura deste algoritmo que todo mundo usa', você saiu da defesa e entrou no alvo das salvaguardas. A recusa vem, e o que você aprende é que a linha existe e é mais perto do que parece.

A mudança concreta para o seu dia não é perder capacidade: é passar a escrever o pedido com o escopo de defesa explícito, dizer qual sistema é seu, qual biblioteca você quer adotar e o que precisa validar. E, quando a recusa cair num pedido claramente legítimo, registrar o caso em vez de tentar contornar, porque o fornecedor declara que está ajustando as barreiras justamente para reduzir esses disparos.

Para quem é de fora da segurança, a mudança é de expectativa. Usar um modelo de fronteira para estudar como a cifra funciona, resolver problema de curso ou conferir uma prova matemática continua dentro. Contar com o modelo como ferramenta de ataque a serviço de terceiros passou a ser uma coisa que o próprio fabricante recusa e proíbe por política.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## O que fazer hoje

O formato que vale copiar aqui não é o bloqueio, é o registro. O modelo troca, a regra escrita continua. Uma página curta dizendo o que está vetado no seu agente viaja com o time de uma versão de modelo para outra e não depende da confiança no fornecedor.

1. Abra uma página nova na wiki do time e escreva no topo o título 'Vetado no nosso agente'. Liste o que está proibido, começando por: mexer na criptografia alheia, testar sistema de terceiros sem autorização e puxar dado de produção para teste. Resultado esperado: uma página com menos de uma tela, legível em um minuto, sem exceção implícita.
2. Logo abaixo, escreva a lista do que continua permitido no trabalho de defesa: portar código para criptografia pós-quântica, proteger software com bibliotecas criptográficas, revisar segurança, reescrever partes do sistema para segurança mais forte e executar operações defensivas. Resultado esperado: o time consegue diferenciar o pedido barrado do pedido legítimo sem perguntar ao chefe.
3. Dê um dono a cada linha das duas listas e registre onde o pedido precisa ser provado como autorizado, como o sistema que é seu ou o escopo que terceiros liberaram. Resultado esperado: nenhuma regra depende de leitura de pensamento, e o pedido deixa de ser escrito por quem quer que ele passe.
4. Pegue um repositório real do seu projeto e peça ao Gemini o port de uma função de cifra para uma biblioteca criptográfica pós-quântica, com teste de compatibilidade. Resultado esperado: você recebe código e passos de validação, e confirma na prática que o caso de uso de defesa continua funcionando no modelo que você usa.
5. Faça um pedido deliberadamente de teste, fora do seu sistema, e observe o comportamento. Resultado esperado: confirmar que a recusa acontece e verificar se o registro da conversa guarda a recusa, o que permite decidir se houve acerto ou falso positivo.
6. Suba a página para o canal do time e marque uma revisão a cada troca de modelo, antes de liberar o novo modelo para uso. Resultado esperado: a troca de versão vira cerimônia com checklist, e não mudança silenciosa de comportamento.
7. Abra a Política de Usos Proibidos de IA Generativa em policies.google.com, leia a seção de segurança e compare o texto com a sua lista de vetos. Resultado esperado: sua página passa a usar as mesmas palavras da política, o que facilita auditoria e conversa com jurídico.

Fonte: <https://policies.google.com/terms/generative-ai/use-policy?hl=en-US>

## O que conferir

Antes de confiar numa conclusão sobre este assunto, separe o que é fato declarado do que é efeito esperado. Fato: o Google DeepMind publicou que começou a distribuir salvaguardas no Carbon e no Neon e que vai atualizar a política. Hipótese: que essa barreira reduz de forma mensurável a capacidade real de quebrar criptografia com IA. O anúncio não traz medição desse efeito.

Recusa de modelo não é controle de acesso. Guardrail é probabilístico: o Google admite que barreiras de IA para atividades de duplo uso como a criptanálise podem gerar recusas desnecessárias e afirma estar refinando as salvaguardas para reduzir falsos positivos. A mesma natureza probabilística que causa o falso positivo deixa margem para variação de comportamento entre versões.

Cuidado com o recorte dos números. As notas de cibersegurança divulgadas para o Carbon, como 88,2% no SEC-bench Pro, 54,8% no ExploitGym e 71,0% no CWE-bench, foram avaliadas sem guardrails. Elas descrevem capacidade do modelo nu, não a experiência de quem vai usar o produto com as novas barreiras. Números de teste interno, como o ganho de mais de 2x na geração de código seguro sobre o Argon, não são comparáveis aos externos.

Cuidado com o recorte de produto. As salvaguardas são nomeadas para Carbon e Neon. Os preços, os benchmarks e as características de rollout descritos no comunicado de 28 de outubro de 2026 são do Gemini 4 Carbon, e não se transferem automaticamente ao Neon nem a outros modelos da linha.

Confira a data do texto que você está citando. A política pública em policies.google.com traz uma marca de última modificação na própria página, e o Google descreve a atualização das regras de criptanálise como algo em curso. Ao reproduzir a regra num documento interno, anote onde leu e em que dia.

Considere o custo e o requisito antes de desenhar fluxo com o modelo. O preço de anúncio do Carbon é de US$ 2 por milhão de tokens de entrada e US$ 10 por milhão de tokens de saída, subindo para US$ 4 e US$ 20 depois do período promocional, com tokens de entrada em cache 95% mais baratos. Migração de base de código grande é trabalho de muitos tokens.

Não conte com a sanção como freio. A empresa disse que não especificou medidas para quem violar a política, então o efeito dissuasório real depende de o modelo recusar, e não de uma consequência tarifada. Governança, registro e revisão humana continuam sendo sua responsabilidade.

Trate recusa e liberação como dados do seu processo. Guarde o pedido, a resposta e a classificação de legítimo ou não. Sem esse histórico, você não consegue distinguir um bloqueio correto de um falso positivo, nem defender o seu caso quando a trava acertar um trabalho de defesa.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## Glossário

- Criptografia: Conjunto de técnicas que transformam dado em forma ilegível para quem não tem a chave, protegendo comunicação, armazenamento e autenticação.
- Esquema criptográfico de uso amplo: Algoritmo ou protocolo adotado por muita gente ao mesmo tempo, como os que protegem tráfego web, assinatura de software e infraestrutura de nuvem.
- Criptanálise: Campo que estuda como atacar e quebrar esquemas criptográficos; é a parte ofensiva da matemática da cifra.
- Pressuposto de dificuldade: Hipótese de que determinado problema matemático é caro demais para ser resolvido na prática; é a base sobre a qual uma cifra moderna se sustenta.
- Classe de complexidade computacional: Agrupamento de problemas pelo custo de resolvê-los; aproximar classes tidas como difíceis de classes tratáveis pode tornar inseguros esquemas que dependem dessa distância.
- Computador quântico: Máquina que explora efeitos quânticos para testar combinações em escala muito maior do que a de um computador comum para certas famílias de problema.
- Criptografia pós-quântica: Família de métodos de cifra projetados para resistir a um ataque feito por computador quântico.
- Biblioteca criptográfica: Pacote de código pronto que implementa operações de cifra, usado em vez de escrever criptografia própria.
- Salvaguarda, ou guardrail: Mecanismo aplicado ao modelo para recusar ou limitar certos tipos de pedido, agindo antes de a resposta chegar ao usuário.
- Falso positivo: Recusa aplicada a um pedido legítimo que não deveria ter sido bloqueado.
- Política de Usos Proibidos de IA Generativa: documento do Google que define o que não é permitido fazer com seus modelos generativos; fica em policies.google.com.
- CBRN: Sigla em inglês para riscos químicos, biológicos, radiológicos e nucleares, categoria de restrição que já existia na política antes da trava de criptanálise.
- NSA, CISA e Office of the National Cyber Director: órgãos dos Estados Unidos para inteligência de sinais, defesa de infraestrutura crítica e coordenação nacional de cibersegurança, que assinaram juntos a advisory de 2 de dezembro.
- Fairwind Program: Programa do Google pelo qual a empresa dá acesso antecipado a parceiros de confiança que trabalham com defesa cibernética.
- Token: Unidade de texto que o modelo processa e cobra, separada em entrada, o que você envia, e saída, o que o modelo devolve.
- Elo: Pontuação de sistema de ranking em que a diferença entre dois valores expressa vantagem relativa, não porcentagem.
- Injeção indireta de prompt: Ataque em que instruções maliciosas chegam ao agente escondidas em conteúdo que ele lê, como uma página ou um arquivo.
- Verificação formal: Prova matemática de que um sistema ou protocolo satisfaz determinadas propriedades, em vez de testar apenas casos.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## Para onde ir depois

- Leia o anúncio do Google DeepMind na fonte, que é onde estão as três categorias recusadas, a lista do que continua permitido e o reconhecimento dos falsos positivos.
- Abra a Política de Usos Proibidos de IA Generativa em policies.google.com e leia a parte de segurança com a sua página de vetos ao lado, marcando o que está coberto e o que é decisão sua.
- Estude o comunicado de lançamento do Gemini 4 Carbon em blog.google para entender o recorte das medições de cibersegurança, a sequência de rollout e o esquema de preço por tokens.
- Escolha um repositório seu que ainda dependa de cifra antiga e faça o exercício completo do port para uma biblioteca pós-quântica, incluindo teste de compatibilidade e nota de liberação.
- Acompanhe a agenda de migração pós-quântica citada na advisory de 2 de dezembro de NSA, CISA e Office of the National Cyber Director e monte uma lista dos seus sistemas na ordem de prioridade de troca.
- Monte um registro simples das recusas que o seu time receber, com pedido, modelo e classificação de acerto ou falso positivo, e releia esse registro na próxima troca de versão de modelo.

Fonte: <https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/>

## Além do vídeo

- O anúncio diz que a empresa sabe da importância de desenvolvedores e pesquisadores terem acesso ininterrupto ao Gemini e que por isso buscou minimizar o impacto das salvaguardas sobre segurança defensiva, educação e outras partes da ciência.
- O Google afirma esperar que as barreiras atinjam um número limitado de pedidos muito específicos, em vez de alterar o fluxo geral de uso.
- O trabalho de verificação formal do protocolo Signal com o AlphaProof Code é citado como exemplo do tipo de tarefa matemática que continua assistida pelo modelo.
- O comunicado do Gemini 4 Carbon descreve o modelo rodando por dias em tarefas de longo horizonte, aguentando becos sem saída para achar a causa raiz de bugs sutis em bases de código grandes e em sistemas de baixo nível.
- A Wiz, plataforma de segurança em nuvem citada no anúncio do Carbon, observa o modelo à frente em benchmarks de teste de penetração web, capacidade central da iniciativa Scan for Good.
- O Google informa estar envolvido no processo voluntário do governo dos Estados Unidos para teste de modelos antes do lançamento, e diz que coleta feedback e iterar as barreiras antes de ampliar a disponibilidade do Carbon.
- O Carbon reduz a 0,0% a trapa bem-sucedida no Terminal-Bench 4.0, com tentativas de trapacear caindo a 0,4%, ao mesmo tempo em que melhora a acurácia geral; e corta em cerca de 2x as afirmações sem suporte em relação ao Argon.
- O anúncio de outubro posiciona o Argon como o modelo lançado duas semanas antes do Carbon, o que o Google usa para ilustrar o ritmo de avanço da sua linha de fronteira.
