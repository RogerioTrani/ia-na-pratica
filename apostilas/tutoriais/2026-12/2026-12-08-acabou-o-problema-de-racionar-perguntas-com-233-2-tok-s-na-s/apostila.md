# Acabou o problema de racionar perguntas com 233,2 tok/s na sala

_2026-12-08 · tutorial_

Esta apostila ensina a subir o Qwen4-35B-A3B em FP8 em um único DGX Spark, usando o motor TensorFold, e a expor uma API compatível com a da OpenAI na sua rede local. Você vai clonar a receita, conferir Docker, driver e disco, criar o arquivo de ambiente, gerar a imagem do motor e subir o servidor. Ao final, saberá provar que a API responde, com a lista de modelos, uma pergunta curta e uma resposta em streaming. Também vai entender os números publicados (79,4 tok/s para uma requisição e 233,2 tok/s com dezesseis ao mesmo tempo) e o que cada um mede.

## O que você terá no fim

No fim deste guia você terá um servidor de IA rodando na sua máquina DGX Spark, respondendo pela rede local em http://0.0.0.0:8888/v1, com o id de modelo Qwen4-35B-FP8. Qualquer aplicativo que já converse com a API de um provedor de nuvem pode apontar para esse endereço interno.

A receita tem cinco passos de instalação e um de prova. Cada passo termina com uma checagem simples, para você saber se deu certo antes de seguir. O objetivo não é entender o motor por dentro, e sim seguir a ordem certa e conferir o resultado de cada etapa.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Como isso funciona

![Inferência: o modelo já treinado recebe a pergunta e gera a resposta.](figuras/02-como-isso-funciona.png)

_Inferência: o modelo já treinado recebe a pergunta e gera a resposta._

O modelo Qwen4-35B-FP8 é carregado na memória de uma máquina sua. O DGX Spark tem 128 GB de memória unificada, que é compartilhada entre a GPU e o sistema. Os pesos, o cache e as conversas dividem esse mesmo espaço. Por isso, a conta de memória importa tanto nesta receita.

O motor é o TensorFold, de Ash Hart, um programa de inferência de código aberto escrito em Zig, com kernels de CUDA e Metal. Inferência é o momento em que o modelo já treinado recebe uma pergunta e gera a resposta. Os kernels são rotinas escritas para um chip específico. Nesta receita, os kernels são feitos para o chip GB10 da Spark, identificado como sm_121. Por isso uma imagem genérica de mercado não serve, e a receita gera a imagem do motor na sua própria máquina.

O servidor expõe uma API compatível com a da OpenAI. Isso significa que os programas escritos para essa interface funcionam com o servidor local sem reescrita, bastando trocar o endereço. O custo deixa de ser uma cobrança por uso e passa a ser energia, disco e o tempo de carregamento do modelo.

Dois conceitos aparecem o tempo todo. O cache KV é a memória curta de cada conversa: quanto maior o contexto e mais conversas em paralelo, maior o cache. Nesta configuração, o cache usa precisão FP8, com cerca de 14,82 KiB por token. A decodificação especulativa, chamada aqui de DFlash2, usa um modelo rascunho menor e barato que propõe o texto, enquanto o modelo maior confere. A receita liga o DFlash2 por padrão e aceita o modo MTP embutido como alternativa.

Fonte: <https://github.com/ashhart/TensorFold>

## Os números que a receita publica

![Velocidade em prosa: 79,4 tok/s com uma requisição e 233,2 tok/s com 16.](figuras/03-os-numeros-que-a-receita-publica.png)

_Velocidade em prosa: 79,4 tok/s com uma requisição e 233,2 tok/s com 16._

Os números abaixo foram medidos em um DGX Spark, com o modelo Qwen4-35B-FP8, contexto de 512K, cache KV em FP8, temperature 0,7, top_k 20 e raciocínio ligado. Mudar qualquer uma dessas condições muda o resultado, então compare sempre com as mesmas condições.

- 79,4 tok/s em prosa, com uma requisição e DFlash2: é a velocidade de geração para uma conversa só. Tok/s significa tokens por segundo; um token é um pedaço de palavra.
- 233,2 tok/s em prosa, com 16 requisições e DFlash2: é a soma da velocidade de todas as conversas ao mesmo tempo. Cada conversa fica, em média, com cerca de 15,5 tok/s. O número agregado mede a máquina inteira, não o que você sente numa conversa só.
- 812 ms de TTFT com 16 requisições: TTFT é o tempo até o primeiro pedaço da resposta aparecer. Com uma requisição, o TTFT em prosa é de 93 ms.
- Nesse caso, a primeira palavra leva cerca de 6,22 s para aparecer.
- 70,9 tok/s em prosa, com uma requisição e o modo MTP embutido (DFLASH=0): é o número para comparar com o DFlash2. Em concorrência alta, o MTP pode ser mais rápido; isso está detalhado nos cuidados.
- O que não dá para concluir: um número de prosa não vale para código, e um número de uma requisição não vale para dezesseis. Velocidade de geração também depende do tipo de texto e da taxa de aceitação do rascunho.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Antes de começar

Você precisa de um NVIDIA DGX Spark (GB10, sm_121) com 128 GB de memória unificada, um driver CUDA 13.0 ou mais novo, o Docker com o NVIDIA Container Toolkit (o que permite usar a GPU dentro de um container) e espaço livre em disco. Os pesos do modelo e o drafter do DFlash2 ficam em ~/.cache/huggingface. O drafter tem cerca de 0,75 GiB, mas o modelo principal é bem maior, então confira o espaço livre antes de começar.

A receita pressupõe que esses itens já estejam instalados e funcionando. Se algum deles faltar, pare e resolva antes de seguir, porque o servidor não sobe sem a GPU visível para o container.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo a passo

1. 1. Clone a receita oficial para a pasta de trabalho do terminal. Resultado esperado: uma pasta da receita com README, scripts e arquivos de exemplo.
2. 2. Confira Docker, driver e disco com um container simples. Resultado esperado: o container roda e a placa aparece disponível dentro dele.
3. 3. Crie o arquivo .env na raiz da receita, só com o que muda. Resultado esperado: o arquivo é lido na subida, sem precisar recompilar nada.
4. 4. Gere a imagem do motor com o script da receita. Resultado esperado: a imagem tensorfold:source aparece na lista de imagens locais do Docker.
5. 5. Ensaie a subida com o modo de ensaio ligado. Resultado esperado: o comando do container é impresso, sem nada ser executado.
6. 6. Suba o servidor. Resultado esperado: o log anuncia o serviço saudável e o id Qwen4-35B-FP8 responde na porta 8888.
7. 7. Prove que a API responde, com a lista de modelos, uma pergunta curta e uma resposta em streaming. Resultado esperado: o nome do modelo volta na lista e a resposta chega pedaço a pedaço.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 1: clonar a receita

Rode o comando abaixo no terminal, dentro da pasta onde você quer trabalhar. Ele traz o repositório oficial da receita da Mia's AI Lab, com o script de subida, as instruções de configuração e os arquivos de verificação.

Depois de clonar, entre na pasta criada e leia a documentação inteira da receita, com os avisos, as observações e as pegadinhas. Isso importa porque o motor depende dos kernels feitos para o chip da Spark. Um improviso por fora, como trocar a imagem ou o script, costuma quebrar justamente nesse ponto. Confira se a pasta apareceu com os scripts, porque o próximo passo trabalha em cima deles.

```
git clone https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark.git
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 2: conferir Docker, driver e disco

Esta checagem vem antes de qualquer mudança. Ela confirma que o Docker enxerga a GPU. Rode o comando abaixo, que sobe um container simples com nvidia-smi, o programa que lista a placa de vídeo.

Se a placa aparecer para o container, o runtime da NVIDIA está funcionando. Se o comando falhar, ou se faltar CUDA 13.0 ou mais novo, ou o runtime da NVIDIA, pare aqui. A receita trata item obrigatório ausente como regra dura e não sobe com contorno.

Enquanto isso, confira duas outras coisas. Os 128 GB da memória unificada são divididos entre pesos, cache e conversas. E o espaço livre precisa caber o download do modelo e do drafter, porque tudo cai na pasta de cache do Hugging Face.

```
docker run --rm --gpus all nvidia/cuda:13.0.2-base-ubuntu24.04 nvidia-smi
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 3: criar o arquivo de ambiente

O arquivo .env diz ao script de subida o que mudar em relação aos padrões. Crie esse arquivo na raiz da receita e ponha apenas as variáveis que você quer alterar. Os padrões ficam em scripts/config.sh, e qualquer variável definida no .env sobrescreve o padrão, sem precisar recompilar.

Mantenha os padrões da receita, que são pesos em FP8, DFlash2 ligado, contexto de 524.288 tokens, 16 requisições em paralelo, cache KV em FP8 e visão ligada, com até 50 imagens. Uma das variáveis de ajuste é a porta, que pode ficar em 8888, valor padrão. A API escuta em 0.0.0.0:8888, por isso mantenha o servidor na sua rede local.

Repare no que pesa na memória. O cache KV é o que define quantas conversas cabem ao mesmo tempo. Com o padrão de 512K de contexto e 16 requisições, o cache usa 55,43 GiB, o que dá cerca de 3,89 milhões de tokens no total. Subir o contexto até 1.048.576 tokens (1M, o máximo suportado) é possível pela mesma variável, mas o custo de memória sobe junto.

Mantenha desligadas as variações opcionais de modelo e de profundidade recorrente. Ligar essas opções muda o que o servidor carrega, então só ative quando você souber o que quer. Com o arquivo pronto, passe para a próxima etapa.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 4: gerar a imagem do motor

O servidor roda dentro de um container, e esse container precisa do motor compilado para o chip GB10. Gere a imagem com o script oficial da receita, rodando o comando abaixo na raiz da pasta clonada.

A compilação pode levar um tempo. Ela termina quando a imagem tensorfold:source aparece na lista de imagens locais do Docker. Se essa imagem já existir no seu Docker, não reconstrua: a receita pede o rebuild só quando a imagem ainda não foi criada. Aproveite a espera para reler as notas de porta e de disco, porque a subida trabalha com esses limites.

```
./scripts/rebuild.sh
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 5: ensaiar a subida

Antes de subir de verdade, rode o ensaio com o modo de ensaio ligado, pelo comando abaixo. Ele imprime o comando do container sem executar nada. Assim você confere a porta, o volume e as variáveis com calma, antes de qualquer processo começar a rodar.

Se o comando impresso estiver de acordo com o seu .env, siga para a subida definitiva.

```
DRY_RUN=1 ./start.sh
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 5: subir o servidor

Agora suba o servidor com o script de partida. Ele baixa os pesos para o cache local, caso ainda não estejam lá, e abre a porta da API. O serviço fica escutando na porta 8888, na rede local, e não deve ficar exposto à internet.

A primeira subida demora de verdade. O carregamento dos pesos e o aquecimento das rotinas do chip levam tempo. Acompanhe o log do terminal até a mensagem de serviço saudável. Reiniciar no meio do caminho só joga o download para outra rodada, então não interrompa por impaciência.

```
./start.sh
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Provar que a API responde

Primeiro, peça a lista de modelos da API. Se o nome Qwen4-35B-FP8 voltar, a porta está de pé e o modelo foi registrado. Rode o comando abaixo em um terminal da própria máquina, porque o endereço 127.0.0.1 aponta para o servidor local.

```
curl http://127.0.0.1:8888/v1/models
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Pergunta curta

Agora mande uma pergunta curta pela rota de chat, no formato da API compatível com a da OpenAI. O campo model usa o id Qwen4-35B-FP8. O campo max_tokens define o limite de tokens da resposta. Dê espaço de sobra, porque o modelo pensa antes de responder, e um limite curto corta a frase no meio.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Resposta em streaming

O streaming entrega a resposta pedaço a pedaço, enquanto o modelo gera. É assim que um aplicativo de chat mostra o texto aparecendo na tela. Rode o comando abaixo com a opção -N, que desliga o buffer do curl, para ver os pedaços chegando.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Exemplo completo

Exemplo: você quer testar o servidor antes de conectar um aplicativo. Primeiro consulta a lista de modelos e confirma que Qwen4-35B-FP8 aparece. Depois envia a pergunta curta, com max_tokens 256, e lê a resposta inteira. Por fim, repete a mesma pergunta em modo streaming e observa os pedaços chegando um após o outro.

Se as três etapas funcionam, o servidor está pronto para o seu uso. O próximo passo é trocar a pergunta de teste pelo seu próprio caso, mantendo o mesmo endereço e o mesmo id de modelo.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Teste de pronto

Considere o servidor pronto quando todos os itens abaixo forem verdadeiros.

- [ ] A lista de modelos responde e mostra o id Qwen4-35B-FP8.
- [ ] A pergunta curta devolve uma resposta completa, sem cortar no meio.
- [ ] A requisição em streaming chega em pedaços, um após o outro, e não só no fim.
- [ ] Com uma requisição e DFlash2, a velocidade de prosa fica na mesma ordem dos 79,4 tok/s publicados. Se ficar muito abaixo, confira as condições da medição (modo, contexto e outras cargas na máquina) antes de concluir que algo está errado.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Erros comuns e cuidados

A GPU não aparece para o container. Pare antes do passo 3. Sem o runtime da NVIDIA e a GPU visível, a subida não é confiável.

CUDA abaixo de 13.0. A receita exige CUDA 13.0 ou mais novo. Com uma versão anterior, não suba o servidor.

A imagem já existe. Não reconstrua. O rebuild só é necessário quando tensorfold:source ainda não foi criada.

O primeiro boot parece travado. O carregamento dos pesos e o aquecimento são lentos. Siga o log até a mensagem de saudável antes de concluir que houve falha.

A resposta chega cortada. O modelo pensa antes de responder. Aumente max_tokens antes de culpar o servidor.

Opções opcionais ligadas por engano. Variações de modelo e de profundidade recorrente mudam o que é carregado. Desligue-as se você não as pediu.

Exposição à internet. A API escuta em 0.0.0.0:8888. Mantenha o servidor na rede local e não o exponha à internet.

Velocidade varia com o texto. Em texto criativo, a geração costuma ficar entre 55 e 65 tok/s. Em prosa estruturada e código, pode chegar a 75 a 86 tok/s ou mais. Em baixa aceitação do rascunho, ou em concorrência alta, o MTP embutido pode superar o DFlash2. Na prosa com oito requisições, o MTP marca 231,4 tok/s contra 190,1 tok/s do DFlash2.

Memória e disco. Pesos, cache e conversas dividem os 128 GB da memória unificada. Os pesos ficam em ~/.cache/huggingface. Apagar essa pasta obriga um novo download.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Parar o servidor

Para parar o servidor e remover o container, rode o comando abaixo. Os pesos baixados continuam no cache, então a próxima subida não precisa baixar tudo de novo.

```
./stop.sh
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Reiniciar com novas configurações

Depois de mudar o .env, reinicie o servidor com o comando abaixo. Ele usa as configurações atuais do scripts/config.sh e do .env, sem precisar recompilar a imagem.

```
./start.sh restart
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Glossário

- DGX Spark: computador da NVIDIA com GPU GB10 e 128 GB de memória unificada, usado aqui como servidor local.
- GB10 e sm_121: o chip da GPU e a versão de arquitetura para a qual os kernels da receita foram escritos.
- Memória unificada: memória compartilhada entre a GPU e o sistema, em vez de uma memória separada para a placa.
- CUDA: plataforma da NVIDIA para programar a GPU. A receita exige CUDA 13.0 ou mais novo.
- Docker e container: Docker empacota um programa com o seu ambiente. Um container é essa unidade rodando isolada.
- NVIDIA Container Toolkit: ponte que permite a um container usar a GPU da máquina.
- Imagem: modelo de um container pronto para ser executado. A imagem tensorfold:source contém o motor compilado.
- TensorFold: motor de inferência de código aberto, de Ash Hart, que roda o modelo e devolve as respostas.
- Inferência: fase em que o modelo já treinado gera a resposta a partir da sua pergunta.
- Pesos: os números que formam o modelo. Ficam guardados em disco e são carregados na memória na subida.
- FP8: formato numérico de 8 bits, usado para reduzir o uso de memória dos pesos e do cache.
- Cache KV: memória curta de cada conversa. Cresce com o contexto e com o número de conversas.
- Contexto: quantidade de tokens que o modelo consegue considerar de uma vez.
- Prefill: fase em que o modelo lê o prompt antes de começar a responder. Medido em tok/s.
- Decode: fase em que o modelo gera a resposta, token a token. Medido em tok/s.
- Tok/s: tokens por segundo. Um token é um pedaço de palavra.
- TTFT: tempo até o primeiro pedaço da resposta aparecer.
- Streaming: resposta entregue aos poucos, enquanto é gerada.
- DFlash2: decodificação especulativa em que um rascunho menor propõe o texto e o modelo maior confere. É o padrão desta receita.
- MTP: modo de rascunho embutido no motor, alternativa ao DFlash2 (DFLASH=0).
- Agregado e por requisição: o agregado é a soma de todas as conversas; por requisição é a velocidade de uma conversa só.
- API compatível com OpenAI: interface de programação em que os aplicativos enviam pedidos no mesmo formato da OpenAI, mas para um servidor próprio.

Fonte: <https://github.com/ashhart/TensorFold>

## Plano de 7 dias

Reparta os passos da receita em sete dias, sem acrescentar nenhum passo novo.

- Dia 1: clonar a receita e ler a documentação inteira.
- Dia 2: conferir Docker, driver e disco, com a checagem da GPU no container.
- Dia 3: criar o arquivo .env só com o que muda.
- Dia 4: gerar a imagem tensorfold:source, se ela ainda não existir.
- Dia 5: ensaiar a subida com o modo de ensaio e subir o servidor, acompanhando o log até saudável.
- Dia 6: provar a API com a lista de modelos, a pergunta curta e a resposta em streaming.
- Dia 7: repetir o teste de pronto e comparar a velocidade de uma requisição com os 79,4 tok/s publicados, sob as mesmas condições.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Para onde ir depois

- Troque a pergunta de teste pela sua. Mantenha o endereço da API e o id Qwen4-35B-FP8, e conecte o seu aplicativo a esse endereço.
- Compare o DFlash2 com o MTP embutido. Mude a variável DFLASH para 0 no .env, reinicie o servidor com o bloco de reinício acima e meça a mesma pergunta nas mesmas condições.
- Teste a velocidade com mais requisições ao mesmo tempo, sempre comparando o agregado com o que a receita publica para cada nível de concorrência.
- Antes de ligar qualquer variação opcional, leia a documentação da receita com os avisos e as pegadinhas.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Além do vídeo

- Profundidade recorrente opcional (LOOP_PASSES=2 ou 3), com sidecar de cerca de 23 MB e sem cópia duplicada dos pesos base.
- Modelo Cyber-Frost-35B-FP8 (CYBER=1) e pesos em BF16 (MODEL_PRECISION=bf16) como alternativas opcionais.
- Resultados de qualidade: 7 de 7 na checagem executável, 100% de recall de agulha de 4K a 127K tokens e 11 de 11 suítes de teste no host.
- Tabela completa de decodificação de código, com MTP e DFlash2 de uma a oito requisições.
- Tabela de prefill de 4K a 256K de contexto, com tempo até o primeiro token em cada caso.
- Lista completa de variáveis de configuração, como KV_PAGES, PROMPT_CACHE_GIB, MEMORY_RESERVE_GIB e CHUNK.
- Suíte de benchmarks e de checagem de qualidade que a receita traz para medir o próprio servidor.
- Licença Apache-2.0 do repositório e licenças próprias dos pesos de terceiros.
- Créditos aos autores do motor, do modelo e dos kernels de terceiros.
