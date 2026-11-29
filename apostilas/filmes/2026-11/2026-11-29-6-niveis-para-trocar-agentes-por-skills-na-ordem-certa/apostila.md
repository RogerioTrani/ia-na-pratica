# 6 níveis para trocar agentes por skills, na ordem certa

_2026-11-29 · filme_

Esta apostila explica o anúncio de dois engenheiros da Anthropic, que disseram ter deixado de construir agentes para construir skills. Você vai entender a diferença entre as duas abordagens e por que a troca muda a forma de escrever e organizar o trabalho com IA. Também vai ver que a adoção segue seis níveis oficiais, em ordem, e como começar pelo primeiro degrau. No fim, saberá onde conferir a documentação e quais passos dar nos próximos dias.

## O fato

Em um evento, dois engenheiros da Anthropic subiram ao palco e disseram que pararam de construir agentes e passaram a construir skills. A mudança foi anunciada publicamente na documentação oficial de Skills, mantida pela Anthropic.

A troca não é só uma mudança de nome. Ela altera o que a equipe escreve, como testa e como mede o resultado. Quem desenvolve com IA sente o efeito no dia a dia, porque o método de entregar um trabalho muda junto com a ferramenta.

Fonte: <https://docs.anthropic.com/en/docs/agents-and-tools/skills>

## Por que isso importa

![Um agente recebe um objetivo, decide passo a passo e tem cada decisão depurada.](figuras/02-por-que-isso-importa.png)

_Um agente recebe um objetivo, decide passo a passo e tem cada decisão depurada._

Um agente é um sistema que recebe um objetivo e decide, passo a passo, o que fazer para chegar lá. Para que ele funcione bem, quem o constrói precisa orquestrar o comportamento: definir o fluxo, prever decisões e, quando algo sai errado, depurar cada decisão tomada pelo sistema. Esse trabalho cresce rápido à medida que o agente ganha tarefas.

Uma skill segue outra lógica. Ela empacota um conhecimento específico, como um procedimento ou uma forma correta de fazer algo, e o modelo consulta esse conhecimento na hora em que precisa dele. Em vez de montar um sistema inteiro para cada caso, a equipe organiza blocos de conhecimento reutilizáveis.

## Os seis níveis

A adoção de skills é apresentada pela Anthropic em seis níveis oficiais. Cada nível marca uma etapa da adoção, e a sequência importa: o nível seguinte pressupõe o anterior. Ao seguir a ordem, você evita começar pelo meio e refazer depois o que já estava pronto.

O primeiro degrau é o básico de chamadas externas, ponto de partida para quem ainda está no modelo de agentes. A partir dele, a adoção avança para as etapas seguintes, descritas no PDF oficial, que traz os seis níveis e a ordem completa.

Escolher um degrau definido, em vez de decidir no achismo por onde começar, é o principal ganho da sequência. Ela dá um critério para saber o que fazer agora e o que deixar para depois.

## O que muda para você

![Antes, cada projeto começava do zero; agora parte de um bloco reutilizável.](figuras/04-o-que-muda-para-voce.png)

_Antes, cada projeto começava do zero; agora parte de um bloco reutilizável._

Imagine que você mantém uma rotina de trabalho com IA que se repete em vários projetos. Hoje, cada projeto começa do zero, com instruções reescritas e testes refeitos. Com a lógica de skills, o conhecimento que se repete vai para um bloco reutilizável, e cada novo projeto parte dele.

Exemplo: uma equipe que sempre revisa código com os mesmos critérios pode transformar esses critérios em uma skill. Nos projetos seguintes, o modelo consulta essa skill em vez de receber as mesmas instruções de novo. O ganho está em não refazer o trabalho, e não em uma promessa de resultado.

## O que fazer hoje

![Quatro passos: ler a documentação, abrir o PDF, identificar o nível e escolher tarefa.](figuras/05-o-que-fazer-hoje.png)

_Quatro passos: ler a documentação, abrir o PDF, identificar o nível e escolher tarefa._

1. 1. Abra a documentação oficial de Skills da Anthropic no endereço https://docs.anthropic.com/en/docs/agents-and-tools/skills. Resultado esperado: você encontra a página que explica skills e como elas são usadas.
2. 2. Acesse o PDF oficial com os seis níveis, disponível no link do vídeo. Resultado esperado: você vê o sumário com os seis níveis numerados em ordem.
3. 3. Identifique qual dos seis níveis descreve a sua situação atual. Resultado esperado: você sabe em qual degrau começar e qual é o próximo.
4. 4. Escolha uma tarefa real que se repete e registre as instruções que você precisa dar sempre. Resultado esperado: você tem a lista de conhecimento que pode virar uma skill.

## O que conferir

- O anúncio veio de uma apresentação em palco. O fato confirmado é a troca de método declarada pelos engenheiros; o ganho de tempo em cada projeto depende do caso e precisa ser medido na sua rotina.
- Os seis níveis e a ordem de adoção estão no documento oficial.
- Skill não substitui revisão humana. Antes de confiar em uma saída, confira se o conhecimento empacotado está correto e atualizado para o seu caso.
- Separe fato de hipótese: o que a Anthropic afirmou está na documentação e no anúncio; o que você espera ganhar com a troca é uma hipótese a ser testada.

## Glossário

- Agente: sistema que recebe um objetivo e decide, passo a passo, quais ações tomar para chegar até ele.
- Skill: bloco de conhecimento empacotado que o modelo consulta quando precisa de uma instrução ou procedimento específico.
- Orquestração: organização do fluxo de passos e decisões de um sistema, definindo a ordem e as condições de cada ação.
- Depuração: processo de encontrar e corrigir o motivo de um comportamento errado no sistema.
- Degrau (nível): etapa da adoção de skills, com ordem fixa dentro dos seis níveis oficiais.

## Para onde ir depois

- Leia a documentação oficial de Skills da Anthropic: https://docs.anthropic.com/en/docs/agents-and-tools/skills
- Abra o PDF oficial com os seis níveis e siga a ordem para escolher o seu primeiro degrau.
- Pratique: escolha uma tarefa que se repete na sua rotina, transforme as instruções dela em um bloco de conhecimento e compare como o trabalho muda nas três próximas execuções.
