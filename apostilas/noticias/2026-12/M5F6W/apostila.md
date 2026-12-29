# A IA do Google provou que o código do Signal cumpre as regras

_2026-12-29 · noticia_

Este material explica as três frentes científicas e de engenharia que o Google publicou em 2026: o AlphaProof Code, que produziu provas formais sobre o núcleo criptográfico do protocolo Signal; o AlphaGenome Atlas, catálogo de predições sobre variantes de uma letra do DNA humano; e o relatório AI in Science: Early Insights, sobre o efeito da IA no trabalho dos cientistas. Depois de ler, você sabe dizer o que cada resultado de fato garante, de onde veio cada número e qual é o peso da evidência que o sustenta. Você sai também com um método para começar a escrever as propriedades de segurança do seu próprio código e com critérios para usar predição de modelo sem confundir estimativa com medição. A linha que costura tudo é a mesma: a parte difícil do trabalho ficou antes da máquina, na definição precisa do que tinha de valer.

## O fato

Em 10 de novembro de 2026, Pushmeet Kohli e Swarat Chaudhuri apresentaram o AlphaProof Code no blog do Google DeepMind, o laboratório de IA do Google. A publicação descreve o método, as ferramentas usadas e o resultado de um caso concreto: agentes de IA escreveram provas formais de segurança sobre a implementação compilada do núcleo criptográfico do protocolo Signal. As regras provadas foram escritas por especialistas, e o assistente formal Lean conferiu cada demonstração.

O próprio laboratório informa que levou 4 semanas para fechar as demonstrações. Kohli é vice-presidente do Google DeepMind, cientista-chefe do Google Cloud e lidera a linha de IA para Ciência.

A mesma pauta traz duas outras frentes, cada uma com publicação e data próprias. O AlphaGenome Atlas, banco de predições sobre variantes do DNA humano, foi anunciado em 8 de setembro de 2026 no blog do Google. O relatório AI in Science: Early Insights, sobre o uso de IA em pesquisa científica, está publicado em PDF no site do Google AI. As três peças respondem a perguntas diferentes e chegam com pesos de evidência diferentes, e é justamente essa diferença que faz o conjunto valer uma leitura atenta.

Fonte: <https://deepmind.google/blog/introducing-alphaproof-code/>

## Por que isso importa

Provar que um programa se comporta sempre como manda a regra é outro trabalho de testar. O teste compara um comportamento observado, numa execução específica, com o esperado. A verificação formal tenta demonstrar que, para qualquer entrada possível dentro das hipóteses declaradas, a propriedade vale. Por isso ela é cara e historicamente rara: exige que alguém escreva a regra em linguagem matemática fechada e depois conduza a demonstração passo a passo dentro de um assistente de prova.

Segundo o DeepMind, a verificação formal desse tipo de tarefa historicamente exigia anos de trabalho de equipes especializadas. O gargalo está na escassez de gente capaz de especificar e provar, e não na vontade de verificar. Quando um agente passa a produzir volume de prova, o peso do trabalho se desloca: ele vai para a definição do que deve ser provado, que continua sendo decisão humana.

No caso do genoma, a lógica é a de ponta a ponta oposta. Aqui a máquina produz estimativa em massa, não demonstração: o AlphaGenome calcula o efeito previsto de cada troca de uma letra no DNA humano, e o pesquisador usa isso para escolher onde gastar o tempo caro do laboratório. O valor está em priorizar, não em confirmar.

O relatório com cientistas fecha o círculo com uma pergunta de gestão: se a IA poupa tempo, para onde esse tempo vai. A resposta medida por autorrelato é que boa parte volta para verificação, depuração e checagem de resultado. Isso muda o planejamento de qualquer equipe que adote ferramenta de IA em trabalho técnico.

## O que os agentes provaram no Signal

A frase técnica precisa é esta: Os agentes demonstraram propriedades de segurança especificadas para a implementação compilada do núcleo criptográfico do protocolo Signal. Três pedaços dessa frase carregam o recorte. Propriedade especificada é a regra que o time escreve antes, e o que é provado é o cumprimento daquela regra, não a bondade geral do sistema. Implementação compilada significa que a demonstração se refere ao código naquele formato verificado, e não a todo o software ao redor dele. Núcleo criptográfico delimita o pedaço verificado: é o miolo que faz a matemática do protocolo.

Uma propriedade de segurança tem forma de proibição ou de obrigação permanente. Exemplo: uma função de derivação de chave nunca aceita um valor fora do intervalo definido, ou uma mensagem nunca é entregue sem que a autenticação da chave tenha sido verificada. Essas são formas de enunciar a regra para ilustrar o tipo de enunciado, não a lista de propriedades provadas no caso Signal. O agente então constrói a demonstração de que aquele trecho de código cumpre cada uma dessas regras.

É um caso de aplicação da ferramenta. A demonstração não cobre todos os componentes nem os aplicativos que usam o protocolo, não equivale a proteção irrestrita e não declara ausência de vulnerabilidades no produto. Ler o resultado com esse recorte é o que permite usá-lo sem exagerar o alcance.

Fonte: <https://deepmind.google/blog/introducing-alphaproof-code/>

## Como o trabalho foi organizado: especialistas, agentes e Lean

O fluxo tem quatro movimentos e a ordem importa, porque cada um responde por uma parte diferente da garantia.

O ponto didático é a separação de papéis. A IA produziu a demonstração; o trabalho pesado ficou antes, em escrever com precisão o que tinha de valer. Um assistente de prova é excelente para dizer que a demonstração segue as premissas, e é mudo sobre dizer se as premissas são as que o sistema precisava.

- Especialistas definem as metas e as especificações: o time trabalhou com os modelos para formalizar as metas de segurança e revisou todas as especificações. Alguém precisa dizer o que tem de valer, e essa decisão não veio dos agentes.
- Agentes baseados no Gemini Carbon constroem as provas: as demonstrações foram escritas pelos agentes, gerando mais de 6 milhões de linhas de Lean.
- O Lean confere: O assistente de prova verifica se cada demonstração segue as definições e as premissas formalizadas pelo time. O OK da máquina atesta a correção da prova em relação àquele conjunto declarado de regras.
- Revisão humana direcionada depois do OK: Os especialistas ainda fazem revisão direcionada, para cuidar do que a conferência automática não atesta.

Fonte: <https://deepmind.google/blog/introducing-alphaprof-code/>

## 4 semanas, e o que esse número não compara

![4 semanas de trabalho para fechar as demonstrações, segundo o próprio laboratório](figuras/05-4-semanas-e-o-que-esse-numero-nao-compar.png)

_4 semanas de trabalho para fechar as demonstrações, segundo o próprio laboratório_

O número vem do próprio laboratório: 4 semanas de trabalho para fechar as demonstrações. A referência de antes também vem dele: segundo o DeepMind, a verificação formal desse tipo historicamente exigia anos de trabalho de equipes especializadas.

As duas medidas não vêm do mesmo tipo de registro e a fonte não apresenta um benchmark controlado com duas equipes executando a mesma tarefa nas mesmas condições. O que o par de informações sustenta é qualitativo: um trabalho desse tipo foi fechado em semanas, quando o histórico desse tipo de verificação se mede em anos de equipe especializada. O que ele não sustenta é um fator de velocidade, uma promessa de que outro código-base feche no mesmo prazo ou uma comparação de custo entre métodos.

É um caso delimitado: Um trecho de código e um conjunto fechado de propriedades. Prazos de verificação formal variam com o tamanho do escopo, com a clareza da especificação e com a infraestrutura de prova disponível, e nada no anúncio permite transferir as 4 semanas para outro projeto.

Fonte: <https://deepmind.google/blog/introducing-alphaproof-code/>

## AlphaGenome Atlas: predição em escala sobre o DNA

![Do genoma humano, 2% codificam proteínas; 98% restantes têm conhecimento limitado](figuras/06-alphagenome-atlas-predicao-em-escala-sob.png)

_Do genoma humano, 2% codificam proteínas; 98% restantes têm conhecimento limitado_

O AlphaGenome Atlas foi anunciado em 8 de setembro de 2026, em publicação separada no blog do Google, e não dentro da apresentação do AlphaProof Code. É um banco de dados que prevê o efeito de cada variante de nucleotídeo possível no genoma humano.

Para entender o tamanho do problema: O genoma humano é feito de cerca de 3 bilhões de pares de bases de DNA, e os cientistas entendem relativamente bem os 2% que codificam proteínas, com conhecimento limitado sobre os 98% restantes. O modelo AlphaGenome já tinha mostrado que mudanças únicas nessas regiões não codificantes podem atrapalhar processos moleculares como a produção de proteínas, mas o quadro geral continuava obscuro.

O time usou o AlphaGenome para pré-calcular o impacto regulatório de cerca de 9 bilhões de mudanças de uma letra, produzindo um conjunto de dados de cerca de 1 petabyte. Cada valor é a estimativa do modelo para uma variante, calculada em massa, sem teste de bancada. Quem pesquisa usa isso para escolher onde olhar primeiro; não é diagnóstico clínico confirmado.

Dois limites definem o alcance do catálogo. Nem toda variante genética se restringe à troca de uma letra, e o Atlas não cobre todas as combinações possíveis dessas alterações. 1 petabyte é volume de predição, não volume de achado confirmado: a densidade de dados só significa algo quando o pesquisador a transforma em hipótese testável.

O acesso foi liberado junto com o anúncio, por um portal na web que não exige nenhuma habilidade de programação, direcionado a pesquisadores clínicos e biólogos.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/alphagenome-atlas/>

## O escore AVI e dois casos de uso reais

Navegar por bilhões de predições é o problema prático, e o Atlas responde com uma única métrica: o AlphaGenome Variant Impact (AVI) score, que combina as predições de regiões codificantes e não codificantes em um só número, para o pesquisador priorizar as avenues mais promissoras sem peneirar milhares de pontos de dados.

Primeiro caso: No Broad Institute, Laura Covill e seu time usaram o escore AVI para priorizar variantes em pesquisa de doenças raras sem solução. A ferramenta destacou uma variante crítica no gene DNM1, prevendo que ela criava um sítio de splicing incorreto. Aquilo deu evidência de apoio importante para fechar o caso.

Segundo caso: O Dr. Gareth Hawkes aplicou o AlphaGenome Atlas a dados de mais de 54.000 participantes do UK Biobank. Agrupando variantes pelos efeitos moleculares previstos, ele encontrou 22% mais associações genéticas não codificantes. Focando no 1% de variantes de maior impacto, identificou 19 regiões genéticas ligadas ao índice de massa corporal (BMI), direcionando a próxima etapa da pesquisa.

Leia os números pelo que são: 22% é o ganho em associações descobertas ao agrupar por efeito previsto, e 19 é a quantidade de regiões que viraram alvo da próxima rodada. Ambos descrevem eficiência de triagem em um conjunto específico de dados, comparada ao caminho sem esse agrupamento. Nenhum dos dois afirma mecanismo confirmado nem resultado clínico, e ambos pedem confirmação experimental no laboratório.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/alphagenome-atlas/>

## AI in Science: Early Insights: amostra e quatro fontes de dados

A terceira peça é o AI in Science: Early Insights, relatório do Google sobre IA na ciência, disponível em PDF. A amostra é de 1.647 cientistas ativos, ouvidos em duas ondas de questionário on-line conduzidas por uma empresa terceira: 637 nos Estados Unidos e no Reino Unido, e 1.010 em 71 países.

O estudo é assinado por pesquisadores de várias instituições, e o próprio texto esclarece que as opiniões são dos autores, não posições oficiais das instituições. A amostragem não é probabilística e as respostas são autorrelato. Isso não invalida o relatório, mas fixa o tipo de afirmação que ele pode sustentar: como os respondentes descrevem a própria rotina.

O relatório combina quatro fontes de dados, não duas. Cada número do documento só sustenta o tipo de dado que o gerou, e cada fonte tem sua cobertura e suas limitações.

O detalhe mais fácil de errar aqui é o inventário: ele é um catálogo, não a medição do uso de cada ferramenta. Saber que existem mais de 22 mil ferramentas e modelos especializados listados não diz quantos pesquisadores usam nenhuma delas.

- Duas ondas de questionário on-line com cientistas ativos, de onde vêm as percepções relatadas sobre rotina e gargalo.
- Cerca de 1 milhão de interações científicas no Gemini, que descrevem o conteúdo do uso da ferramenta, com a cobertura que esse registro tem.
- Mais de 185 mil trajetórias agentivas do Antigravity, que capturam sequências de ações de agentes em tarefas, e não opinião do pesquisador.
- Inventário de mais de 22 mil ferramentas e modelos especializados, que é um catálogo do ecossistema, não uma medição de adoção.

Fonte: <https://ai.google/static/documents/AIinScience2.0.pdf>

## Para onde migrou o gargalo: a Figura 15A

![Relato de migração do gargalo: 36% para etapas posteriores, 12% anteriores, 50% igual](figuras/09-para-onde-migrou-o-gargalo-a-figura-15a.png)

_Relato de migração do gargalo: 36% para etapas posteriores, 12% anteriores, 50% igual_

Na Figura 15A, 36% dos respondentes relatam que o gargalo principal se deslocou para etapas posteriores do processo científico nos últimos dois anos. Cerca de 12% relataram deslocamento para etapas anteriores, e 50% disseram que o gargalo ficou na mesma fase.

As três leituras juntas são a informação útil: o que importa é a parcela que registrou mudança de lugar e se ela foi para etapas anteriores ou posteriores. Sem os números, não dá para afirmar a direção da migração nem onde o ponto de atrito passou a ficar.

É percepção relatada, não medição de tempo observada. O relatório registra a associação com o uso de IA, e esse desenho não estabelece causalidade: a migração pode vir do aumento de volume de output, de mudanças de financiamento, de novas exigências de revisão ou de fatores que a pergunta não captou.

Fonte: <https://ai.google/static/documents/AIinScience2.0.pdf>

## Onde vai o tempo poupado: a Figura 15C

A segunda leitura vem de outra pergunta, a Figura 15C: cerca de 50% das respostas válidas afirmam gastar mais de 25% do tempo poupado pela IA para verificar, depurar ou checar resultados. A formulação exata importa, porque o recorte é o tempo poupado, não o tempo total da pesquisa. Não é metade do tempo de trabalho do cientista.

A base do cálculo também importa. A figura exclui não usuários da segunda onda e as omissões de roteamento, mas mantém as categorias não aplicáveis e outras no denominador. Isso significa que o percentual é calculado sobre um conjunto de respostas definido por regras de roteamento, e não sobre a amostra inteira.

A base da Figura 15C não é a mesma da figura dos 36%, e a mesma pessoa podia responder às duas perguntas. Por isso os percentuais das duas figuras não se somam, não se comparam entre si e não podem ser lidos como uma única frase sobre a amostra.

Fonte: <https://ai.google/static/documents/AIinScience2.0.pdf>

## Os números e o que cada um significa

- 10 de novembro de 2026: data da apresentação do AlphaProof Code no blog do Google DeepMind. É a data dessa publicação; as outras frentes têm datas próprias.
- 8 de setembro de 2026: data do anúncio do AlphaGenome Atlas no blog do Google, dois meses antes, em publicação separada.
- Mais de 6 milhões de linhas de Lean: Volume de texto formal produzido pelos agentes baseados no Gemini Carbon. Medem o tamanho da demonstração escrita, não a quantidade nem a força das propriedades provadas.
- 4 semanas: duração relatada pelo próprio laboratório para fechar as demonstrações do caso Signal. Não vem de benchmark controlado e não é prazo transferível para outro código-base.
- Cerca de 3 bilhões de pares de bases: Tamanho do genoma humano, usado pelo anúncio para situar a escala do problema.
- 2% e 98%: fatia do genoma que codifica proteínas, entendida relativamente bem, e fatia restante, sobre a qual há conhecimento limitado. O Atlas ataca a segunda.
- Cerca de 9 bilhões de substituições de uma letra: volume de variantes de nucleotídeo com impacto regulatório previsto pelo modelo. Não cobre variantes que envolvem mais de uma letra nem combinações entre alterações.
- Cerca de 1 petabyte: Tamanho do conjunto de dados de predições computacionais do Atlas. É volume de estimativa gerada, não quantidade de resultado confirmado em bancada.
- Mais de 54.000 participantes: Tamanho do conjunto do UK Biobank analisado no caso de geneticista citado pelo anúncio.
- 22% mais associações não codificantes: ganho obtido ao agrupar variantes por efeito molecular previsto, naquele conjunto de dados. É eficiência de descoberta em um recorte, não taxa geral.
- 19 regiões genéticas ligadas ao BMI: alvos obtidos ao focar no 1% de variantes de maior impacto, e que direcionaram a etapa seguinte da pesquisa. São pistas, não mecanismos confirmados.
- 1.647 cientistas ativos: tamanho da amostra do relatório, somando 637 nos Estados Unidos e no Reino Unido com 1.010 em 71 países. Amostra não probabilística, respostas de autorrelato.
- Cerca de 1 milhão de interações científicas no Gemini e mais de 185 mil trajetórias agentivas do Antigravity: duas das quatro fontes do relatório, cada uma medindo um tipo diferente de coisa.
- Mais de 22 mil ferramentas e modelos especializados: itens do inventário descrito no relatório, que é catálogo e não medição de uso.
- 36%, 12% e 50% (Figura 15A): relato de migração do gargalo para etapas posteriores, para etapas anteriores e de permanência na mesma fase, respectivamente, entre os respondentes, nos últimos dois anos. Percepção, não medição de tempo.
- 50% das respostas válidas gastando mais de 25% do tempo poupado em verificação (Figura 15C): proporção dentro de uma pergunta específica, com denominador próprio. Não significa metade do tempo total da pesquisa.

## Três pesos de evidência, três usos diferentes

As três peças da pauta chegam com força probatória desigual, e confundir os graus é o erro mais comum de leitura. No Signal, a demonstração é formal: existe uma cadeia de raciocínio conferida por software, e o alcance dela é exatamente o das regras que foram escritas. É o grau mais forte dos três, e o mais estreito.

No genoma, o que existe é previsão de modelo. A predição é gerada por um sistema treinado e vale como hipótese bem ordenada sobre onde olhar; ela pede confirmação experimental no laboratório antes de virar fato biológico. Usar uma predição como se fosse medida é o equivalente científico de confiar num teste que nunca foi rodado.

No relatório, a fonte é a palavra dos próprios respondentes. Autorrelato serve para descrever percepção de rotina e é inútil para afirmar tempo efetivamente gasto, porque a pessoa que estima o próprio tempo erra de forma sistemática e na mesma direção que a pergunta estimula.

Saber de onde vem cada resultado é o que diz até onde ele pode ser usado. Prova formal autoriza dizer que um conjunto declarado de regras vale para aquele código. Predição de modelo autoriza priorizar um experimento. Autorrelato autoriza planejar capacidade de verificação. Nenhum dos três autoriza a frase genérica que normalmente sai nas manchetes.

## O que muda para você

Imagine que você mantém um serviço crítico de pagamento. O caso Signal mostra um caminho que hoje existe: escrever, antes de qualquer verificação, a lista do que nunca pode acontecer e do que sempre precisa valer, e depois trabalhar para que demonstrações sobre esse conjunto sejam conferidas por um assistente de prova. O primeiro passo dessa estrada é a lista de requisitos, e ela não depende de ter agente nenhum em produção. O restante, formalizar cada regra, escolher hipóteses e modelos e revisar o escopo, continua sendo trabalho técnico humano.

Imagine que você trabalha com dados em pesquisa. O Atlas mostra o padrão de uso de um modelo que gera estimativa em escala: o ganho não vem de a predição ser verdade, e sim de ela ordenar a fila do experimento. Os dois casos citados no anúncio funcionam assim: um sítio de splicing incorreto previsto num gene virou evidência de apoio num caso sem solução, e o agrupamento por efeito previsto fez aparecerem associações e regiões que a análise sem esse agrupamento não trouxe. O que a predição não faz por você é confirmar o mecanismo.

Imagine que você planeja a adoção de IA num time técnico. As duas figuras do relatório dão uma expectativa calibrada: parte relevante de quem usa relata gastar mais de 25% do tempo poupado verificando, depurando e checando resultado. Em termos de orçamento de projeto, isso significa que a verificação entra como linha própria, e não como sobra do ganho de produtividade.

Exemplo: Num repositório pequeno, a lista pode caber em uma página, com itens no formato o que nunca pode acontecer e o que sempre tem de valer, um por linha, marcando o componente coberto por cada regra. É esse documento que alimenta qualquer trabalho posterior de especificação formal, e é ele que falta quando a verificação assistida por IA finalmente chegar ao seu código.

## O que fazer hoje

1. Abra a documentação do serviço ou módulo mais sensível que você mantém e escreva, em uma página, o que nunca pode acontecer e o que sempre precisa valer. Resultado esperado: um rascunho de propriedades candidatas, em frases isoladas, uma regra por linha.
2. Marque ao lado de cada regra qual componente ela cobre e qual não cobre,区分ando o núcleo que você quer verificar das camadas ao redor. Resultado esperado: um escopo declarado, que é o que define até onde uma futura validação vale.
3. Registre as premissas de cada regra: Dependência, configuração, intervalo de valores aceitos e hipótese sobre o ambiente. Resultado esperado: a lista deixa de ser aspiracional e passa a ter as condições sob as quais ela deve valer, que é o que um assistente de prova vai conferir.
4. Reconheça o degrau técnico seguinte como trabalho humano: identificar requisitos é o primeiro passo, e formalizar cada regra, escolher hipóteses e modelos e revisar o escopo exige trabalho técnico mesmo com agentes. Resultado esperado: você sabe que a lista pronta não é prova pronta, e planeja esforço para a etapa de formalização.
5. Defina quem revisa depois da máquina. No fluxo descrito pelo laboratório, a revisão humana direcionada vem depois do OK do assistente de prova. Resultado esperado: seu processo tem uma etapa de conferência prevista, e não uma confiança automática no resultado gerado.
6. Se você trabalha com variantes genéticas, entre no portal do Atlas citado no anúncio, que não exige código, e use o escore AVI para ordenar prioridades de investigação. Resultado esperado: uma fila curto-circuitada de candidatas para o experimento, com a etapa de bancada ainda pendente.
7. Se você lidera adoção de IA em time técnico, inclua no plano uma reserva explícita de verificação, depuração e checagem de resultado, em vez de tratar o ganho de tempo como lucro líquido. Resultado esperado: a capacidade de revisão do time dimensionada antes do volume de saída crescer.
8. Quando ler um resultado de IA, anote de que tipo de dado ele veio: demonstração conferida, predição de modelo ou relato de quem respondeu. Resultado esperado: você passa a limitar o uso de cada número ao que a fonte dele permite afirmar.

## O que conferir

Antes de repetir qualquer uma dessas afirmações, cinco checagens evitam o erro mais comum, que é ampliar o alcance do resultado.

Vale a pena separar o que é fato estabelecido pela publicação do que é caracterização do próprio laboratório. A duração de 4 semanas e a comparação com anos de trabalho especializado são relato do DeepMind, sem benchmark controlado divulgado. A existência de prova conferida pelo Lean sobre um conjunto declarado de regras é o resultado descrito na publicação.

- Escopo da prova: A validação vale para o conjunto declarado de regras, para a implementação compilada do núcleo criptográfico. Não cobre todos os componentes nem os aplicativos que usam o protocolo, e não equivale a proteção irrestrita nem a ausência de vulnerabilidades em todos os componentes.
- Papel das ferramentas: Os agentes baseados no Gemini Carbon escreveram as demonstrações; a decisão sobre o que provar e a revisão das especificações vieram de especialistas. Não apresente o resultado como trabalho autônomo da IA.
- Volume de Lean não é força de segurança: Mais de 6 milhões de linhas medem o tamanho da prova produzida. A quantidade de linhas não informa quantas propriedades foram provadas nem quão severas elas são.
- Datas e publicações separadas: AlphaProof Code em 10 de novembro de 2026 e AlphaGenome Atlas em 8 de setembro de 2026. Não atribua as três frentes a um único anúncio.
- Predição não é medida: Cada valor do Atlas é estimativa do modelo, calculada em massa, sem teste de bancada, e não é diagnóstico clínico confirmado. Nem toda variante se limita a uma letra, e o Atlas não cobre todas as combinações possíveis dessas alterações.
- Percentuais do relatório não se somam: 36%, 12% e 50% vêm da Figura 15A, e os cerca de 50% vêm da Figura 15C, de outra pergunta, com base diferente. A mesma pessoa podia responder às duas.
- Denominador importa: A Figura 15C exclui não usuários da segunda onda e as omissões de roteamento, mas mantém as categorias não aplicáveis e outras no denominador. Fora dessa regra, o percentual deixa de ser o percentual publicado.
- Autorrelato tem teto: Amostragem não probabilística e respostas autoavaliadas descrevem percepção dos respondentes. O relatório registra associação com o uso de IA, e esse desenho não estabelece causalidade.
- Instituição não assina opinião: O texto do relatório esclarece que as opiniões são dos autores, não posições oficiais das instituições ligadas ao estudo.
- Inventário não é uso: Mais de 22 mil ferramentas e modelos listados são catálogo do ecossistema, não medição do uso de cada ferramenta.
- Requisito humano permanece: Formalizar cada regra, escolher hipóteses e modelos e revisar o escopo exige trabalho técnico humano, mesmo com agentes. Uma lista de requisitos em linguagem natural é o primeiro passo, não uma prova pronta.

## Glossário

- Prova formal: Demonstração escrita em linguagem matemática fechada de que um programa cumpre uma regra para todas as execuções possíveis dentro das hipóteses declaradas.
- Assistente de prova: Software que confere se uma demonstração segue as definições e as premissas formalizadas. O Lean é o assistente usado no caso Signal.
- Propriedade especificada: Regra de comportamento escrita antes da verificação, formulada como algo que o código nunca pode fazer ou que sempre tem de valer.
- Implementação compilada: O código já traduzido para o formato que foi verificado, em oposição a todo o software ou a outras versões dele.
- Núcleo criptográfico: A parte do protocolo que faz a matemática da criptografia, separada das camadas de produto ao redor.
- Verificação formal: Família de técnicas que demonstram cumprimento de propriedades, em contraste com teste, que compara comportamentos observados em execuções específicas.
- AlphaProof Code: Ferramenta do Google DeepMind usada para gerar as provas formais no caso Signal.
- Gemini Carbon: Base dos agentes que construíram as demonstrações no caso Signal.
- Variante de nucleotídeo único: Troca de uma única letra do DNA. Nem toda variante genética se limita a uma troca de letra.
- Região não codificante: Parte do genoma que não codifica proteína, correspondente a cerca de 98% dele e menos compreendida.
- Sítio de splicing: Ponto que marca onde a leitura do gene é cortada e remontada; um sítio incorreto pode alterar a produção de proteína.
- Escore AVI: AlphaGenome Variant Impact, métrica única do Atlas que combina predições de regiões codificantes e não codificantes para priorizar variantes.
- AlphaGenome: Modelo que gera as predições de efeito de variante reunidas no Atlas.
- Antigravity: Ferramenta cujas trajetórias agentivas aparecem como uma das quatro fontes de dados do relatório.
- Trajetória agentiva: Registro da sequência de ações de um agente numa tarefa, usado como fonte de dado no relatório.
- Autorrelato: Informação fornecida pelo próprio respondente sobre sua rotina, sem medição independente.
- Amostragem não probabilística: Seleção de participantes sem sorteio que dê a todos probabilidade conhecida de entrar, o que limita a generalização dos percentuais.
- Resposta válida: Resposta que entra no cálculo de uma figura, conforme as regras de inclusão e exclusão definidas pelo estudo.
- Omissão de roteamento: Resposta ausente porque a pergunta não foi apresentada ao respondente no fluxo do questionário.
- Petabyte: Unidade de volume de dados, usada para dimensionar o conjunto de predições do Atlas.

## Para onde ir depois

- Leia a apresentação do AlphaProof Code no blog do Google DeepMind, em https://deepmind.google/blog/introducing-alphaproof-code/, com atenção à parte de método: como as especificações foram escritas, o que os agentes produziram e onde a revisão humana entrou.
- Leia o anúncio do AlphaGenome Atlas em https://blog.google/innovation-and-ai/models-and-research/google-deepmind/alphagenome-atlas/ e depois o texto do Google DeepMind blog que ele indica para aprofundamento, para ver como um catálogo de predições se transforma em fila de experimentos.
- Abra o relatório em https://ai.google/static/documents/AIinScience2.0.pdf e vá direto às seções de método, para conferir como as quatro fontes de dados foram coletadas e como os percentuais das figuras foram calculados.
- Pratique na sua máquina: escolha um módulo e escreva cinco propriedades no formato nunca pode acontecer e sempre tem de valer, marcando o componente coberto por cada uma.
- Pratique a leitura de evidência: Pegue os três resultados desta apostila e escreva ao lado de cada um até onde ele pode ser usado, e onde ele para de sustentar a afirmação.
- Se o assunto técnico interessar, o caminho seguinte é o de especificação formal: escrever propriedades de forma que um assistente de prova consiga conferir, selecionar hipóteses e modelos e revisar escopo, com trabalho humano em cada etapa.
- Siga acompanhando as publicações oficiais de cada frente, porque os anúncios têm datas próprias e resultados com alcance delimitado costumam ganhar extensões depois.

## Além do vídeo

- A coautoria de Žiga Avsec, Genomics Initiative Lead do Google DeepMind, no anúncio do AlphaGenome Atlas, ao lado de Pushmeet Kohli.
- A caracterização do Atlas como o catálogo mais completo sobre como mutações genéticas afetam a biologia molecular.
- O enquadramento do lançamento do Atlas como parte de um compromisso contínuo do laboratório em acelerar a descoberta genômica e a ciência.
- O fato de a publicação do AlphaProof Code descrever método, ferramentas usadas e resultado como blocos separados do mesmo texto, úteis para quem quiser reproduzir o processo em outro projeto.
