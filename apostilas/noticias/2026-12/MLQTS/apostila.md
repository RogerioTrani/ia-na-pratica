# Por que 300 tokens por segundo só vale na RTX 5090

_2026-12-23 · noticia_

A Unsloth anunciou que o modelo Muse Glimmer 1.5, em versão compactada UD-Q4_K_XL, roda a 200 a 300 tokens por segundo numa RTX 5090 usando o Unsloth Desktop. Esta apostila explica o que esse número significa, por que ele depende da placa e do programa, e o que aparece nos relatos de quem testou em hardware mais modesto. Você vai entender quanto de memória o modelo precisa, qual versão escolher para a sua máquina e como instalar o Unsloth e o llama.cpp. No fim, você sabe medir a velocidade no seu próprio computador e identificar quais números valem para o seu caso.

## O fato

A Unsloth anunciou em uma discussão fixada na página do modelo Muse-Glimmer-1.5-30B-GGUF, no Hugging Face, que a versão UD-Q4_K_XL do modelo roda a 200 a 300 tokens por segundo numa RTX 5090 usando o Unsloth Desktop. A mesma publicação diz que o Unsloth é de código aberto e aponta o repositório no GitHub: github.com/unslothai/unsloth.

O modelo é o Muse Glimmer 1.5, um modelo de 30 bilhões de parâmetros da Meta Superintelligence Labs, com licença Apache 2.0. A página do Hugging Face que a Unsloth mantém traz as versões do modelo em formato GGUF, o formato de arquivo usado para rodar modelos no próprio computador. Ou seja: quem baixa esse arquivo recebe uma versão já adaptada para machine local, e não o arquivo original em precisão cheia.

Esse número de 200 a 300 tokens por segundo vem com um recorte explícito: uma placa RTX 5090 e o programa Unsloth Desktop. Nos comentários da mesma discussão aparecem outras placas, uma 7900 XTX, duas RTX 3060 de 12 GB, uma RTX 3090 usada e duas V100, com resultados bem diferentes. Ler o número sem o hardware ao lado é o erro mais fácil de cometer aqui.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF/discussions/17>

## Por que tokens por segundo importa

Um modelo de linguagem escreve a resposta em pedaços chamados tokens. Um token costuma ser parte de uma palavra ou uma palavra inteira, e é assim que se conta o que o modelo produz: não se conta em frases, se conta em tokens. Quando alguém diz que um modelo roda a 300 tokens por segundo, está dizendo quantos desses pedaços ele escreve por segundo naquele computador.

Essa medida é o que a pessoa sente na tela. Um modelo que escreve devagar obriga você a esperar enquanto lê uma frase só; um modelo rápido entrega a resposta quase inteira antes de você terminar de ler o pedido. Por isso a velocidade aparece como o principal argumento quando alguém quer rodar um modelo grande fora da nuvem: o tamanho do modelo é o que define a qualidade e a memória que ele ocupa, e a velocidade é o que define se o uso no dia a dia é confortável.

Rodar local muda também quem controla a máquina. Não é um serviço remoto decidindo por você: o modelo roda no seu hardware, e é o seu hardware que determina a velocidade. A consequência direta é que o mesmo arquivo, o mesmo modelo e o mesmo programa produzem números muito diferentes em máquinas diferentes, exatamente o que os comentários dessa discussão mostram.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF/discussions/17>

## O programa: Unsloth Desktop

O Unsloth Desktop é o aplicativo que aparece no anúncio como o lugar onde os 200 a 300 tokens por segundo foram medidos. O próprio repositório do projeto o descreve como o primeiro aplicativo de desktop para rodar e treinar modelos, e lista suporte a Windows, Linux, WSL e macOS, além de configurações com múltiplas placas de vídeo, GPUs NVIDIA, AMD e Intel, CPUs e o backend Vulkan.

Isso importa para a leitura do número: O anúncio não mediu o modelo 'em uma RTX 5090' de forma genérica, mediu o modelo numa RTX 5090 rodando dentro de um programa específico. O mesmo projeto também oferece outras formas de uso, o Unsloth Studio, uma interface web, e o Unsloth Core, a versão baseada em código —, mas o caso anunciado é o aplicativo de desktop.

A instalação é feita pelo repositório oficial no GitHub, que traz botões de download por sistema operacional e também comandos de instalação. Como o anúncio aponta exatamente para esse repositório, ele é o ponto de partida para quem quiser reproduzir o teste.

Fonte: <https://github.com/unslothai/unsloth>

## Antes de começar: quanto de memória o modelo precisa

O ponto de partida é a memória. A documentação do modelo na página do Hugging Face orienta a somar a RAM e a VRAM disponíveis da máquina, ou usar a memória unificada num Mac, e dá uma faixa estimada por nível de compactação: 12 a 14 GB em 2-bit, 14 a 15 GB em 3-bit, 17 GB em 4-bit, 20 a 22 GB em 6-bit e 34 GB em 8-bit. A versão citada no anúncio, UD-Q4_K_XL, é a de 4-bit e ocupa 15,7 GB de arquivo.

A própria documentação avisa que essas estimativas são baseadas no Muse Glimmer 1.0 para conversas curtas e que o tamanho do arquivo GGUF deve ser conferido antes de baixar. Se os pesos passarem da memória disponível, o offloading para o disco deixa a geração mais lenta, e aí o número de tokens por segundo desaba. Também é preciso deixar margem para o cache de KV e para o projetor de visão quando o uso envolve imagens ou vídeo.

Quanto ao contexto, a orientação é começar com 8192 tokens para uma conversa curta e aumentar conforme a necessidade: o contexto completo de 1,048,576 tokens exige bem mais memória. Velocidade alta e contexto enorme são pedidos que competem entre si pela mesma memória.

- 2-bit: 12 a 14 GB de RAM mais VRAM estimados; arquivos UD-IQ2_XXS com 10,7 GB, UD-IQ2_XS com 11,5 GB, UD-IQ2_M com 12,3 GB e UD-Q2_K_XS com 12,4 GB.
- 3-bit: 14 a 15 GB estimados; UD-IQ3_XXS com 13,1 GB, UD-IQ3_M com 13,4 GB e UD-Q3_K_XL com 14,1 GB.
- 4-bit: 17 GB estimados; UD-IQ4_XS com 15,7 GB, NVFP4 com 16,4 GB e UD-Q4_K_XL com 15,7 GB, esta é a versão do anúncio.
- 6-bit e 8-bit: 20 a 22 GB e 34 GB estimados; UD-Q5_K_M com 19,2 GB, UD-Q6_K_XL com 26,2 GB e Q8_0 com 29,6 GB.
- 16-bit BF16: 55,7 GB de arquivo, a versão sem compactação.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF>

## O modelo: o que significa 30 bilhões de parâmetros

O '30B' do nome é 30 bilhões de parâmetros: os valores internos que o modelo ajusta enquanto aprende. A documentação da página do Hugging Face registra o total em cerca de 29,6 bilhões de parâmetros, já incluindo o encoder de visão, que tem cerca de 1,8 bilhão de parâmetros. A arquitetura é um transformer causal denso com 52 camadas, dimensão oculta de 6656 e vocabulário de 202.048 tokens.

'Denso' aqui significa que todos os parâmetros participam de cada resposta. Isso é o que torna o modelo previsível em custo de memória: não há como usar só uma fração dos pesos, então o tamanho do arquivo é o que precisa caber na máquina. Em compensação, é o que dá ao modelo capacidade de raciocínio em tarefas longas.

Os parâmetros são só metade da história. A outra metade é a compactação, chamada de quantização: trocar números de alta precisão por números mais curtos, com arquivos bem menores e alguma perda de qualidade. O nome UD-Q4_K_XL é justamente o rótulo de uma dessas compactações de 4 bits, feita pela Unsloth a partir dos modelos INT4 e NVFP4 com treinamento consciente de quantização da Meta, descritos na página como conversões de perda quase nula.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF>

## O que o modelo faz

O Muse Glimmer 1.5 é descrito como um modelo de visão denso de 30 bilhões de parâmetros para programação e para rodar agentes de IA localmente. Ele aceita texto, imagem e vídeo como entrada e gera texto. A mesma versão mantém o tamanho do 1.0 e acrescenta entrada de vídeo e uma janela de contexto de mais de 1 milhão de tokens, o que permite manter muitos arquivos de código, logs de teste e resultados de ferramentas na mesma conversa.

Três capacidades são destacadas. Trabalho em bases de código: o modelo pode percorrer um repositório, escrever uma correção e rodar testes. Uso de ferramentas: ele planeja uma tarefa, chama ferramentas em sequência e usa os resultados para decidir o próximo passo. Raciocínio controlável: dá para escolher entre low, medium, high e xhigh, e o padrão é xhigh, a documentação sugere low ou medium para perguntas rápidas e high ou xhigh para código, raciocínio complexo e chamadas de ferramenta em vários passos.

Os números que a Meta publica para o modelo são do modelo original, e a própria página avisa que os resultados variam com a quantização em GGUF. Em Terminal-Bench 4.1, a Meta reporta 34,9 para o 1.5 contra 0,5 para o 1.0. Em DeepSWE v1.1, o 1.5 marca 74,1 contra 63,0 do Qwen4-35B-A3B. São benchmarks de fábrica, medidos nas condições definidas pela Meta, e não testes de velocidade em hardware de usuário.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF>

## Os números

Cada número abaixo tem o seu recorte. Misturá-los é o que transforma uma boa notícia em uma expectativa errada.

- 200 a 300 tokens por segundo: a faixa anunciada pela Unsloth para o Muse Glimmer 1.5 UD-Q4_K_XL em GGUF, numa RTX 5090, rodando no Unsloth Desktop. É o único número do anúncio, e vale só naquele conjunto de placa e programa.
- 40 tokens por segundo: o que um usuário mediu numa 7900 XTX, placa da AMD. Ele escreveu que o resultado é exatamente o mesmo do llama.cpp obtido do git no dia anterior, ou seja, nesse hardware não houve ganho medido.
- 255,8 tokens por segundo de saída, com média acima de 255 e pico de 530: números publicados por outro usuário numa RTX 3090 de segunda mão que custou US$ 1.000, medidos no benchmark próprio dele com o llama.cpp, para um modelo denso de 30B.
- 197,3, 148,8 e 206,3 tokens por segundo de saída: os mesmos benchmarks do usuário nas tarefas Agent, Role Play e Research, respectivamente, com 27,5s, 18,3s e 46,2s de duração. Cada linha também traz um segundo número em tokens por segundo, rotulado como PP, medido pelo mesmo benchmark.
- 93,3% no LiveCodeBench: porcentagem de acerto citada por esse mesmo usuário na suíte completa de 1055 testes de código. É resultado de qualidade, não de velocidade, e vem do relato dele, não do anúncio.
- 67 tokens por segundo com 576 mil de contexto: o que outro usuário obteve com o llama.cpp usando layer split em duas RTX 3060 de 12 GB. Ele também aponta um setup em vLLM com o arquivo NVFP4 e o DFlash2 a 512 mil de contexto nas mesmas duas placas.
- 1,048,576 tokens de contexto: a janela máxima registrada na documentação do modelo, para a qual é preciso bem mais memória do que a de uma conversa curta.
- 15,7 GB: o tamanho do arquivo GGUF da versão UD-Q4_K_XL, com estimativa de 17 GB de RAM somada à VRAM para 4 bits.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF/discussions/17>

## Em outras placas, outros números

A primeira comparação que aparece nos comentários é a mais direta: numa 7900 XTX, o modelo rodou a 40 tokens por segundo, e o usuário escreveu que é exatamente o mesmo número do llama.cpp obtido do git no dia anterior. Nessa máquina, portanto, o ganho anunciado não apareceu. É um relato de usuário em comentários, não um teste reproduzido pela Unsloth, mas é o único dado disponível sobre essa placa.

Outro usuário descreveu um setup de duas RTX 3060 de 12 GB: 67 tokens por segundo com 576 mil tokens de contexto usando llama.cpp com layer split, além de um setup em vLLM com o arquivo NVFP4 e o DFlash2 a 512 mil de contexto. Ele mesmo avisa que, nesse caminho, a divisão de tensores entre as duas placas tem um bug por enquanto, layer split reparte o modelo por camadas entre as placas, e tensor split é a alternativa que ele marca como com problema.

Um terceiro comentário traz a comparação mais favorável ao hardware barato: uma RTX 3090 de segunda mão, de US$ 1.000, com média acima de 255 tokens por segundo e pico de 530 em tarefas de código, medidos no benchmark que o próprio usuário publicou, além de 93,3% no LiveCodeBench na suíte completa de 1055 testes. Ele compara esse resultado com o do qwen3.8 flash next sem trazer os números do concorrente, então essa parte é comparação de relato, não de medição lado a lado.

Um quarto comentário mostra o outro lado da moeda: alguém sem RTX 5090, com duas V100, diz que essas placas já rodam o qwen 4 a 70 tokens por segundo e que por isso não testou o modelo. Ou seja, para quem já tem uma máquina rodando bem outro modelo, o número novo pode não representar nenhuma mudança prática.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF/discussions/17>

## Onde está publicado

Os arquivos do modelo estão no Hugging Face, em huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF, com dezenas de versões em GGUF: das compactações de 2 bits em torno de 10 GB até o BF16 de 55,7 GB, passando por NVFP4, Q8_0 e os arquivos do drafter DFlash. A página também lista o encoder de visão e os pesos originais em BF16 como artefatos disponíveis.

O código do projeto está no GitHub, em github.com/unslothai/unsloth, e a Unsloth se declara de código aberto. O modelo em si tem licença Apache 2.0, segundo a documentação da página, e a Meta autoriza uso comercial e de pesquisa.

Quem preferir rodar sem o aplicativo da Unsloth pode usar o llama.cpp, o projeto de inferência em C/C++ que o próprio repositório descreve como having minimal setup and state-of-the-art performance on a wide range of hardware. Ele está em github.com/ggml-org/llama.cpp, sob licença MIT, e é o programa que aparece nos relatos de 7900 XTX, 3090 e RTX 3060.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF>

## O que muda para você

O anúncio é animador só se a sua máquina for parecida com a dele. Para a maioria das pessoas, o número em si importa menos do que o procedimento: escolher a versão que cabe na memória, rodar e cronometrar.

- Exemplo: Imagine que sua máquina tem 16 GB somando RAM e VRAM. A tabela da documentação pede 17 GB para a faixa de 4 bits, então a UD-Q4_K_XL de 15,7 GB ficaria muito apertada e o offloading para o disco deixaria a geração lenta. Nesse caso, uma versão de 3 bits, como a UD-Q3_K_XL de 14,1 GB, é a escolha que a estimativa apoia.
- Imagine que você tem uma RTX 5090. Aí o caso do anúncio se aplica diretamente: mesmo modelo, mesmo programa, mesma placa, e a faixa de 200 a 300 tokens por segundo é a que se espera ver.
- Imagine que você tem uma placa AMD de geração passada. O único dado disponível é o relato de 40 tokens por segundo numa 7900 XTX, igual ao llama.cpp do dia anterior, então a expectativa razoável é de desempenho próximo ao que você já tem, não de salto.
- Em todos os casos, o número que serve de decisão é o que aparece na sua tela depois de você rodar, porque velocidade depende da placa, do programa, da versão compactada e do tamanho de contexto usados juntos.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF>

## Instalar no Windows

O repositório oficial do Unsloth traz o comando de instalação para Windows pelo winget, que é o caminho indicado quando a proteção de ponto final bloqueia o script direto em PowerShell.

1. Abra o PowerShell no Windows e rode o comando abaixo. Resultado esperado: o instalador do Unsloth é baixado e executado, e o aplicativo passa a ficar disponível no sistema.
2. Depois de instalado, abra o aplicativo e confirme que ele abre e reconhece a sua placa de vídeo. Resultado esperado: a janela do Unsloth Desktop carrega e a GPU aparece listada como hardware disponível.

```
winget install --id UnslothAI.Unsloth -e
```

Fonte: <https://github.com/unslothai/unsloth>

## Instalar no macOS, Linux e WSL

Nesses sistemas, o repositório oficial traz um script de instalação único. Ele é o caminho indicado para macOS, Linux e WSL.

1. Abra o terminal e rode o comando abaixo. Resultado esperado: o script é baixado e executado, e o Unsloth fica instalado na máquina.
2. Alternativa sem comando: O repositório traz botões de download do aplicativo nativo por sistema, incluindo macOS (.dmg), Ubuntu em .deb, Ubuntu em .deb para ARM64 e AppImage para Linux. O resultado esperado é o mesmo: o aplicativo instalado.
3. Depois de instalar, abra o aplicativo e verifique se ele lista a sua GPU. Resultado esperado: a placa aparece entre os hardwares disponíveis, o que confirma que o programa vai usar a placa e não a CPU.

```
curl -fsSL https://unsloth.ai/install.sh | sh
```

Fonte: <https://github.com/unslothai/unsloth>

## Instalar o llama.cpp

O llama.cpp é a alternativa ao aplicativo da Unsloth e é o programa em que os relatos de outras placas foram medidos. O repositório oficial traz comandos de instalação e também binários prontos para quem não quer compilar nada.

1. No macOS, Linux ou WSL, rode o comando abaixo no terminal. Resultado esperado: o instalador é baixado e executado, e o llama.cpp fica disponível no sistema.
2. No Windows, o repositório indica baixar os binários prontos na página de releases do projeto. O resultado esperado é ter o executável na máquina sem precisar compilar.
3. Depois de instalar, confirme que o programa responde a um comando simples antes de baixarecarregar qualquer modelo grande. Resultado esperado: o executável é encontrado pelo terminal, o que evita confundir problema de instalação com problema de modelo.

```
curl -LsSf https://llama.app/install.sh | sh
```

Fonte: <https://github.com/ggml-org/llama.cpp>

## O que conferir

Três níveis de informação aparecem nesse assunto e não devem ser misturados. O anúncio da Unsloth traz um número para um hardware específico. Os comentários trazem relatos de usuários sobre outras placas. A documentação da página traz benchmarks publicados pela Meta sobre o modelo original. Cada um responde a uma pergunta diferente.

Os números de 255,8 tokens por segundo, pico de 530 e 93,3% no LiveCodeBench são autodeclarados: vieram de um usuário em comentário, com link para o benchmark que ele mesmo publicou. Não vêm do anúncio da Unsloth e não foram reproduzidos por terceiros na página. A comparação dele com o qwen3.8 flash next também é de relato, sem os números do concorrente. Use esses dados como indicação de que o hardware mais barato pode funcionar, não como meta medida.

Na própria documentação, alguns limites vale ler antes de confiar num resultado: as estimativas de memória são baseadas no Muse Glimmer 1.0 para conversas curtas; se os pesos ultrapassarem a memória disponível, o offloading deixa a geração lenta; a quantização pode afetar a qualidade da saída, especialmente em casos extremos; e no setup de duas RTX 3060 com llama.cpp existe um bug conhecido na divisão de tensores entre as placas.

- Recorte do número: 200 a 300 tokens por segundo só se aplica à UD-Q4_K_XL, na RTX 5090, no Unsloth Desktop. Repetir esse número para outra placa ou outro programa é extrapolar o anúncio.
- Memória antes de tudo: Some RAM e VRAM, confira o tamanho do arquivo GGUF e deixe margem para o cache de KV e o projetor de visão. Sem isso, o número de tokens por segundo não se sustenta.
- Contexto consome memória: Começar com 8192 tokens e aumentar aos poucos é o que a própria documentação recomenda; a janela de 1,048,576 tokens exige muito mais memória.
- Velocidade não é qualidade: Um número alto de tokens por segundo não diz nada sobre o acerto do modelo. O 93,3% no LiveCodeBench é uma medida de outra natureza.
- Se o uso envolve agentes e ferramentas, a documentação recomenda limitar o acesso a arquivos e serviços e pedir confirmação antes de ações irreversíveis, além de verificar chamadas de ferramenta e seus resultados, porque erros podem se acumular ao longo de vários passos.
- Modelo de linguagem pode errar fatos e tem desempenho que varia por idioma; a Meta avisa que não avaliou todos os idiomas dos dados de treinamento e que pessoas menores de 18 anos não devem baixar nem usar o modelo.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF>

## Glossário

- Token: Pedaço de texto que o modelo lê e escreve; a velocidade de um modelo é medida em tokens por segundo.
- Parâmetros: Os valores internos que o modelo ajusta enquanto aprende; '30B' significa 30 bilhões deles, e mais parâmetros ocupam mais memória.
- Modelo denso: Arquitetura em que todos os parâmetros participam de cada resposta, o que torna o tamanho do arquivo o fator direto de memória.
- GGUF: Formato de arquivo usado para rodar modelos no próprio computador, o formato em que o modelo está publicado no Hugging Face.
- Quantização: Compactação dos números do modelo para caber em menos memória; UD-Q4_K_XL é uma delas, de 4 bits, com 15,7 GB de arquivo.
- NVFP4 e INT4: Os dois formatos de 4 bits com treinamento consciente de quantização a partir dos quais as versões UD-Q4_K_XL e NVFP4 foram convertidas, segundo a página.
- VRAM: Memória da placa de vídeo, geralmente a mais rápida e a mais limitada de uma máquina.
- Contexto: A quantidade de texto que o modelo consegue considerar de uma vez; a janela máxima registrada é de 1,048,576 tokens.
- Cache de KV: Memória extra que o modelo usa para guardar o que já leu na conversa, e que cresce com o contexto.
- Offloading para o disco: Quando o modelo não cabe na memória e parte dos dados fica no disco, o que deixa a geração mais lenta.
- Layer split: forma de repartir um modelo entre duas placas por camadas, usada no relato das duas RTX 3060 de 12 GB.
- Tensor split: outra forma de repartir o modelo entre placas, apontada como com bug nesse setup.
- Llama.cpp: programa de inferência em C/C++ para rodar modelos localmente, disponível em github.com/ggml-org/llama.cpp.
- Unsloth Desktop: Aplicativo para rodar e treinar modelos no computador, usado no anúncio dos 200 a 300 tokens por segundo.
- Reasoning effort: nível de raciocínio escolhível entre low, medium, high e xhigh, com xhigh como padrão.
- DFlash-2: Modelo menor, de cerca de 2,8 bilhões de parâmetros, usado como drafter em decodificação especulativa para prever vários tokens de uma vez; é opcional e consome memória adicional.
- LiveCodeBench: Teste de programação citado nos comentários, com suíte completa de 1055 testes.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF>

## Para onde ir depois

O próximo passo é transformar o anúncio em medida própria. Escolha uma tarefa de texto que você repete toda semana, resumir anotações, arrumar um rascunho, e rode nela.

- Some a RAM e a VRAM da sua máquina e compare o total com a tabela de estimativas por nível de compactação, começando pela faixa de 3 ou 4 bits.
- Baixe a versão que caiba, confira o tamanho do arquivo na página do modelo no Hugging Face antes de transferredir o download e rode no Unsloth Desktop.
- Cronometre quantos tokens por segundo aparecem no seu teste com contexto de 8192 tokens e anote o resultado.
- Repita o teste com mais contexto e veja como a velocidade se comporta, já que a janela maior exige mais memória.
- Se preferir outro programa, instale o llama.cpp a partir de github.com/ggml-org/llama.cpp e compare o mesmo modelo nas duas ferramentas.
- Ajuste o reasoning effort: Comece em low ou medium para perguntas rápidas e suba para high ou xhigh em código e raciocínio complexo, como indica a documentação.
- Guarde o seu número como referência: Ele vale para a sua placa, o seu programa e a sua versão compactada, não o número da página.

Fonte: <https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF>

## Além do vídeo

- Os parâmetros de amostragem recomendados pela Meta para o modelo: temperature = 1.0, top_p = 0.95 e top_k = 64.
- Como ajustar o raciocínio na prática: Definir reasoning_effort na requisição ou passar chat_template_kwargs={"reasoning_effort": "high"} em runtime que suporte o chat template.
- Detalhes de arquitetura: 52 camadas, dimensão oculta 6656, padrão de atenção local e global repetindo, janela deslizante de 2048 tokens, 32 cabeças de consulta e 2 de chave, vocabulário de 202.048 tokens e corte de conhecimento em 28 de fevereiro de 2026.
- Entrada de vídeo e de tela como forma de uso: dar ao modelo uma gravação de tela de um bug junto com o código e pedir um teste que reproduza o problema.
- Decodificação especulativa com o DFlash-2: Um modelo menor de cerca de 2,8 bilhões de parâmetros prevê vários tokens por vez e o modelo principal os confere em paralelo; o drafter é opcional e usa memória adicional.
- A tabela completa de benchmarks da Meta, incluindo OSWorld v2.1 em 32,1, VideoMME v2 em 66,0 e Agents' Last Exam v1.1 com taxa de aprovação de 39,7, todos com a ressalva de que os resultados variam com a quantização.
- As outras formas de instalar o Unsloth: Homebrew com 'brew install --cask unsloth', instalação manual no Windows com 'irm https://unsloth.ai/install.ps1 | iex', Docker com a imagem unsloth/unsloth e a imagem separada unsloth/unsloth-rocm para AMD.
- Outros recursos do Unsloth listados no repositório: agentes e ferramentas, uso de navegador e desktop, sandboxing, busca e RAG, modelos de imagem e vídeo, acesso por LAN ou HTTPS e API compatível com OpenAI.
- Os artefatos extras publicados junto com o modelo: pesos originais em BF16, os formatos INT4 e NVFP4 da Meta, o drafter DFlash-2 e o encoder de visão ViT-G/14.
- O uso do llama.cpp para baixar e servir modelos direto do Hugging Face, com os exemplos do repositório para o Qwen3.5-0.8B-GGUF.
- A licença Apache 2.0 do modelo e a autorização de uso comercial e de pesquisa registrada na página.
- O histórico do projeto: Discussões totais na página do modelo e a coleção de 172 quantizações para o modelo de 30B.
