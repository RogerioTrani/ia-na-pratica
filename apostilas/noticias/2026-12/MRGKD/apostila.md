# Troque o chat que sugere pela IA que executa

_2026-12-24 · noticia_

Em 16 de dezembro de 2026 o Google anunciou dois modelos de conversa por voz com funções diferentes: o Gemini Live 1, que leva o diálogo em tempo real e o uso de ferramentas para escala global, e o Gemini Live Duplex 1, o primeiro da empresa capaz de ver, ouvir e falar ao mesmo tempo. Depois de ler esta apostila você entende a diferença entre os dois papéis, o que a demonstração oficial mostrou (comprovantes virando planilha e um formulário de crédito preenchido para revisão), e como ler os números de benchmark sem transformar nota de laboratório em promessa. Você também sai com os caminhos práticos para testar hoje no Google AI Studio e no app Gemini, com os identificadores de modelo para quem quer construir, e com a lista de limites que o próprio Google coloca: foco primário em inglês, permissão para câmera e tela, SynthID no áudio, disponibilidade variável e supervisão de perto.

## O fato

Em 16 de dezembro de 2026, o Google anunciou dois modelos novos para conversa em áudio e vídeo em tempo real: o Gemini Live 1 e o Gemini Live Duplex 1. Os dois foram construídos sobre uma base comum de diálogo audiovisual de baixa latência, aprimorada a partir do Gemini 4 Live, com vozes mais calorosas e naturais e entendimento de vídeo e tela em tempo real.

Cada modelo tem um papel declarado. O Gemini Live 1 é a próxima geração do modelo de diálogo em tempo real de uso em produção, feito para agentes de voz em escala global, com entendimento de tela e vídeo em tempo real e chamadas de ferramenta em vários passos. O Gemini Live Duplex 1 é o primeiro modelo full-duplex da empresa: ele consegue ver, ouvir e falar ao mesmo tempo, funcionando como um colaborador em tempo real que escuta ativamente, entra na conversa e reage ao que você mostra.

O anúncio também informa que, a partir daquele dia, os dois modelos podem ser testados no Google AI Studio e usados por meio da Live Interactions API, e que o Gemini Live 1 está disponível no Gemini Live do app Gemini para celular, com disponibilização em curso.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## Por que isso importa: a voz para de sugerir e passa a executar

A maior parte dos assistentes de voz funciona em turnos rígidos: você termina o pedido, espera a resposta e, se solta um "ah, entendi" enquanto o modelo fala, ele corta e força uma pausa. Esse desenho funciona para fazer perguntas, mas trava quando a tarefa tem vários passos e depende de você digitar ou clicar em cada etapa.

Os dois modelos anunciados mudam o que acontece depois da conversa. O Google descreve chamadas de ferramenta em vários passos e, no app Gemini, o Gemini Live passou a lidar com tarefas de forma assíncrona: agir sobre o que você mostra, terminar um trabalho depois que você desliga e receber várias pendências de uma vez. Na prática, a voz vira uma interface de execução, não só de recomendação.

Exemplo: Imagine que você pede em voz alta para juntar comprovantes numa planilha. No desenho antigo, o assistente explicaria o passo a passo e você digitaria tudo. No desenho anunciado, o modelo usa o próprio computador para fazer o serviço e devolve o resultado pronto para a sua revisão. Essa é exatamente a diferença entre delegar sugestão e delegar execução.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## Os dois papéis: Live 1 e Duplex 1

Os nomes parecidos escondem produtos diferentes, e misturar os dois é o erro mais fácil de cometer. O Gemini Live 1 é o motor de produção: diálogo em tempo real com suporte a mais de 70 idiomas e mais de 2.000 vozes, com conclusão de tarefas multilíngue mais forte e narração mais fluida enquanto o modelo pensa e executa chamadas de ferramenta em vários passos. É o modelo que aparece na atualização do Gemini Live no app Gemini, incluindo a execução de tarefas de forma assíncrona.

O Gemini Live Duplex 1 é o modelo de colaboração em tempo real: ele vê, ouve e fala simultaneamente, e pode continuar observando mesmo enquanto fala. Ele é otimizado primariamente para inglês e também suporta mais de 2.000 vozes. Ou seja, a força do Duplex 1 está na naturalidade da conversa e na atenção contínua ao que você mostra; a força do Live 1 está em escalar atendimento por voz em muitos idiomas e em fechar tarefas.

Nenhuma das duas frases anteriores é opcional: se você for usar em português, o Live 1 é o que o anúncio aponta como multilíngue (70+ idiomas); o Duplex 1 tem foco primário em inglês. Se você for construir um agente de voz em produção, o anúncio descreve o Live 1 como a base para isso.

- Gemini Live 1: Diálogo em tempo real de produção, 70+ idiomas, 2.000+ vozes, conclusão de tarefas multilíngue mais forte e narração mais fluida enquanto executa chamadas de ferramenta em vários passos.
- Gemini Live 1 no app Gemini: Atualiza o Gemini Live no celular, com conversas mais fluidas e tarefas tratadas de forma assíncrona, como agir sobre o que você mostra e terminar um trabalho depois que você desliga.
- Gemini Live Duplex 1: Primeiro modelo full-duplex da empresa, vê, ouve e fala ao mesmo tempo, otimizado primariamente para inglês e com suporte a 2.000+ vozes.
- Base comum: Os dois vêm de uma base aprimorada do Gemini 4 Live, com vozes mais calorosas e naturais e entendimento de vídeo e tela em tempo real.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## Como o Duplex 1 divide o turno da conversa

A descrição do Google sobre o Duplex 1 se organiza em três comportamentos. Fluxo conversacional natural: você pode pensar em voz alta, parar no meio de uma frase ou soltar reconhecimentos rápidos sem interromper o raciocínio do modelo, e ainda redirecionar a conversa quando quiser mudar de rumo.

Escuta ativa: O modelo permanece engajado enquanto você fala, oferecendo sinais curtos como "mm-hmm" e "right" ou uma risada rápida, para indicar que está acompanhando, e entra naturalmente quando abre uma abertura. Esse é o tipo de sinal que o Google chama de listener cues.

Interrupção proativa e bidirecional: O Duplex 1 também pode se meter no meio do próprio raciocínio para corrigir um erro, contestar em um debate ao vivo ou reagir no momento enquanto vocês criam e criticam ideias juntos. A empresa mostra dois casos: o modelo acompanhando com sinais de escuta e depois entrando com crítica e contestação ao vivo, e sustentando trocas rápidas de turno sem sair do fluxo.

Isso importa porque muda o que você precisa fazer. Em vez de falar como quem dita um comando, você pode falar como quem conversa, mas é justamente essa conversa contínua que exige supervisão, como a própria nota do Google pede.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## Ver, ouvir e falar ao mesmo tempo

![O Duplex 1 costura o áudio, o vídeo ao vivo e a própria fala num único fluxo contínuo.](figuras/05-ver-ouvir-e-falar-ao-mesmo-tempo.png)

_O Duplex 1 costura o áudio, o vídeo ao vivo e a própria fala num único fluxo contínuo._

Os dois modelos Gemini Live podem ver sua câmera e sua tela quando o acesso é concedido. A diferença do Duplex 1 é que ele continua assistindo mesmo enquanto fala: você compartilha o que está na sua frente e reage em conjunto, em tempo real. Segundo o anúncio, ligar o vídeo mantém a conversa rápida e fluida, com entendimento visual em tempo real.

Por dentro, o modelo costura o áudio que chega, o vídeo ao vivo e a própria fala em um único fluxo contínuo, de modo que ele continua observando enquanto fala sem desacelerar. O Google descreve o resultado como três trilhas em paralelo, o seu vídeo, o seu áudio e o áudio do Gemini, rodando juntas em vez de se turnarem. Como nenhuma das trilhas precisa parar, o modelo pega um erro visual, oferece sinais de escuta e cede o turno no momento em que você redireciona.

Exemplos que a própria empresa mostra: Um jogo de adivinhação ao vivo, em que o Duplex 1 observa um desenho de navio pirata tomando forma enquanto fala e atualiza as apostas em tempo real; e um desenho de uma pessoa sob uma macieira se desenrolando enquanto ele fala, conectando as pistas ao vivo para acertar Isaac Newton.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## O que o Live 1 melhora em uso real

O Google organiza as melhorias do Live 1 em torno do que desenvolvedores pediram: qualidade de voz, cache para precificação mais escalável e conclusão de tarefas mais forte entre idiomas.

Na voz, a empresa afirma que a qualidade do diálogo em tempo real é comparável à dos seus modelos de text-to-speech, com fala mais quente, mais clara e mais consistente em conversas longas, e que o modelo mantém naturalidade e fluência ao longo da conversa. Na narração enquanto raciocina, o Live 1 fala de forma mais natural e mantém a conversa em movimento enquanto executa chamadas de função em vários passos, evitando frases repetitivas como "Let me look that up for you".

No app Gemini, o Live 1 é o que sustenta a atualização do Gemini Live no celular: conversas mais fluidas lidando com tarefas de forma assíncrona, agindo sobre o que você mostra, terminando um trabalho depois que você desliga e recebendo várias pendências de uma vez. Para quem atende clientes por voz, o anúncio descreve o Live 1 como o caminho para atualizar agentes de voz em produção.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## A demonstração oficial: da pilha de comprovantes ao formulário de crédito

O Google mostrou o caso com uma situação reconhecível: uma pilha de comprovantes de uma viagem de trabalho que ficou empilhada. O pedido é feito em voz alta, apontando os comprovantes e pedindo que eles sejam juntos numa planilha do Google para a viagem de Nova York, incluindo os comprovantes que estavam na caixa de entrada usada na demonstração, voos, corridas de aplicativo e hotéis, para não esquecer nada.

Na sequência, a demonstração levanta um problema da viagem: o wi-fi não funcionava, e a pergunta é se dá para pedir crédito por isso. O Gemini então trabalha, usa o próprio computador para preencher formulários de pedido de crédito, monta a planilha exatamente como pedida e escreve as respostas ao agente de suporte para revisão.

No caso mostrado, o desfecho foi $10 de crédito e 2.500 pontos. A leitura correta é essa: é o resultado daquele teste demonstrado, não um retorno esperado de cada pedido. O que a demonstração ensina é o padrão de trabalho, a máquina digita e preenche, e a revisão continua com você antes de qualquer coisa sair.

- Pedido em voz alta: Juntar os comprovantes apontados numa planilha do Google da viagem de Nova York.
- Pedido complementar: Incluir os comprovantes de voos, corridas de aplicativo e hotéis que estavam na caixa de entrada da demonstração.
- Pedido de ação: Verificar se dá para pedir crédito pelo wi-fi que não funcionava e cuidar disso.
- Resultado demonstrado: Planilha montada no formato pedido, formulários preenchidos, respostas ao suporte rascunhadas para revisão e, no caso mostrado, $10 de crédito e 2.500 pontos.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## Os números

![No Tau-Bench 3.0 Voice, o Live 1 marca 88,0% contra 79,2% do modelo anterior do Google.](figuras/08-os-numeros.png)

_No Tau-Bench 3.0 Voice, o Live 1 marca 88,0% contra 79,2% do modelo anterior do Google._

Cada número abaixo tem dono, recorte e limite. Nenhum deles é promessa de resultado no seu caso; todos são medições de benchmark ou condições de uso descritas pela empresa.

- 88,0%: taxa de conclusão de tarefas do Gemini Live 1 no Tau-Bench 3.0 Voice, benchmark multilíngue do Sierra. Significa quantas tarefas o modelo fecha falando, em várias línguas. Comparação da própria fonte: 79,2% no modelo anterior do Google, uma diferença de 8,8 pontos percentuais, descrita como salto grande. Não é garantia em tarefa real e não é nota do Duplex 1.
- 88,4%: média do Gemini Live Duplex 1 no Full-Duplex-Bench v1.5, que mede quatro tarefas, interrupção do usuário, sinais de escuta, fala de fundo e conversas paralelas. Significa quão bem o modelo lida com a bagunça de uma conversa real, não quão bem ele resolve tarefas.
- #1 geral e #3: no Artificial Analysis Speech-to-Speech Index, que cruza precisão de tarefa em inglês (Tau 2.0 EN) com preferência humana (Arena Elo), o Duplex 1 estreia em #1 geral e o Live 1 sobe para #3. A fonte não nomeia os concorrentes nessa posição, então não dá para saber contra quem.
- Escala de 1 a 5: É a nota média geral do benchmark humano Hume Real World VoiceEQ, calculada sobre cinco fatores: naturalidade de voz, expressividade, redirecionamento de problema, compreensão de emoção e alinhamento emocional. A empresa afirma que os dois modelos lideram o leaderboard geral dele.
- 95%: desconto em tokens de entrada cacheados com context caching implícito, suportado nos dois modelos. Serve para reduzir custo em sessões longas de voz com muitos turnos; o desconto vale para a parte cacheada da entrada, não para a conta inteira.
- 70+ idiomas e 2.000+ vozes: alcance declarado do Gemini Live 1. Para o Duplex 1, o número que aparece é 2.000+ vozes, com otimização primária para inglês.
- 8,8 pontos percentuais: a distância entre 79,2% e 88,0% no Tau-Bench 3.0 Voice. É a variação de um modelo para o outro na mesma avaliação, não uma porcentagem de tarefas a mais garantidas no seu dia a dia.

Fonte: <https://taubench.com/leaderboard/?benchmark=voice>

## LiveAV-Bench: um novo teste para áudio e vídeo juntos

Segundo a fonte, a maioria dos benchmarks full-duplex existentes testa o áudio isoladamente, deixando o vídeo ao vivo em grande parte sem medição. Essa limitação é apontada para os benchmarks de terceiros, não para os modelos da empresa. Para cobrir essa lacuna, o Google anunciou o LiveAV-Bench, um benchmark novo para avaliar conversa em áudio e vídeo em tempo real.

O LiveAV-Bench testa se a troca de turnos falada e o manejo de interrupções se sustentam enquanto um vídeo ao vivo está transmitindo. Ele também mede perguntas e respostas visuais em tempo real, entendimento de tela e o quanto o modelo evita alucinação visual conforme as cenas mudam.

A empresa presents o trabalho como um padrão compartilhado para pesquisadores e desenvolvedores medirem e avançarem IA full-duplex audiovisual. Para o leitor, a consequência prática é simples: enquanto houver benchmarks que só olham o áudio, comparações que ignoram o vídeo não descrevem bem o que o Duplex 1 faz.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## Onde testar hoje

Os dois modelos já têm porta de entrada. No navegador, o Google AI Studio tem uma página para cada um, e o teste pede login. No celular, o Gemini Live 1 chega ao Gemini Live do app Gemini em disponibilização gradual, então pode ainda não aparecer na sua conta.

1. Abrir https://ai.studio/live-1 no navegador e entrar com sua conta. Resultado esperado: a página do Gemini Live 1 no Google AI Studio, pronta para testar o modelo.
2. Abrir https://ai.studio/live-duplex no navegador e entrar com sua conta. Resultado esperado: a página do Gemini Live Duplex 1 no Google AI Studio. Antes de liberar câmera ou tela, confira o que você está autorizando, porque o acesso depende de concessão.
3. Abrir o app Gemini no celular e usar o Gemini Live. Resultado esperado: conversa por voz atualizada com o Gemini Live 1, se a disponibilização gradual já tiver chegado à sua conta; se não chegou, o teste fica para depois.
4. Testar uma tarefa curta e reversível antes de qualquer coisa séria, como pedir um rascunho ou uma organização de exemplos fictícios. Resultado esperado: você vê o formato do resultado e confere antes de decidir qualquer envio.
5. Conferir as ressalvas da página do anúncio antes de prometer algo a um cliente. Resultado esperado: você sabe que compatibilidade e disponibilidade variam, que alguns recursos exigem configuração ou assinatura e que a nota indica 18+.

Fonte: <https://ai.studio/live-1>

## Como construir em cima dos modelos

Quem for criar algo próprio chama a Live Interactions API. O anúncio descreve que o Gemini Live Duplex 1 funciona sobre WebRTC e WebSocket por essa API, com async tool calling e grounding com Google Search, ou seja, a chamada de ferramentas acontece sem travar a conversa, e o modelo pode se apoiar em buscas do Google.

Na Gemini API, os modelos aparecem pelos identificadores abaixo. Use o Live 1 para atualizar agentes de voz em produção no Google AI Studio e na Gemini API; use o Duplex 1 quando a conversa for o produto, com vídeo ao vivo e atenção contínua.

Para quem não quer montar a infraestrutura de mídia em tempo real do zero, o anúncio lista plataformas de desenvolvedores que integram a Gemini Live API e cuidam desse lado: Agora, Fishjam, LiveKit, Pipecat, Stream Agents e Vercel. A página também encaminha para a documentação de desenvolvedor, o guia de comparação de modelos e a precificação.

- Gemini-live-1: identificador do Gemini Live 1 na Gemini API, descrito no anúncio como o caminho para agents de voz em produção.
- Gemini-live-duplex-1: identificador do Gemini Live Duplex 1 na Gemini API, usado na Live Interactions API com async tool calling e Google Search grounding.

```
gemini-live-1
gemini-live-duplex-1
```

Fonte: <https://aistudio.google.com/docs/live-api/live-interactions>

## O que muda para você

Para quem usa IA todos os dias, a mudança é de divisão de tarefas: a digitação, o preenchimento de formulário e a organização de material ficam com a máquina, e a revisão e o clique final ficam com você. O caso demonstrado é o modelo dessa relação, a IA abriu o formulário, preencheu, rascunhou as respostas ao suporte e devolveu tudo para revisão.

Isso vale mais em tarefas longas e repetitivas do que em conversas rápidas. Reunir comprovantes numa planilha, preparar respostas a um suporte, comparar itens e organizar pendências são exemplos do tipo de trabalho que a demonstração e o anúncio descrevem. Pergunta de uma linha continua sendo mais rápida digitada.

Imagine que você tem uma tarefa travada na mesa: uma planilha para montar, um rascunho para escrever, um conjunto de dados para organizar. Em vez de pedir sugestões, descreva o resultado que quer e peça a execução em um formato reversível, arquivos de exemplo, rascunho sem envio, lista para conferência. Depois confira e decida você se envia. É o caminho que o próprio Google recomenda: supervisionar de perto e interromper quando for preciso.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## O que conferir antes de confiar

O anúncio traz limites explícitos, e eles definem onde a tecnologia ainda não chega sozinha. Vale ler a nota de rodapé da página oficial antes de montar qualquer expectativa de trabalho com ela.

- Idioma: O Gemini Live Duplex 1 foi otimizado primariamente para inglês. O multilíngue declarado no anúncio é o do Gemini Live 1, com 70+ idiomas.
- Permissões: Câmera e tela só entram quando o acesso é concedido. Nada disso acontece por padrão, e é isso que precisa ser deliberado antes de cada teste.
- Marca d'água: Todo fluxo de áudio do Gemini Live Duplex 1 e do Gemini Live 1 carrega SynthID, uma marca d'água imperceptível que mantém a fala gerada por IA detectável. A marca está no áudio gerado, não no vídeo nem na tela compartilhada.
- Nota da página: Compatibilidade e disponibilidade variam, alguns recursos exigem configuração ou assinatura, a orientação é "supervise closely, interrupt when needed" e a classificação indicativa é 18+.
- Disponibilização: No app Gemini para celular, o Gemini Live 1 está em rollout gradual, então a ausência na sua conta não é erro.
- Segurança: A própria fonte reconhece que áudio full-duplex e vídeo ao vivo trazem novas considerações de segurança, de garantir que sinais curtos de escuta não acabem confirmando conteúdo nocivo a monitorar fluxos contínuos em tempo real. A empresa adaptou avaliações e guardrails e remete aos model cards dos dois modelos.
- Números: Benchmark não é garantia. Os 88,0% valem para o Live 1 no Tau-Bench 3.0 Voice multilíngue, não para o Duplex 1, e a posição #1 e #3 no Artificial Analysis Speech-to-Speech Index aparece sem nomes de concorrentes.
- Custo: O anúncio informa o desconto de 95% em tokens de entrada cacheados, mas encaminha para a página de precificação sem trazer valores por plano nem limites de uso no texto.
- Não confundir produtos: A nova aba Agent do app Gemini teve lançamento inicial limitado a EUA, Canadá, Austrália e Coreia do Sul. A atualização do Gemini Live no celular é outra coisa e não deve ser confundida com a interface Agent.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/#footnote-1>

## O que fazer hoje

A sequência abaixo usa só o que já está aberto: páginas de teste no AI Studio e a Live Interactions API para quem vai construir.

1. Abra https://ai.studio/live-1 com login e faça um teste curto de diálogo por voz. Resultado esperado: você ouve a diferença de naturalidade que o anúncio descreve e entende o formato de uso.
2. Repita o teste em https://ai.studio/live-duplex, e só libere câmera ou tela se quiser de fato testar visão. Resultado esperado: você experimenta a escuta ativa e a interrupção e vê onde o modelo continua observando enquanto fala.
3. Escolha uma tarefa pequena e travada da sua rotina e peça a execução em formato reversível: organizar exemplos fictícios ou preparar um rascunho, sem enviar nada. Resultado esperado: um material pronto para conferência, em vez de uma ação já executada.
4. Confira o resultado campo por campo e só então decida se envia. Resultado esperado: a decisão final continua sua, como a própria orientação de supervisão pede.
5. Se você desenvolve, abra a documentação da Live Interactions API e teste a chamada com gemini-live-1 para uma tarefa de produção ou com gemini-live-duplex-1 para conversa com vídeo. Resultado esperado: uma integração funcionando sobre WebRTC ou WebSocket, com async tool calling disponível.
6. Se a infraestrutura de mídia não é seu problema, avalie uma das plataformas citadas, Agora, Fishjam, LiveKit, Pipecat, Stream Agents ou Vercel, que integram a Gemini Live API e cuidam do streaming em tempo real. Resultado esperado: você monta o agente sem construir a camada de mídia.
7. Depois do primeiro teste, leia as model cards dos dois modelos, para onde a própria página encaminha em busca de avaliações, salvaguardas e testes de segurança. Resultado esperado: você conhece os limites testados antes de usar em trabalho real.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## Glossário

- Full-duplex: Modelo que fala, ouve e vê ao mesmo tempo, em vez de esperar o seu turno para responder.
- Turn-taking: A troca de turnos da conversa, em que um fala e o outro espera para responder.
- Listener cues: Sinais curtos de escuta, como "mm-hmm" e "right", que mostram que o modelo está acompanhando.
- Gemini Live: O recurso de conversa por voz do Google no app Gemini, agora sustentado pelo Gemini Live 1 no celular.
- Gemini Live 1: Modelo de diálogo em tempo real de produção, com 70+ idiomas e 2.000+ vozes, usado em agentes de voz e na execução de tarefas de forma assíncrona.
- Gemini Live Duplex 1: Primeiro modelo full-duplex do Google, que vê, ouve e fala ao mesmo tempo, otimizado primariamente para inglês.
- Gemini 4 Live: Modelo anterior cuja base aprimorada serve de fundação para os dois novos modelos.
- Tool calling / function calls: O modelo usa ferramentas, como abrir páginas e preencher campos, para executar o pedido, em vez de só responder.
- Async tool calling: Chamada de ferramenta que roda sem travar a conversa, permitindo que o modelo continue falando enquanto trabalha.
- Grounding com Google Search: O modelo se apoia em buscas do Google para dar base ao que responde.
- Google AI Studio: Ambiente de navegador do Google para testar modelos, com uma página para o Live 1 e outra para o Duplex 1.
- Live Interactions API: Interface para construir sobre os dois modelos, com suporte a WebRTC e WebSocket.
- Gemini-live-1 e gemini-live-duplex-1: identificadores dos dois modelos na Gemini API.
- Context caching: Reaproveitamento de partes já processadas de uma conversa longa; implícito nos dois modelos, com 95% de desconto nos tokens de entrada cacheados.
- Tau-Bench 3.0 Voice: Benchmark multilíngue do Sierra que mede a taxa de conclusão de tarefas por voz.
- Full-Duplex-Bench v1.5: Benchmark de conversa full-duplex, com média de quatro tarefas: interrupção do usuário, listener cues, fala de fundo e conversas paralelas.
- LiveAV-Bench: Benchmark novo anunciado pelo Google para medir conversa em áudio e vídeo em tempo real, incluindo perguntas visuais, entendimento de tela e alucinação visual.
- Artificial Analysis Speech-to-Speech Index: índice que mede modelos de diálogo por áudio em conclusão de tarefa, raciocínio e preferência humana.
- Hume Real World VoiceEQ: Avaliação humana da naturalidade e da qualidade da conversa, com média geral de 1 a 5 sobre cinco fatores.
- SynthID: Marca d'água imperceptível que o Google coloca no áudio gerado por IA para que continue detectável.
- Liberação gradual (rollout): Distribuição em etapas, em que o recurso chega a algumas contas antes de outras.
- Aba Agent: Nova aba do app Gemini com capacidades agênticas, com lançamento inicial em EUA, Canadá, Austrália e Coreia do Sul.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1>

## Para onde ir depois

O próximo passo natural é sair da leitura e fazer o primeiro teste em ambiente controlado: as páginas do Google AI Studio para o Live 1 e para o Duplex 1, ambas com login, e uma tarefa reversível para você ver o formato do resultado antes de confiar nele.

Depois disso, vale praticar a divisão de trabalho que a demonstração mostra. Pegue uma tarefa longa da sua semana, reunir material em uma planilha, rascunhar respostas, organizar pendências, e peça a execução, confira tudo e guarde o envio para você. É o padrão que a orientação do próprio Google sustenta: supervisão de perto e intervenção quando necessário.

- Testar o Gemini Live 1 em https://ai.studio/live-1 e o Gemini Live Duplex 1 em https://ai.studio/live-duplex, com login.
- Usar o Gemini Live no app Gemini do celular, lembrando que a disponibilização é gradual.
- Praticar com tarefas reversíveis: Rascunhos, exemplos fictícios e listas para conferência, sempre com a decisão final sua.
- Se for construir, ler a documentação da Live Interactions API e testar com gemini-live-1 ou gemini-live-duplex-1.
- Consultar o placar de voz do Tau-Bench em https://taubench.com/leaderboard/?benchmark=voice para acompanhar a evolução das medições.
- Ler os model cards dos dois modelos, para onde a página do anúncio encaminha em busca de avaliações, salvaguardas e testes de segurança.

Fonte: <https://ai.studio/live-1>

## Além do vídeo

- Os dois modelos adotam o novo sistema de nomes introduzido no lançamento do Gemini Transcribe 1.
- A página do anúncio avisa que os resumos exibidos foram gerados por Google AI e que IA generativa é experimental.
- O anúncio afirma que o Gemini Live Duplex 1 estabelece um novo patamar na fronteira de Pareto entre qualidade de conversa e conclusão de tarefas, combinando alta preferência humana com boa precisão de tarefa.
- A empresa descreve que o Gemini Live 1 tem entendimento de vídeo e tela em tempo real quando o acesso é concedido, além do diálogo por voz.
- O anúncio encaminha para o guia de comparação de modelos e para a página de precificação como próximos passos de quem vai construir.
