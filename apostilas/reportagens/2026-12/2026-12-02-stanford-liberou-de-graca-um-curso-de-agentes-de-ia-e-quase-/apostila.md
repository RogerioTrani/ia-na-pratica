# Stanford, liberou de graça um curso de Agentes de IA e quase ninguém sabe

_2026-12-02 · reportagem_

Esta apostila explica o curso Engineering AI Agents (CS329Z), da Universidade Stanford, edição de outono de 2026, sobre como construir agentes de IA como sistemas completos e não como demos. Você vai entender a diferença entre um modelo isolado e um sistema composto, e o papel de cada peça: busca com RAG, ferramentas, memória, laço de agente e avaliação. Também vai ver por que a montagem manual vem antes dos frameworks como DSPy e LangGraph, e como decidir entre otimizar prompts ou pesos. Ao final, você saberá por onde começar um agente pequeno, com uma ferramenta e uma medida de acerto, e o que ler para aprofundar.

## O contexto

O curso parte de uma mudança de arquitetura. Em vez de um único modelo de linguagem respondendo tudo, as aplicações passam a ser sistemas compostos: vários componentes que interagem, como LLMs, recuperadores de documentos, ferramentas e otimizadores. Essa mudança altera a forma de construir aplicações de IA para pessoas.

A disciplina ensina a projetar sistemas agênticos em todo o espectro, desde pipelines simples com LLM, passando por sistemas compostos, até agentes autônomos. O aluno aprende a escolher o tipo de problema a atacar, decompor o problema, selecionar componentes, coletar e curar dados, construir avaliações e raciocinar sobre as escolhas de projeto que aparecem na prática.

O problema que o curso quer atacar é conhecido de quem já tentou: o agente funciona na demonstração e, no uso real, erra no meio do fluxo. Pede um dado errado, chama a função errada e ninguém sabe a causa. O curso trata confiabilidade, segurança e avaliação como desafios centrais, e não como detalhes para depois.

Fonte: <https://cs329z.stanford.edu/>

## As peças de um agente

![As cinco peças de um agente: núcleo LLM, raciocínio, memória, ferramentas e ambiente.](figuras/02-as-pecas-de-um-agente.png)

_As cinco peças de um agente: núcleo LLM, raciocínio, memória, ferramentas e ambiente._

O curso descreve a anatomia de um agente com cinco partes: o núcleo LLM, o raciocínio, a memória, as ferramentas e o ambiente em que ele age. Entender cada parte separadamente é o que permite localizar um erro quando ele acontece.

Um agente não é só o modelo. A busca e as ferramentas completam o conjunto. O modelo decide, mas quem consulta documentos, chama serviços externos ou lê o estado do ambiente são outras peças. Cada uma delas pode falhar, e cada falha pode ser medida.

O laço de agente é o ciclo que decide o próximo passo: o modelo observa o estado, escolhe uma ação, executa, lê o resultado e repete até a tarefa terminar. Por isso o curso dá tanta atenção ao laço. Um erro pequeno no começo se propaga pelos passos seguintes.

Fonte: <https://cs329z.stanford.edu/>

## RAG: buscar antes de responder

RAG, sigla de Retrieval-Augmented Generation, é a técnica em que o modelo recebe trechos de documentos antes de responder. A ideia é dar ao modelo o texto certo no momento certo, em vez de depender só do que ele aprendeu no treinamento. O curso mostra o pipeline completo, de ponta a ponta.

A primeira etapa é a indexação. O texto é dividido em pedaços (chunking), e cada pedaço ganha uma representação para busca. O curso cita técnicas como recuperação contextual, RAPTOR e o índice HNSW. A escolha do tamanho e da forma de divisão afeta diretamente o que chega ao modelo.

Depois vêm os recuperadores, que vão de BM25, uma busca por palavras, até DPR, que compara significado, e à busca híbrida, que combina os dois. Um reranqueador reordena os candidatos antes de entregá-los ao modelo. O ColBERT aparece como uma forma de comparação mais fina entre pergunta e trecho. Por fim, o RAG agêntico, com exemplos como Self-RAG e Search-R1, deixa o próprio modelo decidir quando e o que buscar.

A armadilha mais comum é achar que o RAG resolve tudo. Se o trecho certo não for recuperado, o modelo responde com base no que recebeu, e o erro parece uma resposta segura. O curso lista modos de falha típicos da técnica, e vale testar a busca separadamente da resposta.

Fonte: <https://cs329z.stanford.edu/>

## Ferramentas e chamadas de função

![Evolução das interfaces: de REST, passando por chamadas de função, até o MCP.](figuras/04-ferramentas-e-chamadas-de-funcao.png)

_Evolução das interfaces: de REST, passando por chamadas de função, até o MCP._

Um LLM sozinho não consulta uma agenda, não lê um banco de dados e não executa uma operação. Ferramentas são serviços externos que o modelo pode chamar. O curso explica por que os modelos precisam delas e como aprendem a usá-las, a partir de trabalhos como o Toolformer, e depois como escalar para milhares de APIs com Gorilla e ToolLLM.

As interfaces seguem uma linha de evolução: de REST, passando por chamadas de função (function calling), até o Model Context Protocol (MCP). Na prática, a interface define como o modelo descreve o que quer chamar e como recebe o resultado. Uma descrição vaga da ferramenta leva a chamadas erradas, mesmo com o serviço funcionando.

Para avaliar o uso de ferramentas, o curso cita os benchmarks BFCL, ToolBench e τ-bench. Eles medem se o modelo escolhe a ferramenta certa, preenche os argumentos certos e segue a tarefa até o fim. Um agente pode acertar a chamada e errar o resultado, por isso as duas partes devem ser testadas.

Fonte: <https://cs329z.stanford.edu/>

## Frameworks: primeiro à mão, depois DSPy e LangGraph

O curso tem uma ordem clara: os alunos constroem componentes centrais, como RAG, uso de ferramentas e laço de agente, do zero. Só depois estudam como frameworks como o DSPy abstraem esses mesmos padrões. Essa ordem existe porque quem começa pelo framework não sabe o que ele faz por baixo, e, quando algo falha, não sabe onde olhar.

O DSPy organiza chamadas ao modelo em assinaturas (signatures) e módulos, e tem otimizadores que ajustam o programa. O LangGraph descreve o agente como um grafo, com estado, nós e arestas. Os dois resolvem problemas diferentes: um organiza a lógica das chamadas, o outro organiza o fluxo de controle.

O curso também apresenta o ecossistema de harnesses de agentes de código aberto, como mini-SWE-agent, OpenHands e Pi. Entram ainda a orquestração durável com Temporal, ferramentas de observabilidade e boas práticas. A ideia central é que o framework vira atalho depois que a base está clara, e não uma caixa-preta.

Fonte: <https://cs329z.stanford.edu/>

## Memória do agente

Um agente precisa de memória porque, sem ela, cada passo começa do zero. O curso separa quatro tipos: memória de trabalho, que guarda o que está sendo feito agora; episódica, que guarda eventos passados; semântica, que guarda fatos; e procedural, que guarda como fazer as coisas.

Há quatro padrões de arquitetura. Bibliotecas de habilidades reúnem procedimentos reaproveitáveis. Hierarquias em camadas, como a do MemGPT, movem informação entre uma memória rápida e outra de armazenamento. A consolidação reflexiva revisa experiências e guarda o que aprendeu. A manutenção da memória cuida de limpar e atualizar o que já foi guardado.

Esses sistemas têm problemas em aberto: esquecimento, privacidade e excesso de personalização. Uma memória que guarda demais pode vazar dados de um usuário para outro contexto, e uma memória que personaliza demais pode reforçar uma visão errada da pessoa.

Fonte: <https://cs329z.stanford.edu/>

## Vários agentes juntos

Nem todo problema pede vários agentes. O curso começa pela pergunta de quando usar um agente único e quando dividir o trabalho. Quando a tarefa tem partes independentes e claras, a divisão pode ajudar. Quando não tem, cada agente extra adiciona comunicação e um novo ponto de falha.

Os padrões de orquestração incluem o orquestrador, que coordena os demais; o enxame (swarm), em que os agentes passam o controle entre si; e o modelo híbrido. A comunicação acontece por passagem de controle (handoffs), quadros de mensagens e o protocolo A2A. A coordenação exige infraestrutura: um registro de tarefas, memória compartilhada e isolamento de diretórios de trabalho (worktree).

O curso também estuda por que sistemas multiagente falham. Antes de aumentar o número de agentes, vale medir se o ganho compensa a complexidade.

Fonte: <https://cs329z.stanford.edu/>

## Otimizar prompts ou pesos

Otimizar é ajustar o sistema para melhorar um resultado medido. O curso separa duas grandes famílias. A otimização de contexto muda o que vai para o modelo, com exemplos, instruções e prompts, usando métodos como bootstrapped few-shot, MIPROv2, OPRO, TextGrad e GEPA. A otimização de pesos altera o próprio modelo, com ajuste supervisionado sobre trajetórias de agentes, aprendizado por reforço com PPO e GRPO, e destilação on-policy.

Há ainda agentes que otimizam outros agentes, como a Darwin Gödel Machine e o autoresearch. Nesses casos, o próprio sistema propõe mudanças e as testa.

A decisão central é quando otimizar prompts e quando otimizar pesos. Otimizar prompts é mais barato e mais rápido de desfazer. Otimizar pesos custa mais e exige dados de boa qualidade. Sem medida antes e depois, qualquer das duas pode parecer melhora sem ser.

Fonte: <https://cs329z.stanford.edu/>

## Dados para agentes

Agentes geram dados úteis no próprio uso: traços de execução (traces), demonstrações e feedback. O curso distingue dados para otimização de dados para avaliação. Os primeiros ensinam o sistema a melhorar; os segundos dizem se ele melhorou. Misturar os dois pode fazer a medida ficar contaminada.

O conceito de data flywheel descreve o ciclo em que o uso gera dados, os dados melhoram o sistema, e o sistema bom atrai mais uso. Geração de dados sintéticos e a coleta da interação entre humano e agente também fazem parte do tema.

A seleção e a qualidade importam mais que o volume. O curso trata de encontrar dados maximamente informativos, filtrar, anotar com cuidado e montar conjuntos a partir de traços de agentes. Um benchmark pequeno e bem direcionado pode ser mais útil que um grande e genérico.

Fonte: <https://cs329z.stanford.edu/>

## Avaliação: como medir se o agente acertou

![As quatro partes da avaliação: requisição, ambiente, critério de parada e avaliador.](figuras/10-avaliacao-como-medir-se-o-agente-acertou.png)

_As quatro partes da avaliação: requisição, ambiente, critério de parada e avaliador._

Avaliar um agente é mais difícil que avaliar uma resposta, porque o resultado depende de vários passos e do ambiente. O curso propõe um framework de quatro partes: a requisição, o ambiente, os critérios de parada e o avaliador (scorer). Cada parte precisa ser desenhada, e uma falha em qualquer uma distorce o resultado.

Bons benchmarks têm propriedades claras, usam um andaime (scaffolding) realista e medem confiabilidade. O curso distingue pass@k, que indica se o agente acerta pelo menos uma vez em k tentativas, de pass^k, que indica se ele acerta todas as vezes. Um agente que acerta uma vez em três pode parecer bom no primeiro indicador e ser inútil no segundo.

Para avaliar respostas abertas, o curso estuda o uso de outro modelo como juiz (LLM-as-judge). Ele apresenta três tipos de avaliador, o desenho de prompts para o juiz, vieses conhecidos, a comparação entre pares e a comparação ponto a ponto, e um roteiro de oito passos da Anthropic para montar a infraestrutura de avaliação.

Fonte: <https://cs329z.stanford.edu/>

## Segurança e guardrails

Quando um agente tem acesso a ferramentas, os riscos de privacidade crescem. Ele pode ler dados que não deveria, enviar informações para fora ou agir em nome de alguém. O curso trata desses riscos como parte do projeto, e não como etapa final.

A injeção de prompt acontece quando um texto externo, como uma página web ou um documento, contém instruções que o agente passa a seguir. A injeção indireta é a forma em que o conteúdo chega por uma fonte que o agente deveria apenas ler. Entre as defesas estão o teste de penetração (red-teaming), o isolamento em sandbox, modelos de permissão, guardrails na saída e a supervisão humana nos pontos críticos.

O curso também aborda responsabilidade e implantação responsável. Decidir quando um humano deve aprovar uma ação é uma escolha de projeto, e ela deve ser feita antes de o agente entrar em uso real.

Fonte: <https://cs329z.stanford.edu/>

## Agentes de código

Agentes de programação são um caso prático dos temas anteriores. O curso estuda como eles funcionam de ponta a ponta, com as arquiteturas do SWE-agent, do Claude Code e do OpenHands. Em cada uma, o andaime (scaffold) é uma decisão de projeto: que ferramentas o agente usa, como lê o repositório e como registra o que fez.

O SWE-bench mede a capacidade de resolver problemas reais de repositórios do GitHub. O curso mostra como o framework de quatro partes se aplica a esse caso, com a requisição, o ambiente, o critério de parada e o avaliador.

O curso também discute como agentes de programação de longa duração podem ser desenhados, e o que muda no futuro do desenvolvimento de software quando eles fazem parte do trabalho.

Fonte: <https://cs329z.stanford.edu/>

## Exemplo: um laço pequeno de atendimento

Exemplo: imagine um agente que responde perguntas sobre o regulamento de uma empresa. Ele tem uma ferramenta de busca nos documentos, que é um componente de RAG, e um laço que decide se já tem informação suficiente para responder.

O usuário pergunta sobre o prazo de devolução. O agente chama a busca, recebe dois trechos e percebe que um deles trata de outro produto. Ele repete a busca com outros termos, encontra o trecho certo e responde. Se o trecho certo não tivesse aparecido, a resposta sairia errada com a mesma aparência de segura.

Esse exemplo mostra as peças do curso trabalhando juntas. A busca precisa de um índice bem feito, o laço precisa de um critério de parada, e a avaliação precisa checar se a resposta final bate com o documento certo. Cada peça pode ser medida sozinha.

## Linha do tempo do curso

O calendário do outono de 2026 organiza a disciplina em dez semanas de conteúdo, com aulas às segundas e quartas, das 13h30 às 14h50, no Skilling Auditorium. Os dados abaixo seguem o cronograma publicado, que o próprio curso diz estar sujeito a mudanças.

- 23 de setembro: fundamentos e panorama, com o que são agentes agênticos e os desafios de confiabilidade, treinamento, segurança e avaliação.
- 28 de setembro: LLMs para construtores, com decodificação, atenção, pós-treinamento, inferência e engenharia de contexto.
- 30 de setembro: blocos de construção, com RAG de ponta a ponta. Nesta semana também é apresentada a visão geral do projeto.
- 5 de outubro: uso de ferramentas e chamadas de função, com MCP e benchmarks de uso de ferramentas. A HW1 é liberada na mesma data.
- 9 de outubro: prazo da proposta de projeto.
- 7 de outubro: frameworks e design de agentes, com demos de DSPy e LangGraph.
- 12 de outubro: padrões de design e scaffolds de agentes.
- 14 de outubro: arquiteturas de memória.
- 19 de outubro: sistemas multiagente.
- 21 de outubro: otimização.
- 26 de outubro: palestra convidada sobre Terminal-Bench.
- 28 de outubro: dados para sistemas agênticos.
- 30 de outubro: prazo da HW1. A HW2 é liberada em 1º de novembro.
- 2 de novembro: seleção e qualidade de dados.
- 4 de novembro: fundamentos de avaliação e desenho de benchmarks.
- 6 de novembro: prazos do vídeo de demonstração intermediária e do relatório intermediário.
- 11 de novembro: LLM-as-judge e infraestrutura de avaliação.
- 13 de novembro: prazo do vídeo do artigo, de 10 a 15 minutos.
- 18 de novembro: segurança de agentes e guardrails.
- 23 de novembro: prazo de envio das tarefas da HW2, durante o feriado de Ação de Graças.
- 30 de novembro: agentes de código e agentes pessoais.
- 5 de dezembro: prazo das avaliações por pares da HW2.
- 9 de dezembro: demonstração final, das 15h30 às 18h30.
- 11 de dezembro: prazo do relatório final.

Fonte: <https://cs329z.stanford.edu/>

## Limites e armadilhas

Antes de confiar num agente, confira se a medida é a mesma que o problema exige. Um teste de acerto único não mostra se o agente é confiável. Use pass@k e pass^k para ver a diferença entre acertar às vezes e acertar sempre.

Confira também a origem de cada resultado. Um benchmark mede uma tarefa específica, num ambiente específico. Um ganho num benchmark de programação não vale automaticamente para atendimento ao cliente. O mesmo vale para otimizações: um ganho com um modelo e um conjunto de dados não se transfere sem nova medição.

Por fim, separe o que é fato do que é hipótese. O curso trata como problemas em aberto esquecimento, privacidade e excesso de personalização na memória, e a segurança de agentes com acesso a ferramentas. Essas áreas ainda exigem revisão humana e não têm solução consolidada.

- Teste pass@k e pass^k juntos, e não só um deles.
- Verifique se a busca recupera o trecho certo antes de culpar o modelo.
- Não misture dados de otimização com dados de avaliação.
- Coloque supervisão humana nas ações com efeito irreversível.
- Não extrapole um resultado de um benchmark para outra tarefa.

Fonte: <https://cs329z.stanford.edu/>

## O que você pode fazer

O caminho que o curso sugere começa pequeno. Não tente montar um sistema completo de uma vez. Monte primeiro um laço com uma ferramenta e uma medida de acerto, e só depois amplie o escopo, aos poucos.

1. Escolha uma tarefa pequena e defina o que é acerto. Resultado esperado: você consegue dizer, com uma frase, se uma resposta está certa.
2. Monte um componente de cada vez, começando pela busca ou pela ferramenta. Resultado esperado: você consegue testar esse componente sozinho, sem o agente inteiro.
3. Monte o laço de agente com um critério de parada explícito. Resultado esperado: o agente termina a tarefa ou para no limite que você definiu, sem repetir passos indefinidamente.
4. Meça o resultado depois de cada mudança. Resultado esperado: você sabe se a mudança melhorou ou só trocou um erro por outro.
5. Amplie o escopo somente depois que a medida se mantiver estável. Resultado esperado: a nova versão passa pelos mesmos testes da anterior.

## Glossário

- Sistema composto: aplicação formada por vários componentes que interagem, como modelo, busca, ferramentas e otimizadores.
- RAG: técnica em que o modelo recebe trechos de documentos antes de responder, para basear a resposta em informação específica.
- Laço de agente: ciclo em que o modelo observa, escolhe uma ação, executa, lê o resultado e repete até terminar a tarefa.
- Chamada de função (function calling): forma de o modelo pedir a execução de uma ferramenta com argumentos estruturados.
- MCP (Model Context Protocol): protocolo padrão para conectar modelos a ferramentas e fontes de dados.
- Reranqueamento (reranking): reordenação dos trechos encontrados pela busca, para colocar os mais relevantes primeiro.
- DSPy: framework que organiza chamadas a modelos em assinaturas e módulos, e otimiza o programa com base em medidas.
- LangGraph: framework que descreve o agente como um grafo de estado, nós e arestas.
- LLM-as-judge: uso de outro modelo para avaliar a resposta de um sistema.
- pass@k: indicador de que o agente acerta pelo menos uma vez em k tentativas.
- pass^k: indicador de que o agente acerta em todas as k tentativas, medindo a consistência.
- Injeção de prompt: instrução maliciosa escondida num texto que o agente lê e passa a seguir.
- Data flywheel: ciclo em que o uso do sistema gera dados que o melhoram, atraindo mais uso.

## Para onde ir depois

- Leia 'The Shift from Models to Compound AI Systems', de Zaharia et al., para entender a base da mudança.
- Leia 'Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks', de Lewis et al., para aprofundar o RAG.
- Leia 'ReAct: Synergizing Reasoning and Acting in Language Models', de Yao et al., para entender o laço de raciocínio e ação.
- Leia 'Building Effective AI Agents', de Schluntz e Zhang, da Anthropic, para padrões de workflows e agentes.
- Leia 'DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines', de Khattab et al., e a documentação de LangGraph, para os frameworks.
- Leia 'Establishing Best Practices for Building Rigorous Agentic Benchmarks', de Zhu et al., para desenhar avaliações.
- Pratique com um laço pequeno, uma ferramenta e uma medida de acerto, e registre cada mudança.

Fonte: <https://cs329z.stanford.edu/>

## Além do vídeo

- Palestra convidada sobre Terminal-Bench, com Ryan Marten e Alex Shaw, em 26 de outubro, e o leaderboard e o harness do projeto.
- Palestra convidada sobre SWE-bench, com Carlos Jimenez e Alexander Wettig, em 16 de novembro, sobre a evolução das avaliações de programação.
- Conversa com Andrew Ng, mediada por Diyi Yang, em 9 de novembro.
- Estudo de caso do harness Pi e a visão geral de harnesses de código aberto, como mini-SWE-agent e OpenHands.
- Orquestração durável com Temporal e ferramentas de observabilidade para agentes.
- Agentes pessoais proativos, com General User Models (GUM), previsão da próxima ação e o momento de iniciar ou esperar, em 2 de dezembro.
- Prazos do projeto: proposta em 9 de outubro, vídeo do projeto e relatório intermediário em 6 de novembro, e prazo das avaliações por pares do vídeo do artigo em 30 de novembro.
- Trabalho de avaliação de harnesses 'HarnessTax', do Arena, sobre o peso do harness em agentes de código.
