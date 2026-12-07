# Claude escreve, Codex revisa: o diff inteiro antes do merge

_2026-12-07 · reportagem_

Esta apostila explica por que revisar o diff inteiro de um branch antes do merge ganhou força entre quem programa com agentes de IA. Você vai entender o problema de o agente acrescentar código em vez de substituir o que já existia, por que a revisão no fim costuma pegar o que a revisão tarefa por tarefa deixa passar, e como fazer essa passada com um segundo modelo. Ao terminar, você sabe montar a revisão do conjunto de mudanças contra a main e ler os apontamentos antes de juntar o código.

## O fato

Revisar código escrito por IA foi um dos assuntos mais discutidos entre desenvolvedores no último mês. Em fóruns como o r/ChatGPTCoding, um dos relatos mais citados descreve o agente que resolve bem a tarefa local, mas bagunça o todo: ele acrescenta código em vez de substituir o que já existia.

A saída mais recomendada nessas discussões é outra. Em vez de revisar cada tarefa separadamente, um segundo modelo revisa o diff inteiro do branch, contra a main, antes de a tarefa ser dada por pronta.

Na demonstração desta pauta, o Claude escreve a mudança e o Codex faz a revisão do conjunto.

## Por que isso importa

Para entender a prática, é preciso conhecer quatro termos. O branch é uma linha separada de trabalho, onde as mudanças de uma tarefa ficam isoladas do resto do projeto. A main é a linha principal, a versão que está em uso. O diff é o conjunto de diferenças entre duas versões: mostra o que foi acrescentado, alterado e removido. O merge é a junção do branch à main.

Revisar o diff contra a main significa olhar tudo o que o branch muda de uma vez. Isso importa porque uma mudança pode estar correta sozinha e ainda assim quebrar a coerência do conjunto, por exemplo quando duas partes do código fazem a mesma coisa de formas diferentes.

## O problema: acrescentar em vez de substituir

O problema relatado não está na tarefa isolada, que costuma sair certa. O efeito aparece no todo. O agente adiciona uma versão nova de uma parte do código e deixa a antiga no lugar, então o código velho fica ao lado do novo.

Por isso olhar só a última tarefa não basta. Cada pedaço pode parecer razoável quando visto sozinho, e o problema só fica visível quando se olha o conjunto de mudanças do branch.

## A divisão: um escreve, outro revisa

![Um modelo escreve a mudança e outro, depois, revisa o branch inteiro contra a main.](figuras/04-a-divisao-um-escreve-outro-revisa.png)

_Um modelo escreve a mudança e outro, depois, revisa o branch inteiro contra a main._

A prática separa dois papéis. Um modelo escreve a mudança. Outro entra depois, só para revisar. Quem revisa não é quem escreveu, o que dá uma leitura com outro ponto de partida.

Na demonstração, o Claude faz o papel de quem escreve e o Codex faz o de quem revisa o branch inteiro contra a main.

## Revisão no fim, não tarefa por tarefa

![A revisão deixa de ser tarefa por tarefa e passa a ser uma passada só sobre o conjunto.](figuras/05-revisao-no-fim-nao-tarefa-por-tarefa.png)

_A revisão deixa de ser tarefa por tarefa e passa a ser uma passada só sobre o conjunto._

Na prática, a revisão de cada pedaço dá lugar a uma passada só sobre o conjunto. Você deixa o agente trabalhar, junta todas as tarefas no branch e pede a revisão no fim, antes de dar o trabalho por pronto.

Exemplo: você pede ao agente que mude a forma como um cadastro é validado em três tarefas seguidas. Na revisão de cada tarefa, cada alteração parece correta. No diff do branch inteiro, a validação nova e a antiga aparecem lado a lado, e o problema fica visível.

Essa passada também encaixa em outra dúvida frequente nas discussões: como entender e revisar um código que a pessoa não escreveu. Um segundo modelo ajuda a ler o que chegou ao projeto.

## Como fazer a revisão do branch

![Passos da revisão do branch: do fim das tarefas à decisão sobre cada apontamento.](figuras/06-como-fazer-a-revisao-do-branch.png)

_Passos da revisão do branch: do fim das tarefas à decisão sobre cada apontamento._

1. Deixe o agente terminar todas as tarefas do branch. Resultado esperado: todas as mudanças estão no mesmo branch e a junção com a main ainda não foi feita.
2. Abra o diff do branch contra a main. Resultado esperado: você vê o conjunto inteiro de mudanças, não só a última tarefa.
3. Peça a um segundo modelo a revisão do diff inteiro. Na demonstração, esse papel é do Codex. Resultado esperado: uma lista de pontos que a primeira passada deixou passar.
4. Leia cada apontamento e decida o que corrigir. Resultado esperado: nenhum apontamento fica sem decisão.
5. Só depois de tratar os apontamentos, junte o branch na main. Resultado esperado: o merge acontece com o conjunto já revisado.

## O que conferir

O ganho descrito nos relatos é prático e vem de quem usou a abordagem. Trate-o como ponto de partida, não como garantia de que nenhum erro vai passar.

- A revisão enxerga o que o diff mostra e nada além disso. Lógica que depende de outros arquivos ou de contexto fora do branch pode não aparecer na leitura.
- Um segundo modelo pode deixar algo passar. Ele cobre o que a revisão de cada tarefa costuma perder, mas não substitui a sua leitura do código.
- Os apontamentos são sugestões. Quem responde pelo código decide o que corrigir e o que aceitar.
- Antes de juntar na main, confirme que o diff que você revisou é o mesmo que será juntado.

## Glossário

- Agente de IA: programa que recebe uma tarefa e executa passos sozinho, como escrever e alterar arquivos de código.
- Branch: linha separada de trabalho, onde as mudanças de uma tarefa ficam isoladas do restante do projeto.
- Diff: conjunto de diferenças entre duas versões do código, com o que foi acrescentado, alterado e removido.
- Main: linha principal do projeto, a versão que está em uso.
- Merge: junção das mudanças de um branch à main.
- Revisão de código: leitura feita por outra pessoa ou outro modelo para encontrar erros, incoerências e pontos a corrigir antes de juntar o código.

## Para onde ir depois

- Abra o diff de um branch seu antes do próximo merge e leia a mudança inteira, não só a última alteração.
- Experimente a passada de revisão com um segundo modelo em uma tarefa pequena e compare o que cada passada encontrou.
- Anote os erros que aparecem só no conjunto, para reconhecê-los na próxima tarefa com agente.

## Além do vídeo

- Nas discussões, há também a pergunta sobre como entender e revisar código que a pessoa não escreveu. No vídeo o tema aparece só como menção, sem desenvolvimento.
