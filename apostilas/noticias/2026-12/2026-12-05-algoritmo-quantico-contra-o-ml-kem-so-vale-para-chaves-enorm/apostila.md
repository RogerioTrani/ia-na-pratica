# Algoritmo quântico contra o ML-KEM só vale para chaves enormes

_2026-12-05 · noticia_

A Anthropic publicou quatro papéis teóricos sobre criptografia em reticulado. Um deles traz um algoritmo quântico que, em teoria, resolve mais rápido parte da matemática por trás de ML-KEM e ML-DSA, mas só com chaves muito maiores que as usadas na prática. Nesta apostila você entende o que é cada termo, por que o ganho não aparece no mundo real e por que a recomendação é continuar a transição pós-quântica com configurações híbridas e sistemas ágeis. Ao final, você saberá separar o que é resultado teórico do que muda para quem opera sistemas hoje.

## O fato

Em 30 de novembro de 2026, a Anthropic publicou um conjunto de quatro papéis teóricos sobre criptografia em reticulado (lattice cryptography). A empresa descreve o método como uma forma de proteger dados com cifragem muito complexa, baseada em problemas matemáticos que, segundo a própria Anthropic, se acredita que nem computadores quânticos resolvam.

O resultado principal de um dos papéis é um algoritmo que, em teoria, resolve alguns dos problemas matemáticos por trás de dois padrões de criptografia pós-quântica, ML-KEM e ML-DSA, em computadores quânticos e de forma assintoticamente mais rápida que os métodos já conhecidos. Esse ganho vale apenas para tamanhos de chave muito maiores que os usados na realidade.

Os resultados foram encontrados com modelos Claude ainda não liberados. Antes de publicar, a Anthropic compartilhou rascunhos com um grupo de criptógrafos externos e com o governo dos Estados Unidos. A declaração desse grupo está no endereço cirg.org/statements/1/. Agora, a empresa publica os artigos completos e as provas de maior impacto, para que outras pessoas testem o trabalho, encontrem seus limites e usem os resultados para orientar padrões mais fortes.

Fonte: <https://x.com/AnthropicAI>

## Por que isso importa

A criptografia que protege a maior parte das comunicações atuais depende de problemas matemáticos que computadores comuns levam muito tempo para resolver. Computadores quânticos, se forem construídos em escala suficiente, podem resolver alguns desses problemas muito mais rápido. Por isso existe a criptografia pós-quântica: métodos desenhados para resistir também a esse tipo de máquina.

ML-KEM e ML-DSA são dois desses padrões pós-quânticos. Um serve para combinar chaves de forma segura e o outro para assinar digitalmente. Como ambos são usados como referência, qualquer fraqueza encontrada neles afeta muita gente. Por isso, um resultado teórico sobre eles chama atenção, mesmo quando não há ataque prático.

A criptografia em reticulado é uma família de métodos baseada em estruturas matemáticas chamadas reticulados, que são conjuntos regulares de pontos no espaço. ML-KEM e ML-DSA se apoiam em reticulados estruturados, que têm uma organização algébrica extra. Os outros três papéis tratam de reticulados não estruturados. Essa distinção é o que torna o resultado importante: ele mexe justamente na base dos dois padrões.

## O algoritmo quântico e o que significa 'mais rápido'

O algoritmo proposto no papel principal resolve parte dos problemas matemáticos de ML-KEM e ML-DSA mais rápido que os métodos conhecidos. A comparação é feita de forma assintótica, ou seja, observando como o tempo cresce conforme o tamanho do problema aumenta. Um método pode ser mais rápido no crescimento e ainda assim ser mais lento para valores pequenos ou médios.

É exatamente isso que acontece aqui. A vantagem aparece apenas quando o tamanho da chave é muito grande, bem maior que os valores reais. Para chaves do tamanho usado na prática, o método continua dramaticamente mais lento que os métodos que já existem.

Chave, neste contexto, é a cadeia de dados usada para proteger ou verificar informações. Quanto maior a chave, em geral, mais difícil é quebrá-la. Por isso o tamanho da chave decide se a promessa teórica tem efeito real.

## O teste de ameaça prática

Depois de encontrar o resultado teórico, a equipe tentou verificar se o método podia virar uma ameaça prática. O alvo eram esquemas de segurança amplamente implantados no mundo. A tentativa não teve sucesso: o método não conseguiu representar um risco prático para esses esquemas.

Esse teste mostra a diferença entre um resultado matemático interessante e um ataque real. O método funciona como prova de conceito teórica, com efeito limitado a chaves que ninguém usa hoje. Por isso, a própria Anthropic afirma que os resultados não têm consequências práticas imediatas para os sistemas de segurança atuais.

Fonte: <https://x.com/AnthropicAI>

## Confiança em reticulados estruturados e não estruturados

Os resultados reduzem a confiança de longo prazo nos reticulados estruturados, a base de ML-KEM e ML-DSA. A Anthropic trata isso como um sinal limitado, que aponta para possíveis fraquezas futuras, e não como uma falha já comprovada. Um sinal assim serve para orientar pesquisa e padrões, não para derrubar um padrão em uso.

Já os outros três papéis aumentam a confiança nos reticulados não estruturados. Assim, o quadro fica equilibrado: uma família perde confiança a longo prazo e a outra ganha.

A Anthropic também afirma que ML-KEM e ML-DSA continuam entre os algoritmos de chave pública mais fortes disponíveis. A queda de confiança é um aviso de longo prazo, e não uma emergência.

## Os números

![Número de papéis teóricos publicados juntos no anúncio: quatro.](figuras/06-os-numeros.png)

_Número de papéis teóricos publicados juntos no anúncio: quatro._

- 4: quantidade de papéis teóricos publicados juntos. Quatro foram liberados, e as provas completas dos mais impactantes já estão publicadas para teste externo.
- Tamanho de chave muito maior que o usado na prática: é a condição para o algoritmo quântico ser mais rápido. Não há um valor fixo no anúncio, então a comparação relevante é sempre com o tamanho real que você usa.
- 30 de novembro de 2026: data da publicação do anúncio. Ela marca quando os resultados ficaram públicos, não quando algum sistema foi afetado.
- Dois padrões: ML-KEM e ML-DSA. São os alvos do resultado teórico, e o anúncio diz que ambos seguem entre os mais fortes disponíveis.
- O que não dá para concluir: que algum sistema em uso está em risco. O próprio teste de ameaça prática não conseguiu mostrar isso.

## O que muda para você

Para quem usa ML-KEM ou ML-DSA hoje, nada muda de imediato. O resultado é teórico, depende de chaves muito maiores que as reais e não virou ataque prático contra esquemas implantados. Você não precisa trocar de padrão por causa desses papéis.

Exemplo: imagine uma equipe que mantém um sistema protegido com um método pós-quântico. Ao ler sobre esse resultado, ela não troca o padrão. Em vez disso, mantém o sistema com configuração híbrida, que combina um método clássico com um pós-quântico, e revisa se a arquitetura permite trocar de método com rapidez caso surja uma falha.

O que muda, na prática, é a atenção à capacidade de troca. Se a equipe já tem um sistema ágil, uma eventual falha em um método não trava o restante. Se não tem, este é um bom momento para planejar isso.

## O que fazer hoje

1. Continue a transição para a criptografia pós-quântica. Resultado esperado: o seu sistema segue no caminho dos padrões pós-quânticos, sem voltar a depender só de métodos clássicos.
2. Use configurações híbridas, que combinam um método clássico com um pós-quântico. Resultado esperado: se um dos dois métodos apresentar falha, o outro continua protegendo a informação.
3. Mantenha sistemas ágeis, capazes de trocar de método rapidamente. Resultado esperado: se uma falha aparecer em qualquer método, você troca sem travar tudo.
4. Não troque ML-KEM nem ML-DSA agora. Resultado esperado: você evita uma mudança sem base prática, enquanto os papéis são testados por outros pesquisadores.

Fonte: <https://x.com/AnthropicAI>

## O que conferir

- O resultado principal é teórico. Ele não é uma implementação de ataque que roda em computadores quânticos atuais.
- A vantagem de velocidade vale só para chaves muito maiores que as reais. Antes de tirar qualquer conclusão, confira o tamanho de chave do seu caso.
- O sinal sobre reticulados estruturados é limitado. A Anthropic fala em possíveis fraquezas futuras, não em fraqueza já comprovada.
- O teste de ameaça prática não conseguiu atingir esquemas amplamente implantados. Isso não garante que nenhum método será quebrado no futuro, e por isso a recomendação é manter a capacidade de troca.
- Os resultados ainda passam por verificação externa. Os papéis completos estão publicados para que outros testem o trabalho. Leia as provas e a declaração do grupo externo antes de concluir algo além do que está escrito.
- A confiança de longo prazo, e não a emergência, é o ponto central do anúncio. Não trate o caso como alerta imediato.

Fonte: <https://cirg.org/statements/1/>

## Glossário

- Criptografia pós-quântica: métodos de proteção de dados desenhados para resistir a ataques de computadores quânticos.
- ML-KEM: padrão pós-quântico usado para combinar chaves de forma segura.
- ML-DSA: padrão pós-quântico usado para assinar digitalmente e verificar assinaturas.
- Reticulado (lattice): estrutura matemática formada por um conjunto regular de pontos, usada como base de vários métodos de criptografia.
- Reticulado estruturado: reticulado com uma organização algébrica adicional, sobre a qual se apoiam ML-KEM e ML-DSA.
- Reticulado não estruturado: reticulado sem essa organização extra, tratado nos outros três papéis.
- Chave pública: parte de um sistema criptográfico que pode ser compartilhada para cifrar ou verificar informações.
- Tamanho de chave: comprimento da cadeia de dados usada para proteger ou verificar informações.
- Assintótico: forma de comparar métodos observando como o tempo cresce quando o tamanho do problema aumenta.
- Computador quântico: máquina que usa princípios da física quântica e pode resolver certos problemas matemáticos mais rápido que computadores comuns.
- Configuração híbrida: combinação de um método clássico com um método pós-quântico, para manter a proteção caso um deles falhe.
- Sistema ágil: sistema capaz de trocar de método criptográfico rapidamente quando surgir uma falha.

## Para onde ir depois

![Quatro passos para acompanhar o tema e revisar o próprio sistema.](figuras/11-para-onde-ir-depois.png)

_Quatro passos para acompanhar o tema e revisar o próprio sistema._

- Leia a declaração do grupo de criptógrafos externos e do governo dos Estados Unidos em cirg.org/statements/1/.
- Acompanhe os quatro papéis publicados, pelo link https://t.co/m8GOB0kRx8, e leia primeiro as provas de maior impacto.
- Liste quais métodos criptográficos o seu sistema usa hoje e se ele consegue trocar de método sem parar.
- Verifique se as configurações híbridas já estão previstas na sua arquitetura.
