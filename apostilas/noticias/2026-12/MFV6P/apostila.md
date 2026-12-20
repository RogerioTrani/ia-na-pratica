# 20,5 GiB rodando num notebook de 16 GB

_2026-12-20 · noticia_

Duas novas versões do Qwen4-35B-A3B — Q3 (Balanced) e Q2 (Compact) — deixaram o modelo da Alibaba rodar com contexto cheio em laptops de 16 GB e 24 GB, usando o LiteRT-LM, motor open-source do Google para rodar IA no próprio aparelho. Ao ler esta apostila você entende por que um arquivo de 20,5 GiB coube numa máquina de 16 GB: o dicionário de embeddings de ~10 GiB fica no SSD, as camadas sensíveis ficam em 8 bits e só os experts MoE descem para 2–4 bits. Você vai saber comparar as três variantes (Q4, Q3, Q2) pelos números de memória, qualidade e velocidade medidos, escolher a que cabe na sua máquina e conferir se a escolha faz sentido para o seu tipo de tarefa. Também sai daqui com os comandos exatos de instalação, execução no Mac e em Windows/Linux com GPU NVIDIA RTX, e a montagem de um agente de código offline com o Hermes Agent. No fim, vê os limites desses números e o que a equipe do LiteRT-LM promete em seguida.

## O fato

Em 15 de dezembro de 2026, a comunidade litert-community publicou no Hugging Face o artigo "Qwen4-35B-A3B on 16 GB and 24 GB Laptops: Up to 10K tok/s on RTX, Full Context, One File", anunciando duas novas variantes do Qwen4-35B-A3B empacotadas pelo LiteRT-LM: a Q3 (Balanced), de média de ~3,4 bits por peso, e a Q2 (Compact), de ~2,4 bits. Elas entraram no mesmo repositório dos arquivos do modelo, em litert-community/Qwen4-35B-A3B, ao lado da Q4 (Day-0), que já existia.

O Qwen4-35B-A3B é um modelo de linguagem da Alibaba. Quem o fez rodar nesse formato foi o time do LiteRT-LM, motor open-source do Google para executar modelos de linguagem direto no aparelho — Mac, Windows, Linux, Android, iOS e web. No início do mesmo mês, o time já tinha liberado o suporte Day-0 ao Qwen4-35B-A3B no LiteRT-LM: um arquivo .litertlm com contexto longo de até 1 milhão de tokens, visão, modo de raciocínio (thinking) e chamada de ferramentas, funcionando em Macs e GPUs NVIDIA RTX.

A novidade deste artigo é o degrau de hardware: a Q3 (Balanced) segura um contexto completo de 256K dentro de 24 GB de memória, e a Q2 (Compact) roda bem num Mac mini de 16 GB mesmo com a janela de 128K completamente preenchida. O arquivo da Q2 pesa 20,5 GiB em disco e ocupa 10,0 GiB na GPU — ou seja, um arquivo maior que a memória total da máquina consegue andar nela. Não é força bruta de compressão: é decisão de onde cada pedaço da memória fica.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Por que isso importa: o modelo é grande, mas só parte dele trabalha por token

O Qwen4-35B-A3B usa a arquitetura Mixture-of-Experts (MoE), a chamada mistura de especialistas. No total ele tem 35 bilhões de parâmetros, mas só 3 bilhões ficam ativos em cada token — é o que o nome A3B indica. Na prática, para cada pedaço de texto o modelo chama apenas uma parcela dos pesos: os experts. Isso é o que torna o modelo grande e barato de executar ao mesmo tempo, porque o cálculo por token não precisa percorrer os 35 bilhões.

O problema é que o peso total não desaparece. Os experts são justamente os depósitos de conhecimento que ocupam quase toda a memória, e é ali que o modelo precisa estar quando você pede. Um modelo desse porte costuma esbarrar na memória da placa de vídeo (VRAM) antes de esbarrar em qualquer outra coisa. É essa parede que o trabalho de empacotamento do LiteRT-LM contorna.

Ao lado disso, o modelo suporta contexto de até 1 milhão de tokens — espaço para abrir um documento inteiro na frente dele. Contexto longo tem um custo próprio: além dos pesos, existe a memória de trabalho da conversa, que cresce junto com a janela. Por isso a pergunta que o próprio artigo responde é a que interessa a quem tem máquina de consumidor: dá para rodar com a janela cheia num notebook de 16 GB ou 24 GB?

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## A peça que quase ninguém olha: o dicionário de 10 GiB que fica no SSD

O Qwen4-35B-A3B carrega uma tabela de embeddings n-gram por camada, com cerca de 10 GiB. Ela funciona como um dicionário de pedaços de texto que o modelo consulta diretamente, em vez de calcular. Porque é uma tabela de consulta e não matemática ativa na GPU, ela não precisa morar na placa de vídeo para o modelo responder.

O LiteRT-LM explora isso: mantém apenas o backbone de texto na GPU e lê as linhas de embedding que precisa direto do disco, sob demanda. Foi assim que o arquivo de 20,5 GiB da Q2 passou a viver dentro de um Mac de 16 GB de RAM — o arquivo inteiro nunca é carregado na memória de trabalho; o que sobe para a GPU é o corpo de texto, e o dicionário é paging a partir do armazenamento.

Essa é a virada conceitual do pacote: separar o que é consulta do que é cálculo. Consulta pode morar no disco e subir só quando falta. Raciocínio precisa estar na placa. Quem lê a ficha técnica de um modelo costuma olhar só o tamanho em disco e concluir que ele não cabe na máquina; aqui, o número que importa para a VRAM é o de 10,0 GiB na GPU, não o de 20,5 GiB em disco.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Como a compressão foi feita: 8 bits onde dói, 2 a 4 bits nos experts

A segunda economia não veio de apertar tudo por igual. Comprimir todas as camadas ao mesmo tempo em 2 ou 3 bits costuma derrubar o raciocínio do modelo, porque partes sensíveis são esmagadas junto com o resto. Em vez disso, as variantes novas mantêm as camadas densas sensíveis — attention, roteamento e os especialistas compartilhados (shared experts) — em 8 bits. Elas somam menos de 4% dos pesos, ou seja, custam pouco em memória e são exatamente as que conduzem a lógica do modelo.

Só os grandes experts esparsos do MoE são comprimidos para 2 a 4 bits. É ali que a maior parte da memória vai, e é onde o modelo tolera compressão melhor. O resultado é uma média de bits por peso que muda de variante para variante: ~4,1 na Q4 (Day-0), ~3,4 na Q3 (Balanced) e ~2,4 na Q2 (Compact). Essa média é calculada sobre o backbone de texto de 35 bilhões de parâmetros que roda na GPU — não é a média do arquivo inteiro em disco.

Entenda o que esse número significa na prática: mais bits por peso é mais precisão na representação de cada peso, e menos memória ocupada. Um modelo de ~3,4 bits média cabe em 24 GB com janela cheia; um de ~2,4 bits média cabe em 16 GB. A troca é qualidade em tarefas que dependem de conhecimento puro, como o artigo mesmo admite.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Um arquivo só e o cache travado dentro da placa

Cada variante é um arquivo .litertlm autocontido. Ele já traz os pesos de texto, o encoder de visão de 768px, o tokenizer e os templates de chat e de ferramentas. Isso elimina o que normalmente dá trabalho: não há shards para gerenciar, nem projector de visão separado para configurar, nem flags de offload para ajustar, nem ajustes de memória do macOS por sysctl. Menos pontos de configuração significa menos pontos para errar.

A segunda peça é a memória de trabalho. Em qualquer modelo de linguagem existe o cache KV, que guarda o que a conversa já leu para o modelo não reler tudo a cada palavra nova. Conforme a janela enche — 128K, 256K tokens — esse cache cresce e, se não for controlado, transborda para a memória do sistema, muito mais lenta. É o chamado host spill, e ele derruba o desempenho justamente no caso de uso que você queria: contexto longo.

O backend nativo do LiteRT-LM para NVIDIA RTX mantém o modelo inteiro e o cache KV em 8 bits na GPU, mesmo depois de preencher uma janela de 256K. O artigo mede isso explicitamente: um laptop com RTX 5080 de 16 GB roda a Q2 com janela de 256K cheia e zero spill para a memória do sistema. É por isso que a velocidade não despenca quando o contexto enche — o trabalho inteiro fica dentro da VRAM.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Os números das três variantes

As três variantes estão no mesmo repositório, cada uma em um arquivo único com a sigla da versão no fim do nome. A tabela abaixo é a que decide a compra do seu disco e a escolha da variante antes de qualquer comando.

- Q4 (Day-0) — arquivo qwen4-35b-a3b.litertlm: média de ~4,1 bits por peso, 27,4 GiB em disco e 16,9 GiB na GPU, contexto padrão 256K e máximo 1M. Indicada para Macs de 32 GB ou mais e GPUs NVIDIA RTX de 24 GB.
- Q3 (Balanced) — arquivo qwen4-35b-a3b-q3.litertlm: média de ~3,4 bits por peso, 24,9 GiB em disco e 14,1 GiB na GPU, contexto padrão 256K e máximo 1M. Indicada para Macs de 24 GB e laptops RTX de 24 GB.
- Q2 (Compact) — arquivo qwen4-35b-a3b-q2.litertlm: média de ~2,4 bits por peso, 20,5 GiB em disco e 10,0 GiB na GPU, contexto padrão 128K e máximo 1M. Indicada para Macs de 16 GB e GPUs NVIDIA RTX de 16 GB.
- Em consumo de memória de GPU, o Q3 usa 16% menos que o Q4 (Day-0) e o Q2 usa 41% menos. São esses dois percentuais que fazem a Q3 caber em laptop de 24 GB e a Q2 caber em 16 GB.
- O contexto padrão da Q2 é 128K, contra 256K das outras duas; o máximo de 1 milhão de tokens é o mesmo nas três.

Fonte: <https://huggingface.co/litert-community/Qwen4-35B-A3B>

## A qualidade nos testes: o menor quase empata com o maior

![HumanEval: Q3 (Balanced) 92,1%, acima dos 88,4% do Q4 (Day-0); Q2 (Compact) 87,8%.](figuras/07-a-qualidade-nos-testes-o-menor-quase-emp.png)

_HumanEval: Q3 (Balanced) 92,1%, acima dos 88,4% do Q4 (Day-0); Q2 (Compact) 87,8%._

Os três modelos foram avaliados da mesma forma, todos na GPU do Apple M5 Max. O resultado principal é que a Q3 (Balanced), a variante nova de 24 GB, marcou 92,1% no HumanEval — um teste de programação com 164 problemas, com o modo de raciocínio desligado — contra 88,4% do Q4 (Day-0). Ela acertou mais problemas usando 16% menos memória de GPU. O artigo afirma que a Q3 iguala ou supera o modelo Day-0 em todas as tarefas listadas.

A Q2 (Compact) chega a 87,8% no HumanEval: a menos de um problema de distância do Q4, com 41% menos memória de GPU. Nos outros testes a história se repete, com duas exceções. No ARC-Challenge, de raciocínio, as variantes menores passaram na frente: Q2 com 95,0%, Q3 com 93,5% e Q4 com 92,0%. Na matemática do GSM8K, o Q2 ficou um degrau abaixo: 94,5% contra 96,0% do Q4 e do Q3.

No teste de agente, 24 tarefas reais e multi-etapa de programação executadas num sandbox de terminal, Q4 e Q3 marcaram 23 de 24 e o Q2, 22 de 24. Na recuperação de uma chave perdida (passkey retrieval) dentro de 898 mil e 975 mil tokens, as três variantes acertaram 2 de 2 — o contexto longo funciona de verdade, não só no papel.

- HumanEval, 164 problemas de programação (thinking desligado): Q4 88,4% · Q3 92,1% · Q2 87,8%.
- GSM8K, 200 problemas de matemática (thinking ligado): Q4 96,0% · Q3 96,0% · Q2 94,5%.
- ARC-Challenge, 200 questões de raciocínio: Q4 92,0% · Q3 93,5% · Q2 95,0%.
- Sandbox de agente CLI, 24 tarefas de programação multi-etapa ao vivo: Q4 23/24 · Q3 23/24 · Q2 22/24.
- Recuperação de passkey em 898K e 975K tokens: 2/2 nas três variantes.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## A velocidade no NVIDIA RTX, com a janela cheia

Cada número de velocidade do artigo é medido no caso mais difícil: a janela de contexto completamente cheia. Para uma janela de N tokens, o teste faz o prefill de N − 1.024 tokens e depois decodifica 256 tokens. Prefill é a fase de ler tudo o que você mandou; decode é a fase de escrever a resposta, token por token. Com prompts curtos os números são maiores.

A decodificação é simples, um token por vez, sem speculative decoding e sem o multi-token prediction (MTP) que o Qwen4 já tem. Isso significa que os números abaixo são o piso, não o teto. Mesmo assim, um laptop com RTX 5080 de 16 GB mantém 125 tokens por segundo de geração com 256K de contexto cheio — velocidade de conversa, não de espera.

- RTX 4090 (24 GB) com Q4 (Day-0): 9.943 tok/s de prefill e 209 de decode em 4K; 7.330 e 198 em 256K cheio; 21,6 GiB de VRAM em 256K.
- RTX 4090 (24 GB) com Q3 (Balanced): 9.584 e 177 em 4K; 7.127 e 169 em 256K cheio; 19,0 GiB de VRAM em 256K.
- RTX 4090 (24 GB) com Q2 (Compact): 9.354 e 175 em 4K; 6.881 e 167 em 256K cheio; 14,8 GiB de VRAM em 256K.
- RTX 5090 Laptop (24 GB) com Q3 (Balanced): 8.183 e 154 em 4K; 5.797 e 143 em 256K cheio; 18,5 GiB de VRAM em 256K.
- RTX 5080 Laptop (16 GB) com Q2 (Compact): 5.899 e 136 em 4K; 4.379 e 125 em 256K cheio; 14,2 GiB de VRAM em 256K.
- Uma 4090 de mesa deixa as de laptop para trás: 7.330 tok/s de prefill com Q4 em 256K cheio contra 5.797 do Q3 no 5090 Laptop e 4.379 do Q2 no 5080 Laptop.
- Quando o modelo cabe na GPU, o Q4 decodifica mais rápido: 198 tok/s contra 169 do Q3 e 167 do Q2 no RTX 4090 com 256K cheio.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## A velocidade no Apple Silicon

O mesmo arquivo corre de um jeito diferente em cada silício. Com a janela cheia, o RTX lê o texto de três a cinco vezes mais rápido que o Apple Silicon: a Q3 marcou 7.127 tok/s de prefill numa RTX 4090 e 2.111 tok/s num Apple M5 Max, na mesma condição. No lado da geração, porém, os números do Apple Silicon caem para a casa das unidades ou dezenas de tokens por segundo — que ainda assim é velocidade de conversa interativa.

No Apple, os orçamentos de memória foram simulados por cap de memória travado num M5 Max: 32 GB para o Q4 e 24 GB para o Q3. O artigo informa que esses caps mudam o prefill de 256K cheio em menos de 1% em relação à corrida sem cap de 36 GB. Os números de 4K do Q4 e do Q3 vieram do mesmo M5 Max sem cap, porque em 4K os dois cabem bem dentro dos seus orçamentos.

O caso de 16 GB é diferente: foi medido num Mac mini M6 físico, não simulado, e duas corridas independentes de 128K cheio concordaram dentro de 2%. Nele, a Q2 fez 875 tok/s de prefill e 43,7 tok/s de decode. E há uma inversão interessante no Mac: a Q3 passa o Q4 na leitura (2.111 contra 2.090 tok/s em 256K cheio, e 3.435 contra 3.400 em 4K), mas fica atrás na geração (54,4 contra 61,9 tok/s em 256K cheio, e 60,3 contra 72,8 em 4K).

- Q4 (Day-0) com orçamento de 32 GB no Apple M5 Max: 3.400 tok/s de prefill e 72,8 de decode em 4K; 2.090 e 61,9 em 256K cheio.
- Q3 (Balanced) com orçamento de 24 GB no Apple M5 Max: 3.435 e 60,3 em 4K; 2.111 e 54,4 em 256K cheio.
- Q2 (Compact) num Mac mini M6 físico de 16 GB: 1.271 e 49,9 em 4K; 875 e 43,7 em 128K cheio.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Onde o atalho cobra preço

A conta que o próprio time apresenta é esta: se o modelo cabe na GPU, o Q4 é mais rápido na geração. A explicação é a mesma decisão de compressão vista antes. Para proteger a qualidade em 2 e 3 bits, o Q3 e o Q2 mantêm as camadas densas sempre ativas em 8 bits e adicionam trabalho extra de desempacotamento (unpacking) nos experts MoE. Isso troca cerca de 15% de velocidade de decode por 3 a 7 GiB de VRAM economizados — folga que faz laptops de 24 GB aguentarem contexto longo e GPUs de 16 GB rodarem 256K cheio sem spill para a RAM.

O outro custo é de qualidade, e o artigo o diz sem rodeio: a Q2 cede acurácia em tarefas pesadas em conhecimento e em tarefas de visão. Por isso a recomendação é direta — se sobra memória, escolha Q3 ou Q4. O Q2 é a opção de quem tem 16 GB, não a opção de quem quer o máximo de acerto.

Imagine que você tem um Mac de 16 GB e quer usar o modelo para consultar documentos e responder perguntas sobre um arquivo grande: a Q2 resolve, e o contexto cheio é justamente o que o modelo entrega bem, como mostram os 2 de 2 na recuperação de chave em 898K e 975K tokens. Agora imagine que a mesma máquina vai ser usada para tarefas de conhecimento factual e leitura de imagens: aí a Q2 é a variante errada, e a escolha certa seria uma máquina com mais memória para o Q3 ou o Q4.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Antes de começar: o que a instalação pede

Os requisitos vêm da própria ficha do modelo. As duas variantes novas exigem o pacote noturno litert-lm-nightly em versão 0.21.0.dev20261213 ou superior. Em Mac, o mapa de memória é fixo: 16 GB pede qwen4-35b-a3b-q2.litertlm (contexto padrão de 128K), 24 GB pede qwen4-35b-a3b-q3.litertlm (256K padrão) e 32 GB ou mais pede qwen4-35b-a3b.litertlm (256K padrão, até 1M).

Em Windows ou Linux com GPU NVIDIA RTX, 24 GB de VRAM comportam o qwen4-35b-a3b.litertlm ou o qwen4-35b-a3b-q3.litertlm, e 16 GB de VRAM pede o qwen4-35b-a3b-q2.litertlm. Além do runtime, é preciso o plugin do SDK da NVIDIA — o pacote ai-edge-litert-sdk-nvidia-nightly — para usar o backend TensorRT-RTX.

Se você for ligar o agente de código, há um requisito de Python: o hermes-agent no PyPI ainda não suporta Python 3.14, então o setup pede Python 3.12 ou 3.13. Verifique isso antes de instalar, porque é o erro mais comum do primeiro dia.

A licença é Apache 2.0, tanto para os arquivos convertidos a partir do Qwen4-35B-A3B quanto para o runtime LiteRT-LM, e nenhum dado de treino foi adicionado.

- Runtime: litert-lm-nightly >= 0.21.0.dev20261213.
- Mac: 16 GB → Q2 (128K padrão); 24 GB → Q3 (256K padrão); 32 GB+ → Q4 (256K padrão, até 1M).
- Windows/Linux com RTX: 24 GB de VRAM → Q4 ou Q3; 16 GB de VRAM → Q2; e o plugin ai-edge-litert-sdk-nvidia-nightly instalado.
- Agente: Python 3.12 ou 3.13 (hermes-agent no PyPI não suporta 3.14 ainda).
- Espaço em disco para o arquivo: 27,4 GiB (Q4), 24,9 GiB (Q3) ou 20,5 GiB (Q2).

Fonte: <https://huggingface.co/litert-community/Qwen4-35B-A3B>

## Passo a passo: instalar, rodar e servir o modelo

1. Instale ou atualize o runtime com o instalador de ferramentas do uv. Resultado esperado: o comando litert-lm passa a existir no seu terminal, e a versão instalada é 0.21.0.dev20261213 ou superior.
2. Se você não usa uv, a alternativa documentada é instalar pelo pip. Resultado esperado: o mesmo comando litert-lm disponível no ambiente.
3. No Mac, rode o arquivo que corresponde à memória da sua máquina, apontando para o repositório e escolhendo a GPU — inclusive para a parte de visão. Resultado esperado: uma conversa no terminal com o modelo carregado, sem nenhum ajuste manual de memória.
4. Em Windows e Linux com GPU NVIDIA RTX, instale o runtime junto com o plugin TensorRT-RTX e rode com o backend da NVIDIA. Resultado esperado: o modelo roda no backend npu, no plugin da NVIDIA em vez do backend de GPU genérico.
5. Para subir uma API local compatível com OpenAI, importе o arquivo com um nome curto e depois suba o servidor. Resultado esperado: um endpoint em http://127.0.0.1:9379/v1, com streaming, chamadas de ferramentas em paralelo, modo de raciocínio e reuso de cache KV entre turnos.
6. Confirme que o contexto está no padrão da sua variante e não limitado abaixo do necessário. Resultado esperado: a janela usa o padrão de 128K ou 256K da variante, e o máximo de 1 milhão continua disponível quando você pedir.

```
uv tool install --upgrade litert-lm-nightly
```

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Os comandos de execução

Abaixo estão os comandos exatamente como aparecem na documentação. O primeiro é a alternativa de instalação pelo pip, para quem não usa uv. Depois vêm as execuções por plataforma e o servidor.

- Alternativa de instalação pelo pip, para quem não usa uv.
- No Mac, a Q2 (Compact) para uma máquina de 16 GB.
- No Mac, a Q3 (Balanced) para uma máquina de 24 GB.
- Em Windows e Linux com GPU NVIDIA RTX, instale o plugin e rode com --backend=npu.
- Importe o arquivo do repositório com o nome curto qwen4-q2 para usar no servidor.
- Configure o backend padrão do servidor e suba a API.

```
pip install --pre -U litert-lm-nightly
litert-lm run --from-huggingface-repo=litert-community/Qwen4-35B-A3B \
    qwen4-35b-a3b-q2.litertlm --backend=gpu --vision-backend=gpu
litert-lm run --from-huggingface-repo=litert-community/Qwen4-35B-A3B \
    qwen4-35b-a3b-q3.litertlm --backend=gpu --vision-backend=gpu
uv tool install --upgrade litert-lm-nightly --with ai-edge-litert-sdk-nvidia-nightly
litert-lm run --from-huggingface-repo=litert-community/Qwen4-35B-A3B \
    qwen4-35b-a3b-q2.litertlm --backend=npu
litert-lm import --from-huggingface-repo=litert-community/Qwen4-35B-A3B \
    qwen4-35b-a3b-q2.litertlm qwen4-q2
mkdir -p ~/.litert-lm
echo '{"default": {"backend": "gpu", "vision_backend": "gpu"}}' > ~/.litert-lm/config.json
litert-lm serve
```

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Um agente de código offline com o Hermes Agent

Com o servidor no ar, o LiteRT-LM vira um provedor de modelo para clientes compatíveis com OpenAI. A demonstração publicada é um replay de uma corrida verificada num Apple M6 Mac mini físico de 16 GB, rodando totalmente offline com a Q2 (Compact): chamadas de leitura de arquivo em paralelo, um patch de uma linha corrigindo dois bugs num limitador de taxa do tipo token bucket, e verificação autônoma com pytest — tudo reusando o cache KV da conversa entre turnos.

Na configuração do agente, o arquivo ~/.hermes/config.yaml recebe o modelo por padrão, o provedor apontando para o LiteRT-LM e a URL da API local. O detalhe que economiza raiva: deixe model.context_length sem valor, ou igual ao padrão de 128K/256K do modelo, e evite limitar abaixo de 64K — abaixo disso você perde justamente o que atrai no modelo, que é o contexto longo.

Exemplo do que dá para pedir nesse setup: apontar o agente para dois arquivos de código e um teste, mandá-lo ler os dois em paralelo, corrigir o bug no arquivo de código e rodar a suíte de testes para confirmar. É o tipo de rotina que antes exigia uma máquina de estação de trabalho e que agora roda em 16 GB sem rede.

- Instale o runtime e o agente no mesmo comando; o Python precisa ser 3.12 ou 3.13.
- Importe o arquivo do modelo com o nome curto qwen4-q2.
- Escreva o arquivo ~/.litert-lm/config.json com o backend de GPU e o vision backend de GPU (em NVIDIA RTX, use '{"default": {"backend": "npu"}}' em vez disso) e suba o servidor.
- No ~/.hermes/config.yaml, declare o modelo padrão, o provedor litert-lm, a URL http://127.0.0.1:9379/v1 e um api_key não vazio — o valor "litert-lm" serve.
- Deixe model.context_length sem valor no ~/.hermes/config.yaml, ou igual ao default de 128K/256K do modelo; evite limitar abaixo de 64K.
- Abra o chat com ferramentas de arquivo e terminal e peça a tarefa; o resultado esperado é leitura em paralelo, correção do bug e pytest passando, sem nenhuma chamada de rede.

```
pip install --pre -U litert-lm-nightly hermes-agent
hermes chat -t file,terminal -q "Read both ./rate_limiter.py and ./test_rate_limiter.py in parallel, fix the bugs in ./rate_limiter.py, and run pytest to verify all tests pass."
```

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## O que conferir antes de confiar nos números

Os números são promissores, mas cada um tem um recorte, e é esse recorte que define o que você pode concluir dele.

- Régua de qualidade: nos conjuntos de 200 itens, diferenças dentro de ±3 pontos estão dentro da variação normal de uma avaliação. Então 92,0% e 93,5% no ARC-Challenge não são uma vitória clara de um sobre o outro.
- Os benchmarks de qualidade foram todos medidos na GPU do Apple M5 Max, enquanto os de velocidade vêm de outras máquinas. Comparar as duas tabelas linha a linha não é comparação de hardware.
- Os números de 4K do Q4 e do Q3 no Apple Silicon vieram de um M5 Max sem cap de memória, enquanto os de 256K usaram caps de 32 GB e 24 GB. Os 16 GB vieram de um M6 Mac mini físico.
- Todos os números de velocidade foram medidos com a janela de contexto cheia, o caso mais difícil, e com decodificação simples de um token — sem speculative decoding e sem o multi-token prediction do Qwen4. Com prompts curtos os números são maiores.
- O texto do artigo e a tabela divergem para o Q4 (Day-0) no RTX 4090: o texto cita até 10.092 tok/s de prefill, enquanto a tabela traz 9.943 (4K cheio) e 7.330 (256K cheio). Isso não invalida o resto, mas é motivo para medir na sua própria máquina.
- Os resultados são reportados pela própria equipe que fez o empacotamento. Não é uma auditoria de terceiros; trate-os como base de partida.
- A Q2 perde acurácia em tarefas de conhecimento e de visão, e o pior número dela na tabela é 22/24 no sandbox de agente. Se o seu caso de uso é esse, ela não é a variante.
- O campo model.context_length do agente precisa ficar sem valor ou no padrão de 128K/256K; limitar abaixo de 64K corta o recurso que justifica o modelo.
- O hermes-agent no PyPI não suporta Python 3.14. Instale antes o 3.12 ou o 3.13, ou a instalação falha.
- Antes de concluir que a sua máquina não aguenta, meça o pico de memória durante o uso com a janela cheia — o número que decide é o de VRAM, não o do arquivo em disco.

Fonte: <https://huggingface.co/blog/litert-community/qwen4-16gb-24gb-litertlm>

## Glossário

- MoE (Mixture-of-Experts, mistura de especialistas): arquitetura em que o modelo tem muitos blocos de conhecimento chamados experts e usa só alguns deles por token.
- Parâmetros totais e ativos: 35B é o tamanho somado do Qwen4-35B-A3B; 3B (o A3B) é quanto participa de cada token.
- Peso: o número dentro da rede que guarda o conhecimento do modelo. É dele que se fala em bits.
- Bits por peso (quantização): quantos bits são usados para escrever cada peso. Menos bits ocupam menos memória e podem custar precisão.
- Camada densa: parte da rede que processa todos os tokens, como attention, roteamento e shared experts. Somam menos de 4% dos pesos e ficam em 8 bits nas variantes novas.
- Experts MoE: os depósitos de conhecimento esparsos que ocupam a maior parte da memória e são comprimidos para 2 a 4 bits.
- Backbone de texto: o corpo de 35 bilhões de parâmetros que fica residente na GPU — é sobre ele que a média de bits por peso é calculada.
- Tabela de embeddings n-gram (PLE): dicionário de cerca de 10 GiB que o modelo consulta direto; fica no disco e é lido sob demanda, em vez de morar na VRAM.
- Contexto (janela de contexto): quantidade de tokens que o modelo lê de uma vez. Aqui, 128K ou 256K por padrão e até 1M no máximo.
- Token: a unidade de texto que o modelo lê e escreve; as velocidades são medidas em tokens por segundo (tok/s).
- Prefill: a fase em que o modelo lê todo o que você mandou antes de começar a responder.
- Decode (decodificação): a fase de geração da resposta, token por token.
- KV cache: a memória de trabalho que guarda o que a conversa já leu; cresce junto com a janela e, se não for controlado, transborda.
- Host spill: transbordar dados do cache para a memória do sistema, muito mais lenta que a VRAM.
- VRAM: a memória da placa de vídeo; GiB é a unidade em que o consumo é medido aqui.
- Speculative decoding: técnica de acelerar a geração propondo vários tokens por vez; não foi usada nas medições.
- Multi-token prediction (MTP): cabeceira nativa do Qwen4 que prevê várias palavras de uma vez; ainda não estava disponível nas medições.
- HumanEval: conjunto com 164 problemas de programação usado como teste de código.
- GSM8K: conjunto com 200 problemas de matemática.
- ARC-Challenge: conjunto com 200 questões de raciocínio.
- Passkey retrieval: teste de recuperação de uma chave escondida dentro de um contexto enorme, medido aqui em 898K e 975K tokens.
- .litertlm: o formato de arquivo único do LiteRT-LM, que reúne pesos de texto, encoder de visão de 768px, tokenizer e templates de chat e ferramentas.
- TensorRT-RTX: o backend do LiteRT-LM para GPUs NVIDIA RTX, ativado com --backend=npu.
- ML Drift: o caminho de aceleração usado com --backend=gpu, com Metal nativo no Apple Silicon e WebGPU em Windows, Linux e web.
- API compatível com OpenAI: servidor local que aceita clientes já escritos para a API da OpenAI, aqui em http://127.0.0.1:9379/v1.
- Thinking mode: modo de raciocínio em etapas do modelo, ligado no teste de matemática e desligado no teste de código.
- uv tool install: instalador de ferramentas de linha de comando usado para instalar o litert-lm.

## Para onde ir depois

- Multi-token prediction: a cabeceira nativa do Qwen4 para prever várias palavras de uma vez chega em seguida e deve acelerar justamente a geração, que hoje é o ponto mais lento das medições.
- Um modelo de 4 bits renovado: a mesma técnica de quantização será aplicada ao topo da linha, para máquinas de 32 GB ou mais.
- Baixe a variante que cabe na sua máquina a partir do repositório litert-community/Qwen4-35B-A3B e rode com a janela cheia — é o teste que confirma se o número publicado vale para o seu hardware.
- Se sua rotina é consulta, catálogo, histórico e documento, separe o que é busca do que é cálculo: busca pode morar no disco e subir só quando falta; raciocínio fica na placa.
- Quem rodar e encontrar problema pode abrir um relatório no repositório do LiteRT-LM no GitHub, em github.com/google-ai-edge/LiteRT-LM, onde a equipe coleta o feedback de execução.

Fonte: <https://github.com/google-ai-edge/LiteRT-LM>

## Além do vídeo

- A Q4 (Day-0) também está no repositório, no arquivo qwen4-35b-a3b.litertlm, com 27,4 GiB em disco e 16,9 GiB na GPU, para Macs de 32 GB ou mais e GPUs RTX de 24 GB.
- O contexto máximo de 1 milhão de tokens é o mesmo nas três variantes e é controlado pela flag --max-num-tokens; o contexto padrão da Q2 é 128K.
- Há flags para modo de raciocínio e para anexar imagens: --thinking e --attachment=image.png, com leitura de capturas de tela, recibos, tabelas, gráficos e código.
- O LiteRT-LM usa ML Drift com --backend=gpu, que dá Metal nativo no Apple Silicon e WebGPU em Windows, Linux e web; em NVIDIA RTX, o caminho é o plugin TensorRT-RTX com --backend=npu.
- A API local aceita clientes compatíveis com OpenAI como Hermes Agent, o Google Antigravity SDK, o Open WebUI e qualquer outro cliente compatível.
- A licença dos arquivos convertidos e do runtime LiteRT-LM é Apache 2.0, sem dados de treino adicionados.
- Em Linux, o backend npu do servidor é gravado em ~/.litert-lm/config.json; no Windows, em PowerShell, o mesmo conteúdo é escrito com '{"default": {"backend": "npu"}}' | Out-File -Encoding ascii.
- Depois de importado, o modelo no RTX é executado direto pelo nome curto: litert-lm run qwen4-q2 --backend=npu.
- Um requisito de versão do runtime aparece na ficha do modelo: litert-lm-nightly >= 0.21.0.dev20261213.
