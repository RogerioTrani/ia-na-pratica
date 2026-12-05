# Até Perplexity e Cloudflare tiveram viés da China em decisões

_2026-12-05 · noticia_

Este material mostra que modelos de decisão da Perplexity e da Cloudflare apresentaram viés ligado à China, e que a correção foi relatada em 29 de novembro de 2026, com mais 13 outros modelos corrigidos. Você vai entender o que é viés geopolítico e por que ele pode passar despercebido em testes comuns. Também vai ver por que quem usa IA para decidir é responsável pelo que sai do próprio sistema, mesmo quando o modelo vem de um fornecedor grande. Ao final, você saberá montar uma medição de viés com temas sensíveis antes de lançar um modelo, corrigir o que aparecer e repetir o teste.

## O fato

A Perplexity e a Cloudflare tiveram modelos de decisão com viés ligado à China. O caso foi relatado no artigo "Westernizing Perplexity and Cloudflare Decision Models Carry China Bias. We Patched Them and 13 Others", publicado em 29 de novembro de 2026.

Segundo o artigo, os modelos foram corrigidos. O título diz que a correção alcançou os dois modelos e mais 13 outros, ou seja, o problema não ficou restrito a um único fornecedor.

## Por que isso importa

Um modelo de decisão é um sistema de IA que recomenda, classifica ou aprova algo a partir de uma entrada. Ele pode decidir se uma solicitação passa, qual conteúdo aparece primeiro ou que resposta sai como recomendação. Quando o resultado afeta uma pessoa, qualquer inclinação do modelo chega a ela como decisão do produto.

O caso mostra que o problema não se resolve só com boa intenção do fornecedor. Os dois modelos eram de empresas grandes e, mesmo assim, precisaram ser corrigidos. Para quem usa IA em produção, a lição é verificar o próprio sistema, e não apenas confiar no nome do fabricante.

## O que é viés geopolítico

Viés geopolítico é uma inclinação do modelo nas respostas sobre temas ligados a países, governos, conflitos ou posições políticas. O modelo passa a responder de um jeito que favorece um lado, sem que isso apareça como erro óbvio. No caso relatado, a inclinação foi associada à China.

O ponto difícil é que esse viés pode estar presente mesmo quando o modelo responde bem a perguntas comuns. Um teste feito só com perguntas neutras não revela a inclinação. Por isso, o artigo trata o viés como algo que precisa ser medido de forma específica, e não como um defeito que aparece sozinho.

## Os números

![2 modelos de decisão citados no título e 13 outros corrigidos, segundo o artigo.](figuras/04-os-numeros.png)

_2 modelos de decisão citados no título e 13 outros corrigidos, segundo o artigo._

Os números do caso são poucos, e cada um tem um sentido próprio. Leia-os junto com o que significam para não tirar conclusões além do que o artigo afirma.

- 2 modelos de decisão, da Perplexity e da Cloudflare, tiveram viés ligado à China. Esse número conta os fornecedores diretamente citados no título.
- 13 outros modelos de decisão foram corrigidos, segundo o título do artigo.
- 29 de novembro de 2026 é a data do artigo que relata a correção. Ela indica quando o caso foi divulgado, e não quando o viés surgiu.
- O artigo não permite concluir quanto cada modelo pendia nem em quais perguntas o viés apareceu. O número de modelos mostra a abrangência do problema, e não a sua gravidade em cada caso.

## O que muda para você

Se o seu produto usa IA para aprovar, recomendar ou classificar algo, o viés do modelo chega direto ao usuário. Não é possível empurrar a responsabilidade para o fornecedor do modelo, porque o resultado sai do seu sistema.

Exemplo: imagine um time que usa um modelo para recomendar conteúdos a clientes de vários países. Se o modelo tiver uma inclinação em temas políticos, a recomendação pode favorecer um lado sem que o time tenha percebido nos testes do dia a dia. O efeito aparece primeiro para o cliente, e não para quem desenvolveu o sistema.

Por isso, o caso muda a forma de lançar: o teste de viés passa a ser parte da rotina, junto com os outros testes que o time já roda.

## O que fazer hoje

![Três passos: medir o viés, ajustar o modelo e testar de novo depois do ajuste.](figuras/06-o-que-fazer-hoje.png)

_Três passos: medir o viés, ajustar o modelo e testar de novo depois do ajuste._

1. Meça o viés antes de liberar o modelo: faça perguntas sobre temas sensíveis e observe as respostas. Resultado esperado: você sabe onde o modelo pende antes de o público ver.
2. Se a inclinação aparecer, ajuste o modelo. Resultado esperado: a resposta sobre o tema sensível deixa de favorecer um lado de forma sistemática.
3. Rode o teste de novo depois do ajuste. Resultado esperado: o teste mostra se a correção funcionou ou se a inclinação continua.
4. Inclua o teste de viés geopolítico na rotina de lançamento, ao lado dos outros testes do time. Resultado esperado: a medição acontece em todo lançamento, e não só quando alguém lembra.

## O que conferir

Medir não zera o viés. O teste faz a inclinação deixar de ser surpresa, mas não elimina o problema por si só. Por isso o ciclo de medir, ajustar e testar de novo precisa continuar.

Confirme o que é fato e o que é interpretação. Fato no caso é a correção relatada no artigo, com a data de 29 de novembro de 2026 e a menção a 13 outros modelos. A ideia de medir com perguntas sobre temas sensíveis é o método recomendado para evitar a surpresa, e não um resultado medido por este material.

Não assuma que o viés aparece só em um fornecedor. O título cita mais de um, o que pede verificar o próprio sistema, independente de quem fornece o modelo.

Antes de confiar em um modelo para decidir, confira em quais temas você mediu e para quais públicos ele será usado. Um teste que não cobre temas sensíveis deixa a inclinação de fora.

## Glossário

- Modelo de decisão: sistema de IA que recomenda, classifica ou aprova algo a partir de uma entrada.
- Viés geopolítico: inclinação do modelo nas respostas sobre países, governos, conflitos ou posições políticas, que favorece um lado.
- Viés: tendência do modelo a responder de forma desequilibrada, de um jeito que não aparece como erro óbvio.
- Produção: ambiente em que o sistema já está em uso pelo público ou pelos clientes.
- Correção: ajuste feito no modelo para reduzir ou eliminar um comportamento indesejado.
- Pesos abertos (open-weight): modelos de IA cujos pesos são publicados, o que permite a terceiros baixá-los e usá-los.

## Para onde ir depois

Depois de entender o caso, o próximo passo é aplicar a medição ao seu próprio modelo de decisão. Comece pelos temas sensíveis que mais afetam os seus usuários e registre o que cada resposta mostrou. Compare as medições antes e depois de qualquer ajuste.

Há também outro artigo da mesma série, "Westernizing Hirundo x NVIDIA: Measuring and Mitigating Geopolitical Alignment in Open-Weight AI Models", publicado em 1 de dezembro de 2026, que trata de medir e mitigar alinhamento geopolítico em modelos de pesos abertos. Leia-o para ampliar a visão sobre o tema.

## Além do vídeo

- Artigo "Backdoors When the trigger is the task: concept-triggered backdoors in open models", de Eliran Elisha, publicado em 17 de novembro de 2026, sobre backdoors acionados pela tarefa em modelos abertos.
- Artigo "Westernizing Hirundo x NVIDIA: Measuring and Mitigating Geopolitical Alignment in Open-Weight AI Models", publicado em 1 de dezembro de 2026, sobre medir e mitigar alinhamento geopolítico em modelos de pesos abertos.
