# Acabou a espera de minutos por tarefa simples no Antigravity

_2026-11-30 · reportagem_

Esta apostila explica como o Orchestrator, no Antigravity, faz dois modelos do Gemini 4 trabalharem juntos na mesma tarefa: um planeja a arquitetura e o outro, o Hydra Gen, executa as alterações com rapidez. Você vai entender por que essa divisão reduz a espera em tarefas grandes, o que ela consome da cota de tokens e onde ela não resolve sozinha. Ao final, saberá usar o recurso, conferir o plano antes da execução e identificar os limites do modelo executor. Também verá quais nomes de modelos a documentação oficial recomenda hoje para novos projetos.

## O fato

![O Orchestrator liga os modelos Argon, Neon, Carbon e o executor Hydra Gen.](figuras/01-o-fato.png)

_O Orchestrator liga os modelos Argon, Neon, Carbon e o executor Hydra Gen._

O Google apresentou a família Gemini 4 com modelos separados por função. Argon, Neon e Carbon ficam com o raciocínio e o planejamento. O Hydra Gen fica com a execução em alta velocidade.

No Antigravity, a função Orchestrator coordena os dois tipos de modelo. Um modelo mais forte analisa o projeto, toma as decisões difíceis de engenharia e delega a execução repetitiva ao Hydra Gen. Ele aplica as alterações e roda comandos, e tudo acontece dentro da mesma tarefa, sem que você precise trocar de modelo manualmente.

## Por que isso importa

![Antes, um modelo fazia tudo; depois, planejamento e execução ficam separados.](figuras/02-por-que-isso-importa.png)

_Antes, um modelo fazia tudo; depois, planejamento e execução ficam separados._

Programar com IA tem uma etapa difícil e uma etapa repetitiva. A etapa difícil é planejar a arquitetura de uma mudança grande sem quebrar partes do projeto. A etapa repetitiva é escrever o código em cada arquivo, depois que o plano já existe.

Quando um único modelo pesado faz as duas coisas, a fila de raciocínio fica ocupada também com trabalho braçal. Por isso, tarefas simples podiam levar minutos mesmo com a lógica do pedido clara. Separar as funções ataca exatamente esse gargalo.

## Quem planeja e quem executa

Planejar é decidir o que será feito e como as partes do projeto se encaixam. Nessa função, a família apresentada traz Argon, Neon e Carbon, voltados ao raciocínio e ao planejamento.

Executar é aplicar o plano: alterar cada arquivo e rodar os comandos necessários. Essa parte é rápida e repetitiva, e é onde o Hydra Gen atua. A separação faz sentido porque cada tipo de trabalho pede uma qualidade diferente: profundidade para decidir, velocidade para aplicar.

## Como o Orchestrator coordena a dupla

![O Orchestrator recebe a tarefa e delega a execução repetitiva ao Hydra Gen.](figuras/04-como-o-orchestrator-coordena-a-dupla.png)

_O Orchestrator recebe a tarefa e delega a execução repetitiva ao Hydra Gen._

O Orchestrator é o mecanismo que liga as duas partes. Ele recebe a tarefa, envia a análise e as decisões de arquitetura ao modelo planejador e, em seguida, delega a execução repetitiva ao Hydra Gen.

Para quem usa, o que muda é o fluxo. A pessoa descreve a mudança grande e acompanha o resultado, sem precisar escolher um modelo para cada etapa. A coordenação acontece dentro da mesma tarefa.

## O que a cota de tokens tem a ver com isso

Token é a unidade em que o modelo mede o texto que lê e escreve. A cota de tokens é o limite de consumo disponível para o seu uso. Quanto mais tokens um modelo gasta, mais rápido a cota diminui.

O Hydra Gen aplica alterações e executa comandos gastando apenas uma fração da cota de tokens. Como o trabalho repetitivo sai da conta do modelo pesado, o planejamento deixa de competir com a execução pelo mesmo limite. Não há um número de consumo associado a essa afirmação, então o ganho deve ser entendido em termos relativos.

## Os limites desse desenho

O Hydra Gen recebe o plano pronto e executa rápido. Ele não assume decisões complexas de engenharia sozinho. Por isso, a qualidade da arquitetura continua dependendo do modelo planejador.

Se o planejamento falhar, a velocidade da execução não salva o resultado: o executor aplicará com rapidez um plano ruim. Velocidade reduz a espera, mas não substitui o raciocínio.

## Exemplo: uma mudança grande no projeto

Imagine que você quer trocar a forma como um módulo do seu projeto guarda dados, e esse módulo é usado em vários arquivos. Essa mudança exige pensar primeiro em quais partes serão afetadas e em qual ordem alterá-las.

Com a divisão de funções, o planejador define essa estrutura antes de qualquer edição. Depois, o Hydra Gen aplica a alteração arquivo por arquivo. O resultado esperado é um fluxo contínuo, em que a espera se concentra no planejamento e a execução acompanha o plano sem fila longa.

## O que fazer

1. 1. Abra o Antigravity e ative a função Orchestrator. Resultado esperado: a tarefa passa a ser coordenada entre o modelo planejador e o Hydra Gen.
2. 2. Descreva uma mudança grande no projeto, com o objetivo claro. Resultado esperado: o planejador analisa o projeto e define a arquitetura antes de qualquer alteração.
3. 3. Acompanhe a execução depois que o plano estiver pronto. Resultado esperado: o Hydra Gen aplica as alterações arquivo por arquivo e roda os comandos necessários, sem trocar de modelo na mão.

## O que conferir

Antes de confiar no resultado, leia o plano de arquitetura. A execução rápida segue o plano; ela não corrige um planejamento errado. Sinal de alerta: o plano deixa de fora partes do projeto que serão afetadas pela mudança.

Os nomes de modelos mudam com o tempo. A documentação oficial do Gemini API indica, para novos projetos, o uso dos modelos mais recentes 3.5 Flash-Lite ou 3.8 Flash, mantendo capacidade para os fluxos de trabalho já em andamento. Essa lista oficial é a referência para escolher modelos em projetos novos.

Fonte: <https://ai.google.dev/gemini-api/docs/models?hl=pt-br>

## Glossário

- Orchestrator: função do Antigravity que coordena um modelo planejador e o modelo executor na mesma tarefa.
- Hydra Gen: modelo da família Gemini 4 focado na execução em alta velocidade.
- Argon, Neon e Carbon: modelos da família Gemini 4 voltados ao raciocínio e ao planejamento.
- Planejador: modelo que analisa o projeto, decide a arquitetura e define o plano.
- Executor: modelo que aplica o plano nos arquivos e roda os comandos.
- Token: unidade que o modelo usa para medir o texto que lê e escreve.
- Cota de tokens: limite de consumo de tokens disponível para o seu uso.
- Arquitetura: a estrutura de partes do projeto e a forma como elas se relacionam.

## Para onde ir depois

- Teste o Orchestrator em uma mudança pequena primeiro, para comparar o plano com o resultado.
- Depois, use uma mudança maior e observe em quais momentos a espera diminui e em quais o planejamento precisa de ajuste.
- Acompanhe a documentação oficial do Gemini API para ver os modelos recomendados em cada momento.

## Além do vídeo

- O segredo do recurso não é escolher um só modelo, e sim colocar dois deles para trabalhar juntos na mesma tarefa.
- A parte mais difícil de uma mudança grande é planejar a arquitetura sem quebrar nada do projeto.
- Escrever as linhas de código em cada arquivo é trabalho braçal, depois que o plano está pronto.
- O Orchestrator usa um modelo mais forte para analisar o projeto e tomar as decisões difíceis de engenharia.
- A tarefa de planejamento e a de execução ficam em funções separadas dentro da família Gemini 4.
