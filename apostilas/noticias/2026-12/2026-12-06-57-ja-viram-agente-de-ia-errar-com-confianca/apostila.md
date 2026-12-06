# 57% já viram agente de IA errar com confiança

_2026-12-06 · noticia_

Esta apostila explica como a Draper Associates, um fundo de investimento, ligou seus registros internos ao Claude por meio de um servidor MCP e quais regras adotou para que o time confie nas respostas. Você vai entender por que uma resposta errada dita com segurança é um dos riscos mais caros de um agente de IA e como funciona a regra de citação obrigatória. Também vai ver por que a leitura antes da escrita e a confirmação prévia ajudam a construir confiança. Ao final, sabe o que conferir no seu próprio projeto e onde a proteção ainda tem falhas.

## O fato

![O Claude ligado por servidor MCP ao CRM, ao drive, às transcrições e à base de mercado.](figuras/01-o-fato.png)

_O Claude ligado por servidor MCP ao CRM, ao drive, às transcrições e à base de mercado._

A Draper Associates, fundo de investimento que administra US$ 2,3 bilhões em mais de 400 empresas, conectou seu CRM, o drive compartilhado, as transcrições de reuniões e uma base de dados de mercado licenciada ao Claude. A ligação foi feita por um servidor MCP, e o time de investimento inteiro usa o sistema todos os dias. Quem relata a experiência é Patrick Blumenthal, investidor da casa, em um texto na primeira pessoa publicado pela VentureBeat.

O ponto central não é a conexão em si. A Draper decidiu que toda resposta precisa mostrar de onde veio: o servidor recusa ou marca como incerta qualquer afirmação que não possa ser ligada a um registro buscado naquela chamada. Os sócios usam a ferramenta antes de reuniões com fundadores e também pelo celular, no caminho.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## Por que isso importa

O risco mais comum da IA no trabalho não é a alucinação espetacular que vira manchete. É uma pessoa ocupada receber uma resposta errada, dita com segurança, agir sobre ela e só descobrir o erro depois. Nesse caso não há relatório de bug nem análise de falha: a pessoa simplesmente deixa de abrir a ferramenta. Uma pesquisa da VentureBeat com 101 empresas encontrou que 57% já viram um agente de IA errar com confiança. O autor da reportagem acredita que o número real é maior, porque esses casos quase nunca são registrados.

Por trás disso existe uma mudança de pergunta. A precisão média de um sistema é algo que o usuário nunca vê. Ele vê uma resposta, agora, antes de uma reunião. Por isso a pergunta de projeto deixa de ser quão preciso é o modelo e passa a ser se uma resposta errada pode ser reconhecida como errada antes de alguém agir. Isso é uma propriedade da resposta, não só do modelo.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## Regra 1: resposta sem registro é descartada

![O servidor confere cada referência antes da resposta; afirmação sem registro é descartada.](figuras/03-regra-1-resposta-sem-registro-e-descarta.png)

_O servidor confere cada referência antes da resposta; afirmação sem registro é descartada._

A Draper chama essa regra de contrato de citação e a aplicou em código antes de acrescentar um segundo caso de uso. Cada registro que vem dos sistemas da casa chega com sua origem: o sistema de onde saiu, um identificador do registro, um link e a hora em que foi buscado. As ferramentas só podem responder com base em registros que chegaram desse jeito.

Antes de devolver a resposta, o servidor confere se cada referência aponta para um registro que ele de fato buscou naquela chamada. Afirmação que não se liga a nenhum registro é descartada ou marcada como incerta. Na base de código da empresa, resposta sem fonte é tratada como bug.

Por que isso funciona: a garantia fica no ponto em que pode ser cumprida. Se a citação fica por conta do modelo, ele costuma citar, mas as falhas caem justamente nos lugares que mais machucam. A verificação funciona melhor quando fica fora do que está sendo verificado.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## O que a checagem não cobre

A checagem do servidor cobre o que o servidor devolve. As frases que o modelo escreve por cima dos registros seguem a regra porque recebem essa instrução, não porque existe uma trava que as force. A Draper não encontrou como impor isso nessa camada e avisou o time sobre a limitação.

O time aceitou porque o registro original fica a um clique de distância, e as pessoas costumam clicar. Essa franqueza tem valor. Um sistema que promete perfeição ensina o usuário a parar de conferir, e é justamente aí que a resposta confiante e errada causa dano de verdade.

O risco residual continua. O modelo pode reescrever corretamente um registro citado e chegar a uma conclusão errada, e um sócio com pressa pode não clicar na fonte. A ancoragem reduz o problema, mas não o elimina.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## Regra 2: só leitura até a confiança existir

![Da leitura sem alterações à escrita com prévia, confirmação e token separado.](figuras/05-regra-2-so-leitura-ate-a-confianca-exist.png)

_Da leitura sem alterações à escrita com prévia, confirmação e token separado._

A segunda regra trata de autoridade, não de precisão. Durante meses o sistema podia ler tudo e não alterar nada. Blumenthal argumenta que muitas falhas chamadas de alucinação são, na verdade, um agente fazendo algo que ninguém autorizou. Numa empresa pequena, isso costuma ser uma escrita silenciosa no CRM.

Quando o time pediu escrita, ela veio com três restrições. Primeiro, uma prévia exata do que vai mudar, e nada é gravado sem confirmação explícita. Segundo, um token de escrita separado, que não consegue listar registros: uma chave vazada pode incluir ou editar, mas não ler os dados. Terceiro, uma tabela de log para cada escrita.

Nada disso é sofisticado, e esse é o ponto do autor. Limites simples, aplicados por software, são o que permite entregar ao agente mais tarefas com o passar do tempo.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## O ganho relatado

Um sócio precisa de um panorama de concorrentes para um memorando de investimento. Antes, esse trabalho levava meio dia. Com o sistema, Blumenthal relata que o mesmo panorama passou a sair em minutos, e o time continuou usando a ferramenta depois da primeira semana.

Esse é um relato de caso, não um estudo. O próprio autor da reportagem diz que seriam necessários números de uso por um período mais longo. A lição de desenho, porém, não depende desse número: a adoção veio da confiança construída com regras, e não de um modelo melhor.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## Os números

- 57%: parcela das 101 empresas pesquisadas pela VentureBeat que já viram um agente de IA errar com confiança. Mede a ocorrência entre as empresas ouvidas, não a frequência de erros em cada uso, e a reportagem diz que casos não relatados fazem o número real ser maior.
- 101 empresas: tamanho da amostra da pesquisa da VentureBeat. É uma amostra pequena, então serve como sinal do problema, não como medida exata dele.
- US$ 2,3 bilhões: volume administrado pela Draper. Dá a escala de uma casa real que usa a ferramenta, mas não diz nada sobre a qualidade das respostas.
- Mais de 400 empresas: número de empresas citado no perfil da Draper. Indica o tamanho do portfólio, não o uso da ferramenta.
- Meio dia para minutos: tempo relatado para montar um panorama de concorrência. É um relato de uma tarefa, sem medição feita pela reportagem.
- Meses só de leitura: período em que o sistema funcionou sem permissão de escrita antes de receber essa função.
- Primeira semana: ponto a partir do qual, segundo o relato, o time continuou usando a ferramenta. Não há dados de uso além desse período.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## O que muda para você

Se você usa IA para consultar informações internas, a pergunta prática é: cada afirmação da resposta tem um caminho até a origem? Imagine um gestor que pergunta o status de um cliente antes de uma reunião. Uma resposta que traz o registro do CRM, o identificador e a hora da busca pode ser conferida em um clique. Uma resposta sem isso parece igual, mas você não sabe se ela foi buscada nos dados ou se foi inventada.

Para quem monta esse tipo de assistente, a conclusão é que a adoção depende de confiança, e confiança se constrói com regra. A ênfase da reportagem está em verificar a citação no servidor e começar em leitura, não em trocar de modelo.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## O que fazer hoje

1. Faça o servidor checar cada afirmação antes de devolver a resposta: confira se cada referência aponta para um registro buscado naquela chamada. Resultado esperado: afirmação sem registro é descartada ou marcada como incerta, e nenhuma resposta sai sem fonte.
2. Exija que cada registro chegue com origem, identificador, link e hora da busca. Resultado esperado: qualquer resposta pode ser conferida no sistema de origem com um clique.
3. Comece a ferramenta em modo leitura. Resultado esperado: o sistema consulta os dados sem alterar nenhum registro durante o período inicial de uso.
4. Quando liberar a escrita, mostre uma prévia exata do que vai mudar e grave só com confirmação explícita. Resultado esperado: nenhuma alteração acontece sem que a pessoa tenha visto e aprovado.
5. Crie um token de escrita separado, que não consiga listar registros. Resultado esperado: uma chave vazada pode alterar dados, mas não permite ler a base.
6. Registre cada escrita em uma tabela de log. Resultado esperado: toda alteração feita pelo agente fica rastreável.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## O que conferir

- A checagem no servidor cobre só o que o servidor devolve. As frases escritas pelo modelo seguem a regra por instrução, não por imposição. Conte com essa lacuna no seu projeto.
- Citação não é prova definitiva. Um registro correto pode virar uma conclusão errada, e o clique na fonte é o que fecha essa brecha.
- Confirme que a escrita pede prévia e confirmação explícita, e que o token de escrita não consegue ler dados.
- Os números da reportagem vêm de uma pesquisa com 101 empresas e de um relato de caso. Não são medição geral de erros de IA nem de desempenho.
- Fato e hipótese: que casos não relatados tornem o número real maior é uma leitura do autor, não um dado medido.
- Revisão humana: ações que alteram sistemas de registro, como o CRM, precisam de confirmação de uma pessoa antes de serem gravadas.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## Glossário

- CRM: sistema de gestão de relacionamento com clientes e contatos, onde ficam registros de empresas e negociações.
- MCP (Model Context Protocol): protocolo que conecta um modelo de IA a fontes de dados e ferramentas externas. Na Draper, o servidor MCP liga o Claude aos sistemas da casa.
- Token: chave de acesso que autoriza uma aplicação a fazer determinadas ações. Pode ter permissões limitadas, como só gravar.
- Citação ou registro com fonte: informação que identifica de onde veio um dado, com sistema de origem, identificador, link e hora da busca.
- Modo leitura: configuração em que o sistema consulta dados, mas não altera nenhum.
- Prévia: visualização do que uma ação vai mudar antes de ela ser executada.
- Log: registro automático das ações realizadas, usado para rastrear o que aconteceu.
- Alucinação: resposta de IA apresentada com segurança, mas sem base nos dados.
- Servidor: programa que confere e intermedeia a informação entre o modelo e os dados antes de a resposta chegar ao usuário.

## Para onde ir depois

- Observe se servidores MCP e assistentes corporativos passam a trazer checagem de citação no servidor como padrão, em vez de deixar a ancoragem por conta do modelo.
- Acompanhe os métodos para garantir que as frases escritas pelo modelo continuem fiéis aos registros citados. É a lacuna que a Draper diz não ter resolvido.
- Espere números de uso por mais tempo, como pede a própria reportagem, para medir o efeito real da regra sobre a adoção.
- Pratique: monte uma consulta simples com um único sistema de registros, faça toda afirmação sair com origem e teste se a resposta sem fonte é recusada pelo servidor.

Fonte: <https://venturebeat.com/orchestration/one-confidently-wrong-answer-can-drive-employees-away-from-ai-heres-how-a-vc-firm-built-its-claude-integration-around-that-risk>

## Além do vídeo

- A reportagem diz que a base técnica (embeddings, reranking e vector stores) é, com as ferramentas de hoje, uma semana de trabalho, e que a diferenciação passa a estar nos controles de confiança e autoridade.
- A reportagem cita a ferramenta Claude-BugHunter, que põe checagens de escopo em código e um portão de validação antes dos achados, como exemplo do mesmo princípio de limites simples aplicados por software.
- Segundo a reportagem, quatro agentes de segurança de IA convergiram para a mesma regra: o agente que encontra uma falha nunca é quem a confirma.
- Para quem a mudança importa: equipes que implantam assistentes internos, trabalhadores do conhecimento que agem sobre as respostas, fornecedores de pilhas de recuperação de informação e equipes de segurança que lidam com chaves vazadas.
- A reportagem aponta como tendência a observar que leitura primeiro e prévia antes de escrita virem requisitos de compra para agentes que mexem em CRMs e outros sistemas de registro.
