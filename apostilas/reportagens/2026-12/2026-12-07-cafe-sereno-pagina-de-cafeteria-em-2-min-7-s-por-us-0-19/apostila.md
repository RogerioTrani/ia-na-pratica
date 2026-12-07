# Café Sereno: página de cafeteria em 2 min 7 s por US$ 0,19

_2026-12-07 · reportagem_

Esta apostila explica o Amazon Ergo, modelo aberto da Amazon disponível no Bedrock, da AWS, e mostra como ler seus números de preço, desempenho e qualidade. Você vai entender o que significam pesos abertos, parâmetros ativos e tokens de saída, e por que um preço por token baixo não basta para dizer o custo de uma tarefa. Também vai ver como foram feitos os dois testes com apps pequenos, com as notas e os gastos registrados. Ao final, você consegue montar o seu próprio teste e medir o custo real da sua tarefa antes de trocar de modelo.

## O fato

A Amazon lançou o Ergo em 1º de dezembro de 2026, com pesos abertos. Pesos são os números que o modelo usa para responder, e pesos abertos significam que qualquer pessoa pode baixá-los, estudá-los e usá-los dentro de certas regras. A Amazon publica o modelo pela Amazon Frontier Model Research (FMR), na plataforma Hugging Face.

O Ergo também está disponível no Amazon Bedrock, o serviço da AWS para rodar modelos de IA na nuvem. A empresa diz que ele foi feito para programação e para agentes, ou seja, sistemas que executam tarefas em várias etapas, como criar arquivos, rodar comandos e testar o próprio trabalho.

Fonte: <https://huggingface.co/Amazon-FMR/Ergo>

## Por que isso importa

Existem dois jeitos de usar um modelo de linguagem. No primeiro, você paga por uso a uma empresa que mantém o modelo em seus servidores. No segundo, você recebe os pesos e roda o modelo na sua própria máquina ou na sua nuvem. Um modelo aberto muda a conta: você pode escolher onde rodar, ajustar o modelo ao seu caso e reduzir a dependência de um único fornecedor.

Modelo aberto não significa modelo leve. O Ergo tem arquivos de pesos de centenas de gigabytes, por isso ele é um caso de uso de nuvem, e não de computador pessoal. O que o torna interessante é a combinação de peso aberto, nuvem gerenciada e preço por token menor que o de modelos fechados de ponta.

## O que é o Ergo

O Ergo tem 1,1 trilhão de parâmetros no total, mas usa 55 bilhões por token. Parâmetros são os valores internos que o modelo aprendeu. Em um modelo do tipo mistura de especialistas (mixture-of-experts), cada camada tem vários blocos especializados e o modelo ativa apenas alguns deles a cada token. Por isso o total de parâmetros pode ser muito maior que a parte que trabalha em cada passo. No caso do Ergo, são 256 especialistas por camada, com 8 ativos por token, mais 1 compartilhado. Os 55 bilhões ativos correspondem a cerca de 5% do modelo.

A janela de contexto é de 1 milhão de tokens (1.048.576), ou seja, a quantidade de texto que o modelo consegue considerar de uma vez. O limite de saída é de 128 mil tokens (131.072). O Ergo trabalha só com texto: não lê imagens, capturas de tela nem diagramas nesta versão. A data de corte do conhecimento é junho de 2026.

Na prática, isso quer dizer que ele aceita projetos grandes e tarefas longas, mas você não deve mandar a ele uma imagem de interface e esperar que ele a interprete.

Fonte: <https://huggingface.co/Amazon-FMR/Ergo>

## Preço: barato, mas não o mais barato

![Custo de 1 milhão de tokens de saída: Ergo US$ 3 e Opus 5.5 US$ 20.](figuras/04-preco-barato-mas-nao-o-mais-barato.png)

_Custo de 1 milhão de tokens de saída: Ergo US$ 3 e Opus 5.5 US$ 20._

No Bedrock, o Ergo custa US$ 1 por milhão de tokens de entrada, US$ 0,03 por milhão de tokens de entrada em cache e US$ 3 por milhão de tokens de saída. Token é um pedaço de texto, algo como uma palavra ou parte de uma palavra. Entrada é o que você envia ao modelo; saída é o que ele devolve. A saída costuma custar mais, porque é gerada passo a passo.

O Opus 5.5 aparece com US$ 4 na entrada e US$ 20 na saída, por milhão de tokens. Exemplo: para gerar 1 milhão de tokens de saída, o Ergo custa US$ 3 e o Opus 5.5 custa US$ 20. A diferença é de 6,7 vezes na saída. Ainda assim, o GPT-5.6 Luna, da OpenAI, aparece com preço menor que o do Ergo. O Ergo é barato, mas não é o mais barato da comparação.

Fonte: <https://huggingface.co/Amazon-FMR/Ergo>

## Os números do fabricante

![Terminal-Bench 4.0 nos números da Amazon: Ergo 46,2% e Opus 5.5 com 65,2%.](figuras/05-os-numeros-do-fabricante.png)

_Terminal-Bench 4.0 nos números da Amazon: Ergo 46,2% e Opus 5.5 com 65,2%._

Benchmark é um teste padronizado que mede um tipo de tarefa. Os números de benchmark publicados pela Amazon vêm da própria empresa. No DeepSWE, que avalia tarefas de engenharia de software, o Ergo marca 74,2%. Nos números divulgados, o Opus 5.5 aparece com 71,3 nesse mesmo teste. No Terminal-Bench 4.0, que avalia uso de terminal em tarefas agênticas, o Ergo marca 46,2%, e o Opus 5.5 aparece com 65,2.

O recorte precisa de atenção. Na mesma tabela da Amazon, o Kimi K3.1 Pro tem 77,9 no DeepSWE e 63,3 no Terminal-Bench 4.0. Entre os modelos abertos comparados nessa tabela, o Kimi aparece na frente em 8 das 12 linhas. O Ergo aparece na frente em linhas como AI SWE interno da Amazon (65,4 contra 58,6 do Kimi) e FrontierSWE v2 (31,5 contra 29,3). A Amazon diz ser a primeira entre os modelos abertos dos Estados Unidos, mas essa posição depende do grupo de modelos escolhido para a comparação.

Ao ler qualquer tabela desse tipo, pergunte: qual teste é esse, quem o rodou, contra quais modelos e em qual versão. Um resultado vale só para o teste e para a comparação em que foi medido.

Fonte: <https://huggingface.co/Amazon-FMR/Ergo>

## Velocidade: duas medições

A Amazon informa que o Ergo gera mais de 400 tokens de saída por segundo no Bedrock. Essa é a velocidade que a própria empresa anuncia. A Artificial Analysis, empresa independente que mede modelos de fora, registra 331 tokens de saída por segundo na página do modelo, com tempo até a primeira resposta de 15,32 segundos.

Em outra condição de medição, a mesma Artificial Analysis registrou 164 tokens por segundo, menos da metade do anunciado. Velocidade depende de carga do servidor, da região, do tamanho da resposta e de como cada medidor conta o tempo. Por isso, o número que importa para você é o que você mesmo mede com a sua tarefa.

Fonte: <https://artificialanalysis.ai/models/amazon-ergo>

## O índice de inteligência

O Artificial Analysis Intelligence Index é uma nota única que resume o desempenho de um modelo em várias avaliações. Na versão 5.0.2, ele combina 9 avaliações, entre elas AA-Briefcase v1.1, AutomationBench-AA, Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Omniscience v1.1, GDP.pdf, HLE-Diamond, CritPt v2 (Hard Subset) e Terminal-Bench-Science 0.1. Uma nota resumida ajuda a comparar, mas esconde qual avaliação puxou o resultado para cima ou para baixo.

O Ergo marca 38 nesse índice e fica em 2º lugar entre os modelos abertos grandes (mais de 150 bilhões de parâmetros). A mediana desse grupo é 24. A mesma página mostra que o modelo gastou 171 milhões de tokens de saída para rodar o índice, contra uma mediana de 106 milhões. Ou seja, ele responde com muito texto.

Fonte: <https://artificialanalysis.ai/models/amazon-ergo>

## Como foi o teste

O teste rodou o Ergo dentro do OpenCode Desktop, com o modelo escolhido pelo Bedrock, no esforço de raciocínio padrão (Default) do app. Cada app foi pedido em um único arquivo. A régua de avaliação foi definida antes de rodar, e o operador não mexeu em nada depois do pedido inicial. O objetivo era ver o que o modelo entrega sozinho em tarefas pequenas.

Duas rodadas por app foram feitas. Isso é pouco para falar em média. Os resultados valem para estes dois apps, nesta variante, e não para um projeto grande.

## Teste 1: Racha-conta

O primeiro app é o Racha-conta. Ele registra quem pagou quanto e mostra o total, a parte de cada pessoa e quem deve transferir para quem. Tudo precisa continuar certo depois de recarregar a página. Como há centavos e estado guardado, o resultado pode ser conferido por script, o que torna a régua objetiva.

O agente criou o arquivo, abriu o navegador dentro do app e testou o próprio resultado. A régua tinha 10 critérios: total, divisão, transferências, centavos, recarregar, limpar e recusar valor negativo. A primeira rodada levou 1 min 26 s e custou US$ 0,14, com nota 10/10. A segunda levou 2 min 16 s e também deu 10/10.

## Teste 2: Café Sereno

O segundo app é o Café Sereno, uma página de cafeteria em um único arquivo, com cardápio, horário, endereço e rodapé. O pedido exigia que a página ficasse bonita no celular e no computador. Como beleza não tem gabarito, a régua de design mede 5 critérios de 0 a 2 pontos cada.

A entrega foi feita em 2 min 7 s, por US$ 0,19, com 6 de 6 no gabarito de funcionalidade: o botão leva ao cardápio. Na régua de design, a nota foi 7/10 nas duas rodadas. Hierarquia recebeu 2. No celular, perdeu 1 ponto, porque 17 dos 58 textos ficaram abaixo de 14 px. Contraste recebeu 2, pois os 50 textos medidos passaram, mas 10 textos sobre degradê não puderam ser medidos. Consistência recebeu 0, com 20 cores e 5 raios de borda diferentes, enquanto o limite da régua era 8 cores e 3 raios. Acabamento recebeu 2.

O resumo do próprio agente diz que ele testou acessibilidade e várias larguras de tela. Essa é uma afirmação dele. A régua de design não mede acessibilidade, então esse ponto não entra na nota.

## Os números do teste

- Racha-conta, 10/10: passou em todos os 10 critérios da régua. Significa que o comportamento conferido por script estava correto.
- Racha-conta, 1 min 26 s e 2 min 16 s: tempo total de cada rodada, do pedido até o teste do próprio agente.
- Racha-conta, US$ 0,14: custo de uma rodada. Não é custo mensal nem custo de um projeto.
- Café Sereno, 6/6: passou em todos os itens de funcionalidade do gabarito.
- Café Sereno, 7/10 no design: nota da régua de design, com perda de pontos em consistência e no celular.
- Café Sereno, 2 min 7 s e US$ 0,19: tempo e custo de uma rodada.
- Os dois apps juntos, US$ 0,33: soma dos custos de uma rodada de cada um, sem intervenção humana durante a execução.
- Ergo no índice: 171 milhões de tokens de saída contra mediana de 106 milhões. Mostra que o custo por tarefa depende do quanto o modelo escreve.

## O que muda para você

Imagine que você mantém um assistente de atendimento que gera 1 milhão de tokens de saída por dia. Pelo preço de tabela, isso custaria US$ 3 por dia no Ergo e US$ 20 no Opus 5.5. A conta parece simples, mas ela só vale se o Ergo resolver o mesmo problema com a mesma qualidade e com o mesmo número de tentativas.

Se o modelo escreve mais tokens para chegar ao mesmo resultado, o custo por tarefa sobe, mesmo com preço por token menor. Por isso, antes de trocar um modelo caro por um barato, rode a sua tarefa real nos dois, conte os tokens de entrada e saída de cada um e compare o custo por tarefa aprovada.

## O que fazer hoje

![Os primeiros passos: abrir o OpenCode, escolher o Ergo, manter o Default e descrever a tar](figuras/13-o-que-fazer-hoje.png)

_Os primeiros passos: abrir o OpenCode, escolher o Ergo, manter o Default e descrever a tar_

1. Abra o OpenCode Desktop. Resultado esperado: o app abre com a área de conversa disponível.
2. Escolha o Ergo pelo Bedrock como modelo, sem trocar outras opções. Resultado esperado: o app mostra o Ergo como modelo ativo da sessão.
3. Mantenha o esforço de raciocínio padrão (Default). Resultado esperado: a configuração fica igual à da execução que os testes mostraram.
4. Descreva uma tarefa pequena e concreta, com regras claras e critérios de aceite. Resultado esperado: o modelo cria os arquivos pedidos e começa a trabalhar sem perguntas fora do escopo.
5. Peça que ele teste o próprio resultado. Resultado esperado: o agente executa os testes e informa o que passou e o que falhou.
6. Confira o resultado com uma régua escrita antes de rodar, com itens verificáveis. Resultado esperado: você sabe quais critérios passaram e quais falharam, sem depender do texto do modelo.
7. Anote o tempo e o custo da rodada e o número de tokens de saída. Resultado esperado: você tem o custo por tarefa, não só o preço por token.

## O que conferir

Os números de benchmark são do fabricante. Tratam-se de resultados de testes específicos, em comparações específicas. Um teste vencido não prova que o modelo vence em outras tarefas. Confira sempre o nome do teste, a versão e os modelos comparados.

Velocidade e custo variam por medição. A Amazon fala em mais de 400 tokens por segundo; a Artificial Analysis registrou 331 na página do modelo e 164 em outra condição. Meça na sua própria rede e com a sua tarefa.

Preço por token não é custo por tarefa. O Ergo gera muitos tokens de saída, segundo a própria medição independente. Um modelo com preço menor pode sair mais caro se precisar de mais tentativas ou de mais texto.

O Ergo erra com confiança. A própria documentação alerta que ele pode produzir código que parece certo e falha. Revise as mudanças antes de integrar, principalmente em sistemas de produção, e deixe o agente rodar e verificar os próprios testes.

A precisão na primeira tentativa, segundo a documentação, fica atrás dos modelos fechados mais fortes. Para tarefas longas, use testes automáticos.

Os dois apps são pequenos e as rodadas são poucas. A régua de design foi definida pelo teste e não é um padrão externo. Não compare essas notas com as de outros modelos que não foram rodados nas mesmas condições.

Viés: a documentação diz que o modelo pode refletir vieses de dados de treino e ter desempenho desigual entre linguagens, frameworks e domínios menos representados. Teste com seus usuários e suas tarefas antes de colocar em produção.

Segurança: a Amazon diz que, no Bedrock, não guarda prompts nem saídas e não usa esses dados para treinar. Ainda assim, quem ajusta ou hospeda o próprio modelo é responsável pela proteção dos seus dados e pelos controles de execução.

Fonte: <https://huggingface.co/Amazon-FMR/Ergo>

## Glossário

- Token: pedaço de texto que o modelo lê ou gera, como uma palavra ou parte dela. O preço é cobrado por milhão de tokens.
- Token de saída: token gerado pelo modelo como resposta. Costuma custar mais que o de entrada.
- Parâmetros: valores internos aprendidos pelo modelo. O total e a parte ativa por token são medidas diferentes.
- Mistura de especialistas (mixture-of-experts): arquitetura em que só alguns blocos especializados trabalham a cada token.
- Pesos abertos: modelo cujos pesos podem ser baixados e usados pelo público, dentro da licença.
- Janela de contexto: quantidade de texto que o modelo consegue considerar de uma vez.
- Benchmark: teste padronizado para comparar modelos em um tipo de tarefa.
- Agente: sistema de IA que executa tarefas em várias etapas, como criar arquivos, rodar comandos e testar.
- Amazon Bedrock: serviço da AWS para usar modelos de IA na nuvem.
- Índice de inteligência: nota única que combina várias avaliações, com a composição informada pela medidora.
- Custo por tarefa: quanto custa, no total, concluir uma tarefa com o modelo, incluindo todas as tentativas e tokens gerados.

## Para onde ir depois

- Rode a sua própria tarefa nos modelos que você usa hoje e no Ergo, com a mesma régua e os mesmos critérios.
- Compare o custo por tarefa aprovada, não só o preço por token.
- Leia a página do modelo no Hugging Face para ver a tabela completa de benchmarks e as limitações.
- Acompanhe a página do Ergo na Artificial Analysis para ver as medições atualizadas de velocidade, custo e índice.

## Além do vídeo

- Modo Turbo do Ergo: até 2.200 tokens por segundo, em prévia limitada, com preço a ser anunciado depois.
- Preço de entrada em cache no Bedrock: US$ 0,03 por milhão de tokens.
- Execução própria: SGLang e vLLM têm suporte desde o primeiro dia. Para inferência ou ajuste fino com Hugging Face Transformers, a Amazon indica o checkpoint BF16 (Amazon-FMR/Ergo-bf16).
- Tamanho dos pesos: MXFP4 com 626 GB, MXFP8 com 1,17 TB e BF16 com 2,22 TB.
- Parâmetros de amostragem recomendados pela Amazon: temperatura 1,0 e top_p 0,99.
- Licença: Amazon Ergo Open-Weights License, gratuita. Permite rodar, ajustar, modificar, redistribuir e usar em produtos comerciais, desde que siga a política de uso aceitável.
- Regulação na União Europeia: a Amazon Media EU S.à r.l. é a provedora que colocou o modelo no mercado europeu, sob o AI Act.
- Tempo médio por tarefa do índice: 7,1 minutos, contra mediana de 12,7 minutos entre modelos comparáveis. Custo médio por tarefa do índice: US$ 1,67.
