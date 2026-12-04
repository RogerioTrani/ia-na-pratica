# Mesmo CUDA no satélite e no solo, sem reescrever o pipeline

_2026-12-04 · noticia_

A NVIDIA anunciou duas peças para processar imagens e dados de sensores no espaço e no solo: o Kyber Galaxy, uma versão compacta do rack Vera Rubin NVL72 projetada para órbita, e o GeoNeMo, um toolkit aberto que ensina agentes de IA a trabalhar com dados geoespaciais. Esta apostila explica o que é cada uma, por que o uso da mesma plataforma CUDA importa para quem processa imagens de satélite e como funciona o resfriamento e a energia num satélite. Ao final, você sabe o que é confirmado, o que são projeções da NVIDIA e quais cuidados tomar antes de planejar um fluxo que dependa disso.

## O fato

Em 1º de dezembro de 2026, a NVIDIA publicou no seu Technical Blog o anúncio da NVIDIA Space Computing, uma plataforma de computação acelerada de ponta a ponta que leva capacidade de IA para além da Terra, por meio de data centers orbitais e de agentes de IA geoespaciais. O anúncio tem dois componentes principais: o Kyber Galaxy, um sistema de data center projetado para órbita, e o GeoNeMo, um toolkit aberto para agentes geoespaciais.

A NVIDIA também informa que a Planet Labs, operadora da maior constelação comercial de observação da Terra, está adotando o GeoNeMo para acelerar o processamento de imagens e a geração de embeddings usados no Planet AI app.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Por que isso importa

![Fluxo em que o dado só é analisado depois de descer à Terra, o que atrasa a informação.](figuras/02-por-que-isso-importa.png)

_Fluxo em que o dado só é analisado depois de descer à Terra, o que atrasa a informação._

Constelações de satélites captam imagens, dados de radar e outros dados de sensores em volume cada vez maior. O gargalo costuma estar no processamento, não na captura. Quando os dados só são analisados depois de descer à Terra, a informação chega atrasada. O anúncio da NVIDIA mira exatamente esse atraso: processar mais perto de onde o dado nasce.

Outro ponto é a dificuldade de manter fluxos separados. Cada fonte de imagem traz formato de arquivo, sistema de coordenadas e modelo próprios. Se a equipe precisa de uma versão do pipeline para o satélite e outra para o servidor no solo, ela passa a manter duas implementações. A proposta da NVIDIA é reduzir essa duplicação, desde que o fluxo esteja sobre CUDA, a plataforma de computação paralela da empresa.

Para entender o anúncio, vale saber dois conceitos. Inferência é o momento em que um modelo já treinado produz uma resposta a partir de uma entrada. Um data center é o conjunto de servidores, energia e refrigeração que executa esse processamento. Levar um data center para órbita significa resolver energia e calor sem contar com ventiladores nem torres de resfriamento, como as da Terra.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Kyber Galaxy: data center compacto para órbita

O Kyber Galaxy é a proposta da NVIDIA para levar o desempenho do Vera Rubin NVL72, um sistema de rack, a órbita, em um formato compacto e qualificado para o espaço. Segundo a empresa, a intenção é que ele sirva de infraestrutura para data centers orbitais. A NVIDIA fornece o sistema de computação, e os parceiros de espaçonaves e de lançamento o integram aos barramentos dos satélites, com energia, sistemas térmicos, comunicações e operações da missão.

Para o leitor, a distinção importa: o Kyber Galaxy é apresentado como um sistema projetado para órbita, e os números que o acompanham são projeções da NVIDIA para esse projeto. Não são medições de um equipamento já em operação.

A própria NVIDIA descreve o uso pretendido: receber dados de constelações de sensores e processar inferência agêntica no espaço. Os satélites com Jetson a bordo fariam um pré-processamento das observações e enviariam ao data center orbital apenas as observações relevantes. Esse é o caminho que a empresa descreve para reduzir a espera entre a captura e a análise.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## O barramento sem cabos

![Mudança da espinha de NVLink com cabos para um midplane de NVLink sem cabos.](figuras/04-o-barramento-sem-cabos.png)

_Mudança da espinha de NVLink com cabos para um midplane de NVLink sem cabos._

Em um rack terrestre, as GPUs se comunicam por uma espinha de NVLink, uma conexão de alta velocidade entre GPUs. No Kyber, a NVIDIA substitui essa espinha tradicional por um midplane de NVLink, uma placa central à qual os módulos se conectam diretamente, sem cabos. Segundo a empresa, o midplane liga 18 blades de computação e nove blades de switch NVLink em um conjunto compacto e modular.

No total, o Kyber Galaxy reúne 72 GPUs Rubin, 36 CPUs Vera, chips de switch NVLink 6 e ConnectX-9 SuperNICs, que operam como um único sistema. A meta é que ele tenha um terço da massa e do volume da versão terrestre baseada em Oberon. Menos massa e volume, segundo a NVIDIA, melhora a economia do lançamento e simplifica a integração à espaçonave.

Exemplo: quando um rack terrestre usa cabos entre módulos, cada conexão é um ponto de falha e de manutenção. Um midplane sem cabos reduz essas conexões externas. Esse é o argumento da NVIDIA para um sistema mais compacto, e não um dado medido em órbita.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Energia solar e resfriamento por radiação

Em órbita, a energia vem do Sol. Os data centers orbitais com Kyber Galaxy são pensados para captar energia diretamente com painéis solares de alta eficiência. Muitos clientes estudam uma órbita baixa heliossíncrona do tipo alvorada-crepúsculo (SSO), em que a espaçonave acompanha a linha entre dia e noite e recebe luz solar quase contínua. Isso alimenta a computação e os blades de switch NVLink. O ponto para o leitor é que o estudo dessa órbita é uma intenção dos clientes, não uma condição garantida.

O calor é o outro lado do problema. No espaço não há ar para levar o calor embora. O sistema descrito usa loops de refrigeração líquida que levam o calor das placas frias de cada blade até os radiadores do satélite. Bombas fazem o fluido circular, e os radiadores emitem o calor para o espaço como radiação infravermelha. Os radiadores são posicionados de forma quase de perfil em relação ao Sol, para limitar o aquecimento solar.

Na Terra, o calor sai por chillers, torres de resfriamento, ventiladores ou dry coolers. No espaço, o radiador faz o trabalho sem esses equipamentos. Segundo a NVIDIA, isso deixa mais energia a bordo disponível para computação e geração de tokens. Para o leitor, a conta é direta: menos energia gasta em refrigeração significa mais energia para processar.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Um CUDA da borda ao solo

![CUDA como plataforma comum que liga sistemas da borda do satélite ao solo.](figuras/06-um-cuda-da-borda-ao-solo.png)

_CUDA como plataforma comum que liga sistemas da borda do satélite ao solo._

O Kyber Galaxy roda a mesma plataforma CUDA de todos os outros sistemas da NVIDIA. Isso inclui sistemas na borda do satélite, como o Jetson e o IGX Thor, e sistemas no solo, como o Vera Rubin NVL72, os servidores RTX PRO e o DGX Spark. CUDA é a camada de software que permite programar as GPUs da NVIDIA. Quando ela é a mesma em todos os pontos, o código escrito para um deles tende a ter o mesmo modelo de execução nos outros.

Segundo a NVIDIA, desenvolvedores vão poder construir fluxos de processamento de imagem, detecção, segmentação e de IA agêntica de ponta a ponta uma vez e implantá-los nos sistemas orbitais e terrestres. Essa é a portabilidade que o anúncio promete.

Exemplo: uma equipe tem um fluxo que detecta mudanças em imagens e roda hoje em um servidor no solo. Se esse fluxo já está sobre CUDA, a NVIDIA diz que ele pode ser implantado também nos sistemas de borda e de órbita, sem reconstruir a lógica do zero. Se o fluxo usa outra base de computação, essa portabilidade não se aplica.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## GeoNeMo: toolkit para agentes geoespaciais

O GeoNeMo é um toolkit de software aberto da NVIDIA, feito para transformar agentes de IA em especialistas geoespaciais. Agente de IA é um programa que usa um modelo de linguagem para executar tarefas em etapas, chamando ferramentas. Um agente geral não sabe, por padrão, abrir um arquivo de radar nem reprojetar uma camada de mapa. Sem esse conhecimento, o desenvolvedor precisa ensinar cada tarefa ao agente, do zero.

O toolkit foi pensado para rodar em órbita ou na Terra. O desenvolvedor pode usar o agente de sua escolha ou criar um com o NVIDIA Agent Toolkit. O GeoNeMo entrega ao agente bibliotecas, conhecimento, habilidades, modelos e projetos de referência para que ele atue como desenvolvedor e analista geoespacial.

A NVIDIA organiza o GeoNeMo em três cargas de trabalho: fluxos acelerados, curadoria de conhecimento voltada a agentes e desenvolvimento de modelos fundamentais centrados em sensores. Cada uma tem uma seção própria a seguir.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Bibliotecas aceleradas: cuGeo e cuRF

O cuGeo acelera o processamento de dados raster e vetoriais. Ele abre, decodifica e processa formatos raster comuns diretamente na GPU. Também faz análise de geometria vetorial por SQL espacial, que é a consulta a dados com localização, e move dados entre projeções de mapa. Seus ferramentas de pipeline mantêm as GPUs alimentadas enquanto a imagem passa do armazenamento até a geração de embeddings e a análise agêntica.

O cuRF é uma biblioteca acelerada por GPU para processamento de sinais de radar. Ela cobre condicionamento de sinal, detecção, mitigação de clutter, que é o ruído de fundo que mascara o alvo, e a formação de imagens por radar de abertura sintética (SAR). Um desenvolvedor pode usá-la diretamente para processar dados de radar já armazenados. Um simulador de radar baseado em física também apoia o desenvolvimento de algoritmos e o treino de IA quando dados reais são escassos.

A NVIDIA também cita o Holoscan Radar, que leva o cuRF para aplicações em tempo real, ligadas a radares ao vivo pelo SDK Holoscan. E o GeoNeMo inclui aplicações de referência que mostram como usar essas ferramentas para processar imagens e dados de radar.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Conhecimento compartilhado para agentes

A segunda carga de trabalho do GeoNeMo une dados, embeddings, insights e coordenação de agentes, para que eles trabalhem sobre grandes coleções geoespaciais. Embedding é uma representação numérica de uma imagem ou de um texto, que permite comparar conteúdos por semelhança. O cuVS acelera a indexação e a busca sobre esses embeddings de imagens, para que um agente ache cenas relevantes em anos de arquivo.

Há ainda uma camada de conhecimento compartilhado que junta os resultados dos agentes, registra proveniência e linhagem (de onde veio cada dado e por quais etapas passou) e mantém memória entre sessões. Assim, equipes e agentes constroem sobre o trabalho uns dos outros, sem começar do zero a cada vez.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Planet Labs: adoção do GeoNeMo

A Planet Labs opera a maior constelação comercial de observação da Terra. O objetivo da empresa é ajudar clientes a buscar, entender e agir sobre o que muda no planeta. Para isso, precisa processar mais dados, mais rápido, do satélite até o solo. Segundo a NVIDIA, a Planet Labs está adotando o GeoNeMo para acelerar essa missão.

Nos satélites Pelican, o Jetson AGX Orin traz processamento de imagens acelerado por GPU e modelos de detecção de IA a bordo, em aplicações como a detecção de incêndios florestais. A imagem pode ser processada no ponto de captura, e eventos podem ser sinalizados sem esperar a descida dos dados. Para os próximos satélites, chamados Owl, a empresa planeja usar o Jetson Thor, com mais capacidade de computação embarcada para modelos mais avançados.

No solo, a Planet Labs constrói arquiteturas de processamento de imagens baseadas no GeoNeMo. Esses pipelines aceleram o pré-processamento e a geração de embeddings, etapas necessárias para que o arquivo de imagens seja pesquisável por IA. Também foi usado o kit de ajuste de modelos do GeoNeMo para criar um modelo de super-resolução, que melhora as imagens na hora da consulta no Planet AI app. O usuário vê mais detalhe sem nova coleta.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Os números

Os números a seguir vêm da NVIDIA. Cada um tem um recorte, e ler sem ele leva a conclusões erradas.

- Até 3,6 exaflops de inferência NVFP4 por satélite: é a meta de desempenho do Kyber Galaxy, baseada no Vera Rubin NVL72. Exaflop é um quintilhão de operações por segundo. Trata-se de uma projeção para o sistema, não de um valor medido em órbita, e depende de parceiros que integrem o sistema.
- 900 vezes o de uma GPU NVIDIA H100: a comparação feita pela NVIDIA para a mesma meta de inferência NVFP4 por satélite. Serve para medir a ordem de grandeza, não para prever o ganho de uma tarefa específica.
- 72 GPUs Rubin e 36 CPUs Vera: a composição do sistema, ligada por um midplane NVLink sem cabos.
- Um terço da massa e do volume: a meta em relação à versão terrestre do Vera Rubin NVL72. É uma meta de projeto.
- Até 17 vezes mais rápido: resultado de testes iniciais do SpatialBench (Q1-12) com cuGeo, rodando em uma GPU NVIDIA RTX PRO 6000 Blackwell Server Edition, comparado a uma CPU x86. Vale para essa consulta e esse hardware, não para todo o processamento geoespacial.
- Até 32 vezes mais rápido: resultado de testes iniciais de backprojection SAR com cuRF, em GPU, comparado a pipelines em CPU x86. Vale para essa etapa de formação de imagem SAR, no teste descrito.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## O que muda para você

Se você trabalha com imagens de satélite, radar ou outros sensores, a mudança prática é a forma de pensar a arquitetura. Hoje, o processamento costuma ficar no solo e depender do envio dos dados. O anúncio mostra um caminho em que parte da análise acontece perto da captura, e só o relevante desce.

Exemplo: um time de monitoramento ambiental recebe imagens de uma constelação e precisa achar focos de incêndio. Se o satélite faz um pré-processamento e envia só as observações relevantes, a equipe no solo recebe menos dados e pode agir mais cedo. Esse é o modelo que a NVIDIA descreve, e os resultados dependem da execução real de cada projeto.

Para quem já mantém um pipeline em CUDA, a mudança mais imediata é avaliar se o fluxo pode rodar em mais de um ponto sem duplicar código. Para quem ainda não usa CUDA, o anúncio não muda nada na prática por enquanto.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## O que fazer hoje

1. Abra o tutorial do GeoNeMo, indicado pela NVIDIA para explorar fluxos de IA geoespacial. Resultado esperado: você vê as etapas de um fluxo geoespacial, do dado bruto até a análise.
2. Acesse o GeoNeMo, o cuGeo e o cuRF no GitHub, onde a NVIDIA publica as bibliotecas aceleradas. Resultado esperado: você localiza o código das bibliotecas e pode ver como elas são organizadas.
3. Leia a página da NVIDIA sobre Space Computing, que descreve a plataforma para data centers orbitais. Resultado esperado: você separa o que já existe do que ainda é projeto.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## O que conferir

Antes de confiar em qualquer número ou planejar um projeto, confira estes pontos. O anúncio é da NVIDIA e descreve um sistema projetado. Os desempenhos de 3,6 exaflops e a comparação de 900 vezes são projeções da empresa, e o Kyber Galaxy é apresentado como plataforma para órbita, não como equipamento já operando no espaço.

A energia e o controle térmico dependem dos parceiros que integram o sistema ao barramento do satélite. A NVIDIA fornece o equipamento de computação, e a integração com energia, comunicações e operações é responsabilidade de quem constrói a espaçonave e de quem lança.

Os ganhos de 17 vezes e de 32 vezes vêm de testes iniciais em hardware e etapas específicas. Não os transfira para outro hardware, outra consulta ou outro fluxo sem medir.

A portabilidade entre borda, solo e órbita depende de o seu fluxo estar sobre CUDA. Sem isso, o anúncio não se aplica diretamente.

Para simulação, o anúncio diz que vistas sintéticas geradas por modelos de IA apoiam a exploração visual, mas precisão geométrica e adequação à simulação exigem validação separada. Não use uma imagem gerada como medida.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Glossário

- Agente de IA: programa que usa um modelo de linguagem para executar tarefas em etapas e chamar ferramentas.
- CUDA: plataforma de computação paralela da NVIDIA, que permite programar as GPUs da empresa.
- Data center orbital: conjunto de computadores e sistemas de energia e refrigeração instalado em satélites ou em uma plataforma em órbita.
- Embedding: representação numérica de uma imagem ou de um texto, usada para comparar conteúdos por semelhança.
- Exaflop: um quintilhão de operações por segundo.
- GPU: processador paralelo, muito usado para acelerar IA e processamento de imagens.
- Inferência: uso de um modelo já treinado para gerar uma resposta a partir de uma entrada.
- NVFP4: formato numérico de precisão reduzida usado em inferência nos sistemas NVIDIA citados.
- NVLink: conexão de alta velocidade entre GPUs e outros componentes de um sistema NVIDIA.
- Radar de abertura sintética (SAR): técnica de radar que forma imagens combinando sinais recebidos ao longo do movimento do sensor.
- Raster: imagem em formato de grade de pixels, como uma foto de satélite.
- Reprojetar: converter uma camada de mapa para outro sistema de coordenadas.
- SSO (órbita heliossíncrona): órbita em que o satélite passa sempre na mesma hora solar local, o que favorece a luz solar constante.
- Toolkit: conjunto de bibliotecas, exemplos e ferramentas para construir uma solução.

## Para onde ir depois

- Siga o tutorial do GeoNeMo e rode uma das aplicações de referência em um arquivo seu de imagem ou de radar.
- Compare o desempenho do seu fluxo em CPU e em GPU antes de assumir qualquer ganho.
- Verifique se o seu fluxo está sobre CUDA e liste quais etapas poderiam rodar na borda do satélite.
- Acompanhe as próximas publicações da NVIDIA sobre o Kyber Galaxy, para ver quando os números deixam de ser projeção.

Fonte: <https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/>

## Além do vídeo

- Curadoria de conhecimento com cuVS e a camada de conhecimento compartilhado com proveniência e memória entre sessões.
- Holoscan Radar e a ligação do cuRF a radares ao vivo pelo SDK Holoscan.
- Little Engine, kit de treino de vision transformers do GeoNeMo para imagens multitemporais e multiespectrais.
- Omniverse NuRec, Isaac Sim e Isaac Lab, usados para testar robôs em mundos 3D criados a partir de dados geoespaciais.
- Modelos Cosmos para gerar vídeos a partir de sobrevoos de cenas reconstruídas.
- Dados de terreno de NAIP e USGS 3DEP usados em um exemplo de escolha de site em 3D.
- Estimativa de mercado de 1,8 trilhão de dólares para a economia espacial até 2035, segundo a McKinsey & Company.
- Crescimento de mais de 35 vezes no consumo de tokens neste ano, citado como motivo para mais capacidade computacional.
- Sessão do GTC sobre Gaussian Splatting para inteligência baseada no espaço.
- Documentação do Omniverse e guia de instalação do Isaac Sim para testar robôs em ambientes simulados.
- Earth 2, para previsão de tempo com IA a partir de dados de satélite.
- Programa para desenvolvedores da NVIDIA e transmissão ao vivo das sessões do GTC Washington, D.C.
