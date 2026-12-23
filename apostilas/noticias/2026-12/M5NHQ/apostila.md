# GLM-5.4 passa duas vezes pelas mesmas camadas antes de escrever

_2026-12-23 · noticia_

O GLM-5.4, da Z.ai, usa um bloco de 28 camadas duas vezes a cada palavra que escreve. Esta apostila explica o que isso quer dizer, por que a empresa fez assim, o que o teste dela mostrou, quanto custa e como experimentar pela API. Ela substitui a versão anterior, que ensinava a configurar um loop que não existe.

## Correção da versão anterior

- A primeira versão desta apostila dizia que você escolhe o que o GLM-5.4 revisa em cada volta. Isso está errado: o número de voltas é fixo e faz parte do modelo.
- Ela também dizia que o modelo lê a própria resposta e a corrige. O loop acontece antes, na conta interna que produz cada palavra.
- O repositório citado como oficial não abre (erro 404). As fontes certas são a página de lançamento e a documentação da Z.ai.
- O modelo foi atribuído à Universidade Tsinghua. Quem lançou foi a empresa Z.ai.
- Se você guardou o passo a passo ou o plano de 7 dias daquela versão, descarte os dois.

Fonte: <https://z.ai/blog/glm-5.4>

## O fato

A Z.ai lançou o GLM-5.4 em 23 de novembro de 2026. É o primeiro modelo principal da empresa com uma arquitetura que ela chama de Loop Transformer: um grupo de 28 camadas, herdado do GLM-5, trabalha duas vezes em sequência.

O modelo aceita texto, imagem, vídeo e arquivo na entrada e devolve texto. A janela de contexto é de 1 milhão de tokens, e cada resposta pode ter até 128 mil. Token é o pedaço de texto que o modelo lê e escreve, uma palavra ou parte dela.

Fonte: <https://docs.z.ai/guides/llm/glm-5.4>

## Como um modelo comum escreve

Pense num prédio em que cada andar faz uma conta. O texto entra no térreo, cada andar recebe o resultado do anterior, acrescenta a sua parte e passa adiante. No último andar sai a próxima palavra. Para escrever a seguinte, tudo recomeça.

Cada andar é uma camada, e a conta que ela faz depende dos pesos, números que o modelo aprendeu no treino. Num Transformer comum, que é o desenho da maioria dos modelos de linguagem, cada camada trabalha uma vez por palavra.

Fonte: <https://z.ai/blog/glm-5.4>

## O que o Loop Transformer muda

No GLM-5.4, quando a conta chega a um bloco no meio do prédio, ela passa pelos 28 andares, volta ao começo do bloco e passa de novo. Só então segue para cima.

São os mesmos andares, com os mesmos pesos. Por isso o modelo faz mais contas sem ganhar parâmetros, que é o nome dado ao total de pesos. A Z.ai resume assim: uma rede mais funda, do mesmo tamanho.

O que a segunda volta recebe é o estado interno deixado pela primeira, uma coleção de números que nunca aparece na tela. Não existe uma primeira resposta para ler.

Fonte: <https://z.ai/blog/glm-5.4>

## Por que a segunda volta não estraga a primeira

Repetir camadas num modelo que já foi treinado traz um problema: os números crescem a cada volta e as camadas de cima passam a receber valores fora da escala que conhecem.

A solução da Z.ai foi colocar uma porta para cada token em cada volta, que decide quanto do resultado novo é gravado. Depois do treino, as portas dividiram o trabalho: na primeira volta gravam pouco e montam o contexto geral; na segunda abrem e gravam o refinamento. Quando o token é difícil, a primeira volta grava mais.

Fonte: <https://z.ai/blog/glm-5.4>

## Por que a memória não dobra

Para não reler o texto inteiro a cada palavra, o modelo guarda anotações do que já leu, no chamado cache KV. Com duas voltas, o caminho simples seria guardar duas cópias, o que pesa muito num contexto de 1 milhão de tokens.

No GLM-5.4, a segunda volta reaproveita as anotações da primeira e guarda por conta própria só as de um trecho recente, uma janela que desliza com o texto. Ela também reaproveita a escolha de quais partes do texto merecem atenção. A Z.ai diz que assim o custo de operação sobe pouco em relação ao GLM-5.3, mas não publica o número.

Fonte: <https://z.ai/blog/glm-5.4>

## A ideia nasceu em 2018

Reusar camadas não é invenção da Z.ai. O Universal Transformer, de 2018, já propunha repetir os mesmos pesos em profundidade.

A própria Z.ai aponta o que travava a ideia: um modelo com loop treinado do zero ainda perde para um comum com o mesmo gasto de treino. O caminho dela foi partir de um modelo já treinado e continuar o treino com o loop ligado.

Fonte: <https://arxiv.org/abs/1807.03819>

## O teste com e sem loop

- O que foi comparado: duas versões de um modelo de 30 bilhões de parâmetros, com o mesmo tamanho, uma com loop e outra sem.
- Custo: cerca de 10% mais computação no treino para a versão com loop.
- Onde ganhou mais: matemática, raciocínio científico e tarefas com contexto longo.
- Tamanho das respostas: de 10% a 14% menor na maioria das provas, quase todo o corte no texto de raciocínio.
- O cuidado: o teste é da própria Z.ai e foi feito no modelo menor. Ele apoia a ideia do loop, mas não mede o GLM-5.4.

Fonte: <https://z.ai/blog/glm-5.4>

## Loop do modelo e revisão da resposta são coisas diferentes

O loop do GLM-5.4 roda sozinho, dentro do modelo, a cada palavra. Você não vê, não liga e não ajusta.

Pedir uma revisão é outra coisa, vale para qualquer modelo e depende de você: o modelo escreve, você manda reler com um critério claro e ele escreve de novo. Um exemplo de segundo pedido: “Releia o código acima, aponte onde ele falha com lista vazia e corrija só esses pontos”.

Um não substitui o outro. A volta interna melhora a conta de cada palavra, e a revisão pega erros que só aparecem com a resposta inteira na frente.

## Como chamar pela API

Crie uma chave na plataforma da Z.ai e troque SUA_CHAVE no exemplo. Os valores de temperature, top_p, reasoning_effort e thinking são os que a Z.ai recomenda para o GLM-5.4. Repare que nenhum campo fala de loop.

```
curl -X POST "https://api.z.ai/api/paas/v4/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer SUA_CHAVE" \
  -d '{
    "model": "glm-5.4",
    "temperature": 1,
    "top_p": 0.95,
    "reasoning_effort": "max",
    "thinking": {"type": "enabled", "clear_thinking": false},
    "messages": [
      {"role": "user", "content": "Descreva aqui a sua tarefa"}
    ]
  }'
```

Fonte: <https://docs.z.ai/guides/overview/quick-start>

## Quanto custa

- Entrada: US$ 1,40 por milhão de tokens.
- Entrada repetida, que já está em cache: US$ 0,26 por milhão.
- Saída: US$ 4,40 por milhão.
- Exemplo: 100 mil tokens de entrada e 10 mil de saída custam cerca de US$ 0,18 (US$ 0,14 mais US$ 0,044).
- São os mesmos preços do GLM-5.3 na tabela oficial, conferida em 22 de dezembro de 2026.
- No plano de código com cota semanal, a cota do GLM-5.4 é 1,5 vez a do GLM-5.3.

Fonte: <https://docs.z.ai/guides/overview/pricing>

## Compare com o modelo que você já usa

1. Escolha uma tarefa comprida que você já resolveu, como um erro que passa por três ou quatro arquivos. Assim você sabe qual é a resposta certa.
2. Escreva um pedido só, com o contexto completo, e guarde o texto.
3. Mande o mesmo pedido ao GLM-5.4 e ao modelo que você usa hoje, três vezes em cada um, porque a resposta varia.
4. Anote se acertou, quanto demorou e quantos tokens gastou. A API devolve essa contagem no campo usage.
5. Troque de modelo só se ele acertar mais, ou acertar igual gastando menos.

## Cuidados

- O modelo às vezes se prende em raciocínios longos demais. A Z.ai reconhece o problema e o chama de “marathon thinking”, algo como maratona de pensamento.
- “Nível de modelos de 2 a 3 trilhões de parâmetros” é uma afirmação da própria Z.ai.
- Os pesos não estão disponíveis para baixar. A Z.ai diz que vai publicá-los depois dos ajustes de segurança.
- A velocidade muda com o horário: até 200 tokens por segundo fora do pico e de 70 a 80 no pico, segundo a empresa.

Fonte: <https://z.ai/blog/glm-5.4>

## O que ainda não se sabe

- Quando os pesos saem e com qual licença. Em 22 de dezembro de 2026, a página da Z.ai no Hugging Face não tinha o GLM-5.4.
- Se mais de duas voltas ajudariam. A Z.ai estuda dar mais voltas só para os tokens difíceis.
- Quantos parâmetros o GLM-5.4 tem. A empresa fala em escala de 750 bilhões ao descrever o modelo de base.

Fonte: <https://huggingface.co/zai-org>

## Glossário

- Camada: cada etapa de conta por onde o texto passa dentro do modelo.
- Peso ou parâmetro: número aprendido no treino, usado nas contas das camadas.
- Token: pedaço de texto que o modelo lê e escreve, uma palavra ou parte dela.
- Loop Transformer: modelo em que um grupo de camadas trabalha mais de uma vez com os mesmos pesos.
- Cache KV: anotações que o modelo guarda do que já leu, para não reler tudo a cada palavra.
- Contexto: tudo o que o modelo considera de uma vez, incluindo o seu pedido e a resposta que está escrevendo.

## Para ler na fonte

- Página de lançamento do GLM-5.4: https://z.ai/blog/glm-5.4
- Documentação do GLM-5.4: https://docs.z.ai/guides/llm/glm-5.4
- Tabela de preços: https://docs.z.ai/guides/overview/pricing
- Artigo do Universal Transformer: https://arxiv.org/abs/1807.03819

Fonte: <https://z.ai/blog/glm-5.4>
