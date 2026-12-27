# Três peças que o rosto do seu avatar de IA não tem

_2026-12-27 · noticia_

O Google abriu no GitHub o GNM, um ecossistema de modelos humanos paramétricos em 3D que já inclui um modelo de cabeça com olhos, dentes e língua controláveis cada um por sua conta, e uma suíte que transforma foto ou vídeo de uma câmera em malha 3D animável. Esta apostila explica o que é um modelo paramétrico, o que cada pacote faz e o que a licença Apache 2.0 permite. Ela também mostra, comando por comando, como montar o ambiente Python, instalar o ecossistema inteiro e resolver os dois pré-requisitos que mais travam a instalação: o LLVM, para renderizar, e o ffmpeg, para os exemplos de vídeo. No fim você consegue conferir se a instalação ficou de pé e usar essa anatomia como critério para avaliar qualquer avatar de IA.

## O fato

![Datas do GNM: relatório do GNM Head em 28/7/2026 e GNM Prediction em 17/12/2026.](figuras/01-o-fato.png)

_Datas do GNM: relatório do GNM Head em 28/7/2026 e GNM Prediction em 17/12/2026._

O Google abriu no GitHub o GNM, um ecossistema de modelos humanos paramétricos e de percepção (perception), que começa pelo GNM Head. O repositório público está em https://github.com/google/GNM e já traz dois pacotes liberados: o GNM Head, descrito como modelo estatístico 3D paramétrico de alta fidelidade da cabeça e do rosto humano, e o GNM Prediction, suíte de inferência e ajuste (fitting) a partir de uma única câmera.

A linha do tempo é curta. Em 28/7/2026 saiu o relatório técnico oficial do GNM Head, chamado "GNM Head: A Generative aNthropometric Model of the human head". Em 17/12/2026 entrou o GNM Prediction, apresentado no próprio repositório como "the very first release in our perception stack", a primeira peça da parte do ecossistema que percebe o mundo em vez de desenhar.

O ecossistema é publicado sob a licença Apache 2.0, permissiva, adequada tanto para aplicação não comercial quanto comercial. Quem quiser ler a matemática por trás pode ir direto ao relatório técnico, no endereço https://arxiv.org/abs/2607.23687, e quem preferir uma página de apresentação pode abrir https://google.github.io/GNM/.

Fonte: <https://github.com/google/GNM>

## Por que isso importa: o que é um modelo 3D paramétrico

Para entender o anúncio, é preciso separar duas coisas que costumam ser confundidas: gerar uma imagem de um rosto e descrever um rosto em três dimensões. Imagens são pixels. Um modelo 3D é uma malha, o contorno em relevo da cabeça, definida por pontos no espaço e por números que dizem como essa cabeça se deforma.

O termo técnico para essa família de modelos é 3D Morphable Model, ou 3DMM, e o repositório registra que eles são muito usados em visão computacional, computação gráfica e inteligência generativa para representar geometria e aparência humanas. Um modelo paramétrico guarda o rosto como um conjunto de parâmetros, números que controlam traços: o formato do nariz, a largura da mandíbula, a abertura dos olhos. Você muda um número e a cabeça inteira se refaz de forma coerente, porque os parâmetros descrevem variações que existem entre faces reais, e não um desenho feito à mão.

Isso importa agora por um motivo concreto: modelos 3D paramétricos como este são usados em IA generativa para representar a geometria e a aparência humanas. Quem entende esse mecanismo entende também por que um avatar que só tem a superfície parece falso de perto: falta o interior que os parâmetros poderiam descrever.

Fonte: <https://github.com/google/GNM>

## O que é o GNM e por que o nome é uma piada interna

GNM significa Generative aNthropometric Model. O repositório explica que o nome se lê "genome", como o genoma humano, em referência a ele. A analogia é intencional: assim como o genoma descreve, em um conjunto de instruções, como um corpo se constrói, o GNM descreve, em um conjunto de parâmetros, como uma cabeça humana se constrói.

A ambição declarada está escrita na primeira linha do README: o GNM "strives to be the most accurate and complete 3D parametric human model", ou seja, busca ser o modelo 3D paramétrico humano mais preciso e completo. Guarde o verbo. "Busca ser" é objetivo declarado do projeto, não um resultado medido e comparado com concorrentes. É uma distinção que vale a pena fazer antes de repetir a frase em qualquer lugar.

O escopo announced é um ecossistema, não um arquivo único. O repositório se apresenta como "An open ecosystem of parametric human models and perception stacks, starting with GNM Head": uma família de modelos estatísticos e as tecnologias de percepção que vêm com ela. O plano de longo prazo, escrito no próprio README, é liberar uma suíte completa de modelos estatísticos complementada por tecnologia de percepção e de análise. Hoje, o que está aberto é a cabeça e a percepção dela.

Fonte: <https://github.com/google/GNM>

## GNM Head: a anatomia interna que os avatares não tinham

O GNM Head é o pacote central do ecossistema: um modelo estatístico paramétrico 3D da geometria da cabeça e do rosto humano que oferece controle fino e separado (disentangled) sobre três coisas: identidade, expressão e pose da cabeça. Pose aqui é a posição e a orientação da cabeça no espaço. "Separado" é a palavra mais importante da frase e volta abaixo, porque é exatamente isso que evita o efeito colônico de mexer em um traço e desconfigurar os outros.

O detalhe que diferencia esse modelo dos demais é o interior. O repositório diz que ele contém anatomia interna controlável, incluindo globos oculares, dentes e língua. O relatório técnico vai além e lista o escopo completo: cabeça, face, pescoço, globos oculares, dentes e língua. Ele também explica que o modelo foi construído sobre um banco extenso de digitalizações 3D de alta resolução combinado com amostras feitas por artistas específicas de cada estrutura anatômica, e que a arquitetura inclui submodelos especializados para as estruturas oculares e intra-orais. Ou seja: os olhos e a boca têm geometria própria dentro da cabeça; na superfície, há apenas textura pintada.

Na prática, isso significa que você pode mover o olhar para o lado e deixar o resto do rosto parado, ou abrir a boca mostrando os dentes sem que o maxilar se distorça. É o tipo de detalhe que só aparece quando a câmera chega perto, e é justamente onde a maioria dos avatares entrega.

O pacote também foi feito para viver dentro do seu código. Ele traz suporte a vários backends: NumPy, JAX, PyTorch e TensorFlow. Isso quer dizer que o mesmo modelo pode ser carregado na biblioteca matricial que o seu projeto já usa, sem reescrever nada. Além disso há amostragem semântica de parâmetros: em vez de percorrer índices numéricos à procura de um traço, você escolhe pelo significado do traço.

Imagine que você quer um rosto de pessoa mais velha. Com amostragem semântica, o caminho é pedir o traço pelo que ele é; sem ela, o caminho é testar centenas de combinações de números e olhar o resultado um por um. O relatório técnico ainda relata desempenho de estado da arte no ajuste (fitting) a digitalizações de rosto 3D de referência, resultado que o próprio trabalho declara sobre o seu conjunto de teste.

Fonte: <https://github.com/google/GNM>

## GNM Prediction: entra imagem, sai personagem

![Do vídeo monocular ou RGB à malha 3D expressiva do GNM Head.](figuras/05-gnm-prediction-entra-imagem-sai-personag.png)

_Do vídeo monocular ou RGB à malha 3D expressiva do GNM Head._

O GNM Head descreve a cabeça. O GNM Prediction é o que coloca uma cabeça real dentro dela. O repositório o define como suíte de inferência e otimização do ecossistema, que converte imagens RGB sem restrição e vídeo monocular em malhas 3D expressivas do GNM Head. RGB é a imagem colorida de sempre, com os três canais de cor; monocular é o vídeo de uma câmera só, sem sensor de profundidade.

A cadeia que isso descreve é a ponte que faltava: a partir de uma foto ou de um vídeo comum, o pacote estima a geometria e a expressão da cabeça e devolve uma malha 3D no formato do GNM Head. O material de apresentação do pacote mostra o encadeamento completo: vídeo de entrada, marcos 2D no rosto, cabeça 3D ajustada e personagem em OpenXR. Cada elo dessa cadeia é uma etapa do mesmo processo, do pixel ao personagem que se move.

Por que isso é chamado de percepção (perception)? Porque o pacote faz a leitura do mundo em vez da geração dele. O repositório o marca como a primeira liberação da perception stack, e o roteiro do ecossistema é que análise venha depois, como está no plano. Em termos práticos, hoje você tem o modelo e a leitura da imagem; a camada de análise está prevista, não entregue.

Para desenhar o resultado, a suíte usa o Mitsuba, um renderizador 3D. Os visualizadores citados no repositório são o GNMMeshVisualizer, o GNMStudioVisualizer e o OpenXRAvatarVisualizer, além dos exemplos GMR e Fitter. É essa dependência de renderização que traz o primeiro pré-requisito de instalação, tratado adiante.

Fonte: <https://github.com/google/GNM/tree/main/gnm/prediction>

## Licença: Apache 2.0 e o que ela permite

O ecossistema é liberado sob a Apache License, versão 2.0, descrita no repositório como licença permissiva adequada tanto para aplicações não comerciais quanto comerciais. Na prática, isso significa que uma empresa pode usar o GNM em produto pago, semter que abrir o próprio código, e que o uso pessoal e de pesquisa está incluído no mesmo pacote de permissões. O arquivo LICENSE no repositório é a referência formal do texto.

Licença permissiva também impõe um contraponto prático: ela libera o uso, mas não transfere responsabilidade. Quem integra o modelo em um produto continua responsável pelo que faz com ele, incluindo os dados de rosto que usa como entrada. Um modelo que lê faces a partir de vídeo lida com dado pessoal biométrico, e é essa a parte do trabalho que a licença não resolve por você.

A ressalva que vem da própria fonte é sobre a afirmação de precisão. O README diz que o GNM busca ser o modelo 3D paramétrico humano mais preciso e completo. Isso é uma meta do projeto, escrita por quem o faz, e não um resultado comparativo publicado contra concorrentes. Ao citar o número ou a qualidade do modelo, mantenha o recorte: o que está declarado é a ambição; o que está demonstrado no relatório técnico é o desempenho de ajuste a digitalizações de rosto de referência.

Fonte: <https://github.com/google/GNM>

## Os números

![265 commits no branch main do repositório do GNM.](figuras/07-os-numeros.png)

_265 commits no branch main do repositório do GNM._

- 17/12/2026: data de entrada do GNM Prediction no repositório, apresentado como a primeira liberação da perception stack. É o marco do que mudou mais recentemente no projeto.
- 28/7/2026: data em que o repositório anuncia o relatório técnico oficial do GNM Head. O trabalho no arXiv foi enviado em 26/7/2026 (v1) e a versão atual, a v3, foi revisada em 11/9/2026. Datas de revisão mostram que o documento foi atualizado depois, não que o modelo tenha sido relançado.
- 265 commits no branch main: volume de histórico de alterações do repositório até a leitura da página. Indica que o projeto recebe mudanças, mas não diz nada sobre a qualidade do código nem sobre o ritmo futuro.
- Não mede adoção em produção nem qualidade técnica.
- 403 forks: cópias do repositório na conta de outras pessoas. Costuma ser lido como sinal de que alguém está derivando trabalho a partir dele, mas forks também nascem de curiosidade e de teste.
- 54 watchers: pessoas que pediram para ser notificadas sobre mudanças no repositório. É o número mais fechado da lista e o que melhor reflete acompanhamento ativo.
- Python 3.12+: Versão mínima exigida. O repositório registra que o projeto foi testado com Python 3.12 e 3.13, ou seja, essas duas versões são as com comportamento verificado.
- LLVM 15 ou superior: Piso citado para quem instala um LLVM empacotado no Linux em containers mínimos. Abaixo disso, a renderização no CPU não é suportada pelo caminho descrito.

Fonte: <https://github.com/google/GNM>

## Antes de começar: o que o GNM pede da sua máquina

O GNM exige Python 3.12 ou mais novo, com teste feito nas versões 3.12 e 3.13. Antes de instalar, o repositório recomenda criar e ativar um ambiente virtual limpo com a ferramenta de sua preferência, citando mamba/conda, venv e uv como exemplos. Ambiente virtual é uma pasta isolada que guarda a sua versão do Python e as bibliotecas daquele projeto, para que nada misture com o que você já tem instalado na máquina.

Os comandos abaixo são os do próprio repositório, usando o mamba, que é um gerenciador de ambientes e pacotes. Rode-os em um terminal já com o mamba disponível no sistema. O resultado esperado é um ambiente chamado gnm, criado com Python 3.12 e ativo: a linha de comando passa a indicar gnm como contexto até você desativá-lo.

Depois do ambiente, vêm dois pré-requisitos de execução, tratados nas seções seguintes: o LLVM, para a renderização no CPU, e o ffmpeg, para os exemplos de vídeo. Nenhum dos dois é opcional se você quiser usar Those caminhos até o fim.

```
mamba create -n gnm python=3.12
mamba activate gnm
```

Fonte: <https://github.com/google/GNM>

## Instalando o GNM, passo a passo

Com o ambiente ativo, a instalação do ecossistema completo é feita em três comandos do repositório. O bloco abaixo instala tudo de uma vez; se preferir instalar apenas um componente do ecossistema, o repositório indica as instruções nas páginas de cada pacote.

1. Clone o repositório do Google com git clone https://github.com/google/gnm.git. Resultado esperado: uma pasta chamada gnm aparece no diretório atual, com o conteúdo do projeto.
2. Entre na pasta com cd gnm. Resultado esperado: o terminal passa a trabalhar dentro do repositório clonado, onde estão os arquivos pyproject.toml e README.md.
3. Instale o ecossistema com pip install -e ".[all]". O sufixo ".[all]" pede o pacote do diretório atual junto com todos os extras declarados, e o -e faz a instalação em modo editável, ou seja, você pode ler e alterar o código local sem reinstalar a cada mudança. Resultado esperado: o ecossistema GNM instalado no ambiente, com o GNM Head e o GNM Prediction no mesmo pacote.
4. Confira em qual ambiente você está antes de rodar o passo anterior: se o prompt não indicar gnm, o pip pode estar gravando em outro Python. Volte ao passo de ativação e repita a instalação.

```
git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"
```

Fonte: <https://github.com/google/GNM>

## Um pré-requisito para renderizar: LLVM

A renderização 3D do GNM Prediction usa o Mitsuba, que depende do LLVM. Por padrão, o Mitsuba roda no backend llvm_ad_rgb do Dr.Jit, que é o caminho de CPU e exige LLVM instalado. A exceção prevista é você passar device=RenderDevice.GPU em uma GPU NVIDIA CUDA, caso em que o caminho de CPU deixa de ser o utilizado.

O que isso significa no dia a dia: Se a sua máquina não tem LLVM e não tem GPU NVIDIA, os visualizadores e exemplos que desenham a malha não vão funcionar, mesmo com o pacote instalado corretamente. A instalação do Python termina com sucesso e a renderização falha depois. São duas etapas diferentes, e vale conferir a segunda antes de concluir que o pacote está quebrado.

O repositório dá o comando pronto para cada sistema operacional, e é o que vem nas três seções a seguir. O ponto em comum é que o LLVM precisa estar alcançável pelo Dr.Jit no momento da renderização, não apenas instalado em algum lugar do disco.

Fonte: <https://github.com/google/GNM>

## LLVM no Linux

No Linux, o repositório diz que geralmente nada de especial é necessário: o LLVM do sistema, por exemplo o que vem nos pacotes de gráficos ou do Mesa, costuma ser detectado automaticamente. O caso que precisa de ação é o container mínimo ou sem interface gráfica, que não traz LLVM: aí você instala um LLVM empacotado, versão 15 ou superior. O exemplo dado no repositório é o pacote libllvm18 via apt.

```
sudo apt-get install libllvm18
```

Fonte: <https://github.com/google/GNM>

## LLVM no macOS

No macOS, o caminho indicado é instalar o LLVM pelo Homebrew e depois apontar a variável de ambiente DRJIT_LIBLLVM_PATH para a biblioteca libLLVM.dylib instalada. O segundo comando usa substituição de comando para montar o caminho a partir do prefixo do Homebrew, então ele precisa rodar na mesma sessão do terminal da renderização.

O resultado esperado é que a variável DRJIT_LIBLLVM_PATH aponte para o arquivo dylib do LLVM, e seja esse arquivo que o Dr.Jit carregue na hora de renderizar no CPU.

```
brew install llvm
export DRJIT_LIBLLVM_PATH="$(brew --prefix llvm)/lib/libLLVM.dylib"
```

Fonte: <https://github.com/google/GNM>

## LLVM no Windows

O Windows é o caso mais direto de falha, e o repositório explica o motivo: as rodas (wheels) de drjit e mitsuba publicadas no PyPI não trazem o arquivo LLVM-C.dll. Ou seja, instalar pelo pip deixa o pacote presente e a biblioteca que ele precisa ausente.

A solução registrada é instalar o pacote libllvm-c19 pelo mamba ou conda. O repositório faz uma advertência específica aqui: o conda-forge empacota o LLVM-C.dll dentro do libllvm-c19, e não no libllvm19, e já o coloca no PATH por padrão. Escolher o nome de pacote errado é o erro mais fácil de cometer nesse passo. A alternativa é usar o instalador oficial do LLVM para Windows e apontar a variável de ambiente para o DLL instalado.

- Primeira linha do bloco: Instalar o LLVM pelo conda-forge dentro do ambiente gnm. Resultado esperado: o LLVM-C.dll disponível no PATH do ambiente.
- Segunda e terceira linhas do bloco: A alternativa com o instalador oficial do LLVM para Windows, followed by o apontamento da variável DRJIT_LIBLLVM_PATH para o DLL em C:\Program Files\LLVM\bin\LLVM-C.dll.
- Escolha um dos dois caminhos, não os dois. Depois de qualquer um deles, feche e reabra o terminal para que o PATH novo valha para o Python que você usa.

```
mamba install -n gnm -c conda-forge libllvm-c19
winget install -e --id LLVM.LLVM
$env:DRJIT_LIBLLVM_PATH = "C:\Program Files\LLVM\bin\LLVM-C.dll"
```

Fonte: <https://github.com/google/GNM>

## Vídeo e checkpoints nos exemplos

Os exemplos que leem vídeo usam o mediapy, e o mediapy exige o ffmpeg disponível no PATH do sistema. Sem ele, a parte de vídeo não roda, ainda que o modelo e a instalação estejam corretos. O repositório dá um comando por sistema para instalar o ffmpeg.

Há também um caminho opcional para obter pesos: carregar checkpoints usando GNMRemoteSource.KAGGLE exige o pacote kagglehub instalado. Se você não for baixar checkpoints dessa forma, esse passo não é necessário.

- Primeira linha do bloco: Ffmpeg no Windows, instalado no ambiente via conda-forge.
- Segunda linha: Ffmpeg no Ubuntu e Debian, via apt.
- Terceira linha: Ffmpeg no macOS, via Homebrew.
- Quarta linha: Pacote kagglehub, necessário apenas se você for carregar checkpoints com GNMRemoteSource.KAGGLE.

```
mamba install -n gnm -c conda-forge ffmpeg
sudo apt-get install ffmpeg
brew install ffmpeg
pip install kagglehub
```

Fonte: <https://github.com/google/GNM>

## O que muda para você

Para quem trabalha com avatar, o Ganho prático é duplo. De um lado, um caminho para transformar imagem em personagem: entra uma foto RGB ou um vídeo de uma câmera só, sai uma malha 3D do GNM Head com expressão, que é a matéria-prima de um personagem animável. De outro, um critério novo para avaliar avatar alheio, baseado em anatomia em vez de aparência.

- Exemplo: Você recebe a proposta de um avatar para uma campanha e pede ao time as duas vistas, frente e perfil, com a cabeça girando. Com o GNM Head em mente, olhe os olhos e os dentes. Se o globo ocular acompanha o giro da cabeça e os dentes aparecem quando a boca abre, a anatomia está lá. Se os olhos ficam travados na direção da câmera enquanto a cabeça vira, o que você tem é superfície.
- Exemplo: Você quer testar a técnica em uma imagem sua. O caminho descrito é montar o ambiente, instalar o ecossistema e garantir o LLVM se for renderizar no CPU e o ffmpeg se for usar vídeo. A partir daí, a suíte de inferência e ajuste converte a imagem RGB em malha 3D do GNM Head.
- Imagine que você é estúdio e quer usar isso em produto: a licença Apache 2.0 cobre uso comercial, então a barreira jurídica declarada é baixa. A barreira técnica é a de sempre: dependências nativas por sistema operacional, que é exatamente o que as seções de LLVM e ffmpeg tratam.

Fonte: <https://github.com/google/GNM>

## Como saber que a instalação está de pé

- [ ] O ambiente ativo é o gnm e o Python dentro dele é 3.12 ou 3.13, as duas versões que o repositório declara testadas. Em qualquer outra versão, o requisito 3.12+ pode ser atendido, mas o comportamento verificado é o dessas duas.
- [ ] A instalação do ecossistema foi feita com o extra all, que é o que coloca o GNM Head e o GNM Prediction no mesmo pacote.
- [ ] No Windows, o LLVM-C.dll está no PATH do ambiente depois de instalar o libllvm-c19, e não apenas o pacote presente na lista de instalados.
- [ ] Nos exemplos que leem vídeo, o ffmpeg está no PATH do sistema: rode o mesmo ffmpeg que você instalou a partir de uma linha de comando qualquer e confirme que ele responde.
- [ ] O repositório publica esteiras de integração contínua para Linux, macOS e Windows nos dois pacotes, com badges de status na página principal. Consultar esses badges é a forma rápida de ver em qual sistema o projeto está verde no momento da sua instalação.

Fonte: <https://github.com/google/GNM>

## Erros comuns e cuidados

A lista abaixo reúne cuidados com dependências e instalação, a partir das instruções do repositório, além de uma nota sobre revisão humana.

Separe fato de meta. Fato: O ecossistema está aberto, tem licença Apache 2.0, dois pacotes liberados e relatório técnico publicado. Meta: ser o modelo 3D paramétrico humano mais preciso e completo, e ter a suíte completa com análise, que está no roadmap. Nenhum dos dois pode ser citado como entrega.

- Renderizar no CPU sem LLVM: O Mitsuba usa o backend llvm_ad_rgb do Dr.Jit, que exige LLVM. Sintoma típico é a instalação terminar bem e a renderização falhar depois. No Linux, containers mínimos e headless são o caso que precisa de atenção.
- Windows com LLVM ausente por padrão: As rodas de drjit e mitsuba do PyPI não trazem o LLVM-C.dll. Instale o libllvm-c19 pelo conda-forge, que já o coloca no PATH, em vez de confiar no pip.
- Trocar o nome do pacote no Windows: O conda-forge guarda o LLVM-C.dll no libllvm-c19, não no libllvm19. É um caractere de diferença entre funcionar e não funcionar.
- Vídeo que não roda: Os exemplos usam mediapy e precisam do ffmpeg no PATH. Sem ele, o modelo não quebra: quebram a entrada e a saída de vídeo.
- GPU só conta se for NVIDIA CUDA: O desvio para renderização em GPU, com device=RenderDevice.GPU, é descrito para GPU NVIDIA CUDA. Placa de outra marca não é o caminho descrito.
- Pesos de fora: Carregar checkpoints com GNMRemoteSource.KAGGLE exige o kagglehub instalado. Sem ele, esse caminho de download não funciona.
- Onde entra revisão humana: A leitura de rosto a partir de imagem é dado biométrico. A licença libera o uso do código, mas a decisão sobre base legal, consentimento e retenção de dados de rosto de quem aparece nas imagens é sua, e não algo que o repositório resolva.

Fonte: <https://github.com/google/GNM>

## Glossário

- GNM: Generative aNthropometric Model, lido "genome" em referência ao genoma humano; a família de modelos humanos paramétricos do ecossistema.
- 3DMM (3D Morphable Model): modelo estatístico que descreve geometria e aparência humana por parâmetros, muito usado em visão computacional, computação gráfica e IA generativa.
- Modelo paramétrico: Representação de um rosto ou corpo por números que controlam traços; mudar um número refaz a forma inteira.
- Malha 3D (mesh): O contorno em relevo de um objeto em três dimensões, definido por pontos no espaço.
- Identidade, expressão e pose: Os três eixos de controle do GNM Head, quem é o rosto, que face ele faz e em que posição a cabeça está.
- Controle disentangled: Controle separado, em que ajustar um traço não puxa os outros.
- Anatomia intra-oral e ocular: Estruturas de dentro da boca e do olho; no GNM, dentes, língua e globos oculares são geometria controlável.
- Fitting (ajuste): O processo de encaixar o modelo paramétrico em um alvo real, como uma digitalização 3D ou uma foto.
- Monocular: Obtido a partir de uma única câmera, sem sensor de profundidade.
- Perception stack: A parte do ecossistema que percebe e interpreta a entrada, em oposição à parte que gera; o GNM Prediction é a primeira liberação dela.
- Semantic parameter sampling: Amostragem de parâmetros em que você escolhe o traço pelo significado, não pelo índice numérico.
- Backend: A biblioteca em que o modelo roda; o GNM Head suporta NumPy, JAX, PyTorch e TensorFlow.
- Mitsuba: Renderizador 3D usado pelo GNM Prediction para desenhar malhas e avatares.
- Dr.Jit: Camada de computação em que o Mitsuba roda por padrão, no backend llvm_ad_rgb de CPU.
- LLVM: Infraestrutura de compiladores de código aberto; o backend de CPU do Mitsuba precisa dela.
- Ffmpeg: conjunto de ferramentas de áudio e vídeo usadas para ler e gravar mídia; os exemplos de vídeo do GNM dependem dele.
- Mediapy: Biblioteca que os exemplos de vídeo do GNM usam para entrada e saída de mídia.
- Checkpoint: Arquivo com os pesos já treinados de um modelo.
- Licença Apache 2.0: Licença permissiva de código aberto, adequada a uso comercial e não comercial.
- Instalação editável (-e): Modo em que o pacote fica ligado ao código local, permitindo alterá-lo sem reinstalar.
- OpenXR: Padrão aberto para aplicativos de realidade estendida, citado no fluxo de personagem do GNM Prediction.

## Para onde ir depois

- Monte o ambiente e instale o ecossistema completo no seu sistema, seguindo os blocos de comando desta apostila na ordem: ambiente, instalação e depois o pré-requisito de renderização do seu sistema operacional.
- Abra a página do pacote GNM Prediction no branch main do repositório, em https://github.com/google/GNM/tree/main/gnm/prediction, e leia o README do pacote para ver as etapas de inferência e ajuste na prática.
- Consulte a página do projeto, em https://google.github.io/GNM/, para a apresentação do ecossistema e dos pacotes.
- Leia o relatório técnico "GNM Head: A Generative aNthropometric Model of the human head", em https://arxiv.org/abs/2607.23687, para ver a proveniência dos dados, a arquitetura com os submodelos oculares e intra-orais e o desempenho de ajuste relatado.
- Se o trabalho for citado no seu projeto, use as entradas bibtex que o repositório disponibiliza, tanto na página principal quanto dentro de cada pacote.
- Pratique o teste de avatar: Em qualquer personagem que você revisar, peça a vista de frente e a de perfil, com a cabeça girando, e observe se olhos e dentes acompanham o movimento. É o jeito mais rápido de separar anatomia de casca.

Fonte: <https://github.com/google/GNM>

## Além do vídeo

- Estrutura de pastas do repositório: Gnm/prediction com a suíte de inferência e otimização, gnm/shape com a biblioteca do modelo paramétrico 3D, docs/ com o site do projeto em GitHub Pages, assets/readme/, pyproject.toml como configuração de build e dependências opcionais, conftest.py para flags do absl e CONTRIBUTING.md.
- O repositório é listado com os tópicos 3dmm, digital-human, gnm e parametric-model.
- O repositório mantém arquivos de CONTRIBUTING.md, Code of Conduct, política de segurança e Contributing com diretrizes de contribuição e tratamento de contribuições externas.
- O relatório técnico do GNM Head detalha a proveniência dos dados e a arquitetura do modelo, incluindo os submodelos especializados para estruturas oculares e intra-orais.
- Os pacotes GNM Head e GNM Prediction publicam badges de esteira de integração contínua e de lint para Linux, macOS e Windows.
- O repositório disponibiliza as entradas bibtex completas para citação, com a lista de autores do GNM Head.
