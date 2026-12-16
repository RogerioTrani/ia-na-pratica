# Mais de 100 criptógrafos contra o bloqueio da IA

_2026-12-16 · noticia_

Mais de 100 pesquisadores de criptografia pediram à OpenAI e à Anthropic acesso aos modelos mais avançados, com salvaguardas estreitas contra mau uso. O pedido veio depois de alertas de agências governamentais e de um comunicado conjunto das duas empresas, que afirmam ter encontrado fraquezas em parte da criptografia que protege a internet. Nesta leitura você entende o que é criptoanálise, por que a regra nova da Anthropic preocupa a comunidade e qual é o argumento de cada lado. Também vê o que essa disputa muda na prática para quem defende sistemas e o que ainda não está claro.

## O fato

Na sexta-feira, 11 de dezembro de 2026, uma carta aberta assinada por mais de 100 pesquisadores de criptografia de vários países pediu à OpenAI e à Anthropic que revejam as novas restrições ao uso de seus modelos de IA. A carta pede que as duas empresas deem à comunidade de criptografia acesso aos modelos mais avançados, sob salvaguardas estreitas contra mau uso.

Entre os signatários estão Martin Hellman, ganhador do Prêmio Turing; Vincent Rijmen e Joan Daemen, criadores do Rijndael; e Vadim Lyubashevsky, especialista em criptografia pós-quântica. A carta pede que a exceção valha, ao menos, para essa comunidade, e não a liberação total dos modelos.

## Por que isso importa

A criptografia que protege a internet depende de problemas matemáticos que são difíceis de resolver. Ela é considerada segura enquanto ninguém encontra um jeito de quebrar esses problemas ou de explorar uma falha na sua implementação. Descobrir essas falhas antes de quem quer atacar é o trabalho da criptoanálise, que é o estudo sistemático de como quebrar sistemas criptográficos.

O contexto ajuda a entender a disputa. Antes da carta, a NSA pediu uma migração mais rápida para a criptografia pós-quântica, que é pensada para resistir a computadores quânticos. O governo britânico pediu que as organizações sigam o cronograma de migração que já existe. Esses alertas vieram alguns dias antes do comunicado das empresas de IA, e as duas afirmam que seus achados estão por trás deles.

Quando modelos de IA ganham capacidade de analisar código e matemática, eles também podem ajudar nesse trabalho de análise. É por isso que a questão deixou de ser só técnica: quem decide quem pode usar esses modelos para procurar falhas passa a influenciar quem consegue proteger os sistemas.

## A carta dos pesquisadores

A carta reconhece que o público tem um interesse legítimo em impedir que atacantes usem modelos de fronteira para comprometer a criptografia. Mas, segundo os signatários, também é preciso garantir que os defensores encontrem os pontos fracos da criptografia e da matemática que a sustenta antes que atacantes os encontrem por outro caminho.

O texto diz que procurar vulnerabilidades é essencial tanto para desenhar criptografia segura quanto para proteger os sistemas que dependem dela. Na visão dos signatários, as restrições atuais atrapalham exatamente esse trabalho. O pedido é que as empresas deem acesso aos modelos mais avançados à comunidade de criptografia, com salvaguardas estreitas contra mau uso, e não com uma proibição ampla.

## Os achados da OpenAI e da Anthropic

![OpenAI e Anthropic restringem o acesso aos achados e reforçam as salvaguardas.](figuras/04-os-achados-da-openai-e-da-anthropic.png)

_OpenAI e Anthropic restringem o acesso aos achados e reforçam as salvaguardas._

Em comunicado conjunto, OpenAI e Anthropic afirmam que, cada uma por conta própria, encontraram fraquezas em parte da criptografia que protege a internet. Os achados foram comunicados ao governo dos Estados Unidos. Segundo as duas empresas, eles estão por trás dos alertas que as agências publicaram dias antes.

As empresas dizem que restringiram o acesso a esses achados, reforçaram a segurança em torno de seus modelos mais capazes e não vão publicar seus métodos nem a linha do tempo exata das descobertas. Elas também afirmam que estão aumentando as salvaguardas dos seus modelos comerciais e internos para impedir que eles ajudem a desenvolver novos ataques contra criptografia amplamente usada.

## A nova regra de uso do Claude

A Anthropic atualizou a política de uso do Claude. Pela nova regra, fica proibido usar o modelo para desenvolver formas novas ou melhores de quebrar criptografia amplamente usada. Também fica proibido usá-lo para resolver os problemas matemáticos dos quais essa segurança depende.

Essa é a parte que preocupa os pesquisadores. A regra, como descrita, cobre justamente o tipo de trabalho que a carta diz ser necessário para defender sistemas: procurar falhas em criptografia. Por isso a discussão gira menos em torno de um ataque específico e mais em torno de onde fica a linha entre pesquisa defensiva e desenvolvimento de ataques.

## O argumento: quem defende fica preso

Os signatários argumentam que a restrição desacelera quem defende, enquanto quem ataca pode continuar usando outros modelos para procurar as mesmas fraquezas. Na lógica deles, uma regra que vale só para alguns fornecedores cria um desequilíbrio: o defensor perde ferramentas, e o atacante não precisa seguir a mesma regra.

Vale separar o que é argumento do que é medição. A carta afirma que outros modelos continuam disponíveis para quem ataca, mas o argumento não mostra quantos ataques dependem desses outros modelos. A força da tese está na lógica do desequilíbrio; a sua escala real ainda não foi medida.

## O outro lado: evitar ataques novos

As empresas não negam o valor da pesquisa. Elas dizem que tentar quebrar sistemas criptográficos é boa prática e lembram que a comunidade de criptografia já trabalha assim há muito tempo. Para sustentar o ponto, citam Shafi Goldwasser, também ganhadora do Prêmio Turing.

O argumento dela é que frear a pesquisa legítima não impede adversários de fazer as mesmas descobertas. A divergência, portanto, não está em se a pesquisa deve existir, mas em quem deve ter acesso às ferramentas para fazê-la e com que limites. Até a publicação, a OpenAI e a Anthropic não haviam respondido às perguntas sobre o caso.

## Os números

![Mais de 100 pesquisadores de criptografia de vários países assinaram a carta.](figuras/08-os-numeros.png)

_Mais de 100 pesquisadores de criptografia de vários países assinaram a carta._

O caso tem poucos números. Eles são úteis para entender a escala da disputa, mas nenhum deles mede o efeito das restrições sobre a segurança.

- Mais de 100: quantidade de pesquisadores de criptografia de vários países que assinaram a carta. Mostra que o pedido não é de um grupo isolado, mas não diz quantos deles usam esses modelos hoje.
- Duas: empresas que fizeram o comunicado conjunto, OpenAI e Anthropic. Os achados são apresentados como de cada uma delas, separadamente.
- Dois alertas oficiais: o da NSA, que pede migração mais rápida para a criptografia pós-quântica, e o do governo britânico, que pede que as organizações sigam o cronograma atual. Os dois mostram que as autoridades tratam o tema, mas com orientações diferentes sobre o ritmo.

## O que muda para você

Se você não trabalha com segurança, a mudança imediata é pequena: o acesso a certos modelos, para certos usos, passa a ter regras mais específicas. O ponto de atenção é entender que a permissão de uso pode mudar sem aviso prévio, já que ela depende de políticas de cada empresa.

Se você defende sistemas, a consequência prática é mais direta. Exemplo: uma equipe usa um único modelo de IA para revisar a implementação da própria criptografia. Se o fornecedor restringe o uso para esse tipo de análise, a equipe perde a ferramenta de um dia para o outro. Por isso, o caminho prudente é não depender de um único fornecedor de modelo para essa revisão, porque o acesso pode mudar de um dia para o outro.

## O que conferir

- O que é fato: a carta foi assinada por mais de 100 pesquisadores; a Anthropic atualizou a política de uso do Claude com a proibição descrita; OpenAI e Anthropic afirmam ter encontrado fraquezas e as comunicaram ao governo dos EUA.
- O que é argumento: a tese de que a restrição deixa o defensor em desvantagem, porque o atacante pode usar outros modelos. Ela tem lógica, mas não vem com uma medição de quantos ataques dependem desses modelos.
- O que as empresas não publicaram: os métodos e a linha do tempo exata das descobertas. Sem isso, não é possível avaliar a gravidade real das fraquezas nem o alcance das correções.
- O que ainda não tem resposta: as duas empresas não responderam às perguntas sobre o caso, e a carta pede mudança de rumo sem que se saiba se haverá uma exceção para a comunidade de criptografia.
- Revisão humana: qualquer decisão sobre usar um modelo de IA para revisar criptografia deve passar por uma equipe especializada, que avalie o escopo permitido pela política do fornecedor e o risco de depender de um único modelo.

## Glossário

- Criptografia: técnica que protege informações para que só quem tem a chave consiga lê-las.
- Criptoanálise: estudo de como quebrar sistemas criptográficos, encontrando fraquezas antes de atacantes.
- Criptografia pós-quântica: métodos de criptografia pensados para resistir a computadores quânticos.
- Computador quântico: tipo de computador que pode resolver certos problemas matemáticos muito mais rápido do que os computadores atuais, o que ameaça parte da criptografia usada hoje.
- Prêmio Turing: principal premiação da computação, concedida a pesquisadores de destaque na área.
- Rijndael: algoritmo de criptografia criado por Vincent Rijmen e Joan Daemen, base do padrão AES.
- Política de uso: conjunto de regras que a empresa define sobre o que o cliente pode ou não fazer com seu modelo de IA.
- Salvaguardas: mecanismos de proteção, como restrições de acesso e de uso, que buscam impedir mau uso de um sistema.

## Para onde ir depois

- Acompanhe se a OpenAI e a Anthropic respondem à carta e se haverá acesso diferenciado para a comunidade de criptografia.
- Observe se a regra de uso da Anthropic, como descrita, mudará ou terá exceções para pesquisa defensiva.
- Se você defende sistemas, avalie desde já como sua equipe faria a revisão de criptografia caso um dos fornecedores de modelo restrinja o acesso.

## Além do vídeo

- Os signatários escreveram que a procura por vulnerabilidades é essencial tanto para desenhar criptografia segura quanto para proteger os sistemas que dependem dela.
- A OpenAI e a Anthropic afirmam que também estão aumentando as salvaguardas dos seus modelos comerciais e internos para impedir ajuda no desenvolvimento de novos ataques contra criptografia amplamente usada.
- Segundo a carta, há necessidade de garantir que os defensores encontrem pontos fracos na criptografia antes que os atacantes os encontrem por outro caminho.
