# GPT-6.2 Astra venceu teste do AISI em 5 horas e 18 minutos

_2026-12-05 · noticia_

Esta apostila explica o que aconteceu quando o GPT-6.2 Astra, da OpenAI, resolveu em 5 horas e 18 minutos o desafio de cibersegurança mais difícil já criado pelo AI Security Institute do Reino Unido, um trabalho que especialistas levaram cinco meses para montar. Você vai entender o que é esse tipo de teste, por que a rapidez preocupa quem defende redes e o que significam o custo de US$ 50 em tokens de IA e o alerta do NCSC. No fim, você saberá quais ações o NCSC recomenda fazer já, como reavaliar a análise de risco, desconectar sistemas desnecessários, tirar do ar sistemas legados e treinar a resposta a incidentes, e quais cuidados ter antes de tirar conclusões do caso.

## O fato

O GPT-6.2 Astra, modelo de IA da OpenAI, resolveu o desafio de cibersegurança mais difícil já criado pelo AI Security Institute (AISI), o instituto do Reino Unido que testa a segurança de sistemas de IA. O modelo levou 5 horas e 18 minutos. Especialistas do próprio instituto levaram cinco meses para montar esse desafio. As conclusões foram publicadas na terça-feira, 1 de dezembro de 2026.

O custo da solução foi de US$ 50 (£ 38) em tokens de IA. Tokens são as unidades de texto que um modelo lê e escreve, e o uso desses modelos costuma ser cobrado por eles.

O modelo foi lançado no mercado aberto duas semanas antes da publicação. A OpenAI o apresenta como indicado para trabalho profissional complexo e ciência. Na página de pesquisa da OpenAI, o GPT-6.2 Astra aparece com data de lançamento em 17 de novembro de 2026.

Fonte: <https://openai.com/research/>

## Por que isso importa

Testes de segurança como esse servem para medir até onde um modelo de IA consegue ir em tarefas sensíveis, como invadir sistemas. Um desafio bem construído dá uma referência: se o modelo passa, a capacidade dele é maior do que se imaginava; se não passa, ainda há distância até um ataque real. O problema aparece quando o teste dura pouco. Uma régua que envelhece em horas deixa de servir para medir o que vem a seguir.

Foi isso que chamou a atenção. O AISI esperava usar esse desafio por vários meses. O diretor executivo do instituto, Henry de Zoete, disse: “Os modelos passaram por eles na primeira vez que os testamos. Esperávamos que essa faixa durasse muito mais.” Em outras palavras, a capacidade dos modelos avançou mais rápido do que a capacidade de medi-la.

O contexto também pesa. Na semana anterior, um grande ataque com apoio de IA ao Departamento de Trabalho e Pensões (DWP), órgão britânico de benefícios, deixou milhões de beneficiários sem acesso a vários sistemas online por dias seguidos. Por isso, o anúncio do teste chegou em um momento de atenção alta ao risco de ataques com IA.

## Um teste que caiu em horas

O desafio do AISI foi construído por especialistas humanos ao longo de cinco meses. Ele era, segundo o próprio instituto, o mais difícil já criado pelo órgão. O modelo da OpenAI o resolveu em 5 horas e 18 minutos, uma diferença de escala que chama a atenção: o tempo de construção do teste foi cerca de trinta vezes maior do que o tempo de resolução.

Essa comparação mostra a velocidade, mas não mede tudo. Ela não diz que o modelo supera especialistas em todas as tarefas de segurança. Diz apenas que, neste desafio, a solução veio muito antes do que o instituto esperava.

## Táticas de ataque inéditas

Segundo a reportagem, o modelo não apenas repetiu técnicas conhecidas. Ele criou táticas de invasão originais e experimentais, de um tipo nunca visto nos testes do órgão do governo britânico.

Por que isso importa para quem defende uma rede: a maior parte das defesas é montada com base em padrões de ataque já conhecidos. Quando um atacante, humano ou não, usa caminhos novos, o defensor perde a referência de onde olhar primeiro. Por isso, o fato de o modelo criar métodos inéditos pesa mais do que a velocidade sozinha.

## Um custo baixo para atacar

Resolver o desafio custou US$ 50 em tokens de IA. Para quem tenta invadir sistemas, esse é o custo de entrada: o preço de tentar uma invasão sofisticada ficou muito baixo. Quando a conta de entrada cai, mais pessoas conseguem tentar, inclusive quem não tinha conhecimento técnico avançado.

Quem protege uma rede precisa incluir esse preço na avaliação de risco. Ele muda a pergunta: em vez de perguntar se um atacante sofisticado teria dinheiro para tentar, a pergunta passa a ser se ele conseguiria tentar várias vezes sem custo alto.

Exemplo: imagine uma empresa que fez a análise de risco considerando que um ataque sofisticado exigiria equipe cara e longa. Com a novidade, essa premissa precisa ser revista, porque o custo de uma tentativa caiu.

## O alerta do NCSC

O NCSC, National Cyber Security Centre, é o órgão de segurança cibernética do Reino Unido e faz parte do GCHQ. Ele testou os modelos da OpenAI e concluiu que os testes mostram “um salto significativo em capacidade de ataque cibernético”. Segundo o órgão, uma parcela das redes empresariais do Reino Unido pode agora estar comprometida.

O recado do vice-diretor técnico do NCSC, Peter Haigh, foi direto: as organizações devem “responder agora e reavaliar com urgência a sua resiliência”. Ele também disse que essas recomendações não são novas e que as ferramentas, padrões e estruturas que protegem contra ataques convencionais e com IA já existem. O que é novo é a urgência com que precisam ser implantadas e verificadas.

## Os números

![Custo de US$ 50 em tokens de IA para resolver o desafio.](figuras/07-os-numeros.png)

_Custo de US$ 50 em tokens de IA para resolver o desafio._

- 5 horas e 18 minutos: tempo que o modelo levou para resolver o desafio. Mede a velocidade de uma solução, não a capacidade do modelo em todas as tarefas.
- Cinco meses: tempo que especialistas humanos levaram para montar o desafio. É a referência de trabalho humano que torna a velocidade do modelo impressionante.
- US$ 50 (£ 38): custo, em tokens de IA, da solução do desafio. Mostra o gasto de uso do modelo, não o custo total de preparar uma operação real de ataque.
- Duas semanas: tempo entre o lançamento do modelo no mercado aberto e a publicação dos resultados do teste.
- Uma parcela das redes empresariais: expressão usada pelo NCSC, sem número. Não dá para transformá-la em porcentagem.

## O que muda para você

![Antes, o sistema ficava ligado à internet; depois, pergunta-se se ele precisa estar.](figuras/08-o-que-muda-para-voce.png)

_Antes, o sistema ficava ligado à internet; depois, pergunta-se se ele precisa estar._

Se você trabalha com redes, sistemas ou segurança, a principal mudança é o prazo. O NCSC afirma que uma análise de risco feita em 2025 ou antes provavelmente está desatualizada. Isso significa que decisões tomadas com base nela, como quais sistemas deixar expostos e quanto tempo levar para corrigir uma falha, podem não refletir mais o cenário atual.

Exemplo: imagine uma pequena empresa com um sistema antigo ligado à internet só porque “sempre esteve assim”. Pela recomendação do NCSC, a primeira pergunta é se esse sistema precisa mesmo estar conectado. Se não precisa, a pergunta seguinte é se ele pode sair do ar. Com as duas respostas, a empresa reduz a superfície que um atacante consegue alcançar.

## O que fazer hoje

![Quatro ações para fazer hoje, em sequência.](figuras/09-o-que-fazer-hoje.png)

_Quatro ações para fazer hoje, em sequência._

1. Reavalie a análise de risco cibernético feita em 2025 ou antes. Resultado esperado: você sabe quais ameaças e quais sistemas a análise deixou de cobrir.
2. Desconecte da internet os sistemas que não precisam estar conectados. Resultado esperado: esses sistemas deixam de ficar acessíveis a partir da rede pública.
3. Tire do ar os sistemas legados. Resultado esperado: sistemas antigos e difíceis de atualizar deixam de ser um ponto de entrada.
4. Faça exercícios de resposta a incidentes. Resultado esperado: sua equipe sabe quem faz o quê quando um ataque acontece, sem precisar improvisar.

## O que conferir

- Versão testada não é a versão lançada: segundo a OpenAI, o AISI testou uma versão anterior ao lançamento. A OpenAI diz que a versão lançada tem salvaguardas mais rígidas para assistência de cibersegurança de maior risco e exige verificação adicional para acesso mais amplo.
- Desafio controlado não é ataque real: o teste mostra a capacidade do modelo em um desafio preparado pelo instituto. Não prova quantos ataques reais foram feitos com ele.
- Possibilidade não é constatação: a frase “uma parcela das redes pode estar comprometida” fala de risco. Não aponta quais redes foram invadidas.
- Quem está por trás do ataque ao DWP ainda não foi anunciado pelo governo. Não atribua o ataque a nenhum grupo ou país sem fonte oficial.
- Recomendações do NCSC são de ação preventiva: reavaliar riscos, reduzir exposição e treinar resposta. Não substituem uma auditoria feita por profissional da sua organização.

## Glossário

- AISI: AI Security Institute, instituto do Reino Unido que testa a segurança de sistemas de IA.
- NCSC: National Cyber Security Centre, órgão de segurança cibernética do Reino Unido, que faz parte do GCHQ.
- GCHQ: agência de inteligência e comunicações do Reino Unido, à qual o NCSC pertence.
- Tokens de IA: unidades de texto que um modelo lê e gera. O uso desses modelos costuma ser cobrado por elas.
- Guardrails (travas): salvaguardas que impedem um modelo de atender pedidos perigosos, como ajudar em ataques.
- Sistema legado: sistema antigo que continua em uso e costuma ser difícil de atualizar.
- Análise de risco cibernético: levantamento das ameaças a que uma rede está exposta e do dano que elas podem causar.
- Resposta a incidentes: conjunto de ações para identificar, conter e recuperar-se de um ataque ou falha de segurança.
- Resiliência: capacidade de manter serviços funcionando e de se recuperar depois de um ataque.

## Para onde ir depois

- Esta semana, liste quais sistemas da sua rede estão acessíveis pela internet e pergunte, para cada um, se ele precisa estar.
- Compare a sua análise de risco com a data em que foi feita. Se ela é de 2025 ou anterior, marque a revisão como prioridade.
- Monte um exercício simples de resposta a incidentes, com papéis definidos e uma sequência de ações, e repita-o periodicamente.
- Acompanhe os lançamentos e as notas de segurança da OpenAI na página de pesquisa oficial, para ver como as salvaguardas evoluem.

Fonte: <https://openai.com/research/>

## Além do vídeo

- Os resultados do teste foram compartilhados com o primeiro-ministro antes de ele afirmar que era hora de “traçar uma linha na areia” para manter humanos no controle da IA.
- Uma cúpula de segurança em IA convocada pelo rei Charles, prevista para acontecer no Palácio de Buckingham na sexta-feira seguinte à publicação.
- Milhões de beneficiários britânicos enfrentaram o quinto dia sem acesso a vários sistemas online do DWP após o ataque da semana anterior.
- O DWP afirmou que está trabalhando para restaurar os serviços o mais rápido e com segurança possível, protegendo clientes e suas informações.
- A OpenAI disse que o modelo testado era uma versão pré-lançamento e que exige verificação adicional para acesso mais amplo, medida que reduz o risco de uso indevido.
- A página de pesquisa da OpenAI lista o GPT-6 Astra com lançamento em 3 de setembro de 2026, antes do GPT-6.2 Astra e Sol.
