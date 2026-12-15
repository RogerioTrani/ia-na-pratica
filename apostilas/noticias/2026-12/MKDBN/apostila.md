# De 11 para 2 minutos por tarefa de tela

_2026-12-15 · noticia_

Este material explica o Skydive, a nova interface do ChatGPT para macOS que controla o computador por voz ou texto, lançada em 14 de dezembro de 2026. Você vai entender o que muda na forma como a IA enxerga a tela, o que significam os números de velocidade e de tempo por tarefa e por que eles valem só para o recorte que a OpenAI testou. Também vai ver quem pode usar, quanto tempo de uso cada plano comporta, quais ações pedem a sua revisão e o que a OpenAI pode reter. Ao final, você sabe fazer o primeiro acesso e medir se a sua própria tarefa ganha tempo com a ferramenta.

## O fato

A OpenAI lançou o Skydive em 14 de dezembro de 2026. Ele é uma interface nova do ChatGPT que opera o computador do usuário: você diz ou escreve o que quer, e ele clica, digita e navega pelos aplicativos da máquina enquanto você acompanha a execução.

A ferramenta chega ao aplicativo de desktop do ChatGPT para macOS. Segundo a OpenAI, o lançamento vale para todos os usuários Pro fora do Espaço Econômico Europeu, Reino Unido e Suíça, e para todos os usuários Business Premium no mundo todo. Os dados de velocidade e de tempo por tarefa vêm de testes feitos pela própria empresa.

Fonte: <https://openai.com/index/meet-skydive/>

## Por que isso importa

Agentes que operam a tela enfrentam um problema de espera. Cada ação precisa de uma nova leitura do que apareceu na tela, e a IA só age de novo depois de ver o resultado. Quanto mais tempo passa entre a informação surgir e o clique, mais a tarefa demora, mesmo quando o modelo acerta.

Por isso a OpenAI mede duas coisas separadas: a rapidez de reação e o tempo para concluir uma tarefa inteira. A primeira mostra quanto o sistema perde a cada passo. A segunda mostra se esse ganho aparece no trabalho real. Os dois números não são a mesma coisa, e confundi-los leva a conclusões erradas.

Fonte: <https://openai.com/index/meet-skydive/>

## O que é o Skydive

O Skydive transforma palavras em ações no computador. Você pode falar ou digitar, e ele vê o que está na tela, clica, digita e navega entre os aplicativos. Ele também pode sobrepor textos, desenhos e indicações gráficas à tela para mostrar o que está fazendo ou para ensinar um procedimento.

Um exemplo prático é aprender um programa de edição de imagens. Você pede para o Skydive explicar como usar máscaras de camada, e ele pode marcar na tela onde você deve clicar. Você segue a indicação enquanto o sistema explica, sem precisar parar para procurar tutoriais.

Fonte: <https://openai.com/index/meet-skydive/>

## Como funciona na prática

Para começar, basta pedir o que quer. O Skydive costuma iniciar a primeira etapa enquanto você ainda descreve a tarefa completa. Você pode alternar entre voz e texto na mesma sessão, sem precisar escolher um modo no início.

Durante a execução, você pode mudar a instrução no meio do caminho. Para parar, use o botão de parar na tela, aperte a tecla esc duas vezes ou use o mesmo atalho de teclado que inicia a sessão. Você também pode ajustar a velocidade do cursor: mais lenta, para acompanhar os cliques, ou mais rápida, para o Skydive mover o mouse o mais depressa possível. Se você mexer no mouse, os seus comandos têm prioridade sobre os da IA.

- Iniciar: peça a tarefa por voz ou texto. O resultado esperado é o Skydive começar a agir na tela.
- Acompanhar: observe os cliques e a digitação. O resultado esperado é entender o que está sendo feito.
- Corrigir: mude a instrução no meio da tarefa. O resultado esperado é o Skydive seguir a nova direção.
- Parar: use o botão de parar, a tecla esc duas vezes ou o atalho de início. O resultado esperado é a sessão encerrar na hora.

Fonte: <https://openai.com/index/meet-skydive/>

## O que muda por dentro: de capturas para vídeo contínuo

![Antes, o agente pedia capturas em ciclo; depois, o modelo recebe vídeo contínuo e voz dire](figuras/05-o-que-muda-por-dentro-de-capturas-para-v.png)

_Antes, o agente pedia capturas em ciclo; depois, o modelo recebe vídeo contínuo e voz dire_

Antes, o agente trabalhava em um ciclo: pedia uma captura de tela, enviava a imagem ao modelo, esperava a resposta e pedia uma nova captura para ver o efeito da ação. Cada volta desse ciclo cobrava tempo, e o modelo ficava sem enxergar o que acontecia entre uma captura e outra.

No Skydive, a OpenAI envia um fluxo contínuo de vídeo do desktop, para que o modelo veja a tela sem parar, inclusive enquanto as ações estão sendo executadas. A voz também vai direto ao modelo como um fluxo de tokens de áudio. A empresa diz que essa mudança melhora a velocidade, dá ao modelo a noção da passagem do tempo e abre espaço para colaboração em áudio e vídeo em tempo real.

Fonte: <https://openai.com/index/meet-skydive/>

## Os números

![Reação do sistema, em vezes mais rápido que o GPT-6.1 Terra: Default 17, Fastest 26.](figuras/06-os-numeros.png)

_Reação do sistema, em vezes mais rápido que o GPT-6.1 Terra: Default 17, Fastest 26._

Os números abaixo medem coisas diferentes. Leia cada um com a unidade e a comparação que o acompanha.

- 17 vezes mais rápido no modo Default: tempo de reação do sistema, medido como o intervalo entre a nova informação aparecer na tela e o clique. A comparação é com o mesmo modelo, o GPT-6.1 Terra, no uso de computador atual do ChatGPT (tier Fast). Não diz nada sobre o tempo de uma tarefa completa.
- 26 vezes mais rápido no modo Fastest: mesma medida e mesma comparação. Esse modo é exclusivo do Pro 500 e tem custo maior.
- Mais de 10 vezes mais rápido: a OpenAI diz, na introdução, que a interface funciona com velocidades acima de 10 vezes superiores aos recursos atuais de uso de computador do ChatGPT. É uma afirmação geral, sem tarefa específica.
- 11 minutos para cerca de 2 minutos: tempo médio por tarefa no OSWorld 2.1. A OpenAI descreve a diferença como mais de 5 vezes mais rápido.
- Precisão semelhante: no mesmo teste, o acerto ficou parecido com o do GPT-6.1 Terra no recurso atual. A fonte não reporta ganho de precisão, então o ganho é de tempo, não de acerto.
- 1,6 hora: tempo mediano humano por tarefa que a OpenAI cita como referência no mesmo OSWorld 2.1.

Fonte: <https://openai.com/index/meet-skydive/>

## O que é o OSWorld 2.1

O OSWorld 2.1 é um benchmark, isto é, um conjunto padronizado de tarefas que pede a sistemas de IA que concluam atividades em programas de computador. Ele serve para comparar sistemas no mesmo trabalho. A OpenAI mediu, no teste, quanto tempo cada tarefa levou e se foi concluída com sucesso.

O ponto central é que o teste mede tarefas concluídas, e não só a reação a um clique. Por isso o resultado de 11 minutos para cerca de 2 minutos é mais útil para estimar tempo de trabalho do que os 17 e 26 vezes. Mesmo assim, ele vale para as tarefas e os programas que o benchmark usa, e não para qualquer uso.

Fonte: <https://openai.com/index/meet-skydive/>

## A referência humana: 1,6 hora por tarefa

A OpenAI cita que o tempo mediano humano relatado no mesmo teste é de 1,6 hora por tarefa. Com essa referência, o agente aparece bem à frente de uma pessoa no recorte do OSWorld 2.1. Esse é o número mais forte do lançamento.

Ele também pede cuidado. A medição é da própria OpenAI, que avaliou o sistema e fez a comparação. Além disso, a referência humana é uma mediana de um teste, e não representa o seu tempo nem o de qualquer equipe. Use o número como sinal de potencial, não como promessa para o seu trabalho.

Fonte: <https://openai.com/index/meet-skydive/>

## Limites: a lentidão pode estar no app

O Skydive precisa esperar que apps e sites respondam, da mesma forma que uma pessoa esperaria. Se a página é lenta ou a prévia de um app demora para aparecer, a velocidade cai. Isso significa que o ganho de tempo depende também do programa que você usa, não só do modelo.

Alguns apps podem limitar a rapidez com que qualquer usuário consegue operá-los. Nesse caso, o Skydive não consegue ir mais depressa do que o próprio programa permite. A OpenAI diz que pretende continuar refinando o produto ao longo do tempo.

Fonte: <https://openai.com/index/meet-skydive/>

## Segurança e revisão humana

A OpenAI diz que suas salvaguardas verificam em tempo real o que o Skydive vai dizer ou fazer. Se algo parecer inseguro, a salvaguarda pode bloquear a resposta ou parar a ação antes que ela aconteça. Essa checagem foi redesenhada para acompanhar a velocidade do sistema.

Algumas ações exigem a sua confirmação. Antes de enviar uma mensagem ou excluir arquivos permanentemente, o Skydive pausa por alguns segundos e pede a sua revisão. Esse é o ponto em que você deve olhar com atenção, porque um envio ou uma exclusão definitiva não se desfazem com facilidade.

Fonte: <https://openai.com/index/meet-skydive/>

## Privacidade: o que fica armazenado

Segundo a OpenAI, as imagens e os vídeos da tela e os áudios do microfone não são armazenados durante o uso do Skydive, por nenhum motivo. Isso vale para a sessão em si.

Há uma exceção. Se os mecanismos de segurança identificarem um sinal que exige análise, a empresa pode reter a transcrição do que foi pedido ou dito ao Skydive, um resumo em texto do que estava na tela e o registro das ações executadas. Se o seu trabalho envolve dados sensíveis, esse ponto pesa antes de usar a ferramenta. A OpenAI também detalha a parte de segurança no apêndice do Skydive no system card do GPT-6.1 Terra.

Fonte: <https://openai.com/index/meet-skydive/>

## Disponibilidade e planos

O Skydive está disponível no aplicativo de desktop do ChatGPT para macOS. Assinantes Pro fora do Espaço Econômico Europeu, Reino Unido e Suíça têm acesso, assim como todos os usuários Business Premium no mundo todo. O Brasil está entre os mercados da primeira etapa de lançamento.

A versão para Windows e o acesso dos usuários Pro no Espaço Econômico Europeu, Reino Unido e Suíça são anunciados como próximos passos, sem data. A velocidade Default está disponível a todos com acesso ao Skydive. A velocidade Fastest é só para o ChatGPT Pro 500 e tem custo maior.

Fonte: <https://openai.com/index/meet-skydive/>

## Limite semanal por plano

![Horas por semana de Skydive em cada plano, se toda a franquia for dedicada a ele.](figuras/13-limite-semanal-por-plano.png)

_Horas por semana de Skydive em cada plano, se toda a franquia for dedicada a ele._

O Skydive usa a mesma franquia do ChatGPT e do Codex, descontada ao executar ações e enquanto escuta. Os valores abaixo são o total de horas por semana se você gastar toda a sua franquia com o Skydive. Na prática, você divide esse limite com o restante do seu uso.

- Pro 100: 5 horas por semana.
- Pro 200: 10 horas por semana.
- Pro 500 (Default): 25 horas por semana.
- Pro 500 (Fastest): 2,7 horas por semana.
- Business Premium: 5 horas por semana.

Fonte: <https://openai.com/index/meet-skydive/>

## Exemplo: o que muda para você

Imagine que você passa algumas horas por semana preenchendo planilhas e formulários em um programa de escritório. Se o trabalho for uma sequência de cliques e digitação em um app rápido, o Skydive pode encurtar as etapas. Mas se cada página do sistema demora para responder, a espera vai ao seu tempo e a velocidade cai.

Agora veja o cálculo. Se você tem um Pro 100, o limite semanal equivale a 5 horas de Skydive, se toda a franquia for dedicada a ele. Antes de contar com ganho de tempo, meça quanto da sua tarefa é ação na tela e quanto é espera do próprio sistema. Só a primeira parte pode ser encurtada pela ferramenta.

Fonte: <https://openai.com/index/meet-skydive/>

## O que fazer hoje

Siga estes passos para usar o Skydive pela primeira vez.

1. Atualize o aplicativo do ChatGPT no Mac para a versão mais recente. O resultado esperado é o app mostrar o Skydive disponível no seu plano.
2. Localize o novo ícone no canto inferior esquerdo do aplicativo, à direita do perfil. O resultado esperado é ver o ícone do Skydive nessa posição.
3. Clique no ícone para iniciar uma sessão. O resultado esperado é a interface do Skydive aparecer pronta para receber a sua tarefa.
4. Peça uma tarefa simples por voz ou texto, por exemplo, abrir um programa e fazer uma ação. O resultado esperado é o Skydive executar a ação na tela enquanto você acompanha.
5. Teste a parada: use o botão de parar, a tecla esc duas vezes ou o atalho de início. O resultado esperado é a sessão encerrar na hora.

Fonte: <https://openai.com/index/meet-skydive/>

## O que conferir antes de confiar

Os números de velocidade vêm dos testes da própria OpenAI. O recorte é específico: o mesmo modelo, o GPT-6.1 Terra, no uso de computador atual do ChatGPT, e o OSWorld 2.1. Não transfira esses números para outro modelo, outro plano ou outra tarefa sem medir.

Os 17 e os 26 vezes medem reação, não conclusão de tarefa. Os 11 minutos para cerca de 2 minutos medem tarefas completas no benchmark. Não houve ganho de precisão: o acerto ficou semelhante.

Antes de delegar uma tarefa de tela, meça a sua tarefa e a sua página lenta. Se o app é lento para responder, o ganho diminui. Se a tarefa envia mensagens ou exclui arquivos, mantenha a revisão humana, porque o Skydive pede a sua confirmação nesses casos e a decisão final é sua.

Em dados sensíveis, confira a política de retenção antes de usar: transcrições, resumos da tela e registros de ações podem ficar guardados quando há alerta de segurança.

Fonte: <https://openai.com/index/meet-skydive/>

## Glossário

- Skydive: interface do ChatGPT para macOS que opera o computador do usuário por voz ou texto.
- Benchmark: teste padronizado que compara sistemas de IA na mesma tarefa.
- OSWorld 2.1: benchmark de tarefas em programas de computador, usado nas medições da OpenAI.
- Tier: nível de velocidade ou de modelo em que uma funcionalidade roda. Aqui, Default e Fastest.
- Captura de tela: imagem de um momento da tela, enviada ao modelo para que ele veja o estado atual.
- Fluxo de vídeo contínuo: transmissão ininterrupta da tela ao modelo, em vez de imagens pontuais.
- Tokens de áudio: pedaços do som da voz que o modelo processa diretamente.
- Salvaguarda: mecanismo de segurança que verifica uma ação antes de ela acontecer.
- Franquia: limite de uso semanal compartilhado entre o ChatGPT e o Codex.
- Mediana: valor do meio de um conjunto; metade das medições fica acima e metade abaixo.

## Para onde ir depois

- Leia a página oficial do Skydive na OpenAI para conferir o recorte de cada número.
- Atualize o aplicativo do ChatGPT para macOS e faça a primeira sessão com uma tarefa simples.
- Meça o tempo de uma tarefa real sua antes e depois, para comparar com os números da OpenAI.
- Acompanhe os próximos passos anunciados, como a versão para Windows e a chegada aos usuários Pro no Espaço Econômico Europeu, Reino Unido e Suíça.

Fonte: <https://openai.com/index/meet-skydive/>

## Além do vídeo

- Ajuste da velocidade do cursor, para acompanhar os cliques com mais calma ou deixar o mouse mais rápido.
- Possibilidade de personalizar as cores do texto e do fundo das indicações na tela.
- Central de Ajuda da OpenAI, citada como fonte de mais detalhes sobre o uso do Skydive.
- Apêndice do Skydive no system card do GPT-6.1 Terra, com mais detalhes de segurança.
