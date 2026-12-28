# DeepSeek afirma servir mais de 100 trilhões de tokens por dia

_2026-12-28 · noticia_

A DeepSeek publicou um paper técnico sobre o 3FS, o sistema de arquivos distribuído que ela mesma construiu para a própria infraestrutura de IA, e nesse documento estão números que a empresa quase nunca mostra: mais de 100 trilhões de tokens servidos por dia, cerca de 1 exbibyte de dados guardados e um cluster de 300 servidores de SSD só para o cache de contexto. Esta apostila explica o que é o 3FS, como o cache de contexto funciona, por que contexto longo virou carga normal e o que o paper diz, e o que ele não diz, sobre custo. Depois de ler, você sabe interpretar os números autorreportados de infraestrutura de um modelo, entende onde o armazenamento pesa no atendimento de agentes com histórico longo e tem um teste concreto para rodar hoje e descobrir a sua própria margem de economia entre modelos. Você também encontra o endereço do código aberto, na branch vnext e sob licença MIT, para estudar a arquitetura em vez de depender de fornecedor fechado.

## O fato

A DeepSeek publicou um paper técnico sobre o 3FS, o Fire-Flyer File System, o sistema de arquivos distribuído que ela construiu para sustentar a própria infraestrutura de IA. O documento descreve a evolução do sistema e, no caminho, revela números que a empresa raramente divulga: mais de 100 trilhões de tokens servidos por dia e cerca de 1 exbibyte de dados armazenados.

É o primeiro registro público da escala real de operação de uma das empresas mais baratas do mercado de acesso a modelos, numa área em que métricas assim são tratadas como segredo industrial. O volume aparece junto de detalhes do cluster dedicado ao cache de contexto: 300 servidores com SSD, cerca de 100 pebibytes guardados e leitura de pico de 10,8 tebibytes por segundo.

Uma distinção que muda a leitura desde o começo: isto é um paper de engenharia escrito pela própria DeepSeek para documentar o 3FS. Quem mede, reporta e assina é a empresa que opera a infraestrutura, sem um terceiro avaliando os números. E o sistema é aberto: o código do 3FS está publicado desde fevereiro de 2025, e o documento está na branch vnext do repositório.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## Por que isso importa

Quem contrata um modelo de IA pelo preço do token raramente vê a conta inteira. O preço final carrega GPUs, energia, rede e, sobretudo, a velocidade com que os dados chegam até a GPU. Um acelerador parado esperando dados é dinheiro queimado, e é exatamente esse gargalo que um sistema de arquivos distribuído de alta largura de banda tenta resolver.

O termo técnico aqui é vazão, ou throughput: a quantidade de dados que o armazenamento consegue entregar por segundo. Modelos de linguagem não pedem dados em pedaços pequenos e aleatórios; eles leiam grandes blocos sequenciais de treinamento e, no atendimento, relêem contextos enormes que já foram calculados. Um disco comum, feito para arquivos de escritório, estrangula esse padrão de acesso muito antes de a GPU terminar a conta.

Por isso a escala de infraestrutura é uma pista econômica.

Para quem trabalha com IA no Brasil, o efeito é duplo: você entende melhor o que faz o preço de um modelo subir quando a conversa fica longa, e ganha acesso a um sistema aberto que resolve esse mesmo problema em escala.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## O que é o 3FS

O 3FS, Fire-Flyer File System, é o sistema de arquivos distribuído da DeepSeek, descrito no próprio paper como um sistema de arquivos de alta largura de banda feito para infraestrutura de IA. Distribuído significa que os dados não ficam num servidor: ficam espalhados por muitas máquinas que se coordenam para parecer, de fora, um único grande armazenamento.

Ele é a prateleira onde ficam os dados de treino, de ajuste fino e de atendimento. Antes de o modelo responder qualquer coisa, alguém precisou colocar ali os conjuntos de dados do treinamento, os arquivos do fine-tuning e, no momento do uso, a memória do contexto já calculado de cada conversa. O paper não trata do modelo: trata da camada que alimenta o modelo.

Um sistema de arquivos comum foi feito para arquivos que mudam pouco e são lidos aos pedaços. Um pipeline de IA faz o contrário: escreve blocos gigantes de uma vez, durante dias, e depois lê os mesmos blocos por milhares de máquinas ao mesmo tempo. Sem uma camada de armazenamento desenhada para esse padrão, a fazenda de GPUs passa boa parte do tempo ociosa esperando dados.

É também por isso que o volume armazenado importa tanto quanto a velocidade. O 3FS carrega cerca de 1 exbibyte de dados, espalhado pela infraestrutura inteira, e não numa máquina só. Armazenar é metade do problema; entregar esse dado depressa, para muitas GPUs simultâneas, é a outra metade.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## Mais de 100 trilhões de tokens por dia

O número central do documento é este: A DeepSeek afirma servir mais de 100 trilhões de tokens por dia. Token é cada pedacinho de texto que o modelo lê ou escreve, uma palavra, parte dela ou um sinal de pontuação. Todo texto que entra e sai de um modelo passa por ali, então o token é a unidade natural para medir carga.

É a quantidade de tokens que a DeepSeek declara processar por dia na operação inteira.

E o número não vem com a instrução de uso que a gente gostaria de ter: o documento não diz se é média diária, pico ou um total acumulado convertido em média, nem especifica a janela de medição. Tratado como escala aproximada de operação, ele é informativo; tratado como indicador de eficiência ou comparação com outra empresa, ele não sustenta a comparação.

Mesmo assim, o valor marca época. Startups de IA desse porte costumam guardar métricas operacionais como segredo industrial, e aqui uma delas escreveu a própria escala num documento técnico aberto, que qualquer pessoa pode baixar e ler.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## Contexto longo deixou de ser exceção

Contexto é o texto inteiro que o modelo recebe de uma vez: a conversa acumulada, os documentos anexados, as instruções do sistema, tudo. Cada chamada de inferência carrega um contexto, e o tamanho desse contexto decide quanta memória e quanta leitura de armazenamento aquela chamada exige.

O paper mostra como a carga mudou. Pelo menos metade das requisições já passa de 9 mil tokens. Mais de 10% passam de 150 mil tokens. E há chamadas que chegam a 1 milhão de tokens. Traduzindo para o dia a dia de quem constrói: mais de uma em cada dez chamadas reais da DeepSeek opera numa faixa que um chat simples nunca atingiria.

Isso aconteceu porque agentes e aplicações com histórico longo saíram da demonstração e entraram em produção. Um agente que relê a própria conversa a cada passo, ou que injeta dezenas de documentos numa única chamada, faz o contexto crescer e nunca volta ao tamanho de uma pergunta curta. Ele deixou de ser exceção e virou carga normal.

É essa carga que pesa no armazenamento. Contexto longo é um problema de levar, depressa e repetidas vezes, blocos grandes de dados até o acelerador, além de ocupar a memória da GPU. Um sistema projetado para conversa curta de alguns milhares de tokens simplesmente não dá conta desse novo perfil sem virar gargalo.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## O cache de contexto e os 300 servidores de SSD

Toda vez que o modelo lê um contexto, ele faz o trabalho de entender aqueles tokens antes de gerar a resposta. O resultado desse trabalho é o cache de contexto, o KV Cache, a memória do que já foi calculado. Guardar esse cache evita recalcular a mesma conversa a cada nova mensagem, o que gera boa parte da economia de quem atende milhões de chamadas.

Para guardar esse cache, a DeepSeek mantém uma instância dedicada do 3FS, apenas com SSD, o disco de estado sólido. São 300 servidores que abrigam cerca de 100 pebibytes de cache de contexto dos modelos em produção. É a infraestrutura que atende o que está no ar, não um cluster para um experimento específico.

A vazão desse cluster é o dado mais revelador. A leitura de pico chega a 10,8 tebibytes por segundo, com média de 6,3 tebibytes por segundo. Para referência, isso equivale a entregar, em média, o conteúdo de milhares de filmes por segundo, todo dia, para os aceleradores que respondem às chamadas.

A desproporção entre o número de máquinas e a vazão chama atenção: 300 servidores sustentando esse volume de leitura é uma densidade de operação alta para um grupo relativamente pequeno de máquinas. Daqui vem uma leitura nossa, e não um número do paper: o ganho parece depender menos da quantidade de hardware e mais de como o 3FS distribui e paraleliza o acesso a esse hardware.

O outro lado dessa leitura é o mais útil para quem planeja infraestrutura: se uma empresa que domina a engenharia do armazenamento precisa de um cluster dedicado só para o cache de contexto, contexto longo continua caro de servir. O número alto de servidores é o preço real de manter histórico longo no ar.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## Os números

Cada valor abaixo é declarado pela DeepSeek no paper do 3FS. O que está escrito ao lado é o que ele significa e o que ele não permite concluir.

- Tokens servidos por dia: Mais de 100 trilhões. É o volume que a empresa declara atender diariamente na operação inteira. Não indica média, pico nem a janela de medição, e não pode ser comparado a números de concorrentes.
- Dados armazenados: Cerca de 1 exbibyte, o equivalente a 1,15 milhão de terabytes. É o volume total espalhado por várias instâncias do 3FS na infraestrutura de computação da empresa; cerca de 100 pebibytes desse total são cache de contexto.
- Requisições com contexto acima de 150.000 tokens: mais de 10%. A base é o total de requisições de inferência atendidas pela empresa, não o total de tokens.
- Requisições com contexto acima de 9 mil tokens: pelo menos metade. É o retrato da chamada típica, muito mais longa do que uma pergunta de chat.
- Contexto máximo observado: Algumas requisições chegam a 1 milhão de tokens. São casos extremos, não a média.
- Servidores no cluster dedicado: 300, equipados com SSD. É a instância exclusiva do 3FS que guarda o cache de contexto dos modelos em produção.
- Cache de contexto armazenado: Cerca de 100 pebibytes dentro do cluster dedicado.
- Leitura de pico do cluster: 10,8 tebibytes por segundo, observada num dia de atendimento.
- Leitura média do cluster: 6,3 tebibytes por segundo. Comparada ao pico, mostra a variação de carga ao longo do dia.
- Taxa de acerto do cache de contexto: Média acima de 95%. É o percentual de chamadas que encontraram o contexto já calculado, em vez de recalcular.
- Ganho reportado ao subir a taxa de acerto de 95% para 99%: corte de cerca de 57% no custo do usuário. Vale para o modelo de atendimento descrito no paper, não para qualquer aplicação.
- Abertura do código: Fevereiro de 2025, com a atualização atual publicada na branch vnext, sob licença MIT.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## O que está aberto e onde consultar

O código do 3FS está aberto desde fevereiro de 2025. O documento recém-divulgado é a atualização técnica do sistema, e a versão atual circula pela branch vnext, sob licença MIT, uma das licenças mais permissivas do código aberto, que permite estudar, modificar e usar o código inclusive em produto comercial.

A atualização traz dois itens que interessam a quem monta infraestrutura de IA: erasure coding, técnica que protege os dados espalhando blocos de recuperação entre as máquinas, em vez de simplesmente duplicar cada arquivo, e um cliente dedicado para o cache de contexto, o acesso otimizado à memória de contexto que o modelo relê a cada chamada.

Para um time que precisa de armazenamento rápido em treinamento, ajuste fino ou busca com contexto longo, isso é uma porta aberta: dá para estudar e usar a mesma arquitetura sem depender de um fornecedor fechado, e dá para comparar o seu desenho de armazenamento com o de quem atende 100 trilhões de tokens por dia.

O repositório é também onde está o paper. Os endereços abaixo são a fonte primária de todos os números desta apostila.

```
https://github.com/deepseek-ai/3FS
https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf
```

Fonte: <https://github.com/deepseek-ai/3FS>

## O que o documento diz sobre custo

Sobre dinheiro, o paper é específico e limitado. Ele afirma que subir a taxa de acerto do cache de contexto de 95% para 99% corta cerca de 57% do custo do usuário, e informa que a taxa média fica acima de 95%. É a única relação de custo que aparece no documento.

O mecanismo por trás desse número faz sentido. Quando o cache acerta, o modelo aproveita o contexto já calculado e gasta menos trabalho para responder a mesma conversa. Quando erra, o sistema recalcula tudo. Por isso cada ponto percentual de acerto vira economia: os 4 pontos entre 95% e 99% significam uma fatia grande de chamadas que deixam de refazer serviço.

O que não vem no documento é o que a maioria gostaria de ver: não há preço de API, não há custo por token e não há custo de operação do cluster. A planilha de preço final não está ali.

Então o uso correto desses números é como pista, não como tabela. Eles mostram onde a engenharia gera economia e explicam por que uma empresa pode cobrar menos mantendo a margem. Eles não provam, sozinhos, que preço baixo seja consequência exclusiva dessa eficiência.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## O que muda para você

Há três consequências práticas. A primeira: existe agora um sistema aberto, com paper e código na branch vnext, que resolve o armazenamento de alta vazão para treino, ajuste e contexto longo. Quem constrói pipeline de dados de IA pode estudar essa arquitetura em vez de reconstruir a mesma roda sobre armazenamento genérico de nuvem. A segunda: mais de 10% das requisições reais acima de 150 mil tokens confirma em números o que já aparecia em produto, agentes com histórico longo e aplicações que injetam muitos documentos são parte relevante da carga, e não curiosidade de laboratório. A terceira: contexto longo continua caro de servir, mesmo para quem domina a engenharia por trás dele.

Imagine que você mantém um assistente interno que responde perguntas sobre documentos da empresa. Em uma semana típica, quase todas as chamadas passam de 9 mil tokens, e uma parte delas arrasta dezenas de páginas de contexto junto com o histórico. Agora compare com o retrato da DeepSeek: é a mesma faixa de carga, só que em escala de milhões de chamadas. O que muda é o peso, a sua carga pequena, multiplicada pelo número de usuários e repetida a cada turno da conversa, deixa de caber no padrão de armazenamento que você escolheu por padrão.

Exemplo: Uma equipe que usa modelo caro para tarefas simples de resumo e classificação descobre, testando, que o modelo mais barato entrega qualidade equivalente na maior parte dos casos. A economia real aparece quando ela mantém o modelo caro apenas para as chamadas de contexto longo, exatamente as que exigem mais memória e mais vazão de armazenamento. O mesmo raciocínio que faz o cache de contexto de 300 servidores valer a pena para a DeepSeek faz a escolha de modelo valer a pena para você.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## O que fazer hoje

Nenhum dos passos abaixo depende de autorização de fornecedor nem de dado sensível. São duas horas de trabalho e o resultado é um número seu.

1. Abra o repositório https://github.com/deepseek-ai/3FS e leia o documento docs/3fs_paper.pdf na branch vnext. Resultado esperado: você tem em mãos a fonte primária dos números, em vez do resumo que circulou na imprensa, e consegue dizer o que o documento realmente afirma.
2. Liste as chamadas que a sua aplicação faz hoje e separe as de contexto longo das curtas. Resultado esperado: você sabe qual fatia da sua carga está na faixa acima de 150 mil tokens e qual está abaixo de 9 mil, são elas que mandam no seu custo.
3. Escolha uma tarefa que você já roda no modelo caro e repita exatamente a mesma tarefa no modelo mais barato, usando dado que não seja sensível. Resultado esperado: duas respostas sobre o mesmo caso real, geradas no mesmo dia, para comparar lado a lado.
4. Compare qualidade e tempo de entrega das duas execuções. Resultado esperado: você decide, com o seu critério, se o resultado no modelo barato cola no do caro. Se colar, você acabou de encontrar a sua margem de economia.
5. Anote quantos tokens tem o contexto típico das suas chamadas mais frequentes. Resultado esperado: um número de referência próprio, que serve para estimar custo antes de crescer e para negociar com qualquer fornecedor.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## O que conferir antes de confiar

Estes números são autorreportados. São sólidos como descrição da operação de uma empresa e frágeis como termo de comparação, e a diferença entre os dois usos é o que separa uma boa decisão de um erro de orçamento.

Duas frases que circulam por aí precisam de cuidado. A de que os 100 trilhões de tokens somam treinamento, inferência e processamento de dados é afirmação do paper, que fala em tokens processados. A de que o ganho vem de como o 3FS distribui o acesso, e não só da quantidade de hardware, é análise de quem comentou a notícia, útil como hipótese, imprópria como fato.

- Quem mede, reporta e assina é a DeepSeek, sem auditoria independente. Trate como declaração da empresa, não como resultado de benchmark externo.
- O paper não diz se "mais de 100 trilhões de tokens por dia" é média, pico ou acumulado, nem qual janela de medição gerou o valor. Sem isso, o número não sustenta comparação com outra empresa.
- Não está detalhado se o 1 exbibyte inclui dados de treinamento histórico, cache de inferência ou as duas coisas misturadas.
- Não há preço de API, custo por token nem custo de operação do cluster no documento. A ligação entre essa eficiência de infraestrutura e o preço cobrado no mercado é inferência plausível; o apoio concreto que existe no paper é o cache de contexto em SSD, com acerto médio acima de 95%, apresentado como o que reduz o custo do usuário.
- O resultado de 57% vale para o caso específico de levar a taxa de acerto de 95% a 99% no atendimento descrito. Não generalize para a sua aplicação sem medir a sua taxa de acerto.
- Confira as unidades: Exbibyte, pebibyte e tebibyte por segundo são unidades binárias, maiores que exabyte, petabyte e terabit por segundo usados por fornecedores de nuvem. Comparar as duas famílias sem converter infla ou encolhe o volume.
- O repositório github.com/deepseek-ai/3FS existe e é onde está o paper, em docs/3fs_paper.pdf na branch vnext. Antes de discutir os números, leia a fonte.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## Glossário

- Token: Cada pedacinho de texto que o modelo lê ou escreve, uma palavra, parte de uma palavra ou um sinal de pontuação. É a unidade de cobrança e de medida de carga.
- Inferência: O ato de o modelo responder a uma chamada, gerando texto a partir do contexto recebido. É o "uso" do modelo, em oposição ao treinamento.
- Treinamento e ajuste fino: Etapas em que o modelo aprende ou é afinado com conjuntos de dados. O ajuste fino parte de um modelo já treinado.
- Contexto: O texto inteiro que o modelo recebe de uma vez em cada chamada, somando conversa, documentos e instruções.
- Cache de contexto (KV Cache): A memória do trabalho já feito sobre o contexto. Guardada, evita recalcular a mesma conversa a cada nova mensagem.
- Taxa de acerto do cache: O percentual de chamadas que encontram o contexto já calculado, em vez de precisar refazê-lo.
- Sistema de arquivos distribuído: Armazenamento espalhado por várias máquinas que se coordenam para funcionar como um só, com acesso paralelo.
- SSD: Disco de estado sólido, mídia de armazenamento sem partes móveis, muito mais rápida que o disco mecânico para leitura aleatória.
- Vazão (throughput): Quanto de dados o sistema entrega por segundo. No paper, medida em tebibytes por segundo.
- Tebibyte por segundo (TiB/s): Unidade binária de vazão.
- Erasure coding: Técnica de proteção de dados que espalha blocos de recuperação entre as máquinas, em vez de duplicar cada arquivo inteiro.
- Código aberto e licença MIT: Software cujo código-fonte é público; a licença MIT permite usar, modificar e distribuir inclusive em produto comercial, com poucas obrigações.
- Branch vnext: A ramificação do repositório do 3FS onde está a versão atual do sistema e o documento técnico.
- RAG: Padrão em que o sistema busca documentos externos e injeta o conteúdo no contexto antes de o modelo responder.
- Agente: Aplicação que encadeia várias chamadas de modelo, mantendo histórico longo e executando tarefas em etapas.
- Benchmark: Avaliação comparativa feita por terceiros, com método publicado, diferente de número autorreportado.

Fonte: <https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>

## Para onde ir depois

Depois de entender a escala, o próximo passo é sair do número e entrar no sistema, e depois aplicar a lição no seu próprio orçamento de IA.

- Leia o paper completo em https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf, incluindo as figuras de vazão e comportamento do cluster, que os resumos da notícia não reproduzem.
- Percorra a branch vnext do repositório e estude o cliente dedicado de cache de contexto e a implementação de erasure coding, as duas partes que a atualização técnica destaca.
- Aplique o teste de troca de modelo: Uma tarefa real, no caro e no barato, com dado não sensível, comparando qualidade e tempo de entrega.
- Meça a taxa de acerto e o tamanho de contexto das suas próprias chamadas antes de prometer economia em plano ou relatório; os números do paper são autorreportados, sem auditoria externa.
- Acompanhe as próximas atualizações do repositório: o documento é a evolução de um sistema aberto, e mudanças na branch vnext alteram os números que você citou em reunião.

Fonte: <https://github.com/deepseek-ai/3FS>

## Além do vídeo

- A comparação de escala com a infraestrutura de outras empresas de modelos, como OpenAI e Anthropic: o paper não traz esse paralelo, então não há base para nenhuma tabela comparativa.
- A classificação da divulgação como um raro vislumbre da escala real dos serviços da empresa, feita pela imprensa que repercutiu o documento.
- A discussão sobre se o 1 exbibyte armazenado reúne dados de treinamento histórico, cache de inferência ou os dois misturados, ponto aberto no próprio documento.
- As figuras originais de paper de infraestrutura, como curvas de vazão por nó e distribuição de latência, que não aparecem entre os números confirmados desta edição.
