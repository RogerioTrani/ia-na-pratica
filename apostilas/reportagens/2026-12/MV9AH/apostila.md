# Troque a Alexa pelo Home Assistant com um cabo no Echo Dot

_2026-12-31 · reportagem_

Um aparelho de casa inteligente que perde a nuvem para de funcionar mesmo com o hardware inteiro, e hoje existe caminho para devolvê-lo ao uso dentro de casa. A apostila explica como Claude Code e outras IAs agentes encurtam a engenharia reversa desses protocolos e por que o Home Assistant virou o destino comum dos resgates. Cada caso vem com o preço real: o Echo Dot de segunda geração pediu um cabo USB, o Rowenta Intense Pure Air Connect exigiu arrancar o módulo de Wi-Fi e colocar um ESP32-S3 no lugar, e o Hello Sense precisou de breakout board, adaptador USB-UART e sobreviveu a uma gravação de firmware que inutilizou o aparelho na primeira tentativa. Depois da leitura você escolhe projeto pelo critério certo, lê a lista de peças antes de se animar, sabe o que herda ao dispensar a nuvem e consegue dizer quais aparelhos da sua gaveta valem a tentativa.

## O contexto

Um gadget de casa inteligente depende de duas coisas para viver: o hardware na sua prateleira e o servidor da empresa que o fabricou. O hardware costuma durar anos. O servidor dura enquanto o balanço da fabricante permitir, e some quando a empresa quebra, corta custo de hospedagem ou encerra o suporte. O aparelho continua bom de peça e inútil de função.

Foi isso que derrubou o Hello Sense quando a Hello faliu em 2017, o botão Logi POP quando a Logitech desligou a nuvem em 2025 e os medidores da OneMeter depois da falência da empresa. Três categorias diferentes de produto, um mesmo motivo de morte.

O que mudou agora é o tempo necessário para reescrever esse serviço. Engenharia reversa de protocolo exigia muito tempo de investigação. Com Claude Code e outras IAs agentes, essa investigação encolhe: a ferramenta organiza o que se sabe, sugere o caminho e escreve o software substituto. Continua sendo trabalho de pessoa, que precisa saber o que pedir e conferir o resultado.

Existem duas saídas técnicas para o aparelho órfão. A primeira refaz o serviço que a nuvem prestava e traz tudo para a rede local, normalmente com o Home Assistant como central. A segunda grava um sistema operacional novo no aparelho para mantê-lo vivo sem o fabricante. Os casos desta apostila misturam as duas rotas, e o destino comum é a central local.

Fonte: <https://www.home-assistant.io>

## O que a IA agente muda no trabalho de engenharia reversa

Engenharia reversa é descobrir como um aparelho conversa com o mundo quando ninguém lhe entrega o documento. Ele fala por mensagens de rede, comandos Bluetooth de baixa energia ou chamadas a uma API; decifrar esse idioma é o que permite escrever um substituto para o servidor que sumiu.

A IA agente participa de partes bem definidas do processo: interpretar o protocolo capturado, gerar o software que responde no lugar da nuvem e orientar a ligação física do aparelho ao computador. O custo que mais cai aqui é o de investigação, justamente a etapa que tornava o resgate caro.

Para descobrir por onde conectar, as marcações do chip ou uma foto da placa já bastam como ponto de partida. Você envia isso à ferramenta e ela indica quais contatos usar e qual adaptador comprar. A escolha da peça e o erro da escolha continuam sendo seus.

Uma barreira permanece de pé: a IA derruba o custo da engenharia reversa e não derruba o custo da peça, do risco físico e do tempo de bancada. Todo o resto desta apostila é a consequência dessa distinção.

Fonte: <https://www.anthropic.com>

## Echo Dot de segunda geração: um cabo USB e o aparelho vira satélite de voz

O Echo Dot de segunda geração é o exemplo de resgate acessível, porque o projeto pediu um cabo USB e mais nada, com o hardware já parado na gaveta. A caixa vira satélite de voz: capta o seu comando de outro cômodo e fala com o Home Assistant, sem a Alexa no meio.

O que se conserva é a melhor parte de qualquer Echo, o processamento de microfones da Amazon, que resolve o problema clássico de pedir algo ao aparelho do outro lado da sala. No lugar da assistente entra o hassmic, um pequeno daemon que a central enxerga como dispositivo ESPHome. O Echo passa a ser tratado pela casa como mais um microfone e alto-falante de rede, e não como produto Amazon.

O passo a passo está pronto e scriptado, o que reduz muito o improviso. Primeiro se grava o TWRP, o ambiente de recuperação que aceita outro sistema. Depois vem o Fire OS, o software novo é configurado e as brechas são fechadas para a Amazon não sobrescrever o serviço por cima do seu trabalho. O Claude Code escreveu boa parte desse código, e o aparelho voltou a comandar a casa.

Fonte: <https://esphome.io>

## OneMeter: a fornecedora faliu e o medidor continuou medindo

A OneMeter era uma empresa pequena, que fabricava medidores de energia por Bluetooth de baixa energia, e faliu. Com ela parou o serviço que transformava a leitura do aparelho em informação útil dentro de casa.

Alguém pegou um desses medidores, usou o Claude para refazer o caminho e amarrou tudo no Home Assistant. Desde então o medidor funciona sem nunca mais precisar da nuvem.

Este é o retrato mais limpo da promessa inteira: a fornecedora sumiu, o hardware continuou bom, o serviço renasceu local. Quem ficou com um medidor usado não precisou comprar modelo novo para voltar a acompanhar consumo, e falência de fabricante deixou de ser sentença de morte para um aparelho que ainda mede direito.

Fonte: <https://www.xda-developers.com/claude-code-brought-back-the-smart-home-gadgets-their-makers-abandoned/>

## Rowenta Intense Pure Air Connect: quando o resgate exige abrir o aparelho

![O que sai do purificador Rowenta e o que entra no lugar dele no resgate.](figuras/05-rowenta-intense-pure-air-connect-quando-.png)

_O que sai do purificador Rowenta e o que entra no lugar dele no resgate._

O Rowenta Intense Pure Air Connect é o caso mais fundo desta lista porque ali o trabalho não parou no software. Imitar o serviço que sumiu não bastou: o projeto arranca o módulo de Wi-Fi original do purificador e coloca no lugar um ESP32-S3, plaquinha microcontroladora que passa a assumir a conexão inteira do aparelho.

A nuvem sai da história e o aparelho volta a viver na rede local, comandado pela central. A troca de módulo é a fronteira entre os resgates: abaixo dela ficam os projetos de software e cabo, acima ficam os que pedem desmontagem e conhecimento de hardware.

O preço aparece na habilidade exigida: desmontar equipamento, mexer no hardware interno e arriscar o aparelho inteiro. Isso não é tutorial de fim de tarde, e uma descrição impressionante do resultado não encurta a lista de peças.

Fonte: <https://www.xda-developers.com/claude-code-brought-back-the-smart-home-gadgets-their-makers-abandoned/>

## Hello Sense: quase dez anos no armário e uma gravação que deu errado

O Hello Sense nasceu no Kickstarter como uma esfera de criado-mudo. Ela dava a nota do sono pela qualidade do ambiente do quarto, em vez de se limitar a dados do corpo, e funcionava sem assinatura. A Hello faliu em 2017 e todos os aparelhos pararam.

O Sense de Joseph Spurrier passou quase dez anos guardado no armário. Ele tinha bagagem em perícia digital e vinha usando IA agente para escrever software e reaproveitar tecnologia que achava que viraria lixo, então atacou o sensor com o Claude, que ajudou a reescrever o caminho que a nuvem da Hello fazia.

O software sozinho não resolvia: foi preciso uma placa de adaptação, a breakout board, e um adaptador USB-UART para ligar a placa do Sense ao computador. Na primeira gravação veio o firmware de uma placa revisada, diferente da que estava na mesa, e o aparelho inutilizou.

Ele insistiu, refez a escolha do firmware e o sensor voltou a acompanhar o sono, conectado ao aplicativo. O desfecho positivo não apaga o teste que perdeu o aparelho no caminho, e é isso que faz do Sense o caso que destrói a ideia de resgate sem atrito.

Fonte: <https://www.xda-developers.com/claude-code-brought-back-the-smart-home-gadgets-their-makers-abandoned/>

## Logi POP, Smarter Coffee e os outros casos

O padrão não depende de uma única categoria de produto. Em 2025 a Logitech desligou a nuvem e o botão Logi POP ficou mudo; já existe projeto para devolvê-lo ao uso.

A Smarter Coffee de primeira geração voltou a rodar no Home Assistant, embora a empresa tenha abandonado o suporte. A lista de casos parecidos passa de dezena e cobre botão, cafeteira, medidor de energia, purificador, caixinha de som e sensor de sono.

A central local assume o serviço do servidor que evaporou e vira abrigo comum para equipamento órfão. Ela dá o destino, a interface e as automações; a recuperação de cada aparelho continua sendo um trabalho separado.

Fonte: <https://www.home-assistant.io>

## O custo de arquitetura de trocar a nuvem pelo local

![O que muda quando o Home Assistant assume o serviço: onde ele roda e quem mantém a camada.](figuras/08-o-custo-de-arquitetura-de-trocar-a-nuvem.png)

_O que muda quando o Home Assistant assume o serviço: onde ele roda e quem mantém a camada._

Com o Home Assistant no lugar, o aparelho dispensa a nuvem original para executar a função recuperada. Você troca a dependência de uma empresa por uma infraestrutura sob o seu controle, rodando numa máquina dentro de casa, o que também tira o serviço da volatilidade do mercado.

O preço dessa autonomia é herdar a camada que a fabricante mantinha: instalação, adaptação, integração e atualização. Antes havia gente paga para isso; depois do resgate, o time é você, com o tempo e a atenção que a tarefa pede a cada nova versão da central.

O filtro sai daí. Um gadget velho merece resgate quando o hardware continua bom, a função importa na rotina e existe projeto documentado o bastante para reduzir o improviso. Faltando uma dessas condições, a chance de perder o aparelho no caminho sobe, e o caso do Sense mostra que isso acontece até com quem tem perícia digital.

Fonte: <https://www.home-assistant.io>

## Coletâneas de resgates: o caminho mais curto

Alguns sites já reúnem os casos de recuperação de hardware feitos com ajuda do Claude. Para quem tem aparelho parado na gaveta, é o melhor começo: ali aparece o que já deu certo em modelo específico, em vez de abrir uma investigação do zero.

Reutilizar um projeto pronto começa pela compatibilidade da placa e pelo pacote de software. A mesma linha de produto pode ter mais de uma revisão de placa, e é esse detalhe que decide se o firmware do tutorial serve no seu aparelho.

Você herda um procedimento que alguém já testou. Isso corta o improviso e corta o risco de perder o aparelho no caminho, que é exatamente o ponto em que o Hello Sense quase ficou.

Fonte: <https://www.xda-developers.com/claude-code-brought-back-the-smart-home-gadgets-their-makers-abandoned/>

## Como funciona na prática

Imagine que a sua casa tem um Echo Dot de segunda geração encostado, um purificador Rowenta Intense Pure Air Connect sem nuvem e alguma paciência para aprender. O primeiro movimento é listar o que cada um faz e quais peças o projeto pede, porque o nível de dificuldade do resgate aparece na lista de peças, não no título do tutorial.

O Echo cai no nível mais baixo: o cabo USB já existe, o processo é scriptado, o hassmic entra na central como dispositivo ESPHome e o TWRP abre caminho para o Fire OS. Você roda um procedimento que alguém já executou num aparelho igual, e o risco se concentra em seguir a ordem, inclusive o bloqueio que impede a Amazon de sobrescrever o trabalho.

O Rowenta cai no nível mais alto: o projeto arranca o módulo de Wi-Fi e solda a dependência no hardware, com um ESP32-S3 no lugar da plaquinha original. Se a sua casa não tem bancada, o projeto certo não é o de descrição mais impressionante, e sim o que você executa sem transformar um gadget barato em serviço de assistência técnica.

O Sense fica entre os dois e ensina a lição que não aparece no resultado final: breakout board e adaptador USB-UART comprados, firmware errado escolhido, aparelho inutilizado na primeira gravação. Um orçamento honesto para qualquer resgate fundo entra peças, tempo de investigação e a chance real de perder o hardware.

Fonte: <https://www.xda-developers.com/claude-code-brought-back-the-smart-home-gadgets-their-makers-abandoned/>

## Linha do tempo

- Antes de 2017: O Hello Sense nasce no Kickstarter como esfera de criado-mudo, com nota de sono baseada em métricas de ambiente e sem assinatura.
- 2017: a Hello faliu, e todos os Sense pararam de funcionar nas mãos de quem tinha comprado.
- 2017 a 2026: o Sense de Joseph Spurrier ficou quase dez anos guardado no armário, até o resgate com Claude, breakout board e adaptador USB-UART.
- Depois da falência da OneMeter: os medidores de energia BLE perderam o serviço da empresa e um deles foi religado ao Home Assistant pelo Claude, funcionando sem nuvem desde então.
- 2025: a Logitech desligou a nuvem que sustentava o Logi POP, e o botão inteligente ficou mudo; depois apareceu projeto para devolvê-lo ao uso.
- Dezembro de 2026: Circulam coletâneas de recuperações de hardware guiadas pelo Claude, com mais de dezena de casos, incluindo Rowenta Intense Pure Air Connect e Smarter Coffee de primeira geração.

Fonte: <https://www.xda-developers.com/claude-code-brought-back-the-smart-home-gadgets-their-makers-abandoned/>

## Quem ganha e quem perde

Ganha quem tem aparelho com hardware saudável e função que ainda importa. O resgate devolve ao gadget uma utilidade que a fabricante deixou de sustentar, e a despesa de nuvem desaparece do lado do usuário porque o serviço passa a rodar na máquina da casa.

Ganha também quem já mantém um Home Assistant. Cada aparelho recuperado entra numa central conhecida, com as automações que já existem, e o satélite de voz feito de Echo Dot mostra isso na prática: microfone de outro cômodo, resposta da central, nada de assistente da Amazon no meio.

Perde espaço quem esperava facilidade de produto. O procedimento testado é o de outra pessoa: a sua placa pode ser de outra revisão, e no caso do Sense a incompatibilidade só apareceu na primeira gravação.

Perde a fabricante, que deixa de ter o aparelho preso ao servidor dela. A Alexa some do Echo, o Logi POP passa a responder sem a nuvem da Logitech e o medidor da OneMeter dispensa o servidor da empresa falida.

Fonte: <https://www.home-assistant.io>

## O que você pode fazer

1. Reúna os aparelhos abandonados da casa e escreva, para cada um, a função que ainda faria diferença na rotina. Resultado esperado: uma lista curta de candidatos, com aparelho e função, em vez de uma caixa de sucata.
2. Comece pelo projeto que usa o que você já tem, como o Echo Dot de segunda geração, que precisou de um cabo USB. Resultado esperado: um resgate concluído sem comprar peça, que ensina o fluxo antes do risco maior.
3. Leia a lista de peças do projeto e verifique como se chega até a placa. Resultado esperado: você sabe se o caminho termina em software e cabo ou em desmontagem e troca de módulo.
4. Pergunte o que acontece se o primeiro teste falhar e anote o que você perde com isso. Resultado esperado: um plano que aceita perder o aparelho, ou a decisão consciente de deixar aquele projeto para depois.
5. Se você não sabe por onde conectar o aparelho ao computador, mande as marcações do chip ou uma foto da placa para a IA indicar o caminho. Resultado esperado: a lista de peças de interface, como breakout board e adaptador USB-UART, escrita antes de qualquer compra.
6. Compare a revisão da placa do seu aparelho com a placa descrita no projeto e confira o pacote de firmware antes de gravar. Resultado esperado: a incompatibilidade descoberta no texto, e não na gravação que inutiliza o aparelho.
7. Siga os passos na ordem, inclusive o bloqueio que impede a fabricante de sobrescrever o serviço, como se faz no Echo. Resultado esperado: o aparelho continua funcionando no mês seguinte, sem volta ao estado original.
8. Amarre o resultado no Home Assistant e use a função por alguns dias. Resultado esperado: o gadget respondendo na rede local, sem a nuvem original, e a camada de manutenção claramente identificada como sua.

Fonte: <https://www.home-assistant.io>

## O que ainda não se sabe

Documentação não transforma risco em receita. Rodar um processo scriptado num aparelho que já está na sua mesa é uma coisa; abrir equipamento e trocar hardware por dentro é outra, bem mais cara. Antes de qualquer tentativa fundo, o julgamento sobre a sua própria experiência com desmontagem pesa mais do que o entusiasmo do tutorial.

Os casos conhecidos contam o que deu certo. Eles não permitem concluir quanto custa o que deu errado, nem qual aparelho tem resgate possível: o limite de cada projeto é a placa, o firmware disponível e a peça específica que ele exige.

- Revisão de placa decide se o firmware serve: a primeira gravação do Hello Sense travou o aparelho por usar um pacote de firmware de placa revisada, mas ele foi recuperado depois.
- Projeto testado em outra unidade não é garantia na sua. Confira compatibilidade da placa e pacote de software descritos antes de começar.
- A camada de manutenção muda de dono. Instalação, adaptação, integração e atualização passam a ser tarefas suas, e o aparelho precisa de alguém que as faça depois do resgate.
- Peças específicas entram na conta: breakout board e adaptador USB-UART são itens que ligam o aparelho ao computador e não vêm com o gadget.
- O insucesso possível faz parte do orçamento honesto, junto com peças e tempo de investigação, como mostra o teste inicial que inutilizou o Sense.
- Nem todo gadget velho merece resgate. Hardware bom, função que importa e projeto documentado são as condições do filtro; faltando uma, o risco sobe.
- A IA resolve a barreira do software e deixa de pé o acoplamento físico e a escolha do firmware. Planeje o trabalho contando com essa divisão.
- Revisão humana obrigatória em dois momentos: antes de abrir o equipamento e antes de gravar firmware. Nesses dois pontos o erro é caro e nem sempre reversível.

Fonte: <https://www.xda-developers.com/claude-code-brought-back-the-smart-home-gadgets-their-makers-abandoned/>

## Glossário

- Home Assistant: Central de casa inteligente que roda numa máquina sua e controla os aparelhos pela rede local, sem depender do servidor do fabricante.
- Nuvem: Serviço remoto da fabricante que o aparelho consulta para funcionar; quando a empresa desliga, o dispositivo para.
- Engenharia reversa: Descobrir como o aparelho funciona e conversa com o mundo sem o documento do fabricante, para reescrever o que sumiu.
- Protocolo: Conjunto de mensagens combinadas entre aparelho e servidor; é o idioma que o resgate precisa decifrar.
- API: Porta de entrada programável de um serviço de nuvem; entender a API era parte do trabalho de substituição.
- IA agente: Ferramenta de IA que executa etapas de um trabalho, como investigar, escrever e ajustar código, em vez de só responder perguntas.
- Claude Code: IA agente da Anthropic usada nesses projetos, que escreveu boa parte do código do resgate do Echo.
- ESPHome: Framework que faz um dispositivo de rede local aparecer no Home Assistant como aparelho da casa.
- Hassmic: programa pequeno que entra no Echo Dot no lugar da Alexa; a central o vê como dispositivo ESPHome.
- Daemon: Programa que roda em segundo plano, sem janela, esperando requisição; o hassmic é um daemon.
- ESP32-S3: Microcontrolador que substituiu o módulo de Wi-Fi do Rowenta e assumiu a conexão do aparelho.
- Módulo de Wi-Fi: Plaquinha responsável por falar com a rede sem fio; no Rowenta ela foi arrancada do equipamento.
- BLE: Bluetooth de baixa energia, usado pelo medidor da OneMeter.
- Breakout board: Placa de adaptação que dá acesso aos contatos de uma placa menor; o Sense precisou de uma.
- Adaptador USB-UART: Peça que liga a porta serial do aparelho ao computador, permitindo conversa e gravação.
- Firmware: Software que mora dentro do aparelho; gravar o firmware errado pode inutilizá-lo.
- Flash ou gravação: Escrever um software novo na memória do aparelho; é o momento em que o erro de compatibilidade aparece.
- TWRP: Ambiente de recuperação gravado primeiro no Echo Dot, que aceita a instalação de outro sistema.
- Fire OS: Sistema que entrou no Echo Dot no lugar do software original da Amazon.
- Satélite de voz: Aparelho que capta o comando e reproduz a resposta enquanto a central processa; o Echo recuperado faz esse papel.

## Para onde ir depois

- Monte ou revise a sua central hoje na documentação do Home Assistant em https://www.home-assistant.io, e confira o que a plataforma já aceita antes de escolher o aparelho.
- Estude como um dispositivo de rede local aparece na central em https://esphome.io, o framework usado pelo satélite de voz do Echo Dot.
- Conheça a ferramenta de agente usada nesses resgates em https://www.anthropic.com, endereço do Claude Code.
- Pratique o filtro em um aparelho real: liste as peças que o projeto exige, descreva como se chega até a placa e decida entre script pronto e obra de hardware.
- Reserve um bloco de tempo para a manutenção que você vai herdar, porque atualização da central faz parte do custo do resgate.
- Guarde o caminho mais simples como próximo experimento: um Echo Dot de segunda geração e um cabo USB.

Fonte: <https://www.home-assistant.io>

## Além do vídeo

- A tradição da comunidade de desbloquear e fazer jailbreak em aparelhos para remover a posse corporativa, que é a raiz desses resgates.
- A sugestão de que fabricantes de casa inteligente incluíssem suporte nativo ao Home Assistant desde o projeto do aparelho, para não gastar com hospedagem na nuvem.
- A outra rota técnica citada nos casos, de gravar um sistema operacional novo só para manter o aparelho vivo, sem integrá-lo a uma central.
- Que o dono do Hello Sense também usa IA agente para criar ferramentas novas do zero, e não apenas para recuperar hardware abandonado.
- A condição que tornou o Echo Dot viável como primeiro projeto de comunidade: o hardware já estava em casa, e só faltava o cabo.
- O resultado ambiental do resgate, de tirar o aparelho do caminho do lixo eletrônico.
- A fila de aparelhos que ainda aguardam tentativa, entre eles um anel de atividade, citada como próximos alvos de recuperação.
