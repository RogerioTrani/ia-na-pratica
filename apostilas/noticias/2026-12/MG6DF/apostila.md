# Quanto tempo leva para ter ajuda num incidente?

_2026-12-30 · noticia_

Esta apostila explica por que a Cloudflare registrou alta de 3.000% nas chamadas à sua equipe de resposta a incidente desde 1º de dezembro e o que isso muda na sua operação. Você vai entender o que são os frameworks ofensivos agênticos (AOF), por que eles transformaram ambientes de staging, desenvolvimento, teste e QA em porta de entrada, e como a fila das empresas de cibersegurança virou um problema de contrato, não de boa vontade. No fim, você saberá fazer o inventário do que está exposto, montar a página com as quatro anotações de crise, cronometrar quanto tempo leva para conseguir ajuda humana e decidir o que contratar antes do incidente.

## O fato

![Chamadas recebidas pela unidade de resposta a incidente da Cloudflare subiram 3.000%](figuras/01-o-fato.png)

_Chamadas recebidas pela unidade de resposta a incidente da Cloudflare subiram 3.000%_

Em 22 de dezembro de 2026, a Cloudflare publicou o post "Lessons from the front lines: Defending against AI-powered cyber attacks" informando que as chamadas recebidas pela sua unidade de resposta a incidente subiram 3.000% desde 1º de dezembro. A cobertura do TechCrunch, de 23 de dezembro de 2026, confirma o número e acrescenta que os ataques são conduzidos por vários perfis de ator de ameaça, inclusive estados nacionais, que já usam ferramentas de IA autônomas para comprometer alvos de governo.

O crescimento é medido no volume de pedidos de socorro ao REACT, a unidade de resposta a incidente da Cloudflare, lançada em 9 de outubro de 2025 para colocar profissionais experientes no meio da confusão e limitar o estrago. A função dessa equipe é reduzir a distância entre a defesa de borda e a resposta interna, com inteligência de ameaça e mitigação nativa da rede.

Repare no que o número não é: Não é contagem de ataques. É variação percentual de chamadas de incident response num recorte que começa em 1º de dezembro. Além do post oficial, a empresa não detalhou esse crescimento, o que deixa o dado sem auditoria externa.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## Por que isso importa

Resposta a incidente é a área que age depois que a defesa falhou: alguém precisa entrar no sistema, conter o acesso do invasor, entender o que foi levado e restaurar a operação. O ativo crítico desse trabalho é o tempo, e o tempo depende de uma coisa simples: existe uma pessoa qualificada disponível para atender agora?

A virada descrita pela Cloudflare é que o outro lado deixou de depender de ritmo humano. Uma ferramenta que executa a tarefa sozinha testa caminhos sem parar, sem turno e sem madrugada. Enquanto isso, do lado de quem se defende, a capacidade de atendimento é finita: é gente, contrato e agenda. É aí que nasce a fila.

Por isso a notícia não é só sobre hackers usando IA. É sobre um descompasso de capacidade: ataques que se aceleram contra equipes de resposta que já estavam no limite. Para quem opera sistemas, a conclusão prática é que responder a incidente deixou de ser urgência que se resolve no improviso e virou item de contrato, algo que se resolve antes de existir problema.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## O que são frameworks ofensivos agênticos (AOF)

![O modelo de ataque deixa de ser uma sessão guiada e passa a ser processo autônomo](figuras/03-o-que-sao-frameworks-ofensivos-agenticos.png)

_O modelo de ataque deixa de ser uma sessão guiada e passa a ser processo autônomo_

A Cloudflare usa a sigla AOF para agentic offensive frameworks, os frameworks ofensivos agênticos. São ferramentas de IA em que o invasor entrega uma tarefa e a máquina continua executando sozinha: testa caminho atrás de caminho, variando a técnica, sem ninguém digitando o tempo inteiro. O modelo de ataque deixa de ser uma sessão guiada e passa a ser um processo autônomo que roda enquanto o operador dorme.

O efeito direto é a compressão do tempo entre descobrir a falha e explorar. Uma ferramenta dessas percorre listas enormes de possibilidades, descarta o que não funciona e insiste no que promete, muito mais rápido que qualquer pessoa. E como o custo de tentar cai quase a zero, um ataque só deixa de ser um evento isolado: ele vira uma sequência deles, encadeada na mesma campanha.

A empresa afirma que estados nacionais já usam esses instrumentos e que eles já atingiram alvos de governo. O ponto que importa para uma empresa comum não é o autor do ataque, é o comportamento da ferramenta: ela não cansa, não tem hora de pico e não desiste depois da centésima tentativa fallida. Toda a sua defesa precisa ser avaliada contra esse ritmo, não contra o ritmo de um humano digitando.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## O elo fraco: ambientes que ninguém vigia

A pressa do ataque escolhe o caminho de menor resistência: staging, desenvolvimento, teste e qualidade, as versões que a equipe usa antes de publicar. Esses ambientes costumam ficar sem o monitoramento, sem as correções e sem o controle de acesso que a produção tem, mas carregam dados reais, chaves reais e a mesma lógica do sistema final.

A recomendação da Cloudflare é literal no post: "Non-production systems need production-level security or, better yet, an identity-gated edge to protect these sites from threat actors." Em português direto: o teste precisa de segurança de produção e, idealmente, de uma borda que só deixa entrar identidade verificada, em vez de confiar no endereço ou no fato de a URL ser difícil de adivinhar.

Isso muda a sua lista de prioridades porque ambientes não produtivos raramente aparecem no orçamento de segurança. Eles nascem como conveniência de deploy e ficam de pé por meses, expostos à internet, sem dono claro. Começar o inventário por eles costuma revelar o buraco mais barato de fechar e o mais valioso.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## O ataque real, Fase 1: a porta da frente fechada

A Cloudflare descreve um ataque real com a vítima escondida, para mostrar o comportamento da ferramenta em vez do alvo. Fase 1 foram 3,5 horas de tentativa contra a porta da frente da aplicação. Nesse período a ferramenta de IA testou SQL injection, arquivos de segredo e mais de 1.000 nomes de Workers, ou seja, tentou adivinhar subdomínios e aplicações publicadas nesse ambiente.

O resultado da Fase 1 foi zero: A ferramenta levou fora em tudo. Esse detalhe é didático por dois motivos. Primeiro, mostra a cadência: 3,5 horas de varredura contínua é trabalho de máquina, não de pessoa. Segundo, mostra que defender bem a superfície pública funciona, mas não encerra o ataque, e é aí que a Fase 2 entra.

Os arquivos de segredo que ela procurou são exatamente os caminhos mais comuns de configuração exposta, e vale conhecê-los de cor para saber o que não pode responder na sua aplicação.

```
/.env
/.git/config
```

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## O ataque real, Fase 2: por onde ele entrou de verdade

![A ferramenta varre 3.000 URLs, encontra 800 respostas e baixa 4.200 relatórios de teste](figuras/06-o-ataque-real-fase-2-por-onde-ele-entrou.png)

_A ferramenta varre 3.000 URLs, encontra 800 respostas e baixa 4.200 relatórios de teste_

Depois de bater na porta da frente sem sucesso, a ferramenta mudou de alvo. Fase 2: 6 horas varrendo 3.000 URLs numeradas de preview de pull request, o tipo de endereço que ambientes de revisão de código geram ao publicar uma versão de teste. Ela encontrou 800 respostas e baixou mais de 4.200 relatórios de teste, cerca de 200 MB entre arquivos compactados e documentação interna de SDK.

O que isso ensina é que o vazamento não veio de uma falha exótica. Veio de superfícies de conveniência, deixadas de pé porque cada uma parecia inofensiva sozinha. Relatórios de teste e documentação interna não parecem ouro para quem defende e são mapa do terreno para quem ataca: revelam rotas, versões, estruturas internas e nomes reais.

Num outro caso citado no mesmo post, um token com permissão apenas de leitura levou 28 GB em 10 horas. O número desmonta a ideia de que escopo de leitura é seguro: leitura em escala, sem cansaço, é exfiltração. Reveja os tokens que hoje têm acesso a dados sensíveis e pergunte quanto tempo uma máquina levaria para ler tudo o que eles alcançam.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## Os números

Abaixo, cada número do caso Cloudflare com o que ele mede, o comparável e o que não se pode concluir dele. Lidos sem unidade e sem recorte, eles assustam à toa ou acalmam à toa.

- 3.000%: aumento no volume de chamadas recebidas pela unidade REACT desde 1º de dezembro, segundo a Cloudflare. Não é quantidade de ataques e não é uma taxa global de incidentes: é a curva de demanda por atendimento de uma empresa só.
- 9 de outubro de 2025: data de criação do REACT, a unidade de resposta a incidente da Cloudflare. Serve de marco para lembrar que a equipe é recente, e não uma estrutura histórica contra a qual comparar a curva atual.
- 190 bilhões de requisições suspeitas por dia, em média, no 2º trimestre de 2025: o volume que a infraestrutura da Cloudflare barrava diariamente. A empresa avisa que não são 190 bilhões de ataques, são requisições de rede identificadas como suspeitas ou potencialmente maliciosas. O número explica a escala do filtro, não o número de vítimas.
- 3,5 horas e 1.000+ nomes de Workers: duração e amplitude da Fase 1 do ataque descrito no post, sem sucesso. Não dá para concluir que a borda da sua aplicação também resiste; dá para concluir que um máquina testa mil nomes nesse intervalo.
- 6 horas, 3.000 URLs de preview, 800 respostas, 4.200+ relatórios e cerca de 200 MB: a Fase 2, o saldo do que foi efetivamente acessado em ambiente não produtivo. É um caso anonimizado, não uma média do setor.
- 28 GB em 10 horas: dado exfiltrado por um único token só de leitura num outro incidente do mesmo post. Mostra que o risco do token é medido em volume alcançável vezes tempo de execução, não em nome da permissão.
- 5 vezes: alta nas chamadas de clientes regulares vista pela GuidePoint Security, segundo a Reuters. Vale para aquela empresa e aquele conjunto de clientes, não para o mercado inteiro.
- 29 de outubro: o dia em que a Sygnia recusou, num único dia, o mesmo volume de casos recusados entre janeiro e junho, de acordo com a Reuters. É dado de uma empresa específica, não do setor.
- Outubro acima do dobro da média de 2026: Volume de incidentes registrado pela Cisco, pela leitura da Reuters. Refere-se à Cisco, no mês de outubro, contra a própria média de 2026.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## A fila: empresas de cibersegurança recusando vítimas

Em 30 de novembro de 2026, uma reportagem da Reuters registrou empresas de cibersegurance mandando vítimas de ataque de volta para casa, porque não davam conta do volume. Os três exemplos citados vêm de empresas diferentes e cada um vale no seu recorte: a Sygnia recusou, num único dia, 29 de outubro, o mesmo volume de casos recusados entre janeiro e junho; a GuidePoint Security viu as chamadas de clientes regulares subirem 5 vezes; e a Cisco registrou em outubro mais que o dobro da sua média de incidentes de 2026.

O padrão que aparece é estrutural. Resposta a incidente é trabalho de gente especializada, com curva de entrada alta e escala difícil. Quando a demanda dobra de repente, a única resposta possível no curto prazo é racionar atendimento, e quem é racionado é a vítima.

A leitura prática para quem opera sistemas é esta: ajuda existe, mas fica do outro lado de uma fila. Se você não tem lugar garantido nessa fila, sua conta de incidente inclui o tempo esperando. Foi isso que transformou prontidão em produto contratável.

Fonte: <https://live.euronext.com/en/financial-news/exclusive-overwhelmed-cyber-firms-turn-away-hack-victims-ai-powered-attacks-surge>

## O retainer: prontidão assinada antes do problema

O nome de mercado para isso é retainer: Um contrato de prontidão assinado antes do problema. A Cloudforce One é o braço de resposta a incidente da Cloudflare, e a página oficial de serviços descreve o retainer como garantia de acesso aos respondedores da empresa, playbooks customizados para o ambiente do cliente e suporte contínuo de assessoria, para ficar pronto antes e resolver mais rápido depois.

A mesma página de serviços cobre planejamento proativo, exercícios simulados, resposta à violação e perícia. São quatro frentes: preparar, treinar, agir e investigar. Atender um incidente sem nenhuma delas significa improvisar com dados reais em jogo, sob pressão, contra uma ferramenta que não descansa.

No painel da Cloudflare, esse serviço aparece na área de resposta a incidente da segurança de aplicações, e a documentação do Security Center registra que é preciso ter assinatura do Cloudforce One para acessá-lo no painel. Atendimento garantido se acerta com um especialista, antes de a fila existir, e não há preço público: a conversa é direta com a empresa.

```
Application security > Incident Response
```

Fonte: <https://www.cloudflare.com/cloudforce-one/services/incident-response/>

## Antes de tudo: o inventário do que está exposto

A primeira defesa não é comprar ferramenta, é saber o que está exposto. Ninguém protege o que não sabe que existe, e é justamente o item desconhecido que a máquina encontra primeiro, porque ela tem tempo para enumerar tudo.

1. Liste todos os domínios e subdomínios da organização, partindo do registro de domínios e batendo com o inventário de DNS. Resultado esperado: uma planilha com dono, ambiente e data do último acesso verificado para cada nome.
2. Inventarie os endpoints de API, incluindo os de serviço interno que acabaram publicados por engano. Resultado esperado: a lista de rotas expostas, marcadas por autenticidade obrigatória ou ausência dela.
3. Mapeie o shadow IT: Sistemas que a equipe usa sem registro na área de TI, como ferramentas de preview, painéis de teste e integrações criadas por times de produto. Resultado esperado: cada ferramenta com nome, responsável e risco de dados que toca.
4. Registre os domínios antigos esquecidos e toda propriedade nova que já caiu na internet. Resultado esperado: nada ativo apontando para infraestrutura que ninguém monitora.
5. Aponte explicitamente os ambientes não produtivos na lista, separando staging, desenvolvimento, teste e qualidade da produção. Resultado esperado: visibilidade de quais desses têm monitoramento, correções e controle de acesso equivalentes aos da produção.
6. Confirme se existe borda com identidade verificada na frente desses ambientes. Resultado esperado: acesso a qualquer ambiente não produtivo condicionado a identidade verificada, em vez de URL pouco conhecida.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## As quatro anotações da página de crise

O plano mínimo cabe numa página, e a régua para saber se ele existe é simples: ele está escrito em algum lugar ou está na cabeça de alguém? Na madrugada do incidente, o que está na cabeça de alguém costuma ser justamente a pessoa que não atende.

1. Escreva nome e telefone de quem decide na primeira hora. Resultado esperado: alguém com autoridade para mandar desligar, rotear ou conter, alcançável por telefone.
2. Registre quem corta o acesso e como faz isso. Resultado esperado: o procedimento de bloqueio está nas mãos de uma pessoa identificada, com as credenciais necessárias.
3. Defina quem avisa o cliente. Resultado esperado: nenhuma comunicação externa sai sem dono combinado, porque o vazio gera mensagem desencontrada.
4. Nomeie quem registra tudo, minuto a minuto. Resultado esperado: a linha do tempo do incidente é escrita durante o evento, e não reconstruída semanas depois por memória.
5. Sem contrato assinado, treine quem já está dentro. Resultado esperado: a equipe pratica o plano em ambiente não produtivo, porque sem prontidão contratada o treino é o único caminho que resta.

Fonte: <https://www.cloudflare.com/cloudforce-one/services/incident-response/>

## O que muda para você

Imagine que seu time publica previews numerados a cada pull request, algo comum e aparentemente inofensivo. Uma ferramenta agêntica não precisa descobrir seu produto: ela testa pr-1, pr-2 e assim por diante, durante horas, e o que encontra são relatórios de teste que citam rotas, versões e nomes reais das suas aplicações internas. Esse é exatamente o padrão de 6 horas e 3.000 URLs varridas que a Cloudflare descreve, com 4.200+ relatórios baixados.

Agora suponha que um token de integração legítima, criado para só ler, esteja vivo desde um projeto que ninguém encerrou. Ele não precisa ser roubado com privilégio de escrita para virar problema: em 10 horas de varredura contínua, um token só de leitura levou 28 GB no caso relatado pela empresa.

Na prática, três decisões mudam. A primeira: seu inventário passa a incluir ambientes não produtivos e superfícies de conveniência, não só o que está no ar de verdade. A segunda: escopo de token e expiração viram item de revisão periódica, porque permissão pequena com tempo infinito dá volume grande. A terceira: você deixa de perguntar se tem resposta a incidente e passa a perguntar em quantas horas alguém aparece, por escrito.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## O que fazer hoje

As ações abaixo cabem num dia e não dependem de comprar nada. Elas produzem o dado que falta para qualquer decisão de contratação: o tamanho do seu buraco e o tempo real de resposta que você tem hoje.

1. Cronometre quanto tempo leva para você conseguir ajuda humana numa madrugada de sexta. Resultado esperado: um número em horas ou a confirmação de que a resposta é "não sei", que é o próprio diagnóstico.
2. Rode seu inventário de domínios, subdomínios e endpoints de API, com o passo anterior como roteiro. Resultado esperado: uma lista fechada de superfícies expostas, com dono para cada linha.
3. Abra os caminhos de preview e staging que existem hoje e confirme o que deles é alcançável sem identidade verificada. Resultado esperado: a lista dos ambientes que ainda dependem de URL pouco conhecida como única defesa.
4. Revogue ou reduza tokens e chaves de leitura sem dono claro, começando pelos que tocam dados sensíveis. Resultado esperado: nenhum token válido com escopo maior do que a tarefa que o criou.
5. Escreva a página com as quatro anotações de crise e coloque-a onde a equipe ache sem pedir senha a alguém. Resultado esperado: o plano existe fora da cabeça de uma pessoa.
6. Pergunte a um fornecedor de prontidão em quantas horas alguém aparece e o que exatamente o contrato garante. Resultado esperado: uma condição por escrito, comparável com o tempo que você mediu no primeiro item.

```
Application security > Incident Response
```

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## O que conferir

Números de fornecedor de segurança medem a demanda dele, não a do seu setor, e a diferença entre fato e interpretação precisa ficar clara em cada um deles. Use os dados como sinal de tendência e confira sempre o recorte: em qual janela, comparado a quê, medido por quem.

- Os 3.000% são volume de chamadas ao REACT desde 1º de dezembro, não contagem de ataques nem taxa de invasões bem-sucedidas. Além do post oficial, a Cloudflare não detalhou esse crescimento, então o dado não é auditável de fora.
- Os 190 bilhões diários do 2º trimestre de 2025 são requisições identificadas como suspeitas ou potencialmente maliciosas, e não ataques. Não use esse número para estimar incidentes reais.
- O caso das duas fases é anonimizado e contado pela empresa que atendeu, com a vítima não identificada. Ele ilustra comportamento de ferramenta agêntica; não serve como estatística de mercado.
- A Cloudflare tem milhões de clientes gratuitos e pagos e não divulga quantos usam os serviços do REACT, então não dá para transformar 3.000% em probabilidade de incidente por cliente.
- Os dados de fila vêm da Reuters, de 30 de novembro de 2026, e pertencem cada um a uma empresa: Sygnia (o volume de 29 de outubro contra janeiro a junho), GuidePoint Security (5 vezes nas chamadas de clientes regulares) e Cisco (outubro acima do dobro da média de 2026). Não misture as três.
- A recomendação de segurança de nível de produção ou borda com identidade verificada vale para sistemas não produtivos. Aplicar controle de acesso sem monitoramento não cobre o caso relatado, em que a entrada foi uma superfície de preview esquecida.
- Acesso ao Cloudforce One no painel exige assinatura, segundo a documentação do Security Center, e a página de serviços não apresenta preço público: prontidão se acerta com especialista.
- Escopo de leitura não é categoria segura: O caso de 28 GB em 10 horas foi feito com um token só de leitura. Confira escopo, dono e validade de todo token ativo.
- O que é hipótese nesta história: A explicação completa para o salto de dezembro. O que é fato: o número divulgado e a descrição das ferramentas agênticas que a Cloudflare diz estar observando.

Fonte: <https://developers.cloudflare.com/security-center/cloudforce-one/>

## Glossário

- Incident response: Área de segurança que age durante e depois de um ataque, para conter, entender o alcance e restaurar a operação.
- REACT: Unidade de resposta a incidente da Cloudflare, criada em 9 de outubro de 2025 para atender organizações durante ataques e vazamentos.
- Cloudforce One: Braço de serviços de segurança e inteligência de ameaças da Cloudflare, que oferece retainer de resposta a incidente.
- AOF (agentic offensive framework): Framework ofensivo agêntico; ferramenta de IA que executa uma tarefa de ataque em sequência, sem operador digitando a cada passo.
- Retainer: Contrato de prontidão assinado antes do incidente, que garante acesso a respondedores e preparação contínua.
- Playbook: Roteiro combinado de ações para um tipo de incidente, escrito antes de ele acontecer e ajustado ao ambiente do cliente.
- Exercício simulado (tabletop): Treino em que a equipe percorre um cenário de crise sem mexer em produção, para ver onde o plano quebra.
- Perícia (forense): Investigação técnica pós-incidente para reconstruir o que ocorreu, com cadeia de evidências.
- Staging: Ambiente que replica a produção para validar mudanças antes de publicar.
- QA: Garantia de qualidade; etapa e ambiente de testes do software antes do lançamento.
- Shadow IT: Sistemas e ferramentas usados pela equipe sem registro na área de TI.
- Preview de pull request: Versão temporária de uma mudança publicada numa URL própria, para revisão antes de entrar no ar.
- Endpoint de API: Endereço por onde um sistema chama outro; cada rota exposta é uma superfície de ataque.
- SQL injection: Técnica que injeta trechos de consulta em entradas da aplicação para manipular o banco de dados.
- Arquivo de segredo: Arquivo de configuração que guarda chaves e senhas, como /.env e /.git/config.
- Workers: Aplicações executadas na plataforma de computação distribuída da Cloudflare, alcançáveis por nome.
- Token de leitura: Credencial autorizada apenas a consultar dados, sem modificá-los.
- Identity-gated edge: Borda que só permite tráfego de identidade verificada, em vez de liberar por endereço ou costume.
- Requisição suspeita: Chamada de rede identificada como anômala ou potencialmente maliciosa; não equivale a um ataque concluído.

Fonte: <https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/>

## Para onde ir depois

O próximo passo é transformar a leitura em dois artefatos seus: o inventário de superfícies expostas e a página de quatro anotações, com o tempo de resposta humano cronometrado. Só depois disso faz sentido comparar ofertas de prontidão, porque aí você sabe o que está comprando.

- Leia o post da Cloudflare de 22 de dezembro de 2026 sobre defesa contra ciberataques com IA, de onde vêm as fases do ataque, a recomendação para ambientes não produtivos e os números da curva de dezembro: https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/
- Consulte o anúncio do REACT, de 9 de outubro de 2025, para entender como a equipe de resposta foi montada: https://blog.cloudflare.com/introducing-react-why-we-built-an-elite-incident-response-team/
- Abra a página de serviços de resposta a incidente da Cloudforce One para ver o que o retainer cobre, de planejamento proativo a perícia: https://www.cloudflare.com/cloudforce-one/services/incident-response/
- Reveja a reportagem da Reuters, de 30 de novembro de 2026, sobre empresas de cibersegurança recusando vítimas no pico de ataques com IA: https://live.euronext.com/en/financial-news/exclusive-overwhelmed-cyber-firms-turn-away-hack-victims-ai-powered-attacks-surge
- Estude a documentação do Cloudforce One no Security Center, que exige assinatura para acesso no painel: https://developers.cloudflare.com/security-center/cloudforce-one/
- Pratique o exercício de enumeração no seu próprio ambiente não prodativo, conferindo se URLs de preview respondem sem identidade verificada.
- Cronometre seu tempo de resposta a cada teste e registre o resultado na mesma página das quatro anotações, para ter histórico na próxima reunião.

Fonte: <https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off>

## Além do vídeo

- O post de 22 de dezembro de 2026 abre dizendo que, no mês seguinte à publicação da Cloudflare sobre o ARTEX, os ciberataques habilitados por IA dispararam, e que foi por início de dezembro que a empresa observou múltiplos atores usando AOF.
- O TechCrunch descreve o REACT como uma equipe que pareia a organização atingida com profissionais experientes de segurança para orientar a resposta e a tomada de decisão.
- A página de serviços da Cloudforce One organiza a oferta em três objetivos: melhorar a prontidão, conter ataques mais rápido e minimizar a interrupção do negócio.
- A mesma página oferece o 2026 Threat Report e uma ficha técnica do serviço, com contato via formulário para falar com um especialista.
- Na documentação do Security Center, o Cloudforce One aparece como plataforma de inteligência de ameaças com quatro áreas: Threat Events, Priority Intelligence Requirements, Requests for Information e Reports.
- Essa plataforma expõe a clientes conjuntos de dados de ameaças: APTs (o padrão), ataques DDoS, cybercrime, dispositivos comprometidos, proxies residenciais e ataques de WAF.
- Os times de Security Operations Center usam o Cloudforce One para investigar ameaças, rastrear adversários e agir, inclusive publicando regras de firewall e exportando indicadores.
- O post da Cloudflare tem a frase literal que virou recomendação do canal sobre sistemas não produtivos, o que permite citar o texto em inglês sem paráfrase.
- O texto do TechCrunch destaca que ataques com IA primeiro atacam os lugares onde as defesas são mais fracas, e não o ponto mais valioso.
- A cobertura do TechCrunch foi publicada às 8:43 AM PST de 23 de dezembro de 2026, com o tema classificado como Security.
