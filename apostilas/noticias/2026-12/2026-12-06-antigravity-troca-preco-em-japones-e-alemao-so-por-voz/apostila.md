# Antigravity troca preço em japonês e alemão só por voz

_2026-12-06 · noticia_

Esta apostila explica o modo de voz do Antigravity, em que você trabalha só com a voz, na sua língua, e o agente responde em voz enquanto executa a tarefa. O exemplo é a atualização do componente de preço de um site em japonês e alemão, do primeiro pedido à aplicação do layout escolhido. Ao final, você sabe pedir a mudança, comparar opções, aprovar uma checagem falando e enviar um PDF de marca. Você também sabe quais aprovações ainda exigem clique e o que conferir antes de confiar no resultado.

## O fato

O Antigravity ganhou um modo de voz. Com ele, você trabalha só com a voz, na sua língua. Você fala com o agente do mesmo jeito que digitaria um prompt, e ele responde em voz enquanto programa, escreve no Google Docs ou faz outro tipo de trabalho.

No exemplo que esta apostila acompanha, o pedido é atualizar o componente de preço do site em japonês e alemão. O agente gera os arquivos de localização, mostra opções de layout e aplica a opção escolhida. Tudo acontece em conversa, sem digitar prompt.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## Por que isso importa

Localizar é adaptar um produto, como um site, para outro idioma. No componente de preço, isso costuma significar mexer nos arquivos que guardam os textos de cada idioma, corrigir rótulos e revisar o resultado na tela. Cada idioma novo soma mais um bloco de trabalho manual.

O modo de voz muda a forma desse trabalho. Você descreve o resultado que quer e o agente cuida da parte de abrir arquivos e preparar a mudança. Enquanto isso, você acompanha o andamento pela fala e pela tela, e intervém quando precisa.

## Escolher a voz

Ao iniciar o modo de voz, o sistema pede que você escolha uma voz. Na demonstração, o agente se apresenta com as vozes Fala e Arlo. Você pode escolher qualquer uma e trocar depois, quando quiser.

A escolha da voz não muda o trabalho do agente. Ela só define como você ouve as respostas durante a conversa.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## O pedido falado

Este é o pedido usado no exemplo, copiado como foi falado. Ele diz o que você quer (atualizar o componente de preço), em quais idiomas (japonês e alemão) e pede ajuda para executar. Você pode fazer pedidos parecidos com outros idiomas e com os seus próprios componentes, trocando o que for preciso.

O agente responde que vai gerar os arquivos de localização e começa a montá-los. Ele também narra o que está fazendo, então você sabe em que etapa está.

```
Hey, so we want to update the pricing component in our website in different languages, specifically Japanese and German. Can you help us do that?
```

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## Comparar layouts antes de aplicar

![Três passos para comparar layouts em japonês e alemão antes de aplicar um deles.](figuras/05-comparar-layouts-antes-de-aplicar.png)

_Três passos para comparar layouts em japonês e alemão antes de aplicar um deles._

Antes de mexer no código, você pode pedir exemplos e compará-los. No exemplo, o agente gera algumas opções de layout e mostra os idiomas alternando na tela. Assim você vê como o componente fica em japonês e em alemão antes de escolher.

Isso importa porque textos em idiomas diferentes ocupam espaços diferentes. Um layout que funciona com um idioma pode ficar apertado ou desalinhado com outro. Comparar na tela ajuda a pegar esse problema antes da aplicação.

Exemplo: você pede as opções, alterna entre japonês e alemão e diz qual quer aplicar. O agente recebe a escolha e aplica no componente de preço, sem que você precise abrir o arquivo.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## Aprovar a checagem só com a voz

Para rodar a checagem de localização, o agente precisa de permissão. Ele pergunta se pode rodar o teste em 17 idiomas e oferece quatro respostas: aprovar uma vez, aprovar para esta conversa, aprovar globalmente ou negar. Na demonstração, a resposta foi aprovar só para esta conversa, falando.

Essa aprovação por voz evita a sequência de cliques que costuma travar tarefas desse tipo no meio do caminho. O agente segue assim que recebe a resposta e roda o teste.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## Enviar o PDF de marca

Com o modo de voz ligado, você pode enviar texto, PDF ou imagem durante a conversa. No exemplo, o PDF tem os padrões visuais da marca, e o pedido é que o código siga esses padrões ao atualizar o componente.

O agente revisa o arquivo e ajusta o componente para cumprir as diretrizes. Isso resolve o caso comum de lembrar, no meio do trabalho, de um material que deveria ter sido passado antes.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## Idioma da conversa e velocidade da fala

O modo de voz aceita conversa na sua língua. No exemplo, a conversa segue em bengali, e o agente continua a tarefa do componente de preço nessa língua. Assim, o idioma deixa de ser barreira para pedir uma mudança.

O agente às vezes fala muito. Por isso, o modo de voz permite ajustar a velocidade da reprodução. Você ouve as respostas no ritmo que consegue acompanhar.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## O Gemini 4 Live por trás do modo de voz

O modo de voz do Antigravity é movido a Gemini. O anúncio do Gemini 4 Live, publicado em 2 de dezembro de 2026, diz que esse modelo alimenta o modo de voz nativo no app desktop e na CLI do Antigravity. Segundo o anúncio, ele também permite que o usuário ouça atualizações de progresso enquanto os agentes trabalham, interrompa no meio de uma tarefa para dar nova direção e aprove passos de rotina falando.

Os recursos de tradução ao vivo, de vídeo proativo e as vozes para desenvolvedores são apresentados no anúncio em outros produtos, como o Google AI Studio e a Gemini Live API. O que você lê no modo de voz do Antigravity é o que está descrito nesta apostila.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate>

## Os números

![Contador com 17 idiomas, o alcance da checagem de localização que o agente pede para rodar](figuras/10-os-numeros.png)

_Contador com 17 idiomas, o alcance da checagem de localização que o agente pede para rodar_

- 17 idiomas: é o alcance da checagem de localização que o agente pede permissão para rodar. Ela verifica o layout nesses idiomas. Não mede se a tradução está correta nem se o texto soa natural.
- 2 idiomas no pedido: japonês e alemão, os dois idiomas da atualização do componente de preço no exemplo. O número mostra o escopo do pedido, não o resultado da tradução.
- Opção 2: layout minimal split, aplicado ao componente de preço no exemplo. Ela foi a escolhida entre as opções apresentadas pelo agente, e a escolha foi feita por voz.
- 4 respostas para a permissão: aprovar uma vez, aprovar para esta conversa, aprovar globalmente ou negar. O número define o alcance da aprovação, então vale ler cada opção antes de responder.

## O que muda para você

![Mudança do trabalho manual com arquivos para a descrição do resultado ao agente.](figuras/11-o-que-muda-para-voce.png)

_Mudança do trabalho manual com arquivos para a descrição do resultado ao agente._

Você deixa de operar cada arquivo e passa a descrever o resultado. O trabalho de abrir o arquivo de localização, corrigir o rótulo e refazer a checagem fica com o agente, e você acompanha e decide os pontos importantes.

Exemplo: você precisa de um componente de preço em japonês e alemão. Em vez de abrir cada arquivo, pede a mudança em voz alta, compara os layouts na tela, escolhe um, aprova a checagem falando e envia o PDF de marca. Tudo acontece na mesma conversa, do pedido até a aplicação.

Na prática, o ganho é ter menos passos manuais no fluxo. Vale medir isso no seu caso: anote quantos passos manuais sumiram da sua rotina depois de usar o modo de voz numa tarefa real.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## O que fazer hoje

1. Abra o modo de voz do Antigravity, em antigravity.google. Resultado esperado: o agente se apresenta com uma voz e pergunta o que você tem em mente.
2. Escolha a voz quando o sistema pedir. Resultado esperado: a voz escolhida passa a responder você, e você pode trocá-la depois.
3. Peça a localização em voz alta, usando o pedido da seção O pedido falado. Resultado esperado: o agente diz que vai gerar os arquivos de localização e começa o trabalho.
4. Peça exemplos de layout e diga em voz alta qual quer ver. Resultado esperado: o agente mostra as opções e alterna os idiomas na tela.
5. Diga qual opção aplicar. Resultado esperado: o agente aplica a escolha no componente de preço e informa o que foi feito.
6. Aprove a checagem de localização falando. Resultado esperado: o agente roda o teste nos 17 idiomas e relata o andamento.
7. Com o modo de voz ligado, envie o PDF de marca. Resultado esperado: o agente revisa o arquivo e ajusta o componente para seguir os padrões.
8. Ajuste a velocidade da reprodução se a fala estiver rápida demais. Resultado esperado: as respostas seguem no ritmo que você escolheu.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## O que conferir

- A permissão tem alcance. Aprovar uma vez vale só para aquele teste. Aprovar para esta conversa vale até o fim da conversa. Aprovar globalmente amplia a permissão para além dela. Escolha a opção que corresponde ao risco que você aceita.
- Ações de alto impacto ainda pedem clique. Segundo o anúncio do Gemini 4 Live, no modo de voz do Antigravity os passos de rotina podem ser aprovados falando, mas as ações de alto impacto continuam exigindo um clique.
- O teste de 17 idiomas verifica o layout, não a qualidade da tradução. Antes de publicar o texto em japonês ou alemão, leia os textos com alguém que conheça o idioma.
- O PDF de marca é revisado pelo agente, mas a conferência final é sua. Confirme que o componente segue os padrões visuais antes de colocá-lo no ar.
- Confira as mudanças feitas no código antes de publicar. A conversa mostra o andamento, e o resultado final fica no seu projeto.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate>

## Glossário

- Modo de voz: forma de trabalhar com o agente só pela fala, com respostas também em voz.
- Agente: programa de IA que executa tarefas, como escrever código, a partir dos pedidos que recebe.
- Localização: adaptação de um produto, como um site, para outro idioma e região.
- Componente de preço: parte da página que mostra os preços.
- Arquivos de localização: arquivos que guardam os textos de cada idioma usado no produto.
- Layout: a disposição dos elementos na tela, como textos, botões e espaços.
- Teste de localização: checagem que verifica se a tela funciona e se mantém o layout nos idiomas testados.
- Permissão: autorização que o agente pede antes de executar uma ação, como rodar um teste.
- Diretrizes de marca: regras de cores, fontes e padrões visuais de uma marca.
- Velocidade de reprodução: o ritmo em que a fala do agente é tocada para você.
- Gemini 4 Live: modelo de voz do Google que, segundo o anúncio, alimenta o modo de voz do Antigravity.

## Para onde ir depois

- Teste o modo de voz numa mudança pequena em um componente seu e registre quantos passos manuais sumiram.
- Pratique pedir o resultado, e não cada passo: descreva o que quer, compare as opções na tela e aprove as checagens falando.
- Leia o anúncio oficial do modo de voz do Antigravity para ver as novidades que ele traz.
- Reserve um momento para conferir os textos em cada idioma antes de publicar qualquer mudança de preço.

Fonte: <https://antigravity.google/blog/antigravity-voice-mode/>

## Além do vídeo

- Gemini 4 Live Translate: tradução de fala ao vivo em mais de 70 idiomas, com início mais rápido e redução de eco para ouvir pelo alto-falante, segundo o anúncio do Gemini.
- Gemini 4 Live: início de áudio em 0,39 segundo, mais de 3 vezes mais rápido que o Gemini 3.8 Live, segundo o anúncio. Esse número mede o modelo, não o modo de voz do Antigravity.
- Gemini 4 Live: 79,6% no Tau Voice v2, contra 65,1% do Gemini 3.8 Live, medido no nível alto de raciocínio. É um resultado do modelo, não do Antigravity.
- Vozes para desenvolvedores: mais de 2.000 vozes predefinidas no Google AI Studio e na Gemini Live API, além de replicação de voz personalizada para projetos de nível 3 na Gemini API.
- Vídeo proativo: o Gemini 4 Live analisa a câmera ou a tela e avisa quando a cena muda, com botão no Google AI Studio e em prévia na Gemini Live API.
- Aira: a Aira Explorer testa um protótipo de vídeo proativo que descreve o ambiente e avisa sobre novos objetos que entram no quadro, segundo o anúncio.
- Search Live: respostas visuais em tempo real junto com o áudio, com lançamento global nas próximas semanas, segundo o anúncio.
- Gemini 4 Live no Gemini app, com vozes com sotaques locais dos Estados Unidos, do Reino Unido, da Índia, da Indonésia, da Coreia do Sul e do Brasil.
- Óculos inteligentes com Gemini integrado, com lançamento marcado para 10 de dezembro, segundo o anúncio.
