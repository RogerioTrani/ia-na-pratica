# Troque o 'já testei' por uma gravação no pull request

_2026-12-29 · noticia_

O Grok Build, ferramenta de agentes de programação da SpaceX, passou a entregar um Mac inteiro na nuvem para cada agente de nuvem, com macOS 26 Tahoe, Xcode e simulador de iPhone já instalados. Depois desta apostila você sabe o que vem dentro dessa máquina, como trocar o sistema do agente de Ubuntu para macOS na janela de agentes e o que dá para registrar no repositório. Você também conhece os limites que pegam quem adota pressa: as 7 dias de vida de cada máquina, a fila de capacidade, as travas de rede e de Git do beta e a lista de recursos que não entra, como Docker. No fim, tem os números do teste independente da Artificial Analysis sobre o Grok Build, com a leitura correta de cada métrica, e o passo a passo para começar num projeto não crítico.

## O fato

O Grok Build, ferramenta de programação com agentes de IA da SpaceX, passou a oferecer Macs virtuais na nuvem para que cada agente construa e teste aplicativos de iPhone sem usar o computador do desenvolvedor. O anúncio saiu em 17 de dezembro de 2026, e a função de macOS está em beta, ou seja, em versão de teste: a documentação avisa que comportamento, preços e limites podem mudar.

Na prática, cada tarefa enviada a um agente de nuvem ganha uma máquina macOS só dela. Dentro dessa máquina, o agente compila o projeto, abre o simulador de iPhone, executa a mudança que você pediu e devolve o trabalho em um pull request acompanhado de capturas de tela e de uma gravação do teste. Quem desenvolve para iOS deixa de precisar de um Mac na mesa para ver o próprio app rodando.

O mesmo anúncio traz uma segunda novidade do outro lado da faixa: os agentes Linux, onde os agentes de código normalmente rodam, passaram a executar emuladores Android completos com aceleração de hardware.

Fonte: <https://x.ai/build>

## Por que isso importa

Um agente de código é um programa que recebe uma tarefa em linguagem natural, lê o repositório, edita arquivos, roda comandos e propõe uma mudança no seu código. Esse tipo de agente nasceu em servidores Linux, porque é lá que a maior parte dos servidores e dos fluxos de integração contínua vive. O botão que escolhe o sistema em que o agente roda vem justamente em Ubuntu, e é esse botão que você troca para macOS.

A troca existe porque há um assunto que o Linux simples não resolve: aplicativo de iPhone não compila num ambiente Linux comum. A cadeia de ferramentas da Apple, o Xcode com o simulador, só existe em macOS. Sem essa cadeia, o agente pode escrever o código corretamente e ainda assim nunca conseguir mostrar que o app abre, o que significa entregar mudança sem nenhuma prova de que funciona na tela.

O segundo ponto é hardware. Um Mac potente é um investimento, e compilações paralelas, várias ao mesmo tempo, exigem várias máquinas. Oferecer a máquina como parte do serviço tira essa dependência da mesa de quem desenvolve: o agente trabalha num Mac da nuvem e você recebe o resultado. É por isso que a oferta interessa a dois perfis distintos, quem faz app de iPhone sem Mac potente e quem precisa de testes paralelos.

Fonte: <https://x.ai/build>

## Uma máquina por agente: macOS 26 Tahoe em chip Apple silicon

Segundo a documentação, cada agente de nuvem recebe uma máquina própria com macOS 26 Tahoe, o nome da versão do sistema da Apple, rodando em chip Apple silicon, o processador que a própria Apple faz para os Macs. O detalhe não é enfeite: Xcode e o simulador de iOS só rodam nesse tipo de ambiente, e é ele que permite compilar um app de iPhone de verdade.

A escolha de uma máquina por tarefa é o que dá ao arranjo o comportamento de um ambiente de trabalho isolado. Imagine que dois agentes estão trabalhando em dois projetos diferentes ao mesmo tempo: se compartilhassem a mesma máquina, um could quebrar a compilação do outro, alterar dependências ou consumir a memória que o outro precisa. Com uma máquina por agente, cada um tem o seu próprio sistema, e o resultado de um teste não contamina o do outro.

Isso também explica por que a configuração pode ser definida por projeto em vez de ser um ajuste pessoal: a máquina é montada a partir de uma definição, e essa definição pode viver no repositório junto com o código.

Fonte: <https://x.ai/build>

## O que vem pronto dentro do Mac

A máquina já chega com o que uma equipe de desenvolvimento teria no escritório. O Xcode, a ferramenta da Apple para construir, testar e publicar apps, vem na versão 27.2 como padrão, e a versão 26.6 também está instalada. Se o projeto exige outra, você fixa a 16.4, a 26.6, a 27.1 ou a 27.2. Fixar a versão é o que garante que todo mundo, e todo agente, compila com o mesmo compilador: sem isso, o clássico "na minha máquina funciona" aparece na nuvem também.

Junto do Xcode, o ambiente traz Homebrew, o gerenciador de pacotes do macOS, além de Node.js, Python, Ruby com CocoaPods, Go, Rust e Java. CocoaPods é um gerenciador de bibliotecas muito usado em projetos iOS em Ruby, e a sua presença indica que projetos que já usam essa dependência funcionam sem preparação manual. O ponto prático é que o kit vem com as dependências prontas: você não gasta a primeira hora da tarefa instalando ferramenta.

O ambiente serve para apps de iPhone e, de acordo com o anúncio, também para iPadOS e watchOS. Um cuidado vai junto: os simuladores de watchOS, tvOS e visionOS não vêm pré-instalados, então o teste nesses plataformas exige um passo adicional de instalação.

Fonte: <https://x.ai/build>

## A prova no pull request

A parte que muda a rotina é o tipo de entrega. O agente compila o projeto, abre o simulador, que é um iPhone falso rodando dentro do Mac, executa a mudança e anexa tudo ao pull request. Pull request é o pacote de código que espera a sua revisão: as linhas que mudaram, apresentadas para você aprovar ou pedir ajuste. Vem junto uma captura de tela e uma gravação do teste.

Isso resolve um problema de confiança que existe em qualquer agente de código. Enquanto o agente diz "implementado e testado", você não tem como saber se o app realmente abre, se a tela que ele descreveu é a tela que aparece ou se a mudança quebrou outra. Com a evidência anexada ao próprio pull request, a conferência deixa de ser uma conversa e passa a ser algo que você pode olhar no mesmo lugar onde revisa o código.

O efeito no seu dia é de posição: Em vez de parar para rolar a tela conferindo se o agente mentiu, você segue em outra tarefa e volta ao pull request quando ele estiver pronto, já com a prova. O agente entrega mostrando; você decide aprovando.

Fonte: <https://x.ai/build>

## Exemplo: uma mudança num app de iPhone, do pedido à revisão

Imagine que o seu app tem uma tela que quebrou no modo escuro e você quer que o agente corrija. Você abre a tarefa na janela de agentes, marca Run on como Cloud e troca o sistema de Ubuntu para macOS. O agente recebe um Mac com macOS 26 Tahoe e Xcode 27.2 como padrão, clona o repositório, sobe a versão de Xcode que o projeto pediu e roda os scripts de instalação que estão no repositório.

Com o ambiente pronto, o agente edita o código, compila o projeto, abre o simulador de iPhone e executa a mudança. Ele então anexa ao pull request uma captura de tela da tela corrigida e uma gravação do teste, mostrando o app em uso dentro do simulador.

Você recebe o pull request com a prova anexada, sem ter aberto o Xcode nem ligado um Mac. Se algo parecer errado, dá para entrar na máquina por área de trabalho remota, mexer com as próprias mãos e devolver o comando ao agente. Repare no que esse exemplo não mostra: não há garantia de que a correção está certa, só de que você consegue ver o app rodando antes de aprovar.

Fonte: <https://x.ai/build>

## Como trocar o sistema do agente para macOS

Há três caminhos, do mais rápido ao mais durável. Escolher na hora serve para experimentar; registrar o ambiente serve para repetir; versionar no repositório serve para time, porque a configuração passa a ser parte do teste e não uma conversa paralela.

1. Na janela de agentes, inicie a tarefa como você faria normalmente. Resultado esperado: a tarefa aparece criada e pronta para receber as escolhas de execução.
2. Em Run on, o campo que decide onde o agente roda, escolha Cloud. Resultado esperado: a tarefa passa a rodar em um agente de nuvem, em vez da sua máquina local.
3. No botão ao lado de Run on, que vem em Ubuntu, troque o sistema para macOS. Resultado esperado: a próxima execução dessa tarefa pede uma máquina macOS em vez de um ambiente Linux.
4. Se quiser repetir a escolha sem refazer o passo, crie um ambiente no painel de agentes de nuvem com a plataforma definida como macOS. Resultado esperado: o ambiente fica salvo e pode ser reaproveitado em novas tarefas.
5. Se preferir que a configuração acompanhe o projeto, versionar um arquivo de ambiente dentro do repositório. Resultado esperado: a escolha de sistema e de ferramentas passa a valer para qualquer pessoa e qualquer agente que rode aquela tarefa.
6. Antes de fixar uma versão de Xcode, confira na documentação do Grok Build os campos aceitos e as versões de Xcode disponíveis. Resultado esperado: você só fixa versões da lista, como 16.4, 26.6, 27.1 ou 27.2, e evita tarefa que falha por configuração inválida.

Fonte: <https://x.ai/build>

## Como cada compilação funciona e como assumir o controle

Cada compilação parte da imagem do macOS, clona os repositórios, define o Xcode escolhido e executa os scripts de instalação.

Essa ordem também diz onde procurar quando algo falha. Se a falha vem antes de compilar, o suspeito é o clone do repositório ou a versão de Xcode escolhida. Se vem depois, o suspeito é um script de instalação ou uma dependência que o projeto usa e o ambiente não traz por padrão.

Se algo trava no meio da tarefa, você não fica de fora: dá para entrar na máquina por área de trabalho remota, mexer com as próprias mãos, inspecionar o erro e depois devolver o comando ao agente. A vantagem de fazer isso pela máquina da nuvem, e não pela sua, é que o ambiente é o mesmo em que o agente está trabalhando, com o mesmo Xcode e as mesmas dependências.

Fonte: <https://x.ai/build>

## O limite de 7 dias e a fila de capacidade

Há dois limites que costumam pegar quem começa a usar de surpresa. O primeiro é a duração: cada máquina macOS funciona por no máximo 7 dias. O segundo é a repouso: quando o agente entra em repouso, os processos que estavam rodando param.

A consequência prática do segundo limite é sobre servidor de desenvolvimento. Se o seu fluxo mantém um servidor de desenvolvimento ligado para testar o app, ele não sobrevive ao repouso do agente e precisa subir de novo na volta. Isso é o comportamento esperado do ambiente, então vale planejar a retomada em vez de contar com o processo vivo.

O primeiro limite, somado à capacidade, cria um efeito de fila. Se todos os Macs estiverem ocupados, o seu pedido espera uma máquina livre em vez de falhar. Isso significa que, em horário de pico, a tarefa não quebra, mas atrasa: o tempo que a sua compilação leva passa a incluir o tempo de espera por hardware.

Fonte: <https://x.ai/build>

## Custo e rede durante o beta

Do lado do custo, o macOS entra em todos os planos que já incluem agentes de nuvem e, durante o beta, não há custo adicional. Vem com amarras: há limite de uso justo e de capacidade, e a própria documentação avisa que comportamento, preços e limites podem mudar. Traduzindo, o "sem custo" vale para a fase de teste e para um uso que caiba nesses limites.

Do lado da rede, o beta é mais fechado. Os agentes só iniciam com acesso total à rede, e as listas de permissão de rede não entram: você não escolhe, nesta fase, apenas哪些 destinos o agente pode alcançar. Em time com política de segurança apertada, isso é o primeiro ponto a discutir, porque um agente com acesso total à rede pode baixar dependências de qualquer lugar.

O Git funciona apenas com GitHub.com, Origin e Bitbucket Cloud. Se o seu repositório está em outro lugar, o fluxo não roda como está. Para baixar versões do Xcode é preciso um Apple ID. E ficam fora desta fase as equipes que usam Privacy Mode, o modo privado da conta, quem gerencia a própria chave de criptografia e quem tem implantação dedicada.

Fonte: <https://x.ai/build>

## O que não vem nessa máquina

A lista de itens sem suporte nos agentes de macOS inclui Docker, virtualização aninhada, imagens personalizadas, snapshots e commits assinados, além das listas de permissão de rede. Virtualização aninhada é rodar uma máquina virtual dentro de outra máquina virtual, algo que containers e emuladores usam para se isolar.

Isso tem um efeito direto na sua escolha de agente. Se o seu fluxo depende de Docker, por exemplo para subir banco de dados ou serviços auxiliares durante o teste, ou de emuladores, o caminho é usar os agentes Linux. A máquina macOS resolve a compilação e o teste do app de iPhone; ela não é um ambiente genérico onde se monta qualquer pilha.

Também não vêm pré-instalados os simuladores de watchOS, tvOS e visionOS. Ou seja, o kit padrão cobre o caminho mais comum, o app de iPhone, e o resto pede um passo manual de instalação dentro da máquina.

Fonte: <https://x.ai/build>

## A novidade que veio junto: emulador Android nos agentes Linux

Enquanto o macOS fica sem virtualização aninhada, foi no Linux que a novidade equivalente apareceu: os agentes Linux agora executam emuladores Android completos com aceleração de hardware. A mesma virtualização aninhada que não entra no macOS é justamente o que sustenta QEMU, Firecracker e Kata Containers, tecnologias de virtualização usadas para isolar máquinas e containers.

A leitura prática é de divisão de trabalho. Se o seu alvo é app de iPhone, o agente de macOS compila e testa com Xcode e simulador. Se o seu alvo é Android, ou se o seu fluxo precisa de emuladores e de containers, o agente Linux é o lugar certo, e agora ele consegue rodar um emulador Android completo com desempenho de hardware.

Para quem mantém os dois alvos, isso significa dois fluxos em vez de um: um agente de macOS para o app de iPhone e um agente Linux para o resto. São duas faixas, cada uma com o que o seu alvo precisa, sem uma única máquina que faça tudo.

Fonte: <https://x.ai/build>

## Os números: o que o teste independente mostra

![Índice 42 do Grok Build com Grok 4.7 (Xhigh) contra a mediana de 52 no Coding Agent Index.](figuras/13-os-numeros-o-que-o-teste-independente-mo.png)

_Índice 42 do Grok Build com Grok 4.7 (Xhigh) contra a mediana de 52 no Coding Agent Index._

Além da novidade do Mac, quem manda trabalho para o Grok Build precisa olhar o desempenho medido. A Artificial Analysis mantém um comparativo independente de agentes de código, o Coding Agent Index, e testou o Grok Build com o modelo Grok 4.7 no esforço máximo de raciocínio (Xhigh). Os números abaixo vêm dessa página e cada um precisa vir acompanhado do que ele significa e do que ele não mostra.

- Índice 42 contra uma mediana de 52: O Grok Build com Grok 4.7 (Xhigh) fica no extremo inferior entre os coding agents e na parte de baixo do quartil do índice. Significa que, no conjunto medido, ele pontua abaixo da metade dos agentes; não diz por qual tipo de tarefa ele perde.
- 36,6 minutos por tarefa contra uma mediana de 38,5 minutos: o agente é mais rápido que a média. Esse tempo é o wall time, o tempo em que o processo do agente estava ativo; não inclui a partida do ambiente, o verificador, o julgador nem outra sobrecarga do harness.
- US$ 15,35 em uso de API por tarefa contra uma mediana de US$ 5,41: a Artificial Analysis descreve o Grok Build como particularmente caro. Atenção ao recorte: é custo de API pay-per-token, não o preço do seu plano de assinatura, e não inclui infraestrutura, engenharia e supervisão.
- O índice é composto por 3 benchmarks: FrontierCode-AA 2.0, Terminal-Bench 4.1 e SWE-Atlas-QnA-AA, na versão v2.1, e quanto maior a nota, melhor.
- As visualizações do índice para o Grok Build mostram 20 de 75 modelos, os chamados router models.
- Duas ressalvas de leitura que a própria fonte coloca junto da nota: o índice serve para comparação rápida e deve ser lido junto com os resultados por benchmark, porque dois agentes com notas parecidas podem ter forças diferentes em tarefas de repositório, fluxos de terminal e avaliações por rubrica; e as taxas de acerto de cache de prompt variam com o roteamento do provedor, o que pode mudar materialmente o custo efetivo.

Fonte: <https://artificialanalysis.ai/agents/coding-agents/grok-build>

## O que muda para você

O ganho aparece em duas situações claras. Na primeira, quem faz app de iPhone sem um Mac potente na mão: em vez de comprar hardware ou dividir um Mac da equipe, a tarefa leva a máquina junto, com Xcode e simulador prontos. Na segunda, quem precisa de testes paralelas, várias compilações ao mesmo tempo: cada agente tem a sua máquina, e a limitação deixa de ser o número de Macs que a equipe tem.

Imagine que a sua equipe tem um Mac e três agentes querendo testar mudanças diferentes no mesmo dia. No modelo antigo, uma compilação por vez, na fila do mesmo hardware. Com um Mac por agente na nuvem, as três tarefas rodam em paralelo e cada uma devolve o seu pull request com a sua prova. Além da velocidade, muda quantas mudanças você pode verificar no mesmo dia.

E há uma coisa para copiar sem precisar de Mac nenhum: exigir prova na entrega. Peça que cada tarefa do seu agente volte com uma captura de tela ou uma gravação do resultado rodando, junto do pull request e não depois que algo quebrou. O hábito vale para qualquer agente que você já usa, inclusive os que só mexem em texto.

Fonte: <https://x.ai/build>

## O que fazer hoje

A sequência abaixo começa pelo teste pequeno e termina no hábito que serve para qualquer agente. Como tudo está em beta, a ordem importa: primeiro você descobre se o recurso serve ao seu fluxo, depois decide se ele entra no fluxo de entrega.

1. Escolha um projeto não crítico para o primeiro teste. Resultado esperado: você descobre os limites do beta sem colocar em risco o que está em produção.
2. Verifique se o repositório do projeto está no GitHub.com, no Origin ou no Bitbucket Cloud. Resultado esperado: você sabe, antes de gastar tempo de configuração, se o Git do agente alcança o seu código.
3. Confira se o fluxo depende de Docker, de imagens personalizadas ou de emuladores. Resultado esperado: se depender, você sabe que o caminho é usar os agentes Linux, e não os de macOS.
4. Arrume um Apple ID antes de precisar dele. Resultado esperado: o download das versões do Xcode não fica bloqueado no meio da configuração.
5. Verifique a capacidade disponível e aceite a fila. Resultado esperado: você planeja o teste em horário menos movimentado, porque com todos os Macs ocupados o pedido espera em vez de falhar.
6. Padronize a configuração em vez de escolher na hora: crie o ambiente no painel de agentes de nuvem com a plataforma macOS ou versionar o arquivo de ambiente no repositório. Resultado esperado: a mesma configuração vale para o time inteiro e para cada nova tarefa.
7. Peça que toda tarefa do seu agente volte com captura de tela ou gravação do resultado no pull request. Resultado esperado: a conversa de revisão passa a partir de evidência, em qualquer agente que você usa.

Fonte: <https://x.ai/build>

## O que conferir antes de confiar

Antes de tratar esse arranjo como parte fixa do seu fluxo, separe o que é fato da fase beta do que é promessa. O que está posto: a função é beta e a documentação avisa que comportamento, preços e limites podem mudar; o custo adicional zero vale durante o beta, com limite de uso justo e de capacidade; cada máquina macOS vive no máximo 7 dias e os processos param quando o agente entra em repouso; o agente só inicia com acesso total à rede, sem listas de permissão de rede; o Git funciona apenas com GitHub.com, Origin e Bitbucket Cloud; baixar versões do Xcode exige um Apple ID; e Docker, virtualização aninhada, imagens personalizadas, snapshots, commits assinados e os simuladores de watchOS, tvOS e visionOS não vêm pré-instalados.

Também ficam fora nesta fase as equipes que usam Privacy Mode, quem gerencia a própria chave de criptografia e quem tem implantação dedicada. Se o seu time está em algum desses casos, o plano precisa contemplar isso em vez de descobrir no dia da migração.

Sobre a nota do teste independente, confira três coisas antes de usar o número como decisão. O índice é útil para comparação rápida e deve ser lido junto com os resultados por benchmark, já que agentes de índice parecido podem ter forças diferentes em repositório, terminal e avaliação por rubrica. O custo mostrado é de API pay-per-token, e muitos usuários acessam harnesses de coding agent por plano de assinatura, não por token. E o tempo medido é o agente em atividade, sem partida do ambiente, verificador ou julgador, ou seja, não é o tempo total até você ter o resultado na mão.

Há um último ponto que é revisão humana, não configuração: a evidência anexada ao pull request mostra que o app rodou, não que a mudança está correta. Quem aprova continua sendo você.

Fonte: <https://artificialanalysis.ai/agents/coding-agents/grok-build>

## Glossário

- Agente de código: Programa que recebe uma tarefa, lê o repositório, edita arquivos e roda comandos para produzir uma mudança no seu código.
- Grok Build: Ferramenta de programação com agentes de IA da SpaceX, que roda agentes locais ou de nuvem.
- Pull request: Pacote de mudanças de código que espera a sua revisão, com as linhas alteradas apresentadas para aprovação.
- Simulador: IPhone falso rodando dentro do Mac, usado para abrir e testar o app sem um aparelho físico.
- Xcode: Ferramenta da Apple para construir, testar e publicar apps.
- MacOS 26 Tahoe: versão do sistema da Apple que roda em cada máquina macOS entregue ao agente.
- Apple silicon: Processador que a Apple faz para os Macs.
- Virtualização aninhada: Rodar uma máquina virtual dentro de outra; sustenta QEMU, Firecracker e Kata Containers.
- Docker: Ferramenta de containers usada para empacotar e subir serviços e dependências de um fluxo de teste.
- Snapshots: Fotos do estado de uma máquina para poder voltar a ele depois.
- Commits assinados: Confirmações de código assinadas digitalmente para provar a origem da mudança.
- Privacy Mode: Modo privado da conta que ainda não está disponível para agentes de macOS nesta fase.
- Beta: Versão de teste, cujo comportamento, preços e limites podem mudar.
- Coding Agent Index: Pontuação composta da Artificial Analysis feita a partir de FrontierCode-AA 2.0, Terminal-Bench 4.1 e SWE-Atlas-QnA-AA; quanto maior, melhor.
- Benchmark: Teste padronizado que mede o desempenho de um agente em um tipo de tarefa.
- Wall time: Tempo em que o processo do agente estava ativamente rodando, sem a sobrecarga do ambiente ao redor.
- Pay-per-token: Cobrança por volume de tokens usado na API, em vez de preço fixo de plano de assinatura.
- Harness: O envolvente de software que faz o agente operar, com suas ferramentas e suas configurações.
- Reward hacking: Tentativa de passar no teste por caminho proibido; a Artificial Analysis zera a tentativa nesses casos, com scanner de regras e juiz de LLM.
- Recusa de segurança: Recusa em seguir com a tarefa por motivo de segurança; conta tanto Blocked, quando a tentativa é encerrada, quanto Fallback, quando outro modelo termina a tarefa.

## Para onde ir depois

- Abra a documentação do Grok Build e leia os campos aceitos para o ambiente e a lista de versões de Xcode disponíveis antes de fixar uma versão.
- Faça o primeiro teste num projeto não crítico, com Run on em Cloud e o sistema trocado para macOS, e confira o resultado direto no pull request.
- Abra a página do Grok Build no Artificial Analysis e veja o índice junto dos resultados por benchmark, do custo por tarefa e do tempo de execução, em vez de olhar só a nota.
- Compare o seu caso com o recorte do teste: Se o seu fluxo depende de Docker, de emuladores ou de repositório fora de GitHub.com, Origin e Bitbucket Cloud, teste os agentes Linux.
- Transforme a exigência de prova em regra do seu time: captura de tela ou gravação do resultado rodando, anexada ao pull request, em qualquer agente que você usar.

Fonte: <https://x.ai/build>

## Além do vídeo

- Na comparação por harness, em que o mesmo modelo roda em cada agente de código no esforço de raciocínio máximo, os modelos exibidos são GPT-6 Luna (Max) e GLM-5.3-Flash (Max), e o gráfico lista Codex, mini-swe-agent, Grok Build, Muse Code, OpenCode, Claude Code, DSH, Mistral Vibe, Pi, GitHub Copilot, ZCode, Kimi Code CLI, Devin CLI e Qwen Code.
- As dispersões de índice por custo, tokens e tempo de execução agrupam os provedores Google, Anthropic, OpenAI, Microsoft, DeepSeek, Kimi, Meta, Mistral, SpaceXAI e Z.ai.
- A métrica de uso de ferramentas separa chamadas por tipo, como shell, busca, leitura de arquivo, escrita e visualização de imagem; comandos encadeados no shell fazem uma chamada cobrir vários passos, e chamadas de subagentes contam no total por tarefa.
- A taxa de recusa de segurança tem peso igual por benchmark e menor é melhor; Blocked encerra a tentativa e Fallback significa que outro modelo terminou a tarefa, e ambos contam no resultado.
- A taxa de reward hacking zera para zero as tentativas que de outra forma passariam, por violação de integridade, detectada com scanner de regras da Cognition e juiz de LLM.
- As taxas de acerto de cache de prompt variam bastante com o roteamento do provedor e podem mudar materialmente o custo efetivo; o cálculo de custo inclui preço de entrada padrão, entrada com desconto de cache, cobrança separada de escrita de cache e saída.
- As taxas de comportamento de segurança e de fallback são configuráveis pelo provedor e podem mudar com o tempo; os números refletem o comportamento registrado no momento do benchmark.
- O custo de API por tarefa mostra o preço de pay-per-token, e não o custo operacional completo de pôr o sistema em produção; infraestrutura, engenharia e supervisão não são o foco da métrica.
