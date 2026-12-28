# O Puli 1.5 pensa antes de responder e ocupa 6,9 GB no teu Mac

_2026-12-28 · noticia_

Esta apostila explica o Loyal Puli 1.5, a build ternária de 30B que a Loyal AI publicou para rodar no próprio computador: 6,9 GB de download, 27,85 bilhões de parâmetros, contexto de 131.072 tokens, raciocínio antes da resposta e chamadas de ferramenta pelo próprio chat template. Ela mostra como o pacote encolhe tanto, onde cada byte fica, o que significam os 95% e os 90% divulgados e onde terminam as medições da Loyal. Depois de ler, você sabe baixar o pacote com o comando oficial, escolher a rota adequada ao teu hardware (Apple silicon, GPU CUDA, llama.cpp com GGUF ou API local com vLLM), copiar e colar os comandos de cada rota e medir velocidade e memória na tua própria máquina. Você também sabe o que a licença No Anthropic v1.0 veda, o que a seção 10 exige em matéria de crédito e quais cuidados tomar antes de ligar o modelo a e-mail e agenda.

## Como usar esta lista

O assunto é um lançamento concreto: O Loyal Puli 1.5, uma build ternária do modelo Muse Glimmer 1.5 30B, da Meta, publicada pela Loyal AI no Hugging Face para rodar localmente. A ficha técnica anuncia download de 6,9 GB, contexto de 131.072 tokens, pesos guardados como -1, 0 ou +1, raciocínio antes de responder e chamadas de ferramenta pelo chat template, em versão de texto somente.

A parte prática vem em lista porque há rotas diferentes para o mesmo pacote, e cada uma tem requisito próprio de hardware, disco e comportamento. Mac, CUDA e vLLM partem do download em glimmer-ternary-v1; o vLLM o desempacota para 16 bits. O llama.cpp usa arquivos GGUF, de outro repositório. Em todas, quem roda o modelo é você, não um provedor externo. O que muda é o executor: ele define memória, velocidade, opções e o que aparece na tela.

Sirva-se da lista assim: Entenda primeiro a parte conceitual, que explica por que o pacote é pequeno, e depois vá direto à rota do teu equipamento. As seções finais tratam do que conferir antes de confiar nos números, da licença e do crédito obrigatório.

- Serve para quem quer rodar um modelo de raciocínio e ferramenta na própria máquina, sem enviar o prompt a um provedor de modelos.
- Serve para quem precisa comparar custo de disco, custo de memória e comportamento antes de decidir entre Mac, GPU CUDA, llama.cpp ou vLLM.
- Serve para quem vai levar o modelo para dentro de uma equipe e precisa justificar números medidos localmente, e não os números publicados pela Loyal.
- Não substitui a medição no teu hardware: As cifras de velocidade e memória divulgadas vêm de uma máquina específica, com um cenário de teste específico.

## Por onde começar

![Baixe, escolha o executor; chat.py e unpack.py conferem os arquivos contra SHA256SUMS](figuras/02-por-onde-comecar.png)

_Baixe, escolha o executor; chat.py e unpack.py conferem os arquivos contra SHA256SUMS_

Mac, CUDA e vLLM partem do mesmo download; o llama.cpp usa GGUF de outro repositório. Baixe o pacote e escolha o executor: quem decide a rota é o teu hardware, não a preferência de formato.

1. Baixe o pacote do Puli 1.5 com o comando publicado no card. Resultado esperado: os arquivos caem numa pasta única chamada Puli1.5, e é nessa pasta que os scripts rodam.
2. Mantenha os arquivos juntos nessa pasta única. Resultado esperado: os carregadores do repositório encontram tudo; o formato glimmer-ternary-v1 abre só nesses carregadores.
3. Confira os arquivos antes de carregar. Resultado esperado: o chat.py compara cada arquivo com a lista de integridade SHA256SUMS antes de carregar, e o unpack.py faz a mesma conferência antes de rodar, sem erro de divergência.
4. Abra os scripts e leia o que eles fazem antes de executar a primeira linha. Resultado esperado: você sabe que a conferência de integridade compara os arquivos à lista, o que não certifica autoria, segurança nem ausência de conteúdo malicioso.
5. Rode uma única frase curta pela rota do teu equipamento. Resultado esperado: uma resposta final em texto, e a partir daí você mede tokens por segundo e memória no teu hardware, porque os números publicados são da máquina da Loyal.

```
hf download LoyalAI/Loyal-Puli-1.5-30B --local-dir Puli1.5
```

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## O que é o Loyal Puli 1.5

O Loyal Puli 1.5 é uma build ternária do Muse Glimmer 1.5 30B, modelo da Meta Superintelligence Labs lançado em dezembro de 2026 sob a Apache License 2.0. O primeiro Loyal Puli foi construído sobre o Muse Glimmer 30B; o Puli 1.5 migra para a base mais nova mantendo o mesmo tamanho de faixa. A equipe alterou os pesos e deixou de fora as partes de visão, e o card descreve o resultado como texto somente.

O nome diz 30B e a ficha traz 27,85 bilhões de parâmetros. A janela de contexto declarada é de 131.072 tokens, e ela conta entrada e resposta juntas: prompt longo e resposta longa disputam o mesmo limite.

O comportamento anunciado tem duas peças. A primeira é o raciocínio antes de responder, em quatro níveis de força escolhidos por quem chama. A segunda é a chamada de ferramenta pelo próprio chat template: o modelo produz pedidos estruturados quando o app fornece as ferramentas e depois lê as respostas delas. Isso faz do Puli 1.5 um modelo pensado para trabalho de assistente, e não um assistente de e-mail e agenda já montado.

- Download do pacote: 6,9 GB na chamada do card, 6,98 GB na tabela de tamanho, em gigabytes decimais de disco.
- Parâmetros: 27,85 bilhões na build de texto.
- Contexto: 131.072 tokens, entrada e resposta juntas.
- Formato: Pesos ternários, com parte do pacote em 4 bits, parte em 3 bits e o resto em 16 bits.
- Capacidades declaradas: Raciocínio antes da resposta e chamadas de ferramenta via chat template.
- Modalidade: Texto somente; as partes de visão da base ficaram fora.
- Licença: As modificações da Loyal sobre os pesos estão sob a No Anthropic License v1.0; a base Muse Glimmer 1.5 30B continua sob a Apache License 2.0.
- No Hugging Face Hub, na consulta de 26/12/2026: 853 downloads no último mês, 71 curtidas, 2 finetunes, 5 quantizações e 2 Spaces usando o modelo.
- A API do Hub registra a criação do repositório em 24/12/2026.
- O modelo não está implantado nos Inference Providers do Hub, o que não impede hospedar num serviço próprio nem prende a instalação à tua máquina.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Rodar local é escolher para quem vai o teu texto

Um modelo servido por API remota obriga uma etapa que incomoda muita gente: o prompt inteiro sai da tua máquina e entra no servidor de outra empresa. Rodar local derruba essa etapa. O ganho honesto cabe numa frase: tu escolhes para quem vai o teu texto.

Isso não significa que o dado ficou preso. Conectores, sincronização de arquivos, serviços externos e permissões de contas continuam podendo transmitir dados do mesmo jeito, agora por outro caminho. A privacidade vem do que efetivamente sai da tua máquina, e não do fato de o modelo estar rodando em casa.

Na prática, a decisão se divide em duas camadas. A primeira é técnica: quais integrações estão ligadas e para onde elas enviam o quê. A segunda é de política: se a tua equipe ou o teu cliente exige registro de auditoria, o arquivo de log, e não a boa intenção, é o que sustenta a escolha. Um modelo local não produz esse registro sozinho.

Vale lembrar o recorte: Rodar os pesos na tua máquina diz onde o cálculo acontece. Diz menos sobre confidencialidade, porque um app que conversa com um serviço de e-mail ou de agenda faz chamadas de rede independentemente de onde o modelo está.

- Ponto de atenção 1: Liste os conectores ativos antes de colar qualquer texto sensível no modelo.
- Ponto de atenção 2: O que sai da máquina passa a ser decisão tua, então registro de acesso e revogação de permissão também passam a ser.
- Ponto de atenção 3: A base do modelo vem de outra empresa, com política de uso própria, e a build tem licença própria; as duas coisas valem ao mesmo tempo.

## Três valores por peso: como o ternário funciona

Quantizar é guardar os números de um modelo com menos bits do que a precisão original, aceitando um pouco de erro em troca de espaço e de memória. A aposta da Loyal foi o extremo dessa escada: quase todo peso do Puli 1.5 é armazenado como -1, 0 ou +1, o chamado ternário. Das projeções de atenção e das camadas de MLP, são 24,99 bilhões de pesos nesse formato.

A leitura fácil desse dado é errada. Não é o modelo inteiro reduzido a três números, porque cada valor ternário chega acompanhado de uma escala e de ganhos, que devolvem amplitude e resolução ao resultado. O pacote mistura precisões: as projeções ficam em ternário, as de chave e valor e a cabeça de saída vêm em 4 bits, os embeddings em 3 bits e o resto em 16 bits.

Imagine que uma foto em preto e branco com três tons precisa cobrir um céu com nuvens: os três tons sozinhos não resolvem, mas três tons combinados com um ajuste de brilho por região reproduzem a cena. É o papel da escala e dos ganhos.

Outra armadilha de leitura: Tamanho de disco não é tamanho de memória. O que encolhe em disco não encolhe igual na RAM. No caminho do Mac, a Loyal descreve os pesos ternários ocupando 2 bits cada na memória, o que é outra conta, feita pelo executor, e não o número de 6,9 GB da tabela.

- Ternário: Cada peso armazenado como -1, 0 ou +1.
- Escala e ganho: Valores que acompanham o ternário para recompor amplitude; sem eles, a compressão não funciona.
- Precisões misturadas no mesmo pacote: Ternário, 4 bits, 3 bits e 16 bits em partes diferentes.
- Disco e memória são contas separadas: A tabela de 6,98 GB é espaço em disco, em gigabytes decimais.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Os 6,98 GB por dentro

![Os totais da Loyal: 55,74 GB na comparação em 16 bits contra 6,98 GB no pacote, em gigabyt](figuras/06-os-6-98-gb-por-dentro.png)

_Os totais da Loyal: 55,74 GB na comparação em 16 bits contra 6,98 GB no pacote, em gigabyt_

A Loyal publica os totais da tabela de tamanho: 55,74 GB na comparação em 16 bits contra 6,98 GB no pacote. Dá mais ou menos oito vezes menor, tudo em gigabytes decimais de disco. Na chamada do card, o arredondamento vira 6,9 GB e 55,7 GB.

A tabela é o melhor antídoto contra a ideia de que o modelo inteiro virou três valores. As projeções ternárias dominam o pacote, mas uma parte relevante do que resta está em 4 e 3 bits, e essa parte é justamente a que segura a conversa e escolhe os tokens.

A comparação cobre a build textual, porque a equipe deixou as partes de visão da base fora do pacote. Quando alguém citar oito vezes menor, o recorte correto é disco, nessa build de texto, contra a mesma modelagem em 16 bits.

- 312 projeções de atenção e MLP, com 24,99 bilhões de pesos, em ternário: 5,59 GB contra 49,97 GB em 16 bits.
- Projeções de chave e valor, em 4 bits: 0,1 GB contra 0,35 GB. É a parte que carrega a memória da conversa.
- Cabeça de saída, em 4 bits: 0,71 GB contra 2,69 GB. É ela que produz a distribuição sobre os tokens possíveis.
- Embeddings de token, em 3 bits: 0,55 GB contra 2,69 GB. É a tabela que converte token em número.
- Pesos de normalização, tokenizer e carregadores, em BF16 e texto: 0,03 GB contra 0,03 GB.
- Total: 6,98 GB contra 55,74 GB, cerca de oito vezes menor, em disco e em gigabytes decimais.
- As projeções ternárias são as de consulta, de saída da atenção, de porta de atenção e as três de MLP, nas 52 camadas.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Os pesos -1, 0, +1 e o formato do arquivo

O tamanho vem dos formatos de poucos bits. A Loyal explica assim: quase todo peso é guardado como -1, 0 ou +1, e é isso que leva o modelo de linguagem, o tokenizer e o chat template a 6.9 GB. Outras partes usam 4 e 3 bits.

A consequência prática é operacional, e não matemática: o formato é próprio. Os arquivos usam o glimmer-ternary-v1, que só os carregadores do repositório da Loyal leem, e precisam ficar numa pasta única. Quem tenta apontar um carregador genérico para esse pacote não obtém uma erro elegante, obtém um arquivo que não abre.

Existe uma distribuição GGUF à parte, e ela não vem nesse download. Nessa trilha, o arquivo ternário TQ1_G depende de um patch publicado no próprio repositório GGUF: o llama.cpp comum não lê esse formato.

Há ainda um detalhe que explica por que algumas rotas são maiores. Os arquivos GGUF padrão e a rota do vLLM guardam os pesos sem rotação, como números normais, porque esses executores não aplicam em tempo de execução a escala por canal e a rotação de Hadamard da Loyal. Sem rotação, o mesmo conhecimento ocupa mais bytes.

- Ternário: -1, 0 ou +1 na maior parte dos pesos.
- Empacotamento: Os valores são armazenados compactados, não expandidos.
- Escalas e ganhos: Uma escala logarítmica e oito ganhos de 2 bits para cada grupo de 128 pesos.
- Base rotacionada: Cada matriz guardada numa base girada.
- Formato: Glimmer-ternary-v1, lido apenas pelos carregadores do repositório, com os arquivos numa pasta única.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## No Mac: puli_mlx.py rodando os pesos empacotados

Em Apple silicon, o script puli_mlx.py roda os pesos empacotados direto, mantendo os ternários em 2 bits cada na memória. É a rota mais direta para experimentar o modelo numa máquina só, sem converter nada e sem subir serviço.

A Loyal publicou a medição dessa rota em um M5 Max: pico de 9,6 GB de memória num chat curto, 54 tokens por segundo de saída e 0,5 segundo até o primeiro token, para uma resposta de 94 tokens diante de uma entrada de 163 tokens. Cada um desses números vale apenas naquele cenário: é um chat curto, num chip específico, e não um requisito mínimo universal nem o consumo com o contexto cheio de 131.072 tokens.

Como o sistema operacional e outros aplicativos também consomem memória, ter 10 GB livres não é garantia de nada. A mesma medição inclui a afirmação de que, nas duas entradas de teste da Loyal e com decodificação gulosa, a saída bateu token por token com o modelo em 16 bits, o que é um resultado daquele executor nessas duas frases, e não uma propriedade geral da quantização.

O comportamento de decodificação descrito no card é escolher sempre o token mais provável, salvo se você subir a temperatura. Antes de prometer desempenho para uma equipe, repita a medição na tua máquina.

- Começo: Instale o mlx-lm e aponte o script para a pasta Puli1.5.
- Opções documentadas: --strength para a força do raciocínio, --max-tokens para limitar a resposta e --file para ler o prompt de um arquivo, além de --temperature.
- Hardware: Um Mac com Apple silicon.
- Disco: 6,9 GB do pacote.
- Dependência do executor: Mlx-lm, em github.com/ml-explore/mlx-lm.

```
pip install mlx-lm
python Puli1.5/puli_mlx.py 'Answer in one sentence. Why does ice float?'
```

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Em GPU CUDA: chat.py e as opções do executor

Na rota de GPU, o chat.py roda os pesos empacotados diretamente numa única GPU CUDA, sem desempacotar nada. Os requisitos declarados são Python 3.11 ou mais recente, PyTorch, safetensors, Triton e um release do Transformers com suporte ao Muse Glimmer 1.5. O build da Loyal usou PyTorch 2.14, Transformers 5.25.1 e Triton 3.8 numa H200.

O pico de memória de vídeo medido nessa rota foi de 7,4 GB, naquela conversa curta em uma H200. Isso não prova funcionamento em qualquer placa de 8 GB: a cifra é de um cenário específico, num modelo específico de acelerador, e não um piso garantido.

O chat.py confere cada arquivo contra a lista de integridade SHA256SUMS antes de carregar. Essa conferência compara os arquivos à lista e, sozinha, não certifica autoria, segurança nem ausência de conteúdo malicioso: leia os scripts antes de rodar.

Há uma fragilidade assumida no próprio card. O runner empacotado chama operadores internos de FlashAttention do PyTorch, que podem mudar entre releases, então trocar a versão do PyTorch é uma mudança com risco de comportamento. Quanto à decodificação, o executor é guloso e segura a resposta até ela estar completa. Se a saída cai num loop exato, ele rebobina, bane o token que levou à repetição e continua; depois de cinco reparos, ou se o loop cruza a fronteira de mensagem, ele refaz a resposta uma vez, amostrando entre os 32 tokens principais a temperatura 0,8 com seed fixa. Prompts que pedem repetição literal pulam essa verificação.

As opções do executor, todas documentadas no card, são estas: --strength define a força do raciocínio em low, medium, high ou xhigh, com padrão low nessa rota; --max-tokens limita a resposta, e sem ele a resposta pode usar o resto do contexto de 131.072 tokens; --file lê o prompt de um arquivo; --prefill define quantos tokens do prompt passam pelo modelo de uma vez, com padrão de 1.024; --raw imprime a saída inteira, incluindo raciocínio e tokens especiais, enquanto fora do modo bruto o chat.py mostra só a resposta final. O texto de raciocínio que aparece no modo bruto não é auditoria confiável do que aconteceu dentro do modelo.

- Hardware: Uma GPU CUDA.
- Disco: 6,9 GB do pacote.
- Dependências: Python 3.11 ou mais novo, PyTorch, safetensors, Triton e Transformers com suporte ao Muse Glimmer 1.5.
- Uma nota de comportamento: Os quatro níveis de força vão do mais curto ao mais longo, e a Loyal não promete qualidade crescente a cada salto.

```
python Puli1.5/chat.py 'Answer in one sentence. Why does ice float?' --strength low --max-tokens 512
```

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Arquivos GGUF: o TQ1_G e as variantes comuns

Os arquivos GGUF ficam num repositório à parte, o LoyalAI/Loyal-Puli-1.5-30B-GGUF, e não exigem baixar o pacote antes. São cinco arquivos, entre 7,6 e 29,6 GB, pensados para o llama.cpp e os aplicativos montados sobre ele.

A família menor guarda os pesos ternários empacotados em 7,6 GB, no tipo TQ1_G, e é a que mais se aproxima dos pesos em 16 bits. Ela roda no llama.cpp com o patch publicado pela Loyal no repositório GGUF, o llama.cpp-puli-tq1g.patch; o llama.cpp comum não lê esse arquivo. Menor tamanho não significa que todo formato e toda GPU aceitem a variante.

A família maior tem os tipos comuns Q8_0 em 29,6 GB, Q6_K em 22,9 GB, Q5_K_M em 19,8 GB e Q4_K_M em 16,9 GB. Eles rodam em qualquer llama.cpp recente com suporte ao Muse Glimmer, adicionado em agosto de 2026 e testado no build 13449. Nesses arquivos os pesos voltam desrotacionados, como números normais, e por isso ocupam mais espaço que o ternário.

Depois do servidor de pé, o llama-server expõe uma API compatível com a da OpenAI em http://127.0.0.1:8080/v1 e separa as partes da resposta: o raciocínio vem em reasoning_content, a resposta em content e as chamadas de ferramenta em tool_calls. O parâmetro reasoning_effort aceita low, medium, high e xhigh, e fica em xhigh se você não passar nada. A configuração própria de amostragem do modelo é temperatura 1,0, top-p 0,95 e top-k 64, e o contexto é de 131.072 tokens, com -c definindo quanto o llama.cpp reserva.

- Começo: Clone o llama.cpp, aplique o patch da Loyal e rode o arquivo TQ1_G pelo servidor.
- Dependências: Git, cmake, huggingface-cli com o comando hf disponível.
- Repositório dos arquivos: LoyalAI/Loyal-Puli-1.5-30B-GGUF.
- Projeto do executor: Github.com/ggml-org/llama.cpp.
- Disco: 7,6 GB no TQ1_G, 16,9 a 29,6 GB nas variantes comuns.

```
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
git checkout b13449
hf download LoyalAI/Loyal-Puli-1.5-30B-GGUF llama.cpp-puli-tq1g.patch --local-dir .
git apply llama.cpp-puli-tq1g.patch
cmake -B build && cmake --build build -j --config Release
build/bin/llama-server -hf LoyalAI/Loyal-Puli-1.5-30B-GGUF:TQ1_G --jinja -c 32768
```

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF>

## Desempacotar para o vLLM

Desempacotar reconstitui os pesos quantizados numa representação padrão de 16 bits, a BF16, que executores genéricos como o vLLM conseguem carregar. É uma conversão de formato, e não uma restauração: os pesos originais da base não voltam, porque a quantização já levou informação embora.

O custo aparece em duas linhas. Na GPU, o caminho desempacotado pede um setup que caiba o modelo de 16 bits, e a memória precisa segurar os pesos convertidos, o cache de contexto e a sobrecarga do servidor, três contas que somam mais que o tamanho dos pesos.

O unpack.py confere todos os arquivos contra a lista de integridade SHA256SUMS antes de trabalhar e roda na CPU; para usar a GPU, acrescenta-se --device cuda. É a rota indicada quando o objetivo é servir uma API, e não quando o objetivo é experimentar o modelo numa máquina só.

- Hardware: Um setup de GPU que acomode o modelo em 16 bits, ou CPU para o próprio desempacotamento.
- Disco: 6,9 GB do pacote mais 56 GB para a cópia desempacotada.
- Dependências: Torch e safetensors instalados no mesmo ambiente que vai rodar o script.

```
pip install torch safetensors
python Puli1.5/unpack.py ./Puli1.5-bf16
```

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## A API local no formato da OpenAI

Com a pasta Puli1.5-bf16 pronta, o vLLM sobe uma API local no formato da API da OpenAI para chat. Isso é o que permite apontar clientes existentes para o modelo, desde que o cliente aceite trocar o endereço base. O projeto do executor fica em github.com/vllm-project/vllm.

Os parâmetros do comando do card dizem o que a rota exige: --served-model-name define o nome usado nas chamadas, --language-model-only carrega só o modelo de linguagem, sem as partes de visão, fora do pacote, --max-model-len 131072 pede a janela inteira e --host 127.0.0.1 amarra o serviço à máquina local.

Se o cache de chave e valor não couber na memória, o caminho é baixar o --max-model-len, isto é, atender com contexto menor de propósito. O contexto máximo não roda em qualquer hardware, e um servidor que sobe para depois falhar na primeira conversa longa é pior que um servidor com limite declarado desde o início.

O endereço de escuta local significa exatamente isso: a API não fica visível para a equipe na rede. Publicar esse serviço para outras máquinas pede configuração, autenticação e autorização adequadas, e essa parte não vem resolvida no exemplo.

Os padrões de geração documentados são temperatura 1,0, top-p 0,95 e top-k 64, com força máxima do raciocínio salvo ajuste por requisição. A força pode ser mudada em cada chamada, e cabe a você checar o encaixe no teu hardware e no teu cliente, porque nem todo cliente, recurso ou chamada de ferramenta entra de primeira: configure o endereço no cliente e integre as ferramentas antes de testar.

- Pré-requisito: A pasta desempacotada em ./Puli1.5-bf16.
- Endereço: Http://127.0.0.1:8000/v1, local por padrão.
- Ajuste de memória: Reduzir --max-model-len quando o cache de chave e valor não couber.

```
vllm serve ./Puli1.5-bf16 \
  --served-model-name puli1.5 \
  --language-model-only \
  --max-model-len 131072 \
  --host 127.0.0.1
```

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## A primeira chamada na API

O teste abaixo é o do próprio card: Uma pergunta curta, com a força do raciocínio passada em chat_template_kwargs.reasoning_effort. Ele existe para confirmar três coisas de uma vez: que o servidor respondeu, que o nome do modelo atendido é o declarado no --served-model-name e que o campo da força de raciocínio é aceito sem erro.

- [ ] A chamada devolve resposta em texto no endereço http://127.0.0.1:8000/v1/chat/completions usando o modelo puli1.5: o servidor está de pé e o nome atendido está certo.
- [ ] Se o cliente reclamar do campo reasoning_effort, o encaixe é de formato de requisição, não do modelo: a força aceita low, medium, high e xhigh e vai por chat_template_kwargs.
- [ ] Na rota llama.cpp, o raciocínio chega separado em reasoning_content, a resposta final em content e as chamadas de ferramenta em tool_calls: é assim que você confere se o template de ferramenta está sendo parseado.
- [ ] No chat.py, a resposta aparece inteira no fim, porque o executor é guloso e segura a saída até completar. Com --raw, entram também os tokens especiais e o texto de raciocínio, que não é auditoria confiável do que ocorreu no modelo.
- [ ] Se a resposta vier truncada, o limite estava baixo: --max-tokens corta a saída, e sem ele a resposta pode consumir o resto do contexto de 131.072 tokens.
- [ ] Para comparar qualidade entre rotas, use a mesma frase curta em cada uma e leia o texto final. A igualdade token a token reportada pela Loyal vale para as duas entradas de teste dela, com decodificação gulosa, e não para qualquer prompt.

```
curl http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{ "model": "puli1.5", "messages": [{"role": "user", "content": "Answer in one sentence. Why does ice float?"}], "chat_template_kwargs": {"reasoning_effort": "low"} }'
```

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Os números dos sete testes

![No teste de várias chamadas de ferramenta de uma vez: 91,0 do Puli 1.5, 64,0 do Puli e 92,](figuras/14-os-numeros-dos-sete-testes.png)

_No teste de várias chamadas de ferramenta de uma vez: 91,0 do Puli 1.5, 64,0 do Puli e 92,_

A Loyal rodou o Muse Glimmer 1.5 em 16 bits e o Puli 1.5 no mesmo harness, com os mesmos prompts e as mesmas seeds, deixando cada resposta ir até 64 mil tokens. A coluna que ela chama de kept é a fatia da pontuação da base que ficou no modelo ternário, e não uma taxa de acerto. O Puli 1.5 fica atrás da base nos sete testes, com kept entre 99% e 81%, e melhora em relação ao primeiro Puli em todos eles, em até 27 pontos.

A maior diferença absoluta aparece no teste que pede várias chamadas de ferramenta de uma vez: 91,0 do Puli 1.5 contra 64,0 do Puli e 92,0 da base completa, o que em casos é 91 de 100 contra 92 de 100. O 64,0 é o número publicado no card do Puli original, que ainda rodava sobre a base anterior da Meta, e a Loyal não isola o efeito da troca de base das demais diferenças da conversão.

Leia cada linha com o recorte em mente: Em qual teste, contra qual modelo, sob as condições do harness da Loyal e medido pela própria Loyal.

- Underdog Tool Bench, várias chamadas de ferramenta de uma vez: 91,0 contra 92,0 da base e 64,0 do Puli, com 99% retidos. São 100 casos, sendo 62 paralelos e 38 paralelos múltiplos.
- Underdog Bench, chamada de ferramenta: 87,5 contra 91,7 da base e 78,3 do Puli, com 95% retidos. São 120 casos, 24 de cada um dos cinco tipos derivados do BFCL: simple, multiple, parallel, parallel multiple e irrelevance.
- IFEval, seguir instrução: 88,2 contra 93,7 da base e 84,3 do Puli, com 94% retidos. É acerto por prompt em critério folgado, sobre 541 prompts.
- Τ²-bench, resolver problema do usuário: 82,4 contra 91,0 da base e 80,6 do Puli, com 91% retidos. Na v0.2.0, são 278 tarefas de companhia aérea, varejo e telecom, uma tentativa avaliada por tarefa, com 229 resolvidas pelo Puli 1.5 contra 253 do modelo completo.
- HumanEval+, escrever código: 82,9 contra 93,9 da base e 76,2 do Puli, com 88% retidos. No EvalPlus 0.3.1, são 164 tarefas, com 136 aprovadas contra 154.
- MuSR, raciocinar sobre histórias longas: 65,5 contra 79,4 da base e 61,8 do Puli, com 83% retidos. É a média das três seções, sobre 756 perguntas.
- Τ³-bench, completar tarefas, com banking no meio: 66,3 contra 81,8 da base e 62,0 do Puli, com 81% retidos. Na v1.0.1 são 374 tarefas, com 248 resolvidas contra 306, e a tarefa 5 do banking fica de fora para os dois modelos.
- Nos testes, uma resposta vazia conta como falha.
- O Underdog Bench e o Underdog Tool Bench são testes próprios da Loyal, montados a partir de tarefas do BFCL e marcados com asterisco no card.
- Em 6,98 GB contra 55,74 GB, a economia de disco é de cerca de oito vezes, e as notas acima são da build de texto, sem as partes de visão.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Como ler 95% e 90%

Os dois percentuais que circulam com o lançamento são contas diferentes, e nenhuma das duas é taxa de acerto. O 95% do teste de chamadas de ferramenta é a relação entre 87,5 do Puli 1.5 e 91,7 da base. É a fatia da pontuação da base que ficou, medida nos 120 casos próprios da Loyal derivados do BFCL.

O 90% é outra conta: A Loyal dividiu cada nota pela nota da base em sete testes e arredondou. Como razão entre pontuações de benchmark, esse número não diz 90% da inteligência do modelo, nem 90% do trabalho resolvido sozinho num fluxo real. Ele só compara dois conjuntos de notas no harness da empresa.

Um exemplo ajuda a ver o buraco entre as leituras. O 66,3 contra 81,8 vem do τ³-bench v1.0.1, que inclui banking: como a prova tem outros domínios além do banco, a diferença não pode ser atribuída só ao domínio bancário. Da mesma forma, os 81% retidos nesse teste não dizem nada sobre a tua planilha ou o teu cliente.

O ponto de método serve para qualquer anúncio desse tipo: pergunte o que a fração divide, em qual conjunto de tarefas, com qual versão do benchmark, sob quais prompts e seeds e quem mediu. Se a empresa mediu a própria modificação contra a própria base, o número é comparável internamente e não é validação independente.

E há o recorte que costuma sumir das manchetes: os 105 e 110 aprovações do Underdog Bench vêm do teste interno de 120 casos de ferramenta. Não são validação de integrações reais de agenda e e-mail, que envolvem conectores, permissões e formatos que nenhum benchmark cobre.

- 95%: razão 87,5 por 91,7 no Underdog Bench, teste próprio, 120 casos de cinco tipos de chamada.
- 99%: razão 91,0 por 92,0 no Underdog Tool Bench, chamado de várias ferramentas de uma vez.
- 90%: média das razões entre sete notas, arredondada pela Loyal.
- Condições do harness: Mesmos prompts, mesmas seeds e até 64 mil tokens por resposta, medidos pela Loyal.
- Notas do Puli original: As publicadas no card dele, contra a base anterior da Meta, o que impede ler a diferença como efeito puro da quantização.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Ferramentas, conectores e o contexto de 131.072 tokens

Aqui vale ajustar o verbo que aparece nos anúncios: o modelo não chama ferramenta sozinho. Ele produz pedidos estruturados quando o aplicativo fornece as ferramentas disponíveis e depois lê as respostas que voltaram delas. A execução acontece fora do modelo, em código teu ou do app.

Por isso consultar e-mail e mexer na agenda pedem conectores, autorização e execução externa. Mudança relevante merece confirmação tua antes de acontecer, especialmente quando o modelo tem acesso a uma caixa de entrada real, onde um pedido mal interpretado apaga ou envia o que não devia.

O template de conversa é parte do pacote, e ele é onde a chamada de ferramenta acontece: as ferramentas entram descritas no prompt, o modelo escreve o pedido no formato esperado e o resultado volta como mensagem de ferramenta. Os quatro níveis de força também passam por ali, com o padrão xhigh quando o cliente não envia nada, e valores que controlam quanto o modelo pensa antes de responder.

A janela de contexto é de 131.072 tokens somando entrada e resposta, o que na prática significa que um prompt de dezenas de milhares de tokens reduz o espaço da resposta, e não o contrário. Rodar a janela inteira depende de memória: na rota do vLLM ela é o parâmetro --max-model-len, e na do llama.cpp é o -c do servidor.

Por fim, o Puli é só texto, porque a equipe deixou as partes de visão da base fora do pacote. Nada de anexar imagem ou vídeo esperando leitura: o pacote é de linguagem, tokenizer e template.

- O que o modelo faz: Gerar pedidos de ferramenta estruturados e ler as respostas desses pedidos.
- O que o aplicativo faz: Declarar as ferramentas, executar a chamada, cuidar da autorização e devolver o resultado na conversa.
- O que você faz: Exigir confirmação antes de mudanças relevantes e revisar o escopo de cada conector.
- O que o contexto mede: 131.072 tokens de entrada e resposta juntas, não 131.072 tokens de resposta livre.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Licença e crédito: a No Anthropic License v1.0

As licenças precisam ser lidas separadamente, porque há duas sobre o mesmo download. As modificações da Loyal sobre os pesos estão sob a No Anthropic License v1.0, e o modelo base Muse Glimmer 1.5 30B, da Meta, continua sob a Apache License 2.0, com a política de uso da Meta descrita no arquivo USAGE_POLICY.md da base. Os pesos derivados carregam a NAL.

As proibições vêm da seção 11 da NAL e não da Apache. Anthropic e suas subsidiárias não podem usar, reproduzir, modificar ou distribuir o Puli 1.5, e você também não pode fazer isso em nome delas. Integrar o modelo de caso pensado a fluxos automatizados com produtos da Anthropic está barrado, assim como fornecer pesos ou checkpoints. Usar o modelo, os pesos ou as saídas para treinar, avaliar ou melhorar esses produtos também é vedado, e Claude e Claude Code entram nessa lista.

A mesma seção 11 permite oferecer escolhas independentes de modelo. Ou seja, um produto que dá ao usuário modelos de fornecedores concorrentes pode incluir o Puli 1.5, respeitados os limites acima. Uma liberação com vedações nominais de concorrente não equivale a uma licença de código aberto irrestrita, e isso muda o encaixe em catálogos e políticas de compras.

A seção 10 não obriga só quem publica. Ela alcança uso privado ou comercial, quem executa o modelo e quem oferece acesso a ele, e traz requisitos específicos para uso via API e não assistido. Na versão original, a frase exibida é Powered by Loyal Puli 1.5 by Loyal. Nas versões modificadas, Based on Loyal Puli 1.5 by Loyal, descrevendo o que mudou. A obrigação vale para a interface, a linha de comando, os metadados e cabeçalhos da API e a documentação. Os direitos independentes da base Apache 2.0 seguem de pé.

- Antes de integrar, registre quem é a sua empresa em relação à vedação: a proibição alcança a Anthropic, subsidiárias e quem agir em nome delas.
- Antes de publicar um derivado, prepare a frase de crédito da seção 10 e a descrição das mudanças.
- Antes de treinar ou avaliar com as saídas do modelo, confira se o destino é produto Anthropic: nesse caso a seção 11 barra.
- Antes de oferecer o modelo como escolha num catálogo, leia a permissão da própria seção 11 para escolhas independentes.
- Fontes: A seção de licença do card e o arquivo LICENSE do repositório, além da licença Apache 2.0 da base Meta.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B/blob/main/LICENSE>

## Cuidados

Um modelo pequeno em disco é grande em consequências no primeiro teste real. As linhas abaixo reúnem cuidados para esse teste.

Some a isso uma regra de método: Tudo o que você leu em percentual nesta apostila foi medido pela Loyal no harness dela, e nada foi validado por terceiros. Os números de velocidade e memória vêm de uma máquina específica em um cenário curto. Trate como ponto de partida, não como especificação.

- Fato é o que está no card: Tamanho em disco, notas dos sete testes e as medições em M5 Max e H200. Hipótese é qualquer extrapolamento para outros aparelhos, tarefas longas ou as rotas onde o número não foi medido.
- Requisito de formato: O glimmer-ternary-v1 abre apenas nos carregadores do repositório da Loyal, e os arquivos precisam ficar numa pasta única. Separar os arquivos quebra a rota.
- Requisito de disco: A rota vLLM soma 6,9 GB do pacote mais 56 GB da cópia desempacotada. A rota GGUF fica entre 7,6 e 29,6 GB.
- Requisito de versão: A rota CUDA pede Python 3.11 ou mais novo, PyTorch, safetensors, Triton e Transformers com suporte ao Muse Glimmer 1.5; o TQ1_G pede o llama.cpp com o patch da Loyal, porque a versão comum não lê o arquivo.
- Instabilidade conhecida: O runner empacotado usa operadores internos de FlashAttention do PyTorch, que podem mudar entre releases. Anote a versão antes de subir para produção.
- Integridade tem limite: A conferência contra a lista SHA256SUMS compara os arquivos à lista e não certifica autoria, segurança nem ausência de conteúdo malicioso. Leia os scripts antes de executar.
- Memória enganosa: 9,6 GB de pico no M5 Max e 7,4 GB na H200 são de conversas curtas, e sistema e outros aplicativos também consomem memória. Dez gigabytes livres não são garantia, e o pico não é requisito mínimo.
- Contexto cheio não é padrão: 131.072 tokens é o limite somando entrada e resposta, e rodar no limite depende do teu hardware. Baixe o --max-model-len ou o -c quando o cache de chave e valor não couber.
- Modo bruto não é auditoria: O texto de raciocínio que aparece no --raw é saída do modelo, e não registro confiável do cálculo interno. O que entra em registro de auditoria é o prompt, a resposta final e a chamada de ferramenta.
- Rede: O endereço de escuta local do exemplo não publica a API para a equipe. Acesso remoto exige configuração, autenticação e autorização próprias.
- Licença: A seção 11 veda o uso pela Anthropic, subsidiárias e quem agir em nome delas, inclusive para treinar, avaliar ou melhorar produtos dela com as saídas do modelo. A seção 10 exige crédito mesmo em uso privado.
- Revisão humana: Mantenha confirmação humana em qualquer mudança que o modelo provoque em e-mail, agenda ou sistemas de terceiros, porque a chamada de ferramenta é gerada pelo modelo e executada por outro código.
- O que conferir antes de confiar num resultado: a força de raciocínio usada, o limite de tokens, a rota, a versão do executor e se a resposta vazia foi tratada como falha, como fazem os testes do card.

## Glossário

- Peso: Cada número aprendido dentro do modelo; somados, eles são a memória do que o modelo sabe.
- Quantização: Guardar os pesos com menos bits do que a precisão original, trocando exatidão por espaço e velocidade.
- Ternário: Representação em que o peso vale apenas -1, 0 ou +1.
- Escala logarítmica: Um fator que amplia ou reduz um bloco de pesos, permitindo que três valores representem grandezas diferentes.
- Ganho de 2 bits: Ajuste adicional, quatro valores possíveis, aplicado a subgrupos de pesos para refinar a escala.
- Base rotacionada (rotação de Hadamard): Guardar a matriz girada matematicamente, o que espalha a informação e reduz o dano do arredondamento.
- BF16: Representação em 16 bits com a faixa do formato de 32 bits, padrão em pesos de modelo grande.
- 4 bits e 3 bits: larguras intermediárias, usadas nas projeções de chave e valor, na cabeça de saída e nos embeddings.
- Token: A unidade de texto que o modelo lê e escreve; não corresponde a uma palavra.
- Contexto: Quantos tokens cabem na conversa somando entrada e resposta, aqui 131.072.
- Cache de chave e valor (KV cache): Memória que guarda o que o modelo já leu na conversa; cresce com o contexto e costuma estourar antes dos pesos.
- Prefill: A etapa em que o prompt todo entra no modelo de uma vez, antes da primeira palavra da resposta.
- Decodificação gulosa: Escolher sempre o token mais provável, sem sorteio; mesma entrada tende a dar mesma saída.
- Chat template: O molde que organiza papéis, mensagens, ferramentas e raciocínio no texto enviado ao modelo.
- Chamada de ferramenta: Pedido estruturado que o modelo escreve pedindo que um programa externo execute uma função.
- Conector: Peça de software que liga o modelo a um serviço real, como e-mail ou agenda, e que pode enviar dados para fora.
- GGUF: Formato de arquivo usado pelo llama.cpp para empacotar modelo e metadados.
- TQ1_G: Tipo de arquivo GGUF que guarda os pesos ternários empacotados da Loyal, de 7,6 GB.
- Empacotado: Rodar os pesos comprimidos direto no executor próprio, sem converter para 16 bits.
- API compatível com a OpenAI: Servidor local que responde no mesmo formato da API da OpenAI, permitindo reutilizar clientes existentes.
- Kept (retenção): fatia da pontuação do modelo completo que o modelo quantizado manteve num teste.
- Harness: O conjunto de código, prompts e sementes que executa um teste.
- Seed: Número que fixa o sorteio de amostragem, para repetir resultados.
- No Anthropic License v1.0 (NAL): Licença da Loyal sobre as modificações dela, com vedações nominais na seção 11 e exigência de crédito na seção 10.
- H200: Acelerador de GPU usado nas medições de CUDA da Loyal.
- M5 Max: Chip Apple usado nas medições de memória e velocidade da Loyal.

## Para onde ir depois

O caminho mais curto até ter juízo próprio sobre este modelo é de uma tarde: baixar o pacote, rodar uma frase, medir e só então falar em integrar. Comece pequeno, meça na tua máquina e ganhe controle antes de encostar na caixa de entrada.

- Baixe o pacote oficial e rode uma frase pela rota do teu equipamento, do jeito mostrado acima.
- Meça na tua máquina duas coisas: Tokens por segundo na resposta e memória de pico da conversa. O número da Loyal não é o teu.
- Teste resposta e chamada de ferramenta em texto fictício ou já autorizado, nunca em correspondência real no primeiro dia.
- Compare as rotas no teu hardware: Pacote direto no Mac ou na CUDA, GGUF no llama.cpp e vLLM depois do desempacotamento, cada uma com disco e memória próprios.
- Suba a força de raciocínio por degraus e cronometre: low, medium, high e xhigh mudam o tempo, e a Loyal não promete qualidade crescente a cada salto.
- Reproduza uma tarefa do teu trabalho com contexto grande e veja onde a janela de 131.072 tokens e o cache de chave e valor começam a doer.
- Antes de mexer na caixa de entrada, confira política da tua organização, a seção 11 e a seção 10 da licença e as permissões de cada conector.
- Leia os scripts puli_mlx.py, chat.py e unpack.py antes de confiar neles como instalação.
- Links para trabalhar: O card do modelo em https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B, os arquivos GGUF em https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF, a base em https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B, a licença em https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B/blob/main/LICENSE, o executor GGUF em https://github.com/ggml-org/llama.cpp, o da API em https://github.com/vllm-project/vllm e o do Mac em https://github.com/ml-explore/mlx-lm.

Fonte: <https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B>

## Além do vídeo

- A tabela do repositório GGUF mede a concordância com os pesos em 16 bits: o TQ1_G acerta o mesmo token principal em 99,4% das vezes, com divergência KL média de 0,0002, contra 98,8% e 0,0009 do Q8_0, 97,1% e 0,0032 do Q6_K, 95,9% e 0,0087 do Q5_K_M e 93,8% e 0,0196 do Q4_K_M.
- Essas notas saíram da comparação com um GGUF em 16 bits decodificado direto dos pesos empacotados, sobre 24 trechos de 512 tokens de texto de conversa, e o Q4_K_M foi quantizado com matriz de importância de 48 trechos de chat.
- No teste da Loyal, o GGUF em 16 bits bateu token por token com o Puli 1.5 servido pelo vLLM: os 40 tokens gulosos de uma entrada de teste e os 30 primeiros da outra, onde os dois divergem num empate apertado e chegam à mesma resposta correta.
- Medindo na rota llama.cpp com TQ1_G, um M5 Max com 48 GB gerou 40,7 tokens por segundo e leu o prompt a 771 tokens por segundo; em 32 núcleos de um servidor x86, a geração ficou em 10 tokens por segundo.
- Em 26/12/2026, o pacote principal registrava 853 downloads no último mês; os arquivos GGUF ficam em LoyalAI/Loyal-Puli-1.5-30B-GGUF.
- A base Muse Glimmer 1.5 30B é descrita pela Meta como transformer causal denso com codificador de percepção, com 52 camadas, dimensão oculta de 6.656, atenção agrupada 32/2, cabeças de 128, FFN SwiGLU de 19.968, vocabulário de 202.048 tokens e corte de conhecimento em 2026-02-28.
- A Meta documenta dois esquemas quantizados treinados por destilação consciente de quantização sobre a base, NVFP4 e INT4 com ativações INT8, com perda média de acerto esperada de 1,3% no NVFP4 contra 2,0% no INT4.
- A Meta publica também o muse-inference, um servidor HTTP local para apontar aplicativos existentes, com chamadas de ferramenta e multi-sessão.
- Os padrões de amostragem recomendados pela Meta para a base são os mesmos documentados para o Puli 1.5: temperatura 1,0, top-p 0,95 e top-k 64, com reasoning_effort de low a xhigh e padrão xhigh.
- A build ternária é registrada como a etapa sustain_0006 no arquivo pack.json do pacote.
- O script confere os arquivos contra o SHA256SUMS e depois desempacota na CPU por padrão, ou na GPU com --device cuda.
- Segundo a Loyal, os arquivos GGUF padrão guardam os pesos sem rotação, como números normais, e por isso ocupam mais espaço.
