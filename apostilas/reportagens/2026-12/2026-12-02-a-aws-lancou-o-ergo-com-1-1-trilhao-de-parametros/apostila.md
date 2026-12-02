# A AWS lançou o Ergo com 1,1 Trilhão de parâmetros!

_2026-12-02 · reportagem_

Esta apostila apresenta o Ergo, um LLM de pesos abertos mostrado pela AWS, e o teste que a empresa usou: a implementação de um ray tracer, programa que simula raios de luz para desenhar uma cena, a partir de uma especificação detalhada. Você vai entender o que são pesos abertos, o que faz um ray tracer e por que ele serve para medir a precisão de um modelo. Também vai aprender a montar um pedido com exigências verificáveis e a comparar a saída item por item antes de confiar num modelo para código. Ao final, você sabe onde encontrar a fonte oficial do Ergo e como começar seus próprios testes.

## O fato

A AWS, divisão de computação em nuvem da Amazon, apresentou o Ergo, um modelo de linguagem de pesos abertos. A demonstração pública foi a implementação de um ray tracer a partir de uma especificação detalhada, usando apenas a biblioteca padrão do Python.

O programa cabe em um único arquivo Python e renderiza uma cena com base em instruções de câmera, iluminação e geometria. A própria AWS apresentou a demonstração como prova de que o Ergo segue exigências precisas de renderização sem depender de bibliotecas externas.

Fonte: <https://go.aws/ergo>

## Por que isso importa

Um modelo de linguagem escreve código com base em padrões aprendidos. Gerar um programa que parece correto é fácil; o difícil é garantir que ele faz exatamente o que foi pedido. Por isso, uma demonstração em que o pedido tem regras claras diz mais sobre o modelo do que uma resposta bonita.

Pesos abertos são os valores numéricos que definem o comportamento do modelo, publicados para que outras pessoas possam baixar e usar o modelo. Essa é a diferença para um modelo que só se acessa por um serviço fechado: quem recebe os pesos pode executá-lo por conta própria, sujeito às condições de uso definidas por quem publicou.

## O que é um ray tracer

![Um ray tracer traça raios da câmera, verifica o objeto atingido e calcula a luz no ponto.](figuras/03-o-que-e-um-ray-tracer.png)

_Um ray tracer traça raios da câmera, verifica o objeto atingido e calcula a luz no ponto._

Um ray tracer é um programa que desenha uma imagem simulando o caminho da luz. Ele traça raios saindo da câmera, verifica em que objeto cada raio bate e calcula quanta luz chega àquele ponto. O resultado é uma imagem com sombras, brilhos e posições coerentes com a cena descrita.

Escrever um ray tracer do zero exige cálculo de geometria, tratamento de luz e organização do código. Por isso ele é um bom teste: cada detalhe errado aparece na imagem final, e é possível verificar cada parte separadamente.

## Especificação: câmera, iluminação e geometria

![A especificação trata de três partes: câmera, iluminação e geometria.](figuras/04-especificacao-camera-iluminacao-e-geomet.png)

_A especificação trata de três partes: câmera, iluminação e geometria._

A especificação é o texto que descreve o que o programa deve produzir. Na demonstração, ela trata de três partes: a câmera, que define de onde a cena é vista; a iluminação, que define de onde vem a luz; e a geometria, que define quais objetos existem e onde estão.

Cada uma dessas partes gera exigências que podem ser conferidas. Por exemplo, se a especificação diz que a luz vem de um lado, a sombra deve cair do lado oposto. Quando o pedido é vago, não há como saber se o resultado está certo; quando é detalhado, cada item vira uma verificação.

## A regra de não usar bibliotecas externas

A biblioteca padrão é o conjunto de módulos que já vem com o Python, sem instalação extra. Quando a demonstração exige usar apenas a biblioteca padrão, o modelo precisa resolver o problema com recursos básicos da linguagem, sem atalhos prontos de terceiros.

Para o leitor, isso tem um efeito prático: o código inteiro está em um arquivo e roda sem instalar pacotes. Isso facilita a leitura e a conferência, porque tudo o que o programa faz está visível no próprio arquivo.

## O que muda para você

Exemplo: imagine que você pede a um modelo um programa que desenha uma esfera iluminada por uma fonte de luz à esquerda, visto de uma câmera posicionada à frente. Antes de aceitar o código, você confere três pontos: a esfera aparece na posição pedida, a luz vem da esquerda e a câmera está de frente para a cena.

Se um desses pontos falhar, o programa pode rodar sem erro e ainda entregar uma imagem errada. Por isso a pergunta útil não é se o código executa, e sim se ele cumpre cada exigência do pedido.

## O que fazer hoje

![Escrever o pedido, pedir o arquivo Python e comparar a imagem com a lista, item por item.](figuras/07-o-que-fazer-hoje.png)

_Escrever o pedido, pedir o arquivo Python e comparar a imagem com a lista, item por item._

1. Abra a página oficial do Ergo em https://go.aws/ergo. Resultado esperado: você encontra a fonte oficial da AWS sobre o modelo.
2. Escreva um pedido com exigências verificáveis, separadas em câmera, iluminação e geometria, e inclua a regra de usar apenas a biblioteca padrão do Python. Resultado esperado: você tem uma lista de itens que pode marcar como cumpridos ou não.
3. Peça ao modelo a implementação em um único arquivo Python. Resultado esperado: você recebe um arquivo que pode ser salvo e executado.
4. Execute o programa e compare a imagem final com a lista, item por item. Resultado esperado: cada exigência fica marcada como atendida ou não atendida.

Fonte: <https://go.aws/ergo>

## O que conferir

- Executar sem erro não garante resultado correto. Um programa pode rodar e desenhar a luz no lugar errado, por isso confira a imagem contra o pedido.
- A demonstração é um caso único. Ela mostra o que o modelo fez nessa tarefa e não serve como medida geral de qualidade em código.
- Pesos abertos não dispensam leitura de licença. Antes de usar o modelo, leia as condições de uso publicadas por quem o disponibilizou.
- Revise o código gerado antes de usá-lo em um projeto real. A conferência humana continua necessária, mesmo quando a imagem parece correta.

## Glossário

- LLM (modelo de linguagem de grande porte): programa treinado para gerar texto e código a partir de um pedido em linguagem natural.
- Pesos abertos: valores que definem o comportamento do modelo, publicados para que outras pessoas possam baixar e executar o modelo.
- Ray tracer: programa que desenha uma imagem simulando o caminho da luz até a câmera.
- Renderização: o processo de transformar a descrição de uma cena em imagem.
- Geometria: a forma e a posição dos objetos de uma cena.
- Biblioteca padrão: o conjunto de módulos que já vem instalado com o Python.
- Especificação: descrição detalhada do que o programa deve fazer, usada como pedido ao modelo.

## Para onde ir depois

- Leia a página oficial do Ergo em https://go.aws/ergo para conferir o que a AWS publicou sobre o modelo.
- Pratique com um programa pequeno: escreva um pedido com três exigências verificáveis, peça a implementação e compare a saída item por item.
- Repita o teste com outra tarefa e registre quais exigências foram atendidas, para ter uma base própria de comparação.

Fonte: <https://go.aws/ergo>

## Além do vídeo

- A descrição do vídeo abre com a promessa de construir a próxima ideia mais rápido ("Build your next idea faster"), um enquadramento de produto que o conteúdo deste vídeo não adota.
