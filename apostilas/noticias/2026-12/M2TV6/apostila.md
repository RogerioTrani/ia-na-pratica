# Você interrompe no meio da tarefa e o LLaDA3.0-Live continua

_2026-12-30 · noticia_

O LLaDA3.0-Live, modelo de voz aberto da Inclusion AI (Ant Group), escuta enquanto fala: você interrompe, corrige o pedido por voz e a tarefa em andamento continua. Esta apostila explica o caminho interno do áudio (Thinker e Talker), o que cada número dos testes significa e onde estão os limites, como o suporte nomeado apenas para chinês e inglês. Depois de ler, você consegue subir a demo web em uma GPU, interromper o assistente no meio da fala, reproduzir uma gravação, sintetizar voz só com o Talker e servir o agente Agent-Venus para delegar tarefas. Também fica claro o que é medição dos autores, o que é reivindicação e o que conferir antes de instalar.

## Como usar esta lista

Esta apostila percorre as quatro novidades do LLaDA3.0-Live, na ordem em que fazem sentido para aprender: o modelo de fala full-duplex da Inclusion AI, o caminho interno com Thinker de 7,9B e Talker, as medições de conversa e o teste de delegação, e o código aberto no GitHub da inclusionAI. O que há em comum entre os quatro pontos: tudo parte do mesmo lançamento aberto, com relatório técnico no arXiv (2612.44721) e código publicado, e tudo pode ser experimentado hoje a partir do repositório oficial.

Serve para quem usa ou constrói assistentes de voz e agentes de trabalho e quer entender o que muda quando a conversa deixa de exigir silêncio: em vez de esperar a voz do assistente acabar para falar, você corrige o pedido no meio da tarefa. Cada seção explica o conceito, mostra o número com o recorte dele e, quando existe, traz o comando pronto para copiar.

1. Por onde começar, passo 1: Leia as seções do modelo full-duplex, da arquitetura e dos números para entender o que foi anunciado e o que cada medição significa; ao fim você saberá distinguir o que é resultado de teste e o que é reivindicação dos autores.
2. Se o objetivo é experimentar logo, vá às seções 'Antes de começar' e 'Passo a passo: a demo web em uma GPU' e siga os comandos; o resultado esperado é uma chamada de voz rodando na sua máquina, com interrupção funcionando.
3. Se o interesse é delegar trabalho a um agente, leia as seções do Agent-Venus, do teste no macOS e do servidor vLLM; o resultado esperado é saber como a conversa anda separada da execução e como conferir o serviço antes de usar.
4. Antes de instalar qualquer coisa, leia a seção 'Cuidados'; o resultado esperado é conhecer os limites de idioma, a origem dos números e os requisitos de hardware e revisão de checkpoint.

## Modelo de fala full-duplex da Inclusion AI

A Inclusion AI, time de pesquisa do Ant Group, publicou o LLaDA3.0-Live, um modelo de fala full-duplex speech-to-speech de código aberto. O relatório técnico é o arXiv 2612.44721, com 38 autores: a primeira versão saiu em 28 de dezembro de 2026 e a versão v2 em 29 de dezembro de 2026. Na página de papers do Hugging Face, o trabalho foi o número 1 do dia. O código está publicado no GitHub da organização inclusionAI, pelas equipes Inclusion AI, AntAfu e Venus Team, do Ant Group.

Full-duplex quer dizer que os dois lados da conversa andam juntos. Num assistente comum, o canal é meio a meio: você espera a voz dele acabar para responder, como num walkie-talkie. Aqui o modelo ouve enquanto ainda está falando, como numa ligação telefônica em que os dois lados podem se ouvir ao mesmo tempo. Por isso ele aceita uma pausa, um 'am-ham' de concordância (o chamado backchannel) e uma interrupção que muda a rota no meio da frase, sem tratar isso como erro.

O relatório descreve o mecanismo: Percepção, geração e delegação ficam alinhadas numa linha do tempo causal única. Em linguagem simples, o modelo mantém uma ordem temporal compartilhada entre o que ouve, o que fala e o que manda executar, e é isso que permite decidir, a cada instante, se continua falando, se para ou se incorpora o que você acabou de dizer. Na prática, um agente pode estar procurando algo em segundo plano e você corrige o pedido por voz sem apagar o que já começou.

- Tecnologia: Modelo speech-to-speech full-duplex de código aberto, com codificador de áudio em fluxo, backbone de linguagem Thinker e decodificador de áudio Talker; o repositório nomeia chinês e inglês como os idiomas do full-duplex.
- Como começar: Abra o repositório oficial github.com/inclusionAI/LLaDA3.0-Live, leia o README e siga o caminho da demo web em uma GPU, descrito nas seções de passo a passo desta apostila.

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Thinker 7,9B MoE com 1,3B ativos

![Do bloco de 400 ms ao Thinker: o codificador em fluxo gera cinco embeddings.](figuras/03-thinker-7-9b-moe-com-1-3b-ativos.png)

_Do bloco de 400 ms ao Thinker: o codificador em fluxo gera cinco embeddings._

O caminho do áudio explica a velocidade do sistema. Primeiro, um codificador em fluxo converte cada bloco de 400 ms de áudio mono de 16 kHz em cinco embeddings (representações numéricas do som). Esses embeddings entram no Thinker, um backbone de linguagem mixture-of-experts de 7,9B parâmetros que ativa 1,3B por token. MoE quer dizer que o modelo é dividido em vários submódulos especialistas e só uma fração deles trabalha a cada token: isso dá capacidade de um modelo grande com custo de cálculo de um modelo menor.

O Thinker gera o texto da resposta e os eventos de controle. Depois o Talker, o decodificador de áudio em fluxo, converte esse texto em quadros de áudio de 80 ms e transmite a 24 kHz. Repare que não é som puro de ponta a ponta: o áudio passa pela escrita antes de voltar a ser som, e é aí que mora o controle fino. O Talker produz o primeiro quadro de áudio cerca de 10 ms depois que a síntese começa, um intervalo que praticamente desaparece antes de você perceber silêncio.

Por passar pelo texto, o Talker oferece controle granular sobre altura da voz, velocidade de fala, volume, emoção, dialeto e sons não verbais. Em paralelo, o runtime encaminha pedidos de tarefa validados para um agente externo: é a porta de entrada da delegação, explicada adiante. Guarde a distinção: os cerca de 10 ms são só do primeiro quadro do Talker a partir do início da síntese, não do tempo total de resposta de uma conversa.

- Tecnologia: Codificador em fluxo (blocos de 400 ms de áudio mono de 16 kHz, cinco embeddings por bloco), Thinker MoE de 7,9B com 1,3B ativos por token e Talker com quadros de 80 ms e saída de 24 kHz.
- Como começar: A arquitetura está documentada no README do repositório, com figuras do caminho Thinker–Talker, da verificação de rascunhos e de uma consulta de clima durante a conversa; os códigos do Thinker e do Talker ficam em hf/llada_live_thinker/modeling_llada_live.py e hf/llada_live_tts/modeling_talker.py.

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Decodificação autoespeculativa e eficiência medida

Para ganhar tempo dentro do texto, o Thinker decodifica de um jeito diferente do habitual. Na decodificação autorregressiva comum, o modelo gera um token por passada forward (cada execução completa da rede). Na decodificação autoespeculativa do LLaDA3.0-Live, o mesmo backbone rascunha vários tokens de uma vez com difusão em blocos e depois confere cada um de forma autorregressiva. É especulação sem um segundo modelo: quem rascunha e quem verifica são a mesma rede, treinada com os dois objetivos juntos.

A variante autoespeculativa atingiu média de 2,63 tokens por passada forward, segundo o repositório. Isso significa mais texto gerado pelo mesmo número de execuções da rede. Mas atenção ao que o número não diz: o tempo de cada passada pode variar, então essa razão, sozinha, não prevê o ganho de velocidade de ponta a ponta. Tokens por passada é eficiência de cálculo, não promessa de latência.

O repositório traz outra medição de eficiência, num teste separado de perguntas e respostas faladas: ativar CUDA Graph (recurso que grava a sequência de operações da GPU para reexecutá-la com menos sobrecarga) elevou a vazão de 129,34 para 426,33 tokens de texto por segundo. O custo apareceu na cauda da latência: o tempo até o primeiro token de texto no percentil 95 subiu de 54,97 para 57,52 ms. Cada configuração rodou 360 requisições, sem SGLang. Ou seja, vazão muito maior com uma pequena piora no pior caso de espera pelo primeiro token: um trade-off típico de serving.

- Tecnologia: Objetivos autorregressivo e de difusão em blocos otimizados em conjunto num backbone compartilhado; média de 2,63 tokens por passada forward na variante autoespeculativa.
- Como começar: Na demo web, a decodificação autoespeculativa pode ser ligada acrescentando --mode self_spec ao comando de lançamento, como mostrado no passo a passo adiante.

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Nota 94,3 e o teste de delegação

As medições de conversa vêm de testes diferentes, e separá-las é essencial para não tirar conclusão errada. No índice de dinâmica de conversa da Artificial Analysis (Artificial Analysis Intelligence Index Conversational Dynamics), o LLaDA3.0-Live marcou 94,3 de 100. As latências de interrupção e retomada vêm de outro teste, o Full-Duplex-Bench v1.5: em média, o modelo parou de falar 600 ms depois que a interrupção começou e respondeu 990 ms depois que ela terminou. São médias de conversa de teste, não garantia para cada chamada.

Na delegação, o resultado é 53,0% de Pass @1 no Full-Duplex-Bench v3 com cada um dos três backends testados: Qwen3.5-9B, DeepSeek4.1-Flash e Ling3.2-Flash. Pass @1 mede aprovação na primeira tentativa; o recorte importante é que a nota se mantém trocando o motor de execução por baixo, o que sugere que a qualidade da delegação está no modelo de conversa, não num backend específico. As notas 94,3 e 53 ficam bem longe uma da outra porque medem coisas diferentes: dinâmica de conversa de um lado, conclusão de tarefas delegadas do outro.

O resumo escrito pelos próprios autores no arXiv afirma ainda que o modelo supera o GPT-Realtime-2 em qualidade de síntese de fala em streaming. Essa comparação é uma reivindicação dos autores, publicada no resumo do relatório técnico; trate-a como tal ao avaliar o sistema. Mesmo com ressalvas, o que foi publicado é um sistema completo, com 38 autores no arXiv e código no GitHub, não uma demonstração solta.

- 94,3 de 100: nota no índice de dinâmica de conversa da Artificial Analysis; mede a qualidade da dinâmica da conversa, não a execução de tarefas.
- 600 ms: tempo médio até parar de falar depois que a interrupção começa, medido no Full-Duplex-Bench v1.5.
- 990 ms: tempo médio até responder depois que a interrupção termina, no mesmo Full-Duplex-Bench v1.5.
- 0,73 s: tempo médio de troca de turno reportado na figura de benchmarks do repositório, ao lado dos 0,60 s de parada e 0,99 s de resposta pós-interrupção.
- 53,0% Pass @1: aprovação na primeira tentativa em tarefas delegadas no Full-Duplex-Bench v3, com cada um dos três backends (Qwen3.5-9B, DeepSeek4.1-Flash e Ling3.2-Flash).
- Cerca de 10 ms: Latência do primeiro quadro de áudio do Talker a partir do início da síntese; não é o tempo total de resposta da conversa.

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Delegação na prática: Agent-Venus

Delegar é a parte que mais serve para quem trabalha: a conversa anda separada da execução. O modelo de voz continua falando com você enquanto um agente busca ou mexe na máquina em segundo plano, e a informação volta integrada à conversa. O repositório do LLaDA3.0-Live mostra exatamente esse gesto: uma busca roda e você diz, em voz alta, para conferir sexta-feira no lugar do que pediu; a instrução entra na conversa e o serviço continua, sem tratar a ordem nova como engasgo.

O agente usado nas demonstrações é o Agent-Venus, do Venus Team do Ant Group: uma família de agentes multimodais mixture-of-experts para uso de ferramentas, arquivos, navegador e aplicativos de desktop, com suporte a seguimento de habilidades, código em terminal, busca agêntica e uso de computador. Os dois modelos publicados são o Agent-Venus-125BA6B (base Qwen3.8-Flash-Next, 125B parâmetros totais, 6B ativos) e o Agent-Venus-35BA3B (base Qwen4-35B-A3B, 35B totais, 3B ativos), com pesos no Hugging Face sob a organização inclusionAI.

Exemplo concreto do repositório: Na demonstração de preenchimento de formulário em inglês, a pessoa dita um peso de 80 kg e depois corrige para 85 kg enquanto o agente trabalha. Os dois sistemas rodam de forma assíncrona, e o agente atualiza o campo com a tarefa em andamento. É o mesmo princípio da busca corrigida por voz: a correção entra como parte da conversa, não como reinício.

Nas medições publicadas pelo time, o Agent-Venus-125BA6B ficou em primeiro lugar isolado em 17 de 20 benchmarks de capacidade e empatou com o 35BA3B em Skill-Use (76,3%). Na média não ponderada de 10 benchmarks de segurança comportamental do AI Safety Index, o 125BA6B marcou 85,6 e o 35BA3B marcou 81,6, ambos acima da melhor linha de base, 80,5. São resultados reportados pelos autores nos respectivos testes; o recorte de cada benchmark está no repositório.

- Tecnologia: Agentes MoE multimodais com uso de ferramentas, arquivos, navegador e desktop; o pareamento de voz usa LLaDA3.0-Live para a conversa full-duplex e Agent-Venus-35BA3B para o controle do desktop, rodando de forma assíncrona.
- Como começar: Leia o repositório github.com/inclusionAI/Agent-Venus, veja a demonstração de controle por voz anunciada em 28/12/2026 e siga a seção de serving com vLLM desta apostila para subir um dos modelos.

Fonte: <https://github.com/inclusionAI/Agent-Venus>

## Código aberto no GitHub da inclusionAI

Os dois registros usam o nome da organização inclusionAI: o código fica em github.com/inclusionAI/LLaDA3.0-Live e os pesos ficam no checkpoint oficial, publicado em huggingface.co/inclusionAI/LLaDA3.0-Live (há também espelho no ModelScope, em modelscope.cn/models/inclusionAI/LLaDA3.0-Live). O repositório traz pasta de exemplos prontos, cookbook, scripts, a pasta do Agent-Venus em examples/agent_venus, o guia de serving com SGLang e uma interface web que sobe em modo full-duplex. O código-fonte está sob a licença Apache 2.0.

Um detalhe que derruba a primeira tentativa de muita gente: o checkpoint traz dois modelos do Transformers, ambos da mesma revisão, e cada um carrega da sua pasta, a de thinker e a de talker. A raiz não expõe um carregador único. Ao carregar, use as duas pastas da mesma revisão do checkpoint; misturar revisões diferentes é fonte de erro silencioso.

Para ler o resumo do relatório técnico direto no terminal, a página do paper no Hugging Face oferece o comando abaixo, com o número do paper. É o caminho mais curto para conferir as afirmações dos autores na fonte.

- Tecnologia: Código Apache 2.0 no GitHub, pesos no Hugging Face e no ModelScope, dois modelos Transformers (thinker/ e talker/) na mesma revisão do checkpoint.
- Como começar: Abra o repositório, escolha uma revisão conferida do checkpoint na página de commits do Hugging Face e siga o passo a passo da demo web; para o resumo do paper no terminal, use o comando abaixo.

```
hf papers read 2612.44721
```

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Antes de começar

Para a demo web em uma GPU, o repositório pede Linux, Python 3.12 e uma GPU NVIDIA com suporte a BF16 (formato numérico de meia precisão usado pelos pesos). O caminho de uma conversa só usa Transformers e PyTorch; para chamadas concorrentes, o caminho é o runtime SGLang. Os dois usam o mesmo checkpoint e o mesmo cliente de navegador.

Antes de baixar, escolha uma revisão conferida do checkpoint na página de commits do modelo no Hugging Face e substitua o marcador YOUR_REVIEWED_COMMIT_HASH do comando por esse hash. Mantenha cada revisão em um diretório próprio, fora da árvore do código-fonte: é isso que o comando abaixo faz ao montar MODEL_ROOT com o nome da revisão.

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Passo a passo: a demo web em uma GPU

O bloco abaixo é o quick start oficial do repositório, copiado como está. Ele cria o ambiente virtual, instala as dependências, fixa a GPU 0, baixa a revisão escolhida do checkpoint para um diretório próprio e sobe o servidor web. Rode a partir da raiz do repositório, no Linux com Python 3.12 e GPU NVIDIA BF16.

1. No terminal, na raiz do repositório, substitua YOUR_REVIEWED_COMMIT_HASH por uma revisão conferida do checkpoint e execute o bloco abaixo; o resultado esperado é o ambiente .venv criado dentro de hf/, as dependências instaladas, o checkpoint baixado para $HOME/models/LLaDA3.0-Live-$REVISION e o servidor web em execução.
2. Abra http://127.0.0.1:18884/ no navegador da própria máquina com GPU; o resultado esperado é a página de chamada carregar.
3. Selecione Microphone, inicie uma chamada e peça uma história; o resultado esperado é o assistente responder em voz, em fluxo.
4. Interrompa com 'Make it shorter' enquanto o assistente fala; o resultado esperado é a resposta se ajustar à correção sem travar a chamada.
5. Para testar sem microfone, selecione Audio file e envie uma gravação; o resultado esperado é o modelo responder ao áudio do arquivo.
6. Os dois runtimes usam por padrão decodificação autorregressiva gulosa; para experimentar a decodificação autoespeculativa na demo do Transformers, acrescente --mode self_spec ao comando de lançamento, e para rejection sampling nos tokens de fala, acrescente --sampling rejection.
7. A demo apenas pré-visualiza os pedidos de delegação localmente; ela não os executa. Para execução real em segundo plano, o caminho é o runtime SGLang com um agente conectado.

```
cd hf
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-hf.txt -r requirements-tts.txt
export CUDA_VISIBLE_DEVICES=0
REVISION="YOUR_REVIEWED_COMMIT_HASH"
export MODEL_ROOT="$HOME/models/LLaDA3.0-Live-$REVISION"
hf download inclusionAI/LLaDA3.0-Live --revision "$REVISION" --local-dir "$MODEL_ROOT" &&
  python serve_web.py --model-root "$MODEL_ROOT"
```

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Reproduzir uma gravação

![Sem microfone: uma gravação de 16 kHz entra no run_duplex.py e sai como WAV de 24 kHz.](figuras/10-reproduzir-uma-gravacao.png)

_Sem microfone: uma gravação de 16 kHz entra no run_duplex.py e sai como WAV de 24 kHz._

Sem microfone, dá para exercitar o modelo com um arquivo de áudio. O script run_duplex.py recebe uma gravação e salva a primeira resposta falada como WAV de 24 kHz. É um caminho reprodutível: o mesmo arquivo de entrada permite comparar respostas entre configurações.

1. Pare a demo web com Ctrl+C para liberar a GPU; o resultado esperado é a GPU livre para o script.
2. No mesmo shell, prepare question.wav como uma gravação mono de 16 kHz e escolha um caminho de saída ainda não usado; o resultado esperado é o arquivo de entrada no formato que o codificador espera.
3. Execute o comando abaixo; o resultado esperado é reply.wav salvo com a primeira resposta falada, em 24 kHz.
4. Para saída em inglês, acrescente --language english ao comando.

```
python run_duplex.py --model-root "$MODEL_ROOT" --audio question.wav --output reply.wav
```

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Sintetizar fala só com o Talker

O Talker pode ser testado sozinho, sem o ciclo de conversa. O módulo llada_live_tts recebe texto e escreve áudio mono de 24 kHz. É a forma mais direta de ouvir a voz e experimentar o controle de fala do decodificador, usando só a pasta talker do checkpoint.

- No mesmo ambiente da demo, execute o comando abaixo; o resultado esperado é o arquivo hello.wav criado com áudio mono de 24 kHz falando a frase do exemplo.

```
python -m llada_live_tts --model "$MODEL_ROOT/talker" --language English \
  --text "It's eighteen degrees in Hangzhou." --out hello.wav
```

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## SGLang: duas GPUs e oito chamadas simultâneas

Para atender várias conversas ao mesmo tempo, o repositório traz o runtime SGLang e SGLang-Omni. A divisão é física: o Thinker roda em uma GPU e o Talker em uma segunda GPU, com oito slots de síntese. Use um ambiente Python separado do ambiente da demo do Transformers; o checkpoint é o mesmo snapshot já baixado, e o cliente de navegador também é o mesmo.

O cookbook de serving do repositório (sglang/docs/cookbook/llada_live.md) traz o caminho completo. A sequência documentada é a abaixo; o resultado esperado ao fim é o serviço atendendo chamadas concorrentes ou um agente conectado em segundo plano.

- Instale a pilha de serving seguindo o guia do cookbook e configure DUPLEX_MODEL_ROOT apontando para o mesmo snapshot do checkpoint baixado no passo a passo; o resultado esperado é o serviço encontrando os dois modelos na mesma revisão.
- Inicie uma chamada e confira o status do serviço pelo guia; o resultado esperado é o serviço reportando que está pronto.
- Teste oito chamadas concorrentes ou conecte um agente de segundo plano, pelas seções próprias do cookbook; o resultado esperado é verificar a capacidade de atendimento simultâneo ou a delegação em execução real.

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## O teste do Agent-Venus no macOS

O repositório traz uma prova de conceito no macOS que pareia o LLaDA3.0-Live com o Agent-Venus-35BA3B: você muda a tarefa por voz enquanto o agente trabalha no desktop. Com os dois serviços prontos, o comando abaixo, executado a partir de examples/agent_venus/, confere os serviços com um botão isolado, sem tocar no seu desktop real.

Antes de iniciar uma sessão de desktop, o repositório pede que você revise o que o cliente compartilha com cada endpoint. É a checagem de privacidade e permissão que vem antes de deixar um agente operar a sua mesa de trabalho.

- Com os dois serviços prontos, execute o comando abaixo a partir de examples/agent_venus/; o resultado esperado é a verificação de fumaça passando com o botão isolado.
- Revise, pelo README do exemplo, o que o cliente compartilha com cada endpoint antes de iniciar uma sessão de desktop.

```
./run.command --smoke
```

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Servir o Agent-Venus com vLLM

![GPUs nos exemplos de serving com vLLM: uma para o 35B, quatro para o 125B.](figuras/14-servir-o-agent-venus-com-vllm.png)

_GPUs nos exemplos de serving com vLLM: uma para o 35B, quatro para o 125B._

O repositório do Agent-Venus traz comandos para servir os modelos localmente com vLLM. Os exemplos assumem pesos BF16 e janela de contexto de 256K, com uma GPU para o 35B ou quatro para o 125B; ajuste paralelismo e contexto à sua GPU e à memória da máquina. O próprio repositório avisa que esses exemplos são baseados em conferência de configuração: a inferência de ponta a ponta em GPU não foi verificada pelos autores.

Para uso de desktop, o Agent-Venus usa 19 ferramentas nativas; mantenha o parser vLLM indicado para o seu modelo e envie as definições de ferramentas do Agent-Venus em cada requisição, porque o espaço de ações de GUI padrão do modelo base pode degradar o desempenho. E um cuidado de segurança: revise o código Python do repositório do modelo antes de ativar --trust-remote-code, que permite executar esse código localmente.

1. Escolha o modelo: Agent-Venus-35BA3B para uma GPU ou Agent-Venus-125BA6B para quatro GPUs, com os comandos correspondentes no repositório.
2. Execute o comando abaixo para servir o 35BA3B; o resultado esperado é o servidor vLLM subir em 127.0.0.1:8000 com o parser de ferramentas e de raciocínio qwen4.
3. Use os parâmetros de amostragem recomendados para os dois modelos: temperature=1.0, top_p=0.95 e top_k=20.
4. O esforço de raciocínio padrão é xhigh; para raciocínio mais curto, use low no 35BA3B ou medium no 125BA6B.
5. Clientes compatíveis com OpenAI devem usar a base URL http://127.0.0.1:8000/v1.

```
vllm serve inclusionAI/Agent-Venus-35BA3B \
    --host 127.0.0.1 --port 8000 \
    --trust-remote-code \
    --tensor-parallel-size 1 \
    --max-model-len 262144 \
    --enable-prefix-caching \
    --enable-auto-tool-choice \
    --tool-call-parser qwen4 \
    --reasoning-parser qwen4
```

Fonte: <https://github.com/inclusionAI/Agent-Venus>

## Conferir o servidor do Agent-Venus

Depois que o servidor sobe, a verificação documentada é consultar a lista de modelos carregados a partir de um segundo terminal. É o teste mínimo de que o serving está de pé antes de mandar a primeira tarefa.

- [ ] Com o servidor vLLM rodando, execute o comando abaixo em um segundo terminal; o resultado esperado é a resposta listando o modelo carregado, confirmando que o serviço responde em http://127.0.0.1:8000/v1.

```
curl -fsS http://127.0.0.1:8000/v1/models
```

Fonte: <https://github.com/inclusionAI/Agent-Venus>

## A primeira chamada ao agente

O repositório traz um exemplo de chamada de chat completa, no formato compatível com OpenAI. O exemplo usa o servidor do 35B; para o 125B, basta trocar o campo model para inclusionAI/Agent-Venus-125BA6B. A pergunta do exemplo é sobre conferir uma planilha em busca de faturas duplicadas, com esforço de raciocínio xhigh, o padrão do modelo.

Exemplo: Imagine que você adaptou essa chamada para a sua tarefa de revisão de planilha. O corpo da requisição mostra onde entram a pergunta, os parâmetros de amostragem e o esforço de raciocínio; é o mesmo contrato que um agente de segundo plano usaria ao receber uma tarefa delegada pelo modelo de voz.

- Execute o bloco abaixo com o servidor do 35BA3B no ar; o resultado esperado é uma resposta de chat do agente para a pergunta enviada, no formato da API de chat completions.

```
curl -fsS http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "inclusionAI/Agent-Venus-35BA3B",
    "messages": [{"role": "user", "content": "How would you check a spreadsheet for duplicate invoices?"}],
    "temperature": 1.0,
    "chat_template_kwargs": {"reasoning_effort": "xhigh"}
  }'
```

Fonte: <https://github.com/inclusionAI/Agent-Venus>

## Cuidados

Antes de instalar e de confiar nos números, separe o que é fato medido, o que é reivindicação e o que é limite declarado. Os pontos abaixo são os que mudam a decisão de quem vai testar.

- Idiomas: O repositório nomeia apenas chinês e inglês no full-duplex. Conversa em português não é caso de uso comprovado; dá para testar a mecânica de mudar a tarefa no meio pela interface web, mas sem esperar o comportamento validado dos idiomas nomeados.
- Os 600 ms de interrupção e os 990 ms de retomada são médias medidas em conversa de teste no Full-Duplex-Bench v1.5, não garantia por chamada; e os cerca de 10 ms são só do primeiro quadro do Talker a partir do início da síntese.
- As notas 94,3 e 53 e a comparação com o GPT-Realtime-2 em qualidade de síntese de fala em streaming vêm do resumo escrito pelos próprios autores no arXiv; trate a comparação como reivindicação dos autores.
- Nas comparações de latência do repositório, as latências de APIs hospedadas excluem o tempo de ida e volta de rede medido; ao comparar com um serviço remoto, some o custo de rede da sua ponta.
- A demo web apenas pré-visualiza pedidos de delegação localmente e não os executa; execução real em segundo plano exige o runtime SGLang com agente conectado.
- A raiz do checkpoint não expõe um carregador único: carregue thinker/ e talker/ da mesma revisão, escolhida entre os commits conferidos do modelo, e mantenha cada revisão em diretório próprio fora da árvore do código.
- A média de 2,63 tokens por passada forward não prevê sozinha o ganho de ponta a ponta, porque o tempo por passada pode variar; no teste com CUDA Graph, a vazão subiu mas o p95 do primeiro token de texto piorou de 54,97 para 57,52 ms.
- Os exemplos de vLLM do Agent-Venus são baseados em conferência de configuração; a inferência de ponta a ponta em GPU não foi verificada pelos autores. Revise o código Python do modelo antes de ativar --trust-remote-code.
- Antes de uma sessão de desktop com o Agent-Venus, revise o que o cliente compartilha com cada endpoint; a verificação de fumaça com botão isolado existe para testar sem tocar no desktop real.
- Licença: O código-fonte é Apache 2.0 e o runtime de serving se apoia em SGLang e SGLang-Omni; confira as licenças desses componentes para o seu uso.

Fonte: <https://github.com/inclusionAI/LLaDA3.0-Live>

## Glossário

- Full-duplex: Conversa em que os dois lados podem falar e ouvir ao mesmo tempo, sem esperar o silêncio do outro.
- Speech-to-speech: Modelo que recebe áudio de fala e devolve áudio de fala, sem o usuário digitar.
- Backchannel: Sinal curto de escuta, como 'am-ham', que não interrompe de fato a fala do outro.
- MoE (mixture-of-experts): Arquitetura dividida em submódulos especialistas, dos quais só uma parte é ativada a cada token.
- Parâmetros ativos: A fração dos pesos do modelo que realmente participa do cálculo de cada token; no Thinker, 1,3B de 7,9B.
- Token: Unidade de texto que o modelo gera ou lê, aproximadamente um pedaço de palavra.
- Passada forward: Uma execução completa da rede neural para produzir saída; a métrica de 2,63 tokens por passada conta quantos tokens saem por execução.
- Decodificação autorregressiva: Geração de texto um token por vez, cada um condicionado aos anteriores.
- Difusão em blocos: Forma de gerar vários tokens em bloco por refinamento, usada aqui para rascunhar candidatos.
- Decodificação autoespeculativa: O mesmo modelo rascunha tokens em bloco e os verifica um a um, dispensando um segundo modelo rascunhador.
- Latência: Tempo de espera entre um evento e a resposta, medido aqui em milissegundos.
- Pass @1: Taxa de aprovação de tarefas concluídas com sucesso na primeira tentativa.
- Benchmark: Teste padronizado que dá nota comparável entre sistemas, como o Full-Duplex-Bench.
- Checkpoint: O conjunto de pesos publicados de um modelo; o do LLaDA3.0-Live traz as pastas thinker/ e talker/.
- Revisão (commit hash): Identificador de uma versão exata do checkpoint; usar a mesma revisão nas duas pastas evita incompatibilidade.
- BF16: Formato numérico de meia precisão usado pelos pesos; a GPU precisa suportá-lo para a demo.
- CUDA Graph: Recurso que grava e reexecuta sequências de operações na GPU, reduzindo sobrecarga e elevando vazão.
- P95 (percentil 95): o tempo abaixo do qual ficam 95% dos casos; olha para a cauda lenta, não para a média.
- SGLang: Runtime de serving usado pelo repositório para chamadas concorrentes, com Thinker e Talker em GPUs separadas.
- VLLM: servidor de inferência usado nos exemplos do Agent-Venus, com API compatível com OpenAI.

## Para onde ir depois

O próximo passo é trocar leitura por teste, na ordem que o seu interesse pedir. O caminho mais curto até a primeira conversa é a demo web em uma GPU; o caminho mais útil para trabalho é a delegação com um agente em segundo plano.

- Leia o relatório técnico completo em arxiv.org/abs/2612.44721 (o texto integral está em arxiv.org/html/2612.44721) ou o resumo no terminal com hf papers read 2612.44721, para conferir as afirmações na fonte.
- Suba a demo web pelo passo a passo desta apostila e teste a interrupção com 'Make it shorter'; depois experimente --mode self_spec e compare o comportamento com o padrão autorregressivo.
- Explore a pasta de exemplos prontos e o cookbook do repositório github.com/inclusionAI/LLaDA3.0-Live, incluindo a API Python de streaming e o guia de serving do SGLang.
- Escolha uma tarefa sua de sempre, do tipo cotação, relatório ou revisão de planilha, e escreva a instrução de correção no meio dela, em uma frase curta; teste o que a sua configuração atual já aguenta em português e o que ainda só funciona em chinês ou inglês. Se o seu assistente exige silêncio para trabalhar, esse é o passo a passo do teste que vale a semana.
- Para delegação real, leia o repositório github.com/inclusionAI/Agent-Venus e a página do projeto em inclusion-ai.org/LLaDA-Research/blog/llada3-live/, e revise o que o cliente compartilha com cada endpoint antes de qualquer sessão de desktop.

## Além do vídeo

- A tabela completa de benchmarks de capacidade do Agent-Venus (MCP-Atlas, Toolathlon-Verified, AutomationBench, GAIA2, SkillsBench, Terminal-Bench e outros), com as notas por concorrente e o recorte de cada teste.
- Os detalhes do treinamento de segurança do Agent-Venus: a taxonomia com 5 contextos operacionais, 6 capacidades centrais e 6 áreas de garantia, os três motores de construção de dados e o annealing de segurança na proporção 1:15.
- Os scripts de verificação offline da CUA Skill (check.py e macos_click.py), o mapeamento de ações para macOS e o prompt de implantação via Claude Code ou Codex.
- O conteúdo completo do vídeo de demonstração de 04:32: simulação de escala no Excel, preenchimento de formulário em inglês, agendamento de exame de vista e remarcação de retorno.
- A citação BibTeX do relatório técnico, o DOI 10.48550/arXiv.2612.44721 e as categorias cs.SD e cs.AI do arXiv.
- O comando de instalação da CLI do Hugging Face exibido na página do paper (curl -LsSf https://hf.co/cli/install.sh | bash).
