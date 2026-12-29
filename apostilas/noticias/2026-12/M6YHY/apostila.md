# Sua IA erra sozinha. Quebre a tarefa em três papéis.

_2026-12-28 · noticia_

A Hugging Face lançou o SmolSwarm-9B, um modelo de pesquisa pequeno treinado para colaborar: cópias do mesmo modelo resolvem problemas em time, num quadro compartilhado dentro do Pi. A aposta da Hugging Face não é empilhar parâmetros, e sim trejar o comportamento de revisar e ser revisado, e os números publicados vêm de tarefas de matemática: 76,0% de acerto com quatro agentes treinados contra 65,0% de um agente sozinho, com o mesmo orçamento total de tokens. Nesta apostila você entende o que é o modelo, como o experimento foi montado, o que cada número quer dizer e onde ele não vale. Depois de ler, você sabe montar hoje a rotina de três papéis (proponente, executor e revisor) nas instruções que já usa, guardar o rastro da execução e medir se ela melhorou acerto, tempo e custo no seu próprio trabalho.

## O fato

A Hugging Face lançou o SmolSwarm-9B, um modelo de pesquisa pequeno, treinado para colaborar. Em vez de responder sozinho, ele roda em times de agentes que resolvem problemas num quadro compartilhado dentro do Pi, o ambiente onde os agentes trabalham. A ficha oficial fica em huggingface.co/HuggingFaceSwarms/SmolSwarm-9B.

No anúncio, a Hugging Face afirma que o time resolve as tarefas mais rápido, com melhor qualidade e com mais eficiência do que um modelo sozinho ou do que a votação entre modelos. Os números publicados que sustentam essa frase saíram de benchmarks de matemática, medidos na ficha do modelo.

O que esse lançamento mostra: Existe um caminho de melhoria que não passa por aumentar o tamanho do modelo, e sim pela forma como os agentes se organizam e se revisam. O que ele não mostra: que o ganho se repita em qualquer tipo de tarefa, em qualquer domínio ou no seu projeto.

Outra coisa que vale fixar desde o começo: É um lançamento de pesquisa, recém-saído. Os resultados citados aqui vêm da ficha oficial, e não de um teste próprio em tarefas reais de trabalho.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Por que isso importa

Agente de IA é um assistente que recebe uma tarefa e age sozinho: lê o pedido, decide os passos, produz a resposta e entrega. Uma IA erra por vários caminhos, e um deles é ninguém conferir o que ela entrega antes de você usar. O erro passa porque a resposta vem num bloco só, sem uma segunda leitura independente embutida no processo.

O modelo grande não resolve isso sozinho. Ele escreve uma resposta e defende aquela resposta; não existe, no gesto padrão, uma etapa cujo trabalho é tentar derrubar o que foi escrito. Aumentar o modelo troca a qualidade média do texto, mas mantém o mesmo formato: uma voz, um resultado, nenhuma auditoria.

O SmolSwarm-9B inverte essa lógica no lugar mais barato possível: mantém um modelo pequeno e muda a meta do treino. O alvo deixa de ser acertar sozinho e passa a ser acertar com o time, o que inclui registrar parte do raciocínio, ler o que os colegas escreveram e revisar o trabalho alheio.

Para você, o ponto é este: A colaboração como etapa de verificação não depende de esperar por modelo nenhum. A lógica de separar quem propõe, quem executa e quem revisa cabe nas instruções que você já usa hoje, com a IA que você já tem.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## O que é o SmolSwarm-9B

O nome entrega a proposta: Smol, pequeno, e swarm, bando. Trata-se de uma adaptação de 9 bilhões de parâmetros do Qwen3.5-9B, um modelo de base que recebe treino extra para funcionar em time. Pequeno, aqui, é relativo ao mercado de modelos de dezenas e centenas de bilhões de parâmetros.

Parâmetros são os números ajustados durante o treino, o que o modelo aprendeu e ficou gravado nele. Um modelo de 9 bilhões de parâmetros é pequeno o bastante para rodar em hardware menos pesado do que o exigido pelos modelos gigantes, e é justamente aí que a proposta faz sentido: se o ganho vem da organização do time, o modelo não precisa ser o maior da sala.

Nos testes, o time não é feito de modelos diferentes. São cópias do mesmo modelo trabalhando em paralelo, cada uma num ambiente Pi, e conversando pelo quadro do Legion, o quadro compartilhado onde cada instância escreve e lê o que as outras escreveram.

Isso importa para interpretar o resultado. Como todos partem do mesmo modelo, a diferença de desempenho não pode ser atribuída a um modelo melhor do que o outro: ela vem do treino de colaboração e do fato de cada agente ver o trabalho parcial dos colegas.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Como o time trabalha no experimento

O detalhe que muitos resumos pulam: No experimento não havia três papéis fixos nem um orquestrador. Ninguém era oficialmente o planejador, o executor ou o revisor, e não havia um agente-chefe distribuindo tarefas e juntando o resultado final.

Os agentes trabalham em times num quadro compartilhado: cada um lê o quadro e escreve nele. **É assim que a colaboração acontece**, do jeito que o treino ensinou.

Orquestrador é o componente que decide quem faz o quê e escolhe a resposta final. Sem ele, o time funciona por leitura mútua: o que organiza o trabalho é o quadro compartilhado e o hábito de revisar, não um roteiro de etapas.

É essa a virada de treino: O alvo deixou de ser a resposta certa produzida sozinho e passou a ser a resposta certa produzida com o time. Um modelo treinado assim leva o comportamento de checar e ser checado dentro dos pesos, e não precisa que alguém escreva isso no prompt.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Os números publicados

Os números abaixo vêm da ficha oficial do modelo e da comparação publicada pela Hugging Face. Todos foram medidos no AoPS-400, um conjunto de tarefas de matemática, e com o mesmo orçamento total de tokens para as configurações comparadas, ou seja, gastando a mesma quantidade de texto gerado no total.

Orçamento de tokens é o limite de texto que o sistema pode processar e produzir durante a tarefa, entre entrada e saída. Manter esse orçamento igual é o que permite dizer que a vantagem não veio de simplesmente escrever mais.

Latência é o tempo decorrido entre começar a tarefa e ter a resposta. É diferente de throughput, que mede volume processado por unidade de tempo, e é o número que importa quando alguém depende da resposta para continuar um trabalho.

- 76,0% de acerto, média de quatro agentes treinados no AoPS-400: é o time colaborando depois do treino específico de colaboração, e a cifra de referência do anúncio.
- 65,0% de acerto com um agente sozinho no AoPS-400, com o mesmo orçamento total de tokens: é o piso de comparação justo, o mesmo modelo trabalhando sem time.
- 67,7% de acerto com quatro cópias do modelo base: mostra que juntar agentes já ajuda um pouco, e que boa parte do ganho vem do treino, não só da montagem do time.
- Latência derivada de 10,5 minutos contra 25,8 minutos: são valores derivados da comparação publicada, não medições diretas de tempo num servidor seu, e não prometem esse tempo para o seu projeto.
- Team@4 é a métrica do time, não é voto da maioria nem uma resposta escolhida pelo sistema: não existe etapa de votação nem agente que seleciona a melhor resposta final.
- 9 bilhões de parâmetros: é o tamanho do modelo, uma adaptação do Qwen3.5-9B, e o número que o time de teste usou por inteiro, sem modelo maior envolvido.
- Dois benchmarks de matemática, AoPS-400 e SmallMath-600: o domínio medido é problema matemático resolvido passo a passo, que é um terreno favorável a revisão cruzada, e não um retrato de escrita, código de produção ou análise de negócio.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Não foi só o quadro: colaboração junto com treino

![Agentes treinados 76,0%, cópias do modelo 67,7%, um agente sozinho 65,0%.](figuras/06-nao-foi-so-o-quadro-colaboracao-junto-co.png)

_Agentes treinados 76,0%, cópias do modelo 67,7%, um agente sozinho 65,0%._

Compare as três configurações: 76,0% com quatro agentes treinados, 67,7% com quatro cópias do modelo base e 65,0% com um agente sozinho. Se o ganho viesse só de ter um quadro compartilhado e mais mãos trabalhando, as quatro cópias do modelo base teriam chegado perto dos 76,0%. Chegaram a 67,7%.

Isso separa dois efeitos que costumam ser vendidos como um só. Juntar agentes dá um salto pequeno, de 65,0% para 67,7%. Treinar esses agentes para colaborar dá o salto maior, até 76,0%. A conclusão da Hugging Face é a soma dos dois: colaboração junto com treino.

Por isso a afirmação do anúncio precisa do recorte certo. A ficha mostra o time treinado à frente das outras configurações no teste de matemática com orçamento igual de tokens; isso não demonstra melhora universal em velocidade, qualidade e custo para todo tipo de tarefa.

Para quem vai aplicar, a leitura prática é clara: copiar a estrutura de time sem trabalhar o comportamento de revisão produz pouco. O ganho mora em fazer cada agente realmente ler e criticar o resultado parcial do outro, e não em ter vários textos abertos na tela.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Onde a prova aconteceu e onde ela não vale

Precise duas coisas que se confundem fácil. O Pi é o ambiente onde os agentes rodam, a sala de trabalho. A prova, o resultado medido, vem dos benchmarks AoPS-400 e SmallMath-600, tarefas de matemática.

Nada disso mede o seu projeto. Um problema de matemática tem resposta verificável, erro objetivo e passos curtos que se checam um por um, o terreno ideal para revisão entre agentes. Tarefa de trabalho real costuma ter critério difuso, contexto organizacional e mais de um caminho aceitável.

A ficha do modelo também registra limites no uso solo, o comportamento quando o SmolSwarm-9B precisa trabalhar sem time. Um modelo treinado para colaborar é treinado para um contexto que inclui colegas e quadro; sem isso, o desempenho muda.

Some a isso o fator tempo: O lançamento é recente e não foi rodado por nós em tarefas reais. Todo número desta apostila é número de ficha oficial. Ao ler uma manchete dizendo que o modelo é melhor, a pergunta correta é melhor em quê, contra quem, com que orçamento.

Fato, até aqui: Os valores de acerto, o tamanho do modelo, a base Qwen3.5-9B, o ambiente Pi, o quadro do Legion e os benchmarks. Hipótese, e você precisa testar no seu terreno: que a mesma rotina de revisão melhora o seu trabalho de escrita, código ou análise.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## A rotina dos três papéis, uma adaptação

![Adaptação nossa: a rotina dividida em três papéis, uma linha para cada nas instruções.](figuras/08-a-rotina-dos-tres-papeis-uma-adaptacao.png)

_Adaptação nossa: a rotina dividida em três papéis, uma linha para cada nas instruções._

O experimento não usou papéis fixos, então o que vem a seguir é adaptação nossa, uma forma de levar a lógica do time para qualquer IA que você já usa, e não a receita validada pela pesquisa. A promessa é melhorar o seu processo de revisão, não reproduzir os 76,0%.

A rotina divide a tarefa em três papéis: Quem levanta a ideia, que propõe o caminho; Quem executa a tarefa, que escreve a resposta; e Quem caça o erro, que procura a falha. Cada papel cabe numa linha das instruções que a IA lê antes de começar.

Exemplo: Numa tarefa de escrever a resposta padrão para clientes insatisfeitos, o proponente decide o tom e a estrutura da resposta, o executor escreve o texto e o revisor procura promessa que não pode ser cumprida, informação errada e o tom que irrita mais do que resolve.

Por que essa separação funciona: Ela desfaz o comportamento padrão do modelo, que é defender o que acabou de escrever. Quando a revisão é um papel nomeado, com trabalho próprio e um resultado esperado, ela deixa de ser opcional e vira etapa.

A regra de segurança do time é simples e é ela que carrega o ganho: nenhuma resposta sai sem passar pelo revisor. Sem essa trava, você tem três textos em vez de um e continua publicando o primeiro rascunho que a IA produziu.

- Quem levanta a ideia: Propõe o caminho.
- Quem executa a tarefa: Escreve a resposta.
- Quem caça o erro: Procura a falha.
- Trava de saída: Nenhuma resposta sai sem passar pelo revisor.
- Requisito da tarefa escolhida: Tem de ser reversível, daquelas que você desfaz sem prejuízo.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Rastro não é time: o chat com três passagens

No experimento, o quadro é dividido por instâncias que rodam em paralelo, cada agente trabalhando ao mesmo tempo e lendo o quadro. No seu caso, um chat com três passagens seguidas é registro sequencial: a mesma conversa, em etapas, uma depois da outra.

A diferença tem duas consequências. É mais barato de montar, porque não exige ambiente paralelo nem infraestrutura de agentes. E não dá garantia de revisão independente, porque tudo acontece dentro do mesmo histórico, e o modelo que revisa é o mesmo que escreveu, com o texto dele ainda na frente dele.

Ainda assim vale, e o ganho é de outra natureza: o rastro. Antes você recebia uma resposta; agora recebe um caminho, proposta, execução e crítica em partes separadas. O caminho é o que você audita, o que você mostra para outra pessoa e o que você corrige na terceira vez.

A armadilha é tratar rastro como prova. O rastro mostra o caminho, não o acerto. Uma revisão escrita com convicção no chat continua sendo opinião do mesmo modelo, então a palavra final sobre veracidade é sua, e a tarefa tem de ser reversível justamente porque essa verificação é humana.

Exemplo: Você faz as três passagens para reescrever um comunicado interno. O caminho está registrado, você vê o que foi proposto e o que foi criticado, e mesmo assim precisa conferir data, nome e número antes de enviar. O rastro encurta a sua conferência; não a substitui.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## O que muda para você

Imagine que você tem uma tarefa chata que sua IA sempre entrega mal feita, um resumo semanal de acompanhamento de projeto que chega genérico, esquece risco e não diz quem faz o quê. Você escreve os três papéis nas instruções que a IA lê antes de começar, uma linha para cada: quem levanta a ideia propõe o caminho, quem executa a tarefa escreve a resposta, quem caça o erro procura a falha.

A primeira mudança é estrutural: A resposta chega em três partes nomeadas. Você vê o caminho escolhido, o texto e a lista de falhas encontradas, e passa a ter material para discordar de uma etapa específica em vez de reescrever tudo do zero.

A segunda mudança é de hábito. Com o revisor nomeado, o erro que antes passava porque ninguém leu vira o produto de uma etapa, com resultado registrado. Isso vale no lançamento de pesquisa, com treino específico, e na sua versão sequencial, com o mesmo modelo e um histórico só, com a diferença de que ali a independência da revisão não é garantida.

A terceira mudança é de decisão. Depois de algumas rodadas, você compara com a resposta única, medindo acerto, tempo e custo pelo mesmo critério. A partir daí a escolha deixa de ser fé em técnica e passa a ser conta: essa rotina ganhou da resposta única nas tarefas da minha equipe, ou só pareceu organizada?

O que não muda: Você continua responsável pelo que sai. O modelo publicado não está sendo recomendado aqui para o seu trabalho do dia a dia, e os números dele não são os seus. O que você leva é o método.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## O que fazer hoje

São cinco passos, todos feitos na ferramenta que você já usa, sem instalar nada. O critério de sucesso de cada um está escrito junto, para você saber se deu certo antes de ir para o próximo.

1. Escolha uma tarefa reversível, daquelas que você desfaz sem prejuízo, e escreva a tarefa numa frase só. Resultado esperado: você consegue refazer ou descartar o trabalho por conta própria, sem avisar ninguém e sem custo.
2. Escreva os três papéis nas instruções que a IA lê antes de começar, uma linha para cada: quem levanta a ideia propõe o caminho, quem executa a tarefa escreve a resposta, quem caça o erro procura a falha. Resultado esperado: as três linhas aparecem registradas no início da conversa.
3. Rode a tarefa e não deixe nenhuma resposta sair sem passar pelo revisor. Resultado esperado: a versão final tem uma etapa de crítica registrada antes dela, com falhas apontadas mesmo quando a resposta parece pronta.
4. Copie os papéis para um documento só e faça cada rodada começar pela leitura do que a anterior deixou. Resultado esperado: você tem um rastro contínuo, em que dá para apontar em que ponto a proposta virou texto e o que foi corrigido no caminho.
5. Compare com uma resposta única, medindo acerto, tempo e custo pelo mesmo critério, na mesma tarefa. Resultado esperado: três números escritos, com e sem os papéis, que você pode repetir amanhã na mesma tarefa.
6. Só depois de medir, adote a rotina como padrão para a classe de tarefas onde ela ganhou. Resultado esperado: a rotina vale para um tipo de trabalho definido por você, e não para tudo.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## O que conferir antes de confiar

As armadilhas aqui são de leitura de anúncio, não de execução. A maioria dos erros de quem aplica isso hoje vem de tomar um número de benchmark como promessa para o próprio trabalho.

- Domínio do teste: o anúncio não informa acertos numéricos nem o domínio das tarefas. Não transfira nada dele para escrita, código de produção ou análise de negócio sem medir.
- Igualdade de condições: A comparação do time com o agente solo foi feita com o mesmo orçamento total de tokens. Time com orçamento maior é outra conta e não sustenta a mesma afirmação.
- Latência derivada: Os 10,5 minutos contra 25,8 minutos são derivados da comparação, não tempo medido num ambiente seu. Use para entender a lógica, não como meta de desempenho.
- Team@4 não é votação: A métrica não é voto da maioria nem resposta escolhida pelo sistema. Descrever o resultado como o modelo que aprendeu a trabalhar em time.
- Quadro paralelo não é chat sequencial: No experimento, instâncias em paralelo dividem o quadro; três passagens num único chat formam registro sequencial, sem garantia de revisão independente.
- Três papéis são adaptação nossa: Proponente, executor e revisor não foram validados pela pesquisa como configuração de time. Trate como rotina de trabalho e confirme no seu próprio teste.
- Tarefa reversível primeiro: Comece pelo que você desfaz sem prejuízo. Texto interno, rascunho e resumo antes de proposta, contrato e mensagem a cliente.
- Limites no uso solo: A ficha do modelo registra limites quando ele trabalha sozinho, o que reforça que o comportamento observado pertence ao time, não ao agente isolado.
- O que é fato e o que é hipótese: Fato é o que está na ficha oficial, anunciado pela Hugging Face; hipótese é que a rotina melhore o seu processo, e é justamente o que os passos acima medem.
- Revisão humana continua no fim: Rastro mostra o caminho, não o acerto. Nome, número, data e endereço citados pela IA têm de ser conferidos por você antes de sair.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Glossário

- Agente de IA: Assistente que recebe uma tarefa e age sozinho, decidindo os passos até entregar um resultado.
- Parâmetro: Número ajustado durante o treino que guarda o que o modelo aprendeu. Modelos grandes têm bilhões deles.
- Adaptação: Modelo de base que recebeu treino extra para um comportamento específico, como colaborar em time.
- Benchmark: Conjunto de tarefas padronizadas usado para medir e comparar desempenho de modelos.
- AoPS-400 e SmallMath-600: Conjuntos de tarefas de matemática nos quais o time do SmolSwarm-9B foi medido.
- Team@4: Métrica do time com quatro agentes treinados. Não é voto da maioria nem uma resposta escolhida pelo sistema.
- Orçamento de tokens: Limite de texto que o sistema pode processar e gerar durante a tarefa, somando entrada e saída.
- Tokens: Pedaços de texto, entre palavras e partes de palavras, que o modelo lê e produz. É a unidade de custo.
- Latência: Tempo entre começar a tarefa e receber a resposta.
- Latência derivada: Valor de tempo obtido de uma comparação publicada, e não medido diretamente no ambiente descrito.
- Quadro compartilhado: Espaço onde os agentes escrevem e leem resultados parciais, a forma como o time se comunica.
- Pi: Ambiente onde os agentes do experimento rodam.
- Legion: Quadro pelo qual as instâncias em paralelo trocam o que escreveram.
- Instância em paralelo: Cada cópia do modelo rodando ao mesmo tempo, separada das demais, mas lendo o mesmo quadro.
- Registro sequencial: Sequência de etapas dentro de uma única conversa, uma depois da outra, sem trabalho simultâneo.
- Orquestrador: Componente que distribui tarefas entre agentes e escolhe a resposta final. Não havia um no experimento.
- Rastro de execução: Caminho registrado que mostra como a resposta foi produzida, sem provar que ela está certa.
- Tarefa reversível: Trabalho que você desfaz sem prejuízo, o tipo certo para testar uma rotina nova.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Para onde ir depois

- Abra a ficha oficial do SmolSwarm-9B em huggingface.co/HuggingFaceSwarms/SmolSwarm-9B e leia os resultados no domínio em que eles foram medidos, separando o ambiente de execução das tarefas de avaliação.
- Rode hoje a rotina dos três papéis na tarefa chata que sua IA sempre entrega mal feita, e guarde o rastro.
- Monte um critério fixo antes de medir: Defina o que conta como acerto, como você mede tempo e o que entra no custo, e use o mesmo critério nas duas configurações.
- Repita o teste em pelo menos três tarefas da mesma classe, uma de texto, uma de análise e uma com passos encadeados, para ver se o ganho se sustenta fora do exemplo único.
- Escreva os seus números ao lado dos publicados e decida com o que você mediu, não com a manchete.
- Volte à ficha do modelo quando sair resultado em domínio mais próximo do seu trabalho, e confira se a comparação manteve o mesmo orçamento total de tokens.
- Se a rotina ganhar no seu teste, leve o revisor para onde há consequence: código antes do merge, número antes da apresentação, texto antes do cliente, sempre com verificação humana final.

Fonte: <https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B>

## Além do vídeo

- A frase do anúncio de que o time trabalha mais rápido, melhor e com mais eficiência que modelos sozinhos ou votação ficou de fora da fala; o vídeo apresentou apenas a comparação numérica do AoPS-400.
- A informação de que a métrica Team@4 não é voto da maioria nem resposta escolhida pelo sistema estava na correção, mas não entrou na fala; virou item da seção de números e dos cuidados.
- A colaboração em times de agentes num quadro compartilhado aparece desdobrada na apostila e dita de forma corrida no vídeo, sem números na tela.
- A ressalva de que o modelo acabou de sair apareceu no vídeo como fala de limite e não como instrução de uso; a apostila transformou em regra de leitura de anúncio.
- O requisito de hardware mais leve sugerido por um modelo de 9 bilhões de parâmetros entrou só como explicação de conceito, porque o vídeo não falou de custo de rodar o modelo.
- O contraste entre o Pi como ambiente e os benchmarks como prova foi explicitado em parágrafo próprio na apostila, e no vídeo coube numa única frase.
- A explicação do que é orçamento de tokens e por que mantê-lo igual legitima a comparação não foi dita no vídeo.
- A observação de que tarefas de matemática têm resposta verificável, o que favorece revisão cruzada, ficou só na apostila.
- A definição de orquestrador e a importância de não haver um no experimento foram ampliadas na apostila.
