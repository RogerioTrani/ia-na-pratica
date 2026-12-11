# Gemini Notebook sobrescreveu arquivos; Claude manteve os nomes

_2026-12-11 · reportagem_

Esta apostila explica as diferenças entre o Claude Projects e o Gemini Notebook, nome atual do NotebookLM, em tarefas que dependem de fontes, pesquisa na web, raciocínio, código e cumprimento de formato. Você vai entender por que as duas ferramentas respondem de maneiras diferentes, o que um teste com as mesmas fontes e as mesmas instruções mostrou e em quais casos cada uma leva vantagem. Ao final, saberá como escolher a ferramenta conforme o tipo de resposta que precisa e quais cuidados tomar antes de usar o resultado.

## O contexto

Quem trabalha com muitos documentos, como relatórios, capítulos ou artigos, costuma recorrer a uma ferramenta de IA para fazer perguntas sobre esse material. Duas opções aparecem com frequência nesse uso: o Claude Projects e o Gemini Notebook. O segundo tem um nome novo: antes se chamava NotebookLM e passou a ser conhecido como Gemini Notebook.

A escolha entre as duas afeta o resultado quando a resposta precisa sair baseada nas suas próprias fontes. O NotebookLM era a preferida de quem trabalhava em projetos que exigem respostas fiéis às fontes, mas ficava devendo em pesquisa na web e em raciocínio independente. Foi essa limitação que levou um usuário a testar o Claude Projects antes de começar um projeto novo. Ele passou a usar a ferramenta para pesquisa web aprofundada, análise e argumentos fundamentados.

O ponto central é que as duas ferramentas não diferem apenas em potência. Elas diferem em como usam os documentos e as instruções que você entrega.

## Claude Projects: lê seus documentos e mistura com o que já sabe

O Claude Projects funciona como um espaço de trabalho. Ele reúne uma área de referência com os seus arquivos, o histórico de conversas e um raciocínio lógico para organizar as respostas. Quando você faz uma pergunta, a ferramenta lê os seus documentos e os combina com o conhecimento que já tem para montar a resposta.

Cada projeto tem chats próprios e orientações específicas, e essas orientações funcionam de forma diferente em cada um. Por isso, o modelo se encaixa bem em análises, na reescrita de capítulos e na criação de um rascunho a partir de um arquivo.

Na prática, isso significa que a resposta pode ir além do texto enviado. Ela traz o que você forneceu e também o que a ferramenta já sabe sobre o assunto. Para quem precisa apenas de citações exatas, esse comportamento pode ser mais do que o necessário.

## Gemini Notebook: responde só com o que você enviou

O Gemini Notebook junta o que era o NotebookLM com o Gemini e limita as respostas ao que você fornece. Se você envia um documento e faz perguntas, a ferramenta responde somente com base no que está escrito nele. Há pouco espaço para raciocínio independente.

Quando a resposta está no arquivo, ele cita o trecho específico de onde ela veio. Quando a informação não está lá, a ferramenta diz isso, em vez de adivinhar. Esse comportamento é o que faz muita gente chamar a ferramenta de livro fechado: ela responde só com o que está nas páginas que você deu.

A diferença entre as duas é, portanto, de origem da resposta. No Claude Projects, a resposta vem dos seus arquivos somados ao conhecimento da ferramenta. No Gemini Notebook, ela vem apenas dos seus arquivos.

## O teste: mesmas fontes, mesmas instruções

Para comparar as duas, o teste deu às ferramentas as mesmas fontes e as mesmas instruções. O objetivo era aprender a corrigir problemas de acessibilidade em apps e aplicativos. Cada ferramenta devia agir como especialista em design e como instrutora desse tema.

A intenção não era medir qual delas é mais potente. O desempenho de cada uma depende do plano, do modelo, dos recursos disponíveis e das instruções de sistema usadas. O foco estava em observar como cada ferramenta usa as fontes e as instruções que você entrega.

Esse recorte é importante para ler os resultados. Eles mostram o comportamento diante de um mesmo pedido, e não uma nota geral de qualidade.

## Acessibilidade: quem seguiu o formato pedido

No teste de acessibilidade, o Claude venceu com folga. Ele criou um guia visual e seguiu todos os tópicos que foram pedidos. A resposta saiu diretamente das instruções e das fontes enviadas.

O Gemini Notebook pareceu percorrer rapidamente as fontes e montar algo em cima delas. As respostas não eram ruins e vinham dos materiais enviados, mas não seguiram o formato pedido. Na prática, o pedido teria de ser refeito.

Esse resultado mostra um ponto que vai além do conteúdo: uma resposta correta no assunto pode falhar no formato. Se o formato importa para o seu uso, confira isso logo na primeira resposta.

## Pesquisa na web: uma vantagem pequena e com recorte

As duas ferramentas podem navegar na web e montar os próprios resultados. O Claude Projects tem leve vantagem sobre o Gemini Notebook em alguns modelos premium, quando usados no melhor nível de inteligência. Nesse recorte, ele mostrou achados melhores do que o modelo de nível 3.1 Pro do Gemini.

Em um exemplo, as duas ferramentas foram pedidas a pesquisar na web e mostrar as melhores ferramentas de programação com IA, com referência a dezembro de 2026. A resposta do Gemini não trouxe alguns detalhes importantes que eram esperados, como comparações aprofundadas de produtos e verificação de recursos.

Vale notar que essa vantagem não vale para todos os planos e modelos. Ela aparece em um conjunto específico de condições.

## Código: o teste com renomeação de imagens

No teste de código, as duas ferramentas receberam o mesmo pedido: escrever um script em Python que renomeasse imagens PNG de uma pasta específica em ordem crescente, sem alterar mais nada.

O Claude Projects fez exatamente o pedido e não trocou os formatos das imagens. O Gemini Notebook seguiu as instruções apenas em parte e sobrescreveu os nomes dos arquivos.

A diferença de precisão tem relação com os modelos usados. Os modelos do Gemini Notebook são relativamente rápidos, mas a precisão fica abaixo da dos modelos do Claude Projects citados no teste, o Opus 5.5 e o Sonnet 5.5. Segundo o relato do teste, o Gemini também pode errar em tarefas simples quando os prompts não são bem refinados.

Para projetos profissionais de desenvolvimento, o Claude se mostrou mais adequado, com melhor entendimento de refatoração e de estrutura de projetos. Para quem desenvolve na stack do Google, o Gemini Notebook funciona bem com Firebase e Android Studio.

## Raciocínio e citações: onde o Gemini Notebook se sai bem

O Gemini Notebook é bom em recuperar informações que você forneceu. Dadas as fontes, ele responde com base nelas e costuma se sair bem em trabalhos que exigem evidências ou citação, como a criação de um infográfico.

Já em tarefas de análise e raciocínio, a ferramenta tem limites. No relato do teste, ela falhou algumas vezes quando recebeu os recursos necessários e foi pedida a montar um argumento a favor ou contra algo. Nesses casos, a resposta fica mais superficial do que o pedido exige.

Portanto, o Gemini Notebook serve bem para localizar e citar. Para construir uma linha de raciocínio a partir das informações disponíveis, o resultado pode decepcionar.

## Como funciona na prática

Imagine uma pasta com imagens PNG que você quer renomear em ordem crescente, sem mexer em mais nada. Você pede a uma ferramenta de IA um script em Python que faça isso.

Com o Claude Projects, o script faz a renomeação como foi pedido e mantém os formatos das imagens. Com o Gemini Notebook, o script pode funcionar em parte, mas sobrescrever os nomes dos arquivos. Nesse caso, o problema não aparece na hora. Ele aparece quando você percebe que os arquivos estão com nomes errados.

A lição do exemplo é simples: em tarefas que mexem em arquivos, a resposta precisa ser conferida antes de ser usada. Teste primeiro em uma cópia e só depois aplique em seus arquivos originais.

## Linha do tempo

![Marcos do caso, de antes da comparação até sua publicação em 8 de dezembro de 2026.](figuras/10-linha-do-tempo.png)

_Marcos do caso, de antes da comparação até sua publicação em 8 de dezembro de 2026._

Os fatos abaixo organizam o caso em ordem. As datas se referem à publicação da comparação, em 8 de dezembro de 2026.

- Antes da comparação: o NotebookLM passa a ser chamado de Gemini Notebook.
- Semana anterior à publicação: um usuário testa o Claude Projects antes de começar um projeto novo e passa a usá-lo em pesquisa web, análise e argumentos fundamentados.
- Alguns dias antes da publicação: o teste de acessibilidade é feito com as mesmas fontes e as mesmas instruções nas duas ferramentas.
- 8 de dezembro de 2026: a comparação é publicada.
- Dezembro de 2026: a consulta sobre as melhores ferramentas de programação com IA usa essa data como referência.

## Quem ganha e quem perde

Ganha com o Claude Projects quem precisa de pesquisa web aprofundada, análise, argumentos fundamentados, recomendações e revisões de texto para um público diferente. Também ganha quem trabalha com código de projetos profissionais e quem usa o mesmo conjunto de arquivos e instruções em vários chats.

Ganha com o Gemini Notebook quem precisa de respostas com citação exata do trecho de origem, como em trabalhos baseados em evidências. Também ganha quem trabalha com as ferramentas do Google, como Firebase e Android Studio.

Perde com o Gemini Notebook quem depende de análise e de argumentos construídos a partir de fontes, e quem precisa que o formato pedido seja respeitado sem ajustes. Perde com o Claude Projects quem não tem acesso aos modelos premium em que a vantagem em pesquisa web aparece, porque o ganho não se repete em qualquer configuração.

## O que ainda não se sabe

- O teste tem o alcance de uma rodada de exemplos. Ele não mede a qualidade geral de cada ferramenta.
- O desempenho depende do plano, do modelo, dos recursos e das instruções de sistema. Uma configuração diferente pode dar outro resultado.
- A vantagem do Claude na pesquisa web aparece em alguns modelos premium e no melhor nível de inteligência. Fora desse recorte, a diferença é pequena.
- As falhas do Gemini Notebook em análise foram relatadas como ocorrências em algumas tentativas, e não como regra para todos os casos.
- Em tarefas de código e de arquivos, a revisão humana é obrigatória. Confira nomes, formatos e conteúdo antes de aplicar a mudança nos arquivos originais.
- Em pesquisa web, confira os achados na fonte original antes de usá-los.

## O que você pode fazer

![Passos para comparar as duas ferramentas e conferir o resultado antes de usar.](figuras/13-o-que-voce-pode-fazer.png)

_Passos para comparar as duas ferramentas e conferir o resultado antes de usar._

1. Liste o tipo de resposta que você precisa: citação de fontes, pesquisa na web, análise, código ou formato fixo. Resultado esperado: você sabe qual ferramenta testar primeiro.
2. Monte o mesmo pedido, com as mesmas fontes e as mesmas instruções, nas duas ferramentas. Resultado esperado: duas respostas comparáveis lado a lado.
3. Confira se cada tópico pedido foi coberto e se o formato foi seguido. Resultado esperado: você percebe logo se precisa refazer o pedido.
4. Em tarefas que mexem em arquivos, teste primeiro em uma cópia e confira os nomes depois. Resultado esperado: nenhum arquivo é perdido ou renomeado por engano.
5. Em pesquisa web, abra a fonte original de cada achado antes de usá-lo. Resultado esperado: você confirma os dados antes de publicar ou decidir.

## Glossário

- Claude Projects: espaço de trabalho do Claude em que você reúne arquivos, chats e orientações por projeto.
- Gemini Notebook: ferramenta do Google que responde perguntas com base nos documentos enviados. Antes se chamava NotebookLM.
- NotebookLM: nome anterior do Gemini Notebook.
- Fidelidade às fontes: resposta que se limita ao que foi enviado, sem completar com outras informações.
- Citação: indicação do trecho exato de um documento de onde veio uma resposta.
- Instruções de sistema: orientações que definem como a IA deve agir em um projeto.
- Pesquisa na web: busca de páginas na internet feita pela ferramenta para montar a resposta.
- Refatoração: reorganização do código existente sem mudar o que ele faz.
- Acessibilidade: facilidade com que pessoas com diferentes limitações conseguem usar um app ou site.
- Firebase e Android Studio: ferramentas do Google para desenvolvimento de apps.

## Para onde ir depois

- Escolha uma tarefa real, com fontes que você já tem, e rode o mesmo pedido nas duas ferramentas.
- Anote o que cada resposta fez de diferente: formato, citações, pesquisa web e código.
- Repita o teste quando mudar de plano ou de modelo, porque o resultado depende dessas escolhas.
- Pratique a conferência do resultado antes de usar qualquer resposta que mexa em arquivos.

## Além do vídeo

- No Claude Projects, o mesmo conjunto de arquivos e as mesmas instruções podem ser usados em vários chats de um projeto.
- No uso relatado, o Claude tem melhor entendimento de refatoração e de estrutura de projetos para desenvolvimento profissional.
- O Gemini Notebook funciona bem junto aos produtos do Google Workspace, além de Firebase e Android Studio.
- Para revisões de texto voltadas a outro público, o Claude Projects se mostrou mais útil no uso relatado.
- Na pesquisa sobre as melhores ferramentas de programação com IA, a resposta do Gemini não trouxe comparações aprofundadas de produtos nem verificação de recursos.
