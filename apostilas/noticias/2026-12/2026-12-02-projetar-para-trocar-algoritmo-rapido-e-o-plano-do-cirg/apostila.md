# Projetar para trocar algoritmo rápido é o plano do CIRG

_2026-12-02 · noticia_

Esta apostila explica o resultado de quatro artigos teóricos sobre reticulados que a Anthropic anunciou em 30 de novembro de 2026, e a avaliação do Cryptography Incident Review Group (CIRG) sobre eles. Você vai entender o que são reticulados, quais problemas o resultado cobre e por que o ganho teórico não quebra, na prática, os parâmetros atuais de ML-KEM e ML-DSA. Também vai saber o que o CIRG recomenda para a migração pós-quântica: manter a transição, usar o nível de segurança mais alto que cada aplicação comporta, considerar esquemas híbridos e projetar sistemas com agilidade criptográfica.

## O fato

A Anthropic anunciou, em 30 de novembro de 2026, quatro artigos teóricos sobre criptografia baseada em reticulados. Segundo a empresa, modelos Claude ainda não lançados ajudaram a encontrar os resultados. Essa afirmação é da própria Anthropic, e o leitor deve tratá-la como declaração da empresa.

A avaliação do Cryptography Incident Review Group (CIRG) concluiu que o algoritmo descrito nos artigos não compromete, na prática, os parâmetros atuais de ML-KEM e ML-DSA. Ou seja, o resultado existe no plano teórico, mas o grupo não o considera um ataque prático contra os padrões em uso.

## Por que isso importa

A criptografia pós-quântica é desenvolvida para resistir a ataques de futuros computadores quânticos. Ela protege, por exemplo, a troca de chaves e as assinaturas digitais que hoje dependem de problemas matemáticos que um computador quântico de grande escala poderia, em tese, atacar com mais facilidade.

Reticulados são estruturas matemáticas formadas por pontos regulares em um espaço de muitas dimensões. Os problemas construídos sobre essas estruturas são difíceis de resolver, e é por isso que os padrões pós-quânticos mais usados se apoiam neles. Quando um artigo mostra que um tipo de problema pode ser resolvido com mais eficiência, a pergunta certa é: quais sistemas reais usam exatamente esse tipo de problema?

## Quais problemas estão no escopo

O resultado discutido pela Anthropic se concentra em uma família específica: certos problemas de reticulados modulares estruturados, incluindo algumas versões de Ring-LWE e Module-LWE, segundo o CIRG. ML-KEM e ML-DSA são os padrões do NIST relacionados a essa estrutura matemática.

O escopo descrito pelo CIRG é restrito a esses problemas estruturados. Isso significa que um problema de reticulado fora dessa família não entra no resultado. A avaliação também aponta que não houve avanço em ataques clássicos contra os principais sistemas baseados em reticulados, nem em ataques quânticos contra reticulados não estruturados.

Estreito não quer dizer que tudo fora dele esteja garantido. O escopo mostra apenas onde o resultado se aplica; a segurança de outros sistemas precisa ser avaliada por seus próprios critérios.

## Por que o ganho não quebra os parâmetros atuais

A vantagem assintótica é um ganho que aparece quando um dos parâmetros do problema cresce sem limite. No caso descrito, esse parâmetro é o grau n. Vantagem assintótica não é a mesma coisa que um ataque pronto: ela descreve como o esforço muda quando o tamanho do problema aumenta.

ML-KEM e ML-DSA aumentam seus níveis de segurança elevando o posto k e mantêm n=256. Como os padrões não escalam pelo parâmetro ao qual se aplica a vantagem, o resultado não se traduz diretamente em um ataque prático contra os parâmetros atuais, segundo o CIRG.

O grupo também compara o custo de atacar esses parâmetros com o que já se conhece. Atacar esses parâmetros exigiria muito mais computação do que os melhores ataques conhecidos, além de um computador quântico de grande escala. Esse custo é o que mantém o risco longe dos parâmetros atuais.

## A migração continua

Mesmo com esse alívio, o CIRG recomenda que a migração pós-quântica continue. O ganho teórico merece atenção, mas não justifica parar o trabalho de transição.

O alívio vale para os parâmetros atuais, não para qualquer sistema. Um sistema que usa outro tipo de problema, ou outro parâmetro, precisa de avaliação própria. Quem já começou a transição deve seguir sem pausa.

## Os números

![O valor fixo do grau n, 256, nos padrões ML-KEM e ML-DSA.](figuras/06-os-numeros.png)

_O valor fixo do grau n, 256, nos padrões ML-KEM e ML-DSA._

- 30 de novembro de 2026: data do anúncio da Anthropic sobre os quatro artigos. Indica quando a empresa tornou o resultado público; não indica quando um ataque prático estaria disponível.
- Quatro artigos: a quantidade de trabalhos teóricos anunciados. São resultados de pesquisa, não produtos nem ferramentas de ataque.
- n=256: valor fixo do grau n nos padrões ML-KEM e ML-DSA. Como a vantagem assintótica cresce com n, e esse parâmetro não aumenta nesses padrões, o ganho não se aplica diretamente a eles.
- Posto k: parâmetro que os padrões ML-KEM e ML-DSA elevam para subir o nível de segurança. Aumentar k não é o mesmo que aumentar n, e é por isso que a vantagem descrita não alcança essa escala de crescimento.

## Recomendação 1: o nível mais alto possível

O CIRG recomenda usar o nível de segurança mais alto que cada aplicação comporta. A recomendação não fixa um nível único para todos os sistemas, porque cada aplicação tem limites diferentes de custo, desempenho e capacidade.

Na prática, a decisão é caso a caso. Antes de fixar o nível de um sistema, é preciso olhar o que ele aguenta. Um sistema com pouca folga de processamento pode ter um teto diferente de outro, e a recomendação pede o maior nível que cabe dentro desse teto.

## Recomendação 2: esquemas híbridos

Um esquema híbrido combina algoritmos que se apoiam em fundamentos matemáticos diferentes. A ideia é que, se um dos fundamentos cair, a proteção ainda dependa do outro. O CIRG recomenda considerar esse tipo de combinação.

Essa diversificação de risco tem um preço. Um esquema híbrido é mais complexo para operar, para implementar e para manter. Esse custo pesa no dia a dia da equipe, e precisa entrar na decisão junto com o ganho de proteção.

## Recomendação 3: agilidade criptográfica

Agilidade criptográfica é a capacidade de um sistema trocar de algoritmo sem ser reconstruído. O CIRG recomenda projetar sistemas para que os algoritmos possam ser substituídos rapidamente.

Sistemas com agilidade sofrem menos quando uma troca chega. Esse princípio vale para qualquer ajuste futuro, não só para este caso. Na prática, significa separar a escolha do algoritmo do resto do código, para que a troca afete um ponto e não o sistema inteiro.

## O que muda para você

![Antes, a função era chamada em dez pontos; depois, uma única camada escolhe o algoritmo.](figuras/10-o-que-muda-para-voce.png)

_Antes, a função era chamada em dez pontos; depois, uma única camada escolhe o algoritmo._

Se você trabalha com sistemas que protegem dados ou identidades, o resultado não exige troca imediata de padrão. A recomendação é continuar a migração, escolher o nível adequado para cada aplicação e preparar a arquitetura para trocas futuras.

Exemplo: imagine que uma equipe tem um sistema de login que chama a função de criptografia diretamente em dez pontos do código. Se o padrão mudar, ela precisa alterar dez lugares e testar tudo de novo. Se a chamada passar por uma única camada que escolhe o algoritmo, a mesma troca fica restrita a um ponto. É isso que a agilidade criptográfica resolve.

## O que fazer hoje

![Três passos para agir hoje: listar aplicações, definir o nível por caso e avaliar híbridos](figuras/11-o-que-fazer-hoje.png)

_Três passos para agir hoje: listar aplicações, definir o nível por caso e avaliar híbridos_

1. Mantenha a migração pós-quântica em andamento. Resultado esperado: o trabalho de transição segue sem pausa, sem esperar pelo fim da discussão sobre este resultado.
2. Liste as aplicações que usam ML-KEM ou ML-DSA e o nível de segurança de cada uma. Resultado esperado: você sabe quais sistemas usam os padrões e em qual nível estão.
3. Para cada aplicação, identifique o nível mais alto que ela comporta em custo e desempenho. Resultado esperado: você tem um nível definido por caso, e não um nível único para tudo.
4. Avalie se algum sistema deve usar esquemas híbridos e registre o custo de complexidade que a combinação traria. Resultado esperado: a decisão sobre híbrido fica documentada com ganho e custo.
5. Separe a escolha do algoritmo do resto do sistema. Resultado esperado: uma troca futura de algoritmo afeta um ponto do código, e não a arquitetura inteira.

## O que conferir

- O resultado é teórico. A avaliação do CIRG indica que ele não compromete, na prática, os parâmetros atuais de ML-KEM e ML-DSA, mas não transforma o artigo em ferramenta de ataque.
- O escopo é restrito a certos problemas modulares estruturados. Antes de concluir que um sistema está coberto ou não, confirme qual problema matemático ele usa.
- A vantagem assintótica depende do crescimento do grau n. Os padrões atuais fixam n=256, por isso o ganho não se aplica diretamente a eles.
- O alívio vale para os parâmetros atuais. Sistemas com outros parâmetros ou outros problemas precisam de avaliação própria.
- Os dados sobre os artigos e sobre os modelos Claude vêm da Anthropic. São afirmações da empresa, e o leitor deve tratá-las como tal.
- Esquemas híbridos aumentam a complexidade de operação. Antes de adotar um, meça o custo de manter a combinação.

## Glossário

- Reticulado: estrutura matemática formada por pontos regulares em muitas dimensões, usada como base de problemas difíceis de resolver.
- Ring-LWE e Module-LWE: famílias de problemas baseadas em reticulados estruturados, citadas no escopo do resultado.
- ML-KEM: padrão do NIST para troca de chaves pós-quântica.
- ML-DSA: padrão do NIST para assinaturas digitais pós-quânticas.
- NIST: instituto de padrões dos Estados Unidos, que define os algoritmos citados nesta apostila.
- Grau n: parâmetro do problema matemático cujo crescimento aumenta a vantagem assintótica. Nos padrões citados, vale 256.
- Posto k: parâmetro que os padrões ML-KEM e ML-DSA elevam para subir o nível de segurança.
- Vantagem assintótica: ganho que aparece quando um parâmetro cresce sem limite; não equivale a um ataque pronto.
- Criptografia pós-quântica: criptografia desenhada para resistir a ataques de computadores quânticos.
- Computador quântico de grande escala: máquina quântica capaz de executar ataques contra criptografia atual; é um requisito citado para os ataques analisados.
- Esquema híbrido: combinação de algoritmos baseados em fundamentos matemáticos diferentes.
- Agilidade criptográfica: capacidade de trocar algoritmos de um sistema sem reconstruí-lo.

## Para onde ir depois

- Refaça a lista de aplicações com ML-KEM e ML-DSA e marque, para cada uma, o nível atual e o nível máximo que ela comporta.
- Pratique a separação entre a escolha do algoritmo e o restante do código em um sistema pequeno, para ver na prática o quanto uma troca fica restrita a um ponto.
- Acompanhe novos resultados sobre reticulados e compare cada um com o escopo descrito aqui antes de concluir qualquer impacto.

## Além do vídeo

- Outros resultados reforçam a base teórica dos sistemas que usam reticulados não estruturados, segundo a avaliação do CIRG.
- A avaliação do CIRG reúne as orientações de migração em um conjunto único: manter a transição, usar o nível mais alto compatível, considerar esquemas híbridos e projetar para agilidade criptográfica.
