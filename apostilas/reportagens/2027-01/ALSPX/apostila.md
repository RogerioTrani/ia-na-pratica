# Alex Albert: 6 passos para o Claude Opus 5.6 rodar sozinho

_2027-01-01 · reportagem_

As seis orientações abaixo vêm do jeito que Alex Albert, da Anthropic, trabalha com o Claude Opus 5.6 em projetos grandes, publicadas pela empresa como frases prontas para você adaptar ao seu caso. Elas existem para um cenário específico: uma tarefa que demora horas e que continua and while você está longe do teclado, do jeito que Albert descreve ao contar que deixa o modelo rodando a noite inteira. Depois de ler, você consegue escrever sozinho o texto único que abre um trabalho longo, definir a régua de qualidade, combinar o que o modelo decide sem você, montar o ciclo de checagem intermediária, pedir crítica em chat separado e conduzir a sua conferência final. Cada passo tem a frase original em inglês para copiar, porque é assim que ela entra na conversa.

## Como usar esta lista

A Anthropic publicou seis orientações de Alex Albert, da empresa, para construir com o Claude Opus 5.6. Cada orientação cabe em uma frase que você escreve antes de sair da frente do computador, e a sequência inteira forma um único prompt. A proposta é essa: você define o destino e o critério, o modelo cuida do caminho sem supervisão.

A lista serve ao trabalho grande que você vem adiando, aquele em que a maior parte do tempo é execução e o seu olho é necessário só em pontos específicos. Albert conta que costuma deixar o modelo rodando a noite inteira e pegar o resultado depois. Quem monta o texto inicial nessa lógica para de pagar o preço da supervisão contínua: a execução não fica parada esperando uma resposta sobre um detalhe pequeno.

Cada frase cobre um risco diferente do trabalho sozinho. A frase curta fixa o destino, a régua diz onde o modelo deve gastar esforço, o combinado trata as dúvidas que aparecem no meio, a checagem intermediária segura a qualidade na sua ausência, a segunda opinião corrige a indulgência do modelo com o próprio rascunho e a conferência final devolve a você as últimas decisões. A ordem importa porque cada bloco assume que os anteriores já foram escritos.

Leia a lista inteira antes de abrir a caixa de texto. Os blocos copiáveis reproduzem as frases publicadas, em inglês, do jeito que elas entram na conversa com o modelo.

## Por onde começar

Os seis movimentos abaixo são o mesmo conteúdo dos passos, escritos como ação. Faça na ordem, porque o texto final é um bloco só.

1. Escreva a sua ideia em uma ou duas frases na primeira linha do prompt, na caixa de conversa do Claude, e o resultado esperado é uma frase de destino, sem o caminho detalhado.
2. Logo abaixo, declare quais detalhes você mesmo vai conferir no final, e você recebe um padrão de qualidade que vale por toda a execução.
3. Escreva que o modelo tem tempo, que decide sozinho quando surgir uma dúvida e que marca a decisão para revisão no fim; o resultado é uma fila de pontos a ler quando você voltar.
4. Peça primeiro uma versão bruta e uma nova olhada depois de cada mudança, e o trabalho passa a se corrigir antes de você aparecer.
5. Combine que o resultado, quando o modelo achar que terminou, será tratado como primeiro rascunho e levará crítica de um chat novo; o retorno esperado é uma lista de notas para mais uma passada completa.
6. Encerre pedindo o que ainda parece cru e o que não foi checado, e a sua conferência começa pelo ponto de maior risco.

## Passo 1: Comece com uma ou duas frases (Keep the idea short)

Este é o mais curto dos seis passos: você descreve o que quer fazer em uma ou duas frases e para aí. A tentação comum é despejar um prompt gigante na caixa de texto, com cada etapa do caminho escrita por você. Quem escreve curto escolhe o destino e deixa a abertura do caminho com o modelo, e essa divisão de papéis é o que torna viável sair da frente do computador.

O exemplo publicado pela Anthropic pede uma floresta de sequoias, vista de cima da copa, descendo para dentro de uma folha, de uma célula e até os átomos. Uma frase carrega três informações: o objeto, o ponto de partida e a direção do movimento. O número de níveis no meio e a técnica de cada um ficam com o modelo.

A frase curta funciona porque o modelo tem contexto suficiente para preencher o miolo do trabalho, e os cinco blocos seguintes ainda chegam com as suas exigências. O primeiro parágrafo não precisa ser completo, precisa ser claro sobre o destino.

- O que entra aqui: O objeto do trabalho e o movimento ou resultado que você quer ver, sem etapas.
- Como começar: Escreva a frase e releiа perguntando se ela diz aonde você quer chegar; se ela diz como chegar, está longa demais.
- O exemplo da floresta mostra o nível de detalhe útil: um ponto de partida e três níveis de chegada.

```
A redwood forest where I can zoom from above the canopy into a leaf, a cell, and down to atoms.
```

## Passo 2: Diga quais detalhes você vai olhar (Set the bar)

Aqui você define a régua do trabalho. A instrução é contar ao Claude quais detalhes você mesmo vai conferir no final, e o efeito imediato é dizer onde o esforço deve ser gasto numa execução que ninguém está olhando. Sem esse combinado, o modelo decide sozinho onde gastar atenção, e a noite inteira pode render acabamento bonito no ponto errado.

A frase do exemplo fala em primeira pessoa sobre a percepção do revisor: ele avisa que vai notar detalhes pequenos, como uma árvore isolada ou a água do fundo parecendo falsos. Essa formulação muda o comportamento, porque o modelo entende que aqueles pontos têm auditoria marcada.

Em qualquer assunto, a régua deve apontar o detalhe que denuncia acabamento ruim no seu tipo de entrega. Uma régua realista sustenta horas de execução; uma régua vaga devolve o problema que o passo veio resolver, já que nada muda de prioridade quando você não está olhando.

- Escolha um ou dois detalhes concretos e observáveis, do tipo que você reconhece na hora quando estão errados.
- Escreva a régua como compromisso seu de conferir, e não como pedido genérico de qualidade.
- Para trocar pelo seu projeto, mantenha a estrutura da frase e substitua os exemplos entre colchetes pelas partes do seu material.

```
I'll notice small details like if one tree or the water in the background looks fake.
```

## Passo 3: Combine como vocês vão trabalhar (Say how you'll work together)

![As três combinações que a frase do exemplo reúne de uma vez no contrato de colaboração.](figuras/05-passo-3-combine-como-voces-vao-trabalhar.png)

_As três combinações que a frase do exemplo reúne de uma vez no contrato de colaboração._

O terceiro passo é o contrato de colaboração: você diz se vai dar notas pelo caminho ou se aparece só no fim. A frase do exemplo fecha na segunda opção e reúne três combinações de uma vez, que o modelo tem tempo, que toma a melhor decisão quando surgir uma dúvida e que marca essa decisão para a sua revisão final.

Numa tarefa que roda por horas, essa parte é o que evita a noite parada. Uma dúvida pequena se resolve com decisão registrada, e não com a execução travada esperando você voltar. A lista de pontos marcados é a primeira coisa que você lê ao voltar, antes de abrir o resultado.

Se o seu projeto tem decisões irreversíveis, acrescente à mesma frase quais dúvidas exigem você no meio do caminho. A orientação publicada cobre o caso geral, com a decisão com o modelo e o registro para o fim.

- Defina antes se o seu papel é dar notas pelo caminho ou revisar no fim, e escreva essa escolha no prompt.
- Peça que toda decisão tomada na sua ausência fique sinalizada no texto de saída.
- Reserve a sua atenção, ao voltar, primeiro para os sinalizadores e depois para o resultado.

```
Take your time. If a question comes up, make your best call and flag it so I can review it at the end.
```

## Passo 4: Faça o Claude checar o trabalho no caminho (Have Claude check its work as it goes)

![O ciclo de checagem que se repete depois de cada mudança, sem o seu olho no meio do caminh](figuras/06-passo-4-faca-o-claude-checar-o-trabalho-.png)

_O ciclo de checagem que se repete depois de cada mudança, sem o seu olho no meio do caminh_

Este é o passo que segura a qualidade sem o seu olho no meio do caminho. A ordem pede primeiro uma versão bruta que funcione, com estudo de referências do objeto real antes de qualquer refinamento, e uma nova olhada depois de cada mudança.

Depois vem o ciclo: Aproximar a imagem, comparar com as referências, corrigir o que estiver estranho e olhar de novo. Cada volta parte de uma comparação concreta, o que dá ao modelo um critério observável em vez de uma intenção vaga, e é isso que permite que o ciclo rode sem supervisão.

A imagem desse passo mostra uma versão bruta e uma final lado a lado, comparação montada ali para explicar o método e rotulada como ilustrativa. O foco está no desenho do ciclo: referência, aproximação, correção, nova olhada. O resultado da floresta fica em segundo plano.

- Peça explicitamente a versão bruta antes do acabamento, para o modelo não gastar a execução inteira no primeiro detalhe.
- Inclua no prompt a ordem de comparar com referências do objeto real, que é o que dá material para a autocorreção.
- Escreva o ciclo como repetição depois de cada mudança, e não como uma passada final.

```
Start by studying references of the real thing and get a rough version working. Zoom in and compare it to your references. Fix whatever looks off, then look again.
```

## Passo 5: Peça uma segunda opinião em outro chat (Get a second opinion)

O quinto passo parte de um comportamento do próprio Claude: ele é generoso ao revisar o rascunho que acabou de fazer. A orientação manda abrir um chat novo só para receber a crítica, porque ali não está o contexto da construção, está apenas o resultado na frente do modelo, e isso muda o rigor da leitura.

No exemplo publicado, a pergunta é a mais simples possível, sobre o que precisa de mais trabalho. A resposta começa apontando a casca e a folhagem como o ponto que pede mais textura e segue dizendo que as células parecem de plástico. As notas voltam então para mais uma passada completa no trabalho.

O combinado precisa estar escrito no prompt inicial, porque a segunda opinião é um passo futuro: ela acontece no momento em que o modelo achar que terminou. A frase do exemplo trata o resultado como primeiro rascunho e promete crítica vinda de fora para uma passada inteira.

- Escreva no prompt, antes de sair, que o fim de cada rodada gera rascunho e não entrega final.
- Abra um chat novo para a crítica e leve para ele só o resultado, sem a conversa de construção.
- Peça a pergunta mais direta possível sobre o que precisa de mais trabalho, e traga a resposta de volta como lista de correções.

```
When you think you're done, treat that as your first draft. I'll get a second opinion and bring back notes for another full pass.
```

## Passo 6: A última conferência é sua (Take the last look yourself)

O sexto passo devolve a conferência para as suas mãos e é ele que fecha o método. Antes de compartilhar o resultado, você pede ao Claude que diga onde olhar primeiro. A frase quer saber o que ainda parece cru e o que ele não conseguiu checar.

Essa inversão muda a sua revisão: ela começa pelo ponto de maior risco e pela parte mais bonita da cena, o que costuma ser justamente o contrário do impulso de quem abre um trabalho pronto. O que não foi checado pesa tanto quanto o que ficou cru, porque marca o limite do que a execução entrega com alguma garantia.

O método termina onde começou, com a sua intenção escrita em duas linhas, agora acompanhada do relatório do que ficou para trás. Nada no passo automatiza a aprovação: a decisão de publicar, entregar ou mandar refazer continua sua.

- Peça o mapa de riscos antes de abrir o resultado, para não revisar pela ordem em que o trabalho apareceu.
- Registre o que o modelo disse não ter checado e trate isso como pendência sua, com teste manual.
- Só então decida entre entregar, pedir outra passada ou refazer o trecho mais fraco.

```
At the end, tell me what still feels rough and what you couldn't check.
```

## Os seis passos reunidos em um prompt

A última parte da publicação junta tudo em um texto só. A sua ideia vai no topo e os cinco blocos seguintes já vêm prontos, na mesma ordem dos passos, com as duas partes ajustáveis entre colchetes. Trocar os colchetes pelos dados do seu projeto é o único trabalho extra.

As partes entre colchetes são as duas que mudam de projeto para projeto: a frase da ideia, que vem do passo 1, e o exemplo de detalhe da régua, que vem do passo 2. Os blocos sobre dúvidas, checagem intermediária, segunda opinião e conferência final funcionam como estão, porque descrevem a forma de trabalhar e não o assunto.

- Substitua [Your idea in a sentence or two] pela sua ideia em uma ou duas frases.
- Substitua [one tree or the water in the background] pelos dois detalhes que você vai conferir no final.

```
Add your idea at the top and change the details to fit.
[Your idea in a sentence or two]
I'll notice small details like if [one tree or the water in the background] looks fake.
Take your time. If a question comes up, make your best call and flag it so I can review it at the end.
Start by studying references of the real thing and get a rough version working. Zoom in and compare it to your references. Fix whatever looks off, then look again.
When you think you're done, treat that as your first draft. I'll get a second opinion and bring back notes for another full pass.
At the end, tell me what still feels rough and what you couldn't check.
```

## Exemplo: a floresta que virou outra coisa

![A estrutura dos seis blocos continua de pé: só a primeira linha e o exemplo da régua mudam](figuras/10-exemplo-a-floresta-que-virou-outra-coisa.png)

_A estrutura dos seis blocos continua de pé: só a primeira linha e o exemplo da régua mudam_

Imagine que você tenha uma apresentação de produto para montar e nenhuma vontade de escrever trinta slides sozinho. A mesma estrutura dos seis blocos continua de pé: a frase de topo vira o destino, o colchete da régua vira os dois detalhes que denunciam acabamento ruim no seu material, e os demais blocos permanecem como estão.

O que muda de um projeto para outro é só a primeira linha e o exemplo da régua. No caso publicado, a régua cita uma árvore isolada e a água do fundo parecendo falsas, dois detalhes que entregam um cenário mal resolvido. Numa apresentação, os equivalentes são coisas como um gráfico com eixo sem unidade e um slide com duas fontes tipográficas.

O que não muda é a sequência de controle: o modelo trabalha com tempo, sinaliza as decisões que tomou, compara com referências depois de cada mudança, aceita crítica de um chat separado e devolve um relatório do que ficou cru. Essa parte é o que sustenta horas de execução sem você.

## Onde o modelo está e o que limita uma execução longa

O Claude Opus 5.6 aparece no site da Anthropic ao lado do Claude Sonnet 5.6, apresentados como modelos mais inteligentes para programação, análise e trabalho visual. A família Claude sai em níveis, e o Opus é o nível de topo anunciado para trabalho complexo, o que combina com o uso descrito na lista: projetos longos, com várias rodadas de revisão.

Um trabalho que roda horas depende de limite de uso.

A própria página informa que os limites se aplicam e que a velocidade com que você chega a um deles depende do modelo usado, do tamanho das conversas e do tamanho dos arquivos. Antes de transformar a execução noturna em rotina, confira custo e limite na página oficial, porque preço e planos mudam por decisão da Anthropic. Um prompt perfeito não protege contra uma execução interrompida por limite.

## Cuidados

Os seis blocos organizam o trabalho e criam pontos de checagem automáticos, mas nenhum deles substitui a sua leitura do resultado. Duas coisas no método são fato e merecem ser tratadas como tais: o Claude é generoso ao revisar o próprio rascunho, por isso o chat separado existe, e a comparação entre versão bruta e final mostrada na publicação é ilustrativa, montada para explicar o ciclo.

- Sem a régua do passo 2, o modelo escolhe sozinho onde gastar o esforço da execução inteira, e o resultado pode estar bom no ponto que ninguém ia conferir.
- As decisões que o modelo toma na sua ausência são apostas dele, sinalizadas para revisão; elas não viram aprovação automática só porque foram marcadas.
- Um chat novo para a crítica é parte do método, porque no mesmo chat o modelo tem o contexto da construção e tende a elogiar o que acabou de fazer.
- A comparação bruta e final exibida na publicação é ilustrativa e não deve ser lida como resultado esperado do seu projeto.
- A lista foi escrita para o Claude Opus 5.6; não transfira os mesmos resultados para outro modelo ou para outro nível da família Claude.
- Execução longa consome limite de uso, e o ritmo com que você chega ao limite depende do modelo, do tamanho da conversa e do tamanho dos arquivos.
- Peça as referências do objeto real antes de qualquer refinamento, porque um ciclo de autocorreção compara com algo; sem referência, a comparação vira opinião.
- Nada no método garante um resultado pronto pela manhã: a última conferência continua sendo uma decisão humana sobre o que está aceitável.

## Glossário

- Prompt: O texto que você escreve para pedir um trabalho ao modelo, neste caso um bloco único com seis partes.
- Régua (set the bar): O critério de qualidade que você declara que vai conferir no final e que orienta onde o modelo gasta esforço.
- Flag: O sinal que o modelo deixa no resultado para marcar uma dúvida que ele decidiu sozinho durante a execução.
- Versão bruta (rough version): A primeira entrega funcional, feita antes de qualquer refinamento, que serve de base para o ciclo de comparação.
- Referências: Materiais do objeto real que o modelo estuda para ter com o que comparar o próprio trabalho.
- Segunda opinião: A crítica pedida em um chat novo, sem o contexto da construção, para reduzir a indulgência do modelo com o rascunho dele.
- Conferência final: A sua revisão, guiada pelo relatório do que ainda parece cru e do que não foi checado.
- Opus: Um dos níveis da família de modelos Claude, da Anthropic.
- Execução noturna: Deixar o modelo trabalhando enquanto você está fora, expressão usada por Alex Albert para os projetos longos da lista.

## Para onde ir depois

![A ordem de ações para rodar a lista hoje no projeto grande parado na sua equipe.](figuras/14-para-onde-ir-depois.png)

_A ordem de ações para rodar a lista hoje no projeto grande parado na sua equipe._

- Escolha hoje o projeto grande parado na sua equipe e escreva as seis frases em um bloco só, começando pela ideia em uma ou duas linhas.
- Rode a primeira versão com você por perto, para ver onde o modelo gastou o esforço e comparar com a régua que você escreveu.
- Ajuste só os dois colchetes do prompt e rode de novo; depois disso, deixe uma execução longa acontecer enquanto você faz outra coisa.
- Ao voltar, leia primeiro as dúvidas sinalizadas, depois o pedido do que ficou cru e só então abra o resultado.
- Monte sua própria lista de segunda opinião: defina a pergunta curta que você fará em um chat separado sobre o que precisa de mais trabalho.
- Guarde o prompt aprovado como modelo da equipe e registre as mudanças de plano e limite antes de repetir a rotina.

## Além do vídeo

- A instrução completa do passo 1 na publicação é "Describe what you want to make in a sentence or two".
- A abertura do exemplo do passo 5 traz a linha "Here's what I asked for and what I got.", que apresenta o par de pergunta e resposta.
- A resposta de exemplo do passo 5 elogia a iluminação da cena com "The light is lovely", além das críticas à casca, à folhagem e às células.
- As duas imagens da comparação do passo 4 aparecem rotuladas como "Rough (illustrative)" e "Final".
- A publicação tem oito peças: um vídeo e sete imagens, uma para cada orientação e a última com o prompt reunido.
- A abertura do texto apresenta as orientações como dicas do tempo de Albert construindo com o Claude Opus 5.6 e o aplica a "um projeto grande que você vem querendo começar".
