# Claude monta a sala em 3D no FLiTo da Apple, um móvel por vez

_2026-12-30 · noticia_

O FLiTo, modelo de pesquisa da Apple para transformar uma imagem em um objeto 3D, gera o resultado em um passo e tem pesos e código publicados. Depois de ler, você vai entender como ele aproveita a estrutura do LiTo, quais arquivos baixar, o que os tempos medidos realmente cobrem e como subir a demonstração no Mac ou no Linux. A apostila também separa o que já serve para testar de recursos em andamento e mostra onde as licenças e os limites de qualidade entram na decisão.

## O fato

O FLiTo é um modelo image-to-3D do time de pesquisa da Apple: ele recebe uma foto e produz uma representação do objeto em três dimensões. O nome completo do trabalho é FLiTo: Fast High-Fidelity 3D Generation via Image Supervision, aceito na ICLR 2027. O paper foi enviado ao arXiv em 17 de dezembro de 2026, sob o número 2612.29504, e tem Dorian Chan, Niki Nezakati, Muhammed Kocabas, Vishwanath Saragadam, Oncel Tuzel e Jen-Hao Rick Chang como autores.

A Apple publicou os pesos no Hugging Face, o código no GitHub e uma página de projeto com a demonstração oficial. Na demonstração citada na página do projeto, o Claude monta uma sala em 3D, um móvel por vez, usando o FLiTo para gerar os objetos. Pesos, código e receitas de treino estão disponíveis para quem quiser rodar o modelo na própria máquina ou repetir o processo de treinamento.

Os tempos de destaque da publicação são 0,2 segundo na GPU NVIDIA B200 e 3,2 segundos num MacBook com M5 Max. Esses valores correspondem ao gerador de um passo e a um recorte específico de medição, explicado mais adiante. A página do Hugging Face também informa que o modelo não está implantado em Inference Providers; o uso direto documentado é pela demonstração e pelo código do repositório.

Fonte: <https://apple-aiml-research.github.io/ml-flito/>

## Por que isso importa

Modelos de geração 3D podem precisar de muitas etapas para transformar ruído ou uma representação intermediária no objeto final. Cada etapa adiciona trabalho de inferência, ou seja, o processamento necessário para usar um modelo já treinado. Isso aumenta o custo e dificulta aplicações interativas, em que a pessoa espera ver e ajustar um resultado sem interromper o fluxo de trabalho.

O FLiTo usa destilação para reduzir esse número de etapas. Na destilação, um modelo menor ou mais barato aprende a reproduzir o comportamento de um modelo de referência, chamado de teacher. O ponto difícil, descrito no resumo do paper, é que a qualidade costuma cair quando se tenta reduzir drasticamente o número de passos, sobretudo ao chegar a um único passo.

A resposta proposta pelo trabalho é combinar a aproximação do teacher com supervisão 2D. O objetivo variacional desenvolvido pelos autores une a reconstrução da imagem de condicionamento à correspondência com a distribuição produzida pelo gerador 3D de referência. Em cima dessa formulação, entram sinais complementares de correspondência de distribuições de características, consistência semântica e preferência humana. As ablações do paper analisam a contribuição de cada sinal e mostram que a supervisão 2D é particularmente útil no regime de um único passo.

Fonte: <https://arxiv.org/abs/2612.29504>

## Como o FLiTo transforma uma foto em 3D

![A foto vira tokens latentes e o decoder do LiTo os transforma em 3D Gaussians.](figuras/03-como-o-flito-transforma-uma-foto-em-3d.png)

_A foto vira tokens latentes e o decoder do LiTo os transforma em 3D Gaussians._

O FLiTo é destilado do teacher LiTo flow matching e gera os tokens latentes do tokenizer do LiTo. Tokenizer, aqui, é a peça que representa o objeto em uma forma compacta de tokens; decoder é a peça que converte esses tokens de volta em uma saída 3D. Separar geração e decodificação permite que o FLiTo aproveite a representação construída para o LiTo.

O decodificador do LiTo transforma os tokens em 3D Gaussians, pontos usados para representar uma cena com aparência dependente do ponto de vista. Em termos simples, a cor e a aparência percebida podem mudar conforme o ângulo de observação, em vez de cada ponto ter apenas uma cor fixa. A partir da mesma base também se produzem malhas, que descrevem a superfície do objeto por elementos geométricos como triângulos.

O caminho de um passo recebe uma imagem e evita as 25 etapas do teacher flow matching. Esse teacher é amostrado com 25 passos Heun e CFG 3.0. A velocidade vem dessa redução do processo de geração, enquanto as perdas novas propostas pela Apple foram desenhadas para conservar a alta qualidade do LiTo durante a destilação. Todos os geradores recebem imagens de entrada com 518 x 518 pixels.

O codificador de imagem dos geradores é o DINOv2 da Meta. Ele não está incluído nos arquivos de checkpoints: o código o baixa da Meta por torch.hub quando cria o modelo. O DINOv2 tem licença Apache-2.0.

Fonte: <https://huggingface.co/apple/FLiTo>

## Os arquivos da geração

São nove arquivos publicados no repositório apple/FLiTo. Para começar a gerar objetos, importam primeiro os três geradores e o teacher de origem. Os checkpoints dos geradores incluem o tokenizer, o que evita tratá-los como arquivos isolados que exigem sempre um tokenizer separado na mesma rota.

Os pesos informam o tamanho do download em disco, não uma medição de memória necessária para executar. Escolher um arquivo só pelo tamanho também esconde diferenças de velocidade: entre as duas variantes de quatro passos, a DMD init é menor e mais rápida nas medições publicadas.

- Flito_1step.ckpt: gerador de um passo do paper, com 4,1 GB; é o modelo iniciado pela demonstração e a escolha mais direta para testar a proposta do trabalho.
- Flito_4step_dmdinit.ckpt: gerador de quatro passos com inicialização DMD, com 3,6 GB; entre as duas variantes de quatro passos, é a mais rápida e a menor.
- Flito_4step_mfinit.ckpt: gerador de quatro passos com inicialização MeanFlow, com 4,1 GB; é maior e mais lento que a variante DMD init nas três máquinas medidas.
- Flito_teacher_fm.ckpt: teacher LiTo flow matching, com 3,6 GB; usa 25 passos Heun e CFG 3.0 e é o modelo do qual os FLiTo são destilados. No repositório do GitHub, a qualidade dele é descrita como highest, enquanto os três geradores FLiTo são marcados como prototyping.

Fonte: <https://huggingface.co/apple/FLiTo>

## Tokenizer, estágios de treino e cabeça O-Voxel

Os outros cinco arquivos atendem sobretudo a treino, decodificação de malha e etapas específicas da receita de destilação. Eles não precisam ser todos baixados para o primeiro teste com o gerador de um passo. A própria demonstração e as receitas baixam os checkpoints de que precisam, uma vez por arquivo, para artifacts/checkpoints/.

O teacher MeanFlow e o checkpoint do estágio um da receita DMD init ajudam a explicar por que o repositório publica também pesos grandes que não aparecem como opção principal de inferência. Eles participam da construção dos geradores finais. A base do LiTo também aparece em duas versões de tokenizer, com funções diferentes na demonstração.

- Flito_teacher_meanflow.ckpt: teacher MeanFlow LiTo de 7,0 GB; as receitas de treino do 1-step e do MF init partem dele.
- Flito_4step_dmdinit_stage1.ckpt: estágio um da receita DMD init, com 8,6 GB; o estágio dois continua a partir dele.
- Lito_new.ckpt: tokenizer LiTo de 1,1 GB, publicado originalmente com o ml-lito sem os pesos de LPIPS do treino; a receita de treino do teacher MeanFlow parte dele.
- Lito_new_ft_voxel.ckpt: tokenizer LiTo de 1,1 GB com o decodificador de voxel ajustado em ocupação de malha; as malhas SDF e PBR da demonstração tomam suas células dele.
- Lito_ovoxel_head.ckpt: cabeça O-Voxel de 0,33 GB, marcada como trabalho em andamento; ela prevê latentes do TRELLIS.2 a partir dos tokens do LiTo para a malha PBR da demonstração.

Fonte: <https://huggingface.co/apple/FLiTo>

## Os números

O tempo publicado na página do Hugging Face vai da imagem de entrada aos 3D Gaussians. Ele inclui a geração dos tokens latentes e a decodificação para 3D Gaussians, com média sobre 50 objetos do Objaverse. Remoção de fundo e salvamento do resultado ficam fora da conta.

Esses valores descrevem um benchmark específico. Não medem o tempo total que uma pessoa espera desde o upload até ter um arquivo baixado, nem garantem o mesmo número para outra foto, outra GPU ou outra configuração de geração. O teacher serve como comparação interna porque é a base da destilação e roda na mesma tabela de medição.

- Na B200, o gerador de um passo leva 0,2 s contra 5,1 s do teacher. A redução de 25 passos para um explica a diferença de trabalho de amostragem, mas o tempo total inclui também a decodificação.
- Na H100, o gerador de um passo leva 0,2 s contra 6,5 s do teacher. O teacher continua executando 25 passos Heun com CFG 3.0.
- No MacBook com M5 Max, o gerador de um passo leva 3,2 s contra 188 s do teacher. O ganho absoluto é maior nessa máquina porque o tempo de referência também é muito maior.
- A variante 4-step DMD init leva 0,3 s na B200, 0,4 s na H100 e 8,5 s no M5 Max. Ela fica atrás do modelo de um passo nas três medições.
- A variante 4-step MF init leva 0,4 s na B200, 0,5 s na H100 e 9 s no M5 Max. Ela também fica atrás do modelo de um passo e da variante DMD init nessas medições.
- Na remoção de fundo do Mac, uma imagem leva cerca de 1 s na GPU e 7 s na CPU no M5 Max. Como essa etapa está fora do benchmark principal, ela pode alterar de forma visível o tempo percebido.

Fonte: <https://huggingface.co/apple/FLiTo>

## Velocidade no benchmark e resultado do paper

![O gerador final de um passo roda em 67,5 ms numa NVIDIA B200.](figuras/07-velocidade-no-benchmark-e-resultado-do-p.png)

_O gerador final de um passo roda em 67,5 ms numa NVIDIA B200._

O resumo do paper apresenta outro recorte de desempenho: o gerador final de um passo roda em 67,5 ms numa NVIDIA B200 e em 2,4 segundos num MacBook Pro com M5 Max. O mesmo resumo informa redução de FID de 47% em relação ao baseline mais forte e afirma velocidade e qualidade de geração de estado da arte entre geradores 3D de um passo.

A diferença não deve ser apagada escolhendo apenas um dos números: a tabela dos arquivos mede imagem até 3D Gaussians, incluindo geração e decodificação, com média sobre 50 objetos do Objaverse. Para comparar resultados com segurança, conserve sempre qual configuração e qual trecho do pipeline foram medidos.

FID é uma métrica de distância entre distribuições de características de imagens reais e geradas; uma redução indica aproximação segundo essa medida, sem resumir toda a qualidade de um objeto 3D. O resumo não transforma essa comparação em garantia para toda categoria. O repositório também alerta que os geradores foram treinados em objetos do Objaverse e do ObjaverseXL, que contêm poucas pessoas e animais, portanto os resultados nessas categorias são piores do que em objetos genéricos.

Fonte: <https://arxiv.org/abs/2612.29504>

## O que muda para você

Um tempo de poucos segundos torna prático testar várias fotos sem tratar cada geração como uma tarefa longa. Isso favorece prototipação e pré-visualização, usos que também aparecem na classificação dos geradores como prototyping na tabela do repositório. Para um objeto de catálogo ou uma peça de cena, você pode produzir uma primeira versão 3D, girá-la na demonstração e decidir se a forma e a aparência merecem trabalho adicional.

Exemplo: Você quer testar se uma foto de uma pequena peça de decoração vira um objeto 3D utilizável numa pré-visualização. Faça uma foto limpa do objeto, abra a demonstração local, envie a imagem e gire o resultado. O primeiro resultado será mostrado como 3D Gaussians, que você pode baixar como .spz ou .ply. Se precisar de uma malha, o botão SDF mesh usa o decodificador de malha do próprio tokenizer LiTo e permite baixar o arquivo em .glb.

A escolha do formato depende do destino do resultado. O .spz ou .ply preserva a saída em Gaussian para um visualizador compatível; o .glb fornece a malha SDF para um fluxo que trabalha com esse formato. A malha PBR oferece materiais por vértice, mas continua em prévia e pode produzir geometria inadequada justamente nas regiões mais complexas.

Fonte: <https://github.com/apple-aiml-research/ml-flito>

## Preparar o ambiente

A demonstração roda em macOS com Apple silicon ou em Linux com GPU NVIDIA. No Mac, o requisito é macOS 14 ou posterior, apenas para a demonstração, que usa MLX. No Linux, o ambiente é escrito para GPUs A100, H100 e B200 e foi testado em B200. Ele precisa de driver NVIDIA para CUDA 12.8, isto é, R570 ou mais recente.

As extensões CUDA são compiladas para TORCH_CUDA_ARCH_LIST="8.0;9.0;10.0". O código para 8.0 também roda em GPUs 8.x posteriores, como a L40S. Para outra GPU, acrescente a compute capability dela a essa lista antes da configuração; o README dá "8.0;9.0;10.0;12.0" como exemplo para uma RTX PRO 6000 Blackwell, configuração não testada.

O gerenciador de ambiente é o pixi 0.82.0. Os scripts instalam essa versão em ~/.pixi/bin caso ela ainda não esteja presente, e o pixi.lock fixa o ambiente, incluindo Python 3.11, PyTorch 2.9.1 e CUDA 12.8. O setup cria o ambiente dentro de .pixi/.

Um cuidado importante aparece no README: ml-flito e ml-lito instalam um pacote Python chamado lito. Instale os dois em ambientes separados. Os passos oficiais criam um novo ambiente virtual dentro do repositório. No Linux, env/setup.sh também instala por apt bibliotecas de sistema necessárias ao Open3D sem interface gráfica e ao Blender, usando root ou sudo, e compila extensões CUDA. Boa parte do tempo do setup completo vai para o gsplat, usado apenas no treinamento.

Fonte: <https://github.com/apple-aiml-research/ml-flito>

## Instalar e iniciar a demonstração

1. Clone o repositório com os submódulos e entre na pasta criada usando o primeiro bloco de comandos. O resultado esperado é ter o código completo do ml-flito em ml-flito, incluindo os submódulos necessários.
2. No Mac, execute o bloco macOS para preparar o ambiente e subir a demonstração. O setup leva alguns minutos; as linhas marcadas como opcionais podem ser executadas antes da inicialização, mas não são necessárias para o caminho básico.
3. No Linux apenas para demonstração, use o bloco Linux demo only. Ele cria o ambiente infer, menor e sem pacotes de treino, e a configuração leva cerca de 25 minutos num nó B200. Execute os comandos desse ambiente sempre com pixi run -e infer.
4. No Linux para treino e demonstração, use o bloco Linux training and demo. A configuração leva cerca de 2,5 horas num nó B200 e termina com a demonstração iniciada na porta 8000.
5. Abra http://localhost:8000 no navegador. Em uma máquina remota, primeiro encaminhe a porta com o comando ssh mostrado; se a página abrir localmente, o servidor FastAPI estará acessível na porta escolhida.

```
git clone --recurse-submodules --single-branch https://github.com/apple-aiml-research/ml-flito.git
cd ml-flito
bash env/setup_mac.sh
pixi run setup_mtlgemm    # optional: faster SDF and PBR meshes (needs Xcode's Metal Toolchain, see below)
pixi run hf auth login    # optional: background removal on the GPU, not the CPU (accept BRIA's terms at
                          # https://huggingface.co/briaai/RMBG-2.0 first)
pixi run python demos/flito/fastapi_flito_demo.py --port 8000
PIXI_ENV=infer bash env/setup.sh
pixi run -e infer python demos/flito/fastapi_flito_demo.py --port 8000
bash env/setup.sh
pixi run python demos/flito/fastapi_flito_demo.py --port 8000
ssh -L 8000:localhost:8000 <machine>
```

Fonte: <https://github.com/apple-aiml-research/ml-flito>

## Baixar e trocar checkpoints

Você não precisa fazer download manual para começar: a demonstração e as receitas de treino baixam do Hugging Face os checkpoints necessários. URLs são baixadas uma vez para artifacts/checkpoints/ e reutilizadas. O comando hf download serve quando você quer escolher e guardar explicitamente um arquivo.

Sem --checkpoint_url e fora de um terminal, como num script ou log de job, a demonstração serve o FLiTo 1-step. Em um terminal, ela primeiro mostra um menu com os modelos publicados, qualidade, velocidade para o tipo de máquina e tamanho de download. Enter inicia o modelo destacado; Space adiciona modelos para comparação lado a lado. Num Mac ou com uma só GPU, o README recomenda um modelo por vez.

--checkpoint_url pula esse menu e aceita nomes curtos, caminhos locais ou URLs. Com vários checkpoints, cada imagem passa por todos eles e os resultados aparecem lado a lado. --port define a porta do servidor; sem essa opção, o padrão do servidor é 7860, por isso os exemplos usam explicitamente a porta 8000.

```
pixi run hf download apple/FLiTo flito_4step_dmdinit.ckpt --local-dir checkpoints
pixi run python demos/flito/fastapi_flito_demo.py --port 8000 --checkpoint_url checkpoints/flito_4step_dmdinit.ckpt
pixi run python demos/flito/fastapi_flito_demo.py --port 8000 --checkpoint_url flito_1step flito_4step_dmdinit
```

Fonte: <https://huggingface.co/apple/FLiTo>

## Malhas SDF e PBR

![O botão SDF mesh converte os tokens em uma malha usando o decodificador LiTo.](figuras/12-malhas-sdf-e-pbr.png)

_O botão SDF mesh converte os tokens em uma malha usando o decodificador LiTo._

O botão SDF mesh converte os tokens do resultado em uma malha usando o próprio decodificador de malha do tokenizer LiTo. É a opção integrada para obter .glb. Para melhores células de malha, a demonstração usa o tokenizer lito_new_ft_voxel.ckpt, cujo decodificador de voxel foi ajustado em ocupação de malha.

A malha PBR acrescenta materiais PBR por vértice: cor base, metallic, roughness e alpha. Ao ser habilitada, uma cabeça O-Voxel prevê latentes TRELLIS.2 a partir dos tokens, e os decodificadores de forma e material do TRELLIS.2-4B os transformam num O-Voxel 1024³ e na respectiva malha. A flag também faz o código baixar lito_ovoxel_head.ckpt.

Esse recurso está desligado por padrão e publicado como prévia em andamento. O README alerta para resultados em forma de triangle soups em regiões de geometria complexa, isto é, aglomerados de triângulos sem a superfície organizada esperada. No Linux, a preparação constrói o FlexGEMM em cerca de dois minutos. No Mac, os decodificadores do TRELLIS.2 rodam em MLX e ficam cerca de 1,7 vez mais rápidos depois de pixi run setup_mtlgemm. Essa opção de preparação precisa do Metal Toolchain do Xcode, instalado uma vez com xcodebuild -downloadComponent MetalToolchain.

```
pixi run setup_pbr_mesh
pixi run python demos/flito/fastapi_flito_demo.py --port 8000 --enable_pbr_mesh
pixi run -e infer setup_pbr_mesh
pixi run -e infer python demos/flito/fastapi_flito_demo.py --port 8000 --enable_pbr_mesh
```

Fonte: <https://github.com/apple-aiml-research/ml-flito>

## O que fazer hoje

1. Escolha um objeto comum e faça uma foto limpa, com o objeto bem visível. Você terá uma entrada simples para avaliar a geração sem misturar o resultado com uma cena cheia de elementos.
2. Suba a demonstração na sua máquina com o comando do ambiente correspondente e abra http://localhost:8000. A demonstração respondendo no navegador confirma que o servidor está em execução.
3. Envie a foto e espere o resultado em 3D Gaussians. Gire a visão para observar não apenas a aparência inicial, mas também a consistência do objeto por diferentes ângulos.
4. Baixe o resultado como .spz ou .ply e, se precisar de superfície geométrica, use SDF mesh e salve em .glb. Compare o tipo de arquivo com a ferramenta em que pretende abrir o resultado.
5. Repita o teste com a variante flito_4step_dmdinit usando --checkpoint_url. Assim você compara o comportamento dos geradores publicados no seu próprio caso, sem assumir que menor tempo ou tamanho garante melhor resultado visual para toda foto.

```
pixi run python demos/flito/fastapi_flito_demo.py --port 8000
```

Fonte: <https://huggingface.co/apple/FLiTo>

## O que conferir

As licenças fazem parte do funcionamento prático. Os checkpoints usam a Apple Machine Learning Research Model License. O tokenizer lito_new.ckpt vem do ml-lito sob a mesma licença, aqui sem seus pesos LPIPS. Os arquivos de checkpoints, portanto, não são a única origem de licença do sistema: o código baixa outros modelos durante a execução, e cada um conserva a sua.

O ponto mais restritivo para o uso da demonstração padrão é o removedor de fundo BRIA RMBG-2.0. A licença dele é Creative Commons Attribution–Non-Commercial (CC BY-NC 4.0), permitindo uso não comercial; uso comercial está sujeito a um acordo comercial com a BRIA. A página da BRIA direciona uso de produção ou comercial para a Bria API, que inclui licença comercial. Trocar o gerador 3D não remove essa condição enquanto o pipeline continuar usando esse removedor.

No Mac, a remoção de fundo usa o modelo PyTorch da BRIA na GPU quando a máquina pode baixá-lo do Hugging Face. Para isso, é preciso aceitar os termos da BRIA na página do modelo e depois autenticar o Hugging Face. Antes disso, ela roda na CPU produzindo as mesmas máscaras. No Linux, a remoção de fundo roda em CUDA.

A saída de um único ângulo não demonstra sozinha que toda a geometria está correta. Gire o objeto, confira áreas escondidas e não use uma malha PBR em prévia como peça final sem inspeção. Para pessoas e animais, a limitação de dados de treino pede expectativa ainda menor. Consumo de tempo da demonstração completa deve incluir download inicial de modelos quando ele ocorrer, remoção de fundo e salvamento.

```
pixi run hf auth login
xcodebuild -downloadComponent MetalToolchain
MAX_JOBS=4 bash env/setup.sh
```

Fonte: <https://huggingface.co/briaai/RMBG-2.0>

## Glossário

- Checkpoint: Arquivo com pesos salvos de um modelo, usado para carregar esse modelo sem treiná-lo novamente.
- Destilação: Treinamento em que um modelo aprende a reproduzir o comportamento de um modelo teacher com menos passos ou menor custo de execução.
- Teacher: Modelo de referência que orienta o treinamento dos modelos destilados.
- Flow matching: Método de geração baseado em uma trajetória de transformação da distribuição inicial até os dados; no teacher aqui, a amostragem usa 25 passos Heun.
- Passo Heun: Forma de cálculo iterativo usada na amostragem do teacher; 25 desses passos exigem mais trabalho que a geração em um passo.
- CFG: Escala de guidance usada na amostragem para controlar a força do condicionamento; o teacher usa CFG 3.0.
- Tokenizer: Componente que converte a representação de um objeto em tokens compactos que o gerador produz.
- Token latente: Representação compacta aprendida pelo modelo, em vez da imagem ou malha diretamente.
- 3D Gaussians: representação de cena ou objeto baseada em pontos 3D com aparência que pode variar conforme o ponto de vista.
- Malha: Superfície 3D descrita por elementos geométricos conectados, como vértices e triângulos.
- SDF: Forma de representação usada na malha decodificada pelo tokenizer LiTo, oferecida pelo botão SDF mesh.
- PBR: Conjunto de materiais voltado a descrever propriedades como cor base, caráter metálico e rugosidade.
- O-Voxel: Representação em voxels usada na prévia de malha PBR, com grade anunciada de 1024³.
- DINOv2: Codificador de imagens da Meta que fornece características visuais aos geradores.
- FID: Métrica usada para comparar distribuições de características de imagens reais e geradas.
- MLX: Estrutura usada pela demonstração no macOS com Apple silicon.
- PIX​​I: Neste projeto, gerenciador de ambientes e pacotes indicado nos scripts e comandos.

## Para onde ir depois

Depois de conseguir gerar e exportar um objeto, compare os quatro modelos da tabela de geração usando a mesma foto e a mesma máquina. Esse teste separa diferença medida em benchmark de comportamento no seu material. Anote o formato de saída usado, porque um resultado em Gaussians e uma malha SDF atendem a etapas seguintes diferentes.

Para estudar o método, leia o paper junto com as ablações sobre supervisão 2D. Para entender a origem da representação, consulte o trabalho LiTo, Surface Light Field Tokenization, apresentado como ICLR 2026; para treinar o tokenizer em si, o repositório indica o ml-lito, mantendo-o em ambiente separado do ml-flito.

Se a intenção for repetir o treinamento, use Linux com GPU NVIDIA e escolha entre o ambiente completo de treino e demonstração. As receitas do repositório partem de flito_teacher_fm.ckpt, flito_teacher_meanflow.ckpt, flito_4step_dmdinit_stage1.ckpt e lito_new.ckpt, conforme a receita. Antes de adaptar o fluxo para um produto comercial, revise a licença dos checkpoints, a licença dos modelos baixados em runtime e, principalmente, a condição não comercial do removedor de fundo.

Fonte: <https://github.com/apple-aiml-research/ml-flito>

## Além do vídeo

- O paper informa FID 47% menor que o baseline mais forte e tempos de 67,5 ms na B200 e 2,4 s no MacBook Pro com M5 Max, um recorte diferente da tabela de runtime dos checkpoints.
- A demonstração web local pode mostrar os modelos lado a lado, iniciados pelo menu com Enter e Space, e exportar Gaussians em .spz ou .ply e a malha SDF em .glb.
- A PBR mesh produz materiais por vértice com cor base, metallic, roughness e alpha, decodificados pelo TRELLIS.2-4B num O-Voxel 1024³, e o README alerta para triangle soups em geometria complexa.
- Os requisitos completos incluem macOS 14+ com Apple silicon e MLX para a demo de Mac; Linux exige driver para CUDA 12.8, R570 ou superior, e compute capabilities configuradas em TORCH_CUDA_ARCH_LIST.
- O ml-flito e o ml-lito instalam o pacote lito e devem ficar em ambientes separados; o pixi 0.82.0 e o pixi.lock fixam Python 3.11, PyTorch 2.9.1 e CUDA 12.8.
- A página do Hugging Face mostra 4 finetunes, 2 quantizations, 10 Spaces usando o modelo e 108.317 downloads no último mês na ficha de fatos; Inference Providers informa que o modelo não está implantado e registra 9 pedidos de suporte.
