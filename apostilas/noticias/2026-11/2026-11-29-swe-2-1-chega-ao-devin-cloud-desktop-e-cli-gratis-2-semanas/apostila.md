# SWE-2.1 chega ao Devin Cloud, Desktop e CLI — grátis 2 semanas

_2026-11-29 · noticia_

Esta apostila explica o SWE-2.1, o novo modelo de código da Cognition, disponível no Devin Cloud, no Devin Desktop e no Devin CLI. Você vai entender como o modelo foi treinado, o que significam os ganhos anunciados sobre o SWE-2 e como o SWE-2.1 Lightning e o SWE-2.1 Cyber se diferenciam do modelo principal. Também vai saber quem tem acesso gratuito e até quando, além de listar e trocar de modelo com o comando oficial. Ao final, você terá um caminho prático para comparar o SWE-2.1 com o modelo que já usa, com os testes do seu próprio projeto.

## O fato

Em 24 de novembro de 2026, a Cognition anunciou o SWE-2.1, o modelo de código mais recente da empresa. A Cognition é a criadora do Devin, que se apresenta como o primeiro engenheiro de software de IA.

O SWE-2.1 já está disponível no Devin Cloud, no Devin Desktop e no Devin CLI. Junto com ele, a empresa apresentou duas variações: o SWE-2.1 Lightning, com foco em velocidade, e o SWE-2.1 Cyber, especializado em cibersegurança. Cada uma tem seção própria nesta apostila, porque o acesso e a finalidade mudam de uma para outra.

Os planos Devin Pro, Max e Teams ganham acesso gratuito no Devin Desktop e no Devin CLI até 8 de dezembro. A gratuidade não cobre o SWE-2.1 Lightning.

Fonte: <https://cognition.com/blog/swe-2-1>

## Por que isso importa

Um modelo de código é uma inteligência artificial treinada para ler, escrever e alterar programas. Sozinho, ele apenas gera texto. Quando é colocado dentro de um agente, como o Devin, passa a executar tarefas em etapas: abre arquivos, altera trechos de código e pode rodar testes para verificar o resultado.

Trocar de modelo muda o motor do agente. O modelo decide a qualidade das alterações, a velocidade com que elas aparecem e a forma como o agente segue as instruções. Duas ferramentas com a mesma interface podem entregar resultados bem diferentes quando o modelo muda.

Dois termos voltam ao longo desta apostila. Um pull request (PR) é um pedido para incorporar uma mudança de código ao projeto principal, e o merge é o ato de aceitar esse pedido. Saber essa diferença ajuda a entender por que um dos benchmarks do anúncio pergunta se o PR deveria ser aceito.

## Como o SWE-2.1 foi treinado

![Aprendizado por reforço: o modelo tenta a tarefa, recebe recompensa e ajusta o comportamen](figuras/03-como-o-swe-2-1-foi-treinado.png)

_Aprendizado por reforço: o modelo tenta a tarefa, recebe recompensa e ajusta o comportamen_

O SWE-2.1 segue a receita do antecessor. O anúncio diz que, como o SWE-2, ele foi treinado com aprendizado por reforço puro sobre o Kimi K3.

Aprendizado por reforço é um método em que o modelo tenta resolver tarefas e recebe uma recompensa quando o resultado é bom. Com o tempo, ele ajusta o comportamento para repetir o que funcionou e evitar o que falhou. Em tarefas de código, o resultado pode ser verificado, por exemplo, se um programa passa ou não nos testes.

Segundo o anúncio, o SWE-2.1 traz ganhos grandes sobre o SWE-2 em uma ampla gama de benchmarks. Benchmark é um conjunto padronizado de tarefas com critérios fixos, usado para comparar modelos. Um ganho em benchmark indica desempenho melhor naquelas tarefas, mas não garante o mesmo resultado no seu projeto.

Fonte: <https://cognition.com/blog/swe-2-1>

## SWE-2.1 Lightning: velocidade com inteligência quase de fronteira

O SWE-2.1 Lightning é oferecido pela parceria da Cognition com a Cerebras. O anúncio descreve inteligência quase de fronteira com velocidade dez vezes maior (10x).

Modelo de fronteira é o termo para os modelos mais capazes disponíveis em um dado momento. Quase de fronteira significa que o Lightning fica perto desse nível, sem ser declarado igual a ele. Na prática, cada tarefa termina bem antes e a sessão com o agente fica mais fluida. Quem espera a resposta a cada passo sente essa diferença logo de início.

Velocidade indica o tempo da tarefa, mas não diz se o código ficou melhor. Use o Lightning quando o tempo de resposta for a prioridade, e compare a qualidade das alterações com os testes do seu projeto. Essa versão não entra na gratuidade.

Fonte: <https://cognition.com/blog/swe-2-1>

## Gratuidade até 8 de dezembro

![Linha do tempo: anúncio em 24 de novembro e fim da gratuidade em 8 de dezembro.](figuras/05-gratuidade-ate-8-de-dezembro.png)

_Linha do tempo: anúncio em 24 de novembro e fim da gratuidade em 8 de dezembro._

Os planos Devin Pro, Max e Teams têm acesso gratuito ao SWE-2.1 no Devin Desktop e no Devin CLI até 8 de dezembro. O anúncio original falava em duas semanas a partir do lançamento, prazo que termina nessa data.

Se o seu time está em um desses planos, esse é o período para testar o modelo sem custo nessas duas superfícies. A condição gratuita citada vale no Devin Desktop e no Devin CLI, e o SWE-2.1 Lightning fica fora dela.

Fonte: <https://docs.devin.ai/desktop/models>

## FrontierCode 2.0: a pergunta do merge

O FrontierCode 2.0 é um benchmark da Cognition que mede se um pull request deveria ser aceito. Em vez de perguntar apenas se o código roda, ele se aproxima da decisão que um revisor toma antes do merge.

No modo de raciocínio máximo, o SWE-2.1 se aproxima dos modelos de fronteira nesse teste. Raciocínio máximo é a configuração em que o modelo usa o maior nível de raciocínio disponível antes de responder. O resultado vale para esse modo, e o anúncio não o estende a outros.

Para quem revisa código todos os dias, essa pergunta pesa mais que um placar isolado, porque o trabalho termina na aceitação ou na recusa de uma mudança.

Fonte: <https://cognition.com/blog/frontier-code-2.0>

## SWE-2.1 Cyber: versão para cibersegurança

O SWE-2.1 Cyber é o primeiro modelo da Cognition especializado em cibersegurança. Ele traz salvaguardas, que são restrições de comportamento, voltadas a um conjunto restrito de atividades de alto risco. A calibragem busca deixar a maior parte do trabalho legítimo sem alteração, inclusive a defesa cibernética.

Por enquanto, o acesso é somente para clientes Devin Security. Se você trabalha com segurança, confirme se sua conta faz parte desse grupo antes de planejar o uso.

Fonte: <https://cognition.com/blog/swe-2-1>

## Os números

- 10x: dez vezes a velocidade anunciada para o SWE-2.1 Lightning. Indica o tempo da tarefa. Para saber a qualidade do código, use os testes.
- 8 de dezembro: fim da gratuidade para os planos Pro, Max e Teams no Devin Desktop e no Devin CLI.
- Duas semanas: prazo original da gratuidade no anúncio, que termina em 8 de dezembro.
- Quase de fronteira: o Lightning fica perto dos modelos mais capazes, sem ser declarado igual a eles.
- Raciocínio máximo: modo em que o SWE-2.1 se aproxima dos modelos de fronteira no FrontierCode 2.0.

## O que muda para você

Se você usa o Devin para corrigir bugs ou criar funções, o SWE-2.1 é uma alternativa para testar, principalmente no período gratuito. A mudança aparece no modelo escolhido, e o restante do fluxo continua igual.

Exemplo: imagine que você mantém um projeto com testes automatizados e usa o Devin CLI para pedir correções. Durante a gratuidade, você troca o modelo para o SWE-2.1, pede as mesmas correções que costuma pedir e registra quantas passam nos testes e quanto tempo cada uma leva. Depois compara com o modelo anterior. Se o SWE-2.1 passar mais testes no seu código, a troca tem base. Se não passar, o ganho do anúncio não se transfere para o seu caso.

O SWE-2.1 Lightning exige avaliar se a velocidade compensa, e o SWE-2.1 Cyber fica restrito aos clientes Devin Security.

## Comando para listar os modelos da sua conta

O comando abaixo lista os modelos disponíveis na sua conta, conforme a documentação de comandos do Devin CLI. Use a lista para confirmar quais modelos aparecem para você antes de trocar.

```
devin models list
```

Fonte: <https://docs.devin.ai/cli/reference/commands>

## O que fazer hoje

1. Confirme se o seu plano é Devin Pro, Max ou Teams. Onde: na conta do Devin. Resultado esperado: seu plano aparece com um desses nomes, o que habilita a gratuidade.
2. Abra o Devin Desktop ou o Devin CLI. Resultado esperado: o agente abre e fica pronto para uso.
3. Rode `devin models list` no terminal. Resultado esperado: a lista de modelos da sua conta aparece, e você confere se o SWE-2.1 está nela.
4. Troque o modelo pelo seletor de modelos do Devin Desktop ou do Devin CLI. Resultado esperado: o SWE-2.1 aparece selecionado como modelo do agente.
5. Rode os testes do seu projeto com o SWE-2.1 e com o modelo que você usa hoje. Resultado esperado: você tem dois resultados lado a lado para decidir a troca.

## O que conferir

- Os ganhos sobre o SWE-2 são descritos de forma geral, em uma ampla gama de benchmarks. Trate-os como indicação e confirme com os testes do seu projeto.
- A gratuidade vale para os planos Pro, Max e Teams, no Devin Desktop e no Devin CLI, até 8 de dezembro. O SWE-2.1 Lightning fica fora dela.
- O SWE-2.1 Cyber tem acesso somente para clientes Devin Security por enquanto.
- Velocidade não garante qualidade. O Lightning é mais rápido, mas o anúncio fala em inteligência quase de fronteira, sem dizer que é igual a ela.
- O resultado do FrontierCode 2.0 vale para o modo de raciocínio máximo.
- A decisão de aceitar um pull request continua com você. O benchmark mede a pergunta, mas a revisão humana do código é o que aprova a mudança.

## Glossário

- Agente de código: programa que usa um modelo de IA para executar tarefas em um projeto, como ler arquivos, alterar código e rodar testes.
- Aprendizado por reforço: método de treino em que o modelo tenta resolver tarefas e ajusta o comportamento conforme recebe recompensas.
- Benchmark: conjunto padronizado de tarefas e critérios usado para comparar modelos.
- Cerebras: empresa parceira da Cognition na oferta do SWE-2.1 Lightning.
- Devin CLI: versão do Devin que funciona pelo terminal.
- Merge: aceitação de um pull request, que incorpora a mudança ao código principal.
- Modelo de fronteira: modelo entre os mais capazes disponíveis em um dado momento.
- Pull request (PR): pedido para incorporar uma mudança de código ao projeto principal.
- Raciocínio máximo: configuração em que o modelo usa o maior nível de raciocínio disponível antes de responder.
- Salvaguarda: restrição de comportamento que impede o modelo de ajudar em certas atividades de alto risco.

## Para onde ir depois

- Anúncio oficial do SWE-2.1 (Cognition): https://cognition.com/blog/swe-2-1
- Documentação de modelos do Devin Desktop: https://docs.devin.ai/desktop/models
- Documentação de comandos do Devin CLI: https://docs.devin.ai/cli/reference/commands
- FrontierCode 2.0 (Cognition): https://cognition.com/blog/frontier-code-2.0
- Anúncio da Cognition no X: https://x.com/cognition/status/2125305684698804673
- Próximo passo: compare o SWE-2.1 com o modelo que você usa hoje, nos testes do seu projeto, e registre a diferença em tempo e em testes aprovados.
- Praticar: repita a comparação com uma correção de bug e com a criação de uma função, para ver se o resultado se mantém.
