# ComfyUI: um comando baixa os 9,76 GiB e monta o vídeo com som

_2026-12-20 · tutorial_

Esta apostila monta, degrau por degrau, a geração de vídeo com áudio dentro do ComfyUI rodando na sua máquina, usando a conversão INT4 de 9,76 GiB do SANA-Video 2.5 few-step, que chega com nó personalizado e fluxo de exemplo. Você vai aprender a extrair o nó na raiz de custom_nodes, rodar o instalador com o programa fechado e chamar o único comando que baixa os pesos já convertidos, o codificador de texto e os dois decodificadores das páginas oficiais. Depois vai conferir o mapa de caminhos que a preparação escreve no seu disco, carregar o fluxo na tela e preencher as medidas do teste registrado: 768 × 448, 5 segundos, 4 passos, 24 FPS e semente 42. No fim, você lê as mensagens de sucesso do terminal, reconhece cada erro descrito na documentação, sabe o que este pacote não faz e quais licenças valem para cada peça baixada.

## O que você terá no fim

No fim do caminho você tem um MP4 de 5 segundos com a faixa de áudio estéreo gravada no mesmo arquivo, produzido por um ComfyUI local, sem servidor e sem caçar arquivo em site de terceiros. O pacote que viabiliza isso é uma conversão INT4 do modelo SANA-Video 2.5 few-step, com transformer convertido de cerca de 9,76 GiB, entregue junto de um nó personalizado do ComfyUI e de um fluxo de exemplo.

A escada tem sete degraus: Extrair o nó na pasta certa, rodar o instalador com o programa fechado, chamar o comando que baixa tudo, conferir as três pastas de componentes, abrir o fluxo de exemplo na tela, deixar o campo de recursos em branco e marcar os números da primeira geração. Nenhum deles exige download manual de peso.

Você também vai sair sabendo ler o resultado: as duas mensagens que o terminal precisa imprimir antes de você abrir o fluxo, o arquivo de mapa que diz onde cada peça mora no seu disco e os limites declarados na documentação da conversão, como resolução e duração que não foram validadas nesta integração.

O ponto conceitual que sustenta tudo é um só: o formato dos pesos é fatiado e próprio, então quem entende esses arquivos é o nó incluído no pacote, e não um carregador genérico. Isso explica por que endereço de pasta e mapa de caminhos são parte da instalação, e não detalhe de organização.

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## O pacote INT4: o que é e por que ele poupa a sua tarde

![O checkpoint BF16 original de 33,9 GB vira um transformer INT4 de cerca de 9,76 GiB.](figuras/02-o-pacote-int4-o-que-e-e-por-que-ele-poup.png)

_O checkpoint BF16 original de 33,9 GB vira um transformer INT4 de cerca de 9,76 GiB._

Trata-se de uma conversão independente e experimental dos pesos few-step do SANA-Video 2.5 oficial, com nó ComfyUI correspondente e fluxo de exemplo. A página do repositório é explícita: não é um lançamento oficial da NVIDIA. O modelo original e a pesquisa são creditados a NVIDIA / Efficient-Large-Model SANA-Video 2.5, e o código de arquitetura e inferência de origem vem de NVlabs/Sana.

O ganho prático está no tamanho e no caminho de instalação. O transformer convertido ocupa cerca de 9,76 GiB, e o checkpoint BF16 original de 33,9 GB não é necessário para a inferência nesse fluxo. O caminho clássico, que monta a mesma coisa a partir das peças soltas, falha no tempo: cada peça mora num site diferente, com versão e licença próprias.

O formato exige disciplina de pasta. Os pesos vêm fatiados, com um manifest que referencia cada fragmento, e o carregamento depende do nó incluído no pacote. Mover fragmento para models/diffusion_models, renomear a pasta do modelo ou esconder o nó dentro de outro complemento são as três maneiras mais comuns de a instalação não funcionar.

Existe ainda uma separação de scripts que vale decorar: 2_DOWNLOAD_PREQUANTIZED.cmd instala os arquivos já convertidos que estão neste repositório, enquanto 2_DOWNLOAD_AND_QUANTIZE.cmd serve para criar uma conversão nova a partir dos pesos originais. Para montar o ambiente deste pacote, usa-se o primeiro.

- A pasta de pesos deve permanecer íntegra: O manifest.json e todos os fragmentos weights-*.safetensors que ele referencia precisam estar juntos.
- Mantenha o nome da pasta fewstep-int4-g64, porque é ele que a integração espera encontrar em models/sana_video25/.
- O nó é obrigatório: Sem a pasta do complemento dentro de custom_nodes, o formato fatiado não tem quem o carregue.

```
The converted transformer is approximately 9.76 GiB.
It requires the custom node provided here.
It is a sharded custom format, not a checkpoint for ComfyUI's generic diffusion loader, GGUF, or NVFP4.
The weights folder must contain manifest.json and every weights-*.safetensors shard referenced by it .
Retain the fewstep-int4-g64 folder name.
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Como isso funciona na sua máquina

A execução é sequencial, e isso muda a maneira como você interpreta a demora. Codificação de texto, inferência do transformer, decodificação de áudio e decodificação de vídeo acontecem uma depois da outra, cada fase entregando o resultado para a próxima. Não há um pipeline paralelizado rodando ao mesmo tempo.

O esquema de memória é o que torna 9,76 GiB viável numa placa de consumo. Os blocos quantizados dos transformers de vídeo e de áudio ficam na memória RAM do sistema, e um bloco pareado é transferido para o CUDA por vez. As matrizes individuais são reabertas em BF16 para que as operações padrão do PyTorch funcionem: a implementação não usa kernels nativos de matmul INT4 empacotado.

A decodificação de vídeo usa tiling espacial e temporal, ou seja, corta a saída em blocos menores de imagem e de tempo. Juntos, o offload de blocos e o tiling são os dois fatores que definem desempenho e consumo de memória, e é por isso que a mesma geração se comporta de jeito diferente conforme a resolução e a duração.

Leia o número com cuidado: 9,76 GiB é tamanho de pesos armazenados, não requisito medido de VRAM. Não dá para concluir dessa medida quantos gigabytes de vídeo a sua placa vai usar, nem quanto tempo a geração leva.

Há um detalhe de Windows que virou projeto. O leitor de checkpoint com patch usa leitura de arquivo em buffer para escapar do caminho de leitura de tensores com mapeamento de memória, que derrubava a conversão no Windows. Se a conversão local falhar em torch/storage.py, o pacote já traz a versão corrigida do arquivo de quantização.

```
Format identifier: sana25-group-int4-v1 .
Symmetric INT4 storage for selected attention and MLP matrix weights, grouped by 64 input values.
BF16 scales; selected small layers, gates, norms and other unselected weights retain their source precision.
Quantized audio/video transformer blocks stay in system RAM and one paired block is transferred to CUDA at a time.
Individual matrices are unpacked to BF16 for standard PyTorch operations.
This implementation does not use native packed INT4 matmul kernels.
Text encoding, transformer inference, audio decoding and video decoding run sequentially.
Video decoding uses spatial and temporal tiling.
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## O teste registrado e o que os números querem dizer

Uma geração completa foi testada em Windows 11 com uma NVIDIA RTX 5060 Ti de 16 GB, saída em 768 × 448, 5 segundos, 24 FPS e 4 passos, com faixa de áudio estéreo dentro do MP4 salvo. Essa é a base de tudo que vem adiante: um registro de que o caminho atravessou de ponta a ponta numa máquina, documentado antes de qualquer tabela de suportabilidade.

A própria documentação qualifica o resultado como teste funcional, não benchmark, e não o trata como garantia para qualquer prompt, duração, resolução ou placa. Isso significa que 4 passos é apenas o valor com que a geração completa passou, não o ponto ótimo comprovado do modelo.

Duas ausências de medição importam para quem vai planejar hardware: tempo de geração e pico de uso de memória da placa não foram registrados, e a fidelidade da fala gerada não foi avaliada de forma independente. Ou seja, os números servem como receita de partida, não como previsão de desempenho na sua RTX.

Sobre qualidade, não existe comparação controlada entre BF16 e INT4 nem avaliação ampla de hardware. Qualquer afirmação de que a conversão perde ou ganha qualidade em relação ao original está fora do que foi publicado.

Sobre resolução, o modelo de origem anuncia saída em 1344 × 768. O teste inicial desta integração usou 768 × 448, valor menor, e a documentação informa que resolução cheia e clipes mais longos não foram validados aqui. Subir resolução acima do registrado é aposta sua, e o sinal de que a aposta está cara é a placa reclamar de memória no meio da geração.

- 768 × 448 é o par de largura e altura da única geração completa registrada, comparável apenas a si mesmo.
- 5 segundos é a duração validada nesta integração; clipes mais longos não foram validados aqui.
- 4 passos é o valor do teste, dentro do conjunto de 4 ou 8 passos que o checkpoint few-step aceita.
- 24 FPS é a taxa de quadros da saída; 16 GB é a memória da placa do teste, não um requisito anunciado.
- Semente 42 fixa a aleatoriedade para que a repetição do teste produza o mesmo tipo de resultado.

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Antes de começar

A premissa é que o ComfyUI já está instalado e abrindo, com a placa NVIDIA respondendo por CUDA. Se essa parte ainda não existe na sua máquina, o caminho oficial é clonar o repositório e instalar as dependências num ambiente Python com PyTorch funcionando, ou usar o instalador de desktop, o pacote portátil ou a nuvem, todos listados na página do projeto.

Quando o texto diz pasta principal do ComfyUI, ele quer dizer a pasta que contém main.py, custom_nodes e models. É em relação a ela que todos os caminhos desta apostila existem, e é por isso que a instalação é um problema de endereço antes de ser um problema de download.

Duas coisas você garante à mão: Espaço livre para o bloco de pesos de 9,76 GiB, mais as peças que vêm depois, e um terminal aberto na pasta do complemento. O ComfyUI precisa estar fechado no momento do instalador, porque ele escreve o ambiente de trabalho ao lado do programa em execução.

A preparação cria um ambiente separado, chamado worker_env, e reaproveita o PyTorch CUDA que já está no seu ComfyUI. Essa escolha mantém pequeno o download de bibliotecas e evita brigar com o que já funciona hoje, mas tem um requisito de idioma: o script de ambiente manual aceita interpretadores Python 3.11 para cima, e o inicializador reconhece de imediato os ambientes .venv313 e .venv na raiz do programa.

- Confirme a pasta principal do ComfyUI: Ela precisa ter main.py, custom_nodes e models.
- Confirme placa NVIDIA com CUDA ativo no ComfyUI, abrindo uma geração qualquer que já exista na sua instalação.
- Reserve espaço livre em disco para os 9,76 GiB do transformer convertido e para o codificador de texto e os decodificadores que descem em seguida.
- Feche o ComfyUI antes de rodar o instalador.
- Instalação manual do ComfyUI, caso ainda não exista: clone o repositório, instale as dependências e execute o programa principal.

```
git clone https://github.com/Comfy-Org/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt
python main.py
```

Fonte: <https://github.com/Comfy-Org/ComfyUI>

## Passo a passo: os sete degraus

O passo a passo começa com a pasta de instalação arrumada e o ambiente pronto. Cada item abaixo diz a ação, onde executar e o resultado esperado, para você saber se deu certo antes de seguir.

Nenhum degrau pede download manual de peso. Quem traz os arquivos é o comando do degrau 3, e quem escreve o mapa de caminhos é a própria preparação, no seu disco.

1. Extraia ComfyUI-SANA25-Experimental.zip e solte a pasta ComfyUI-SANA25-Experimental direto na raiz de custom_nodes/, na pasta principal do ComfyUI. Resultado esperado: a pasta do nó existe em custom_nodes/ com o instalador 1_INSTALL.cmd visível dentro dela, e o nó não está aninhado dentro de outro complemento.
2. Feche o ComfyUI e execute 1_INSTALL.cmd dentro da pasta do nó. Resultado esperado: o ambiente worker_env é criado ao lado, reaproveitando o PyTorch CUDA do seu ComfyUI, sem instalar um PyTorch novo por cima.
3. Execute 2_DOWNLOAD_PREQUANTIZED.cmd na mesma pasta do nó e aguarde. Resultado esperado: o terminal encerra com Ready: seguido de Preparation completed, a pasta models/sana_video25/fewstep-int4-g64/ fica completa e a preparação grava models/sana_video25/assets.json.
4. Abra models/sana_video25/ no explorador de arquivos. Resultado esperado: as pastas downloads/sana25, downloads/ltx e downloads/minimax existem e estão populadas, com text_encoder, vae e audio_vae em seus lugares.
5. Abra ou arraste SANA25_5s_Test.json para a tela do ComfyUI. Resultado esperado: o grafo aparece montado ligando o nó do modelo ao bloco de criar vídeo e ao de salvar, com o áudio no caminho.
6. Deixe o campo assets_root em branco no nó. Resultado esperado: o nó resolve sozinho os caminhos lidos do arquivo de mapa escrito na preparação.
7. Preencha as medidas do teste registrado e dispare a fila. Resultado esperado: sai um MP4 de 5 segundos na pasta de saída, com a faixa de áudio estéreo gravada dentro.

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Degraus 1 e 2: o nó no lugar certo e o instalador

Antes de baixar qualquer peso, arruma-se o endereço. O pacote chega zipado e a pasta de código vai diretamente dentro de custom_nodes, nunca escondida dentro de outro complemento. É esse nó que carrega os pesos depois, porque o formato fatiado não é entendido por carregador genérico nenhum.

O instalador mora dentro da pasta do complemento e pede o programa fechado, um detalhe curto que muita gente pula e depois atribui ao modelo. Ele cria o worker_env separado e reaproveita o CUDA que já está no ComfyUI: menos download de bibliotecas e nenhuma disputa com o ambiente que já funcionava.

O inicializador procura o ambiente Python da raiz do programa e encontra de imediato nos layouts mais comuns, reconhecendo .venv313 e .venv. Quando o seu layout é diferente, existe o script de configuração manual, que aceita interpretadores do 3.11 para cima.

Confira o degrau antes de seguir: A pasta do nó na raiz de custom_nodes e o instalador visível dentro dela. É nesse arquivo que o próximo clique acontece, e é a ausência dele na lista de nós que costuma denunciar instalação aninhada.

- O instalador precisa estar exatamente em C:\ComfyUI\custom_nodes\ComfyUI-SANA25-Experimental\1_INSTALL.cmd quando a pasta principal é C:\ComfyUI.
- O manifest dos pesos precisa estar em C:\ComfyUI\models\sana_video25\fewstep-int4-g64\manifest.json no mesmo exemplo de caminho.

```
Download ComfyUI-SANA25-Experimental.zip and extract its code folder to the destination above.
Close ComfyUI.
Run 1_INSTALL.cmd inside that code folder.
It creates a separate worker_env and reuses your ComfyUI CUDA PyTorch.
The launcher detects .venv313 or .venv inside your main ComfyUI folder.
Other Python layouts can run setup_env.py with their own ComfyUI Python 3.11+ interpreter.
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Degrau 3: o comando que baixa tudo

Este é o movimento que sustenta a ideia inteira. Um único comando puxa os pesos INT4 já convertidos do próprio repositório e, em seguida, baixa o codificador de texto e os decodificadores de vídeo e de áudio, cada um na sua página oficial de origem. Acaba a caçada manual de arquivo, que era a parte que consumia a tarde.

O script reconhece cópia local: Se todos os fragmentos INT4 e o manifest já estiverem no lugar, ele usa essa cópia e segue direto para o codificador e os decodificadores. Isso importa quando você já baixou os pesos por outro caminho ou quando precisa refazer só uma parte da preparação.

O sinal de sucesso vem em duas mensagens, e é nelas que você confia antes de abrir o fluxo: Ready: e, depois, Preparation completed. Preparação que termina sem a segunda mensagem não terminou, por mais que a barra de download tenha chegado ao fim.

A preparação escreve models/sana_video25/assets.json, um mapa com a localização de todos os componentes no seu próprio disco. Esse arquivo é a prova de que a instalação é sua, e não uma cópia do que funcionou em outra máquina.

Imagine que você moveu a pasta do ComfyUI para outro disco depois da preparação: o mapa continua apontando para o endereço antigo. Repetir o comando na instalação atual reescreve os caminhos e resolve, enquanto copiar assets.json de outra máquina só empurra o erro para o primeiro clique.

```
Run 2_DOWNLOAD_PREQUANTIZED.cmd inside the same code folder.
Wait for Ready: and Preparation completed messages.
Preparation creates models/sana_video25/assets.json with the locations of all the components on your own machine.
If you have already downloaded and placed every INT4 shard and manifest.json , the prequantized preparation script uses that local copy and proceeds to the encoder and VAEs.
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Degrau 4: o mapa e as três pastas dos componentes

Três origens diferentes terminam num endereço só. O codificador de texto Qwen3-VL-4B, vindo do SANA-Video 2.5, ocupa downloads/sana25/text_encoder/; o VAE de vídeo LTX, da versão LTX-2.3-Diffusers, ocupa downloads/ltx/vae/; e o VAE de áudio MiniMax H3 ocupa downloads/minimax/audio_vae/, tudo sob a raiz models/sana_video25/ criada pela preparação.

A separação não é capricho. Cada peça tem licença própria e página oficial, e os pesos desses componentes não são duplicados dentro deste repositório. Copiar pasta de outro projeto para preencher uma gaveta vazia cria um problema de procedência para todo mundo.

O nó lê exatamente essa organização na hora de carregar, então gaveta vazia significa preparação interrompida no meio. A resposta certa é repetir o comando do degrau 3 e esperar a mensagem completa, não remanejar arquivos pela interface.

Fica a regra que serve para qualquer integração de modelo: o arquivo que diz onde as peças moram pertence à sua máquina, não ao pacote. Um mapa copiado de outro computador pode conter os caminhos absolutos de lá, e aí o nó procura numa rua que não existe no seu disco.

- Qwen3-VL-4B text encoder: Codificador de texto, vem da página do SANA-Video 2.5 e mora em downloads/sana25/text_encoder/.
- LTX video VAE: Decodificador de vídeo, vem do LTX-2.3-Diffusers e mora em downloads/ltx/vae/.
- MiniMax H3 audio VAE: Decodificador de áudio, vem do MiniMax-H3 e mora em downloads/minimax/audio_vae/.
- Antes de seguir, confirme as três pastas populadas e o arquivo de mapa na raiz.

```
C:\ComfyUI\models\sana_video25\fewstep-int4-g64\manifest.json
C:\ComfyUI\custom_nodes\ComfyUI-SANA25-Experimental\1_INSTALL.cmd
models/sana_video25/fewstep-int4-g64/
downloads/sana25/text_encoder/
downloads/ltx/vae/
downloads/minimax/audio_vae/
models/sana_video25/assets.json
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Degraus 5 e 6: o fluxo na tela e o campo de recursos vazio

O pacote traz um fluxo pronto, e ele não mora em pasta de modelo. SANA25_5s_Test.json se abre ou se arrasta direto para a tela do ComfyUI, e o grafo aparece montado: a cadeia vai do nó do modelo para o bloco que cria o vídeo e deste para o nó que salva, com o áudio no caminho. Entender essa sequência é o que permite ajustar o resto com critério.

Se a sua versão do ComfyUI não tem esses nós centrais de vídeo, a saída é ligar as saídas de imagem e de áudio do nó SANA ao nó de combinar que você já usa e definir a taxa de quadros dele em 24. O resultado é o mesmo arquivo com som, só com outro caminho de montagem na tela.

Aqui vive a pegadinha mais silenciosa da instalação. O campo assets_root aceita caminho, mas o certo é deixá-lo em branco. Em branco, o nó vai direto ao mapa que a preparação acabou de escrever no seu disco.

Escrever um endereço solto nesse campo faz o nó procurar em outra pasta e falhar sem explicação bonita. Se um dia você mudar o peso de lugar, aponte a pasta que guarda o mapa, jamais um fragmento isolado de peso. É a mesma distinção de sempre: pasta do conjunto, não arquivo solto.

Com o campo limpo e o grafo carregado, falta só a ficha de ajustes da primeira geração.

- Arraste o arquivo JSON para a tela em vez de copiá-lo para dentro de pasta de modelo.
- Confira na tela se as três ligações existem: nó do modelo, criação do vídeo e salvamento com áudio.

```
SANA25_5s_Test.json
Open or drag it into the ComfyUI canvas; it does not belong in a model folder.
The sample workflow connects SANA-Video 2.5 INT4 → Create Video → Save Video , including audio.
If your ComfyUI version lacks the core video nodes, connect the SANA node's images and audio outputs to your existing Video Combine node and set its frame rate to 24.
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Degrau 7: os números da primeira geração

Feche o tamanho do primeiro arquivo com as medidas do teste registrado, e não com as medidas anunciadas pelo modelo de origem: 768 × 448, 5 segundos, 4 passos, 24 FPS e semente 42, com assets_root em branco. É a única combinação descrita como tendo passado numa geração completa nesta integração.

A contagem de passos não é livre. O checkpoint few-step trabalha com 4 ou 8 passos, e o teste inicial usou 4. Começar por 4 também encurta o ciclo de tentativa e erro quando a memória da placa é o fator limitante.

A semente fixa em 42 serve para repetição comparável: mexendo só num parâmetro por vez, você atribui a mudança àquela variável. Fora do teste registrado, o mesmo valor não garante o mesmo tipo de resultado em outro prompt, duração ou placa.

Se a placa estourar de memória no meio da geração, desça para 512 × 288 e mantenha 5 segundos com 4 passos. Essa é a receita documentada para CUDA out of memory, e não uma otimização de qualidade.

Depois de ajustar, refaça a fila e confira a saída: o arquivo precisa sair na pasta de saída com a trilha estéreo dentro, e o mapa precisa apontar para caminhos do seu disco.

- Assets_root: em branco.
- Largura × altura: 768 × 448 no teste; 1344 × 768 é o que o modelo de origem anuncia, sem validação nesta integração.
- Duração: 5 segundos; clipes mais longos não foram validados aqui.
- Passos: 4 no teste, com 8 como única outra opção do checkpoint few-step.
- Saída: 24 FPS.
- Semente: 42, para repetição comparável.

```
assets_root Leave blank
Width × height 768 × 448
Duration 5 seconds
Steps 4
Seed 42
Output frame rate 24 FPS
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Teste de pronto

O teste de pronto tem duas metades: O terminal, antes de abrir o fluxo, e o arquivo de mapa, depois da primeira saída. Quem confere só a primeira metade aprende a instalar e depois não sabe explicar por que quebrou.

Na primeira rodada o nó carrega bloco por bloco a partir da memória do sistema, então um silêncio no meio da geração não é travamento. A barra parada por alguns instantes faz parte do esquema de offload, e o que distingue espera de pane é a chegada do arquivo com a trilha de som.

- [ ] O terminal do comando de download terminou imprimindo Ready: e Preparation completed. Se a segunda mensagem não apareceu, a preparação não acabou.
- [ ] A pasta models/sana_video25/fewstep-int4-g64/ existe com o manifest.json e os fragmentos weights-*.safetensors juntos, com o nome da pasta preservado.
- [ ] As pastas downloads/sana25, downloads/ltx e downloads/minimax existem e não estão vazias.
- [ ] O nó aparece na lista de nós do ComfyUI depois de reiniciar o programa, e a pasta dele está diretamente dentro de custom_nodes.
- [ ] O grafo carrega na tela com as ligações entre o nó do modelo, a criação do vídeo e o salvamento com áudio.
- [ ] Ao disparar a fila, aparece um MP4 de 5 segundos na pasta de saída, com a faixa de áudio estéreo no mesmo arquivo.
- [ ] Abrindo models/sana_video25/assets.json, todos os caminhos começam no seu disco, no endereço da sua instalação.

```
Start ComfyUI, load SANA25_5s_Test.json , and queue the supplied prompt.
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Erros comuns e como sair de cada um

Quatro falhas cobrem quase tudo que aparece neste caminho, e cada uma tem resposta documentada. Falta de memória na placa desce para 512 × 288, com 5 segundos e 4 passos. Mensagem de Missing assets.json significa preparação interrompida: rode o comando de novo e espere terminar.

Nó ausente da lista é problema de pasta, não de modelo. Verifique se a pasta do complemento está diretamente dentro de custom_nodes, reinicie o ComfyUI e leia o log de inicialização, que é onde o carregamento do nó conta o que falhou.

Caminho errado no campo de recursos produz o erro mais traiçoeiro, porque a mensagem não aponta a causa. Assets_root apontando para um fragmento isolado faz o nó procurar fora do conjunto; a resposta é deixar o campo em branco ou indicar a pasta que contém o mapa.

Mapa copiado de outro computador funciona até o primeiro clique, já que traz endereços absolutos que não existem no seu disco. A saída é rodar a preparação na sua instalação, e não editar o arquivo à mão.

Na conversão local no Windows, se o processo cair em torch/storage.py, use o arquivo de quantização corrigido que já vem no pacote, com o leitor de safetensors em buffer.

Fato e hipótese têm fronteiras aqui. É fato que uma geração completa passou em 768 × 448, 5 segundos, 4 passos e 24 FPS numa RTX 5060 Ti de 16 GB. É hipótese qualquer ganho ou perda de qualidade frente ao BF16, porque não há comparação controlada publicada, e é aposta própria subir para 1344 × 768 ou passar de 5 segundos nesta integração.

- CUDA out of memory no meio da geração: Reduza para 512 × 288 e mantenha 5 segundos com 4 passos.
- Missing assets.json: Repita o comando de download pré-convertido e aguarde a preparação terminar por completo.
- Nó não aparece na lista: Pasta direto em custom_nodes, reinício do ComfyUI e leitura do log de inicialização.
- Assets_root com caminho solto: deixe em branco ou aponte a pasta que guarda o mapa, nunca um fragmento de peso.
- Saída sem som: Confirme no grafo que a saída de áudio chega ao nó de salvar ou ao seu nó de combinar com taxa em 24.
- Antes de culpar o modelo, confirme os três degraus de endereço: pasta do nó, integridade da pasta de pesos e existência do mapa.

```
For a CUDA out-of-memory error, try 512 × 288, 5 seconds, 4 steps .
For Missing assets.json , run 2_DOWNLOAD_PREQUANTIZED.cmd and wait for preparation to finish.
If the node is missing, verify its folder is directly inside custom_nodes , then restart ComfyUI and inspect its startup log.
If Windows conversion crashes in torch/storage.py , use the included patched sana25/quant.py with BufferedSafetensorsReader .
```

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Fronteira do pacote e licença de cada peça

A integração faz texto para vídeo com áudio gerado, e só. Ela não acrescenta referências de imagem, clonagem de voz, troca de personagem nem suporte a LoRA do H3. Recursos que existem no trabalho de origem não se transferem automaticamente para esta conversão com nó de ComfyUI.

Cada peça baixada carrega a própria licença, e isso é razão suficiente para não duplicar nem embolar arquivos. Os pesos do checkpoint few-step e o VAE de áudio MiniMax H3 estão sujeitos à MiniMax H3 Community License, conforme a documentação do SANA-Video 2.5. A página do modelo de origem também traz um rótulo Apache-2.0, e a documentação é clara: esse rótulo geral não remove os termos adicionais documentados nem para o checkpoint few-step nem para os componentes baixados à parte.

A MiniMax H3 Community License vem no arquivo LICENSE do pacote, com atribuição em NOTICE. Ela traz condições de uso e redistribuição e exclusões territoriais que incluem Estados Unidos, União Europeia, Reino Unido e Coreia do Sul, além de descrever uma via para pedir autorização separada. Quantizar não concede direitos extras nem remove essas condições.

A integração personalizada e o código-fonte adaptado que acompanham o pacote estão sob Apache-2.0, nos arquivos LICENSE e NOTICE.md da pasta do complemento. Codificadores e VAEs baixados separadamente mantêm as licenças de origem.

Antes de publicar trabalho comercial com essa saída, leia a licença completa no seu caso concreto e verifique se o seu território está dentro das exclusões. A revisão humana é obrigatória, e é nesse ponto que alguém responsável confirma se o uso pretendido cabe nos termos.

- Não faz: Referências de imagem, clonagem de voz, troca de personagem, LoRA do H3.
- Passos aceitos pelo checkpoint few-step: 4 ou 8.
- Licença dos pesos few-step e do VAE de áudio: MiniMax H3 Community License, com exclusões territoriais.
- Licença da integração personalizada e do código adaptado: Apache-2.0.
- Codificadores e VAEs baixados à parte: Mantêm a licença de cada origem.
- Este repositório é derivado quantizado independente, não é lançamento oficial da NVIDIA.

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## De onde vem o modelo: SANA-Video 2.5

O SANA-Video 2.5 é um modelo de 16 bilhões de parâmetros que gera clipes de 5 a 15 segundos em 768p com som sincronizado, em segundos e numa única placa. A espinha dorsal é atenção linear híbrida, herdada do SANA-Video 2.0 e escalada: a atenção linear mantém um estado de tamanho fixo em qualquer comprimento, o que combina com geração de horizonte longo.

O áudio entra por uma trilha paralela de 2 bilhões de parâmetros, que troca informação com todas as camadas de um modelo de vídeo de 14 bilhões por meio de cross-attention alinhada no tempo. No pré-treinamento em estágios, o áudio primeiro é bootstrapado ao lado de pesos de vídeo congelados e adaptados por LoRA; depois os 16 bilhões treinam juntos.

A velocidade vem da destilação poucos passos no espaço latente do próprio professor: os estudantes de 4 e 8 passos aprendem do MiniMax-H3 de 33 bilhões, e um pullback de Gauss-Newton através de um adaptador aprendido eleva o cosseno realizado da atualização do professor de 0,33 para 0,88. É por isso que o pacote desta apostão se chama few-step e só aceita 4 ou 8 passos.

Os números de desempenho do artigo foram medidos em placa de datacenter, e não na placa do teste local. Numa GB200, o estudante de 4 passos gera um clipe de 5 segundos em 768p com áudio em 2,9 segundos, cerca de 45 vezes mais rápido que o professor de 50 passos e de 6 a 7 vezes mais rápido que modelos H3 poucos passos, com pontuação superior a ambos em HPSv3. O estudante de 8 passos gera um clipe de 15 segundos em 14,7 segundos, contra 20,8 segundos do LTX-2.5 destilado de 8 passos, e em 9,0 segundos com Sol-Engine, MXFP8 e um decodificador de VAE pequeno. A página da demonstração registra 85,4 do estudante de 8 passos em VBench.

O artigo também descreve que, afinado com bancos de referência somente leitura, o modelo gera vídeo e som a partir de várias imagens, clipes e sons de referência, cada bem ligado a um sujeito no prompt. Essa capacidade pertence ao trabalho de origem: a integração INT4 para ComfyUI não a inclui, e não há comparação controlada publicada entre o original e a conversão.

O que você conclui dessa camada: A economia de tamanho que torna o pacote viável numa RTX 5060 Ti de 16 GB resulta de um modelo destilado para poucos passos e de uma estratégia de quantização com blocos em RAM. O que você não conclui: qualquer promessa de tempo de geração na sua placa.

Fonte: <https://arxiv.org/abs/2611.37711>

## Glossário

- INT4: Formato numérico de 4 bits por peso, que guarda cada número com muito menos bytes que a precisão original e por isso encolhe o arquivo.
- BF16: Precisão numérica de brain float 16 bits, usada como formato de origem do checkpoint grande e como formato em que as matrizes são reabertas na hora do cálculo.
- Few-step: Modelo destilado para gerar em poucos passos, aqui 4 ou 8, em vez das dezenas de passos de um modelo completo.
- Quantização: Converter pesos de precisão maior para precisão menor segundo regras definidas, trocando parte da fidelidade numérica por espaço e largura de banda.
- Shard: Fragmento de um modelo grande gravado em arquivo separado, que precisa ser lido junto dos demais pelo manifest.
- Manifest.json: o arquivo que lista os fragmentos de peso que pertencem ao conjunto e como o carregador deve montá-los.
- Assets.json: o mapa escrito pela preparação na sua máquina, com o endereço local de cada componente.
- Assets_root: campo do nó que indica em que pasta fica o mapa; o valor recomendado é deixá-lo em branco.
- VAE: Decodificador que transforma a representação comprimida do modelo em mídia visível ou audível; aqui há um de vídeo e um de áudio.
- Codificador de texto: Modelo que lê o prompt e o converte na representação numérica que o transformer consome.
- Custom_nodes: pasta do ComfyUI onde vivem os complementos; um nó aninhado dentro de outro não é carregado.
- CUDA: Plataforma da NVIDIA que faz o cálculo rodar na placa de vídeo.
- Offload de blocos: Manter camadas na memória do sistema e trazer uma por vez para a placa.
- Tiling: Cortar imagem ou vídeo em blocos menores para caber na memória disponível.
- Worker_env: ambiente Python separado criado pelo instalador, que reaproveita o PyTorch CUDA do ComfyUI.
- Semente: Número que controla a aleatoriedade da geração, permitindo repetir um resultado.
- GGUF e NVFP4: Formatos de pesos quantizados que este pacote fatiado não utiliza.
- Cross-attention: Mecanismo em que uma trilha de dados consulta a outra; aqui o áudio conversa com o vídeo camada por camada.
- LoRA: Adaptação de pequeno porte aplicada sobre pesos congelados, sem regravar o modelo inteiro.
- VBench e HPSv3: Métricas usadas em publicações para pontuar qualidade de vídeo gerado; servem para comparar testes, não para prever a sua saída.

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Plano de 7 dias

O plano abaixo só reparte em dias os degraus já descritos, um por dia, com a conferência do dia anterior como condição para avançar.

A progressão de dificuldade é proposital: Os primeiros dias são de endereço e ambiente, a metade é de download e leitura de mapa, e o fim é geração controlada, com variação só depois do primeiro arquivo com som.

- Dia 1: Identifique a pasta principal do ComfyUI, com main.py, custom_nodes e models, e confirme espaço livre para os 9,76 GiB. Resultado esperado: você escreve o caminho da sua instalação sem consultar nada.
- Dia 2: Extraia ComfyUI-SANA25-Experimental.zip para a raiz de custom_nodes, feche o ComfyUI e rode 1_INSTALL.cmd. Resultado esperado: o worker_env aparece ao lado e o nó está na lista.
- Dia 3: Rode 2_DOWNLOAD_PREQUANTIZED.cmd na pasta do nó e acompanhe até o fim. Resultado esperado: Ready: e Preparation completed impressos no terminal.
- Dia 4: Abra models/sana_video25/ e confira as três pastas de componentes e o assets.json. Resultado esperado: nenhuma gaveta vazia e o mapa existindo na raiz.
- Dia 5: Abra o ComfyUI, arraste SANA25_5s_Test.json para a tela e deixe assets_root em branco. Resultado esperado: grafo carregado com imagem e áudio chegando ao nó de salvar.
- Dia 6: Gere com 768 × 448, 5 segundos, 4 passos, 24 FPS e semente 42. Resultado esperado: MP4 na pasta de saída com a faixa estéreo dentro.
- Dia 7: Repita a fila trocando um valor por vez, com 8 passos como alternativa do checkpoint, e teste 512 × 288 se a memória estourar. Resultado esperado: você sabe qual variável mexeu em quê, e onde a placa reclamou.

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Para onde ir depois

Depois do primeiro arquivo, o caminho natural é voltar ao endereço do pacote e ler a página de origem com os olhos de quem já instalou: a lista de arquivos, os termos de licença e a tabela de componentes ganham outro sentido quando você sabe onde cada um caiu no seu disco.

- Releia a página do repositório WolverBEan/SANA-Video 2.5 Few-Step INT4 no Hugging Face, em https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI, conferindo a seção de licença antes de qualquer uso comercial.
- Abra a documentação do artigo em https://arxiv.org/abs/2611.37711 para entender de onde vêm os 4 e os 8 passos e o que a destilação few-step faz.
- Experimente a demonstração pública em https://huggingface.co/spaces/JunsongChen/sana-video-2.5 para ver o comportamento do modelo de origem, lembrando que os tempos ali são de outra máquina.
- Estude a estrutura de complementos do ComfyUI em https://github.com/Comfy-Org/ComfyUI e nos documentos oficiais, em https://docs.comfy.org, sobretudo a página de escrita de nós personalizados e a de solução de problemas.
- Pratique a leitura de mapa: Abra assets.json, mova a pasta de pesos para outro endereço e observe o que quebra, depois refaça a preparação e compare.
- Monte sua própria variação do fluxo de exemplo: duplique o grafo, mude só a semente e salve os dois arquivos lado a lado para comparar.

Fonte: <https://huggingface.co/WolverBEan/SANA-Video-2.5-INT4-ComfyUI>

## Além do vídeo

- A página do repositório informa que os downloads desse modelo não são rastreados no Hugging Face, então não existe contagem de downloads para citar.
- Nenhum provedor de inferência mantém esse modelo implantado, segundo a própria página.
- A árvore de modelos registra Efficient-Large-Model/SANA-Video_2.5 como base, com uma única variante quantizada.
- O repositório do ComfyUI descreve rodar modelos grandes de código aberto com 4 GB de VRAM e 8 GB de RAM, usando transmissão assíncrona de pesos.
- O ComfyUI documenta as flags --offline, para forçar tudo a rodar sem baixar nada, e --disable-partner-nodes, para desligar apenas os nós de API.
- A solução de problemas do ComfyUI sugere --disable-all-custom-nodes, ou renomear temporariamente a pasta custom_nodes, para isolar conflito de complemento.
- Nos conselhos de desempenho do ComfyUI está remover por completo nós e modelos GGUF e usar os formatos nativos, descritos como mais de duas vezes mais rápidos.
- O ComfyUI recomenda Python de 3.12 a 3.14 na instalação manual, trata torch 2.7 como mínimo e pede cu130 ou superior em placas NVIDIA série 20 para cima.
- O repositório do ComfyUI lista outras formas de instalação além da manual: aplicativo de desktop, pacote portátil, Comfy Cloud, comfy-cli e a plataforma para desenvolvedores.
- Qualquer mídia gerada pelo ComfyUI pode ser arrastada de volta para a tela e devolve o fluxo inteiro que a produziu, semente incluída.
