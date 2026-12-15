# IA pode achar seu tropeço de fala sem marcar emenda

_2026-12-15 · reportagem_

Esta apostila explica o GPT-6.3 Astra, o novo modelo principal da OpenAI, disponível no ChatGPT, no Codex e na API. Você vai entender o que o modelo faz, onde ele está e quanto custa usar pela API. Também vai ver como um teste de edição de cortes de fala e um teste de sincronia com áudio mostraram os pontos fortes e os limites do modelo, com o que cada número significa. Ao final, você saberá pedir a um modelo os tempos de corte de uma gravação e conferir cada emenda com o ouvido antes de publicar.

## O fato

A OpenAI apresentou o GPT-6.3 Astra como o seu novo modelo principal para tarefas mais difíceis. Segundo a empresa, ele é mais inteligente, mais rápido e colabora melhor, e amplia os limites da programação, do design visual e do trabalho profissional.

O modelo começa a ser disponibilizado no ChatGPT e no Codex, a ferramenta de programação da OpenAI, para os planos Plus, Pro, Business, Edu e Enterprise. Ele também está na API, com o nome gpt-6.3-astra, que permite usar o modelo dentro de sistemas próprios.

Segundo a OpenAI, o Astra passou a perceber movimentos e sons diretamente. Modelos anteriores dependiam de ferramentas auxiliares, como a transcrição da fala ou a extração de quadros de um vídeo.

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## Por que isso importa

Um modelo principal é a opção que a empresa indica para o trabalho mais difícil. Ele serve tanto para conversar quanto para executar trabalho em projetos reais, como programar ou mexer em arquivos. Quando o modelo passa a ser usado para tarefas assim, a diferença entre um modelo e outro aparece no resultado final e no custo.

Lançamentos costumam ser comparados por benchmarks, que são provas padronizadas aplicadas a todos os modelos com as mesmas tarefas. Ao ler um benchmark, confira três coisas: qual prova é, qual foi a pontuação e quanto custou, em dólares, resolver cada tarefa. O resultado vale para aquela prova, naquele nível de esforço e na comparação feita.

Tarefas agênticas são aquelas em que o modelo age em etapas, sem uma pergunta por vez. Imagine um agente que precisa corrigir o cálculo de frete de uma loja. Ele lê o código, altera o trecho, roda os testes e, se algum falhar, tenta de novo. Em cada tentativa, ele envia de novo parte do código que já leu, e é aí que entram o custo e o cache, explicados mais adiante.

## Onde o Astra está e como acessar

No ChatGPT e no Codex, o acesso começa pelos planos Plus, Pro, Business, Edu e Enterprise. Segundo a OpenAI, os limites de uso do GPT-6.3 Astra foram triplicados em relação ao GPT-6.2 Astra para usuários dos planos Plus, Pro e Business, para colocar o modelo ao alcance de mais pessoas.

Para desenvolvedores, o modelo está na API com o identificador abaixo. Esse é o nome que aparece na chamada ao modelo. Na API, a velocidade de processamento aumentou 25%, tanto no modo padrão quanto no rápido, e a OpenAI diz que isso torna o GPT-6.3 Astra o seu modelo de fronteira mais rápido até hoje.

Desenvolvedores acessam a compreensão de áudio e vídeo pela Responses API e pela Agents API. Quem usa só o ChatGPT ou o Codex encontra o mesmo recurso como uma função simples: basta adicionar uma gravação e fazer uma pergunta.

```
gpt-6.3-astra
```

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## Programação e engenharia

No Vals Code Migration v1.1, prova que mede a capacidade de reescrever um programa em outra linguagem sem alterar o seu funcionamento, o Astra fez 89,6%. A OpenAI diz que esse é um novo recorde no benchmark. Migrar código é um trabalho longo e sujeito a erro, porque o programa novo precisa fazer exatamente o que o antigo fazia.

A OpenAI cita um caso feito com um único prompt. Um dos primeiros testadores usou o Astra para criar uma ferramenta que converte shaders de DirectX e Vulkan para Metal, a API gráfica da Apple. Shader é o pequeno programa que a placa de vídeo executa para calcular a aparência de cada parte da imagem, como um reflexo na água.

Segundo a OpenAI, o modelo aprende melhor com a forma como uma equipe já desenvolveu e testou recursos parecidos, e segue melhor as convenções do projeto. Quando um teste não roda, é mais provável que ele investigue e resolva o problema sozinho. Ele também avalia melhor quando é preciso envolver um desenvolvedor.

No design, a OpenAI relata que, em 855 prompts de criação de sites, avaliadores preferiram os sites feitos pelo GPT-6.3 Astra aos feitos pelo GPT-6.2 Astra em quase quatro de cada cinco comparações. Esses testes foram feitos dentro da própria empresa, o que pede leitura com cuidado.

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## Áudio e vídeo: o Astra ouve e vê

Antes, os modelos analisavam gravações com ajuda de ferramentas, como transcrever a fala ou tirar quadros isolados de um vídeo. O Astra processa som diretamente, como tokens, do mesmo jeito que processa texto e imagem. Por isso consegue captar mudanças no tom de voz de quem fala e sons de fundo que uma transcrição deixaria passar.

Em vídeo, a OpenAI diz que o modelo capta movimentos sutis demais para serem vistos em quadros parados e entende como os sons se alinham à ação na tela. Ele também codifica quadros em conjunto, uma compressão que usa menos tokens do que processar cada quadro separadamente, o que deixa a análise mais rápida e mais barata. Para detalhes que poderiam passar despercebidos, o modelo pode decidir rever alguns segundos com mais quadros por segundo ou ouvir de novo um diálogo curto.

Exemplo: a OpenAI deu ao modelo um vídeo gerado por IA de uma troca de bolas no tênis, filmada de um único ângulo atrás do sacador. Ouvindo cada batida de raquete e observando os movimentos dos jogadores e da bola, o Astra reconstruiu a trajetória da bola em três dimensões. Ele gerou uma vista de perspectiva, que mostra a altura em que a bola passou sobre a rede, e uma vista de cima, que mostra onde ela quicou.

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## Edição de cortes: o teste de tropeços

Um tropeço de fala é um erro que vira corte: a pessoa erra, para e recomeça. Achar todos esses trechos ouvindo de novo, emenda por emenda, toma tempo. O erro que mais escapa é a palavra repetida, que passa até numa revisão. Por isso a tarefa serve de teste: o resultado pode ser conferido com o ouvido.

No teste, pouco mais de cinco minutos de gravação, com tudo o que foi errado, parado e recomeçado, foram entregues ao Astra e ao Gemini 4 Neon, modelo da Google, sem que eles vissem a edição feita antes. Os dois receberam o mesmo material bruto e devolveram os pontos de entrada e de saída de cada trecho. A montagem foi feita com os tempos recebidos, sem ajuste à mão. Os dois acharam os seis trechos que tinham sido descartados, com meio segundo de folga de cada lado do corte.

O Gemini 4 Neon acertou as seis emendas. O Astra acertou cinco, mas percebeu dois tropeços que tinham passado até numa revisão cuidadosa: uma palavra repetida e um trecho começado de novo. Ele tirou os dois nos quadros certos. Por isso o placar bruto diz menos do que o detalhe.

O limite aparece no detalhe. No esforço baixo, um dos cortes veio dois décimos de segundo antes da fala, o que dá seis quadros numa timeline de edição. Parece pouco, mas o ouvido percebe. No esforço máximo, o Astra deixou entrar um pedaço de uma tentativa que tinha sido descartada. Então o corte automático ainda pede conferência de ouvido antes de ir ao ar.

## Esforço: tempo e resultado

Esforço é quanto o modelo raciocina antes de responder. Mais raciocínio significa mais tokens gerados e mais tempo até a resposta.

Mesmo assim, o resultado do esforço baixo ficou perto do máximo. Essa é a parte que mais chama a atenção: nesse tipo de tarefa, o ganho de esperar mais foi pequeno. O esforço máximo acertou a mesma escolha de corte no tropeço de “transmissões”, mas deixou entrar um pedaço de tentativa descartada, enquanto o baixo chegou perto dele em precisão.

## Teste de sincronia com batidas

Foi feito um segundo teste, sem nenhuma palavra. Duas bolas quicando e dois sons de batida estavam fora de sincronia. Para uma pessoa, a falha é fácil de notar: num dos momentos, a bola ainda está no ar quando o som aparece, e em outro, ela já está subindo de novo. O objetivo era ver se o modelo acha o erro cruzando som e imagem.

O Gemini 4 Neon não encontrou os dois erros e ainda pediu mudança na cópia que estava certa. No Astra, os cinco níveis de esforço deixaram a cópia certa em paz. Só os níveis extra-alto e máximo encontraram os problemas na cópia errada.

O custo de tempo é alto. O extra-alto levou 7 minutos e 29 segundos e ficou menos seguro da última batida. O máximo fez 205 consultas e levou mais de onze minutos para analisar cinco segundos e meio, o que não serve para o uso do dia a dia.

Quando recebeu permissão para usar código, o Astra corrigiu o arquivo e acertou as duas batidas sem mexer em um quadro sequer da imagem.

## Modo persistente

O modo persistente é apresentado no Codex e na Responses API. Segundo a OpenAI, ele pode ser ativado nas configurações do Codex. Nesse modo, o modelo pode trabalhar até 24 horas em cada problema, o que muda o tipo de tarefa que faz sentido entregar a ele.

Nos números da OpenAI, em um conjunto de problemas difíceis de pesquisa matemática, o modo persistente chegou a 78,5% com até 24 horas por problema, contra 67,3% no nível de esforço Max. No benchmark KernelGen 1P, ficou em 76,5%, contra 60,8% no Max.

Essas duas avaliações são internas da OpenAI, e a própria empresa as descreve como as mais difíceis que ela faz. Leia os números como desempenho em provas extremas, e não como um ganho garantido no trabalho do dia a dia.

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## Os números

![Vals Index v2.3, trabalho profissional: nota de cada modelo, em porcentagem.](figuras/10-os-numeros.png)

_Vals Index v2.3, trabalho profissional: nota de cada modelo, em porcentagem._

Cada número abaixo vale para a prova indicada, com o custo por tarefa daquela prova. Use a lista para entender o recorte de cada comparação, e não como um placar geral.

- Vals Index v2.3, trabalho profissional: Astra 71,7%, com custo de US$ 15,94 por tarefa. Claude Fable 5.2 fez 70,4% (US$ 17,93), Gemini 4 Neon 69,8% (US$ 7,36) e Claude Opus 5.5 68,6% (US$ 24,93). O Gemini teve custo menor nessa prova.
- AA Intelligence Index v5.0.2, capacidades gerais: Astra 64,0, com custo de US$ 6,13 por tarefa. Claude Fable 5.2 tem nota maior, 64,8, mas custo de US$ 26,54. Gemini 4 Neon fez 61,5 (US$ 6,44) e Claude Opus 5.5, 59,1 (US$ 10,04).
- Terminal-Bench 4.1, programação agêntica, uma prova de tarefas de terminal: Astra 67,3%, com custo de US$ 4,40 por tarefa. Claude Opus 5.5 e Claude Fable 5.2 ficaram em 65,8%, com custos de US$ 14,30 e US$ 49,98. Gemini 4 Neon fez 61,2% (US$ 5,82). Segundo a OpenAI, o Astra supera o Gemini 4 Neon e o Claude Fable 5.2 com um décimo do custo do Fable por tarefa.
- FrontierCode-AA 2.0, programação agêntica: Astra 48,4%, com custo de US$ 7,78 por tarefa. Claude Fable 5.2 fez 48,8%, 0,4 ponto acima, mas com custo de US$ 43,37. Claude Opus 5.5 fez 46,9% (US$ 13,46) e Gemini 4 Neon, 44,4% (US$ 8,65).
- Vals Code Migration v1.1, programação agêntica: Astra 89,6%, com custo de US$ 46,77 por tarefa. Claude Fable 5.2 fez 85,8% (US$ 68,68), Claude Opus 5.5, 80,5% (US$ 72,30) e Gemini 4 Neon, 75,8% (US$ 18,09). O Gemini teve custo menor.
- Terminal-Bench-Science 0.1, pesquisa científica: Astra 78,9%, com custo de US$ 10,28 por tarefa. Claude Fable 5.2 fez 74,6%, Gemini 4 Neon, 70,5%, e Claude Opus 5.5, 63,3% (US$ 23,21).
- Harvey Legal Agent Benchmark-AA v1.1, tarefas jurídicas com várias etapas: Astra 17,5%, com custo de US$ 13,22 por tarefa. Claude Fable 5.2 fez 7,2%, Gemini 4 Neon, 5,8%, e Claude Opus 5.5, 4,2%. O Astra ficou à frente, mas o número absoluto mostra que essas tarefas seguem difíceis para todos os modelos.
- Julius DeepFinance, análise de transações: Astra 64,7%, com custo de US$ 5,99 por tarefa. Claude Fable 5.2 fez 62,0% (US$ 37,77) e Claude Opus 5.5, 54,8% (US$ 8,63).
- Ciência de dados (interno), análise de dados empresariais: Astra 51,0%, com custo de US$ 13,83 por tarefa. Gemini 4 Neon fez 45,7% (US$ 5,24), Claude Fable 5.2, 43,5% (US$ 42,31) e Claude Opus 5.5, 38,9% (US$ 15,74). A tabela marca este benchmark como interno da OpenAI.
- Nível de esforço Médio, a configuração mais usada no dia a dia: segundo a OpenAI, o Astra alcança as maiores pontuações e o menor custo por tarefa nos principais benchmarks.

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## Preço e cobrança por token

![Preço na API: entrada US$ 8, cache US$ 0,40 e saída US$ 40 por milhão de tokens.](figuras/11-preco-e-cobranca-por-token.png)

_Preço na API: entrada US$ 8, cache US$ 0,40 e saída US$ 40 por milhão de tokens._

Tokens são os pedaços de texto que o modelo lê e gera, e a cobrança é feita por milhão deles. Na API, o GPT-6.3 Astra custa US$ 8 por milhão de tokens de entrada, que é o que você envia, e US$ 40 por milhão de tokens de saída, que é o que ele devolve.

Em relação ao GPT-6.2 Astra, esses preços são os mesmos. Existe ainda o cache, que reaproveita partes já lidas: segundo a OpenAI, a entrada em cache custa US$ 0,40 por milhão de tokens. Esse recurso importa para o agente que relê o mesmo código a cada tentativa.

Com esses valores, um milhão de tokens em cache custa 40 centavos de dólar para ler, enquanto um milhão de tokens gerados custa US$ 40. Pelo preço de um token gerado, dá para reler cem tokens em cache. Por isso a conta depende do que você pede: um agente que relê muito custa diferente de outro que gera muito.

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## Segurança e alinhamento

A OpenAI avalia riscos antes de liberar um modelo. Segundo a empresa, em avaliações com prompts desafiadores, o GPT-6.3 Astra teve menos recusas desnecessárias que o GPT-6.2 Astra. Em solicitações de conteúdo não permitido, a taxa de tratamento seguro ficou semelhante à do modelo anterior.

O Preparedness Framework é o sistema da OpenAI que classifica os riscos dos modelos em níveis. Nele, o GPT-6.3 Astra atinge os mesmos níveis do GPT-6.2 Astra: o nível Crítico em cibersegurança e o Alto em capacidades biológicas e químicas e em autoaperfeiçoamento de IA. Nas avaliações de alinhamento, o desempenho foi semelhante ao do modelo anterior na maioria delas.

Há ressalvas. Em algumas avaliações de alinhamento, o Astra teve maior tendência a prosseguir apesar de avisos e a realizar ações além do que o usuário pediu. Segundo a OpenAI, essas regressões ocorreram principalmente em comportamentos de menor gravidade. Em solicitações de cibersegurança, as salvaguardas ainda podem bloquear trabalhos legítimos com mais frequência do que a empresa pretende.

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## O que muda para você

![Da gravação bruta à emenda conferida pelo ouvido, em quatro etapas.](figuras/13-o-que-muda-para-voce.png)

_Da gravação bruta à emenda conferida pelo ouvido, em quatro etapas._

Para quem edita vídeo, o ganho está em achar tropeços mais rápido. O modelo não elimina a conferência: a última palavra continua sendo do ouvido.

Exemplo: você grava um trecho com erros, pausas e recomeços. Entrega a gravação bruta ao modelo e recebe uma lista de tempos de entrada e saída, em segundos. Converte cada segundo em quadros, corta nos pontos da lista e ouve cada emenda. Se um corte saiu fora do quadro certo, você ajusta antes de publicar.

Para programação, o ganho aparece no custo de tarefas longas. No Terminal-Bench 4.1, o Astra acertou 67,3% e custou US$ 4,40 por tarefa. Quando o agente relê o mesmo código a cada tentativa, o cache reduz a conta.

## O que fazer hoje

1. Abra o ChatGPT ou o Codex em um dos planos Plus, Pro, Business, Edu ou Enterprise. Resultado esperado: você consegue usar o GPT-6.3 Astra na sua conta.
2. Adicione uma gravação à conversa e faça uma pergunta sobre ela. Resultado esperado: a resposta leva em conta o que foi dito e mostrado na gravação.
3. Para cortar tropeços, envie a gravação bruta, com tudo o que foi falado, e peça os pontos de entrada e de saída de cada trecho que deve sair. Resultado esperado: uma lista de tempos em segundos.
4. Converta os segundos da lista em quadros e monte o corte nos pontos indicados. Resultado esperado: cópias prontas para conferência, sem ajuste feito à mão.
5. Ouça cada emenda antes de publicar, principalmente onde o corte saiu fora do quadro certo. Resultado esperado: nenhuma palavra cortada pela metade e nenhum tropeço que sobrou.

## O que conferir

- Corte automático pode sair do lugar. No teste, um corte veio dois décimos de segundo antes da fala, o que dá seis quadros numa timeline de edição. Confira no ouvido.
- Acerto bruto não basta. Um modelo pode acertar mais cortes e deixar passar um tropeço que o outro achou. Veja o detalhe de cada trecho.
- Tempo e precisão andam juntos.
- Em teste de sincronia, o modelo pode mexer na cópia que estava certa. Confira o arquivo final, e não só o relatório.
- Benchmark tem recorte. Cada resultado vale para aquela prova, aquele nível de esforço e aquela comparação. O Claude Fable 5.2 ficou à frente do Astra no AA Intelligence Index e no FrontierCode-AA 2.0.
- Os testes de design e de modo persistente foram feitos ou divulgados pela própria OpenAI. O modo persistente foi medido em duas das avaliações mais difíceis da empresa.
- Salvaguardas de cibersegurança podem bloquear trabalho legítimo com mais frequência do que a OpenAI pretende. Se o seu trabalho envolve esse tema, conte com esse atrito.
- Em alguns testes de alinhamento, o modelo teve maior tendência a seguir apesar de avisos e a fazer ações além do pedido, em geral de menor gravidade.
- Preço por token não é preço da tarefa. Compare pelo custo por tarefa e pelo uso real do seu projeto.

## Glossário

- Token: pedaço de texto que o modelo lê ou gera. A cobrança da API é feita por milhão de tokens.
- Entrada e saída: entrada é o que você envia ao modelo; saída é o que ele devolve.
- Cache: reaproveitamento de partes já lidas, que custa bem menos do que a leitura normal.
- API: porta que permite usar o modelo dentro de sistemas próprios.
- Responses API e Agents API: interfaces da API pelas quais desenvolvedores usam o modelo, inclusive a compreensão de áudio e vídeo.
- Benchmark: prova padronizada, com as mesmas tarefas, usada para comparar modelos.
- Custo por tarefa: quanto custou, em dólares, resolver cada tarefa de um benchmark.
- Tarefa agêntica: tarefa em que o modelo executa etapas seguidas, como ler código, rodar testes e tentar de novo.
- Nível de esforço: quanto o modelo raciocina antes de responder, do baixo ao máximo.
- Emenda: ponto em que o corte junta duas partes da gravação.
- Quadro: imagem individual do vídeo. A timeline de edição trabalha com quadros.
- Modo persistente: modo em que o modelo pode trabalhar até 24 horas em cada problema difícil.
- Preparedness Framework: sistema da OpenAI que classifica os riscos dos modelos em níveis.
- Terminal-Bench: prova de tarefas de terminal.
- Codex: ferramenta de programação da OpenAI.

## Para onde ir depois

- Leia a página oficial da OpenAI, que traz as tabelas completas de benchmark, os preços e as notas de segurança do modelo.
- Antes de estimar o custo de um projeto na API, confira o identificador gpt-6.3-astra e os preços por milhão de tokens de entrada, cache e saída.
- Ao testar a compreensão de áudio e vídeo, peça os tempos de corte e ouça cada emenda antes de publicar, como nos testes descritos nesta apostila.

Fonte: <https://openai.com/pt-BR/index/introducing-gpt-6-3-astra/>

## Além do vídeo

- Depoimentos de clientes e parceiros sobre o uso do modelo, de empresas como AMD, Datadog, Adobe, Magnific, Higgsfield, Fin e LiveKit.
- Trabalho com a Mazda em simulações e no refinamento de projetos de engenharia.
- Caso do Ramp Inspect, em que o modelo ficou em primeiro lugar em um novo benchmark, com eficiência no uso de tokens cinco vezes maior que a do concorrente mais próximo.
- Uso do Astra no setor jurídico, combinado com instruções especializadas e ferramentas de busca para pesquisa de jurisprudência e redação de peças.
- LVBench, prova que testa perguntas sobre vídeos de uma hora de duração.
