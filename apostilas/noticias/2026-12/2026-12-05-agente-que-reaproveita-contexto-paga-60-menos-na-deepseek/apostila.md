# Agente que reaproveita contexto paga 60% menos na DeepSeek

_2026-12-05 · noticia_

Esta apostila explica a redução de preço da DeepSeek para os modelos Flash da linha V4, anunciada para valer a partir de 10 de setembro de 2026. Você vai entender o que é cache hit, por que ele pesa tanto em agentes, RAG e autocompletar de código, e por que o corte de entrada não reduz a conta inteira. Também vai ver como funcionam os horários de pico e fora de pico, quais números mudaram e quais não mudaram, e o que está em beta fechada. Ao final, você terá um roteiro simples para medir quanto da sua conta é entrada reaproveitada e decidir se vale ajustar o seu sistema.

## O fato

A DeepSeek, empresa de pesquisa em IA sediada em Hangzhou, anunciou em 9 de setembro de 2026 que vai reduzir em até 60% os preços da API dos seus modelos da série Flash. O corte vale a partir das 12:00, horário de Pequim, do dia 10 de setembro. O anúncio é o sexto movimento de preços da empresa em 2026.

A redução atinge dois modelos: deepseek-v4-flash e deepseek-v4-flash-vision-exp. O corte mais forte, de 60%, está na entrada com cache hit, que é o contexto reaproveitado entre chamadas da API. O anúncio veio menos de quatro semanas depois de um aumento de preços do V4 Pro, que chegou a ser até 11 vezes mais caro em alguns itens, anunciado em 13 de agosto, quando o V4 Pro entrou em disponibilidade geral.

A mudança mostra uma disputa de preço entre plataformas de IA da China, em que o custo passou a pesar tanto quanto a capacidade do modelo na escolha de quem desenvolve.

## Por que isso importa

Para entender o corte, é preciso saber como uma API de modelo de linguagem cobra. Cada chamada envia um conteúdo, chamado de entrada ou input, e recebe uma resposta, chamada de saída ou output. Ambos são medidos em tokens, que são pedaços de texto. Os preços são cobrados por milhão de tokens, e a entrada e a saída têm preços diferentes.

Em um sistema comum de perguntas e respostas, cada chamada leva o contexto necessário. Em um agente, que executa várias etapas, a situação é outra: cada passo manda de novo o histórico da conversa e as instruções. Por isso, boa parte da entrada se repete de uma chamada para a outra. Quando a API reconhece essa parte repetida, ela pode cobrar por ela de outro jeito. É isso que se chama cache hit.

Esse é o motivo de a redução de preço importar para quem desenvolve. Se o seu sistema manda muito contexto repetido, a entrada pode ser a maior parte do custo. Se ele gera pouca resposta e recebe muita entrada, a saída tem peso menor. Antes de ler os números, vale saber qual dos dois pesa mais na sua conta.

## Cache hit: contexto que já foi lido

Cache hit acontece quando a API reconhece um trecho que já processou antes e o recebe de novo em uma chamada seguinte. O trecho repetido é cobrado por um preço menor do que o trecho novo, que é chamado de cache miss. Na prática, a diferença está em quanto o modelo precisa processar do zero.

A cobrança por cache hit é relevante em três cenários citados pelo anúncio: RAG (geração com recuperação de documentos), em que trechos parecidos são reenviados; fluxos de agentes com várias etapas, em que o histórico volta a cada passo; e ferramentas de autocompletar de código, que reenviam partes do código a cada sugestão.

Exemplo: imagine um agente que, em cinco etapas, manda sempre as mesmas instruções e os mesmos documentos, mudando só a última pergunta. Nas etapas seguintes à primeira, quase toda a entrada é repetida. Se essa parte entra como cache hit, ela pesa bem menos na fatura do que pesaria como entrada nova.

## O corte de 60% na entrada com cache hit

![Entrada com cache hit por milhão de tokens caiu 60% dentro e fora do pico.](figuras/04-o-corte-de-60-na-entrada-com-cache-hit.png)

_Entrada com cache hit por milhão de tokens caiu 60% dentro e fora do pico._

O preço da entrada com cache hit fora do pico caiu de RMB 0,05 para RMB 0,02 por milhão de tokens. No pico, caiu de RMB 0,10 para RMB 0,04 por milhão de tokens. As duas quedas são de 60%. Em reais, o valor depende da cotação, mas o anúncio informa que RMB 0,02 equivalem a cerca de US$0,003.

Esse valor é o que mais muda para quem repete contexto. Como o cache hit representa uma parte grande da entrada desses sistemas, a queda tende a aparecer na fatura de forma direta. O corte vale nos dois horários, então não depende de você mudar o horário de uso para se beneficiar.

Vale notar o recorte: o corte de 60% é para os modelos Flash citados. O anúncio não diz que o V4 Pro teve a mesma redução.

## Os números

Os valores abaixo são por milhão de tokens, em RMB, para deepseek-v4-flash e deepseek-v4-flash-vision-exp, antes e depois do corte. Cada item mostra o que o número significa e o que não dá para concluir dele.

- Entrada com cache hit, fora do pico: de RMB 0,05 para RMB 0,02, queda de 60%. É o contexto repetido em horário normal. Não diz o quanto da sua conta é cache hit.
- Entrada com cache hit, no pico: de RMB 0,10 para RMB 0,04, queda de 60%. Com o corte, fica abaixo do preço fora do pico de antes do anúncio, que era RMB 0,05. Não diz que o pico ficou barato em termos absolutos.
- Entrada sem cache (cache miss), fora do pico: de RMB 1,50 para RMB 1,00, queda de 33,3%. É o contexto novo, que não foi reaproveitado. Não se aplica ao que é repetido.
- Entrada sem cache (cache miss), no pico: de RMB 3,00 para RMB 2,00, queda de 33,3%. Mostra que o pico custa o dobro do fora do pico nessa linha.
- Saída fora do pico: de RMB 4,50 para RMB 4,00, queda de 11,1%. É a linha que caiu menos. Não diz quanto a sua saída custa, porque depende do tamanho das respostas.
- Saída no pico: de RMB 9,00 para RMB 8,00, queda de 11,1%. Também é o dobro do fora do pico.
- Horário de pico: dias úteis, das 09:00 às 12:00 e das 14:00 às 18:00, horário de Pequim. Nesses períodos, o preço é o dobro do fora do pico. Não vale para fins de semana, que a empresa classificou como fora do pico a partir de 23 de agosto.

## A saída não acompanhou o corte

![A saída caiu bem menos que a entrada: 11,1% fora do pico e a mesma queda no pico.](figuras/06-a-saida-nao-acompanhou-o-corte.png)

_A saída caiu bem menos que a entrada: 11,1% fora do pico e a mesma queda no pico._

O preço da saída caiu bem menos. Fora do pico, foi de RMB 4,50 para RMB 4,00 por milhão de tokens, queda de 11,1%. No pico, foi de RMB 9,00 para RMB 8,00, a mesma queda. Antes do aumento de 13 de agosto, a saída fora do pico custava RMB 2,00, então o valor atual ainda é o dobro desse.

Isso importa porque a saída costuma ser a maior linha da fatura de quem desenvolve. Um sistema que recebe muito contexto em cache, mas gera respostas longas, pode ter pouca economia com o corte. A entrada barata ajuda, mas não resolve sozinha o custo total.

Exemplo: imagine dois sistemas com o mesmo número de chamadas. O primeiro lê muito e responde pouco; o segundo lê pouco e escreve respostas longas. O corte de entrada com cache favorece o primeiro muito mais do que o segundo.

## Sequência de mudanças de preço em 2026

![Quatro movimentos de preço da DeepSeek em 2026, até o corte de setembro.](figuras/07-sequencia-de-mudancas-de-preco-em-2026.png)

_Quatro movimentos de preço da DeepSeek em 2026, até o corte de setembro._

O corte de setembro é o sexto movimento de preço da DeepSeek em 2026. Os movimentos anteriores mostram uma sequência de reduções, com um aumento no meio. Entender essa ordem ajuda a ver que o preço atual é resultado de vários ajustes, e não de um único anúncio.

- 18 de abril: lançamento do DeepSeek-V3.2-Exp, com redução de API de mais de 50%.
- 26 de abril: preço de entrada com cache hit cortado para um décimo do valor de lançamento.
- 22 de maio: anúncio de redução permanente de 75% no V4-Pro, valendo a partir de 1º de junho.
- 13 de agosto: lançamento da disponibilidade geral do DeepSeek V4 Pro, com aumento de preços na série V4 Pro.
- 17 de agosto: introdução de preços em pico e fora de pico, com o fora de pico em 50% do preço de pico.
- 23 de agosto: fins de semana passam a ser fora de pico o dia todo, o que pode gerar mais uma redução de até 50% para quem usa nesses dias.
- 10 de setembro: corte de 60% no preço de entrada com cache hit dos modelos Flash.

## V4.1 Flash em beta fechada

Em 8 de setembro, a DeepSeek abriu uma beta interna fechada do DeepSeek V4.1 Flash, distribuída pelos canais oficiais da comunidade de desenvolvedores. A empresa diz que o novo modelo tem arquitetura redesenhada, suporte nativo a multimodalidade e melhorias em capacidade, velocidade de inferência e custo. Essas melhorias são afirmações da empresa e não foram verificadas de forma independente.

Segundo o anúncio, o modelo em beta usa o mesmo endereço base da API, com o nome do modelo substituído pelo nome indicado abaixo. A cobrança segue os valores atuais do deepseek-v4-flash, e há um limite de 20 sessões simultâneas por conta. Até a data do anúncio, o V4.1 Flash não aparecia na documentação pública da API, no changelog nem no site oficial. O catálogo público atual lista DeepSeek-V4-Flash-0731, DeepSeek-V4-Pro-0813 e DeepSeek-V4-Flash-Vision-Exp.

Quem depende de um modelo específico deve tratar a beta como algo instável. O anúncio sugere que uma disponibilidade geral pode vir em algumas semanas, possivelmente com novos ajustes de preço na família V4.

```
deepseek-v4.1-flash-expires-on-0910
```

## O que muda para você

O efeito do corte depende de três coisas: quanto da sua entrada é repetida, em que horário o sistema roda e quanto da conta é saída. Se o seu sistema repete contexto em quase toda chamada e roda fora do pico, a entrada tende a ficar bem mais barata. Se ele roda muito no pico, a economia existe, mas o preço base ainda é o dobro do fora do pico.

Para quem monta agentes, o anúncio também sugere um ajuste de projeto. Se o sistema foi desenhado para reaproveitar contexto, esse reaproveitamento agora traz uma vantagem direta de custo. Vale considerar isso ao decidir quanto histórico enviar a cada etapa.

Exemplo: imagine um agente de atendimento que envia instruções fixas e um histórico de conversa em cada uma de quatro etapas. Se a parte fixa e o histórico entram como cache hit, o custo dessa parte cai até 60%. A resposta final continua pagando o preço da saída, que caiu só 11,1%.

## O que fazer hoje

1. abra a sua fatura da API e separe os custos de entrada, de saída e, se a plataforma mostrar, de cache hit. Resultado esperado: você sabe qual linha pesa mais no seu caso.
2. confira o horário em que o seu sistema roda, em horário de Pequim. Resultado esperado: você identifica se boa parte das chamadas cai nos períodos de pico, que custam o dobro do fora do pico.
3. verifique se o seu sistema repete contexto entre chamadas, como histórico de agente, instruções fixas ou documentos recuperados. Resultado esperado: você sabe se a sua entrada tem trechos que podem ser reaproveitados.
4. compare a sua fatura de antes e de depois de 10 de setembro, com volume parecido de chamadas. Resultado esperado: você vê se a queda de entrada apareceu e quanto a conta mudou no total.

## O que conferir

O corte de 60% vale para cache hit nos modelos Flash citados. Não vale para o V4 Pro, e o anúncio não diz que ele terá a mesma redução. Antes de contar com o preço novo para um modelo, confira em qual modelo você está e qual linha de preço ele usa.

A redução da saída foi de 11,1%, bem menor que a da entrada. Se a sua conta depende de respostas longas, não espere uma economia proporcional ao corte de entrada.

O preço do V4.1 Flash é o mesmo do deepseek-v4-flash, segundo o anúncio, mas o modelo está em beta fechada, sem listagem pública. Os recursos anunciados são alegações da empresa. Não planeje um sistema de produção em cima dele antes da publicação.

Os valores estão em RMB por milhão de tokens. A conversão para real depende da cotação do dia, e o anúncio usa cerca de US$0,003 para RMB 0,02 como referência.

## Glossário

- Token: pedaço de texto que o modelo processa. As cobranças da API são feitas por milhão de tokens.
- Entrada (input): o conteúdo que você envia ao modelo em cada chamada.
- Saída (output): a resposta que o modelo devolve.
- Cache hit: trecho da entrada que já foi processado antes e é reconhecido na chamada seguinte, com cobrança menor.
- Cache miss: trecho da entrada que é processado do zero, sem reaproveitamento, com cobrança integral.
- Pico e fora de pico: faixas de horário com preços diferentes. No caso da DeepSeek, o pico custa o dobro do fora de pico.
- RAG (geração aumentada por recuperação): técnica em que o sistema busca documentos e os envia ao modelo junto com a pergunta.
- Agente: sistema que executa várias etapas, em geral chamando o modelo mais de uma vez para completar uma tarefa.
- Beta fechada: versão de teste disponível para um grupo restrito, sem garantia de funcionamento ou de preço final.

## Para onde ir depois

- Meça a fatura do seu sistema por tipo de token antes de trocar de modelo. Sem esse número, a comparação de preços fica no chute.
- Teste se o seu sistema envia contexto repetido de forma organizada, como instruções fixas no início de cada chamada. Essa organização é o que permite o reaproveitamento.
- Acompanhe a publicação do V4.1 Flash na documentação pública da API antes de tomar decisões de produção com ele.
- Compare o horário das suas chamadas com a faixa de pico, e teste se é possível deslocar as cargas que não são sensíveis a latência para o fora de pico.

## Além do vídeo

- Aumento de preço do V4 Pro em 13 de agosto, com a explicação de que a alta foi recebida com críticas de desenvolvedores, especialmente nos horários de pico.
- Análise de que a empresa quer proteger o posicionamento de modelos baratos, mantendo preço elevado no nível premium de inferência.
- Redução permanente de 75% no V4-Pro, anunciada em 22 de maio e válida a partir de 1º de junho.
- Afirmação de que a entrada com cache hit se aproxima de custo desprezível para aplicações com muito cache, citada pela análise de mercado.
- Observação de que a cotação em dólar do corte é de cerca de US$0,003 por milhão de tokens em cache hit fora do pico.
- Expectativa de analistas de uma fase de competição de preços em frações de yuan, em que a diferença entre provedores é medida em pontos-base por token.
- Mudança na forma como desenvolvedores avaliam o custo, passando do custo por conversa para o custo total de uma tarefa completa executada por um agente.
- Possível efeito sobre intermediários e revendedores de API, que ganhavam margem entre o provedor do modelo e o usuário final.
- Pergunta em aberto sobre se a DeepSeek vai reduzir também os níveis V4 Pro de raciocínio, e se concorrentes como OpenAI, Anthropic e Google DeepMind vão responder com cortes.
- Histórico de que os movimentos de preço da DeepSeek costumam anteceder reajustes mais amplos no mercado.
- Notícias relacionadas sobre a abertura de capital da empresa, a valorização estimada e produtos de outras empresas chinesas, sem relação direta com o corte de preços.
