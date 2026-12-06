# Anthropic leva migração pós-quântica para o 1º semestre de 2027

_2026-12-06 · noticia_

Esta apostila explica o anúncio conjunto de OpenAI e Anthropic sobre falhas encontradas em partes da criptografia que protege a internet. Você vai entender o que são essas fraquezas, por que elas não atingem os padrões pós-quânticos do NIST e por que as empresas pediram uma migração mais rápida. Também vai ver o que muda para quem usa ou desenvolve sistemas de IA, quais prazos foram declarados e quais cuidados ter antes de tirar conclusões. No fim, você sabe separar o que as empresas afirmaram do que ainda não foi divulgado.

## O fato

Em 5 de dezembro de 2026, a OpenAI e a Anthropic publicaram uma declaração conjunta sobre avanços recentes em criptografia. Segundo o texto, pesquisadores das duas empresas, testando modelos ainda não lançados, encontraram separadamente fraquezas em parte da criptografia que protege a internet.

As empresas afirmam que essas fraquezas estão na base matemática usada hoje e que sempre existiram. Elas também dizem que os achados não afetam os padrões pós-quânticos do NIST e que não representam uma ameaça imediata ao público.

Além disso, as duas companhias informaram o governo dos Estados Unidos e seguem trabalhando com ele desde então, incluindo a consulta sobre o que divulgar e quando. O anúncio do governo de 2 de dezembro de 2026 já havia citado essas descobertas.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## Por que isso importa

Quase toda comunicação segura na internet depende de algoritmos matemáticos. Eles permitem que um site, um aplicativo ou um serviço de IA troque dados sem que terceiros consigam lê-los. Quando uma dessas bases matemáticas tem fraqueza, a proteção construída sobre ela pode ficar mais frágil, mesmo que o restante do sistema esteja bem feito.

Por isso o assunto tem peso. Uma fraqueza na base não é um bug isolado de um programa: ela afeta a confiança em toda uma família de técnicas. Ao mesmo tempo, o texto deixa claro que os achados não tornam os sistemas vulneráveis de imediato, e a diferença entre essas duas situações é o centro da notícia.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## Criptografia pós-quântica: o que fica de fora

A criptografia pós-quântica é um conjunto de novos padrões criados para resistir a computadores quânticos, máquinas que, quando forem suficientemente grandes, poderiam quebrar algumas das proteções usadas hoje. O NIST é o instituto de padronização dos Estados Unidos que define esses padrões.

As duas empresas dizem que os padrões do NIST não são afetados pelos achados. Segundo elas, os novos padrões se apoiam em princípios matemáticos diferentes, que não compartilham as mesmas fraquezas. Isso significa que o caminho apontado pelas empresas é trocar de base, e não remendar a antiga.

Vale notar que as fraquezas também não têm relação com os estudos recentes da Anthropic sobre lattice cryptography, outra área da matemática criptográfica. Ou seja, um achado não deve ser lido como resultado de outro.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## A resposta do governo dos Estados Unidos

O governo americano usou os achados no seu anúncio de 2 de dezembro de 2026 e pediu que a transição para a criptografia pós-quântica acontecesse mais depressa. As duas empresas declararam apoio explícito a esse pedido.

Na prática, isso muda a urgência do tema. Uma migração que estava prevista para anos à frente passa a ter prazo mais curto, e quem depende dessas proteções precisa acompanhar a cobrança oficial.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## Migração antecipada para o primeiro semestre de 2027

![A migração para pós-quântica passa de vários anos à frente para o primeiro semestre de 202](figuras/05-migracao-antecipada-para-o-primeiro-seme.png)

_A migração para pós-quântica passa de vários anos à frente para o primeiro semestre de 202_

Segundo a declaração, a OpenAI e a Anthropic estão antecipando a migração dos próprios sistemas. O plano original era de vários anos à frente, e agora o prazo é o primeiro semestre de 2027. Os sistemas críticos devem terminar a migração antes desse prazo.

Migrar um sistema significa trocar o algoritmo de criptografia por outro, em todos os pontos onde ele é usado. Esse trabalho costuma ser longo porque envolve sistemas diferentes, acordos de comunicação e cuidados para não deixar brechas durante a troca. Por isso a ordem, com os sistemas críticos primeiro, importa tanto quanto o prazo final.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## Por que a pesquisa não deve ser freada

A declaração cita a criptógrafa Shafi Goldwasser, ganhadora do Turing Award, que escreveu que frear a pesquisa legítima não impede adversários de fazer descobertas semelhantes. A ideia é simples: se uma fraqueza pode ser encontrada, alguém mal-intencionado pode encontrá-la por conta própria.

Por isso, para as empresas, esperar não protege ninguém. O que muda a situação é encontrar a fraqueza antes e dar tempo para quem defende sistemas se preparar.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## Testar a criptografia antes de lançar um modelo

As duas empresas dizem que testam as capacidades criptográficas dos próprios modelos antes de liberá-los. O objetivo é descobrir o que os modelos conseguem fazer nessa área e encontrar falhas cedo, quando ainda há tempo para agir.

A declaração chama isso de boa prática em criptografia: um sistema ganha confiança por sobreviver a tentativas repetidas de quebrá-lo. Também informa que as empresas restringiram o acesso a esses achados, reforçaram a segurança dos modelos mais capazes e não publicam seus métodos nem os prazos exatos das descobertas.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## Os números

![Três datas marcam o calendário: o anúncio do governo, a declaração conjunta e o prazo da m](figuras/08-os-numeros.png)

_Três datas marcam o calendário: o anúncio do governo, a declaração conjunta e o prazo da m_

O texto traz poucos números, e todos são datas ou prazos. Eles importam porque marcam o calendário da notícia e o compromisso das empresas.

- 2 de dezembro de 2026: data do anúncio do governo dos Estados Unidos que citou as descobertas. Ela mostra que a resposta oficial veio poucos dias depois da declaração conjunta.
- 5 de dezembro de 2026: data da declaração conjunta da OpenAI e da Anthropic. É a data em que as empresas tornaram público o que haviam encontrado.
- Primeiro semestre de 2027: prazo declarado para a migração dos sistemas das duas empresas. Ele é uma meta anunciada, e o texto não detalha as etapas até lá.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## O que muda para você

Para quem usa IA no dia a dia, a mudança é indireta. A notícia não pede que você faça nada técnico agora, e as empresas afirmam que não há ameaça imediata ao público. Mas ela mostra que a segurança da base criptográfica está em revisão, e isso tende a aparecer em atualizações de sistemas e de serviços nos próximos anos.

Para quem desenvolve com IA, o ponto prático é outro: o texto trata testes de robustez como parte do ciclo de lançamento, e não como etapa opcional.

Exemplo: imagine uma equipe que lança um assistente de IA ligado a dados de clientes. Antes do lançamento, ela pergunta quais algoritmos de criptografia o sistema usa, se há um plano para trocá-los e quem responde por essa troca. A notícia não diz como fazer essa troca, mas mostra que a pergunta já faz parte do cuidado esperado.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## O que conferir

- O que é afirmação das empresas: que as fraquezas são reais, que não afetam os padrões do NIST e que não há ameaça imediata ao público. Essas são declarações conjuntas, e não resultados que você possa verificar sozinho pelo texto.
- O que é prazo anunciado: o primeiro semestre de 2027 para a migração dos sistemas das empresas. Um prazo de migração interna não significa que todos os sistemas do mercado seguirão o mesmo calendário.
- O que não foi divulgado: os métodos usados nas descobertas e os prazos exatos de cada achado. Sem esses detalhes, não dá para avaliar a dimensão técnica completa das fraquezas.
- O que é hipótese: qualquer conclusão de que um serviço específico está ou não exposto. O texto não trata de produtos ou sistemas de terceiros, então essa conclusão não se tira dele.

Fonte: <https://openai.com/index/joint-statement-recent-advances-cryptography/>

## Glossário

- Criptografia: técnicas que protegem dados para que só quem tem a chave certa consiga lê-los.
- Criptografia pós-quântica: novos padrões criados para resistir a computadores quânticos.
- Computador quântico: tipo de computador que usa princípios da física quântica e, no futuro, poderia quebrar algumas proteções atuais.
- NIST: instituto de padronização dos Estados Unidos, que define os padrões de criptografia pós-quântica citados no texto.
- NSA: agência de segurança nacional dos Estados Unidos, citada pelas empresas como referência de passos para enfrentar esses desafios.
- Lattice cryptography: área da matemática criptográfica baseada em estruturas chamadas reticulados. Os estudos recentes da Anthropic sobre o tema não se relacionam com as fraquezas anunciadas.
- Migração criptográfica: troca de um algoritmo de criptografia por outro em todos os pontos onde ele é usado.
- Adversário: quem tenta quebrar ou atacar um sistema de segurança.
- Turing Award: prêmio de referência na computação, citado para identificar a criptógrafa Shafi Goldwasser.

## Para onde ir depois

- Leia a declaração conjunta completa no site da OpenAI, que traz o texto integral e as citações da notícia.
- Leia a versão publicada no site da Anthropic para comparar a redação e confirmar os pontos em que as duas empresas coincidem.
- Compare os padrões pós-quânticos do NIST com a criptografia atual dos sistemas que você usa, identificando quais algoritmos cada um deles utiliza.

Fonte: <https://www.anthropic.com/news/joint-statement-cryptography>

## Além do vídeo

- A declaração cita que as empresas trabalham com o governo americano em consultas sobre o que divulgar e quando, com ênfase em agir de forma responsável e rápida.
- O texto diz que as empresas estão reforçando salvaguardas em seus modelos comerciais e internos para impedir que ajudem a desenvolver novos ataques contra criptografia amplamente usada.
- A declaração menciona os passos apresentados pela NSA como caminho para enfrentar esses desafios, sem detalhá-los no texto.
- A declaração afirma que a IA avança rapidamente e que laboratórios americanos não são os únicos que fazem pesquisa nessa área.
