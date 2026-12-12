# DeepSeek V4 Flash roda com 16 GB de RAM no seu PC

_2026-12-12 · tutorial_

Esta apostila ensina a instalar o Colibri, um motor de código aberto que roda modelos grandes de mistura de experts no seu próprio computador, sem servidor. Você vai ver como o Colibri divide o modelo entre RAM, placa de vídeo e disco, e por que isso permite rodar modelos que não cabem inteiros na memória. Depois, aprende a rodar o setup, listar os modelos que cabem na sua máquina, trocar o modelo recomendado, forçar Vulkan quando a compilação para a placa falhar e conferir o servidor. No fim, você abre o chat no navegador e confirma que a resposta é gerada na sua máquina.

## O que você terá no fim

No fim deste passo a passo, você terá um chat aberto no navegador, em http://127.0.0.1:8000/, respondendo com um modelo que roda na sua própria máquina. A resposta aparece palavra por palavra, gerada localmente, sem depender de uma API de nuvem.

Ao final, o setup também imprime endereços de API no formato que outras ferramentas de IA já usam. Assim, o modelo local pode ser usado por outros programas, não só pelo chat. O caminho serve para quem quer testar modelo grande sem pagar servidor e para quem tem um PC com Windows, Linux ou macOS.

Fonte: <https://github.com/JustVugg/colibri>

## Como isso funciona

Um modelo de mistura de experts (MoE) é formado por muitos especialistas menores, os experts. Ele tem centenas de bilhões de parâmetros, mas, a cada token, usa só uma pequena parte deles. O GLM-5.2, por exemplo, tem 744 bilhões de parâmetros e usa cerca de 40 bilhões por token. Só cerca de 11 GB desses pesos mudam de um token para o outro, que são os experts roteados.

O Colibri aproveita essa diferença. A parte densa do modelo, como a atenção, os experts compartilhados e os embeddings, fica na RAM. Os experts roteados ficam no disco e são lidos quando o roteador pede. Um cache aprende quais experts o seu uso repete, e esses ficam mais perto do processador. Uma placa de vídeo, quando existe, guarda os experts mais usados e as camadas densas.

Para o leitor, o que muda é a velocidade, não a resposta. Onde cada peso fica decide quão rápido a resposta sai. Mas o Colibri não troca os pesos nem as decisões do roteador para ganhar espaço, então o modelo continua sendo o mesmo. A contrapartida é a ida e volta ao disco: quando um expert frio é pedido, a geração espera essa leitura, e isso aparece na velocidade.

Fonte: <https://github.com/JustVugg/colibri>

## Quais modelos rodam

O Colibri roda treze motores hoje. Dez são de modelos de linguagem, entre eles GLM-5.2/5.3, GLM-5.3-Flash, Inkling, Kimi K3 e K3.1 Pro, DeepSeek V4 Flash, DeepSeek V4.1 Flash, MiMo-V2.6 Flash e Pro, Qwen3.8-Flash-Next, Qwen3.6 e OLMoE. Há também um gerador de imagens, o Qwen-Image-2.1, e dois modelos de decisão, o Laya e o GLiNER2.5-Decide.

Cada modelo pede uma quantidade mínima de RAM e tem um tamanho de download. A tabela com essas informações, por máquina, está na seção Which model for my machine do repositório oficial. O comando --list, que você verá mais adiante, mostra a mesma análise contra a sua máquina.

Fonte: <https://github.com/JustVugg/colibri>

## Antes de começar

Você precisa de um computador com pelo menos 8 GB de RAM. Com 16 GB ou mais, a experiência é melhor. Reserve 22 GB livres no disco para o menor modelo, e tenha conexão com a internet. Placa de vídeo é opcional: sem ela, o Colibri roda na CPU.

No Windows, a preparação é mínima. Na página do repositório, clique em Code e depois em Download ZIP, e descompacte o arquivo. Dê dois cliques em START-HERE.bat dentro da pasta. Se o Python não estiver instalado, o próprio arquivo oferece instalá-lo para você.

No Linux e no macOS, instale antes as ferramentas do sistema. Os blocos com os comandos estão nas duas seções seguintes. Use o gerenciador de pacotes da sua distribuição se ela não for Ubuntu ou Debian, porque os pacotes têm outros nomes em cada uma.

Fonte: <https://github.com/JustVugg/colibri>

## Preparar o Linux

No Ubuntu e no Debian, instale o Git, o Python e o kit básico de compilação com o comando abaixo. Ele prepara o sistema para clonar o projeto e compilar o motor quando houver um compilador disponível.

```
sudo apt install git python3 build-essential
```

Fonte: <https://github.com/JustVugg/colibri>

## Preparar o macOS

No macOS, use o Homebrew (https://brew.sh). O primeiro comando instala as ferramentas de linha de comando da Apple, que incluem o compilador. O segundo instala a biblioteca de OpenMP, o Git e o Python.

```
xcode-select --install
brew install libomp git python
```

Fonte: <https://github.com/JustVugg/colibri>

## Passo a passo: instalar e abrir o chat

![Cinco etapas: clonar o projeto, rodar o script, medir a máquina, escolher o modelo e abrir](figuras/07-passo-a-passo-instalar-e-abrir-o-chat.png)

_Cinco etapas: clonar o projeto, rodar o script, medir a máquina, escolher o modelo e abrir_

1. Clone o repositório e entre na pasta, usando o comando da seção seguinte. Resultado: a pasta colibri existe e você está dentro dela.
2. Rode ./start-here.sh no Linux ou no macOS, ou dê dois cliques em START-HERE.bat no Windows. Resultado: o setup começa a olhar a sua máquina.
3. Espere o setup olhar RAM, disco, processador e placas de vídeo. Resultado: ele mostra as informações da máquina antes de sugerir um modelo.
4. Aceite a recomendação com Enter ou escolha outro modelo no menu. Resultado: a recomendação é o modelo mais capaz que gera resposta fluida na sua máquina, e o menu mostra a estimativa de velocidade de cada opção.
5. Espere o motor ser preparado. Ele é compilado para a sua máquina quando há compilador, ou baixado já pronto, que roda na CPU e, em Linux e Windows x86-64, também em GPU Vulkan. Resultado: o setup avisa qual caminho usou.
6. Espere o download do modelo, com progresso. Se parar, rode o mesmo comando de novo: ele continua de onde parou. Resultado: o modelo fica no disco.
7. Espere o Colibri iniciar. Resultado: o chat abre no navegador e o setup imprime os endereços das APIs.

Fonte: <https://github.com/JustVugg/colibri>

## Comando de instalação

Este bloco clona o projeto, entra na pasta e inicia o setup. O script de início não é só um instalador: ele mede a sua máquina, escolhe o modelo que roda melhor nela, compila o motor, baixa o modelo e abre o chat.

No Windows, use o arquivo START-HERE.bat, como descrito na seção anterior. Nos próximos usos, rode o mesmo script de novo: o Colibri sobe direto, sem download e sem compilação.

```
git clone https://github.com/JustVugg/colibri
cd colibri
./start-here.sh
```

Fonte: <https://github.com/JustVugg/colibri>

## O que aparece quando o setup termina

Ao terminar, o setup imprime o bloco abaixo. Ele mostra o endereço do chat no navegador e as duas URLs de API que outros programas podem usar. Para parar o Colibri, use Ctrl+C nesta janela ou feche a janela.

```
Starting colibri
  Browser:             http://127.0.0.1:8000/
  OpenAI base URL:     http://127.0.0.1:8000/v1
  Anthropic base URL:  http://127.0.0.1:8000
  stop: press Ctrl+C here (or close this window)
```

Fonte: <https://github.com/JustVugg/colibri>

## Passo 2: listar os modelos que cabem

1. Rode o comando de listagem na pasta colibri. Resultado: o setup mostra todos os modelos avaliados contra a sua máquina.
2. Leia a coluna de estimativa de velocidade de cada modelo. Resultado: você vê a velocidade esperada no lugar onde o modelo rodaria, seja tudo na placa, metade na placa e metade na RAM, tudo na RAM ou lendo do disco na hora.
3. Leia o motivo dos modelos que não cabem. Resultado: a lista explica por que um modelo ficou de fora, como falta de RAM ou de disco.

```
./start-here.sh --list
```

Fonte: <https://github.com/JustVugg/colibri>

## Passo 3: trocar o modelo recomendado

A recomendação padrão é o modelo mais capaz que gera resposta fluida na sua máquina, mas nem sempre é a melhor escolha para você. Se a RAM for menor, desça um degrau e ganhe velocidade. Se sobrar memória, suba um degrau e tenha respostas melhores.

Para trocar, rode o script com a opção --reconfigure, depois de ./start-here.sh, na pasta colibri. Esse é também o caminho para comparar um modelo de código ou de imagem.

1. Rode o script com a opção --reconfigure. Resultado: o setup pergunta de novo qual modelo instalar.
2. Compare as opções pela estimativa de velocidade que aparece na frente de cada uma. Resultado: você escolhe sabendo a velocidade esperada.
3. Confirme a escolha e espere o download, se o modelo ainda não estiver no disco. Resultado: o modelo escolhido fica pronto para o chat.

Fonte: <https://github.com/JustVugg/colibri>

## Passo 4: forçar Vulkan quando a GPU falhar

![Se a compilação para CUDA falhar, o setup oferece Vulkan como alternativa.](figuras/12-passo-4-forcar-vulkan-quando-a-gpu-falha.png)

_Se a compilação para CUDA falhar, o setup oferece Vulkan como alternativa._

Com placa NVIDIA no Linux e o kit CUDA instalado, o instalador tenta compilar para CUDA, o caminho direto até a placa. Se o kit não conversar mais com a sua GPU, a compilação quebra com a mensagem de arquitetura não suportada. Nesse caso, o setup avisa o motivo e oferece Vulkan, a camada gráfica que funciona em placa de qualquer fabricante.

Forçar Vulkan recompila o motor e não baixa o modelo de novo. Se preferir ficar na CPU, use a opção --no-gpu, que equivale a --backend cpu.

1. Rode o comando com --backend vulkan. Resultado: o motor é recompilado para Vulkan.
2. Espere o serviço subir. Resultado: o modelo volta a responder sem novo download.

```
./start-here.sh --backend vulkan
```

Fonte: <https://github.com/JustVugg/colibri>

## Passo 5: conferir o status do servidor

Depois do primeiro uso, o Colibri roda como um servidor local, e não some junto com a janela do terminal. O comando de status mostra o que está instalado e se o servidor está de pé. O comando de parada derruba o servidor quando a máquina for descansar.

No Windows, os comandos são c\coli.cmd status e c\coli.cmd stop.

1. Rode c/coli status. Resultado: a saída lista os componentes instalados e o estado de cada um, incluindo o servidor.
2. Se quiser parar o servidor, rode c/coli stop. Resultado: o servidor deixa de responder até você iniciá-lo de novo.

```
c/coli status
c/coli stop
```

Fonte: <https://github.com/JustVugg/colibri>

## Exemplo completo

Imagine que você tem um PC com Linux, 16 GB de RAM e uma placa NVIDIA. Você clona o projeto e roda ./start-here.sh. O setup mede a máquina e sugere o modelo mais capaz que gera resposta fluida nela. Você acha a recomendação boa, mas quer ver as alternativas antes de aceitar. Então roda ./start-here.sh --list e compara a estimativa de velocidade de cada modelo.

Depois de escolher, o setup compila o motor. Se a compilação para CUDA falhar com a mensagem de arquitetura não suportada, você roda ./start-here.sh --backend vulkan e a compilação passa a usar Vulkan, sem baixar o modelo de novo. Quando o chat abre, você escreve uma pergunta curta em http://127.0.0.1:8000/ e vê a resposta surgir na sua máquina. Por fim, c/coli status confirma que o servidor está de pé.

Fonte: <https://github.com/JustVugg/colibri>

## Teste de pronto

Confirme que o Colibri está funcionando antes de dar o caminho como concluído. Cada item abaixo é uma verificação que você faz na sua máquina.

- [ ] O chat abre no navegador no endereço http://127.0.0.1:8000/.
- [ ] Uma pergunta curta entra no chat e a resposta aparece sendo gerada, palavra por palavra.
- [ ] O comando c/coli status mostra o que está instalado e o estado do servidor.
- [ ] Se o servidor não subir, rode o script de início de novo: ele levanta direto, sem download e sem compilar.

```
http://127.0.0.1:8000/
```

Fonte: <https://github.com/JustVugg/colibri>

## Erros comuns e cuidados

Os erros abaixo aparecem com mais frequência. Antes de culpar a máquina, confira a mensagem que apareceu e a ação indicada.

- Download interrompido: rode o mesmo comando de novo. Ele retoma a partir dos bytes que já estão no disco, sem começar do zero.
- Mensagem to use the GPU through ..., first run: <command>: rode o comando que a mensagem indica e depois o setup de novo. Ele recompila para a GPU e não baixa o modelo outra vez.
- Falha de compilação, por exemplo Unsupported gpu architecture: o setup confere o kit contra a placa antes de compilar e escolhe Vulkan sozinho, dizendo o motivo. Se a compilação ainda falhar, ele oferece o próximo caminho, primeiro Vulkan e depois a CPU. Você pode forçar Vulkan ou ficar na CPU com --no-gpu.
- Mensagem needs N GB free for the download: use a opção --dir apontando para uma pasta em um disco com mais espaço. O padrão é ~/colibri-models.
- No WSL, mantenha a pasta dos modelos no disco Linux, que é o padrão. Quando ela fica em /mnt/c, o acesso é muitas vezes mais lento.
- Você atualizou o projeto com git pull: rode ./start-here.sh de novo. Ele recompila o motor se as fontes mudaram e depois sobe o Colibri.
- Outro erro: abra uma issue em https://github.com/JustVugg/colibri/issues com as últimas linhas que o setup imprimiu.
- Velocidade: 20 tokens por segundo ou mais é o patamar que o instalador usa para dizer que a resposta é fluida. Números abaixo disso não impedem o uso, mas a conversa fica lenta.

Fonte: <https://github.com/JustVugg/colibri>

## Glossário

- Mistura de experts (MoE): modelo formado por muitos especialistas menores, em que só alguns trabalham em cada token.
- Expert: cada bloco especializado do modelo. O Colibri lê os experts sob demanda.
- Roteador (router): parte do modelo que decide quais experts entram em cada token.
- Token: pedaço de texto que o modelo processa e gera de cada vez.
- Tok/s: tokens por segundo, a velocidade com que a resposta aparece.
- Parâmetro: número que o modelo aprendeu. Em 744B, são 744 bilhões.
- RAM: memória rápida do computador, onde o Colibri guarda a parte sempre em uso.
- SSD ou NVMe: disco de estado sólido, de onde são lidos os experts menos usados.
- GPU ou placa de vídeo: processador gráfico, que pode guardar os experts mais usados.
- CUDA: tecnologia de compilação para placas NVIDIA no Linux.
- Vulkan: camada gráfica que funciona em placas de vários fabricantes.
- Largura de banda: quantidade de dados que a memória ou a placa move por segundo. Define o limite de velocidade.
- API: endereço pelo qual outro programa pede respostas ao modelo.
- GGUF: formato de arquivo de modelo já publicado, que o Colibri lê como está.

Fonte: <https://github.com/JustVugg/colibri>

## Plano de 7 dias

Divida o caminho em uma etapa por dia. Cada dia usa só os passos já descritos nesta apostila.

- Dia 1: clonar o repositório e rodar ./start-here.sh, ou START-HERE.bat no Windows, até o chat abrir.
- Dia 2: rodar ./start-here.sh --list e ler o motivo de cada modelo que não cabe.
- Dia 3: escolher outro modelo com a opção --reconfigure e comparar a estimativa de velocidade.
- Dia 4: se a compilação para a placa falhar, forçar Vulkan com ./start-here.sh --backend vulkan. Sem placa, siga com a CPU.
- Dia 5: rodar c/coli status e conferir o estado do servidor. Rodar c/coli stop para parar.
- Dia 6: abrir http://127.0.0.1:8000/ e fazer perguntas curtas, observando a velocidade.
- Dia 7: rodar ./start-here.sh de novo e confirmar que o Colibri sobe direto, sem baixar nem compilar.

Fonte: <https://github.com/JustVugg/colibri>

## Para onde ir depois

- Leia o guia de início no repositório oficial, em docs/quickstart.md, para ver cada passo em cada plataforma.
- Se usa um assistente de IA para programar, leia docs/AI_SETUP.md. Ele mostra como o assistente faz a instalação com comandos e resultados legíveis por máquina.
- Para ferramentas com o protocolo Model Context Protocol, leia docs/MCP_SERVER.md e use o servidor MCP do coli.
- Acompanhe o site oficial em https://justvugg.github.io/colibri e as versões em https://github.com/JustVugg/colibri/releases.

Fonte: <https://github.com/JustVugg/colibri>

## Além do vídeo

- A tabela completa de modelos por máquina, com RAM, GPU e velocidades medidas, está na seção Which model for my machine do repositório.
- Os nomes das medições de velocidade por máquina, como as letras A, C e D, dependem da lista de máquinas do repositório, e os números não devem ser comparados entre máquinas diferentes.
- Os caminhos de instalação manual, com versão pré-compilada ou compilação a partir do código-fonte, estão na seção Install by hand do repositório.
- O servidor de API do Colibri tem os endereços OpenAI base URL e Anthropic base URL, detalhados na documentação do projeto.
