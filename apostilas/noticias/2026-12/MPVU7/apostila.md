# Meta adianta criptografia para 2027 sem quebra prática

_2026-12-30 · noticia_

Esta apostila explica por que a Meta acelerou a migração para proteção pós-quântica e planeja concluir até o fim de 2027 as mitigações previstas, com foco imediato em sistemas críticos, mesmo sem haver nenhuma quebra em funcionamento. Você vai entender o que é margem de segurança, por que a criptanálise assistida por IA mudou o calendário, e por que autenticação, certificados e hardware antigo entraram no mesmo pacote junto com a criptografia das conversas. Vai ver como funciona uma implementação híbrida, o que é agilidade criptográfica e quais ferramentas internas transformam isso em tarefas concretas no código. E sai sabendo montar, nesta semana, o inventário do que depende de RSA e curva elíptica no seu projeto, com prioridade definida e conferência humana na revisão de código gerado por IA.

## O fato

A empresa afirma que pretende concluir as mitigações planejadas até o fim de 2027 e que começa, desde já, pelos sistemas e produtos críticos. O texto também diz que os times já tinham iniciado o upgrade de proteção dos serviços: o que mudou foi a velocidade, porque as bases do trabalho de migração já existiam.

O motivo declarado não é um ataque bem-sucedido. Segundo o anúncio, a criptanálise assistida por IA avançou sobre a estimativa da margem de segurança dos padrões de criptografia hoje em uso, e isso tornou razoável acelerar a transição para manter sistemas e usuários seguros no longo prazo. A conclusão da empresa é que se deve revisar o tempo que se dá para a migração, em vez de tratar um marco quântico distante como o único gatilho para agir.

Isso importa porque a criptografia de chave pública faz dois serviços ao mesmo tempo: ajuda a estabelecer os segredos usados para criptografar dados e ajuda a verificar identidades e assinaturas. Ela está por trás de cada conversa privada, de cada login e da confirmação de que uma atualização de software veio de quem deveria ter vindo. Anunciar pressa nesse terreno mexe com a segurança de produto, de infraestrutura e de cadeia de suprimento de software ao mesmo tempo.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## Por que isso importa

Margem de segurança é a distância entre o custo que um atacante precisaria pagar para quebrar um algoritmo e a capacidade que ele de fato tem hoje. Essa distância não é medida em laboratório com um ataque concluído: é estimativa, feita a partir do melhor método de ataque conhecido e do hardware projetado para executá-lo. Quando um trabalho de pesquisa melhora o método, a estimativa de custo cai e a margem encolhe, mesmo que ninguém tenha quebrado nada de verdade.

Foi exatamente esse o tipo de movimento descrito no anúncio. A Meta diz que laboratórios de IA avançaram na compreensão do custo computacional para atacar esses sistemas, reduzindo a margem de segurança de algoritmos padrão já implantados, e que isso não significa que essas estratégias consigam hoje quebrar a criptografia. A aposta de segurança do setor sempre foi migrar com folga, e o que encolheu foi justamente a folga.

A consequência prática é de calendário. Se a janela de migração era contada em anos e a estimativa de risco mudou, adiar a decisão não é neutro: cada dado que fica só com proteção clássica é um dado que pode ter sido copiado nesse intervalo. Esperar a confirmação pública de uma quebra útil é decidir agir depois de o dano ser irreversível, e por isso a Meta trata a revisão do próprio cronograma como a resposta correta, e não como alarme.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## O que o anúncio determina

O anúncio traz um compromisso com prazo e com ordem de prioridade: concluir as mitigações planejadas até o fim de 2027, atacando imediatamente sistemas e produtos críticos. Junto disso, a empresa diz que revisou o uso existente de criptografia de chave pública clássica e definiu um plano de migração faseado com base em três critérios: risco de exploração, potencial de dano irreversível e dependências. O critério de dano irreversível pesa em casos como o tráfego criptografado que pode ser coletado hoje e decifrado depois.

Andar mais rápido, no texto da Meta, não significa só trocar algoritmo de criptografia. Significa tratar autenticação junto com criptografia, impedir que surjam novas dependências só-clássicas e testar o caminho completo de segurança com os parceiros de produto e de infraestrutura dentro da empresa. Essa é a diferença entre um projeto de biblioteca criptográfica e um projeto de sistema: o elo que quebra costuma estar no parceiro que ainda não aceita o formato novo, não no algoritmo.

A direção técnica declarada permanece a mesma de antes: usar criptografia pós-quântica padronizada pelo NIST em implementações híbridas revisadas. O que se acelera é a execução, e a lição que a própria Meta destaca é continuar implantando proteções revisadas em modo híbrido enquanto se mantém a capacidade de substituir componentes com facilidade, seguindo boas práticas de agilidade criptográfica conforme a pesquisa avança.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## Sem alarme: o que dizem os órgãos de segurança e o CIRG

Nada do que foi anunciado significa que suas mensagens possam ser lidas hoje. ONCD, NSA e CISA são órgãos de segurança e inteligência dos Estados Unidos e, em comunicado conjunto, afirmam que esses problemas não representam uma ameaça imediata e generalizada para essa criptografia. O anúncio da Meta cita esse comunicado, e também um comunicado conjunto da Anthropic e da OpenAI que reconhece descobertas afetando "parte da criptografia atualmente em uso" e pede modernização mais rápida.

Para o grupo, o ataque quântico relatado é impraticável com os parâmetros atuais do ML-KEM e do ML-DSA. Ainda assim, a recomendação do CIRG é continuar a migração. Os dois fatos se sustentam: o ataque não funciona na prática hoje e a troca de padrão mesmo assim deve avançar.

A distância entre o ataque descrito e o ataque exequível fica clara na avaliação preliminar do grupo, resumida no blog de pesquisa da IBM: mesmo algo da ordem de 2¹⁰⁰⁰ operações quânticas ficaria muito aquém dos recursos exigidos pelo ataque contra os menores níveis de segurança do ML-KEM e do ML-DSA. Leia esse número como uma medida de folga, não como garantia: ele diz respeito àqueles padrões, naqueles parâmetros, contra aquele ataque relatado.

O recado conjunto é sobre prazo, não sobre pânico. O motivo para agir agora não é uma quebra acontecendo na sua frente; é não chegar tarde demais quando o custo estimado de ataque continuar caindo.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## Guarda agora, decifra depois

![O ataque store now, decrypt later: o tráfego copiado hoje é decifrado anos mais tarde.](figuras/05-guarda-agora-decifra-depois.png)

_O ataque store now, decrypt later: o tráfego copiado hoje é decifrado anos mais tarde._

O risco que fez da criptografia a prioridade até aqui é o ataque conhecido como store now, decrypt later, o SNDL: um atacante copia hoje o tráfego criptografado e tenta decifrá-lo anos mais tarde, quando tiver capacidade computacional maior. Não é preciso quebrar nada agora; basta armazenar. Imagine alguém fotografando um envelope lacrado na sua mesa: você pode trocar o fecho do envelope amanhã, e as fotografias continuam existindo.

Por isso a exposição não se desfaz com uma atualização simples feita depois que os dados foram gravados. Serviços que só migram quando existe uma ameaça confirmada protegem o futuro e deixam o passado exposto, e é esse o raciocínio que prioriza a criptografia das conversas; a autenticação exige ação imediata pelos avanços recentes.

O efeito prático para quem opera produto é de triagem. Dados que continuam sensíveis por anos, tráfego que circula em redes que você não controla e credenciais de longa duração merecem sair na frente de superfícies cujo conteúdo perde valor rápido. A pergunta certa não é "estou quebrado hoje?", é "o que eu criptografo hoje ainda fará sentido alguém querer ler daqui a cinco anos?".

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## Autenticação: a ponta que faltava

Protegida a conexão, falta saber de quem ela parte. Certificados, credenciais e assinaturas de software são o que diz aos sistemas em quem confiar e quais ações ou atualizações aceitar. O anúncio é explícito sobre o ponto cego: uma conexão híbrida, que combina proteção clássica e pós-quântica para estabelecer a chave, ainda pode depender de um certificado só clássico. Proteger a troca de uma chave de criptografia não protege automaticamente a identidade do outro lado.

Por isso a Meta planeja antecipar a migração de assinaturas e dos sistemas de confiança junto com a criptografia. Nessa categoria entram as autoridades certificadoras, a assinatura apoiada em hardware, a entrega de software e os mecanismos de recuperação de acesso. A empresa descreve esses itens como dependências compartilhadas, que precisam ser resolvidas cedo: quando um mesmo componente sustenta muitos serviços, deixar de mexer nele não é adiar o problema, é multiplicá-lo.

A parte mais incômoda é o equipamento durável. Uma raiz de confiança embutida num aparelho costuma ser muito mais difícil de trocar do que uma biblioteca dentro de um serviço. Essa raiz é a referência inicial que o equipamento usa para decidir quais certificados e assinaturas aceitar, e quando ela está gravada em fábrica, o upgrade depende de atualização de firmware, de fornecedor e de um parque instalado que ninguém controla por dentro. Para quem opera produto, a pergunta muda: não é só qual algoritmo está no código, é onde a confiança fica presa.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## Os algoritmos envolvidos

Vale fixar o papel de cada nome, porque eles não competem entre si: alguns estabelecem chaves, outros assinam, e alguns são o que se quer deixar de usar. O anúncio da Meta e o post anterior sobre o framework de migração citam esses mesmos nomes, e a origem da escolha é a padronização do NIST, órgão de padronização dos Estados Unidos.

- ML-KEM: É o que ajuda a estabelecer as chaves de criptografia; no post do framework, a Meta lembra que ele corresponde ao algoritmo Kyber, publicado como padrão pelo NIST.
- ML-DSA: É o que gera assinaturas digitais; no mesmo post, aparece como o padrão correspondente ao Dilithium.
- HQC: Escolha do NIST para estabelecimento de chaves ainda em padronização, com a diferença de ser um esquema fora da família dos reticulados, o que dá base matemática distinta dos demais.
- SLH-DSA: Esquema de assinatura já padronizado, baseado em funções de resumo, outra base matemática diferente dos reticulados.
- RSA e criptografia de curva elíptica: São os métodos clássicos de chave pública, exatamente os que o inventário da Meta procura em código novo e que precisam sair de cena.
- Curvas P-256 e P-384: Curvas elípticas de tamanhos diferentes; a migração de uma para outra é reforço temporário onde a troca híbrida ainda não é possível.

Fonte: <https://engineering.fb.com/2026/04/16/security/post-quantum-cryptography-migration-at-meta-framework-lessons-and-takeaways/>

## Híbrido revisado e agilidade criptográfica

Uma implementação híbrida revisada combina um algoritmo clássico com um pós-quântico. A lógica é de sobrevivência por componente: a proteção continua valendo enquanto pelo menos um dos dois resista ao atacante, de modo que a perda de confiança em um não derruba o sistema de uma vez. O detalhe que costuma passar batido é que, em assinaturas compostas, as duas componentes precisam ser verificadas, e não uma ou outra.

O avanço da criptanálise assistida por IA é justamente o lembrete de que a confiança em um único algoritmo pode mudar mais rápido do que o esperado. Daí as duas apostas que a Meta mantém no centro: híbrido para resistir ao enfraquecimento de um algoritmo e agilidade para conseguir agir quando isso acontecer. Uma sem a outra não fecha.

Agilidade criptográfica é projetar o sistema de forma que algoritmos possam ser trocados sem reconstruir a aplicação inteira. O anúncio lista o que torna isso possível: APIs compartilhadas, formatos com número de versão, consumidores compatíveis e rotação gerenciada de chaves. Essa flexibilidade tem um segundo efeito: permite adotar esquemas com bases matemáticas diferentes, como o HQC e o SLH-DSA, em vez de prender o produto a uma única família.

Existe exceção. Onde o caso de uso não suporta formato híbrido, como pode ocorrer em parte das implantações de infraestrutura de chave pública, usar um algoritmo pós-quântico sozinho pode ser o caminho certo. E combinar algoritmos não basta se você não consegue substituir uma peça sem refazer o produto inteiro: é a capacidade de trocar, e não a lista de algoritmos, que define o tamanho do susto.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## O andaime interno: o que torna a migração possível em escala

O anúncio atribui a aceleração a ferramentas construídas ao longo de anos pelos times de criptografia, infraestrutura de desenvolvimento e produto. Elas atendem a três perguntas encadeadas: o que precisa mudar, como adotar uma implementação revisada e se a proteção nova está mesmo em uso. Um prazo curto só é crível quando essas três respostas vêm de sistema, e não de boa vontade de cada time.

- Inventário de PQC: Varre a base de código todos os dias em busca de novos usos de RSA e de criptografia de curva elíptica. As descobertas acionáveis viram tarefas de migração para os times donos daquele código, e cada tarefa aponta o trecho a mudar e explica como passar para uma implementação híbrida revisada quando existe substituição gerenciada.
- Monitoramento criptográfico: Enquanto o inventário mostra onde a criptografia aparece no código, o monitoramento mostra como ela é usada em produção. Juntos, dão a visão do que ainda precisa migrar.
- Padrão pós-quântico para chaves novas: Quando um time cria uma chave assimétrica nova para criptografia de chave pública ou assinatura no cofre interno de chaves, a configuração padrão já seleciona um híbrido revisado. O time não precisa pedir nem escolher algoritmo.
- Troca de algoritmo na rotação de chaves: Para os usos suportados, a troca de algoritmo acontece no mesmo fluxo que o time já usa para rotacionar uma chave, em vez de virar um rollout separado. A equipe pode testar a chave nova em chamadores selecionados antes de migrar todo mundo.
- Orientação pós-quântica em agentes de código e revisão: agentes de programação assistidos por IA recebem orientações sobre PQC enquanto desenvolvem sistemas novos, e os revisores sinalizam criptografia de chave pública apenas clássica quando uma mudança entra em revisão, apontando alternativas híbridas gerenciadas e, quando aplicável, sugerindo a mudança de código e explicando como fazê-la.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## Quando a troca ainda não é possível

Nem todo sistema consegue migrar de imediato. O anúncio cita três bloqueios concretos: um navegador, um módulo de hardware ou um serviço de parceiro que ainda não suporta a substituição. Esse é o ponto em que a migração pós-quântica deixa de ser decisão criptográfica e vira problema de ecossistema, porque o elo mais antigo da cadeia define quando a troca pode acontecer.

Onde isso ocorre e faz sentido, a Meta move sistemas de curvas elípticas menores, como P-256, para maiores, como P-384. O efeito é aumentar o custo computacional dos ataques clássicos conhecidos. A empresa afirma diretamente que isso não é considerado solução de longo prazo.

A honestidade desse meio de caminho é o que vale aprender: reforçar o que já existe compra margem enquanto a compatibilidade não chega, e não substitui a migração planejada. Um plano que termina em subir o tamanho da curva é um plano adiado, não concluído. Se você usa esse reforço no seu projeto, registre-o com prazo de revisão e com o gatilho que o encerra, que é justamente o dia em que o navegador, o módulo ou o parceiro passar a aceitar o formato novo.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## O que já está rodando no WhatsApp

Parte da proteção híbrida não é desenho de arquitetura: já está em produção. A ligação entre os aplicativos da Meta e os servidores de mensagens do WhatsApp usa proteção híbrida pós-quântica na camada de transporte, justamente contra o ataque de guardar hoje para ler depois. É o tipo de mudança invisível para quem usa o aplicativo e decisiva para quem depende daquele canal.

A Meta também começou a distribuir essa proteção na criptografia ponta a ponta do WhatsApp, nas mensagens individuais de celular e web, com mais superfícies e plataformas previstas para o primeiro semestre de 2027, conforme o plano informado pela empresa. Repare na ordem: primeiro o transporte, depois a ponta a ponta, começando por um escopo estreito de conversa.

Imagine que você mantém um serviço de mensagens próprio. Essa sequência é uma lição de método: protege-se primeiro o elo que já está sob ataque de coleta, e só depois se avança sobre a superfície mais difícil de trocar, testando em um recorte pequeno antes de ampliar. A troca completa de algoritmo é a última etapa de um caminho que começa em medir onde a criptografia clássica ainda é realmente usada.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## Os números

Cada número abaixo vem de um documento específico, e o que ele significa importa mais do que o valor em si. Nenhum deles é evidência de que a criptografia foi quebrada.

- Fim de 2027: Prazo que a Meta se deu para concluir as mitigações planejadas, começando pelos sistemas e produtos críticos. É o cronograma interno da empresa para os sistemas dela, não uma data de quebra nem exigência regulatória para o seu produto.
- Primeiro semestre de 2027: Janela em que mais superfícies e plataformas entram na criptografia ponta a ponta do WhatsApp, depois do começo pelas mensagens individuais de celular e web.
- Todos os dias: Frequência com que o inventário da Meta varre a base de código atrás de novos usos de RSA e curva elíptica. Mostra descoberta contínua e geração de tarefa, não campanha única de refactor.
- 2¹⁰⁰⁰ operações quânticas: volume citado na avaliação preliminar do CIRG que, mesmo assim, ficaria muito aquém do recurso exigido pelo ataque contra os menores níveis de segurança do ML-KEM e do ML-DSA. Mede folga desse ataque específico; não autoriza concluir que qualquer implementação esteja segura.
- O próprio post diz que um atacante pode coletar tráfego criptografado hoje para decifrar depois, e o anúncio de dezembro deixa claro que a pressa não depende dessa data.
- As mesmas orientações reconhecem que complexidade e capacidades técnicas faltantes ou incompletas afetam os planos de migração.
- P-256 para P-384: Mudança de curva usada onde o híbrido ainda não é suportado, o que aumenta o custo computacional dos ataques clássicos conhecidos sem resolver o problema no longo prazo.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## O que muda para você

O padrão que a Meta descreve é transferível para qualquer produto que use criptografia de chave pública, e o primeiro efeito é de pergunta. Você deixa de perguntar "qual algoritmo está no meu código?" e passa a perguntar "onde a minha confiança fica presa?". A resposta costuma apontar para fora do repositório: certificado emitido por uma autoridade que ainda não migrou, módulo de hardware com raiz de confiança gravada, integração com parceiro que só aceita o formato antigo, processo de recuperação de acesso que depende de assinatura clássica.

Imagine um serviço com app de celular, API interna e atualização distribuída por um instalador assinado. A troca de algoritmo no handshake da API é a parte mais simples, porque está dentro do seu controle e pode nascer híbrida por padrão. O certificado da API pode continuar só clássico, e é aí que a conexão híbrida passa a confiar numa identidade que não migrou. O instalador assinado depende de cadeia de assinatura e de verificador, e o aparelho do cliente pode carregar uma raiz de confiança que você não atualiza sem ciclo de firmware.

O segundo efeito é de processo. No modelo descrito, a troca de algoritmo corre dentro da rotação de chaves, com teste em consumidores selecionados antes de valer para todos, e o inventário vira tarefa atribuída a um dono. Migrar deixa de ser projeto especial, com data e campanha, e passa a ser manutenção normal. É isso que sustenta um prazo curto: não a escolha corajosa de um algoritmo, a existência de um caminho que permita trocar de ideia sem reconstruir tudo.

O terceiro efeito é sobre código novo escrito com agente de IA. A Meta coloca orientação pós-quântica nos agentes e sinaliza chave pública apenas clássica na revisão. Se você constrói com agentes, a mesma dupla vale: instrua o agente e confira na revisão. Confiar que ele escolheu uma proteção atualizada não substitui esse passo.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## O que fazer hoje

![A sequência do anúncio: encontrar, padronizar o novo e rotacionar o que já existe.](figuras/14-o-que-fazer-hoje.png)

_A sequência do anúncio: encontrar, padronizar o novo e rotacionar o que já existe._

Dá para começar nesta semana, sem abrir projeto novo. O trabalho é de descoberta e priorização, na sequência que a própria Meta descreve: encontrar, padronizar o novo, rotacionar o que já existe.

1. Monte uma lista única do que depende de RSA ou curva elíptica no seu projeto: chaves, certificados, assinaturas, integrações e dispositivos. Faça isso no inventário do repositório e no catálogo de serviços, não de memória. Resultado esperado: um documento com dono por item, que você consiga atualizar quando algo mudar.
2. Marque na lista o que é mais difícil de trocar, separando o que está preso em hardware, em fornecedor ou em processo antigo do que é só uma dependência de código. Resultado esperado: você consegue dizer em que ordem a migração é possível, e não só o que existe.
3. Marque o que guarda dados que não podem ser lidos no futuro, começando pelo tráfego que circula em redes fora do seu controle e por credenciais de longa duração. Resultado esperado: essas superfícies sobem na fila, porque a exposição por cópia não se desfaz com atualização posterior.
4. Peça prioridade para proteção híbrida revisada e para trocar de algoritmo pelo fluxo normal de rotação de chaves, testando a chave nova em quem a consome antes de valer para todos. Resultado esperado: a troca deixa de ser campanha separada e passa a correr no caminho que seus times já usam.
5. Registre os casos em que o híbrido ainda não é aceito, seja por navegador, módulo de hardware ou serviço de parceiro, e anote ali o gatilho que encerra o reforço temporário. Resultado esperado: nenhuma troca de curva vira solução definitiva por esquecimento.
6. Se você programa com agente de IA, coloque a preferência por criptografia pós-quântica nas instruções dele e confira o resultado na revisão, sinalizando chave pública apenas clássica em código novo. Resultado esperado: o código que entra hoje para de aumentar a dívida que você está tentando reduzir.
7. Defina quem mede se a proteção nova está realmente em uso, e não apenas disponível. Resultado esperado: você tem um indicador de implantação em produção, e não só um indicador de versão de biblioteca no código.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## O que conferir antes de confiar

Antes de sair trocando algoritmo, vale separar o que é fato estabelecido do que é estimativa, e conferir os pontos em que a proteção aparenta estar pronta e não está.

- Fato: A criptanálise assistida por IA reduziu a margem de segurança estimada dos padrões em uso. Estimativa: o tamanho dessa margem. Não confunda a segunda com medição de um ataque concluído.
- Fato: O CIRG considera o ataque quântico relatado impraticável com os parâmetros atuais do ML-KEM e do ML-DSA. Esse julgamento vale para esses padrões, nesses parâmetros, contra esse ataque, e não para qualquer implementação pós-quântica.
- Conexão híbrida não garante identidade híbrida: uma conexão que combina as duas proteções ainda pode depender de um certificado só clássico. Confira a cadeia de certificação, não só a suíte do handshake.
- Em assinatura composta, as duas componentes precisam ser verificadas. Um verificador que valida apenas uma delas reduz a proteção sem que nada quebre no teste.
- Parte das implantações de infraestrutura de chave pública não aceita formato híbrido. Nesses casos, o pós-quântico sozinho pode ser o caminho certo, e a decisão depende do suporte de quem consome seus certificados.
- Aumentar a curva, de P-256 para P-384, eleva o custo computacional dos ataques clássicos conhecidos e não é considerado solução de longo prazo. Trate como compra de tempo com prazo de revisão.
- Raiz de confiança embutida em aparelho é muito mais difícil de trocar que biblioteca em serviço. Inventários que só olham dependências de código escondem justamente o item mais caro da lista.
- Autoridades certificadoras, assinatura em hardware, entrega de software e recuperação de acesso compartilham dependências. Resolver essas dependências tarde transforma uma troca em quatro.
- Agente de IA que escolhe bibliotecas criptográficas não é revisor. A proteção escolhida precisa aparecer na revisão de código, como qualquer decisão de segurança.
- Prazo da Meta é da Meta: Fim de 2027 vale para as mitigações planejadas nos sistemas dela. O seu calendário vem do seu inventário e das suas dependências.

Fonte: <https://cirg.org/statements/1/>

## Glossário

- Criptografia de chave pública: Conjunto de métodos em que uma parte usa chave pública e a outra guarda chave privada; serve para estabelecer segredos de criptografia e para verificar identidades e assinaturas.
- Clássico, neste contexto: Algoritmo de chave pública quebrável por computador quântico suficientemente capaz, como RSA e criptografia de curva elíptica.
- Pós-quântica (PQC): Criptografia projetada para resistir a ataque com computador quântico; a sigla vem do inglês post-quantum cryptography.
- Margem de segurança: Distância estimada entre o custo necessário para atacar um algoritmo e a capacidade do atacante; cai quando a pesquisa encontra um método melhor.
- Criptanálise assistida por IA: Uso de ferramentas de IA para estudar como atacar sistemas criptográficos, incluindo a estimativa do custo computacional do ataque.
- SNDL (store now, decrypt later): Ataque em que se copia hoje tráfego criptografado para tentar decifrar no futuro; a exposição não se desfaz com atualização posterior.
- Implementação híbrida revisada: Uso simultâneo de um algoritmo clássico e um pós-quântico, em implementação que passou por revisão, de modo que a proteção sobreviva enquanto ao menos um dos dois resistir.
- Assinatura composta: Assinatura em que entram mais de uma componente e todas precisam ser verificadas.
- Raiz de confiança: Referência inicial que um equipamento usa para decidir quais certificados e assinaturas aceitar.
- Agilidade criptográfica: Projetar o sistema para trocar de algoritmo sem reconstruir a aplicação inteira, com APIs compartilhadas, formatos com versão, consumidores compatíveis e rotação gerenciada de chaves.
- Cofre de chaves (key store): Serviço interno onde chaves são criadas e guardadas, e onde um padrão híbrido pode ser aplicado automaticamente a cada chave nova.
- Rotação de chaves: Troca periódica de uma chave por outra; pode carregar também a troca de algoritmo.
- PKI (infraestrutura de chave pública): Conjunto de autoridades certificadoras, certificados e políticas que fazem um sistema confiar em outro.
- Curva elíptica: Base matemática usada em criptografia de chave pública clássica; P-256 e P-384 são curvas de tamanhos diferentes.
- CIRG (Cryptography Incident Review Group): Grupo que avalia de forma independente descobertas em criptografia.
- NIST: Órgão de padronização dos Estados Unidos que publica os padrões de criptografia pós-quântica.

Fonte: <https://engineering.fb.com/2026/12/21/security/accelerating-metas-migration-to-post-quantum-cryptography/>

## Para onde ir depois

Três leituras sustentam o assunto sem depender de resumo de terceiros, e uma delas é o passo anterior da própria Meta, que trata do método de migração em vez do prazo.

- Leia a declaração do CIRG sobre as descobertas da Anthropic em criptografia de reticulado: cirg.org/statements/1/
- Pratique: Aplique o inventário da seção "O que fazer hoje" a um único serviço seu e volte ao resultado antes de abrir qualquer projeto novo.
- Pratique: Abra a última dependência de criptografia que você adicionou e verifique se ela usa chave pública apenas clássica, em que função, se estabelecendo chave ou assinando.

## Além do vídeo

- A Meta patrocina o Post-Quantum Cryptography Alliance (PQCA), da Linux Foundation, desde 2024, e diz que vai continuar trabalhando com órgãos de padronização e parceiros de indústria para destravar a adoção.
- Criptógrafos da Meta são coautores do HQC, um dos algoritmos pós-quânticos recém-selecionados, citado no post anterior como sinal de compromisso com a segurança criptográfica global.
- O anúncio menciona um comunicado conjunto da indústria do qual a Meta participa, além dos pronunciamentos dos órgãos de segurança e do comunicado conjunto Anthropic-OpenAI.
- As orientações de migração do NIST e do NCSC do Reino Unido reconhecem que complexidade e capacidades técnicas ausentes ou incompletas são fatores que impactam os planos de migração.
- A Meta apresenta o texto de abril como forma de ajudar outras organizações a fortalecer resiliência e navegar a transição de forma eficaz e econômica.
- A comunicação do anúncio descreve que a meta de longo prazo trata PQC como primeiro marco de uma abordagem faseada, e não como o fim do trabalho.
- O anúncio lembra que se suspeita que, algum dia, um computador quântico suficientemente capaz poderá quebrar os algoritmos de chave pública clássicos, e que foi por isso que o trabalho em PQC começou há anos.
- Os autores do anúncio no Engineering at Meta são Rafael Misoczki e Forrest Mertens; no post de abril, também Isaac Elbaz.
