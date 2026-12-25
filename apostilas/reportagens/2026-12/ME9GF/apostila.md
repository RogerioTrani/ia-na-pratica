# Você paga por servidor antes de precisar dele

_2026-12-24 · reportagem_

Esta apostila ensina o JAX, a biblioteca de Python para cálculo de arrays voltado a acelerador: o que ela é, como as transformações se encaixam e por que o mesmo cálculo roda em CPU, GPU e TPU sem tocar no código. Você vai saber escolher o comando de instalação certo para a sua máquina, medir a diferença entre a função crua e a função compilada e usar jax.grad, jax.jit e jax.vmap entendendo o problema que cada um resolve. Vai entender também onde o JAX termina: ele é peça de cálculo, e rede neural, otimizador, carregamento de dados e modelo de linguagem vêm das bibliotecas em volta, com Flax, Optax e MaxText explicados por dentro. Há ainda os três modos de dividir o trabalho entre muitos chips, a trilha de documentação que vai do 101 ao 601 e um roteiro de decisão para rodar primeiro no processador que você já tem, sem refazer o projeto quando a placa chegar.

## O contexto: escrever uma vez e rodar em qualquer lugar

Trocar de chip, num projeto de cálculo, costuma custar a reescrita do projeto inteiro: o código nasce amarrado à peça que roda, e cada mudança de hardware empurra trabalho de volta para a pessoa que programa. O JAX entra exatamente nesse ponto. Ele é descrito pelo próprio time como uma biblioteca de Python para cálculo de arrays voltado a acelerador e transformação de programas, projetada para computação numérica de alto desempenho e aprendizado de máquina em larga escala. A promessa cabe numa frase: o mesmo cálculo roda em CPU, GPU e TPU sem tocar no código.

A porta de entrada é baixa porque a API é no estilo NumPy. Quem já organiza números em tabelas e faz contas com elas reconhece os nomes e os formatos, e por isso a escrita continua parecida com a do Python que você já usa: ninguém começa do zero. O que muda é o destino da conta, a biblioteca reescreve a operação para rodar rápido na peça certa.

Debaixo dessa aparência familiar está um sistema extensível de transformações de funções numéricas. A base é NumPy, mas a biblioteca entrega, sobre o mesmo código, compilação antes de rodar, agrupamento de entradas, derivação automática e divisão do trabalho entre muitos dispositivos. As transformações se compõem entre si, e é aí que o JAX deixa de ser um NumPy mais rápido e passa a ser outra categoria de ferramenta.

O projeto se diz focado e de escopo estreito: ele cobre operações eficientes de arrays e transformações de programa. Isso é força e limite ao mesmo tempo. Para treinar rede neural ou rodar modelo de linguagem, você emenda bibliotecas que vivem em volta do JAX, e é justamente essa separação que mantém o núcleo pequeno e faz o resto evoluir por fora.

Fonte: <https://github.com/jax-ml/jax>

## jax.grad: a derivada que treina a rede

Derivada parece assunto de sala de aula, mas é ela que diz para onde ajustar cada peso durante o treino de uma rede neural: sem a derivada da função de erro, não há direção a seguir. O repositório afirma que o JAX diferencia automaticamente funções nativas de Python e de NumPy, atravessando laços, ramificações, recursão e closures, e que consegue derivar derivadas de derivadas.

Há dois caminhos e eles se compõem em qualquer ordem: a diferenciação em modo reverso, que é a retropropagação usada no treino, exposta em jax.grad, e a diferenciação em modo direto. Na prática, a conta que você escreve já vem com a instrução de ajuste embutida, ninguém faz derivada na mão, e uma mudança na função de erro não obriga a reescrever o cálculo do gradiente.

O bloco abaixo define um tanh hiperbólico com operações de jax.numpy e pede a derivada no ponto 1,0: a saída documentada é 0,4199743. Derivar três vezes a mesma função, com jax.grad(jax.grad(jax.grad(tanh)))(1.0), devolve 0,62162673. Isso é o que significa dizer que a transformação é componível: a saída de um gradiente é entrada do próximo.

A biblioteca também diferencia funções que usam controle de fluxo Python. O repositório mostra uma função de valor absoluto escrita com if/else cuja derivada em 1,0 é 1,0 e em -1,0 é -1,0, com a observação de que a função é reavaliada. Guarde esse detalhe: controle de fluxo livre vale para o gradiente puro; quando você acrescenta jax.jit por cima, as regras apertam.

```
import jax
import jax.numpy as jnp

def tanh(x):
  y = jnp.exp(-2.0 * x)
  return (1.0 - y) / (1.0 + y)

grad_tanh = jax.grad(tanh)
print(grad_tanh(1.0))
# prints 0.4199743
```

Fonte: <https://github.com/jax-ml/jax>

## jax.jit: compilar antes de rodar

O JAX usa o XLA para compilar e escalar seus programas NumPy em TPU, GPU e outros aceleradores. O jax.jit é a porta de entrada disso: ele pega uma função pura escrita por você e a compila de ponta a ponta, em vez de executar operação por operação. Pode ser usado como decorador @jit ou como função de ordem superior, e a compilação se compõe livremente com a diferenciação automática.

A razão técnica aparece no comentário do próprio exemplo do repositório: operações elemento a elemento veem um grande benefício da fusão. Uma expressão como x * x + x * 2.0 escrita em Python roda como etapas separadas, cada uma criando resultado intermediário; compilada, ela vira um caminho único até a memória do dispositivo.

O bloco de medição é o método, não um resultado pronto: uma matriz de 5000 por 5000 criada com jnp.ones((5000, 5000)), a função crua e a função compilada medidas com %timeit -n10 -r3 nas duas versões. Compare as duas linhas na sua máquina. O ganho depende do hardware, do tamanho do array e da operação, e o número que vale é o que sai no seu teste, não o de outra pessoa.

Existe um preço. Usar jax.jit restringe o tipo de controle de fluxo Python que a função pode usar, e a documentação tem um tutorial dedicado a isso, Control Flow and Logical Operators with JIT. Estruturas que dependem do valor concreto de um array para decidir um caminho podem exigir reescrita, e há uma caixa de diagnóstico no degrau 201 da documentação justamente para olhar tempo de compilação, precisão numérica e memória de GPU.

```
import jax
import jax.numpy as jnp

def slow_f(x):
  # Element-wise ops see a large benefit from fusion
  return x * x + x * 2.0

x = jnp.ones((5000, 5000))
fast_f = jax.jit(slow_f)
%timeit -n10 -r3 fast_f(x)
%timeit -n10 -r3 slow_f(x)
```

Fonte: <https://github.com/jax-ml/jax>

## jax.vmap: o laço que vira operação de array

Vmap é a transformação de auto-vetorização. Ela mapeia uma função ao longo de um eixo do array, mas faz algo melhor que repetir a chamada em um laço: empurra o laço para baixo, até as operações primitivas, de modo que uma multiplicação matriz-vetor se transforme em multiplicação matriz-matriz. É a mesma conta, reorganizada na forma que o acelerador executa bem.

A consequência prática é estrutural. O repositório destaca que usar vmap pode livrar você de carregar dimensões de lote pelo código inteiro. Em vez de escrever a função já pensando no lote, você escreve a função para um item e declara onde o lote entra.

No exemplo acima, a função de distância L1 exige entradas unidimensionais, o assert x.ndim == y.ndim == 1 está lá de propósito. Dois vmap aninhados, com especificações de eixo (0, None) e (None, 0), transformam essa função de par único em uma matriz de distâncias entre todos os pontos. Com 100 pontos de 3 coordenadas, gerados por jax.random.normal(jax.random.key(0), (100, 3)), a saída tem forma (100, 100): todo par de pontos medido sem um laço escrito à mão.

O ganho maior aparece quando vmap se compõe com grad e jit. A linha per_example_grads = jax.jit(jax.vmap(jax.grad(loss), in_axes=(None, 0, 0))) produz gradientes por exemplo de forma eficiente, o que é útil quando o treino precisa da contribuição individual de cada amostra. Na assinatura, None marca o argumento que não é dividido em lote, os parâmetros; 0 marca os que são percorridos no primeiro eixo, entradas e alvos. Matriz jacobiana entra na mesma conta, pela mesma composição.

```
import jax
import jax.numpy as jnp

def l1_distance(x, y):
  assert x.ndim == y.ndim == 1  # only works on 1D inputs
  return jnp.sum(jnp.abs(x - y))

def pairwise_distances(dist1D, xs):
  return jax.vmap(jax.vmap(dist1D, (0, None)), (None, 0))(xs, xs)

xs = jax.random.normal(jax.random.key(0), (100, 3))
dists = pairwise_distances(l1_distance, xs)
dists.shape  # (100, 100)
```

Fonte: <https://github.com/jax-ml/jax>

## Escalar: os três modos de dividir o cálculo entre dispositivos

Chegar a milhares de dispositivos não exige trocar de ferramenta, exige escolher de quanto controle você precisa. A seção de escala do repositório apresenta três caminhos que podem ser combinados, e eles formam uma escada clara: quanto mais controle você assume, mais o compilador devolve autonomia.

No primeiro modo, a paralelização automática pelo compilador, você programa como se tivesse uma única máquina global e o compilador decide como partir os dados e repartir a computação, aceitando algumas restrições declaradas por você. Não há particionamento explícito nem comunicação escrita por você. No segundo, sharding explícito com particionamento automático, a visão continua global, mas o particionamento dos dados passa a fazer parte dos tipos do JAX e pode ser inspecionado com jax.typeof. No terceiro, programação manual por dispositivo, você vê dados e computação no nível de cada chip e conversa entre eles com collectives explícitos.

A consequência para quem decide arquitetura é direta: o modo automático é o mais rápido de começar e o menos flexível; o manual entrega o controle fino do custo de comunicação e cobra o preço em código. A tabela abaixo resume o que cada modo oferece, na formulação do próprio repositório.

O bloco copiado do repositório mostra o modo explícito em ação: uma malha de 8 dispositivos criada com jax.make_mesh, marcada como AxisType.Explicit, os parâmetros inspecionados por jax.typeof com o resultado documentado f32[512@data,512] para a matriz e f32[512] para o vetor, os dados movidos para o eixo 'data' com jax.device_put e, no fim, a função de gradiente compilada rodando paralelizada automaticamente. Repare no ponto que importa: a chamada do gradiente continua jax.jit(jax.grad(loss)); o que mudou foi só onde os dados estão.

- Auto: Visão global do problema, sem particionamento explícito e sem collectives escritos por você, o compilador decide como partir dados e computação.
- Explicit: Visão global, com particionamento explícito declarado nos tipos do JAX e ainda sem collectives escritos por você.
- Manual: Visão por dispositivo, com particionamento explícito e collectives explícitos, para quem precisa controlar a comunicação.
- Os três modos podem ser combinados entre si; a documentação paralelismo e os guias avançados cobrem as composições.

```
from jax.sharding import set_mesh, AxisType, PartitionSpec as P
mesh = jax.make_mesh((8,), ('data',), axis_types=(AxisType.Explicit,))
set_mesh(mesh)

# parameters are sharded for FSDP:
for W, b in params:
  print(f'{jax.typeof(W)}')  # f32[512@data,512]
  print(f'{jax.typeof(b)}')  # f32[512]

# shard data for batch parallelism:
inputs, targets = jax.device_put((inputs, targets), P('data'))

# evaluate gradients, automatically parallelized!
gradfun = jax.jit(jax.grad(loss))
param_grads = gradfun(params, (inputs, targets))
```

Fonte: <https://docs.jax.dev/en/latest/parallel.html>

## Instalação e plataformas: o comando e o suporte da sua máquina

A instalação é por alvo, e isso é parte da proposta: você instala a base para o processador comum, que roda em qualquer sistema suportado, e só depois adiciona o pacote do acelerador que tem na máquina. Cada linha do bloco abaixo é um caso diferente, copiada exatamente como está no repositório, escolha uma linha, não execute todas.

A matriz de suporte oficial deixa claro até onde essa portabilidade vai hoje. CPU está marcada como suportada em Linux x86_64, Linux aarch64, Mac aarch64, Windows x86_64 e Windows WSL2 x86_64. É essa linha que sustenta a ideia de começar no computador que está na sua mesa, sem alugar nada.

Nos aceleradores o terreno é desigual, e é aqui que muita gente erra o plano. Google TPU aparece suportada apenas em Linux x86_64. NVIDIA GPU funciona em Linux x86_64 e Linux aarch64, é experimental em Windows WSL2 x86_64 e não está suportada em Windows x86_64. AMD GPU funciona em Linux x86_64, é experimental em WSL2 e não aparece em Linux aarch64 nem em Windows x86_64. Apple GPU é experimental no Mac aarch64 e não suportada em Linux aarch64. Intel GPU é experimental em Linux x86_64 e não suportada em Windows. O rótulo 'n/a' marca a combinação que a tabela não cobre como alvo.

- CPU, o ponto de partida em qualquer sistema da matriz: use a primeira linha do bloco.
- NVIDIA GPU: A linha jax[cuda13]; outras versões de CUDA têm instrução própria na documentação de instalação.
- Google TPU: A linha jax[tpu], que a matriz restringe a Linux x86_64.
- AMD GPU em Linux: A linha jax[rocm], que já traz o índice extra de pacotes da AMD.
- Intel GPU: A linha jax[oneapi], listada como experimental em Linux x86_64.
- A documentação de instalação cobre estratégias alternativas: compilar a partir do código-fonte, instalar com Docker, usar outras versões de CUDA, o build conda mantido pela comunidade e as perguntas frequentes.

```
pip install -U jax
pip install -U "jax[cuda13]"
pip install -U "jax[tpu]"
pip install -U "jax[rocm]" --extra-index-url https://repo.amd.com/rocm/whl-multi-arch/
pip install -U "jax[oneapi]"
```

Fonte: <https://docs.jax.dev/en/latest/installation.html>

## A trilha da documentação, do 101 ao 601

A documentação não é um catálogo de funções: ela é organizada em degraus numerados, e a recomendação é começar no 101 e ler em ordem, ou pular direto para o degrau que corresponde ao que você está tentando fazer. Isso importa porque o JAX cobra entendimento em camadas, o que parece mistério na primeira semana (por que meu if não funciona dentro de jit?) é conteúdo explícito de degrau específico.

A progressão também funciona como termômetro de maturidade do time. Se a sua dúvida é do 101, o problema é representação de cálculo; se é do 201, é performance e colocação de dados; do 301 em diante, você está estendendo a biblioteca ou escrevendo infraestrutura. Vale ler a lista abaixo antes de abrir qualquer issue: a resposta provavelmente já tem endereço.

- JAX 101 — expressar cálculos: Arrays e jax.numpy, as transformações jax.grad() e jax.vmap(), como funciona o tracing, pytrees, números aleatórios e estado.
- JAX 201 — desempenho e escala: Compilar com jax.jit(), compilação antecipada, controle de fluxo, colocação de dados, sharding e paralelização automática, programação por dispositivo com shard_map, callbacks e a caixa de diagnóstico: profiling, depuração, tempo de compilação, precisão numérica e memória de GPU.
- JAX 301, autodiff avançado e extensão do JAX: o cookbook de autodiff (JVPs, VJPs, jacobianas e hessianas), autodiff com sharding, regras de derivada customizadas, autodiff com estado mutável, gradient checkpointing e definição de novos tipos do JAX.
- JAX 401 — kernels e FFI: Escrever o passo do cálculo direto para GPU e TPU com Pallas e chamar código externo pela foreign function interface.
- JAX 501 — tópicos de sistema: Multi-controller JAX entre muitos hosts, carregamento distribuído de dados, tolerância a falha, exportação e serialização, cache de compilação persistente e transfer guards.
- JAX 601 — por dentro: A linguagem jaxpr, as primitivas e o Autodidax, que constrói o núcleo do JAX do zero.
- Para quem já conhece JAX, a documentação mantém a página Newly documented, com os recursos documentados pela primeira vez.
- Quem quer usar JAX para treinar redes neurais é direcionado a consultar o JAX AI Stack.

Fonte: <https://docs.jax.dev/en/latest>

## Flax: onde o modelo ganha forma

Flax é a camada de redes neurais do ecossistema JAX: uma biblioteca de redes neurais para JAX desenhada para flexibilidade. É aqui que o modelo ganha forma, camadas, inicialização de pesos e o laço de treino, apoiada na base de cálculo que já roda em vários chips.

A filosofia declarada no repositório explica o desenho: tente novas formas de treino fazendo fork de um exemplo e modificando o laço de treino, e não adicionando recursos a um framework. Em vez de entregar um treinador fechado que você configura por parâmetro, Flax entrega peças e deixa o laço visível, o que combina com o JAX ser um sistema de transformações compostas.

A API atual é a flax.nnx, lançada em 2024, que traz suporte de primeira classe à semântica de referência do Python: modelos escritos como objetos Python comuns, com compartilhamento de referências e mutabilidade. Ela evoluiu da Flax Linen, de 2020, escrita por engenheiros e pesquisadores do Google Brain em colaboração estreita com o time do JAX, e a Linen tem site de documentação próprio, porque muita coisa ainda roda sobre ela. O exemplo abaixo é o MLP oficial do repositório: Linear, Dropout com taxa 0,1 e BatchNorm montados dentro de um nnx.Module, com os pesos inicializados por nnx.Rngs.

A biblioteca vem com os blocos de rede mais usados, Linear, Conv, BatchNorm, LayerNorm, GroupNorm, Attention e MultiHeadAttention, LSTMCell, GRUCell e Dropout, e com utilitários de padrão de uso real: treino replicado, serialização e checkpointing, métricas e prefetch no dispositivo. Entre os exemplos educacionais estão o MNIST e a inferência com amostragem no modelo de linguagem Gemma. Requisito de ambiente: Python 3.12 ou mais novo. O time declara esperar melhorias sem mudanças destrutivas significativas na API central, usando Changelog e avisos de deprecação; Flax é mantido por uma equipe dedicada no Google DeepMind, mas não é um produto oficial do Google.

- Instalação a partir do PyPI: Use o bloco abaixo, depois de instalar o JAX para CPU, GPU ou TPU.
- Para atualizar para a versão de desenvolvimento mais recente do repositório: pip install --upgrade git+https://github.com/google/flax.git
- Dependências extras não incluídas por padrão, como matplotlib: pip install "flax[all]"
- Para entender a abstração Module, o repositório aponta a documentação do Flax e a introdução ampla à abstração.

```
class MLP(nnx.Module):
  def __init__(self, din: int, dmid: int, dout: int, *, rngs: nnx.Rngs):
    self.linear1 = nnx.Linear(din, dmid, rngs=rngs)
    self.dropout = nnx.Dropout(rate=0.1, rngs=rngs)
    self.bn = nnx.BatchNorm(dmid, rngs=rngs)
    self.linear2 = nnx.Linear(dmid, dout, rngs=rngs)

  def __call__(self, x: jax.Array):
    x = nnx.gelu(self.dropout(self.bn(self.linear1(x))))
    return self.linear2(x)
```

Fonte: <https://github.com/google/flax>

## Optax: a peça que decide como os números mudam

Optax é a biblioteca de processamento de gradientes e otimização para JAX. Ela cuida do otimizador, a peça que decide como os números do treino mudam a cada passo. Sem ele, a base de cálculo continua só fazendo conta rápida, sem aprender nada: o jax.grad diz a direção, e é o otimizador que define o tamanho e a forma do passo.

O desenho é deliberadamente modular. A proposta declarada é fornecer blocos de construção simples, testados e eficientes que se recombinam livremente, para que a pesquisa monte otimizador customizado em vez de esperar suporte oficial. A biblioteca favorece peças pequenas e recombináveis e, quando razoável, prioriza legibilidade e código estruturado como as equações padrão, em vez de reuso de código.

O ciclo de treino tem três toques, visíveis no bloco copiado do repositório: criar o otimizador com optax.adam(learning_rate), inicializar o estado com optimizer.init(params), esse estado guarda as estatísticas do otimizador, e, depois de obter os gradiente com jax.grad, converter gradientes em atualização com optimizer.update(grads, opt_state) e aplicar com optax.apply_updates(params, updates). O exemplo de perda usa optax.l2_loss sobre o produto params['w'].dot(x).

A origem ajuda a entender o escopo: Um protótipo existia dentro do JAX como jax.experimental.optix. Como o optix foi amplamente adotado no DeepMind, depois de algumas iterações de API ele saiu da pasta experimental, virou biblioteca aberta independente e foi renomeado optax. O repositório se declara parte do DeepMind JAX Ecosystem. Vizinhos diretos na mesma família de otimização e solvedores, listados na documentação do JAX, são Optimistix, Lineax e Diffrax; o próprio README do Optax cita optimistix, para solvedores não lineares como busca de raiz, minimização, ponto fixo e mínimos quadrados, e matfree, para métodos matricialmente livres usados no estudo de curvatura no aprendizado profundo.

- Instalação da versão liberada: Pip install optax
- Instalação da versão de desenvolvimento: Pip install git+https://github.com/google-deepmind/optax.git
- Documentação em optax.readthedocs.io, com catálogo de otimizador e de função de perda em páginas próprias.
- Rodar os testes, depois de clonar o repositório: sh test.sh
- Construir a documentação localmente, com as dependências instaladas por pip install -e ".[docs]": make html -C docs

```
optimizer = optax.adam(learning_rate)
# Obtain the `opt_state` that contains statistics for the optimizer.
params = {'w': jnp.ones((num_weights,))}
opt_state = optimizer.init(params)
```

Fonte: <https://github.com/google-deepmind/optax>

## MaxText: o outro extremo do caminho

MaxText é um projeto de modelo de linguagem de grande escala sobre JAX: uma biblioteca de LLM e implementação de referência, de alto desempenho e alta escala, escrita em Python puro sobre JAX e mirando TPUs e GPUs do Google Cloud para treino. Ele mostra o destino do caminho inteiro, da conta isolada ao texto gerado.

O catálogo de modelos inclui Gemma, Llama, DeepSeek, Qwen e Mistral. Para cada um deles o projeto declara suporte a pré-treino, até dezenas de milhares de chips, e a pós-treino escalável, com Supervised Fine-Tuning (SFT), GRPO e GSPO, as duas últimas técnicas de aprendizado por reforço. É a ponta mais alta da escada que começa em um array na CPU do seu notebook.

A alegação de eficiência é expressa em duas métricas: Model FLOPs Utilization (MFU) e tokens por segundo, do host único a clusters muito grandes, mantendo o projeto simples e em grande parte 'sem otimização manual' justamente porque o trabalho pesado fica com o JAX e com o compilador XLA. MFU e tokens por segundo só significam coisa comparados a outra execução sua, no mesmo hardware e no mesmo lote; isolados, eles dizem o que foi medido, não quanto a sua corrida vai render.

A recomendação de uso é experimental primeiro, depois fork: comece rodando o MaxText como ele vem e modifique a sua cópia para atender à sua necessidade. Requisitos e avisos do projeto: Python 3.12 é a versão primária de suporte e outras podem ter problemas de compatibilidade; use a última liberação do PyPI ou a imagem de container pré-montada correspondente, porque o ramo main não se espera pronto para produção. Existe um modo desacoplado, para rodar sem nenhuma dependência do Google Cloud, e para modelos de difusão como Wan 2.1 e Flux o caminho é o MaxDiffusion, na mesma organização. Em 29 de junho de 2026 o projeto anunciou a migração da Linen para o Flax NNX, com a expectativa de que cargas existentes continuem rodando normalmente.

A lista de modelos suportados anda rápido, e ela é o melhor termômetro do que chegou ao JAX em escala: DeepSeek V4 Pro (1600B) em 23 de outubro de 2026, Kimi-K3 (2,8T no total, 104B ativos) em 18 de novembro de 2026 e DeepSeek V4.1 Flash (749B, texto e multimodal) em 15 de dezembro de 2026 são exemplos diretos.

Fonte: <https://github.com/AI-Hypercomputer/maxtext>

## O ecossistema em volta de um núcleo estreito

A documentação do JAX declara a separação sem rodeios: o próprio JAX é de escopo estreito e foca em operações eficientes de arrays e transformações de programa; em volta dele existe um ecossistema em evolução de ferramentas de aprendizado de máquina e cálculo numérico. A lista abaixo é a amostra que a própria documentação apresenta, organizada por função, ela serve como mapa de decisão, porque cada família resolve um pedaço do trabalho que o núcleo não faz.

Ler o mapa antes de escolher dependência evita o erro comum de esperar que a biblioteca de cálculo resolva carregamento de dados ou checkpointing. Se o seu problema está em uma das famílias abaixo, procure primeiro ali; se está em eficiência de array ou em como calcular o gradiente, ele é problema do núcleo.

Além dessas famílias, a comunidade mantém a página Awesome JAX, com lista atualizada de bibliotecas baseadas em JAX, útil para checar se alguém já escreveu a peça que falta antes de você construir.

- Redes neurais: Flax, Equinox e Keras.
- Otimizadores e solvedores: Optax, Optimistix, Lineax e Diffrax.
- Carregamento de dados: Grain, TensorFlow Datasets e Hugging Face Datasets.
- Ferramentas variadas: Orbax e Chex.
- Programação probabilística: Blackjax, Numpyro e PyMC.
- Modelagem probabilística: TensorFlow Probability e Distrax.
- Física e simulação: JAX MD e Brax.
- Modelos de linguagem: MaxText, AXLearn, Levanter, EasyLM e Marin.

Fonte: <https://docs.jax.dev/en/latest>

## Como funciona na prática: um treino em poucas linhas

O bloco copiado do repositório é a melhor demonstração da tese central, porque ele faz as três transformações aparecerem juntas em um caso completo. Imagine que você tem uma rede em camadas: o laço sobre params aplica jnp.dot(inputs, W) + b camada por camada e passa o resultado por jnp.tanh, exceto na última camada, onde não há ativação, os comentários no próprio trecho marcam esse detalhe.

Depois vem a função de erro: Ela chama o predict e devolve a soma dos quadrados da diferença entre previsão e alvo com jnp.sum((preds - targets)**2). Nada aqui é específico de acelerador: é Python com operações de jax.numpy, exatamente o tipo de código que alguém escreveria em NumPy puro.

A mágica declarada está nas duas últimas linhas. Grad_loss = jax.jit(jax.grad(loss)) entrega uma função de avaliação de gradiente compilada: o jax.grad deriva a perda em relação aos parâmetros e o jax.jit manda o XLA compilar o caminho inteiro antes de rodar. A linha seguinte, perex_grads = jax.jit(jax.vmap(grad_loss, in_axes=(None, 0, 0))), acrescenta o vmap para obter gradientes por exemplo rápido, atravessando o lote sem escrever laço.

O que observar nesse caso: Ninguém reescreveu a rede para ela rodar em outro chip, ninguém calculou derivada analiticamente e ninguém escreveu o laço de lote. A portabilidade e a velocidade vêm das transformações aplicadas por fora, e é por isso que a promessa de escrever uma vez se sustenta, com a condição de que as funções sejam puras, o que o próprio repositório destaca ao falar do jax.jit.

```
import jax
import jax.numpy as jnp

def predict(params, inputs):
  for W, b in params:
    outputs = jnp.dot(inputs, W) + b
    inputs = jnp.tanh(outputs)  # inputs to the next layer
  return outputs                # no activation on last layer

def loss(params, inputs, targets):
  preds = predict(params, inputs)
  return jnp.sum((preds - targets)**2)

grad_loss = jax.jit(jax.grad(loss))  # compiled gradient evaluation function
perex_grads = jax.jit(jax.vmap(grad_loss, in_axes=(None, 0, 0)))  # fast per-example grads
```

Fonte: <https://github.com/jax-ml/jax>

## Linha do tempo

As datas abaixo não são curiosidade: Elas mostram a ordem em que o JAX ganhou camadas, primeiro o cálculo derivável e a compilação, depois as bibliotecas de treino e, por último, os projetos de modelo de linguagem em escala. Quem entende a sequência entende por que o núcleo é pequeno e por que o ecossistema é grande.

- 2018: uma versão inicial do JAX, com diferenciação automática e compilação para XLA, é descrita em paper apresentado no SysML 2018; a entrada de citação do repositório também usa 2018 como ano do lançamento em código aberto.
- 2020: a API Flax Linen é lançada por engenheiros e pesquisadores do Google Brain, em colaboração estreita com o time do JAX.
- 2024: é lançada a Flax NNX, a API simplificada do Flax, com suporte de primeira classe à semântica de referência do Python.
- 29 de junho de 2026: o MaxText migra do Linen para a Flax NNX.
- 19 de agosto de 2026: MaxText passa a suportar treino distribuído com baixa comunicação usando Streaming DiLoCo, para escalar LLMs e MoEs por clusters multi-slice de TPU e redes DCN/WAN de baixa banda.
- 15 de outubro de 2026: Qwen3.8 2,4T entra na lista de modelos suportados pelo MaxText.
- 23 de outubro de 2026: DeepSeek V4 Pro (1600B) entra no MaxText.
- 13 de novembro de 2026: GLM-5.1 (744B) e GLM-5.2 (744B), com Cross-Layer IndexShare, entram no MaxText.
- 18 de novembro de 2026: Kimi-K3 (2,8T no total, 104B ativos) entra no MaxText.
- 15 de dezembro de 2026: DeepSeek V4.1 Flash (749B, texto e multimodal) passa a ser suportada no MaxText.

Fonte: <https://github.com/AI-Hypercomputer/maxtext>

## Quem ganha e quem perde

Ganha quem começa pequeno e não sabe ainda o tamanho do problema. Como o código aceita o processador comum, é possível desenvolver, testar e validar a lógica pagando nada a mais por isso, e mover o cálculo para uma placa de vídeo ou um chip de IA quando o volume pedir, sem refazer o projeto no meio do caminho. O ganho vai além do dinheiro: ele está no tempo de decisão, porque a escolha de hardware deixa de ser irreversível na semana um.

Ganha também quem já vive de NumPy. A API familiar encurta a curva, e quem já escreve operações de array recebe de graça a derivação automática, o lote sem laço e a compilação. Para times de pesquisa, a peça mais valiosa é a composição: gradientes de ordem superior, jacobiana, gradiente por exemplo e sharding entram como camadas sobre a mesma função, e não como bibliotecas concorrentes.

Quem já opera clusters grandes é outro perfil beneficiado, mas por motivos diferentes: os três modos de escala dão controle progressivo, e o modo manual atende quem precisa decidir a comunicação entre dispositivos. O MaxText é a demonstração de que esse caminho chega a dezenas de milhares de chips com modelos conhecidos.

Perde quem precisa de produto pronto com garantia de produto. O repositório declara que o JAX é um projeto de pesquisa, não um produto oficial do Google, e recomenda esperar sharp edges, apontando o caderno de pegadinhas comuns. Flax e MaxText carregam avisos parecidos no próprio território: um não é produto oficial do Google, o outro pede para não usar o ramo main como se fosse estável.

Perde também quem tem um ambiente azarado na matriz de suporte, a combinação mais incômoda é Windows x86_64 com NVIDIA GPU, marcada como não suportada, e quem queria que o JAX resolvesse tudo sozinho. Quem procura um treinador completo com dados, métricas e checkpointing prontos precisa montar o conjunto com as bibliotecas de fora, e essa montagem é trabalho seu.

Há ainda um grupo que perde no início e ganha depois: quem escreve muito if e for dentro da função que vai ser compilada. A restrição de controle de fluxo sob jax.jit é real, e contorná-la significa reorganizar o código em vez de acelerar o que já existia. A conta fecha melhor para quem aceita aprender a regra antes de escrever o projeto.

Fonte: <https://github.com/jax-ml/jax>

## O que ainda não se sabe e onde doer

Antes de apostar no JAX para um projeto, existe uma fronteira que você precisa ter clara: a biblioteca é uma peça de cálculo, não um produto acabado, e o próprio projeto diz onde termina. As armadilhas abaixo são as que a documentação e os repositórios destacam, mais as perguntas que você precisa responder com um teste seu, e não com a palavra de ninguém.

- Natureza do projeto: O repositório do JAX afirma que ele é um projeto de pesquisa, não um produto oficial do Google, e pede que você espere sharp edges, apontando o caderno Common Gotchas in JAX. Trate o que está documentado como fato e o comportamento de contorno como hipótese até testar.
- Escopo: O JAX cobre operações eficientes de arrays e transformações de programa. Rede neural, otimizador, carregamento de dados e checkpointing vêm de bibliotecas de fora, Flax, Optax, Grain e Orbax, entre outras, e caberá a você integrar essas peças.
- Controle de fluxo: Usar jax.jit restringe o tipo de controle de fluxo Python que a função pode usar, e isso muda o desenho de código com muitas condições. Antes de confiar na aceleração, consulte o tutorial de controle de fluxo com JIT.
- Suporte por sistema: Não existe 'roda em qualquer lugar' para acelerador sem qualifier. Windows x86_64 não tem NVIDIA GPU suportada; Google TPU aparece só em Linux x86_64; Apple GPU e Intel GPU estão listadas como experimentais. Confirme sua linha na matriz antes de planejar infraestrutura.
- Versão de Python: O Flax exige Python 3.12 ou mais novo e o MaxText recomenda 3.12 como versão primária, alertando que outras podem ter problemas de compatibilidade. Esse é o tipo de requisito que quebra um ambiente no meio do projeto.
- Estabilidade de API: O time do Flax não espera mudanças destrutivas significativas na API central e usa Changelog e avisos de deprecação, mas a API nova é a NNX, e o próprio MaxText migrou da Linen para ela em 29 de junho de 2026: código antigo pode estar em território de transição.
- Ramo errado como dependência: O MaxText recomenda a última liberação do PyPI ou a imagem de container correspondente e avisa que o ramo main não se espera pronto para produção.
- Métricas de rendimento: MFU e tokens por segundo, citados pelo MaxText, são números de corrida de treino. Eles comparam execuções no mesmo hardware e configuração; não servem para prever o seu throughput em outra máquina.
- Número de ganho do jit: O exemplo de compilação mede as duas versões com %timeit -n10 -r3 e publica o método, não o resultado. O ganho que vale é o que sai na sua execução, na sua matriz.
- Estado mutável: A própria documentação joga autodiff com estado mutável no degrau 301, depois de tracing e pytrees. Se o seu código depende de mutação, você está em faixa avançada, não de entrada.
- Custo: Nada no JAX obriga você a alugar acelerador, a instalação para CPU é suportada em todas as plataformas listadas, então qualquer despesa de servidor tomada antes de o volume exigir é decisão sua, não requisito da biblioteca.

Fonte: <https://docs.jax.dev/en/latest/notebooks/Common_Gotchas_in_JAX.html>

## O que você pode fazer hoje

A ideia prática é simples: Teste no que você já tem antes de pagar por mais. Em vez de alugar uma máquina cara logo de cara, rode o mesmo cálculo no processador da sua mesa. A troca de chip vem depois, quando o volume pede, e sem refazer o projeto. Os passos abaixo executam exatamente essa sequência, e cada um diz o resultado que confirma que você acertou.

1. Instale a base no processador, no ambiente Python do seu computador, com o comando da seção de instalação. Resultado esperado: o pacote JAX presente e o import funcionando em CPU, sem configurar driver de acelerador.
2. Pegue uma função NumPy que você já tem e reescreva-a com jax.numpy, mantendo a mesma matemática. Resultado esperado: a mesma saída da função original nos mesmos dados de entrada, a API é no estilo NumPy justamente para esse passo ser tranquilo.
3. Aplique a transformação de gradiente sobre a sua função, como no exemplo do tanh, e imprima a derivada num ponto conhecido. Resultado esperado: a derivada sai sem você escrever a conta na mão, e a referência documentada no repositório para tanh em 1,0 é 0,4199743.
4. Compile a função com jax.jit e meça as duas versões com %timeit -n10 -r3, uma com a função crua e outra com a compilada. Resultado esperado: dois tempos medidos na sua máquina, que é o que sustenta a decisão de manter ou não a compilação naquele trecho.
5. Se o cálculo precisa de lote, troque o laço manual por vmap e confira a forma da saída. Resultado esperado: a função continua escrita para um item e devolve o resultado de todo o lote, como no caso das 100 posições que produzem a matriz (100, 100).
6. Estude o degrau 101 da documentação antes de escrever o laço de treino, e o 201 antes de mexer em performance. Resultado esperado: você consegue explicar o tracing e saber onde placing de dados e sharding entram, em vez de descobrir isso num bug.
7. Só então escolha o pacote do acelerador correspondente ao seu hardware, conferindo a matriz de suporte para o seu sistema. Resultado esperado: o cálculo roda na placa sem reescrita do código de modelo, ou você descobre que o seu sistema não tem aquele alvo suportado, informação valiosa antes da despesa.
8. Quando precisar de rede neural e otimizador de verdade, emende as bibliotecas de fora: Flax para o modelo e Optax para o passo de atualização. Resultado esperado: o laço de treino completo, com o JAX cuidando apenas do cálculo.

Fonte: <https://docs.jax.dev/en/latest>

## Glossário

- Array: Tabela de números com formato definido, a unidade básica com que o JAX trabalha.
- Acelerador: Peça feita para cálculo pesado, como GPU e TPU, em contraste com o processador comum.
- XLA: O compilador que o JAX usa para compilar e escalar seus programas NumPy em TPU, GPU e outros aceleradores.
- Jit: compilação just-in-time, que pega uma função pura e a compila de ponta a ponta antes de rodar.
- Ahead-of-time compilation: Compilar o cálculo antecipadamente, em vez de esperar a primeira execução; conteúdo do degrau 201.
- Grad: A transformação que calcula a derivada de uma função automaticamente.
- Backpropagation: A diferenciação em modo reverso, o caminho de cálculo de gradiente usado no treino de redes neurais.
- Vmap: a transformação que percorre uma função ao longo de um eixo do array, empurrando o laço para as operações primitivas.
- Lote: Conjunto de exemplos processado de uma vez, em vez de um por um.
- Tracing: O mecanismo pelo qual o JAX observa a execução da função para construir o cálculo que vai transformar; conteúdo do 101.
- Pytree: A estrutura de ninho de objetos Python que o JAX aceita como entrada e saída de funções; conteúdo do 101.
- Sharding: Partir um array entre vários dispositivos, cada um ficando com um pedaço.
- Mesh: A malha que organiza os dispositivos disponíveis, declarada em eixos como 'data'.
- Collective: Operação de comunicação explícita entre dispositivos, usada no modo manual de escala.
- Kernel: O passo elementar do cálculo escrito direto para GPU ou TPU; no JAX isso se faz com Pallas, no degrau 401.
- FFI: Foreign function interface, a porta para chamar código externo a partir do JAX.
- Gradient checkpointing: Técnica de trocar recomputação por memória para conseguir derivar funções grandes; conteúdo do 301.
- MFU: Model FLOPs Utilization, a fração da capacidade bruta de cálculo que o treino efetivamente aproveita.
- SFT: Supervised Fine-Tuning, ajuste de um modelo com pares de entrada e saída exemplares.
- GRPO e GSPO: Técnicas de aprendizado por reforço suportadas no pós-treino do MaxText.
- Decoupled mode: O modo do MaxText que roda o projeto sem nenhuma dependência do Google Cloud.

Fonte: <https://docs.jax.dev/en/latest>

## Para onde ir depois

A ordem abaixo é a que faz sentido depois de ler esta apostila: primeiro firmar o cálculo e as transformações na referência oficial, depois encarar as pegadinhas, depois escolher a biblioteca da sua camada. Cada endereço é o que o próprio projeto publica.

- Leia a referência da API do JAX em https://docs.jax.dev/en/latest/ e, se você for contribuir ou quiser entender o build, a documentação de desenvolvimento em https://docs.jax.dev/en/latest/developer.html.
- Passe pelo caderno de autodiff em https://docs.jax.dev/en/latest/notebooks/autodiff_cookbook.html antes de tentar gradiente de ordem superior no seu projeto.
- Estude o tutorial de controle de fluxo com JIT em https://docs.jax.dev/en/latest/control-flow.html e o de paralelismo em https://docs.jax.dev/en/latest/parallel.html.
- Abra o caderno de pegadinhas comuns em https://docs.jax.dev/en/latest/notebooks/Common_Gotchas_in_JAX.html; é a leitura que o repositório recomenda para quem espera sharp edges.
- Consulte o guia de instalação para as estratégias alternativas em https://docs.jax.dev/en/latest/installation.html.
- Se o assunto é rede neural, comece pelo tutorial de MNIST em https://flax.readthedocs.io/en/latest/mnist_tutorial.html e pela página de fundamentos da NNX em https://flax.readthedocs.io/en/latest/nnx_basics.html; código legado em Linen tem referência própria em https://flax-linen.readthedocs.io/.
- Para otimizador, a documentação do Optax em https://optax.readthedocs.io/ cataloga otimizador em https://optax.readthedocs.io/en/latest/api/optimizers.html e função de perda em https://optax.readthedocs.io/en/latest/api/losses.html.
- Para LLM em JAX, o ponto de partida é https://maxtext.readthedocs.io/en, com a instalação via PyPI em https://maxtext.readthedocs.io/page/install_maxtext.html e o modo desacoplado em https://maxtext.readthedocs.io/page/run_maxtext/decoupled_mode.html.
- Quer entender o que é o XLA por baixo de tudo? A explicação está em https://www.openxla.org/xla.
- Pratique o caminho curto: Escolha um cálculo NumPy seu, rode na CPU, meça, compile com jit, meça de novo e só então decida se a sua máquina precisa de acelerador, o roteiro de decisão está na seção de instalação.
- Volte ao repositório do JAX em https://github.com/jax-ml/jax quando tiver dúvida de comportamento; é o documento que sustenta tudo o que esta apostila ensina.

Fonte: <https://github.com/jax-ml/jax>

## Além do vídeo

- A entrada de citação do repositório do JAX traz doze autores, a versão 0.3.13 e o ano de 2018 correspondendo ao lançamento em código aberto; o time declara estar trabalhando num paper mais completo que cubra as capacidades atuais.
- O repositório do Flax publica, além do MLP, dois outros exemplos completos de API: uma CNN com convoluções de 3x3, pooling médio e achatamento, e um autoencoder feito de duas camadas lineares com método de codificação separado.
- O time do Flax mantém um fórum de discussão no próprio GitHub e publica o contato direto flax-dev@google.com para quem quiser falar com o projeto.
- O Optax recomenda abrir uma issue antes de propor um novo otimizador, e descreve a meta de acelerar adoção de ideias facilitando contribuição de qualquer pessoa.
- O Optax lista como referências de benchmark o trabalho de Dahl e outros de 2023 sobre algoritmos de treino, o de Schmidt e outros de 2021 sobre otimizados em profundidade, o Benchopt para benchmarks reproduzíveis e o Deep Learning Tuning Playbook como manual de ajuste.
- A seção de escala do JAX fala explicitamente em levar computação a milhares de dispositivos, e a paralelização automática aceita restrições declaradas pelo usuário para guiar a decisão do compilador.
- A organização AI Hypercomputer mantém o MaxDiffusion, repositório irmão do MaxText para modelos de difusão como Wan 2.1 e Flux.
- Em 17 de novembro de 2026 o MaxText anunciou uma biblioteca de habilidades para assistentes de código, com fluxos reutilizáveis para trazer um modelo novo do Hugging Face, estimar políticas de remat e tamanho de lote por dispositivo antes de ter o hardware, medir Goodput e Badput nos registros e preparar pull requests.
- Em 11 de dezembro de 2026 o modelo Muse-Spark-Open-816B-A42B passou a ser suportado no MaxText, com guia de conversão de checkpoint, pré-treino, ajuste fino e decodificação.
- A documentação do JAX mantém a página Newly documented, que reúne os recursos cobertos pela primeira vez, voltada a quem já usa a biblioteca.
- O JAX orienta reportar problemas no rastreador de issues do próprio repositório e avisa que contribui com o projeto quem experimenta e conta o que achou.
- A documentação de exemplo do Flax inclui padrões de utilidade além das camadas: treino replicado, serialização e checkpointing, métricas e prefetch no dispositivo.
