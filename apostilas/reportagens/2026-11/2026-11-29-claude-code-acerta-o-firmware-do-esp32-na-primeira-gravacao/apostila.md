# Claude Code acerta o firmware do ESP32 na primeira gravação

_2026-11-29 · reportagem_

Este texto explica um teste em que o mesmo pedido de firmware para ESP32 foi entregue a três agentes de código: Claude Code, OpenAI Codex e Google Antigravity. Você vai entender o que o firmware precisava fazer, o que cada agente entregou e por que a compilação sem erro não garante que a placa funcione. A explicação mostra como o painel web, o servidor da placa e a fita de LEDs se conectam, o que causou cada falha e como identificar o mesmo tipo de problema no seu projeto. Ao final, você saberá montar um teste simples para conferir qualquer firmware gerado por agente antes de confiar nele.

## O contexto

Agentes de código são programas de IA que escrevem, alteram e executam código a partir de um pedido em linguagem natural. Claude Code, OpenAI Codex e Google Antigravity são três deles, e os três foram testados com a mesma tarefa. O teste foi feito por um autor que usa placas ESP32 em uma configuração de Home Assistant, a plataforma de automação residencial. O relato foi publicado em 27 de novembro de 2026 no XDA Developers.

Antes desse teste, o autor já tinha usado o Claude Code para escrever configurações do ESPHome, inclusive para um sensor sem suporte oficial. Isso deu a ele a pergunta que motivou o experimento: outros agentes conseguiriam fazer um trabalho parecido em um projeto de firmware?

Firmware é o programa gravado dentro de um microcontrolador, como o ESP32. Ele roda direto no chip, com memória limitada e controle sobre pinos, redes e periféricos. Por isso, um código que parece correto na tela pode se comportar de outro jeito quando a placa executa. A única forma segura de saber se o firmware funciona é gravá-lo na placa e observar o resultado.

Fonte: <https://www.xda-developers.com/claude-code-codex-google-antigravity-write-same-esp32-firmware-only-one-worked-first-flash/>

## O pedido: o que o firmware precisava fazer

Os três agentes receberam as mesmas instruções. A tarefa era escrever o firmware de um ESP32 para controlar uma fita de LEDs RGB WS2812B pela rede Wi-Fi. A fita é formada por LEDs endereçáveis: cada um pode receber uma cor própria por uma única linha de dados ligada ao microcontrolador. Esse tipo de fita é comum em projetos de iluminação caseira, porque cor e efeitos são definidos por programa. A mesma placa foi usada nos três testes, para que a comparação fosse justa.

A lista de exigências ia além de fazer a fita acender. O ESP32 deveria se conectar à rede Wi-Fi de casa e hospedar um painel web, uma página acessível pelo celular ou pelo computador. O painel precisava controlar cor e brilho e disparar efeitos como arco-íris, respiração e fade, que é a transição gradual entre duas cores. As configurações escolhidas tinham de sobreviver a um reinício, e a conexão precisava voltar sozinha caso o Wi-Fi caísse.

Fonte: <https://www.xda-developers.com/claude-code-codex-google-antigravity-write-same-esp32-firmware-only-one-worked-first-flash/>

## Claude Code: funcionou na primeira gravação

O Claude Code entregou um firmware que compilou sem nenhuma mudança no código. Depois da gravação, a placa se conectou à rede Wi-Fi e passou a hospedar o painel, que o autor abriu no navegador. Ao trocar as cores, a fita respondeu de imediato.

O ponto mais exigente foram as animações. Um efeito em loop mantém a placa ocupada, e o servidor web precisa de tempo livre para atender os pedidos do navegador. Com um efeito rodando, o painel continuou respondendo aos comandos de cor, sem nenhum ajuste.

Esse foi o único dos três firmwares que funcionou na primeira gravação. O autor relatou que não esperava isso, porque compilar nem sempre significa que o código vai funcionar quando há hardware envolvido.

Fonte: <https://www.xda-developers.com/claude-code-codex-google-antigravity-write-same-esp32-firmware-only-one-worked-first-flash/>

## Codex: quase certo, com a rota errada

O OpenAI Codex compilou sem problemas, e a placa se conectou ao Wi-Fi depois da gravação. O painel abriu no navegador, e a fita chegou a ligar como esperado. Já a troca de cor falhou: o painel respondia aos cliques, mas os LEDs não mudavam.

A causa estava em um desencontro de endereços. O painel enviava os comandos para um endpoint, que é o endereço específico em que o servidor da placa recebe um tipo de pedido, e esse endereço era diferente do configurado no firmware. Para o navegador, o pedido foi enviado sem erro. Para a placa, o pedido chegava a um caminho que não o tratava como comando de cor. Foi preciso voltar ao Codex e pedir a correção, o que gerou uma rodada extra de depuração.

Fonte: <https://www.xda-developers.com/claude-code-codex-google-antigravity-write-same-esp32-firmware-only-one-worked-first-flash/>

## Antigravity: a animação travou o painel

O Google Antigravity acertou as cores estáticas. Quando o autor trocou para um efeito animado, a fita continuou animando, mas o painel parou de responder e só voltou a funcionar quando a animação terminou.

O problema estava no código do próprio efeito, que mantinha o ESP32 ocupado por tempo demais e deixava pouco espaço para o servidor web atender o navegador. Para resolver, foi preciso pedir ao Antigravity correções no loop da animação, além das alterações que o firmware já exigia.

Fonte: <https://www.xda-developers.com/claude-code-codex-google-antigravity-write-same-esp32-firmware-only-one-worked-first-flash/>

## Como funciona na prática

![O clique no painel chega à placa pelo endereço combinado, que aciona os LEDs.](figuras/06-como-funciona-na-pratica.png)

_O clique no painel chega à placa pelo endereço combinado, que aciona os LEDs._

Imagine que o painel tem um botão de cor vermelha. Ao clicar, o navegador envia um pedido a um endereço da placa. Para a fita mudar, o servidor da placa precisa estar escutando exatamente esse endereço e acionar os LEDs com a nova cor. O painel e o firmware são duas partes separadas, e a ligação entre elas é o endereço combinado.

Agora troque o endereço de um dos lados. O navegador continua enviando pedidos, e o botão continua respondendo, mas a placa não recebe o comando no caminho esperado. É exatamente o caso do Codex: a interface funciona, a fita não muda, e o problema está no encaixe entre as duas partes. Ao testar, confira se o painel e o firmware usam o mesmo endereço.

O mesmo raciocínio vale para o efeito animado. Se o código do efeito não devolve a vez ao servidor, o navegador continua pedindo e recebendo silêncio até a animação acabar. É o caso do Antigravity.

## Por que compilar não basta

Compilar confirma que o código é válido para o compilador: a sintaxe está correta, as bibliotecas existem e o programa cabe na memória da placa. Ele não confirma que os LEDs estão ligados ao pino certo, que a rede responde, nem que a placa atende o navegador enquanto um efeito roda. Esses comportamentos só aparecem com o hardware real.

Os dois casos que falharam mostram isso. Em ambos, o código compilou e a placa chegou a funcionar em parte. A falha só apareceu quando o painel foi usado de verdade, com a troca de cor no Codex e com o efeito animado no Antigravity. Em projetos com hardware, a validação precisa acontecer na placa, com a fita ligada e o painel aberto.

Fonte: <https://www.xda-developers.com/claude-code-codex-google-antigravity-write-same-esp32-firmware-only-one-worked-first-flash/>

## Quem ganha e quem perde

Ganha quem precisa de firmware que vai do computador direto para a placa. No teste, o Claude Code foi o agente que entregou um código pronto para compilar, gravar e usar, sem rodadas de correção. Quem testa com um agente e a mesma placa também ganha um parâmetro claro: a checagem na placa separa rapidamente o código que roda do que só compila.

Perde quem confia só na compilação. Um projeto aceito sem gravar a placa pode esconder falhas de endereço, de rede e de tempo de resposta, que só aparecem no uso. Codex e Antigravity também precisaram de correções depois da primeira gravação, o que consumiu tempo de quem estava testando.

Fonte: <https://www.xda-developers.com/claude-code-codex-google-antigravity-write-same-esp32-firmware-only-one-worked-first-flash/>

## O que ainda não se sabe

- O resultado vale como sinal, não como ranking definitivo, porque veio de uma única placa e de um único pedido.
- Não é possível saber, a partir desse teste, se outro modelo de ESP32, outra fita ou outro pedido levaria ao mesmo resultado.
- Compilar sem erro não prova que o firmware funciona. A checagem na placa continua necessária, mesmo com código que parece correto.
- O repositório esp32-claude-workbench, de terceiros, descreve erros típicos de firmware gerado por agentes: um pino de flash usado como chip select, a leitura do ADC2 com o Wi-Fi ligado e uma pilha de 2 KB para uma tarefa TLS. São exemplos do que conferir no seu código, não um diagnóstico do teste.
- Antes de usar qualquer código gerado, confira a licença e a origem dele, e revise pinos, memória e endereços para a sua placa.

Fonte: <https://github.com/agodianel/esp32-claude-workbench>

## O que você pode fazer

![Os primeiros passos para testar um projeto simples de ESP32 com um agente de código.](figuras/10-o-que-voce-pode-fazer.png)

_Os primeiros passos para testar um projeto simples de ESP32 com um agente de código._

1. Escolha um projeto simples de ESP32 que você vá de fato usar. Resultado esperado: um objetivo pequeno e claro, que permita testar do início ao fim.
2. Peça ao agente o firmware com os requisitos por escrito: conexão à rede Wi-Fi, painel web, cor, brilho, efeitos e manutenção das configurações após reinício. Resultado esperado: cada requisito aparece no código, e você consegue marcá-lo um a um.
3. Compile o projeto sem alterar o código. Resultado esperado: a compilação termina sem erros. Se aparecer erro, peça a correção ao agente com a mensagem completa.
4. Grave o firmware na placa e aguarde a conexão com a rede Wi-Fi. Resultado esperado: o painel abre no navegador do computador ou do celular, na mesma rede.
5. Troque a cor pelo painel e observe a fita. Resultado esperado: a fita muda de cor logo após o clique. Se o painel responde e a fita não muda, verifique se o painel e o firmware usam o mesmo endereço, como aconteceu no teste com o Codex.
6. Ative um efeito animado e continue usando o painel enquanto ele roda. Resultado esperado: os controles de cor continuam respondendo. Se a interface só volta depois que a animação termina, o código do efeito está mantendo a placa ocupada, como aconteceu no teste com o Antigravity.
7. Desligue o Wi-Fi do roteador por um momento e ligue de novo. Resultado esperado: a placa se reconecta sozinha e o painel volta a responder.
8. Reinicie a placa e confira se a última cor e o último efeito foram mantidos. Resultado esperado: as configurações escolhidas continuam ativas depois do reinício.

## Glossário

- ESP32: microcontrolador com Wi-Fi, usado em projetos de eletrônica e automação caseira.
- Firmware: programa gravado no microcontrolador que controla o hardware.
- Agente de código: programa de IA que escreve, altera e testa código a partir de um pedido em linguagem natural.
- Compilar: transformar o código escrito em um programa que a placa consegue executar. Uma compilação sem erro não garante que o programa funcione na prática.
- Gravar: enviar o programa compilado para a memória da placa.
- LED endereçável: LED que pode ser controlado individualmente por um microcontrolador.
- WS2812B: modelo de LED endereçável em que cada LED recebe sua cor por uma única linha de dados.
- Painel web (dashboard): página hospedada pela própria placa que permite controlar a fita pelo navegador.
- Servidor web: parte do firmware que atende os pedidos enviados pelo navegador.
- Endpoint: endereço de uma rota no servidor que recebe um tipo específico de pedido.
- Efeito animado: sequência de cores que muda sozinha ao longo do tempo, como arco-íris, respiração ou fade.
- Fade: transição gradual de uma cor para outra.
- Reconexão automática: tentativa de a placa voltar a se conectar ao Wi-Fi sem intervenção quando a conexão cai.

## Para onde ir depois

- Documentação oficial do Claude Code: https://code.claude.com/docs/en/overview
- Repositório oficial do OpenAI Codex: https://github.com/openai/codex
- Download oficial do Google Antigravity: https://antigravity.google/download
- Repositório esp32-claude-workbench, de terceiros, com ferramentas e skills para firmware de ESP32 usado com agentes: https://github.com/agodianel/esp32-claude-workbench
- Próximo passo: monte o seu próprio teste com um projeto simples, usando a lista de requisitos e os passos desta seção, e anote o resultado de cada etapa.

## Além do vídeo

- Outro artigo relacionado do mesmo site relata um teste em que o Claude Code e o Google Antigravity criaram e redesenharam um site, sem ligação com o firmware.
