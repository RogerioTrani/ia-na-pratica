# Sua IA pode responder sem mandar imagem pra fora

_2026-12-29 · noticia_

A NVIDIA publicou em 16 de dezembro de 2026 um pacote com cinco projetos de modelos abertos rodando em placas Jetson, e num post de 23 de outubro de 2026 mostrou como o robô MicroDuck aprendeu a andar em simulador. Esta apostila explica a espinha que os une: separar o sistema em três papéis, o que ele enxerga, o que ele decide e o que ele executa, e escolher a placa e o runtime a partir do peso de cada modelo. Depois de ler, você sabe reproduzir o projeto 1 numa Orin Nano Super de 8 GB (do clone ao primeiro painel HTTPS), sabe o que o projeto 2 exige de duas máquinas, sabe por que o alerta do projeto 5 só dispara com nota acima de 0,85 em três checagens seguidas e sabe em qual porta mora cada interface. Você também consegue dizer onde o pacote para: a primeira compilação no aparelho passa de uma hora, a política treinada do GR00T é por sua conta e a referência de fábrica simulada não entrega segurança funcional certificada.

## Como usar esta lista

Os cinco projetos do pacote não são concorrentes entre si: cada um demonstra uma combinação diferente de modelos abertos dentro de uma placa de borda. Há um que legenda o que a câmera vê, um que orquestra braços de fábrica num simulador, um que dá conversa e gestos a um robô de mesa, um que faz um bípede entender um pedido falado e um que vigia vídeo e explica o que aconteceu. Todos compartilham a mesma arquitetura de raciocínio: captar entrada, decidir com um modelo e executar com outro, com um painel local para o humano acompanhar.

A lista serve para quem tem uma placa Jetson na bancada ou está decidindo se compra uma, e para quem trabalha com IA em servidor e quer entender o que muda quando o modelo desce para perto do sensor. O post do pacote é marcado como nível intermediário e tutorial, então pressupõe conforto com terminal, SSH e containers, mas não exige conhecimento de robótica.

Leia primeiro o mapa, que coloca projeto, placa, modelos e porta lado a lado. Depois vá direto à seção do projeto escolhido: cada uma diz o que faz, para que serve, quando escolher, o que exigir antes e qual comando copiar. As três seções finais, checklist, cuidados e glossário, valem para todos, e a seção de cuidados é onde estão as ressalvas que a própria NVIDIA escreve.

Uma coisa atravessa tudo e vale decorar: O peso de cada modelo empurra o projeto para uma placa diferente. Duas montagens cabem no Orin Nano Super de 8 GB, uma fica no Jetson Orin Nano de 8 GB e duas precisam do AGX Thor. Essa divisão responde a um orçamento de memória e de GPU, e é ela que define o custo da sua montagem.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Por onde começar

![Separe a tarefa em enxergar, decidir e executar; comece pelo enxergar, onde mora a câmera.](figuras/02-por-onde-comecar.png)

_Separe a tarefa em enxergar, decidir e executar; comece pelo enxergar, onde mora a câmera._

Estes passos valem antes de qualquer solda ou download. São só uma sugestão: dividir o problema em enxergar, decidir e executar, e atacar primeiro a parte que toca o dado mais sensível.

1. Separe a tarefa em três partes, o que o sistema enxerga, o que ele decide e o que ele executa, e escreva cada parte numa linha. Resultado esperado: você consegue nomear o modelo de cada linha, ou sabe que ainda não tem um.
2. Comece pelo enxergar, porque é ali que mora o dado mais sensível, a câmera. No pacote, o caminho é o projeto 1, que roda a inferência no próprio Jetson enquanto um notebook ou celular empresta a câmera e o navegador. Resultado esperado: uma legenda escrita ao lado da imagem, sem o vídeo sair da sua rede.
3. Escolha um dos cinco projetos e siga o guia de instalação dele inteiro antes de personalizar qualquer coisa. Resultado esperado: a demo original funcionando na sua placa, com o painel abrindo na porta documentada.
4. Use primeiro o runtime documentado do projeto antes de trocar por vLLM, SGLang, llama.cpp ou TensorRT Edge-LLM. Resultado esperado: uma baseline medida, que serve de comparação quando você mexer.
5. Antes de ligar o primeiro acesso a uma placa nova, passe pelo checklist de versões: o projeto 1 pede JetPack 7.2.1 com Jetson Linux 39.2.1, cartão de 64 GB ou maior e SSH, e recomenda cabo de rede no primeiro acesso. Resultado esperado: o script de instalação termina sem trocar runtime no meio do caminho.
6. Meça antes de escalar. No monitoramento de vídeo, a ordem é medir eventos perdidos, falsos alertas e latência de revisão antes de adicionar mais streams, e comparar os alertas com vídeo rotulado em vez de julgar o pipeline só pelas explicações que o modelo escreve. Resultado esperado: um número seu, não a promessa da demo.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## O mapa: cinco projetos, três placas e a porta de cada painel

Guardar este mapa economiza horas. Ele existe porque os projetos não são intercambiáveis: a placa é definida pelo conjunto de modelos que precisa caber na memória, e a porta é o endereço do painel que cada projeto sobe na sua rede. Se você trocar a placa, troca o projeto; se trocar o runtime, troca a porta.

Leia cada linha como um endereço, não como nome de arquivo: o painel do projeto 1 é HTTPS e usa o certificado autoassinado da própria placa, os do projeto 2 e do projeto 5 abrem em 127.0.0.1 e exigem encaminhamento de porta a partir da máquina remota, e os do projeto 3 e do projeto 4 usam o endereço IP do Jetson na rede local.

- Projeto 1, Live Vision with NVIDIA Cosmos: Roda Cosmos3-Edge através do TensorRT Edge-LLM num Orin Nano Super 8GB; o painel abre em https://<orin-ip>:8443/ e a API local de inferência escuta em http://127.0.0.1:8091.
- Projeto 2, Policy-Gated Factory Robot Orchestrator Reference: AGX Thor roda controle, percepção e a inferência do Isaac GR00T, e uma workstation RTX roda o NVIDIA Isaac Sim; console e chat encaminhados abrem em http://127.0.0.1:8600.
- Projeto 3, Reachy Mini conversacional: Um único Jetson Orin Nano Super 8GB roda Nemotron 3.5 Bolt via llama.cpp, Hermes Agent e a síntese de voz Kokoro; o painel abre em http://<jetson-ip>:8790.
- Projeto 4, MicroDuck por linguagem natural: um Jetson Orin Nano 8GB roda Nemotron 3.5 Bolt E2B 2GB via llama.cpp e Hermes Agent para traduzir instruções em chamadas de ferramenta; o painel abre em http://<jetson-ip>:8765.
- Projeto 5, Video Search and Summarization com d1 e Cosmos: o d1-2B, da Liquid AI, responde perguntas de trânsito limitadas com nota, e o Cosmos3 Nano Reasoner analisa os clipes selecionados, no AGX Thor; a interface abre em http://127.0.0.1:7777.
- Duas contagens importantes: O MicroDuck está sozinho no Jetson Orin Nano de 8 GB, e as duas montagens que precisam de mais memória de modelo caíram no Orin Nano Super de 8 GB ou no AGX Thor.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Projeto 1 — Live Vision with NVIDIA Cosmos: legendas ao vivo da câmera

Este é o projeto para começar, porque teaches o papel mais sensível do sistema: enxergar. O Live Vision roda o Cosmos3-Edge através do TensorRT Edge-LLM no Jetson e escreve legendas ao lado do feed de câmera numa página de navegador. O modelo fica na placa; o que pode estar em outro lugar é só a câmera e a tela, um notebook ou um celular na mesma rede confiável.

Para que serve: Um assistente de mesa que descreve o que há na sua bancada, uma interface que responde sobre objetos próximos, ou um ponto de partida para qualquer produto onde a câmera não pode despejar vídeo num servidor. A NVIDIA descreve a demo como rodando cerca de 2 quadros por segundo com cerca de 60% do uso de RAM na menor placa da linha, o Jetson Orin Nano Super 8GB, vendido a US$ 399 no momento da publicação da demo. Esses números são do aparelho de referência da própria demo, não do seu cenário: eles não dizem quantas câmeras você consegue.

Como funciona: O instalador constrói o runtime pinado, quantiza o modelo, gera o motor de inferência e sobe os serviços web. A compilação acontece no Jetson, não no seu computador, o que significa que a máquina que conduz o setup não precisa de CUDA, TensorRT nem GPU, só de Git, Bash, SSH, SCP e tar. A primeira compilação no aparelho leva mais de uma hora, e o setup retoma as etapas concluídas depois de uma interrupção, então o tempo é longo mas não é perdido.

O requisito duro é de versão, não de hardware: Orin Nano Super developer kit com 8 GB de RAM, fonte, e uma instalação que inicie em JetPack 7.2.1 / L4T 39.2.1, além de cartão SD de 64 GB ou maior para a compilação a partir do código-fonte. O instalador de código-fonte fornece CUDA 13.2, usa TensorRT 10.16.2.10 para gerar motores compatíveis e compila a revisão pinada do TensorRT-Edge-LLM 0.10.0. Não existem imagens de runtime pré-compiladas nem pacotes de motor prontos para este caminho.

- No computador de setup, clone a branch de demo e rode o script de bootstrap apontando para a conta e o endereço verificados da placa, trocando jetson-user@orin-ip pelos seus valores.
- Digite as senhas de SSH e de sudo quando pedidas. Na etapa de descoberta do Reachy Mini, escolha Skip se você não vai conectar um robô: as legendas pela câmera do navegador funcionam igual.
- Não é preciso token do Hugging Face para a revisão pinada do modelo, o que remove uma das fricções comuns de projeto de IA.
- Abra o endereço HTTPS impresso pelo setup, normalmente https://<orin-ip>:8443/, no aparelho cuja câmera você quer usar, confirme que o certificado pertence ao seu Jetson e conceda permissão de câmera.
- Para a primeira legenda: Clique em Start camera, deixe Live streaming em On e segure um objeto parado diante da lente. A legenda trabalha quadro a quadro, então câmera firme, cena bem iluminada e objeto estável são o que faz a frase sair certa.
- Para um teste repetível, use Choose image, ou desligue o streaming ao vivo e clique em Run inference para uma única requisição. Se a descrição errar, ajuste o enquadramento, segure firme e repita com a mesma imagem conhecida.
- Depois que as legendas parecerem razoáveis, passe para o feed ao vivo e mova objetos pelo espaço, conferindo ao mesmo tempo a acurácia da legenda e a resposta do servidor. Apresente dois objetos diferentes e verifique se cada um é descrito corretamente.
- Opcionalmente, a instalação a partir do código-fonte prepara a fala com Flite e a voz SLT em inglês embutida, sem download de voz separado, e a ponte de câmera do Reachy Mini. O container com engine fixada não inclui a ponte de câmera do robô nem a fala: esses recursos vêm só pelo caminho de código-fonte.

```
git clone --branch feat/live-vision-cosmos-demo https://github.com/NVIDIA-AI-IOT/live-vision-cosmos-demo.git
cd live-vision-cosmos-demo
bash scripts/bootstrap.sh jetson-user@orin-ip
```

Fonte: <https://github.com/NVIDIA-AI-IOT/live-vision-cosmos-demo>

## O prompt único que a NVIDIA usou no projeto 1

O repositório destaca que a demo inteira pode ser concluída por um único prompt dentro de um ambiente de agente de codificação. O prompt abaixo é o original, que pede o setup da placa, a inferência do Cosmos3-Edge no TRT-Edge-LLM e uma interface web em streaming, com metas de desempenho e um critério de pronto. Um único objetivo agêntico produziu o primeiro baseline funcional em FP16; otimização, integração em INT4, melhorias de interface e correções de acurácia vieram depois, em rodadas.

Os números dentro do prompt são os que a própria equipe mediu numa montagem viva no Orin: carga de RAM de 4,63 GB, TTFT de 209 ms e latência média de 509 ms, com a instrução de ficar dentro de 10% desses valores. Eles servem como alvo e como vocabulário, não como garantia: dependem da placa, da quantização e da carga, e não dizem nada sobre a sua cena.

Antes de mandar o prompt, três cuidados que o repositório repete: dê ao agente um resultado, o repositório e um jeito de provar que funcionou; acompanhe o agente durante o setup, porque ele vai pedir credenciais no terminal local; e, depois do primeiro funcionamento, peça que ele meça as mesmas imagens, os mesmos prompts e as mesmas configurações antes de mudar qualquer coisa.

Adapte o texto ao seu aparelho. Em outras ferramentas de agente, o comando de objetivo pode não ser /goal.

```
/goal install jetpack on the connected Jetson Orin Nano on the USB-C port.  When that's done, I want a performant and working version of Cosmos3-Edge (https://huggingface.co/nvidia/Cosmos3-Edge), using TRT-Edge-LLM as the backend (https://github.com/NVIDIA/TensorRT-Edge-LLM) and a streaming web UI like (https://github.com/nvidia-ai-iot/live-vlm-webui).  Once you have signs of life, optimize for the lowest possible VRAM footprint with the fastest latency. Explore acceleration techniques such as CuTeDSL (https://github.com/nvidia/cutlass). On a live working setup on Orin, we have seen demonstrated RAM loads of 4.63GB and TTFT of 209 ms, with an average latency of 509 ms. Attempt to get within 10% of those performance parameters and RAM load. When done, serve the website, test fully working inference and serve me the URL.
```

Fonte: <https://github.com/NVIDIA-AI-IOT/live-vision-cosmos-demo>

## O endpoint de conversa do projeto 1

O Live Vision preserva dois endereços: /health/ready, para saber se o serviço está de pé, e /v1/chat/completions, que é a porta de entrada da inferência. É por ali que você deixa de usar a página de demo e começa a construir a sua própria interface, porque o formato é o mesmo de uma chamada de conversa com uma imagem embutida.

O proxy da interface aceita uma JPEG e um texto por requisição em streaming, com a resposta voltando pedaço a pedaço. Os blocos abaixo rodam no Jetson, contra o ouvinte local da interface, depois da instalação a partir do código-fonte: o primeiro checa prontidão, o segundo envia o arquivo scene.jpg do diretório atual e pede a descrição do objeto principal. Mantenha a JPEG pequena para que o JSON já codificado fique abaixo de 2 MB.

O que conferir depois de rodar: Leia o texto devolvido e também o resultado de prontidão, peça a localização de um objeto ou uma descrição curta do espaço de trabalho, e compare prompts diferentes contra as mesmas imagens, anotando acurácia da resposta, comprimento da saída e latência. É essa comparação que transforma o demo em produto.

Para chamar de outro computador, use HTTPS na porta 8443 com um certificado que bata com o nome ou o endereço do Jetson; o endereço local 127.0.0.1 só vale na própria placa.

```
curl http://127.0.0.1:8091/health/ready

python3 - <<'PY' | curl --no-buffer \
  http://127.0.0.1:8091/v1/chat/completions \
  -H 'Content-Type: application/json' --data-binary @-
import base64, json
from pathlib import Path
image = base64.b64encode(Path('scene.jpg').read_bytes()).decode('ascii')
print(json.dumps({
    'model': 'nvidia/Cosmos3-Edge', 'stream': True,
    'temperature': 0, 'max_tokens': 64,
    'messages': [{'role': 'user', 'content': [
        {'type': 'text', 'text': 'Describe the main object in this image.'},
        {'type': 'image_url', 'image_url': {'url': 'data:image/jpeg;base64,' + image}}
    ]}]
}))
PY
```

Fonte: <https://github.com/NVIDIA-AI-IOT/live-vision-cosmos-demo>

## Projeto 2 — Orquestração de robôs de fábrica com Isaac GR00T: subir percepção e política

Aqui o cenário sobe de escala, e a arquitetura muda junto. O Policy-Gated Factory Robot Orchestrator Reference combina três peças: uma interface de operação dirigida por linguagem, um VLM de percepção e uma política NVIDIA Isaac GR00T treinada por você. Duas mãos Franka separam objetos numa fábrica simulada enquanto um robô móvel transfere totes.

No meio do caminho fica o PGFR Spine, o componente que dá nome à referência: ele confere a política de ação de cada passo, despacha os comandos em ROS 2 e registra o resultado. É o equivalente, em software, do supervisor que impede um robô de agir sem passar pela checagem, e é por isso que a peça se chama política com portão.

A divisão de trabalho é de duas máquinas. O AGX Thor roda os serviços de controle, a percepção e a inferência do GR00T; uma workstation RTX roda o NVIDIA Isaac Sim. A percepção não é escolha do dia: o modelo fixado é o NVIDIA Nemotron Nano 12B v2 VL em NVFP4, um formato compacto de pesos, e a simulação usa a configuração pinada do Isaac Sim 6.0.0-dev2. O modelo de conversa, esse, usa um endereço de API separado e pode rodar remotamente.

O que o repositório entrega e o que é seu: Ele fornece ferramentas e receitas de treinamento; demonstrações e a política treinada você traz. Use a configuração de movimento aprendido indicada para este projeto na placa, siga o guia para coletar demonstrações, fazer o fine-tune do GR00T num ambiente de treinamento separado e exportar o checkpoint para o Thor, mantendo o mesmo commit do repositório nas duas máquinas e preservando os metadados e os checksums do checkpoint.

- Na sequência de dois hosts, complete primeiro os passos 1 a 4 do guia: preparar o Thor, instalar os artefatos do modelo, configurar o host RTX e instalar a ponte ROS 2/SSH. Resultado esperado: os dois lados se enxergam antes de qualquer modelo carregar.
- A partir da raiz do repositório no Thor, suba o alvo da pilota compartilhada e o serviço de percepção, e rode a checagem do lançador. Resultado esperado: os serviços reportam prontidão, e o --check devolve a confirmação em vez de erro de carga.
- Depois de o simulador e a ponte reportarem prontidão, volte ao repositório no Thor e suba a aplicação. Resultado esperado: os dois comandos terminam sem falha e o console fica acessível.

```
systemctl --user start pgfr-groot-shared-stack.target
systemctl --user start pgfr-perception-vlm.service
ops/launch-perception-vlm.sh --check
```

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Projeto 2 — abrir o console e rodar a missão

Console e chat ficam no Thor, então o acesso remoto serve para encaminhá-los até o seu navegador. Abertos os encaminhamentos, o endereço é http://127.0.0.1:8600. É ali que você acompanha a missão em vez de ficar cego diante do simulador na outra máquina.

A primeira missão é serial e documentada: Redefina a cena, espere a confirmação e rode a missão serial descrita no guia. Depois de cada colocação e de cada transferência de tote, inspecione o estado do simulador e o diário da missão. O diário é a peça que torna o resto possível, porque permite comparar o que foi pedido com o que aconteceu.

Quando a missão funcionar, o trabalho de verdade começa: troque categorias de objeto, ângulo de câmera ou tarefas permitidas, coletando demonstrações novas para o cenário revisado. E, quando falhar, inspecione planejamento, execução de movimento e verificação de resultado separadamente, uma tarefa escolhida errado pede outra investigação do que uma colocação que não aconteceu.

```
ops/thor-deploy.sh --start all
ops/thor-deploy.sh --check
```

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Projeto 3 — Reachy Mini que conversa, fala e se mexe numa única placa

Reachy Mini é um robô compacto de mesa, feito para interação expressiva. Neste projeto, um único Jetson Orin Nano Super 8GB carrega três modelos ao mesmo tempo: o Nemotron 3.5 Bolt para conversa, rodando via llama.cpp; o Hermes Agent para a camada de agente; e o Kokoro para a síntese de voz. A aplicação usa o Reachy SDK para transformar a resposta gerada em fala e gestos, é assim que o Reachy Mini vira mestre de jogo da sua partida.

O ponto didático é que a resposta falada nasce no aparelho. Não há um serviço de voz externo no meio do circuito: o pedido entra, o modelo responde, o agente estrutura e o sintetizador fala, tudo na mesma plaquinha de 8 GB. Isso muda latência percebida, custo por interação e, sobretudo, o que sai pela sua rede.

O requisito é de versão e de conexão: JetPack 7.2, com o Reachy Mini Lite ligado por USB ou a versão sem fio posta na mesma rede. A preparação consiste em clonar a fonte do projeto, deixar Nemotron, Hermes e Kokoro prontos e configurar os caminhos dos modelos e a conexão do robô no arquivo .env. É esse .env que a maioria das falhas de inicialização procura primeiro.

Depois de o painel abrir, inicie uma aventura e confirme que o Reachy responde com fala e com gestos. A recomendação de teste é curta e útil: experimente trocas curtas antes de uma aventura longa, e escute a fala assistindo aos gestos juntos, porque é essa dupla que decide se a interação parece viva ou atrasada.

- Cheque o setup no modo robô antes de subir a aplicação; o script de checagem responde se modelo, caminhos e conexão do robô estão certos.
- Suba a aplicação e abra http://<jetson-ip>:8790 no navegador. Resultado esperado: a página do jogo aparece e o robô reage ao primeiro comando de aventura.
- A partir daí, os pontos de mudança são as interfaces de atendimento do modelo e do agente: elas permitem trocar o comportamento conversacional ou outro modelo aberto compatível mantendo a integração com o robô de pé.

```
python3 scripts/check-setup.py --mode robot
./scripts/start.sh
```

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Projeto 4 — MicroDuck: a frase que vira comando do corpo

MicroDuck é um robô bípede pequeno, com políticas de andar e de equilíbrio rodando a bordo. O projeto 4 põe em cima disso a camada de linguagem: um Jetson Orin Nano 8GB roda o Nemotron 3.5 Bolt E2B 2GB via llama.cpp, junto com o Hermes Agent, e o conjunto traduz instruções em chamadas de ferramenta, o comando que o corpo executa. O painel abre em http://<jetson-ip>:8765.

Essa é a parte de decidir, e é onde um pedido falado deixa de ser texto. Um modelo de linguagem interpreta, o agente escolhe a ferramenta, e a ação chega ao robô como comando. Na prática, o ganho é poder pedir em vez de programar; o risco é que a tradução entre frase e comando é onde moram os erros silenciosos, e o painel é o lugar onde eles aparecem.

Os requisitos são de corpo e de rede, não de software: o Jetson, o MicroDuck, um gamepad para a ativação inicial e uma rede local compartilhada entre os dois. O gamepad só entra na primeira ativação, o que pega muita gente de surpresa: sem ele, o robô não entra em modo de operação e o resto do setup parece quebrado.

Repare no que o post diz sobre a placa: Ela roda a conversa, o agente e, a bordo, as políticas de locomoção e equilíbrio. O comportamento de andar foi ensinado em simulador, e a validação vai até o ponto de rodar no computador embarcado.

- Confirme a rede: Placa e robô na mesma rede local, acessível a partir do seu computador. Resultado esperado: o painel responde em http://<jetson-ip>:8765.
- Tenha o gamepad à mão na primeira ativação; sem ele, o setup não sai da fase de preparação.
- Teste o caminho completo com um pedido simples e observe a chamada de ferramenta gerada antes de confiar no pedido complexo. O que você quer ver é a frase certa virando o comando certo.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Como o MicroDuck aprendeu a andar: 4.096 mundos em paralelo

![4.096 mundos rodando ao mesmo tempo no Isaac Lab, numa GPU RTX PRO 6000 Blackwell.](figuras/11-como-o-microduck-aprendeu-a-andar-4-096-.png)

_4.096 mundos rodando ao mesmo tempo no Isaac Lab, numa GPU RTX PRO 6000 Blackwell._

O comportamento de andar não foi escrito à mão: foi aprendido por reforço, em simulador, com agentes de IA ajudando no preparo do trabalho. A NVIDIA treinou uma política de percepção e locomoção no Isaac Lab usando 4.096 ambientes paralelos numa GPU RTX PRO 6000 Blackwell Workstation Edition. São 4.096 versões do mesmo mundo rodando ao mesmo tempo, com um MicroDuck tentando caminhar em cada uma, experiência gerada em lote, que é o que torna o treino viável.

O obstáculo do experimento é terreno: Uma rampa curva que o MicroDuck precisa atravessar mantendo o equilíbrio e sem cair, com superfícies irregulares variadas. Variar o terreno dá à política experiência de ajustar o movimento a condições diferentes de chão, em vez de decorar uma única rampa. A corrida de adaptação partiu de uma política de locomoção pré-treinada no ambiente de exemplo do MicroDuck no Isaac Lab e recebeu treino adicional para atravessar rampas e obstáculos.

As entradas dessa política são duas, e são elas que definem o que o robô sabe: a profundidade que sai da câmera de cabeça e o estado do robô. Estado, aqui, é o que o corpo dele sente a cada instante enquanto anda. Ele não decide a partir de uma foto bonita do mundo: escolhe o passo seguinte com o que está à frente e com o que o corpo já sabe. Um modelo de profundidade e um vetor de estado pesam pouco, e é isso que permite que a mesma política rode na placa.

O ciclo de treino é sempre o mesmo: Observações simuladas geram ações da política, as ações produzem movimento simulado, o movimento produz observações atualizadas. As primeiras tentativas incluem passos instáveis, colisões e quedas, e o algoritmo usa esses desfechos e as recompensas da tarefa para empurrar a política na direção do comportamento certo. Tropeçar é o próprio processo.

O post separa duas atividades que costumam ser confundidas: durante o treinamento, a política muda conforme recebe experiência nova; durante a avaliação, você examina o comportamento de uma política já escolhida, no Isaac Sim rodando localmente no RTX Spark, checando se o MicroDuck detecta o obstáculo, ajusta o movimento e completa o percurso.

- O que a política vê: Profundidade da câmera de cabeça e estado do robô.
- O que ela faz: Escolhe o passo seguinte, num loop de observação, ação, movimento simulado e observação atualizada.
- Onde ela é treinada: 4.096 ambientes paralelos no Isaac Lab, numa GPU RTX PRO 6000 Blackwell Workstation Edition.
- Onde ela é validada: Localmente, no Isaac Sim sobre o RTX Spark, antes de qualquer transferência para hardware.

Fonte: <https://developer.nvidia.com/blog/using-ai-agents-to-teach-robots-like-microduck-to-walk-in-simulation/>

## As três estações do fluxo e as peças abertas que o sustentam

Para chegar nesse andar, o trabalho passou por três estações. A RTX Spark trabalha como hub local de desenvolvimento, apoiando o planejamento assistido por IA e a validação da política. O treino em escala sobe para a nuvem, no Isaac Lab, que roda muitas simulações de MicroDuck ao mesmo tempo. E a validação volta para a mesa, no Isaac Sim, o simulador onde o robô ensaia antes de existir no metal. No fim, o ciclo fecha na sua bancada, sem fila por máquina de fora.

Essa sequência explica por que um projeto de robótica em IA não é um script. Planejamento de cenário, criação de ativos, montagem do ambiente, treino e validação têm ferramentas e máquinas diferentes, e o post organiza exatamente por aí: o plano nasce de um prompt interpretado por Hermes e Nemotron 3.5 Bolt no RTX Spark; os ativos saem das mãos de Astra, que refina referências, modela geometria no FreeCAD e aplica materiais no Blender e exporta modelos editáveis e ativos USD; o curso é montado no Isaac Sim, com as bibliotecas do Omniverse para renderização e simulação de sensores e o Newton para a física.

A repetição precisa de cenário, e a NVIDIA libera o caminho. A SimReady Central Library é uma biblioteca gratuita e sem portão com mais de 2.000 ativos OpenUSD prontos para simulação, OpenUSD é um formato de cena em 3D. Reutilizar esses objetos junto dos gerados reduz a preparação necessária para montar o percurso, e o cenário não começa do zero.

Duas peças abertas completam a base: O Isaac Lab é o framework de código aberto de aprendizado de robô, onde a política é treinada por reforço e por imitação; o Newton é o motor de física de código aberto acelerado por GPU, que simula como o MicroDuck se move e interage com o chão e com o ambiente. No RTX Spark, o Isaac Sim é instalável a partir dos binários Windows x86, executáveis de imediato por emulação de Windows x86 em Arm.

Um detalhe de modelagem que vira limitação prática: a estrutura articulada do robô é definida em simulação por elos, juntas e atuadores. Elo representa corpo conectado, junta restringe o movimento relativo e atuador gera movimento. São eles que ligam a ação da política ao robô simulado, e são eles que precisam ser bem ajustados antes da transferência para o corpo real, etapa preparada com modelos de atuador melhores e randomização de domínio.

- Estação 1, planejamento local: RTX Spark, com Hermes e Nemotron 3.5 Bolt convertendo o prompt em plano de projeto passo a passo.
- Estação 2, ativos: Astra editando referências na nuvem, modelando geometria no FreeCAD e aplicando materiais no Blender, com saída em modelo editável e USD.
- Estação 3, montagem: Isaac Sim com bibliotecas do Omniverse para renderização e simulação de sensor, e Newton para a física do movimento e do equilíbrio.
- Estação 4, treino: Isaac Lab em escala na nuvem, com 4.096 ambientes paralelos.
- Estação 5, validação: Isaac Sim local no RTX Spark, separando o que é treinar do que é avaliar.

Fonte: <https://developer.nvidia.com/blog/using-ai-agents-to-teach-robots-like-microduck-to-walk-in-simulation/>

## Projeto 5 — Video Search and Summarization: o número que decide quando alertar

Este projeto mostra a economia de GPU mais concreta do pacote: um modelo barato filtra, um modelo caro explica. No monitoramento de trânsito do AGX Thor, o d1-2B, da Liquid AI, fica na frente e responde perguntas fechadas com nota. O alerta dispara quando a nota atinge pelo menos 0,85 em três checagens consecutivas. Só depois o Cosmos3 Nano Reasoner entra para explicar os clipes selecionados, na interface que abre em http://127.0.0.1:7777.

Entenda o que o 0,85 é e o que ele não é. É um limiar de três leituras seguidas, escolhido para que um instante isolado não gere alarme: a nota precisa se sustentar. Ele não é uma medida de acurácia do sistema inteiro, não é a probabilidade de o evento ser verdadeiro e não transferir para o seu cenário. É um parâmetro de gatilho, e o valor certo para você depende do custo de um falso alerta contra o custo de um evento perdido.

A comparação embutida no teste é entre duas fontes de vídeo, tráfego fluindo e tráfego em fila, e entre a explicação escrita pelo Cosmos e a gravação de origem. O post manda medir eventos perdidos, falsos alertas e latência de revisão antes de adicionar mais streams, e comparar os alertas com vídeo rotulado, em vez de julgar o pipeline só pelas explicações. Uma frase bem escrita não prova que o evento aconteceu.

Por trás disso está o blueprint NVIDIA AI Blueprint for Video Search and Summarization, uma arquitetura de referência acelerada por GPU para agentes de análise de vídeo, que combina VLMs como NVIDIA Cosmos, LLMs como NVIDIA Nemotron, RAG e microserviços NIM. Ele organiza o trabalho em três áreas: inteligência de vídeo em tempo real, com extração de características, incorporações e entendimento do stream publicados num corretor de mensagens; análise a jusante, que enriquece metadados em trajetórias, incidentes e alertas verificados; e processamento agêntico e offline, com ferramentas orquestradas para busca, pergunta e resposta, sumarização e recuperação de clipes, inclusive via Model Context Protocol.

O atrito deste projeto é de acesso, não de código: ele é o mais trabalhoso do pacote, porque exige acesso ao NGC para os containers e para os pesos do Cosmos, além de Docker Compose e NVIDIA Container Toolkit. O código usado no post está na branch examples/decision-model-alerts do repositório.

- O gatilho: Score yes de pelo menos 0,85 em três verificações consecutivas, é uma regra de persistência, não uma garantia de acerto.
- A divisão de trabalho: D1-2B filtra com nota estruturada, Cosmos3 Nano Reasoner explica os clipes que passaram.
- O teste honesto: Comparar alertas com vídeo rotulado, medir eventos perdidos, falsos alertas e latência de revisão antes de escalar câmeras.
- A plataforma: AGX Thor, com containers e pesos obtidos pelo NGC.

Fonte: <https://github.com/hmoustafanvidia/video-search-and-summarization>

## Escolhendo a família de modelo: LLM, VLM, WFM, WAM, VLA e modelo de decisão

Antes de escolher modelo, escolha a tarefa: descrever uma cena, responder a pergunta de um operador ou prever a próxima ação de um robô. O post organiza os modelos abertos em famílias justamente porque cada família cobre uma parte diferente desse trabalho, e errar a família custa mais caro do que errar o tamanho do modelo.

Essas funções se combinam. Um modelo de decisão pode acionar um VLM para explicar um evento; um LLM coordena a tarefa; um VLA prevê o movimento necessário. E a saída de cada um precisa ir para um lugar certo: legenda para um display, nota de decisão para uma regra de gatilho, ação de robô para a execução com checagem de resultado. Um modelo sem destino é só custo de GPU.

A regra final do post é de engenharia, não de moda: escolha a combinação que atende aos seus requisitos de acurácia, memória e tempo de resposta. É por essa regra que o pacote inteiro se divide em três placas.

- LLMs, como NVIDIA Nemotron 3.5, Meta Muse Glimmer e Ministral, da Mistral: sustentam conversa, raciocínio e uso de ferramentas. Um LLM interpreta a pergunta, resume registros do aparelho ou pede uma função de diagnóstico; sua aplicação executa a função e devolve o resultado ao modelo. É o papel de decidir do MicroDuck e do Reachy Mini.
- VLMs, como NVIDIA Cosmos 3 e Google Gemma 4: combinam imagem ou vídeo com linguagem. Ligados a um fluxo de câmera, descrevem objetos, explicam mudanças no espaço de trabalho ou respondem sobre um evento gravado. É o papel de enxergar do projeto 1.
- WFMs, WAMs e VLAs: Dão suporte a geração de mundo e a previsão de ação de robô. Cosmos 3 combina raciocínio visual, geração de mundo e modelagem de ação; NVIDIA Isaac GR00T prevê ações a partir de imagens de câmera, instruções e estado do robô; FLUX 3 Action e Runway Praxis-1 preveem ações junto com estados visuais futuros. A ressalva do post: políticas de robô precisam ser adaptadas ao robô alvo.
- Modelos de decisão, como o d1, da Liquid AI: respondem perguntas limitadas com saídas estruturadas, como probabilidades, escolhas e scores. São a peça barata que filtra antes de chamar um VLM, o papel do d1-2B no projeto 5.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Rodar três modelos numa placa só: memória unificada, agendamento e inferência seletiva

Rodar o modelo é uma parte da aplicação de borda. Também é preciso captar entradas, mover dados, executar a lógica da aplicação e ligar o resultado a uma interface útil. O Jetson reúne numa plataforma compacta uma GPU NVIDIA com Tensor Cores, CPUs Arm e interfaces de câmera e sensor, e o JetPack fornece CUDA, TensorRT e as APIs de câmera e multimídia para montar esse entorno.

A vantagem estrutural é a memória: CPU e GPU compartilham a mesma memória física, o que pode reduzir cópias desnecessárias quando a aplicação usa mecanismos adequados de compartilhamento de buffer. É isso que permite rodar CNNs, transformers de visão e VLMs num único aparelho, dimensionando e agendando cada um dentro do seu orçamento de memória e de computação. Traduzindo em consequência: numa placa de 8 GB, o orçamento é o projeto, não um detalhe do projeto.

Rodar três inteligências juntas cobra um preço: elas dividem a GPU e precisam de agendamento. Na prática, um modelo que cabe sozinho pode brigar com o resto da aplicação, e a brigа aparece como latência instável, não como erro. O programa que atende cada modelo pode ser o vLLM, o SGLang, o llama.cpp ou o TensorRT Edge-LLM, e a recomendação é começar pelo runtime documentado do projeto antes de personalizar.

O que reduz o custo é a inferência seletiva: usar modelos leves para filtrar filmagem e chamar o VLM só quando a análise mais funda é necessária. Isso libera capacidade de GPU para outros streams ou tarefas e pode reduzir o custo de processamento, mas o ganho depende dos seus modelos e da carga de trabalho. Não existe percentual garantido, existe a conta que você mede, que é exatamente o que o projeto 5 ensina com o limiar de nota.

- VLLM e SGLang: atendedores de modelo listados entre as opções de runtime do post.
- Llama.cpp: o runtime que faz o Nemotron 3.5 Bolt caber na placa nos projetos 3 e 4.
- TensorRT Edge-LLM: O backend do Cosmos3-Edge no projeto 1, compilado na revisão pinada 0.10.0.
- O que medir quando dois modelos convivem: Latência de resposta do painel e comportamento da GPU sob a carga real, não sob a demo.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## O que cada projeto exige antes de começar

A maior parte do tempo perdido em projeto de borda vai para o controle de versões. As linhas abaixo são os requisitos declarados por projeto, copiados das instruções, e eles não são intercambiáveis, JetPack 7.2.1 com L4T 39.2.1 vale para um caminho e JetPack 7.2 vale para outro.

Some a isso o que é de infraestrutura e não de software: acesso SSH verificado na placa certa, rede local confiável entre a placa e o navegador, e, num dos projetos, credencial de catálogo. Cada item mal resolvido aqui aparece adiante como um erro confuso em etapa de compilação.

- Projeto 1: Orin Nano Super developer kit de 8 GB com fonte e instalação que inicie em JetPack 7.2.1 / L4T 39.2.1, cartão SD de 64 GB ou maior, acesso SSH, internet para instalar e cabo de rede no primeiro acesso. O computador de setup precisa de Git, Bash, SSH, SCP e tar, e não precisa de CUDA, TensorRT nem GPU.
- Projeto 2: AGX Thor para controle, percepção e inferência do GR00T, mais uma workstation RTX rodando o Isaac Sim, com o mesmo commit do repositório nos dois hosts e o guia de dois hosts seguido até o passo 4. O Isaac Sim usa a configuração pinada 6.0.0-dev2.
- Projeto 3: JetPack 7.2 e um Reachy Mini, Lite conectado por USB, ou a versão sem fio na mesma rede. Caminhos de modelo e conexão do robô entram no .env.
- Projeto 4: O Jetson, o MicroDuck, um gamepad para a ativação inicial e uma rede local compartilhada entre eles.
- Projeto 5: JetPack 7.2 / Jetson Linux 39.2, acesso ao NGC para os containers e os pesos do Cosmos, Docker Compose e NVIDIA Container Toolkit.
- Atalhos que a NVIDIA mantém abertos: O Jetson AI Lab, com tutoriais e exemplos para reproduzir uma baseline, e o Jetson Agent Skills, que ajuda agentes de codificação com setup, escolha de runtime, ajuste de memória e benchmarking.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Cuidados

Há uma linha que atravessa os dois posts e vale mais do que qualquer número: onde acaba o que foi demonstrado e onde começa a sua responsabilidade. A NVIDIA é explícita sobre isso em três lugares, o escopo do treino em simulador, a ausência de certificação na fábrica simulada e o aviso de que o resumo automático da página pode estar errado. Nenhum projeto do pacote é produto certificado, e a referência existe para ser adaptada.

Separe também o que é fato medido do que é recomendação de projeto. Os números de quadro por segundo, RAM, latência e preço vêm das medições da própria demo, num aparelho de referência; as faixas de versão e os limiares vêm das instruções. E a parte de instalar o comportamento aprendido num hardware específico está fora do escopo do post.

- Escopo do treino em simulador: O blog trata de ensinar robôs como o MicroDuck a andar em simulação.
- Sim para real não é gratuito: Mesmo com o modelo calibrado, sensor, contato com o chão e tempo de controle mudam no robô de verdade, e cada robô diferente exige adaptar de novo o comportamento aprendido. O post diz que o fluxo estabelece a base para a implantação física, onde diferenças entre simulação e mundo real pedem refinamento adicional.
- Segurança funcional: A referência de simulação do projeto 2 não fornece functional safety certificada. Ela serve para orquestrar e estudar missão, não para operar gente junto do braço.
- Demonstrações e política treinada são por sua conta no projeto 2: o repositório fornece ferramentas e receitas de treinamento, e o comportamento aprendido você traz.
- Tempo de first build: No projeto 1, a primeira compilação no aparelho leva mais de uma hora, e não há imagens de runtime pré-compiladas nem motores prontos. Reserve a janela antes de começar.
- Cartão e espaço: O cartão de 64 GB ou maior é recomendado para a compilação a partir do código-fonte, e o setup checa espaço disponível para dependências e arquivos intermediários. Um cartão menor falha no meio, não no começo.
- Certificado local: O painel usa HTTPS com certificado do próprio Jetson, o navegador vai avisar antes de abrir, e a checagem que você deve fazer é se o endereço pertence mesmo à sua placa.
- Modelo remoto escondido: No projeto 2, o modelo de conversa usa um endereço de API separado e pode rodar remotamente, então a afirmação de que tudo é local vale peça por peça, nunca para a montagem inteira.
- GPU compartilhada: Os modelos dividem a capacidade da GPU e precisam de agendamento, e um modelo que cabe sozinho pode competir com o resto da aplicação.
- Promessa de custo: A inferência seletiva pode reduzir o custo de processamento dependendo dos seus modelos e da sua carga de trabalho. O ganho não está garantido no papel.
- Métrica antes de escala: No projeto 5, meça eventos perdidos, falsos alertas e latência de revisão antes de adicionar streams, e compare os alertas com vídeo rotulado em vez de julgar o pipeline só pelas explicações que o modelo escreve.
- Revisão humana é parte do circuito: No projeto 2, inspecione planejamento, execução de movimento e verificação de resultado separadamente, e use o diário da missão e o simulador para manter visível a comparação entre o que foi pedido e o que aconteceu.
- Licença: O código da aplicação do projeto 1 está sob Apache-2.0, os arquivos copiados da Pollen Robotics mantêm a própria licença Apache-2.0 e aviso, e o Flite segue termos permissivos da CMU e específicos de componente. Pesos de modelo, motores e demais dependências têm termos próprios e não estão cobertos por esse aviso, e o arquivo NOTICE registra a atribuição de terceiros e de mídia.
- Contradição de resumo automático: O resumo gerado por IA na página do post fala em quatro projetos, enquanto o corpo do mesmo post percorre cinco. Os dois posts também carregam o aviso de que conteúdo gerado por IA pode resumir informações de forma incompleta, e que informação importante deve ser verificada.
- Detalhes que não aparecem na imagem: No fluxo do Microduck, dimensões e superfícies ocultas que não dá para estabelecer a partir das imagens são registradas como suposições de modelagem, e o inventário marca onde objetos estão cortados ou obscurecidos. Recortar objetos de uma imagem de conceito maior pode gerar referências pequenas e de baixa resolução.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Glossário

- Borda (edge): Rodar o modelo no aparelho perto do sensor, em vez de mandar o dado para um servidor distante.
- Jetson: Linha de placas compactas da NVIDIA para IA na borda, com GPU de Tensor Cores, CPUs Arm e interfaces de câmera e sensor.
- JetPack: O pacote de software do Jetson, que traz CUDA, TensorRT e as APIs de câmera e multimídia. L4T, ou Jetson Linux, é a camada de sistema que vai junto.
- Runtime de inferência: O programa que carrega o modelo e atende às requisições. No pacote aparecem vLLM, SGLang, llama.cpp e TensorRT Edge-LLM.
- Motor (engine): O artefato compilado e otimizado do modelo para uma GPU e uma versão de TensorRT específicos. Trocar de versão pede reconstruir.
- Quantização e NVFP4: Representação dos pesos em menos bits para caber em pouca memória e responder mais rápido. NVFP4 é um formato compacto de pesos, usado pelo modelo de percepção do projeto 2.
- TTFT: Tempo até o primeiro pedaço da resposta, em milissegundos; diz quanto o usuário espera para ver algo começar.
- VLM e LLM: Modelo visão-linguagem combina imagem ou vídeo com texto; modelo de linguagem trabalha texto e conversa, raciocínio e uso de ferramentas.
- WFM, WAM e VLA: Modelos de fundação de mundo, de ação de mundo e de visão-linguagem-ação, usados para gerar mundo e prever a ação seguinte do robô.
- Política: A função treinada que decide a ação do robô a cada instante. Uma política precisa ser adaptada ao robô alvo.
- Estado do robô: O que o corpo dele sente a cada instante durante o movimento, como juntas e orientação, usado como entrada junto da profundidade da câmera.
- Elo, junta e atuador: Corpo conectado, restrição de movimento relativo e peça que gera movimento. São como o robô existe dentro da simulação.
- OpenUSD: Formato de cena 3D; a SimReady Central Library distribui mais de 2.000 ativos nesse formato, prontos para simulação e sem portão de acesso.
- Sim para real: A transferência do comportamento aprendido no simulador para o robô físico, etapa que expõe diferença de sensor, de contato com o chão e de tempo de controle.
- ROS 2: O middleware de robótica por onde o PGFR Spine despacha os comandos.
- RAG, NIM e MCP: geração aumentada por recuperação, microsserviços de inferência da NVIDIA e Model Context Protocol.
- NGC: O catálogo da NVIDIA de containers e pesos de modelo; alguns projetos exigem acesso a ele.
- PGFR Spine: O componente da referência de fábrica que confere a política de ação, envia o comando e registra o resultado.
- Inferência seletiva: Usar um modelo barato para decidir quando chamar um modelo caro, economizando GPU.
- Bastão de jogo (gamepad): O periférico que a ativação inicial do MicroDuck exige, só na primeira vez.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Para onde ir depois

O próximo passo não é ler mais: É fazer uma das três coisas abaixo nesta ordem. Primeiro escolher um projeto, depois rodar a baseline exatamente como está documentada, por fim medir as mesmas imagens e prompts antes de mudar qualquer coisa, que é o método que o próprio pacote usa.

- Reproduza o projeto 1 na sua placa a partir do repositório da demo, na branch feat/live-vision-cosmos-demo: https://github.com/NVIDIA-AI-IOT/live-vision-cosmos-demo.
- Rode o caminho de alerta com modelo de decisão no projeto 5, na branch examples/decision-model-alerts do repositório do blueprint de vídeo: https://github.com/hmoustafanvidia/video-search-and-summarization.
- Leia os dois posts do NVIDIA Technical Blog que sustentam a apostila, o dos cinco projetos (https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/) e o do treino do Microduck em simulação (https://developer.nvidia.com/blog/using-ai-agents-to-teach-robots-like-microduck-to-walk-in-simulation/).
- Compare os atendedores de modelo que o pacote usa: llama.cpp (https://github.com/ggml-org/llama.cpp), vLLM (https://github.com/vllm-project/vllm), SGLang (https://github.com/sgl-project/sglang) e o TensorRT-Edge-LLM (https://github.com/NVIDIA/TensorRT-Edge-LLM).
- Para treinar política de robô, comece pelo Isaac Lab (https://github.com/isaac-sim/IsaacLab) e pelas páginas de documentação que o post do Microduck indica, incluindo o Isaac Lab Learning Path, o ambiente de exemplo do Microduck, o tutorial sim-to-real no Hugging Face e o modelo Cosmos3-Edge em https://huggingface.co/nvidia/Cosmos3-Edge.
- Peça acesso ao NGC e monte o catálogo de containers e pesos que você vai precisar: https://catalog.ngc.nvidia.com/.
- Percorra os tutoriais do Jetson AI Lab para reproduzir uma baseline antes de projetar a sua interface: https://www.jetson-ai-lab.com/, incluindo o assistente de Reachy Mini na placa, que é o caminho mais curto para o projeto 3.
- Pratique por uma semana: Dia de legenda com imagem fixa, dia de legenda ao vivo, dia de comparação de prompts nas mesmas imagens, dia de medida de latência, dia de teste do endpoint de conversa, dia de tentativa de dois modelos na mesma placa e dia de escrita da sua medição de eventos perdidos e falsos alertas.

Fonte: <https://developer.nvidia.com/blog/build-your-next-ai-project-using-open-models-on-nvidia-jetson/>

## Além do vídeo

- A demo original do projeto 1 foi apresentada numa livestream em 30 de setembro de 2026 às 9h da manhã no horário do Pacífico, com uma demonstração de acompanhamento em 2 de outubro.
- O post do pacote anuncia uma livestream com membros da comunidade Jetson sobre aplicações de physical AI com modelos abertos.
- O repositório do projeto 1 tem guia próprio de solução de problemas cobrindo permissão de câmera, recuperação de setup e falha de legenda, além de guias para preparar o cartão JetPack num Mac e para checagens de primeiro boot.
- Existe um caminho opcional de exportação num host Linux e um guia de reconstrução de engine no repositório do projeto 1, detalhados no guia de instalação a partir do código-fonte.
- O pacote de handoff do fluxo do Microduck reúne o plano do projeto, a pesquisa e os links de fonte do robô, a imagem de conceito, o inventário de ativos, os recortes de referência e as instruções para as etapas seguintes.
- A biblioteca de referência listada no post do Microduck inclui o Isaac Lab Learning Path, o ambiente de exemplo do Microduck no Isaac Lab e o demo de Microduck andando com atuadores BAM nativos.
- O blueprint VSS tem demo público em build.nvidia.com e documentação versionada em docs.nvidia.com/vss/latest, além de release no repositório oficial.
- A instalação do Reachy Mini no projeto 1 não exige instalar Home Assistant.
- O post do pacote está marcado como Intermediate Technical e Tutorial; o post do Microduck está marcado com a tag GTC Berlin 2026.
- No fluxo do Microduck, o plano também nasce de uma revisão local do repositório e da documentação do robô, que identifica capacidades, recursos para as etapas seguintes e detalhes que ainda pedem verificação.
