# Mais velocidade na IA local sem comprar placa nova

_2026-12-26 · reportagem_

Uma chave nova do llama.cpp, o programa aberto que roda modelos de linguagem no próprio computador, devolveu velocidade a um Qwen4 35B-A3B instalado num laptop de 8 GB de memória de vídeo: 32% a mais na taxa de geração de texto, sem trocar de modelo, sem apertar a quantização e sem comprar peça. A apostila explica primeiro a arquitetura de mistura de especialistas, porque é ela que cria o problema, e depois o mecanismo da solução: guardar na placa uma cópia dos especialistas que a RAM hospeda. Você vai entender o que faz cada chave (-cmoe, -ngl 99, --fit off, --moe-cache-mib, --moe-cache-cpu-share), como dimensionar o tamanho do cache com o ajuste automático de memória ou com o script de medição do projeto, e como ler os números do teste sem transformá-los em meta para a sua máquina. No fim, você sabe montar a linha de comando completa no Windows e aplicar o protocolo de comparação, mesmo modelo, mesma quantização, mesmo prompt, mesmo contexto, mesma quantidade de tokens, para medir o ganho real na sua tarefa mais repetida.

## O contexto

A memória de vídeo é o recurso escasso da IA local. Uma placa com 8 GB de VRAM transforma cada modelo grande numa negociação: cabe tudo na placa, ou parte do trabalho desce para a memória do sistema, onde o processador, muito mais lento, precisa completar o serviço. A resposta de sempre foi aceitar o aperto, trocar de modelo por um menor ou apertar o formato compactado para o arquivo caber.

O llama.cpp, framework de código aberto que roda grandes modelos de linguagem no computador do usuário, repartindo o trabalho entre CPU e GPU, ganhou uma chave que ataca exatamente esse ponto cego. Ela não mexe no modelo nem na precisão: mexe em quem fica perto da placa. Em vez de discutir quanto de qualidade sacrificar, a questão passa a ser qual cópia de quais partes do modelo merece ocupar o espaço rápido.

O efeito foi medido num Lenovo Legion 5 Pro de cinco anos, com RTX 3070 de notebook e 8 GB de vídeo, rodando um Qwen4 35B-A3B: a geração de texto foi de 30,8 para 40,7 tokens por segundo, um salto de 32% nessa etapa, enquanto a leitura do prompt perdeu cerca de 3%. É o tipo de notícia que importa para quem trabalha com IA local porque mostra que parte relevante do desempenho não está guardada no silício que falta, e sim no arranjo de memória que ainda dá para ajustar.

O recurso chegou ao projeto pelo pedido de mudança PR 29887 e está documentado na própria documentação do llama.cpp, com uma página dedicada ao cache de especialistas e um script para medir tamanhos. Esta apostila percorre o assunto inteiro: a arquitetura que cria o gargalo, o que cada chave faz, como o teste foi conduzido, quais números ele sustenta e, principalmente, onde o ganho existe e onde ele simplesmente não aparece.

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md>

## A máquina do teste

O caso que deu origem aos números é um notebook lançado há cerca de cinco anos, pensado para jogos e não para rodar modelos de 35 bilhões de parâmetros localmente. A interessante aqui não é a idade da máquina, e sim o descompasso entre as peças: muita memória de sistema, pouca memória de vídeo, e um modelo grande o bastante para não caber na placa de jeito nenhum.

O modelo escolhido foi o Qwen4 35B-A3B no formato compactado UD-IQ4_XS publicado pela Unsloth. Mesmo já comprimido, os especialistas deste modelo ocupavam mais de 16 GB, segundo o relato, o dobro dos 8 GB que a placa consegue segurar. Esse número descreve o espaço de que os especialistas precisariam se quisessem morar todos na GPU; não é o tamanho do download: as duas partes publicadas do arquivo somam cerca de 32,0 GB.

Esse é o retrato de uma configuração comum em notebooks de médio porte: RAM generosa, placa de vídeo limitada. A boa notícia é que o gargalo deixa margem de manobra porque a RAM existe e já abriga os especialistas que não cabem na placa, processados pela CPU.

- Processador: Ryzen 7 5800H, o chip que assume a conta dos especialistas que não cabem na placa e define o teto de velocidade do arranjo.
- Memória do sistema: 32 GB de RAM DDR4-3200, espaço que hospeda os pesos dos especialistas deslocados da GPU.
- Placa de vídeo: RTX 3070 de notebook, com 8 GB de VRAM; é o número que aperta tudo, porque o modelo pede mais que o dobro disso só em especialistas.
- Modelo: Qwen4 35B-A3B, quantização UD-IQ4_XS, distribuído em duas partes que somam cerca de 32,0 GB de download.
- Especialistas: Mais de 16 GB de pesos de especialista, segundo o relato, contra 8 GB de vídeo disponível.
- Programa: Llama.cpp no build b13355, com contexto de 32K, gerando cerca de 31 tokens por segundo antes da chave de cache.

Fonte: <https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most/>

## Por que um modelo de especialistas trava em 8 GB de vídeo

O Qwen4 35B-A3B é uma mistura de especialistas, arquitetura conhecida pela sigla MoE. A rede inteira nunca trabalha junta. Ela é composta de 256 especialistas, e para cada token gerado apenas oito deles são acordados pelo roteador, além de um especialista compartilhado, chamado em todos os tokens. Token é o pedacinho de texto que entra e sai do modelo; gerar uma resposta significa atravessar essa esteira token por token.

A impressão imediata é que, se só oito entre 256 especialistas trabalham, o modelo deveria ser leve. Não é assim. Nada disso deixa o resto do modelo parado no sentido de dispensável: todos aqueles pesos precisam estar acessíveis, porque o roteador escolhe diferente a cada token, e um especialista deixado de fora agora pode ser o chamado no próximo. O que a esparsidade reduz é o trabalho por token, não o espaço que o modelo exige para responder a qualquer pergunta.

Aí entra o confronto com a placa. O llama.cpp mantém na GPU as camadas de atenção e quantos especialistas couberem, e hospeda o restante na memória do sistema. Quando o especialista chamado está na placa, a GPU responde sozinha, rápido. Quando ele mora na RAM, o acesso passa pelo enlace entre memória e placa ou pelo processador, bem mais lento que a placa, e cada token da resposta fica refém do chip mais devagar dos dois.

A divisão exata entre placa e memória do sistema depende da configuração e das partes do modelo que couberem no vídeo; não é um comportamento fixo da arquitetura. No arranjo do relato, foram os especialistas que não caberam que ficaram hospedados na RAM, e o processador completou o serviço deles. É desse desequilíbrio que nasce a sensação de lentidão num laptop que, no papel, tem memória de sobra.

Fonte: <https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most/>

## A opção nova: cópia dos especialistas na memória de vídeo

A chave é a --moe-cache-mib. Ela reserva um pedaço da memória de vídeo e guarda ali cópias dos especialistas que residem na RAM do sistema e são mais chamados pelo roteador. Os originais continuam hospedados na memória do sistema: a placa passa a trabalhar em cima de uma cópia quente, não de um arquivo que ela não tem.

O mecanismo resolve o pior caso do modelo de especialistas. Numa mistura de 256 especialistas com oito acordados por token, uma pequena fração das partes concentra a maior parte dos chamados. Se essas partes estiverem sempre por perto, a placa responde sozinha na maioria dos tokens, sem pedir nada ao processador.

Quando o especialista chamado não está na cópia, ele ainda pode ser transferido ou calculado pelo processador. A CPU continua no jogo: a cache reduz a frequência do caminho lento, não elimina o caminho lento. Isso importa na hora de escolher o tamanho do cache, porque uma fatia pequena demais devolve faltas demais para o lado devagar da máquina.

O recurso só entra em ação enquanto os especialistas ficam hospedados na memória do sistema. É uma condição de funcionamento, não um detalhe: se o arranjo já mantém os especialistas na placa, não há o que a cache acelerar. O recurso chegou ao projeto pelo PR 29887 e está descrito na documentação de cache de especialistas do llama.cpp.

```
--moe-cache-mib
```

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md>

## O passo inverso: tirar os especialistas da placa antes

Parece errado, mas o primeiro movimento é esvaziar a placa. A chave -cmoe mantém na RAM os pesos de especialista que ela desloca da GPU. A -ngl 99 é o limite de camadas empurradas para a placa: o 99 funciona como teto da configuração, e não como contagem de camadas do modelo, ou seja, não significa que o Qwen4 35B-A3B tenha 99 camadas.

Com as duas, o arranjo fica nítido: Tudo o que é especialista desce para a memória do sistema, e tudo o que não é especialista sobe para a placa até o teto configurado. A -cmoe cria a folga; a -ngl 99 aproveita essa folga com o que realmente precisa de velocidade, como as camadas de atenção. Falta só definir o tamanho da fatia que vai de volta para a placa na forma de cópias, e é esse tamanho que decide o resultado.

O --fit off fecha o conjunto. Ela desliga o remanejamento automático do programa, que otherwise ajustaria o layout sozinho. Com o ajuste automático desligado, a divisão entre placa e RAM é exatamente a que você escreveu na linha de comando, o que torna o teste repetível e o resultado previsível.

```
-cmoe -ngl 99
```

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>

## O tamanho do cache é o número que decide

![Na máquina do teste, a recomendação foi 3.264 MiB, pouco mais de 3 GB fixos na placa de ví](figuras/06-o-tamanho-do-cache-e-o-numero-que-decide.png)

_Na máquina do teste, a recomendação foi 3.264 MiB, pouco mais de 3 GB fixos na placa de ví_

Depois de criar o espaço, falta dizer quanto dele virar cache. O projeto documenta um script de ajuste que roda o servidor em vários tamanhos de cache, mede e recomenda um. A linha documentada é esta; no Windows, troque o executável e o arquivo pelos seus caminhos.

Na máquina do teste, a recomendação foi 3.264 MiB, pouco mais de 3 GB fixos na placa de vídeo. O número merece atenção porque é ele que decide o acerto: com metade desse tamanho, a placa achava o especialista de que precisava só três vezes em cada quatro chamadas. As faltas restantes voltam para o caminho lento, justamente o que se queria evitar.

Essas duas medidas, os 3.264 MiB e os três em cada quatro, são daquele setup, não metas para qualquer máquina. O tamanho certo depende de quanto vídeo sobra depois das camadas não-especialistas, de quantos especialistas existem e de com que frequência cada um é chamado. Duas placas do mesmo modelo podem pedir números diferentes se o contexto, o formato compactado ou o modelo mudarem.

A armadilha clássica aqui é tratar cache grande como necessariamente melhor. Cada MiB preso no cache é MiB a menos para contexto, para camada ou para outro uso da placa. O ganho aparece no ponto em que a taxa de acerto sobe o bastante para valer o espaço consumido, e é por isso que medir supera chutar.

```
python3 scripts/moe-cache-tune.py -- build/bin/llama-server -m model.gguf -cmoe -t 8 -c 32768
```

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md>

## Duas ferramentas para o tamanho: ajuste automático e script de medição

Há dois caminhos para chegar ao tamanho do cache e eles não são a mesma coisa. Confundi-los leva a interpretar errado o que o programa fez, então vale guardar a diferença.

O ajuste automático de memória usa o espaço livre da placa, escolhe os parâmetros que você ainda não informou e grava a configuração resultante. Ele decide por você a partir do que está disponível no momento da inicialização. A linha documentada no Windows usa o caminho do seu executável.

O script de medição faz outra coisa: Roda o servidor em várias combinações de tamanho de cache e participação da CPU, mede o comportamento e estima os resultados antes de recomendar. Ele entrega um número baseado em medida, não em espaço livre, e por isso costuma exigir alguns minutos de espera.

Regra prática para decidir entre os dois: Se você quer subir o servidor rapidamente com uma configuração coerente, use o ajuste automático; se quer entender a curva de acerto e falta da sua máquina antes de travar um valor, use o script. O resultado do teste publicado veio de medição de tamanho, e o número obtido ali não é ponto de partida obrigatório para a sua placa.

```
llama-server -m model.gguf --moe-cache-fit
```

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md>

## O ajuste fino: quanto das faltas fica com o processador

Com o cache cheio e o especialista chamado fora dele, existe mais de uma saída: transferir o especialista para a placa ou calcular o resultado no processador. A --moe-cache-cpu-share define que fração dessas faltas o processador assume. É um acordo entre placa e CPU, e não um reserva de espaço: o valor 0,9 não significa 90% do cache guardado para o sistema, e sim que 0,9 das faltas são calculadas pela CPU quando o cache está cheio.

No teste, a recomendação foi 0,9 e o ganho adicional ficou perto de 5% na taxa de geração, com o cache já dimensionado. As medições do script que aparecem no relato, 42,9 tokens por segundo sem divisão e 45,1 com a divisão em 0,95, comparam a divisão zero com a divisão 0,95; elas não medem diretamente o valor 0,9.

É o ajuste com a melhor relação entre esforço e retorno quando a fila de trabalho não para, porque 5% em cima de dezenas de tokens por segundo viram segundos acumulados ao longo do dia. Também é o ajuste de que se pode viver sem: quem prefere uma linha de comando mais curta não perde o grosso do ganho, que vem do cache em si, não da divisão de faltas.

A escolha tem contrapartida. Cada falta calculada pelo processador libera a placa para o próximo acerto, mas o resultado final continua esperando o processador terminar. Se a sua tarefa é uma resposta longa e solitária, a diferença é pequena; se é uma fila de arquivos, o acordo mais favorável à CPU ajuda a manter a placa ocupada com o que ela faz melhor.

```
--moe-cache-cpu-share 0.9
```

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md>

## Como o teste foi feito

Os números que circulam sobre a chave vêm do teste publicado no relato, e não do pedido de mudança que criou a opção: o PR 29887 usou outro modelo e outros equipamentos, e não se afirma que o mantenedor tenha reproduzido o teste do relato. Essa distinção importa porque a mesma chave pode render ganhos bem diferentes conforme a máquina.

A comparação pôs frente a frente dois arranjos na mesma tarefa: o remanejamento automático do programa, de um lado, e a montagem com cache de especialistas, do outro. Cada rodada teve um aquecimento e duas respostas ao pedido de cinco parágrafos sobre como um processador funciona. O raciocínio ficou desligado, a amostragem foi a que o Qwen recomenda e tudo rodou no build b13355.

Para medir a leitura do prompt, entraram dois prompts idênticos, com 6.280 tokens cada. Essa separação entre medir escrita e medir leitura é o que permite dizer que o ganho é da geração de texto: uma taxa única, misturando as duas fases, esconderia de quanto é o benefício e quanto é o custo.

- Aquecimento antes de contar: A primeira rodada serve para estabilizar o arranjo, e o número útil vem das duas respostas seguintes.
- Tarefa fixa nas duas montagens: O mesmo pedido, as mesmas definições de amostragem e o mesmo build, para que a diferença venha do cache e não do resto.
- Duas medições separadas: Geração de texto em tokens por segundo e leitura de prompt em tokens por segundo, cada uma com seu antes e depois.

Fonte: <https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most/>

## Os números: 32% na escrita, quase nada na leitura

![Gerar texto foi de 30,8 para 40,7 tokens por segundo, salto de 32% nessa etapa.](figuras/10-os-numeros-32-na-escrita-quase-nada-na-l.png)

_Gerar texto foi de 30,8 para 40,7 tokens por segundo, salto de 32% nessa etapa._

O resultado confirma a promessa feita pelo mecanismo. Gerar texto foi de 30,8 para 40,7 tokens por segundo, e a leitura do prompt caiu de 268 para 260 tokens por segundo. O ganho aparece onde a arquitetura mais sofria, no token gerado, e o custo aparece onde já havia folga.

- Geração: 30,8 para 40,7 tokens por segundo, salto de 32% nessa etapa; vale para a taxa de geração de texto, não para o tempo total de uma tarefa, que inclui a leitura do prompt.
- Leitura do prompt: 268 para 260 tokens por segundo, queda de cerca de 3%; diferença pequena demais para aparecer no uso comum.
- Conta da escrita pura: 2.000 tokens gerados saem em cerca de 49 segundos em vez de cerca de 65, 24% menos tempo; são só os segundos de geração, medidos a partir das duas taxas acima.
- Ganho em tempo por arquivo: Cerca de 16 segundos devolvidos a cada arquivo de 2.000 tokens, apenas na etapa de geração.
- Cache: 3.264 MiB na placa, recomendação do script de ajuste para aquela máquina; metade desse tamanho derrubou o acerto para três chamadas em cada quatro.
- Divisão de faltas: Cerca de 5% extra na geração com a recomendação de 0,9; as medições de 42,9 para 45,1 tokens por segundo comparam a divisão 0 com a 0,95.
- Configuração sem cache: Cerca de 31 tokens por segundo no contexto de 32K no build b13355, antes da chave.
- O que não dá para concluir desses números: Eles valem para uma RTX 3070 de notebook, um modelo, um formato compactado e um build. Não são velocidade esperada em outra máquina nem promessa de tempo de tarefa completa.

Fonte: <https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most/>

## O que não mudou: nem o modelo, nem a quantização

Quando um modelo local parece lento, a saída de sempre é trocar de modelo ou apertar o formato compactado. Esse formato, chamado de quant, corta precisão dos pesos para o arquivo caber na placa, e cada degrau para baixo é qualidade trocada por velocidade. O incômodo do usuário de IA local é justamente ter de aceitar essa troca quando o problema não era o modelo.

Aqui nada disso aconteceu. Seguem o mesmo Qwen4 35B-A3B e o mesmo arquivo UD-IQ4_XS. Mudaram o arranjo de memória e a configuração do servidor, e os 32% apareceram com a leitura de prompt quase intacta. Foi velocidade obtida sem tocar na precisão do modelo, e é por isso que a mudança merece atenção de quem já desistiu de um modelo grande por causa de lentidão.

O custo é de digitação: A montagem acrescenta alguns segundos ao subir o servidor. É um preço pago uma vez por sessão de trabalho, contra um ganho que se repete a cada arquivo gerado. Um detalhe de leitura: os números comparam dois arranjos de memória na mesma máquina, então eles descrevem o efeito de mexer na configuração aí, e não uma corrida contra equipamento novo.

Vale registrar o escopo técnico do programa que tornou isso possível. O llama.cpp roda modelos localmente, reparte o trabalho entre CPU e GPU, aceita modelos quantizados de 1,5 a 8 bits, funciona em Windows, macOS, Linux e FreeBSD e inclui servidor compatível com a interface OpenAI e interface web. É essa liberdade de posicionamento entre os dois chips que permite ajustes como o cache de especialistas.

Fonte: <https://github.com/ggml-org/llama.cpp>

## Como funciona na prática

Imagine que você usa um modelo local para escrever código, a tarefa que mais expõe a lentidão de um laptop com pouca VRAM. Um arquivo de 2.000 tokens é o tipo de entrega pequena que se repisa dez vezes por dia: um trecho, um resumo, uma função pedida de outro jeito. No arranjo com os especialistas hospedados na RAM, esse arquivo levava mais de um minuto para sair, porque cada token gerado ficava à mercê do chip mais lento dos dois.

Com a cópia dos especialistas mais chamados travada nos 3.264 MiB de cache, a mesma máquina gera os 2.000 tokens em cerca de 49 segundos, contra cerca de 65 antes. São 24% menos tempo e cerca de 16 segundos devolvidos por arquivo, só na etapa de geração. O efeito prático não é o número bonito no terminal, e sim a espera que deixa de interromper o encadeamento de decisões: em programação, o atrito de ficar olhando a barra andar é o que quebra o ritmo.

Agora o cálculo que decide se vale mexer na configuração. Multiplique os 16 segundos pelo número de vezes por dia que você refaz a mesma tarefa, e o ganho aparece como tempo de trabalho recuperado, não como velocidade de banco de testes. Antes de fazer essa conta, meça a tarefa inteira, incluindo a leitura do prompt, que perdeu cerca de 3% no teste. Uma tarefa de leitura pesada e escrita curta pode devolver pouco, e só a sua medição diz em qual grupo você está.

Imagine agora o contrário: Alguém cujo uso é perguntar coisas curtas a um modelo denso, que não é de especialistas, ou a um modelo que cabe inteiro na placa. Nesse caso a chave não encontra nada para acelerar. O exemplo serve para fixar a condição do ganho: modelo de especialistas, especialistas hospedados na memória do sistema e geração longa o suficiente para o tempo economizado aparecer.

Fonte: <https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most/>

## A montagem completa no Windows

A montagem final tem cinco partes, na ordem do teste, e roda no Windows. Antes de digitar, entenda o papel de cada bloco, porque a ordem das ideias é o que torna a linha memorável: baixar certo, mandar os especialistas para a RAM, encher a placa com o resto, desligar a interferência automática, travar a cópia dos mais chamados e, no fim, fixar contexto, threads e as definições de amostragem do modelo.

1. Baixe as duas partes do GGUF da pasta oficial UD-IQ4_XS para o mesmo diretório. A pasta do modelo traz o arquivo dividido em duas partes, e apontar para uma sem a outra deixa a carga incompleta.
2. Aponte o parâmetro -m para a primeira parte do arquivo, o nome terminado em 00001-of-00002, trocando o caminho do exemplo pelo seu diretório de modelos. O servidor localiza a segunda parte sozinho e o log confirma o carregamento das duas.
3. Declare -cmoe -ngl 99 --fit off para manter na RAM os pesos de especialista deslocados da GPU, subir o resto até o teto de camadas configurado e desligar o remanejamento automático. A confirmação está na saída do servidor, que mostra o que ficou na placa e o que ficou na memória do sistema.
4. Trave a cópia com --moe-cache-mib 3264 e a divisão de faltas com --moe-cache-cpu-share 0.9. Esses são os valores do teste publicado, não um padrão para outra máquina: use o número recomendado pelo ajuste da sua, obtido com o script de medição ou com o ajuste automático de memória.
5. Complete com --lazy-mode on, contexto de 32768 tokens, oito threads com -t 8, template do chat com --jinja, raciocínio desligado e a amostragem que o Qwen recomenda. Atenção ao -t 8: ele pede oito threads, não oito núcleos físicos.
6. Gere texto e confira a taxa de geração no log do servidor. Se ela subir em relação ao arranjo automático, na mesma tarefa e no mesmo prompt, a cache está acertando; se nada mudar, os especialistas provavelmente já estavam na placa ou o cache ficou pequeno demais.

```
.\llama-server.exe -m C:\Llama.cpp\Models\Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf -cmoe -ngl 99 --fit off --moe-cache-mib 3264 --moe-cache-cpu-share 0.9 --lazy-mode on -c 32768 -t 8 --jinja --reasoning off --temp 0.7 --top-p 0.8 --top-k 20 --min-p 0.0 --presence-penalty 1.5
```

Fonte: <https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/UD-IQ4_XS>

## Quem ganha e quem perde

Ganha quem tem placa pequena e modelo de especialistas cujo conjunto de pesos não cabe na placa. É um perfil com RAM de sobra e vídeo limitado. Para essa máquina, a chave transforma espaço de memória já pago em velocidade que antes só viria de hardware, sem sacrifício de precisão e sem troca de modelo.

Ganha também quem repete tarefas longas de geração. O ganho é medido em tokens por segundo na escrita, então ele se acumula onde há escrita longa e repetida: código, resumos, respostas padronizadas. Para quem faz perguntas curtas e espera pouco, a diferença existe mas raramente muda a experiência.

Não ganham nada quem roda o modelo fora do llama.cpp. A chave vive dentro do programa, então quem usa outro aplicativo precisa refazer esse caminho por lá, com as ferramentas daquele runtime. Também não ganham quem usa modelo denso, sem especialistas, nem quem já consegue manter os especialistas todos na memória de vídeo: nessa situação a cache não encontra nada hospedado na RAM para acelerar.

Perde um pouco, em troca, quem depende de leitura de prompt muito rápida, porque ela sai cerca de 3% mais lenta no teste: uma leitura de 268 para 260 tokens por segundo em prompts de 6.280 tokens. Para a maioria dos fluxos essa perda desaparece no uso comum, mas ela é real e deve entrar na conta de quem trabalha com documentos grandes carregados de uma vez. Some a isso o trabalho de dimensionar o cache, que é a parte do ajuste que não vem de graça.

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md>

## O que ainda não se sabe

Antes de confiar nos números e travar uma configuração, separe o que foi medido do que é extrapolação. Tudo que está aqui foi medido numa RTX 3070 de notebook, com 8 GB de vídeo, um único modelo Qwen4 35B-A3B, um único formato compactado UD-IQ4_XS e um único build do llama.cpp, o b13355. Fora desse recorte, cada valor é ponto de partida para medir, não resultado esperado.

O ponto mais fácil de errar é o tamanho do cache. Copiar os 3.264 MiB de outra máquina pode consumir espaço de que a sua placa precisa para camadas ou contexto, e o efeito aparece como lentidão em vez de ganho. Da mesma forma, taxa de acerto não é garantia: com metade do cache, a placa tinha o especialista chamado em três de cada quatro chamadas, e cada falta é uma chamada pelo caminho lento.

Há ainda uma fronteira de procedimento que separa medida de coincidência. Comparação só vale quando tudo o mais fica parado, e o ganho só aparece depois do aquecimento, quando o cache já encheu. Medir a primeira resposta de um servidor recém-subido, ou comparar montagens usando prompts diferentes, produz números que não significam nada.

- Condição de funcionamento: A chave só age enquanto os especialistas ficam hospedados na memória do sistema. Sem isso, não há o que acelerar.
- Escopo do software: O recurso existe dentro do llama.cpp; quem roda o modelo em outro aplicativo precisa refazer o caminho por lá.
- Dependência de hardware: O ganho varia com a RAM, com o enlace entre memória e placa, com o modelo e com o tamanho do cache. Uma placa de notebook não equivale a uma de mesa no mesmo arranjo.
- Recorte do teste: Uma placa de notebook e um único formato compactado. Não há medição cobrindo outro modelo, outra quantização ou outra geração de placa.
- Origem dos números: O teste é o do relato publicado, com build b13355, aquecimento, duas gerações por configuração e dois prompts de 6.280 tokens. O PR que introduziu a chave usou outro modelo e outros equipamentos.
- Valores publicados: 32.768 tokens de contexto, 3.264 MiB de cache e a divisão 0,9 são a configuração do teste, não um padrão para o seu computador.
- Leitura de -ngl 99: O número é o teto de camadas configuradas na placa, não a quantidade de camadas do modelo.
- Leitura de -t 8: O parâmetro pede oito threads, não oito núcleos físicos.
- Leitura de 0,9: É a fração das faltas calculada pela CPU com o cache cheio, não 90% do cache reservado ao sistema.
- Ferramentas diferentes: O ajuste automático usa espaço livre, escolhe parâmetros ainda não informados e grava a configuração; o script roda o servidor em várias combinações, mede e recomenda. Trocar uma pela outra muda o critério do número obtido.
- O que é fato e o que é hipótese: Fato é a diferença medida entre dois arranjos na mesma máquina; hipótese é qualquer projeção desse resultado para outra configuração.

Fonte: <https://www.xda-developers.com/a-new-llamacpp-flag-gave-my-moe-models-a-free-speed-boost-and-my-8gb-laptop-gained-the-most/>

## O que você pode fazer

O caminho mais curto até um número seu é primeiro descobrir se a sua máquina está no grupo que a chave atende, depois dimensionar o cache com uma das duas ferramentas e por fim medir a sua tarefa mais repetida nas duas montagens, com disciplina de comparação.

1. Abra o programa que roda o modelo aí e confirme se o modelo é uma mistura de especialistas e se os especialistas estão hospedados na memória do sistema. Se as duas respostas forem sim, o ajuste se aplica à sua máquina; se os especialistas já estão na placa ou o modelo não tem especialistas, o ganho não existe aí.
2. Escolha como dimensionar o cache: Use o ajuste automático de memória para uma configuração rápida baseada no espaço livre, ou rode o script de medição do projeto para ver o desempenho em vários tamanhos antes de travar um valor. No Windows, substitua o executável e o arquivo do script pelos seus caminhos. Ao final, você tem um número de MiB obtido na sua placa.
3. Fixe as variáveis antes de medir: Mesmo modelo, mesmo formato compactado, mesmo prompt, mesmo contexto e mesma quantidade de tokens gerados nas duas montagens. Sem isso, a diferença que você anotar pode vir de qualquer coisa, menos do cache.
4. Meça sem a cópia na placa e meça com ela, sempre depois do aquecimento, e guarde os dois números de geração e de leitura de prompt, em tokens por segundo. A comparação correta é entre as duas anotações, na mesma tarefa.
5. Refaça a sua tarefa mais repetida com o cronômetro aberto, contando a tarefa inteira, incluindo a leitura do prompt. Multiplique a diferença pela frequência diária dessa tarefa para saber quanto tempo ela devolve por semana de trabalho.
6. Se a diferença aparecer na sua tarefa mais repetida, grave a linha de comando com o tamanho de cache medido e trate-a como configuração da sua máquina, não como número emprestado do teste: o ganho não vem em qualquer computador, mas quando vem, se repete todo dia de trabalho.

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md>

## Glossário

- Llama.cpp: programa de código aberto que roda modelos de linguagem no computador do usuário, repartindo o trabalho entre processador e placa de vídeo, com servidor compatível com a interface OpenAI e interface web.
- VRAM: Memória de vídeo, o espaço rápido que fica na placa. É o recurso mais disputado da IA local.
- RAM: Memória do sistema, bem maior e bem mais lenta que a VRAM. É onde vão para morar as partes do modelo que não couberam na placa.
- Mistura de especialistas (MoE): Arquitetura em que a rede não trabalha inteira de uma vez; um roteador escolhe quais especialistas participam de cada token.
- Especialista: Bloco de pesos do modelo que o roteador chama quando considera necessário.
- Especialista compartilhado: Especialista chamado em todos os tokens, ao lado dos especialistas roteados.
- Token: Pedacinho de texto com o qual o modelo trabalha, na entrada e na saída. A velocidade de um modelo local se mede em tokens por segundo.
- Quantização (quant): Compactação do arquivo do modelo que corta precisão dos pesos para ele caber na memória disponível. UD-IQ4_XS é um formato compactado específico.
- GGUF: Formato de arquivo de modelo usado pelo llama.cpp, que pode vir dividido em várias partes.
- Cache de especialistas: Fatia da VRAM reservada para guardar cópias dos especialistas que moram na RAM e são mais chamados.
- --moe-cache-mib: chave que define o tamanho dessa fatia, em MiB.
- --moe-cache-cpu-share: fração das faltas do cache que o processador calcula quando o cache está cheio.
- -cmoe: chave que mantém na RAM os pesos de especialista que ela desloca da GPU.
- -ngl: limite de camadas empurradas para a placa; o valor 99 funciona como teto da configuração.
- --fit off: desliga o remanejamento automático que o programa faz no layout de memória.
- Contexto: Quantidade de tokens que o servidor carrega por conversa, incluindo a entrada e a resposta gerada.
- Thread: Fluxo de execução que o processador usa para trabalhar; -t 8 pede oito threads, não oito núcleos físicos.
- Build: Versão compilada do programa, identificada por número, como o b13355.
- Aquecimento: Primeira rodada de execução, antes de medir, para o cache encher e o programa estabilizar.
- Taxa de acerto: Com que frequência a placa encontra na cópia o especialista que o roteador chamou.
- PR 29887: Pedido de mudança que levou o recurso de cache de especialistas ao projeto.

Fonte: <https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md>

## Para onde ir depois

A prática que fixa tudo isso é a medição. Escolha a tarefa que você mais repete, suba o servidor no arranjo automático, anote geração e leitura depois do aquecimento, refaça com o cache dimensionado e compare. É esse par de números, e não o de outra pessoa, que diz quanto de velocidade existe na sua máquina.

Depois, vale ler por dentro o caminho que a configuração percorre. A documentação do cache de especialistas explica o mecanismo e as ferramentas de ajuste; o README do servidor traz o significado de cada chave de linha de comando; o PR mostra a decisão de projeto que originou a opção; e o repositório do llama.cpp reúne as demais chaves que resolvem gargalos de VRAM.

- Leia a documentação de cache de especialistas do llama.cpp, que descreve o mecanismo, o ajuste automático de memória e o script de medição: https://github.com/ggml-org/llama.cpp/blob/master/docs/moe-cache.md
- Consulte as opções de linha de comando do llama-server para entender -cmoe, -ngl, --fit e os demais parâmetros da montagem: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- Abra o PR 29887 para ver como o recurso entrou no projeto e com que equipamento ele foi descrito: https://github.com/ggml-org/llama.cpp/pull/29887
- Confira as duas partes do GGUF na pasta oficial UD-IQ4_XS antes de montar o caminho do -m: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/UD-IQ4_XS
- Guarde o repositório oficial do programa, onde as chaves de memória e servidor evoluem build a build: https://github.com/ggml-org/llama.cpp
- Pratique o protocolo de comparação na sua máquina mais fraca, a que você suspeita estar com especialistas na RAM, e anote os dois resultados antes de decidir qualquer compra.

Fonte: <https://github.com/ggml-org/llama.cpp>

## Além do vídeo

- O llama.cpp roda em Windows, macOS, Linux e FreeBSD, informação que o vídeo tratou só no exemplo do Windows.
- O programa aceita modelos quantizados de 1,5 a 8 bits, o que situa a UD-IQ4_XS dentro de uma faixa maior de formatos compactados.
- O llama.cpp inclui servidor compatível com a interface OpenAI e interface web, detalhes que não entraram na explicação do ganho de velocidade.
- No relato, o contexto de 32K rendia cerca de 31 tokens por segundo antes da chave, número ligeiramente acima dos 30,8 medidos na comparação formal.
- A variante do Legion 5 Pro foi lançada pela Lenovo pensada para jogos, e não para rodar modelos de 35 bilhões de parâmetros localmente.
- O relato descreve a carga repetida de arquivos de código como fonte de fadiga de espera no fluxo de programação, o argumento de uso que motivou o teste.
- A leitura de 268 para 260 tokens por segundo foi medida com dois prompts idênticos de 6.280 tokens, formato de medição que o vídeo citou sem detalhar o número de prompts.
- O ganho de cerca de 5% da divisão de faltas foi observado com o cache já dimensionado, condição que muda o peso do ajuste fino.
