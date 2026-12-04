# Agente de IA verifica cada alteração em 1 segundo com Bend

_2026-12-04 · noticia_

Esta apostila explica a Bend, linguagem de programação nova que usa prova matemática para barrar erros de código escrito por IA. Você vai entender por que a checagem rápida importa quando um agente escreve código, como a Bend compila e roda em paralelo, e o que são as leis e as provas que ela usa. No fim, você sabe instalar a Bend, configurar um agente para usá-la e rodar a checagem antes de cada commit.

## O fato

A Bend é uma linguagem de programação nova. O site oficial a apresenta como uma linguagem rápida que bloqueia erros de IA por meio de prova. Ela combina velocidade de C, paralelismo com CUDA, provas no estilo Lean e sintaxe parecida com a de Python.

A proposta é atender a quem deixa agentes de IA escrever o código. Em vez de confiar que o resultado está certo, a Bend exige que o programador declare regras que o código nunca pode quebrar e verifica, a cada mudança, se essas regras continuam valendo.

Fonte: <https://bend-lang.com>

## Por que isso importa

Quando uma IA escreve o código e ninguém mais lê, confiar nele vira aposta. O erro pode passar despercebido e aparecer só depois, já em produção. Uma forma de tirar essa aposta é a verificação formal: um programa confere, com lógica matemática, se a implementação respeita uma especificação.

Provadores como Lean e Rocq fazem isso, mas levam minutos para checar uma base de código de porte médio. Por causa disso, ninguém roda essa checagem a cada mudança feita por um agente. A checagem fica rara e o erro tem tempo de chegar ao usuário.

A ideia por trás da Bend é trazer essa checagem para o ciclo de trabalho do dia a dia. Se a verificação termina em um segundo, ela pode rodar depois de cada alteração, e não só no fim do trabalho.

Fonte: <https://bend-lang.com>

## Checagem de tipos que funciona como prova

Em muitas linguagens, o verificador de tipos confere se os valores são usados de forma coerente, por exemplo, se um número não é tratado como texto. Na Bend, o verificador de tipos é também um verificador de provas, do mesmo tipo usado em Lean e Rocq.

Na prática, isso significa que o verificador não se limita a conferir a forma do código. Ele pode confirmar que uma propriedade declarada vale para a implementação. Quem programa escreve a regra, e a prova mostra que o código a respeita. O custo aparece no esforço necessário para montar essa prova antes de liberar a mudança.

Fonte: <https://bend-lang.com>

## Checagem em um segundo

![O verificador de tipos da Bend leva no máximo um segundo, segundo o projeto.](figuras/04-checagem-em-um-segundo.png)

_O verificador de tipos da Bend leva no máximo um segundo, segundo o projeto._

Segundo o site, o verificador de tipos da Bend leva no máximo um segundo para terminar. A comparação feita pelo próprio projeto é com provadores que podem levar minutos numa base de código de porte médio.

Essa folga muda a rotina. Um agente de IA pode checar o código depois de cada alteração, e não apenas no final do trabalho. A verificação deixa de ser uma etapa rara e passa a fazer parte do ciclo normal de edição.

Fonte: <https://bend-lang.com>

## Código nativo e velocidade

A Bend compila para código nativo, ou seja, o programa vira instruções que o processador executa diretamente. Por isso, em um único núcleo, ela roda quase tão rápido quanto C.

O mesmo binário também pode rodar em dezesseis núcleos ou na GPU. Segundo o site, nesses casos o programa pode chegar a até cem vezes a velocidade de um núcleo. O ganho não é automático: ele depende de haver trabalho que possa ser dividido em partes independentes. Se a tarefa for sequencial, o ganho de paralelismo não aparece.

Fonte: <https://bend-lang.com>

## Paralelismo sem threads

![A Bend separa as chamadas, distribui as partes pelos núcleos e junta os resultados.](figuras/06-paralelismo-sem-threads.png)

_A Bend separa as chamadas, distribui as partes pelos núcleos e junta os resultados._

Em muitas linguagens, para aproveitar vários núcleos é preciso criar threads, controlar locks e escrever kernels para a GPU. A Bend dispensa isso. O programador não escreve threads, locks nem kernels.

O funcionamento é este: quando o trabalho pode ser dividido em duas partes, a Bend separa as chamadas e distribui essas partes por todos os núcleos que encontrar, inclusive os da GPU. Depois, junta os resultados. Na demonstração oficial, a função pow2 roda em 4.096 núcleos de GPU.

Fonte: <https://bend-lang.com>

## Leis que a IA não pode quebrar

![Lei declarada, prova escrita pela IA e checagem que bloqueia a mudança que quebra a lei.](figuras/07-leis-que-a-ia-nao-pode-quebrar.png)

_Lei declarada, prova escrita pela IA e checagem que bloqueia a mudança que quebra a lei._

O recurso central da Bend é o arquivo LAWS.bend, onde o programador declara leis. Uma lei é uma propriedade que deve valer sempre, para qualquer sequência de operações. No exemplo do site, a lei diz que nenhuma sequência de movimentos leva à vitória em um jogo.

Depois de declarada, a lei é provada no arquivo PROOF.bend. A IA escreve a prova. Se uma mudança quebra a lei, a checagem bloqueia a mudança, e o agente precisa tentar de novo até montar uma prova de que a lei continua valendo. Segundo o site, a intenção é que nenhuma IA consiga enviar uma linha que quebre as leis declaradas.

A demonstração mostra o efeito. Um jogo ganha um recurso novo, em que o tabuleiro dá a volta nas bordas. Sem o LAWS.bend, a mudança com erro é aceita e o bug vai para o ar. Com o LAWS.bend, a mudança é bloqueada antes de ser aceita, e o agente refaz o trabalho até a lei voltar a ser válida.

Fonte: <https://bend-lang.com>

## Os números

Os números abaixo vêm do site oficial da Bend. Cada um vale para o contexto em que foi dito, e não deve ser generalizado.

- 1 segundo: tempo máximo que o verificador de tipos leva para checar o código, segundo o projeto. Não diz quanto demora numa base muito maior do que a de porte médio citada.
- Quase a velocidade de C: refere-se a um único núcleo. Não é uma medida de desempenho em todos os programas.
- O ganho nesse caso depende de a tarefa poder ser dividida.
- É um teto, não uma média esperada.
- 4.096 núcleos de GPU: número de núcleos em que a demonstração da função pow2 roda. Mostra a escala do paralelismo naquele exemplo, não garante o mesmo ganho em qualquer código.

Fonte: <https://bend-lang.com>

## O que muda para você

Se você usa agentes de IA para escrever código, a mudança prática é esta: a checagem passa a poder ser rápida o bastante para rodar a cada alteração. O erro é pego perto de onde foi cometido, e não semanas depois.

Exemplo: você pede a um agente uma função que calcula o total de um pedido e declara como lei que o total nunca pode ser negativo. Quando o agente altera o código para aplicar um desconto, a checagem roda. Se a alteração produz total negativo, a mudança é bloqueada e o agente precisa ajustar o código até a prova passar.

A lei é o que você decide que nunca pode quebrar. Antes de pedir o resto do sistema ao agente, vale escrever essas regras primeiro, porque elas são o que a checagem vai proteger.

Fonte: <https://bend-lang.com>

## O que fazer hoje

1. Instale a Bend com o comando abaixo. Resultado esperado: a instalação termina sem erro e o comando bend fica disponível no terminal.
2. Abra o arquivo AGENTS.md do seu projeto e adicione o bloco de instruções mostrado na seção de configuração. Resultado esperado: o agente passa a ter as instruções de uso da Bend ao trabalhar no projeto.
3. Peça ao agente que escreva, em LAWS.bend, as leis que nunca podem quebrar. Resultado esperado: o arquivo existe e contém as leis declaradas.
4. Antes de cada commit, rode a checagem da prova com o comando de checagem. Resultado esperado: se a prova passar, o commit segue; se uma lei for quebrada, a checagem aponta a falha.

```
curl -fsSL https://bend-lang.com/install.sh | sh
```

Fonte: <https://bend-lang.com>

## Configurar o agente

O site indica adicionar o bloco abaixo ao AGENTS.md. Ele diz ao agente como usar a Bend: aprender a linguagem com o guia, manter as regras importantes em LAWS.bend, rodar a checagem antes de cada commit e paralelizar o código sempre que possível.

Depois de configurar o arquivo, basta pedir ao agente que use a Bend. As instruções ficam no projeto, então valem para as próximas tarefas.

```
When using Bend:
- run `bend guide` to learn it
- use `LAWS.bend` to keep important rules
- run `bend PROOF.bend` before committing
- parallelize the code whenever possible
```

Fonte: <https://bend-lang.com>

## Comandos principais

O comando bend guide imprime o guia completo da linguagem. É o primeiro lugar para consultar a sintaxe e as regras. O agente também é orientado a usá-lo para aprender a Bend.

O comando bend PROOF.bend roda a checagem das provas do arquivo PROOF.bend. A regra do projeto é rodá-lo antes de cada commit, para que nenhuma mudança que quebre as leis chegue ao repositório.

```
bend guide
bend PROOF.bend
```

Fonte: <https://bend-lang.com>

## O que conferir

- A Bend está em desenvolvimento. O próprio projeto avisa que podem aparecer erros e pede que eles sejam reportados. Se algo der errado, o site orienta a abrir uma issue.
- O site indica que a Bend funciona melhor no back-end, em Linux e em macOS. Antes de adotar em outro contexto, confira se o seu ambiente se encaixa nessa indicação.
- O ganho de velocidade depende de a tarefa poder ser dividida em partes independentes. Em código sequencial, o paralelismo não acelera o programa.
- A prova só cobre o que está declarado na lei. Uma propriedade que você não escreveu como lei não é protegida pela checagem.
- Os números de velocidade vêm do próprio projeto. Teste no seu código antes de contar com eles.

Fonte: <https://bend-lang.com>

## Glossário

- Lei (law): propriedade que o código nunca pode quebrar, declarada no arquivo LAWS.bend.
- Prova: argumento matemático verificado por computador que confirma que o código respeita uma lei.
- Verificador de tipos: parte do compilador que confere se o código é coerente. Na Bend, ele também verifica provas.
- Provador: ferramenta que checa provas matemáticas, como Lean e Rocq.
- Código nativo: programa traduzido para instruções que o processador executa diretamente.
- Núcleo: unidade de processamento que pode executar partes do programa ao mesmo tempo.
- GPU: processador gráfico, que tem milhares de núcleos e pode executar partes do programa em paralelo.
- CUDA: tecnologia da NVIDIA que permite programar a GPU para cálculos gerais.
- AGENTS.md: arquivo com instruções para agentes de IA que trabalham no projeto.

## Para onde ir depois

- Leia o guia completo da linguagem com o comando bend guide e pratique escrevendo pequenas funções.
- Escreva uma lei simples para uma regra do seu projeto e veja a checagem barrar uma mudança que a quebre.
- Consulte o site oficial, bend-lang.com, para acompanhar as novidades da linguagem.
- Leia o arquivo GUIDE.md, que contém a linguagem inteira, e os artigos BendTT, sobre a teoria de tipos da linguagem, e BendRT, sobre o runtime paralelo para CPUs e GPUs.

Fonte: <https://bend-lang.com>

## Além do vídeo

- O guia completo da linguagem está no arquivo GUIDE.md, disponível também pelo comando bend guide.
- O artigo BendTT descreve a teoria de tipos dependentes afins, que é o núcleo da linguagem.
- O artigo BendRT descreve o runtime paralelo que executa o programa em CPUs e GPUs.
- A Bend funciona melhor no back-end e em Linux e macOS, segundo o site.
- O site orienta que, se algo der errado, se peça ao agente que abra uma issue no projeto.
- O site sugere pedir ao agente que escreva leis para tudo que nunca pode quebrar e que paralelize tudo que deve rodar rápido.
