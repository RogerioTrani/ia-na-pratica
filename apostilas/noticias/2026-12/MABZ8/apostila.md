# A conta da API sobe com o GPT-6.3 Astra?

_2026-12-12 · noticia_

Esta apostila explica o GPT-6.3 Astra, novo modelo principal do ChatGPT e do Codex, lançado pela OpenAI em 11 de dezembro de 2026. Você vai entender o modo persistente, que permite ao modelo seguir numa tarefa sozinho por horas, e o que significa entender som e vídeo diretamente. Também vai saber o que muda para quem assina um plano e por que o preço da API segue igual para quem já a usa. Por fim, aprende a separar o que é fato anunciado do que é alegação da empresa, como as comparações com outros modelos, e tem passos práticos para testar o modelo no seu caso.

## O fato

Na sexta-feira, 11 de dezembro de 2026, a OpenAI lançou o GPT-6.3 Astra. Ele é o novo modelo principal do ChatGPT e da ferramenta de programação Codex, ou seja, o modelo que a empresa coloca em destaque nesses produtos. Segundo a empresa, é o primeiro da família capaz de entender som e vídeo diretamente.

## Por que isso importa

Um modelo de IA é o motor que responde ao que você pede. A OpenAI oferece esse mesmo motor de duas formas. Na assinatura, você paga um plano e usa o ChatGPT e o Codex dentro dos limites do plano. Na API, empresas e desenvolvedores conectam o modelo aos próprios sistemas e pagam pelo uso.

Por isso, a pergunta 'a conta sobe?' tem respostas diferentes conforme o caso. Uma novidade pode aumentar o limite de quem assina e, ao mesmo tempo, manter o preço por uso da API. Separar essas duas situações evita confundir uma com a outra ao ler um anúncio.

O lançamento também tem um contexto. Cerca de um mês antes, o GPT-6.2 Astra foi mal recebido, com queixas de respostas confusas e de dificuldade para entender o que o usuário pedia. O executivo-chefe da OpenAI, Sam Altman, reconheceu os problemas e disse que a empresa não apressou a nova versão.

## O modo persistente: a grande novidade

![Compara a conversa comum, com um pedido por etapa, ao modo persistente, que segue a tarefa](figuras/03-o-modo-persistente-a-grande-novidade.png)

_Compara a conversa comum, com um pedido por etapa, ao modo persistente, que segue a tarefa_

Em uma conversa comum, você pede um passo de cada vez e recebe uma resposta para cada pedido. No modo persistente, o modelo recebe uma tarefa e segue trabalhando nela sozinho, sem depender de um novo pedido a cada etapa.

O tempo varia. Segundo a empresa, o modelo pode trabalhar horas na mesma tarefa e, em alguns casos, por mais de 24 horas. A expressão 'em alguns casos' importa: não é o comportamento de toda tarefa.

O recurso está disponível no Codex e na interface para desenvolvedores. Na prática, muda o método de trabalho: em vez de acompanhar cada resposta, você deixa a tarefa andando e volta depois para ver o resultado. Isso pede cuidado com o que você deixa o modelo fazer sem supervisão, como mostra a seção O que conferir.

## Entender som, vídeo e o que aparece na tela

![O modelo combina áudio, fala e o que aparece na tela do computador para entender o pedido.](figuras/04-entender-som-video-e-o-que-aparece-na-te.png)

_O modelo combina áudio, fala e o que aparece na tela do computador para entender o pedido._

Entender som e vídeo diretamente significa que o modelo recebe o áudio ou o vídeo como entrada, e não apenas um texto escrito sobre aquele conteúdo. O GPT-6.3 Astra é, segundo a empresa, o primeiro da família com essa capacidade.

A empresa também diz que o sistema combina áudio, fala e o que o usuário faz na tela do computador para entender melhor o pedido. Exemplo: Imagine que você mostra uma tela com um erro de programa e explica o problema em voz alta. Pela descrição da empresa, o modelo considera a sua fala e o que aparece na tela ao interpretar o pedido.

Segundo a empresa, o modelo também melhorou em programação, design visual e textos profissionais. São melhorias afirmadas pela OpenAI, e o uso real vai mostrar o tamanho delas.

## Para quem assina: limite triplicado

Os planos Plus, Pro, Business, Edu e Enterprise receberam o GPT-6.3 Astra logo no lançamento. A liberação foi imediata para esses planos.

Esses planos passam a ter o triplo do limite de uso da versão anterior. Limite de uso é a quantidade que você pode usar dentro do plano em um período. Triplicar significa três vezes o que a versão anterior permitia. Segundo a empresa, isso acontece sem pagar a mais.

Exemplo: Imagine que você usa o ChatGPT todos os dias e costuma chegar perto do limite do seu plano. Com o triplo do limite e a mesma assinatura, a sua margem de uso aumenta sem custo extra. A mudança vale para quem já usa o ChatGPT no dia a dia e tem um dos planos citados.

## Para quem usa a API: o preço não mudou

Na API, a cobrança é por uso: você paga conforme o volume consumido. Segundo a OpenAI, para empresas que já usam a API, o preço não mudou com o GPT-6.3 Astra. O valor por uso segue o mesmo.

Isso importa porque o custo de uma aplicação com IA depende de dois fatores: o preço por uso e o volume. Se o preço por uso continua igual, o que altera a conta é quantas vezes e com quanto conteúdo a sua aplicação chama o modelo. Esse volume continua sob o seu controle.

## Os números

Cada número abaixo tem um sentido e um limite. Leia com o que ele significa ao lado.

- 24 horas: tempo que, em alguns casos, o modo persistente pode passar de uma mesma tarefa. Não é o tempo de todas as tarefas; o anúncio fala em horas, às vezes mais de 24, e 'em alguns casos'.
- Cerca de um mês: intervalo entre o GPT-6.2 Astra e o GPT-6.3 Astra. É uma referência aproximada, não uma data de calendário.
- Triplo: aumento do limite de uso da versão anterior para os planos Plus, Pro, Business, Edu e Enterprise. Compara o novo limite com a versão anterior dentro desses planos, e não com outros modelos ou planos.
- Preço por uso da API: segue o mesmo para empresas que já usam a API. Mede o valor unitário, e não o custo total de um projeto, que depende do volume.
- Risco crítico: classificação da própria OpenAI para cibersegurança. Nas demais categorias, o risco foi classificado como alto. Não é uma nota geral de segurança do modelo.

## Os resultados contra outros modelos ainda não foram confirmados

A OpenAI afirma que o GPT-6.3 Astra supera o Claude Opus 5.5, da Anthropic, e o Gemini 4 Neon, do Google, em vários testes. Quando uma empresa compara o próprio modelo com concorrentes, o resultado depende do teste escolhido, de como ele foi feito e de quem o conduziu.

Esses resultados ainda não foram verificados de forma independente. A afirmação vem da própria empresa, e nenhum terceiro confirmou os números até agora. Até que alguém de fora teste o modelo e publique o resultado, trate a comparação como alegação da OpenAI.

Para o seu dia a dia, a regra prática é testar com as suas tarefas. Um teste de laboratório diz pouco sobre o que você precisa fazer.

## Segurança: risco crítico em cibersegurança

A OpenAI classificou o GPT-6.3 Astra com risco crítico na área de cibersegurança e com risco alto nas demais categorias. Essa classificação é feita pela própria empresa e aciona salvaguardas adicionais, que são proteções extras aplicadas ao modelo nessas áreas.

Altman disse que o sistema não deve ser visto como uma máquina capaz de se aperfeiçoar sozinha. Ele também tratou a segurança como um diferencial comercial, ou seja, um argumento para os clientes escolherem o produto.

## O que muda para você

A resposta depende de como você usa. Se você assina um dos planos citados, a mudança é o limite maior sem custo extra e o acesso ao modelo novo. Se você programa com o Codex ou com a interface para desenvolvedores, o modo persistente é o que muda o seu método de trabalho. Se você usa a API, o preço por uso segue o mesmo e o que muda a sua conta é o volume.

Exemplo: Uma pessoa que usa o ChatGPT para escrever textos profissionais e tem o plano Plus pode usar o modelo novo para isso, com o triplo do limite e sem pagar a mais. Já uma equipe que paga pela API mantém o mesmo preço por uso e precisa acompanhar quantas vezes a aplicação chama o modelo, porque é isso que define o custo total.

## O que fazer hoje

![Três passos práticos: conferir o plano, comparar o preço da API e testar o modo persistent](figuras/11-o-que-fazer-hoje.png)

_Três passos práticos: conferir o plano, comparar o preço da API e testar o modo persistent_

1. Confira se o seu plano está na lista: Plus, Pro, Business, Edu ou Enterprise. Resultado esperado: você sabe se o GPT-6.3 Astra já está liberado para a sua conta, já que a liberação foi imediata para esses planos.
2. Se você paga pela API, compare o valor por uso atual com o que vai pagar agora. Resultado esperado: você confirma que o preço por uso segue o mesmo e identifica onde o gasto pode subir, que é no volume.
3. Se você programa, abra o Codex ou a interface para desenvolvedores e teste o modo persistente em uma tarefa pequena. Resultado esperado: você vê se o modelo segue a tarefa sozinho e por quanto tempo.
4. Teste o modelo com uma tarefa sua de rotina, como um texto profissional ou uma dúvida de programação, e compare o resultado com o da versão anterior. Resultado esperado: você tem a sua própria avaliação, sem depender só dos testes divulgados pela empresa.

## O que conferir

- Fato: a OpenAI lançou o GPT-6.3 Astra em 11 de dezembro de 2026 e disse que o modo persistente pode passar de 24 horas em alguns casos.
- Alegação da empresa: a superioridade sobre o Claude Opus 5.5 e o Gemini 4 Neon em vários testes ainda não foi verificada de forma independente.
- Recorte: o triplo do limite vale para os planos citados e em relação à versão anterior. Não é um aumento para todos os usuários.
- Recorte: o preço por uso da API segue igual para quem já usa a API. O custo total depende do volume.
- Ainda não é possível afirmar que as respostas confusas do GPT-6.2 Astra foram corrigidas. Isso depende do uso no dia a dia.
- Revisão humana: tarefas longas feitas sem supervisão exigem conferência antes de usar o resultado, principalmente em código e em textos que vão ao público.

## Glossário

- API: interface que permite a um programa usar o modelo de IA, com cobrança pelo uso.
- Codex: ferramenta de programação da OpenAI, onde o modo persistente está disponível.
- Modo persistente: forma de uso em que o modelo segue trabalhando numa mesma tarefa por horas, sem depender de um pedido a cada etapa.
- Limite de uso: quantidade que um plano permite usar dentro de um período.
- Modelo principal: o modelo que a empresa destaca como carro-chefe de seus produtos.
- Salvaguardas: proteções extras aplicadas ao modelo quando um risco é classificado como alto ou crítico.
- Cibersegurança: área que trata da proteção de sistemas e dados contra ataques.
- Verificação independente: teste feito por alguém de fora da empresa, que confirma ou não um resultado divulgado.

## Para onde ir depois

- Acompanhe se o modo persistente aparece no uso real e por quanto tempo ele segue uma mesma tarefa.
- Observe se alguma avaliação independente do GPT-6.3 Astra é publicada e compare com as afirmações da empresa.
- Pratique com uma tarefa sua de rotina e registre o resultado do modelo novo e da versão anterior, lado a lado.
- Se você usa a API, monte um registro simples do volume de uso por mês, para saber o que de fato muda o seu custo.

## Além do vídeo

- A OpenAI se prepara para abrir o capital em 2027.
