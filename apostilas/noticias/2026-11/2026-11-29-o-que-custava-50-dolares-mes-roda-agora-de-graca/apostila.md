# O que custava 50 dólares/mês roda agora de graça

_2026-11-29 · noticia_

O Stickman Video Director é uma skill gratuita e de código aberto (licença MIT) para Claude Code e Codex. Ela transforma um roteiro em vídeo animado de bonequinhos palito, com narração, legendas e efeitos sonoros. Esta apostila explica como a skill funciona, a diferença entre os dois modos de criação, o que significam os números do projeto e como começar. Ao terminar, você saberá escolher o modo, usar a prévia do storyboard e conferir o que importa antes de publicar.

## O fato

O Stickman Video Director é uma skill de agente de IA, publicada por kaomei no GitHub. Ela funciona com Claude Code, Codex e outros agentes. Você entrega uma ideia, um artigo, um link ou um roteiro completo, e o agente devolve um vídeo animado de bonequinhos palito, com narração, legendas e efeitos sonoros.

O repositório oficial a descreve como grátis e de código aberto, sob licença MIT. O projeto tinha 7.709 estrelas no GitHub quando a notícia saiu e passou de 9 mil em 29/11/2026. Esse número muda com o tempo, então vale olhar o repositório para ver o valor atual.

O público principal são os canais sem rosto, que publicam em YouTube, Shorts, Reels e TikTok sem que o criador apareça no quadro. O README promete um fluxo de uma mensagem ao vídeo pronto: você manda a mensagem, aprova o roteiro e a prévia, e recebe o vídeo finalizado.

Fonte: <https://github.com/kaomei/stickman-video-director>

## Por que isso importa

Um canal sem rosto costuma depender de aplicativos de vídeo por assinatura. A mensalidade em dólar é só uma parte do custo, porque muitos serviços também cobram créditos a cada geração de vídeo ou de voz. O README do projeto resume a proposta com a frase de que não há After Effects nem mensalidade de 50 dólares por mês, e que dá para publicar todo dia sem esgotamento.

O conceito por trás disso é o de skill: um pacote de instruções e recursos que ensina um agente de IA a executar uma tarefa específica. Em vez de abrir um aplicativo de vídeo e montar cena por cena, você conversa com o agente que já usa para programar. A skill diz a ele como organizar o roteiro, o estilo visual, a narração, as legendas e o som.

Para quem produz em volume, isso muda a conta. O custo de cada vídeo deixa de crescer com o número de gerações e passa a depender da assinatura do agente que a pessoa já tem. Isso reduz também o risco de uma mudança de preço de um aplicativo específico.

Fonte: <https://github.com/kaomei/stickman-video-director>

## Como o fluxo funciona: da mensagem ao vídeo

![Fluxo em três momentos: você envia o ponto de partida, aprova a prévia e o agente renderiz](figuras/03-como-o-fluxo-funciona-da-mensagem-ao-vid.png)

_Fluxo em três momentos: você envia o ponto de partida, aprova a prévia e o agente renderiz_

O fluxo tem três momentos. Primeiro, você envia ao agente o ponto de partida: uma ideia, um artigo, um link da web ou um roteiro completo. Segundo, o agente apresenta o roteiro e uma prévia para você aprovar. Terceiro, depois da aprovação, ele produz o vídeo final com personagens animados, narração, legendas sincronizadas e efeitos sonoros.

Você escolhe o formato de acordo com a plataforma: 16:9 para vídeo horizontal ou 9:16 para vídeo vertical. A skill permite configurar legendas, narração, música de fundo e efeitos sonoros conforme o estilo escolhido. Ela serve tanto para vídeos curtos quanto para conteúdos mais longos.

O ponto de aprovação protege o seu tempo. Se o visual não for o que você imaginava, você descobre antes da renderização final e evita refazer o vídeo inteiro.

Fonte: <https://github.com/kaomei/stickman-video-director>

## A instalação e a prévia

Storyboard é a sequência de cenas planejadas antes da produção. Na skill, o agente mostra o roteiro cena a cena e, no modo B, uma amostra de 20 segundos. Só depois da sua aprovação ele segue para o vídeo completo.

A instalação não tem comando próprio de terminal: o README em português manda enviar ao seu agente o texto abaixo. Se a instalação exceder o tempo limite, o guia de instalação manual do repositório traz a alternativa pelo terminal.

```
Instale este Skill:
https://github.com/kaomei/stickman-video-director

Após a instalação, leia SKILL.md e me avise que está pronto.
```

Fonte: <https://github.com/kaomei/stickman-video-director/blob/main/README.pt-BR.md>

## Os dois modos de criação

O repositório descreve dois caminhos para gerar as imagens. No modo A, chamado de Model Engine, os prompts e o storyboard alimentam modelos de geração de vídeo, que produzem os clipes diretamente. O resultado tem movimento natural e iluminação de cinema. Esse modo serve a quem tem acesso a recursos de geração de vídeo, como Google Flow, APIs acessíveis ou modelos locais próprios. O custo consome créditos de geração, e vídeos mais longos ficam bem mais caros por causa das novas tentativas.

No modo B, chamado de Code Engine, o agente gera recursos visuais em camadas (personagens, cenários e objetos), escreve código para animar e compor, e renderiza localmente. Os personagens ficam consistentes porque os recursos são reutilizáveis. Você também controla com precisão o ritmo da linha do tempo e o layout, e faz ajustes locais com facilidade.

O modo B é o que sustenta a promessa de custo baixo. Segundo o README, ele não usa créditos de modelo de vídeo e renderiza com a cota que você já tem no agente, mais ferramentas básicas de imagem e de voz (TTS). Ele é indicado para quem tem assinatura ativa de Codex ou Claude Code e quer aproveitar a cota de programação que sobra. Nele, quem anima é o próprio agente.

- Modo A (Model Engine): gera clipes com modelos de vídeo. Entrega roteiro de storyboard, prompts de cena e, se desejado, o arquivo de vídeo completo.
- Modo B (Code Engine): anima camadas com código e renderiza localmente. Entrega uma biblioteca de recursos em camadas e o arquivo de vídeo completo.
- Fluxo do modo B: você confirma o roteiro e uma amostra de 20 segundos do estilo escolhido, e o agente cuida de recursos, código, animação, legendas, áudio e renderização local.

Fonte: <https://github.com/kaomei/stickman-video-director>

## Os estilos visuais

A skill traz uma biblioteca de estilos prontos, para o vídeo ter um visual consistente do começo ao fim. A página oficial apresenta 17 estilos, divididos em duas séries, A e B, com exemplos animados de cada um.

Entre os estilos citados estão o preto e branco clássico, o traço minimalista, o pop moderno, o desenho colorido à mão, a caverna pré-histórica, a TV retrô, as histórias aconchegantes, o suspense de sobrevivência, o desenho histórico, o explicador com avatar, o noir âmbar, a animação de histórias com memes, a animação de mangueira de borracha (rubber hose), o teatro pixelado, o estilo Studio Ghibli, a mitologia grega e o mundo de blocos (voxel).

A escolha do estilo deve seguir o tipo de conteúdo. O README sugere, por exemplo, o preto e branco para explicadores dinâmicos, a caverna pré-histórica para histórias curtas com reviravolta, e a TV retrô para mistérios fictícios. Veja os exemplos e os temas sugeridos de cada estilo no repositório antes de decidir.

Fonte: <https://github.com/kaomei/stickman-video-director>

## Narração, legenda e som prontos para postar

O arquivo final inclui narração encaixada no ritmo da fala, efeitos sonoros e legendas dinâmicas. Isso significa que você não precisa de uma etapa separada de edição de áudio e de texto. O vídeo sai pronto para subir em Reels ou TikTok, sem você aparecer no quadro.

Antes de renderizar, vale confirmar o formato (16:9 ou 9:16) e a configuração de legendas, voz, música e efeitos, porque essas escolhas definem se o vídeo serve ao YouTube, aos Shorts ou ao TikTok.

Fonte: <https://github.com/kaomei/stickman-video-director>

## O que o nosso teste mostrou

Instalamos a skill e gravamos uma sessão real para conferir a promessa de uma mensagem ao vídeo pronto. O teste confirma o fluxo de roteiro, aprovação e prévia, e mostra onde ele pede mais do que uma mensagem.

- Ambiente: Claude Code com o modelo Haiku 5.5, esforço médio, modo B, estilo B1 (traço minimalista), 16:9, 20 segundos, legendas em português, sem narração.
- Roteiro: apareceu 22 segundos depois do pedido, cena a cena, com as escolhas que o agente fez.
- Prévia: saiu cerca de 4 minutos e 50 segundos depois do pedido, com 6 cenas, legendas, música e efeitos da biblioteca embutida. O render em si levou 13 segundos.
- Filme final: não fechou. A skill exige uma revisão independente de imagem e som antes de liberar o render final, e o agente se recusou a inventar essa revisão.
- Narração: não foi testada. Sem serviço de voz conectado, a skill não gera fala; no teste, o vídeo saiu só com legendas.
- Custo: o render e o áudio foram locais e sem chave de serviço. O agente gastou cerca de 95 mil tokens de saída na sessão, dentro do plano que já estava pago.
- Conversa: a mensagem do pedido tinha modo, estilo, formato, duração, tema e restrições. Até a prévia bastaram ela e um "aprovado"; a sessão inteira teve 11 mensagens.

## Os números

![O repositório tem 7.709 estrelas no GitHub, um sinal de interesse da comunidade.](figuras/09-os-numeros.png)

_O repositório tem 7.709 estrelas no GitHub, um sinal de interesse da comunidade._

- 7.709 estrelas no GitHub: é a contagem de pessoas que marcaram o repositório como favorito. Indica interesse da comunidade, e não qualidade técnica garantida. O valor muda com o tempo.
- 50 dólares por mês: é o valor que o README usa como exemplo da mensalidade de um aplicativo de vídeo (a expressão dele é 'SaaS tax'). Serve de comparação com o custo fixo zero da skill, mas o preço real de cada aplicativo varia.
- 17 estilos: é a quantidade que a página oficial apresenta na biblioteca, entre as séries A e B.
- 20 segundos: é a duração da amostra que você confirma no modo B antes de o agente produzir o vídeo completo.
- 16:9 e 9:16: são as proporções de tela disponíveis, horizontal e vertical.
- Licença MIT: é uma licença aberta e permissiva, que permite usar o código livremente.

Fonte: <https://github.com/kaomei/stickman-video-director>

## O que muda para você

Quem tem canal sem rosto passa a concentrar a produção em um único lugar, o agente de IA que já usa. Em vez de pagar um aplicativo de vídeo, outro de voz e créditos extras, você usa a cota do Claude Code ou do Codex que já está na sua assinatura, no modo B.

Exemplo: imagine que você escreveu um roteiro de 60 segundos sobre um fato curioso e quer publicar no TikTok. Você escolhe o formato 9:16, define um estilo (por exemplo, a TV retrô), manda o texto ao agente, revisa o roteiro e a prévia, e aprova. O agente então renderiza o vídeo final com narração, legendas e efeitos sonoros.

Para quem não tem acesso a geradores de vídeo, o modo B abre a produção. Para quem já tem, o modo A dá movimento mais fluido, ao custo de créditos.

Fonte: <https://github.com/kaomei/stickman-video-director>

## O que fazer hoje

1. Abra o repositório oficial no GitHub e leia a documentação em português (README.pt-BR.md). Resultado esperado: você entende os estilos e os dois modos.
2. Escolha o modo: A, se você tem acesso a modelos de geração de vídeo, ou B, se quer usar a cota do seu Claude Code ou Codex. Resultado esperado: você sabe de onde virá o custo de cada vídeo.
3. Envie ao agente o pedido de instalação da seção "A instalação e a prévia". Resultado esperado: o agente reconhece a skill e avisa que está pronto.
4. Escolha um estilo olhando os exemplos animados do repositório e defina o formato, 16:9 ou 9:16. Resultado esperado: você tem estilo e proporção definidos para a plataforma de destino.
5. Envie ao agente uma ideia, um artigo, um link ou um roteiro completo. Resultado esperado: o agente devolve o roteiro para a sua revisão.
6. Leia o roteiro que o agente devolve e aprove a prévia. Resultado esperado: o agente só renderiza o vídeo final depois da sua aprovação.

Fonte: <https://github.com/kaomei/stickman-video-director/blob/main/README.pt-BR.md>

## O que conferir

- Custo fixo zero vale para o modo B e depende da cota da sua assinatura de agente. Se a cota acabar, a produção para. O modo A consome créditos de geração de vídeo.
- As estrelas no GitHub medem popularidade. Elas não garantem que o resultado atenda ao que você precisa, então teste com um vídeo curto antes de planejar uma série.
- Aprove a prévia com atenção. É nesse ponto que se evita refazer o vídeo quando o visual não é o esperado.
- Confira os requisitos e a licença no README antes de instalar. O projeto é MIT, mas ele também cita parceiros de API e serviços externos para geração de imagem, vídeo e áudio, que têm cobrança própria.
- Revise o roteiro, os fatos e a narração antes de publicar. O agente produz o vídeo, mas a responsabilidade pelo conteúdo é de quem publica.
- Verifique o valor atual de estrelas e a lista de estilos diretamente no repositório, porque o projeto recebe atualizações.

Fonte: <https://github.com/kaomei/stickman-video-director>

## Glossário

- Skill: pacote de instruções que ensina um agente de IA a executar uma tarefa específica.
- Agente: programa de IA que executa tarefas por conta própria, como o Claude Code ou o Codex.
- Canal sem rosto (faceless): canal de vídeo em que o criador não aparece no quadro.
- Storyboard: sequência de cenas planejadas antes da produção do vídeo.
- Prévia: amostra que o agente mostra antes da renderização final, para você aprovar.
- Renderizar: gerar o arquivo de vídeo final a partir das cenas, do áudio e das legendas.
- TTS (text to speech): tecnologia que transforma texto em voz falada.
- Código aberto: software cujo código pode ser lido, usado e modificado por qualquer pessoa, conforme a licença.
- Licença MIT: licença aberta e permissiva que permite usar o código livremente.
- Model Engine (modo A): modo que gera os clipes com modelos de geração de vídeo.
- Code Engine (modo B): modo que anima recursos em camadas com código e renderiza localmente.
- Cota: limite de uso incluído na sua assinatura de um agente de IA.

## Para onde ir depois

- Escolha um roteiro curto e faça um primeiro vídeo de teste no modo que combina com a sua assinatura.
- Compare dois ou três estilos com o mesmo roteiro, para ver qual combina mais com o seu público.
- Leia o FAQ e a seção de estilos do README, que trazem os temas sugeridos para cada visual.
- Acompanhe o repositório no GitHub, marcando a estrela, para saber quando saírem novos estilos.

Fonte: <https://github.com/kaomei/stickman-video-director>

## Além do vídeo

- O README oferece versões em vários idiomas, entre eles inglês, chinês, japonês, coreano, francês, turco e indonésio, além do português.
- O repositório lista parceiros de API para geração de imagem, vídeo e áudio, com serviços de cobrança por uso.
- A página oficial traz exemplos animados de cada estilo, com temas sugeridos de conteúdo.
- O projeto tem um guia no X, um FAQ, um roteiro de evolução até 10.000 estrelas e uma seção de comunidade.
