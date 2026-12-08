# Prompt de 32K num Spark local responde em 6,22 segundos

_2026-12-07 · tutorial_

Esta apostila ensina a subir o Qwen4-35B-A3B FP8 num DGX Spark, servido pelo motor TensorFold atrás de uma API compatível com a OpenAI, sem sair da sua rede. Você vai entender o que decide o comportamento do servidor e como ler os números de velocidade e de memória. Depois, aprende a seguir os cinco passos da receita: clonar, criar o arquivo de ambiente, ensaiar a subida, construir a imagem do motor e subir o servidor. Por fim, testa a resposta, roda a bateria de checagens e sabe o que fazer quando algo não bate.

## O que você terá no fim

No fim, você terá um servidor local escutando em http://0.0.0.0:8888/v1, com o modelo de id Qwen4-35B-FP8. O endereço 0.0.0.0 é o que o servidor usa para escutar. Nos testes feitos na própria máquina, a receita chama 127.0.0.1 na porta 8888.

Por ser compatível com a API da OpenAI, o servidor recebe pedidos no formato de chat completions que você já conhece. Os pesos ficam na sua máquina, e a conversa acontece dentro da sua rede.

Você também terá o hábito de conferir antes de subir: ler o comando que será executado, acompanhar o log até o aviso de saudável e só então confiar na resposta.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Como isso funciona

![Camadas do servidor, do DGX Spark à memória unificada de 128 GB que as duas partes dividem](figuras/02-como-isso-funciona.png)

_Camadas do servidor, do DGX Spark à memória unificada de 128 GB que as duas partes dividem_

A receita serve um modelo de linguagem num DGX Spark, máquina com GPU GB10 (sm_121) e 128 GB de memória unificada. Na memória unificada, CPU e GPU usam o mesmo espaço. Por isso, o contexto e os fluxos de pedidos disputam os mesmos 128 GB.

O motor que carrega o modelo é o TensorFold, escrito em Zig, uma linguagem de sistemas, com kernels CUDA para rodar direto na placa. Kernel é o trecho de código que a GPU executa. A receita usa pesos em FP8, um formato de 8 bits que reduz o uso de memória. O contexto padrão é de 512K tokens, e o máximo suportado é de 1M (1.048.576 tokens).

Uma resposta tem duas fases. O prefill é a leitura do prompt: o modelo engole tudo o que você colou antes de responder. O decode é a geração da resposta, token a token. O TTFT (time to first token) é o tempo entre o envio do pedido e o primeiro token. Medir cada fase separadamente mostra onde o tempo vai.

O cache KV guarda o que o modelo já leu, para não recalcular tudo a cada token. Com o padrão de 512K de contexto e 16 fluxos em FP8, o cache ocupa 55,43 GiB e comporta 3.893.248 tokens no total, cerca de 3,89 milhões. Quanto mais contexto e fluxos, mais memória a máquina precisa.

O DFlash2 é o modo padrão. Um rascunho pequeno propõe vários tokens de uma vez, e o modelo grande só confere. Com DFLASH=0, o servidor usa o MTP, o rascunho embutido. Qual dos dois é mais rápido depende da carga, e isso aparece na seção de números.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Os números medidos

![Decode de prosa com 1 pedido: DFlash2 chega a 79,4 tok/s e MTP a 70,9 tok/s.](figuras/03-os-numeros-medidos.png)

_Decode de prosa com 1 pedido: DFlash2 chega a 79,4 tok/s e MTP a 70,9 tok/s._

Os números a seguir foram medidos em 1 DGX Spark com SparkDash, no Qwen4-35B-FP8, com contexto de 512K, cache KV em FP8, temperature 0,7, top_k 20 e thinking ligado. Cada número tem unidade e recorte. Não compare com outra máquina ou outra configuração sem refazer a conta.

- Decode de prosa com DFlash2: 79,4 tok/s com 1 pedido; 104,6 tok/s agregados com 2; 146,2 com 4; 190,1 com 8; e 233,2 com 16 fluxos, cada um com 15,5 tok/s e TTFT de 812 ms.
- Decode de prosa com MTP (DFLASH=0): 70,9 tok/s com 1 pedido; 107,8 com 2; 155,1 com 4; e 231,4 com 8. Nesse nível de concorrência, o MTP supera o DFlash2 na prosa.
- Decode de código com DFlash2: 86,1 tok/s com 1 pedido; 148,7 com 2; 172,7 com 4; e 202,6 com 8. Com MTP, a mesma carga dá 85,0; 111,5; 156,7; e 223,5 tok/s.
- Prosa de chat aberta e criativa costuma ficar entre 55 e 65 tok/s. Prosa estruturada e código chegam a 75 a 86 tok/s ou mais. O número depende do prompt, não só da máquina.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Antes de começar

Você precisa de um DGX Spark (GB10, sm_121) com 128 GB de memória unificada, driver NVIDIA com CUDA 13.0 ou superior, e Docker com o NVIDIA Container Toolkit. Esse toolkit permite usar a GPU com docker --gpus all. O ambiente de execução já vem pronto no container, então não há pacote a instalar nesta receita.

Os pesos ficam na pasta de cache do Hugging Face, em ~/.cache/huggingface. Se quiser baixá-los antes, use os dois comandos abaixo: o modelo principal e o rascunho DFlash2, de cerca de 0,75 GiB. Se os pesos não estiverem no cache, o ./start.sh faz o download sozinho.

```
# Download model weights + DFlash2 drafter (~0.75 GiB) into ~/.cache/huggingface
HF_HUB_DISABLE_XET=1 hf download Qwen/Qwen4-35B-A3B-FP8 --max-workers 4
HF_HUB_DISABLE_XET=1 hf download RadixArk/Qwen4-35B-A3B-Dflash2 --max-workers 4
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo a passo

![Ordem do passo a passo, da clonagem da receita até o servidor no ar.](figuras/05-passo-a-passo.png)

_Ordem do passo a passo, da clonagem da receita até o servidor no ar._

1. Clone a receita e leia a documentação. Onde: no diretório em que você quer o projeto. Resultado esperado: a pasta do projeto criada, com as rotinas de script e os exemplos de configuração.
2. Crie o arquivo .env. Onde: na raiz do projeto. Resultado esperado: o arquivo .env criado, com as configurações padrão da receita valendo na subida.
3. Ensaie a subida. Onde: na raiz do projeto. Resultado esperado: o comando de container completo impresso no terminal, sem nenhum container no ar.
4. Construa a imagem do motor, se ela ainda não existir. Onde: na raiz do projeto. Resultado esperado: a imagem tensorfold:source listada entre as imagens locais do Docker.
5. Suba o servidor e acompanhe o log. Onde: na raiz do projeto. Resultado esperado: o log termina com o aviso de saudável, e a API fica escutando na porta 8888.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 1: clonar a receita e ler antes de mexer

Baixar a receita vem antes de qualquer chave. Cada configuração do arquivo de ambiente mexe em memória real, e contexto e fluxos disputam os mesmos 128 GB. Antes de seguir, leia as seções de aviso e de armadilhas da documentação. É lá que ficam as regras da receita.

Rode o comando abaixo e espere o download terminar. Ao fim, a pasta do projeto aparece no diretório em que você rodou o comando. Se a vontade for montar uma instalação própria, segure: a receita manda seguir as rotinas dela, sem improvisar outra rota.

```
git clone https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 2: criar o arquivo de ambiente

Tudo que decide o comportamento do servidor mora no arquivo de ambiente. Crie-o na raiz do projeto com o comando abaixo. Ele nasce vazio, e as configurações padrão de scripts/config.sh já valem na subida. Qualquer chave que você escrever ali sobrescreve o padrão, sem precisar recompilar.

Os padrões mantêm a precisão em 8 bits e o rascunho DFlash2 ligado. Essas duas escolhas liberam espaço no cache KV, o que permite atender mais fluxos ao mesmo tempo sem estourar a máquina.

Cuidado com os modos opcionais. Variáveis como CYBER=1, LOOP_PASSES=2 ou LOOP_PASSES=3 mudam o modelo ou acrescentam peças extras. Com elas ligadas, o servidor sobe de outro jeito, e os números medidos deixam de valer.

```
touch .env
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 3: ensaiar a subida sem tocar na placa

Antes de ocupar a placa com pesos, faça o script mostrar o que ele faria. O comando abaixo é o mesmo start do servidor, com a chave de ensaio valendo 1. Nenhum container sobe.

Leia a linha impressa com calma. Ela traz o comando de container completo e os valores que a receita usa por padrão. Um detalhe errado de memória aqui derruba o boot depois, e o ensaio não gasta GPU. Só suba o servidor depois de conferir essa linha.

```
DRY_RUN=1 ./start.sh
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 4: construir a imagem do motor

Falta o motor que carrega o modelo: o TensorFold, escrito em Zig, com kernels CUDA para rodar direto na placa. Se a imagem tensorfold:source já aparecer na sua lista de imagens do Docker, pule este passo. Se não aparecer, rode o comando abaixo, que a gera a partir do Dockerfile da pasta TensorFold.

A compilação demora porque gera na sua máquina os kernels, os trechos de código que a placa executa. São eles que sustentam a velocidade de leitura do prompt medida nos números. Depois da imagem pronta, trocar chave de ambiente não pede nova compilação: basta reiniciar o servidor.

```
./scripts/rebuild.sh
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Passo 5: subir o servidor e acompanhar o log

Agora o servidor sobe. Ao rodar o comando abaixo, o script baixa para o cache do Hugging Face os pesos que faltam, junto com o rascunho DFlash2. A primeira subida costuma parecer travada. Carregar os pesos e aquecer os kernels demora, e isso é normal. O aquecimento organiza a memória unificada antes do primeiro token.

Acompanhe o log até o aviso de saudável. Esse aviso mostra que a API já escuta na porta 8888. Se o log parar, leia a última linha antes de tentar de novo, porque reiniciar às cegas esconde o motivo.

```
./start.sh
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Exemplo completo: uma pergunta ao servidor

Este é o pedido mais simples ao servidor: um chat com o modelo Qwen4-35B-FP8 e uma única pergunta, «Explain Blackwell cluster split-K in 3 bullets.», com limite de 256 tokens na resposta. O campo model usa o id que o servidor anuncia. O campo messages leva o papel de quem fala e o conteúdo.

O modelo pensa antes de responder por padrão. Por isso, um max_tokens baixo pode cortar a resposta no meio. Em testes, use valores maiores.

Para ver a resposta chegando aos poucos, faça a mesma chamada com "stream": true e max_tokens de 1024. Use a opção -N do curl, que mostra a saída sem guardá-la em buffer.

```
curl http://127.0.0.1:8888/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen4-35B-FP8",
    "messages": [{"role": "user", "content": "Explain Blackwell cluster split-K in 3 bullets."}],
    "max_tokens": 256
  }'
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Teste de pronto

A bateria de checagens cobre código, matemática e raciocínio. Ela é mais exigente que um teste de «olá». Cada otimização da receita passa por ela antes de valer. Se o placar vier diferente de 7 / 7, leia o log e as notas de problema da documentação antes de mexer em mais alguma chave.

- [ ] O log termina com o aviso de saudável e a API fica escutando na porta 8888.
- [ ] O catálogo da API lista o identificador Qwen4-35B-FP8 entre os modelos servidos.
- [ ] A pergunta curta do exemplo anterior devolve uma resposta.
- [ ] A pergunta em streaming mostra a resposta chegando aos poucos, e não tudo de uma vez.
- [ ] A bateria de checagens devolve 7 / 7 PASS.

```
python3 scripts/quality_check.py
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Erros comuns e cuidados

Os números desta apostila vêm de uma máquina e de uma configuração. Trate-os como referência e reproduza a medição no seu Spark antes de decidir alguma coisa com base neles.

- Primeiro boot lento: é normal demorar. Acompanhe o log até o aviso de saudável antes de concluir que a subida falhou.
- Modos opcionais: CYBER=1 carrega o Blackfrost-AI/Cyber-Frost-35B-FP8, MODEL_PRECISION=bf16 carrega os pesos BF16 e LOOP_PASSES=2 ou 3 acrescenta o sidecar de profundidade recorrente. Com qualquer um deles ligado, o modelo ou a profundidade mudam, e os números da tabela não valem.
- Memória: o padrão de 512K com 16 fluxos ocupa 55,43 GiB de cache KV nos 128 GB da máquina. Mais contexto ou mais fluxos pedem mais memória.
- Velocidade depende da carga: o DFlash2 varia com a entropia do prompt. Em concorrência ×8 de prosa, o MTP pode ser mais rápido. Teste com o seu tipo de uso antes de escolher.
- Rede: a API escuta em 0.0.0.0:8888. Mantenha-a na rede local e não a exponha à internet.
- Ensaio não é teste: o DRY_RUN só mostra o comando. Quem confirma o servidor é o teste de pronto.
- Mudou código CUDA ou Zig? Aí sim rode ./scripts/rebuild.sh. Mudou só o .env, basta reiniciar.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Glossário

- TensorFold: motor de inferência em Zig, com kernels CUDA, que carrega e serve o modelo.
- Prefill: fase em que o modelo lê o prompt inteiro antes de responder.
- Decode: fase em que o modelo gera a resposta token a token.
- TTFT: tempo entre o envio do pedido e o primeiro token da resposta.
- Token: pedaço de texto que o modelo lê ou gera. Contexto e velocidade são medidos em tokens.
- Cache KV: memória que guarda o que o modelo já leu, para não recalcular tudo a cada token.
- FP8: formato de número de 8 bits, usado para reduzir o uso de memória dos pesos e do cache.
- DFlash2: rascunho especulativo que propõe vários tokens de uma vez, e o modelo grande só confere.
- MTP: rascunho embutido no servidor, usado quando DFLASH=0.
- Kernel CUDA: trecho de código que roda na GPU.
- sm_121: arquitetura da GPU GB10 do DGX Spark.
- Concorrência (streams): número de pedidos atendidos ao mesmo tempo.
- API compatível com OpenAI: servidor que aceita pedidos no formato de chat da OpenAI.
- Container Docker: ambiente isolado em que o servidor roda.

## Plano de 7 dias

- Dia 1: clone a receita e leia a documentação inteira antes de rodar qualquer comando.
- Dia 2: crie o arquivo .env com touch .env e mantenha os padrões.
- Dia 3: ensaie a subida com DRY_RUN=1 ./start.sh e confira a linha impressa.
- Dia 4: construa a imagem do motor com ./scripts/rebuild.sh, se tensorfold:source ainda não existir.
- Dia 5: suba o servidor com ./start.sh e acompanhe o log até o aviso de saudável.
- Dia 6: rode a pergunta curta, a pergunta em streaming e python3 scripts/quality_check.py.
- Dia 7: troque para o MTP com DFLASH=0 ./start.sh restart, meça de novo e compare com os números da sua máquina.

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Para onde ir depois

Com o servidor no ar, o próximo passo é manter a rotina de reinício e de leitura de log. Os comandos de controle ficam abaixo.

- Reinicie o servidor depois de cada mudança no .env. Ele passa a usar as configurações novas sem recompilar a imagem.
- Rode a suíte de benchmark da receita (scripts/bench.py) e compare com os números desta apostila.
- Pratique a troca entre DFlash2 e MTP na sua máquina e registre os seus próprios números.
- Sempre que algo parar, leia o log antes de qualquer tentativa nova.

```
./start.sh              # Start OpenAI-compatible server on http://0.0.0.0:8888/v1
./start.sh restart      # Restart with current scripts/config.sh or .env settings
./stop.sh               # Stop and remove container
```

Fonte: <https://github.com/MiaAI-Lab/Qwen4-35B-FP8-DGX-Spark>

## Além do vídeo

- Suíte de checagens difícil (scripts/hard_quality_eval.py): 19 de 21 PASS, ou 20 de 21 na avaliação semântica, com matemática, cinco algoritmos executáveis em Python, lógica e restrições de JSON e SQL.
- Recuperação de informação em contexto longo: 100% PASS, com exatidão em 4,3K, 18,5K, 68,1K, 82,9K e 127,1K tokens.
- Testes de host em Zig: 11 de 11 PASS, cobrindo grafos de rank, fusão, MoE, sincronização, guardas de valores não finitos, runtime, score, contrato e pool de KV.
- Auditoria PTXAS: 0 B de spills para sm_121, verificada com cuobjdump -lelf e nvcc 13.0.
- Engram/PLE com SSD: usa 0 B de VRAM.
- Visão: com --vision ligado (VISION=1 por padrão), o servidor aceita até 50 imagens.
- Licença: o repositório, os scripts e as modificações do TensorFold seguem a Apache License 2.0. Os pesos do modelo seguem as licenças próprias de cada um.
