# Anthropic e OpenAI vulneráveis a hackers chineses em 4/12

_2026-12-05 · noticia_

Esta apostila explica o alerta publicado pelo Financial Times de que os modelos da Anthropic e da OpenAI seguem vulneráveis a hackers da China e de outros países. Mostra por que o risco muda quando a API desses modelos entra num produto e de quem é a responsabilidade pela integração. Ensina a mapear o que o modelo recebe, o que ele pode acionar e quais permissões ele tem. Ao final, você saberá fazer esse mapeamento no seu sistema, testar o fluxo como um atacante faria e decidir por onde começar a revisão.

## O fato

Na sexta-feira, 4 de dezembro de 2026, o Financial Times publicou uma reportagem dizendo que os sofisticados modelos de inteligência artificial da Anthropic e da OpenAI continuam altamente vulneráveis a hackers chineses e de outros países.

A reportagem cita análises de segurança que identificaram a potencial exposição desses sistemas a usos indevidos. O alerta trata de exposição potencial, ou seja, de uma vulnerabilidade apontada pelas análises, e não de um ataque específico a um produto.

## Por que isso importa

Quem usa um modelo de IA pelo chat tem uma relação simples com ele: escreve uma pergunta e recebe uma resposta. O problema fica mais distante desse uso. Quando o modelo é ligado a um produto por meio de uma API, a situação muda.

A API é a ponte que permite a um programa enviar dados ao modelo e receber respostas de volta. Com ela, o modelo deixa de ser só uma caixa de conversa e passa a fazer parte do funcionamento de um sistema, com acesso a mensagens, arquivos, bancos de dados ou outros serviços.

Na leitura do canal, quem integra a API de um desses modelos assume um risco que passa a ser seu. A responsabilidade pela integração fica com quem a construiu, porque é essa pessoa ou equipe que decide o que o modelo recebe e o que ele pode fazer.

## Como o modelo se liga ao seu sistema

![O modelo se liga ao sistema por três partes: entradas, ações e permissões.](figuras/03-como-o-modelo-se-liga-ao-seu-sistema.png)

_O modelo se liga ao sistema por três partes: entradas, ações e permissões._

Toda integração tem três partes que vale separar. A primeira são as entradas: tudo o que chega ao modelo de fora, como mensagens de usuários, documentos enviados, páginas consultadas ou dados de formulários. A segunda são as ações: o que o modelo consegue acionar ou alterar, como consultar um cadastro, enviar uma mensagem ou gravar um registro. A terceira são as permissões: os acessos que o sistema concede ao modelo para essas ações.

Essas três partes definem o tamanho do problema. Um modelo que só recebe texto e devolve texto tem pouco alcance. Um modelo que recebe textos de terceiros e pode consultar dados internos tem um alcance bem maior, e qualquer falha no caminho entre a entrada e a ação pesa mais.

## Superfície de ataque: quanto mais alcance, mais risco

Chama-se superfície de ataque o conjunto de pontos pelos quais alguém pode tentar explorar um sistema. Cada entrada que aceita dados de fora e cada permissão concedida ao modelo aumentam essa superfície. Não é preciso que o modelo seja o único problema para que o sistema fique exposto: basta que ele tenha acesso a algo que não deveria ter.

Imagine que um assistente lê mensagens de clientes e também acessa dados internos da empresa. Uma mensagem preparada para enganar o modelo pode tentar levá-lo a revelar dados ou a executar uma ação que não estava prevista. Quanto mais o assistente alcança, maior o estrago possível. Por isso a avaliação precisa olhar o produto inteiro, com os dados e permissões que ele usa de fato.

## O que muda para você

Se o seu produto usa a API da Anthropic ou da OpenAI, a avaliação de segurança deixa de ser assunto só dos fornecedores. Ela passa a fazer parte do seu desenho, do seu código e das decisões sobre quais dados o modelo pode ver.

Ajustar o desenho antes do lançamento custa menos do que corrigir depois, quando usuários e dados já estão envolvidos. Quem já tem o produto no ar não precisa parar tudo: pode começar pelos pontos com mais acesso a dados e revisar aos poucos.

## O que fazer hoje

![Três passos para mapear entradas e ações e testar o fluxo como um atacante.](figuras/06-o-que-fazer-hoje.png)

_Três passos para mapear entradas e ações e testar o fluxo como um atacante._

1. Liste tudo que o modelo recebe de fora, como mensagens, arquivos, páginas e dados de formulários. Resultado esperado: uma lista completa das entradas do fluxo, sem itens de memória.
2. Veja o que o modelo consegue acionar ou alterar, como consultas, envios de mensagem e gravações em registros. Resultado esperado: uma lista das ações e dos dados ao alcance do modelo.
3. Teste o fluxo como um atacante faria, antes de liberar para usuários. Tente levar o modelo a agir fora do previsto com entradas preparadas. Resultado esperado: você descobre quais entradas conseguem fazer o modelo ir além do que deveria.
4. Comece a revisão pelos pontos com mais acesso a dados, mesmo que o produto já esteja no ar. Resultado esperado: os acessos mais sensíveis ficam mapeados e priorizados.
5. Olhe cada ponto em que o modelo conversa com o resto do sistema. Resultado esperado: você sabe onde cada troca de informação acontece e quem a controla.

## O que conferir

- Separe o fato da hipótese. A reportagem relata análises de segurança que apontam exposição potencial dos modelos. Ela não descreve uma invasão confirmada em um produto específico.
- Confira cada integração separadamente. Os acessos mudam de um produto para outro, e o que vale para um assistente interno pode não valer para um atendimento público.
- Não conte só com o modelo para se proteger. Parte do limite está na ponte que você construiu entre o modelo e o sistema, nas permissões concedidas e na forma como as entradas são tratadas.
- Onde houver acesso a dados sensíveis ou ações que alteram registros, a avaliação deve passar por revisão humana de quem conhece o sistema e de quem entende de segurança.

## Glossário

- API: interface que permite a um programa enviar dados a um serviço, como um modelo de IA, e receber respostas.
- Integração: ligação entre o modelo de IA e os demais componentes de um produto.
- Permissão: o que um componente do sistema pode ler, alterar ou acionar.
- Superfície de ataque: conjunto de pontos pelos quais alguém pode tentar explorar um sistema.
- Entrada: qualquer dado que chega ao modelo vindo de fora do sistema.

## Para onde ir depois

- Refaça o mapa de entradas, ações e permissões sempre que um novo recurso der acesso ao modelo.
- Reduza as permissões ao mínimo que o fluxo precisa para funcionar.
- Repita o teste de atacante antes de cada mudança grande no produto.
- Acompanhe as próximas notícias do canal sobre segurança de IA para ver se há novos alertas sobre os modelos que você usa.
