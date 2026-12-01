# Estádio do LA Galaxy testa robôs com 5G e IA na borda

_2026-12-01 · noticia_

Esta apostila explica o que a NVIDIA anunciou sobre redes sem fio que também sentem o ambiente, e por que isso depende de processar a IA perto do usuário. Você vai entender o Aerial Sense, o piloto no estádio do LA Galaxy em que robôs da Serve Robotics respondem quase 2x mais rápido na borda do que na nuvem, e o que os demais pilotos mostram. Também vai saber ler os números com cuidado, ver os limites de cada resultado e começar a trabalhar com o portfólio para desenvolvedores.

## O fato

A NVIDIA anunciou o Aerial Sense, um portfólio open source que extrai informações dos sinais de 5G e, no futuro, de 6G para detectar, rastrear e localizar objetos. Segundo a empresa, isso funciona sem hardware de radar dedicado. O anúncio faz parte do GTC Washington, D.C., e reúne também pilotos de parceiros que usam redes sem fio com IA.

Um dos pilotos envolve o AEG Dignity Health Sports Park, casa do LA Galaxy, da Major League Soccer. Lá, a Serve Robotics implantou robôs conectados para experiências interativas com torcedores. Segundo a NVIDIA, os modelos Cosmos e Nemotron rodando na Aerial RAN Computer, na borda da rede, permitem que os robôs conversem com torcedores quase 2x mais rápido do que executando os mesmos modelos na nuvem.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Por que isso importa

Uma rede sem fio existe para transportar dados entre aparelhos e a infraestrutura. O que a NVIDIA propõe é tratar o próprio sinal de rádio como uma fonte de informação sobre o mundo físico. Se o sinal que já circula para conectar um celular ou um robô também indica onde há objetos e como eles se movem, a mesma infraestrutura pode servir para conectar e para perceber.

Esse conceito tem nome: IA física. São sistemas de IA que agem ou observam coisas no mundo real, como robôs, câmeras e veículos. Para eles funcionarem bem, a resposta precisa chegar rápido e a conexão precisa ser estável. Por isso a pergunta central do anúncio é se a rede consegue fazer o sensoriamento e continuar carregando o tráfego de comunicação ao mesmo tempo.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Aerial Sense: sentir o ambiente com o sinal da rede

![O Aerial Sense reúne software, ferramentas, datasets e aplicações de exemplo.](figuras/03-aerial-sense-sentir-o-ambiente-com-o-sin.png)

_O Aerial Sense reúne software, ferramentas, datasets e aplicações de exemplo._

O Aerial Sense é o núcleo do anúncio. Ele reúne software, ferramentas para desenvolvedores, datasets e aplicações de exemplo. A proposta é ajudar quem desenvolve a criar e avaliar serviços de sensoriamento que usam a própria rede 5G, e, no futuro, 6G, como fonte de dados sobre objetos.

Um dos componentes citados é o Neural MTI, que ajuda a detectar e rastrear alvos em movimento. Segundo a NVIDIA, ele chega a 1,4x de precisão de detecção a mais do que métodos não acelerados que combinam sensoriamento e comunicação. Essa comparação é o ponto de partida para entender o ganho, e ela tem um recorte, explicado na seção de números.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## O estádio: câmeras, robôs e vagas no mesmo local

No AEG Dignity Health Sports Park, a IA física já ajuda a administrar o estacionamento em um piloto. A T-Mobile fornece o serviço e a Nokia integra o 5G, com o software anyRAN. O estádio já tinha câmeras conectadas no mesmo local, e isso permite usar a mesma infraestrutura para outras tarefas.

Com contagem de veículos, informações de ocupação e mapas de calor, as equipes conseguem direcionar os torcedores para vagas livres. As mesmas informações ajudam a identificar faixas de emergência bloqueadas e veículos na contramão. Tudo isso roda na borda, no próprio estádio.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Serve Robotics: resposta rápida na conversa com o torcedor

![A pergunta do torcedor é processada perto do robô, na borda da rede, e volta como resposta](figuras/05-serve-robotics-resposta-rapida-na-conver.png)

_A pergunta do torcedor é processada perto do robô, na borda da rede, e volta como resposta_

A Serve Robotics usa a mesma plataforma para robôs conectados que conversam com torcedores. Os modelos Cosmos, de mundo aberto, e Nemotron, de fala, rodam na Aerial RAN Computer, na borda da rede, perto de onde o robô está. Segundo a NVIDIA, essa configuração deixa a conversa quase 2x mais rápida do que rodar os mesmos modelos na nuvem.

Para entender por que isso importa, pense no caminho que o dado percorre. Quanto mais longe está o servidor que processa o modelo, mais tempo a pergunta leva para ir e a resposta para voltar. Em uma conversa, esse tempo extra aparece como uma pausa que o torcedor sente. Processar perto do usuário encurta esse caminho.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Highway 9: a mesma ideia em uma fábrica

A Highway 9 Networks, uma empresa de redes sem fio, testa 5G privado e IA de borda em uma das fábricas de automóveis dos Estados Unidos. A fábrica está entre as maiores de automóveis do país. Nesse piloto, os modelos Cosmos rodam ao lado de uma pilha 5G acelerada por CUDA, na Aerial RAN Computer.

O objetivo é que robôs móveis autônomos entendam o que há ao redor e planejem rotas além dos caminhos predefinidos. Segundo a NVIDIA, isso ajuda a manter a bateria por mais tempo e a conectividade confiável durante o deslocamento.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Os outros parceiros do ecossistema

O anúncio cita outros parceiros que trabalham no mesmo caminho, cada um em uma peça diferente. A Booz Allen testa uma infraestrutura compartilhada de AI-RAN em 10 locais de campo governamentais, incluindo três exercícios de segurança, para rodar 5G, sensoriamento e processamento acelerado em uma só plataforma.

A DeepSig desenvolve dApps abertos para a iniciativa OCUDU, que trazem sensoriamento em tempo real para dentro das redes de rádio. A Unikie desenvolve uma aplicação para detectar interferência (jamming) em redes AI-RAN com equipamentos Nokia e NVIDIA. A WNC contribui com hardware de rádio para sensoriamento no nível da antena, permitindo processar amostras brutas de rádio com computação acelerada da NVIDIA. A VIAVI oferece soluções para testar projetos construídos sobre o Aerial Sense, desde o dispositivo até o gêmeo digital.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Do 5G ao 6G: o laboratório da Northeastern

![Validar modelos em redes reais: de meses para horas ou dias.](figuras/08-do-5g-ao-6g-o-laboratorio-da-northeaster.png)

_Validar modelos em redes reais: de meses para horas ou dias._

A Northeastern University e a NVIDIA planejam construir um laboratório de testes de 6G nativo em IA, chamado Colosseum 2.0. A instalação vai combinar o software open source NVIDIA AI Aerial, clusters GB300 NVL72 e sistemas Aerial RAN Computer para treinamento, simulação e emulação de redes sem fio.

A ideia é validar modelos novos em redes reais sem esperar meses. Segundo o anúncio, pesquisadores poderiam simular a rede sem fio de um país em um gêmeo digital em menos de dois minutos, e validar novos modelos em redes ao vivo em horas ou dias. A Northeastern estima que a instalação possa atender até 3.000 pesquisadores nos primeiros três anos.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Os números

Cada número abaixo tem um significado próprio. Leia sempre com a unidade, a comparação e o recorte ao lado.

- 1,4x de precisão de detecção: é o ganho máximo, segundo a NVIDIA, do Neural MTI em relação a métodos não acelerados que combinam sensoriamento e comunicação. O número é um teto (até 1,4x), não uma média garantida.
- Quase 2x na conversa: é a proporção de velocidade entre executar Cosmos e Nemotron na borda e executar os mesmos modelos na nuvem, no caso dos robôs da Serve Robotics no LA Galaxy. Não é um tempo absoluto em segundos, e não vale para outras aplicações.
- 10 locais de campo: é a quantidade de sites governamentais em que a Booz Allen testa a infraestrutura compartilhada de AI-RAN, incluindo três exercícios de segurança.
- Menos de dois minutos: é o tempo estimado para simular a rede sem fio de um país em um gêmeo digital, segundo a apresentação do laboratório da Northeastern.
- Horas ou dias, em vez de meses: é a diferença de prazo, segundo o anúncio, para validar novos modelos em redes ao vivo no laboratório.
- 3.000 pesquisadores: é uma estimativa da Northeastern para os primeiros três anos da instalação, não um número já alcançado.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## O que muda para você

Exemplo: imagine um aplicativo de atendimento que responde por voz dentro de um estádio. Se a resposta depende de um servidor distante, cada fala espera a ida e a volta dos dados. Se o modelo roda na borda, perto da antena, a espera diminui. No caso do LA Galaxy, a NVIDIA relata quase 2x de ganho na conversa dos robôs, e esse é o tipo de decisão que você pode testar no seu próprio serviço.

Para você, a lição é prática: ao desenhar um serviço de IA que precisa responder rápido, veja onde o cálculo acontece. Se o usuário está em um lugar físico específico, como estádio, fábrica ou rua, avalie a borda. Se a aplicação não depende de resposta imediata, a nuvem pode continuar sendo a escolha mais simples.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## O que fazer hoje

1. Leia o post oficial da NVIDIA em blogs.nvidia.com e localize a seção sobre o Aerial Sense. Resultado esperado: você identifica o portfólio como software, ferramentas para desenvolvedores, datasets e aplicações de exemplo.
2. Separe o que é para desenvolvedores: o anúncio diz que você pode começar a construir hoje com o software, as ferramentas, os datasets e as aplicações de exemplo do Aerial Sense. Resultado esperado: você tem uma lista de quatro partes para explorar, uma por vez.
3. Use as aplicações de exemplo como ponto de partida para avaliar um serviço de sensoriamento, que é o objetivo declarado do portfólio. Resultado esperado: você consegue dizer, com suas palavras, o que o serviço detecta, rastreia ou localiza e em que condições.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## O que conferir

- O ganho de 1,4x vale para o Neural MTI comparado a métodos não acelerados que combinam sensoriamento e comunicação. Não o aplique a outros componentes nem a outras redes.
- O quase 2x da Serve Robotics compara a execução na borda com a execução na nuvem dos mesmos modelos, Cosmos e Nemotron, no estádio do LA Galaxy. Não é garantia de desempenho em outro ambiente.
- Os pilotos da Booz Allen, da Highway 9, da Unikie e de outros parceiros são testes e pilotos em andamento. O anúncio não traz resultados de desempenho para eles, então não os trate como comprovados.
- O laboratório da Northeastern ainda é um plano. Os números de tempo e de pesquisadores são estimativas e projeções, não resultados.
- Antes de confiar em uma arquitetura de borda, confira se sua aplicação realmente depende de resposta rápida no local. O ganho aparece onde a latência pesa, como em conversas e decisões em tempo real.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Glossário

- Aerial Sense: portfólio open source da NVIDIA para sensoriamento com sinais de 5G e 6G.
- AI-RAN: rede de acesso de rádio com IA, em que a inteligência artificial roda junto à infraestrutura de rádio.
- Borda (edge): local de processamento perto do usuário ou do equipamento, em vez de um servidor distante.
- Nuvem: servidores remotos, normalmente em grandes data centers, usados para processar dados.
- RAN: a parte da rede que conecta os aparelhos às antenas pelo rádio.
- Sensoriamento sem radar: detectar objetos usando o próprio sinal de comunicação, sem um radar separado.
- Gêmeo digital: cópia virtual de um sistema real, usada para simular e testar.
- GPU: processador muito usado para cálculos de IA em paralelo.
- CUDA: plataforma da NVIDIA para programar GPUs.
- Dataset: conjunto de dados organizado para treinar e testar modelos.
- Modelo de mundo: modelo de IA que representa o ambiente físico e como ele evolui.
- Piloto: teste em ambiente real, em escala limitada, antes de uma adoção mais ampla.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Para onde ir depois

- Releia a seção sobre o Aerial Sense e anote qual parte do portfólio se conecta ao seu trabalho.
- Compare um serviço seu que depende de resposta rápida com a mesma tarefa rodando perto do usuário, e registre o tempo de resposta antes e depois.
- Volte ao post oficial da NVIDIA para acompanhar os detalhes de cada piloto citado.

Fonte: <https://blogs.nvidia.com/blog/wireless-networks-physical-ai/>

## Além do vídeo

- A Vaidio roda seu aplicativo de visão na Aerial RAN Computer e alimenta a contagem de veículos e os mapas de calor do estacionamento.
- O local usa sistemas de computação da Dell e GPUs NVIDIA RTX PRO na sua arquitetura.
- O NVIDIA Metropolis Blueprint para busca e resumo de vídeo também faz parte da arquitetura do estádio.
