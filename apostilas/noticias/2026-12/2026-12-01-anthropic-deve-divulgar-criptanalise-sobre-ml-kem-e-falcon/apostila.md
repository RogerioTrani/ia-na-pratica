# Anthropic deve divulgar criptanálise sobre ML-KEM e Falcon

_2026-12-01 · noticia_

Esta apostila explica o achado de criptanálise que a Anthropic apresenta em sua página oficial, obtido com o Claude Mythos Preview a partir de comandos enviados ao modelo. Você vai entender o que é criptografia pós-quântica e por que cifras de reticulados estão no centro do caso. Vai ver a diferença entre os dois ataques descritos pela empresa, o HAWK e o AES com rodadas reduzidas, e o que as reportagens atribuem a Nadim Kobeissi e Jack Cable sobre ML-KEM, Falcon, ML-DSA, RSA, Bitcoin e Ethereum. Também vai separar o que muda no longo prazo do que segue igual nos sistemas em produção, e aprender a ler cada número do caso com o seu significado.

## O fato

Segundo reportagens do setor, a Anthropic deve divulgar nesta semana um resultado de criptanálise obtido integralmente a partir de comandos enviados ao Claude, seu modelo de linguagem. Criptanálise é o estudo de como enfraquecer ou quebrar algoritmos de criptografia. O alvo declarado são cifras desenhadas para resistir a computadores quânticos, a próxima geração de proteção digital.

O pesquisador Nadim Kobeissi relatou no X que a publicação deve sair nos próximos dias e classificou o achado como importante. Ele ressalva que o RSA, um dos esquemas de criptografia mais antigos em uso na internet, fica fora do alcance do estudo. Jack Cable, pesquisador de segurança da Cogniton, publicou no X o título do artigo.

A página oficial da Anthropic descreve os dois resultados técnicos que já aparecem publicados: um ataque melhorado contra o HAWK, um esquema de assinatura digital pós-quântico, e um novo ataque contra uma versão reduzida do AES. Os dois foram obtidos com o Claude Mythos Preview. A empresa afirma que nenhum dos dois afeta, por enquanto, sistemas em produção.

Fonte: <https://www.anthropic.com/research/discovering-cryptographic-weaknesses>

## Por que isso importa

![A criptografia faz dois tipos de tarefa: a cifra e a assinatura digital.](figuras/02-por-que-isso-importa.png)

_A criptografia faz dois tipos de tarefa: a cifra e a assinatura digital._

Existem dois tipos de tarefa que a criptografia faz no dia a dia. O primeiro é a cifra, que transforma a informação para que só quem tem a chave consiga lê-la. O segundo é a assinatura digital, que prova que uma mensagem veio de quem diz tê-la enviado e não foi alterada. A página da Anthropic dá um exemplo simples: ao abrir um site, o navegador verifica, com um algoritmo de assinatura digital, que está falando com o site autêntico. Depois, o tráfego entre você e o site é protegido por cifras simétricas.

Essa proteção depende de algoritmos matemáticos. Se um deles tem uma falha, não é só um programa que pode ser atualizado: a falha está na base. Por isso a Anthropic separa dois tipos de problema. Nas bibliotecas de código, as falhas anteriores vinham de erros de implementação, isto é, de como programadores usaram os algoritmos. Agora, segundo a empresa, o modelo encontrou falhas matemáticas nos próprios algoritmos.

A criptografia pós-quântica nasce desse risco. Em 2022, o NIST, instituto de padronização dos Estados Unidos, abriu chamada para novos sistemas de assinatura que continuem seguros mesmo diante de computadores quânticos, caso eles sejam construídos. Esses computadores poderiam quebrar a maior parte das assinaturas usadas hoje. A transição leva anos, por isso quem planeja migrações começa a avaliar os candidatos agora.

## Os dois achados da página oficial

![O automorfismo reduz o tamanho efetivo da chave do HAWK por um fator de dois.](figuras/03-os-dois-achados-da-pagina-oficial.png)

_O automorfismo reduz o tamanho efetivo da chave do HAWK por um fator de dois._

O primeiro achado atinge o HAWK, um dos candidatos da terceira rodada da chamada do NIST. A segurança do HAWK se baseia no chamado Lattice Isomorphism Problem. O ataque encontra uma simetria específica e até então pouco explorada no reticulado usado pelo HAWK, chamada automorfismo não trivial. Segundo a Anthropic, esse automorfismo permite um ataque de enumeração mais rápido. Ainda é um ataque exponencial, mas reduz o tamanho efetivo da chave por um fator de dois. Para manter o mesmo nível de segurança, seria preciso dobrar o tamanho das chaves do HAWK, o que, segundo a empresa, elimina muitas das razões que tornavam o esquema atraente.

O segundo achado mira o AES, cifra simétrica adotada pelo NIST em 2001 e uma das mais estudadas da história. O AES repete a mesma função interna por várias rodadas. O AES-128 tem 10 rodadas, mas o ataque funciona apenas numa versão modificada com 7 delas. A técnica usada é o ataque de encontro no meio, que troca tempo por memória, guardando resultados intermediários para reutilizá-los. Segundo a Anthropic, o ataque melhora a velocidade dos melhores ataques anteriores contra essa versão reduzida entre 200 e 800 vezes. Ele não quebra o AES completo.

A empresa ressalta que nenhum dos dois resultados tem impacto prático nos sistemas atuais. O HAWK é apenas um candidato e não está implantado. O ataque ao AES atinge uma versão reduzida. Para o público, o valor desses achados está em mostrar o potencial de modelos de IA de fronteira para encontrar falhas em algoritmos importantes, antes e depois de sua implantação.

Fonte: <https://www.anthropic.com/research/discovering-cryptographic-weaknesses>

## Como o achado sobre o HAWK foi obtido

![O modelo revisou a literatura, raciocinou, experimentou e depois verificou o ataque.](figuras/04-como-o-achado-sobre-o-hawk-foi-obtido.png)

_O modelo revisou a literatura, raciocinou, experimentou e depois verificou o ataque._

Segundo a Anthropic, o Claude Mythos Preview trabalhou de forma semiautônoma, em um ambiente agêntico, com orientação humana ocasional e direção não técnica. Antes de propor o ataque, o modelo fez uma extensa revisão da literatura para entender o estado da arte, seguida de raciocínio matemático substancial e experimentos computacionais. Depois de encontrar o ataque, ele montou um pipeline de verificação de ponta a ponta, para se convencer de que o ataque estava correto e para convencer o operador humano.

O fluxo usava vários agentes trabalhando em conjunto em um ambiente isolado, com acesso a ferramentas como Python e Sage e a trabalhos criptográficos publicados. O operador humano tinha formação em ciência da computação teórica, mas não era especialista em criptografia baseada em reticulados. Segundo a empresa, a ideia-chave surgiu de uma dupla de agentes: o primeiro a descartou como inviável, e o segundo encontrou como explorá-la por completo. Os dois trocaram mensagens até concordarem que havia um ataque eficaz. Todo o trabalho, de encontrar a até verificar, levou cerca de 60 horas.

Fonte: <https://www.anthropic.com/research/discovering-cryptographic-weaknesses>

## Os alvos citados: ML-KEM, Falcon e ML-DSA

As reportagens dizem que o escopo do artigo inclui ML-KEM, Falcon e ML-DSA, além de cifras baseadas em reticulados. Reticulados são estruturas geométricas de muitas dimensões. A segurança desses esquemas depende de problemas matemáticos difíceis sobre essas estruturas, e a indústria pretende adotá-los no lugar do RSA justamente para ganhar proteção contra ataques quânticos. Por isso o achado mira o substituto planejado, e não o sistema que está em uso hoje.

Segundo Jack Cable, esses métodos difundidos seguem protegidos diante dos atacantes atuais. Na leitura dele, o peso do resultado está no planejamento de longo prazo, e não na segurança das redes em operação. Vale notar que essa afirmação é de Cable e a inclusão desses esquemas no artigo ainda será conferida na publicação completa. Até lá, trate essa lista como relato da reportagem.

## O que não muda: RSA, Bitcoin e Ethereum

Nadim Kobeissi afirma que o RSA fica fora do alcance do estudo. Na avaliação dele, moedas digitais de grande porte, como Bitcoin e Ethereum, também não são ameaçadas. Segundo a reportagem, o achado não compromete o RSA nem as redes de Bitcoin e Ethereum. São declarações de Kobeissi, não de um documento técnico do artigo.

A distinção é importante. Um achado contra cifras de reticulados não é, por si só, um achado contra o RSA ou contra as redes de criptoativos. A reportagem registra que, na avaliação de Cable, os métodos difundidos hoje seguem protegidos diante dos atacantes atuais. A consequência prática para quem opera sistemas hoje é que nada muda no curtíssimo prazo.

## Quem valida: o CIRG

O engenheiro da Anthropic Steve Weis divulgou o endereço do Cryptography Incident Review Group, o CIRG. É um grupo de revisão independente que reúne 21 especialistas em criptografia, com vínculos com Stanford e com o MIT. A Johns Hopkins também está entre as instituições representadas.

O CIRG deve publicar um pronunciamento, e a Anthropic deve publicar o artigo completo. Segundo a reportagem, esses dois documentos devem mostrar o alcance real do achado. Quando ler a cobertura de outras fontes, compare o que cada uma afirma com o que está no pronunciamento e no artigo.

## O contexto: os rumores desde novembro

Em 29 de novembro de 2026, sinais de que laboratórios de IA haviam superado uma barreira teórica já se acumulavam, e um painel de especialistas preparava um posicionamento público. Nesse período, o cientista da computação Scott Aaronson repetiu em seu blog que tem informação específica sobre um avanço em criptanálise teórica a ser anunciado por laboratórios de IA. Ele próprio pondera que o avanço não exporia a perigo imediato os sistemas criptográficos em uso hoje, embora tenha ouvido rumores de rupturas mais amplas, que seriam perigosas se confirmados.

No dia seguinte, em 30 de novembro de 2026, Steve Weis voltou ao X para delimitar o que tinha feito na véspera. Segundo ele, a intenção era apenas chamar atenção para um grupo de revisão independente, sem vínculo com a Anthropic. Essa correção é a razão pela qual a figura do CIRG aparece separada da empresa na cobertura.

## Os números

Os números do caso têm unidades e comparações diferentes. Leia cada um com o que ele mede, e não como uma medida geral de risco.

- 60 horas: tempo total de trabalho para encontrar, desenvolver e verificar o ataque ao HAWK. Não é tempo de computação contínua.
- Cerca de US$ 100.000: custo estimado em API para o processo de descoberta de cada um dos dois resultados, segundo a Anthropic.
- Fator de dois: redução do tamanho efetivo da chave do HAWK. Para o mesmo nível de segurança, as chaves precisariam dobrar de tamanho.
- 2^64 para 2^38: custo esperado de um ataque completo de recuperação de chave contra o HAWK-256, que se acreditava ser 2^64 e que foi demonstrado como 2^38. Segundo a Anthropic, para chaves maiores o HAWK continua impraticável de atacar. O ataque é mais rápido que os conhecidos, mas continua exponencial, e não de tempo polinomial.
- 200 a 800 vezes: ganho de velocidade sobre os melhores ataques anteriores contra o AES com 7 das 10 rodadas. Não é ganho contra o AES completo.
- 2^105: quantidade de textos claros escolhidos que o trabalho anterior, que o novo ataque estende, supunha poder pedir cifrados. Segundo a Anthropic, esse ataque anterior é completamente impraticável; o número serve para medir o custo da técnica.
- 21 especialistas: integrantes do CIRG, com vínculos com Stanford, MIT e Johns Hopkins, entre outras instituições.
- 2001 e 2022: 2001 é o ano em que o NIST adotou o AES; 2022 é o ano em que o NIST abriu a chamada por novos sistemas de assinatura pós-quânticos.

## O que muda para você

Imagine que você acessa o site da sua corretora. O navegador confere, com criptografia de assinatura digital, que está falando com o site autêntico, e depois protege a troca de dados com uma cifra simétrica. Esse é o caminho que a Anthropic descreve com o exemplo de um site na internet.

Um achado contra um candidato pós-quântico não muda essa verificação de hoje, porque, segundo a empresa, nenhum sistema em produção precisa mudar. O que muda é o planejamento: quem vai migrar para cifras pós-quânticas nos próximos anos precisa incluir esse novo mapa de risco na conta. Para você, a mudança é de horizonte, e não de rotina.

## O que fazer hoje

1. Leia a página oficial da Anthropic antes de confiar em qualquer resumo. Resultado esperado: você separa o que está descrito no documento técnico do que circula em posts e reportagens.
2. Não altere sistemas em produção por causa deste achado. Segundo a Anthropic, nenhum software em produção precisa mudar como resultado. Resultado esperado: sua operação segue como está, com o planejamento de longo prazo registrado para revisão.
3. Acompanhe o pronunciamento do CIRG e o artigo completo da Anthropic. Resultado esperado: você sabe se o alcance do achado inclui os esquemas que interessam ao seu caso, como ML-KEM, Falcon e ML-DSA.

## O que conferir

Nem tudo o que circula sobre o caso tem o mesmo peso. Distinga o que é fato técnico, o que é relato de terceiros e o que é hipótese.

Fato técnico: os dois resultados descritos na página oficial da Anthropic, com seus números e recortes. Relato de terceiros: a inclusão de ML-KEM, Falcon e ML-DSA no escopo, as declarações de Kobeissi sobre RSA, Bitcoin e Ethereum, e a leitura de Cable sobre a segurança atual. Hipótese: a ideia de uma ruptura mais ampla, que Aaronson diz ter ouvido em rumores e que ainda não tem base publicada.

Revisão humana é o ponto de chegada. A verificação independente vem do CIRG e da publicação completa do artigo. Antes de tirar conclusões sobre migração, espere esses documentos.

Este conteúdo é informativo e não é recomendação de investimento. Decisões financeiras devem ser tomadas com o auxílio de um profissional certificado.

- Não confunda o ataque ao HAWK com ataque ao RSA: são coisas diferentes, e a reportagem atribui a Kobeissi a afirmação de que o RSA fica fora do alcance.
- Não leia o ganho de 200 a 800 vezes como quebra do AES. O alvo é uma versão com 7 de 10 rodadas.
- Não leia 2^38 como custo prático: a própria empresa diz que o ataque continua exponencial e que, para chaves maiores, o HAWK segue impraticável de atacar.

## Glossário

- Criptanálise: estudo de como enfraquecer ou quebrar um algoritmo de criptografia.
- Criptografia pós-quântica: algoritmos pensados para resistir a ataques de computadores quânticos, caso eles sejam construídos.
- Cifra: método matemático que transforma a informação para que só quem tem a chave consiga lê-la.
- Assinatura digital: mecanismo que prova a origem de uma mensagem e que ela não foi alterada.
- Cifra simétrica: cifra em que a mesma chave cifra e decifra, como o AES.
- Cifra de reticulados: família de algoritmos cuja segurança se apoia em problemas geométricos de alta dimensão.
- RSA: um dos esquemas de criptografia de chave pública mais antigos em uso na internet.
- HAWK: candidato a assinatura digital pós-quântica, da terceira rodada da chamada do NIST.
- AES: cifra simétrica adotada pelo NIST em 2001, muito usada para proteger dados.
- Rodada: cada repetição da função interna que o AES aplica sobre os dados; o AES-128 tem 10.
- Chave efetiva: medida do esforço necessário para recuperar a chave; reduzi-la facilita o ataque.
- Ataque de encontro no meio (meet-in-the-middle): técnica que troca tempo por memória, guardando resultados intermediários para reutilizá-los.
- CIRG: Cryptography Incident Review Group, grupo de revisão independente de especialistas em criptografia.
- ML-KEM, ML-DSA e Falcon: esquemas pós-quânticos citados nas reportagens como parte do escopo do artigo.

## Para onde ir depois

- Leia a página oficial da Anthropic sobre o achado, com o detalhamento técnico dos dois resultados. Pratique identificando, em cada parágrafo, se a afirmação é da empresa, de um especialista ou de uma reportagem.
- Estude a diferença entre falha de implementação e falha matemática no algoritmo. Pratique explicando com suas palavras por que cada uma exige uma resposta diferente.
- Conheça o CryptanalysisBench, o benchmark que a Anthropic criou com pesquisadores da ETH Zurich, da Tel Aviv University e da TU Berlin para avaliar LLMs em criptanálise. Pratique localizando, na documentação, quais cifras ele reúne.
- Acompanhe o pronunciamento do CIRG e o artigo completo da Anthropic, e compare o que eles confirmam com o que foi publicado nesta apostila.

## Além do vídeo

- Scott Aaronson é um cientista da computação que já fez pesquisa na OpenAI e leva a afirmação sobre o avanço a diferentes espaços desde o outono do Hemisfério Norte.
- Aaronson também cita a recente demonstração de que VP não equivale a VNP, um passo para resolver o clássico problema P versus NP.
- Segundo a página oficial da Anthropic, o HAWK sobreviveu a duas rodadas de revisão humana de especialistas ao longo de dois anos antes do ataque.
- A página oficial lembra que o SIKE, outro candidato da padronização, foi quebrado em uma hora em um laptop durante a avaliação dos concorrentes do ML-KEM e do ML-DSA.
- A Anthropic compartilhou cópias antecipadas com parceiros do governo e da indústria dos Estados Unidos e seguiu procedimentos de divulgação responsável; no caso do HAWK, o ataque foi enviado aos autores em junho.
- A empresa afirma que acredita que a revisão de especificações como a do HAWK com IA será uma ferramenta poderosa no desenvolvimento de novos padrões criptográficos.
