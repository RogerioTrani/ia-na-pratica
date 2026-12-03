# Ergo: 74,2% no DeepSWE, contra 71,3% do Claude Opus 5.5

_2026-12-03 · reportagem_

Esta apostila explica o lançamento do Ergo, modelo de IA da Amazon para escrever código, corrigir erros e executar tarefas com várias etapas, e os dois testes que a empresa publicou com ele. Você vai entender por que o mesmo placar pode favorecer modelos diferentes conforme a tarefa, o que significa rodar o modelo na própria infraestrutura e como o acesso pelo Amazon Bedrock é cobrado. No fim, você saberá montar um gabarito de testes com um erro simples para comparar modelos no seu próprio caso.

## O fato

A Amazon lançou o Ergo, um modelo de IA para escrever código, corrigir erros e executar tarefas com várias etapas. Uma tarefa com várias etapas é aquela em que o modelo não responde de uma vez só: ele precisa planejar, agir, verificar o resultado e seguir até concluir o trabalho.

A empresa disponibilizou os arquivos do modelo para equipes que queiram adaptá-lo e rodá-lo na própria infraestrutura, conforme a licença. Ou seja, a equipe pode levar o modelo para os próprios servidores, em vez de depender apenas de um serviço externo. O uso segue as condições da licença, que definem o que pode ser feito com os arquivos.

Junto com o lançamento, a Amazon publicou os resultados do Ergo em dois testes de programação, e o placar não é o mesmo nos dois. Os números estão explicados na seção Os números.

## Por que isso importa

Quando um modelo de IA é apresentado como o melhor, a afirmação quase sempre vem de um teste padronizado, um conjunto de tarefas aplicado a vários modelos da mesma forma. Esse tipo de teste funciona como uma prova com as mesmas questões para todos os candidatos, e por isso permite comparar resultados. Ele também tem limites, porque mede um tipo de tarefa e não o seu dia a dia.

No caso do Ergo, a conclusão de que ele 'supera' outro modelo depende do teste escolhido. Por isso, a pergunta útil não é qual modelo venceu, mas em qual tarefa cada um foi melhor e quanto trabalho ainda sobra para uma pessoa revisar.

## O que é o Ergo

O Ergo é descrito pela Amazon como um modelo voltado a código e a tarefas em várias etapas. Na prática, isso quer dizer que ele pode ser usado para escrever trechos de programa, apontar e corrigir erros e encadear ações que dependem umas das outras.

Um modelo de IA é um programa treinado com grandes volumes de dados para gerar respostas a partir do que recebe. Modelos diferentes podem ser bons em coisas diferentes, por isso uma comparação só faz sentido quando as tarefas são as mesmas.

## Rodar na própria infraestrutura

![Antes, o modelo ficava em serviço externo; depois, roda na própria infraestrutura.](figuras/04-rodar-na-propria-infraestrutura.png)

_Antes, o modelo ficava em serviço externo; depois, roda na própria infraestrutura._

Infraestrutura é o conjunto de computadores, redes e serviços onde o software roda. Quando uma equipe roda um modelo na própria infraestrutura, os arquivos ficam sob o controle dela, e não em um serviço de terceiros. Isso pode ser importante para quem lida com dados internos e precisa decidir onde eles são processados.

A Amazon disponibilizou os arquivos para essa finalidade, mas a permissão vem com a licença. Antes de instalar, leia o que a licença permite e o que exige. Rodar o modelo não dispensa a análise do que ele produz.

## Os números

![Acerto no teste público DeepSWE: Ergo 74,2% e Claude Opus 5.5 71,3%.](figuras/05-os-numeros.png)

_Acerto no teste público DeepSWE: Ergo 74,2% e Claude Opus 5.5 71,3%._

Os resultados foram publicados em dois testes diferentes. Os valores abaixo são os da publicação, e cada um só vale para o teste em que foi medido.

- DeepSWE (teste público de programação): Ergo 74,2%; Claude Opus 5.5 71,3%. Como o teste é público, qualquer pessoa pode consultar a mesma tarefa e comparar.
- AI SWE (teste interno da Amazon com tarefas de engenharia): Claude Opus 5.5 85,3%; Ergo 65,4%. Este teste foi feito pela própria Amazon, com tarefas de engenharia da empresa.
- O que os números não dizem: nenhum deles informa o custo, o tempo de revisão ou quantas tentativas foram necessárias para chegar à resposta. Também não indicam como cada modelo vai se sair com as tarefas da sua equipe.

## Como ler dois placares diferentes

Um teste público e um teste interno medem coisas parecidas, mas não iguais. O teste público pode ser conferido por qualquer pessoa, o que facilita a verificação. O teste interno reflete as tarefas da empresa que o criou, com seu código, seu jeito de trabalhar e seus critérios.

Por isso, a tabela de resultados não mostra um vencedor universal. O Ergo lidera no DeepSWE e fica atrás no AI SWE. Para decidir, o que vale é um teste feito com tarefas parecidas com as que a sua equipe realmente faz.

## O que muda para você

Se a sua equipe usa IA para corrigir um formulário ou ajustar uma integração, o ponto principal é o trabalho que sobra para quem revisa. Um modelo pode acertar mais na nota de um teste e, mesmo assim, deixar mais correções para a pessoa que confere o resultado.

Exemplo: um modelo entrega a correção de um formulário que aceita um email sem arroba. A correção parece pronta, mas a pessoa da equipe precisa testar o campo, ajustar a mensagem de erro e revisar outros casos. Se outro modelo acerta de primeira, a revisão é menor, mesmo que o placar geral seja parecido.

## Custo por tarefa, não por texto

Um modelo com preço menor por volume de texto pode sair mais caro por tarefa se exigir mais tentativas. Tentativa é cada vez que o modelo gera uma resposta para o mesmo pedido. Se ele precisa de três tentativas para acertar o que outro acerta em uma, o preço unitário menor deixa de compensar.

Por isso, ao comparar, some o que a tarefa realmente custa: o uso do modelo, as tentativas e o tempo da pessoa que revisa.

## Onde funciona: Amazon Bedrock

O Ergo também está disponível no Amazon Bedrock, serviço de IA da AWS com cobrança por uso. Nesse modelo de acesso, você não instala os arquivos. Você usa o modelo pelo serviço e paga conforme usa.

A região de São Paulo pode iniciar solicitações que são processadas em regiões compatíveis pelo acesso global. Isso significa que o pedido feito em São Paulo nem sempre é processado no Brasil. Se a sua equipe trata dados sensíveis, confira essa informação antes de usar.

## Monte o seu gabarito

Gabarito é a lista de testes com o que você digita, o que deveria acontecer e como saber se deu certo. Com ele, você compara modelos diferentes sempre com as mesmas perguntas. O prompt abaixo serve para criar esse gabarito a partir de um erro fictício, como um email sem arroba, no chat que você já usa.

```
Monte uma tabela com três testes para esse erro. Mostre o que digitar, o que deveria acontecer e como saber se a correção passou.
```

## O que fazer hoje

![Três passos: descrever o erro, pedir a tabela de testes e guardar o gabarito.](figuras/11-o-que-fazer-hoje.png)

_Três passos: descrever o erro, pedir a tabela de testes e guardar o gabarito._

1. no chat que você já usa, descreva um erro fictício de um formulário, como aceitar um email sem arroba. Resultado esperado: o chat responde com uma descrição do erro e uma proposta de teste.
2. peça a tabela com o prompt da seção anterior. Resultado esperado: uma tabela com três testes, cada um com o que digitar, o que deveria acontecer e como saber se a correção passou.
3. guarde a tabela como gabarito. Resultado esperado: você tem uma lista fixa de testes que pode reaplicar sempre que quiser comparar modelos.
4. quando sua equipe tiver acesso ao Ergo, use o mesmo gabarito para comparar modelos. Resultado esperado: você anota quantas tentativas cada modelo precisou e quantas correções ficaram para quem revisa.

## O que conferir

- Fato: os números 74,2%, 71,3%, 65,4% e 85,3% são os publicados pela Amazon nos testes citados. Eles não se somam nem se comparam entre testes diferentes.
- Hipótese: a leitura de que o Ergo é melhor para tarefas de programação em geral vale só para o DeepSWE, e não para todas as tarefas da sua equipe.
- Revisão humana: qualquer código gerado por modelo deve ser testado e revisado por alguém da equipe antes de ir para produção.
- Licença: rodar o Ergo na própria infraestrutura depende das condições da licença. Leia antes de instalar.
- Região: no acesso pelo Amazon Bedrock, a região de São Paulo pode iniciar solicitações processadas em outras regiões compatíveis. Verifique se isso atende aos seus dados.
- Português: o desempenho em português deve ser verificado com exemplos reais da sua equipe, porque os testes citados não dizem como o modelo se sai nessa língua.

## Glossário

- Teste de programação: conjunto de tarefas de código aplicado a modelos para comparar resultados.
- Teste público: teste cujas tarefas podem ser consultadas e conferidas por qualquer pessoa.
- Teste interno: teste criado e aplicado pela própria empresa, com tarefas da sua rotina de engenharia.
- Tarefa com várias etapas: trabalho que o modelo resolve em sequência, em que um passo depende do anterior.
- Infraestrutura: conjunto de computadores, redes e serviços onde o software roda.
- Licença: documento que define o que pode ser feito com um software ou modelo.
- Amazon Bedrock: serviço de IA da AWS com cobrança por uso.
- Tentativa: cada vez que o modelo gera uma resposta para o mesmo pedido.
- Gabarito: lista de testes com o que digitar, o resultado esperado e como verificar, usada para comparar modelos.

## Para onde ir depois

Monte o gabarito com um caso real da sua equipe, não só com o erro fictício. Use o mesmo gabarito em todos os modelos que forem testados e registre tentativas e correções. Com esses dados, a escolha deixa de depender do placar e passa a depender do trabalho que o modelo resolve no seu fluxo.

## Além do vídeo

- Os valores de cada teste, com a diferença entre os resultados, em pontos percentuais.
- A descrição de que o Ergo pode ser usado para escrever código, corrigir erros e executar tarefas com várias etapas, em termos práticos.
- A recomendação de anotar tentativas e correções em cada comparação, além do placar.
