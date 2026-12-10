# Sem nuvem, agente de IA responde em fluxo no iPhone 18 Pro Max

_2026-12-10 · noticia_

Esta apostila explica o MiniCPM5-15B-A2.5B, modelo da OpenBMB feito para rodar agentes de IA direto no aparelho, sem enviar os dados para servidores de terceiros. Você vai entender o que é um agente e um harness, por que rodar localmente importa e o que significam os números de velocidade e memória. Também vai ver como a arquitetura de mistura de especialistas faz esse tamanho caber em um celular, e quais testes o modelo cita, com os recortes de cada um. No fim, você sabe instalar o modelo no iPhone pelo app indicado, subir um servidor local no computador e conferir os limites antes de confiar nos resultados.

## O fato

A OpenBMB publicou o MiniCPM5-15B-A2.5B, um modelo de linguagem feito para agentes de IA que rodam localmente em celulares e computadores. Segundo a página oficial do modelo no Hugging Face, ele entrega inferência eficiente no próprio aparelho e mantém os dados privados do usuário inteiramente no aparelho.

O nome indica o tamanho. São 15 bilhões de parâmetros no total, mas só 2,5 bilhões são ativados a cada passo. A página oficial também diz que o modelo é compatível com os harnesses Codex, Claude Code, DeepSeek Harness e WorkBuddy, e que oferece capacidades de trabalho geral e de programação. A demonstração publicada mostra o modelo completando tarefas de agente sozinho, no aparelho, planejando, chamando ferramentas e trabalhando passo a passo até cada tarefa terminar.

A licença é a Apache-2.0, aberta. O modelo tem várias versões publicadas, entre elas a versão final BF16, versões quantizadas em GGUF e MLX, e uma versão para LiteRT-LM, todas listadas na página oficial.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Por que isso importa

Um agente de IA é mais útil que um chat comum porque age. Em vez de só responder, ele planeja uma sequência de passos, usa ferramentas para executar cada um e confere o resultado antes de seguir. Para fazer isso, o agente costuma precisar de acesso a e-mail, arquivos e código, que são justamente os dados que muita gente não quer enviar para fora da própria máquina.

Quando o modelo roda na nuvem, cada pedido e cada trecho de contexto sai do seu aparelho e chega a um servidor de terceiros. Quando o modelo roda no aparelho, o processamento acontece ali. A OpenBMB afirma que o MiniCPM5 foi feito justamente para esse caso: agentes locais, com dados privados que ficam no usuário. Isso não elimina outros riscos, mas muda quem tem acesso ao conteúdo durante a execução.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Agente e harness, em termos simples

![O modelo escolhe uma ferramenta, recebe o resultado e decide o próximo passo.](figuras/03-agente-e-harness-em-termos-simples.png)

_O modelo escolhe uma ferramenta, recebe o resultado e decide o próximo passo._

Agente é um sistema em que o modelo de linguagem decide o próximo passo de uma tarefa. Ele lê o objetivo, escolhe uma ferramenta, recebe o resultado, decide de novo e segue até terminar. O modelo é o cérebro dessa decisão, mas sozinho ele não abre arquivo nem executa nada.

Harness é a camada que faz essa ligação. Ela entrega as ferramentas ao modelo, envia o histórico da conversa a cada rodada e controla o ciclo da tarefa. Por isso o mesmo modelo pode funcionar em programas diferentes, desde que o harness fale o protocolo que o modelo entende.

Exemplo: imagine que você pede a um agente para localizar um contrato em uma pasta e resumir as cláusulas de pagamento. O harness oferece a ferramenta de busca de arquivos e a ferramenta de leitura. O modelo decide primeiro buscar, depois ler o arquivo encontrado e, por fim, escrever o resumo. Cada uma dessas etapas é uma rodada do ciclo.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Token e velocidade de resposta

![No iPhone 18 Pro Max: 30 tokens por segundo com 3 GB em uso e 52 sem restrição.](figuras/04-token-e-velocidade-de-resposta.png)

_No iPhone 18 Pro Max: 30 tokens por segundo com 3 GB em uso e 52 sem restrição._

Token é o pedaço de texto que o modelo gera a cada passo. Pode ser uma palavra inteira, parte de uma palavra ou um sinal de pontuação. Por isso a velocidade é medida em tokens por segundo: quanto maior o número, mais rápido a resposta aparece na tela, em fluxo contínuo.

A página oficial traz dois números de velocidade para o iPhone 18 Pro Max. Com cerca de 3 GB de memória em uso, o modelo chega a 30 tokens por segundo. Sem nenhuma restrição de memória, chega a 52 tokens por segundo. Os dois valores medem a mesma coisa, geração de tokens, mas em condições diferentes. Não é um número único para qualquer celular.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Como o modelo cabe no celular: mistura de especialistas

O MiniCPM5-15B-A2.5B é um modelo de mistura de especialistas (MoE) esparso. Em um modelo denso comum, cada token passa por todos os parâmetros. Em um MoE, cada camada tem vários blocos menores chamados especialistas, e um roteador escolhe quais deles entram em ação para cada token. Os especialistas são treinados com partes diferentes do trabalho, e só alguns são usados por vez.

Na configuração publicada, há 28 camadas. A camada 0 é uma rede densa comum, e as camadas de 1 a 27 são MoE. Cada uma delas tem 160 especialistas roteados, e 16 deles mais 1 especialista compartilhado são ativados. Como só uma fração do total roda a cada passo, o custo de cálculo por token fica próximo ao de um modelo de 2,5 bilhões de parâmetros, embora o conjunto completo tenha 15 bilhões.

Ainda assim, os especialistas precisam estar na memória para serem usados. Por isso a OpenBMB descreve uma etapa de prefetch-routing: o modelo aprende a prever quais especialistas vai precisar e carrega esses blocos antes da hora. Segundo a página oficial, essa previsão ficou em média cerca de 11% mais precisa que na versão anterior, a LES 1.0. Quanto melhor a previsão, menos o aparelho espera por dados da memória.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## O preço da memória

Os dois números de velocidade mostram uma troca. Com cerca de 3 GB de memória, o modelo roda a 30 tokens por segundo, porque precisa escolher o que manter carregado. Sem essa restrição, o mesmo iPhone 18 Pro Max chega a 52 tokens por segundo. A velocidade cresce quando sobra espaço na memória.

Ou seja, manter tudo no aparelho tem esse custo de memória. Quem tem um aparelho com pouca memória disponível vai ver um ritmo mais próximo do primeiro número, e quem tem folga se aproxima do segundo. A página oficial não traz uma tabela de outros aparelhos, então o ritmo no seu celular depende do que está rodando nele ao mesmo tempo.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Qualidade: mais capacidade por parâmetro

Espremido não quer dizer fraco. A OpenBMB afirma que o MiniCPM5-15B-A2.5B supera, em capacidade geral, o Qwen3.6-35B-A3B, que tem menos da metade do número de parâmetros totais. A página chama essa relação de densidade de capacidade: quanto de capacidade o modelo entrega para cada parâmetro que carrega.

A comparação aparece no AA-Index, um benchmark que compara modelos. O MiniCPM5-15B-A2.5B tira 11 nesse índice e lidera entre os modelos com menos de 20 bilhões de parâmetros. Benchmark é um conjunto de tarefas padronizadas usado para comparar modelos. A nota só diz algo sobre as tarefas daquele conjunto, não sobre todo uso que você fará do modelo.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Raciocínio: teste de olimpíada de matemática

As olimpíadas de matemática são um teste difícil de raciocínio, com problemas que exigem várias etapas de argumento. O modelo aparece com dois resultados. Na final da Olimpíada Chinesa de Matemática (CMO 2026), ele fez 123 pontos de 126 e recebeu certificação oficial de medalha de ouro.

O segundo resultado é uma autoavaliação na Olimpíada Internacional de Matemática (IMO 2026). Nela, o modelo fez 32 pontos, acima da nota de corte do ouro, que é 29. A diferença é importante: a certificação oficial é uma avaliação formal, enquanto a autoavaliação é uma medição feita pelos próprios responsáveis pelo modelo. A página afirma que o MiniCPM5 é o primeiro modelo feito para aparelho a chegar ao nível de ouro da IMO, e essa afirmação é da OpenBMB.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Como o modelo foi treinado para agir

O treino tem três fases: pré-treino, mid-training e pós-treino em larga escala. Na fase de pós-treino, a OpenBMB diz que criou milhões de ambientes interativos com tarefas complexas e usou aprendizado por reforço de longo prazo, o RL, para ensinar o modelo a continuar uma tarefa por muitos passos.

Depois, um processo chamado OPD (destilação on-policy com múltiplos professores) reuniu em um único modelo a experiência de 22 especialistas gerados pelo RL. Segundo a página, em benchmarks de agente, RL + OPD melhora a pontuação em média 7,85 pontos em relação à versão só com SFT, que é um treino supervisionado. Esse número vale para os benchmarks de agente mostrados na página, não para todas as tarefas.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Compatível com os agentes que você já usa

Você não precisa de um agente novo para usar o modelo. Ele é compatível com harnesses já existentes: Codex, Claude Code, DeepSeek Harness e WorkBuddy. Cada um fala um protocolo diferente. O Claude Code usa o protocolo Anthropic Messages, o Codex CLI e o Desktop usam o protocolo OpenAI Responses, e o WorkBuddy usa o protocolo OpenAI Chat Completions. O DeepSeek Harness aceita os três.

A página informa que a integração foi verificada com o gerenciador de código aberto CC Switch, que ajuda a apontar cada harness para o modelo. O guia completo de formatos de requisição, parâmetros, respostas e erros está no Tool Usage Guide, indicado na própria página oficial.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Os números

- 15 bilhões de parâmetros no total: é o tamanho completo do modelo, que precisa existir na memória de alguma forma para ser usado.
- 2,5 bilhões de parâmetros ativados: é a parte usada em cada passo. Ela explica por que o custo de cálculo é menor que o tamanho total sugere.
- Cerca de 3 GB de memória: consumo aproximado durante a execução no iPhone 18 Pro Max, segundo a página oficial.
- 30 tokens por segundo no iPhone 18 Pro Max: velocidade de geração com cerca de 3 GB em uso. Não vale para outros aparelhos.
- 52 tokens por segundo no iPhone 18 Pro Max sem restrição de memória: velocidade máxima quando a memória não limita o modelo.
- Cerca de 11% de precisão média a mais na previsão de especialistas: melhora na etapa de prefetch, em comparação com a versão anterior, a LES 1.0.
- AA-Index 11, primeiro entre os modelos com menos de 20 bilhões de parâmetros: nota de um benchmark de capacidade geral.
- 123 de 126 na final da CMO 2026: resultado com certificação oficial de medalha de ouro.
- 32 pontos na autoavaliação do IMO 2026, contra nota de corte 29 do ouro: resultado da própria OpenBMB, não é uma certificação oficial.
- Contexto de 524.288 tokens: quantidade de texto que o modelo pode considerar de uma vez, na configuração padrão publicada.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## O que muda para você

Para quem trabalha com dado sensível, a mudança é de lugar do processamento. Um agente que roda no aparelho pode ler arquivos e preparar tarefas sem que esse conteúdo passe por um servidor de terceiros. Para quem só faz perguntas simples, a diferença é menor. O ganho aparece quando o agente precisa de acesso a material privado.

Exemplo: imagine que você quer que um agente leia suas notas de reunião e monte uma lista de pendências. Com um modelo na nuvem, o texto das notas viaja para o servidor a cada rodada. Com o MiniCPM5 rodando no aparelho, esse processamento fica no aparelho, como descreve a OpenBMB. Você ainda precisa conferir o resultado, porque o modelo pode errar.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## O que fazer hoje no iPhone

![Três passos no iPhone: instalar o app pelo TestFlight, escolher o modelo e baixar.](figuras/13-o-que-fazer-hoje-no-iphone.png)

_Três passos no iPhone: instalar o app pelo TestFlight, escolher o modelo e baixar._

1. Instale o MiniCPM-V-Apps pelo TestFlight. Resultado esperado: o app fica instalado no iPhone e aparece na tela inicial.
2. Abra o app, vá à lista de modelos e selecione MiniCPM5-15B-A2.5B. Toque para baixar. Resultado esperado: o download começa e, ao terminar, o modelo aparece como disponível no app.
3. Se quiser mais velocidade, use a versão quantizada MiniCPM5-15B-A2.5B-Q3_gud-LCO-GGUF, que a página oficial recomenda para o iOS. Resultado esperado: o modelo quantizado aparece na lista do app para download.
4. Para o passo a passo de instalação e as perguntas frequentes, use o guia « run MiniCPM5-15B-A2.5B on iOS » da OpenBMB. Resultado esperado: você consegue iniciar uma conversa com o modelo no aparelho.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Antes de rodar no computador: pegar o llama.cpp

O caminho para o computador usa o llama.cpp. A página pede a versão oficial b12847 ou mais nova para rodar o modelo em GGUF. O comando abaixo baixa o código-fonte do projeto a partir do repositório oficial. Resultado esperado: uma pasta chamada llama.cpp é criada no diretório atual, com o código-fonte dentro.

```
git clone https://github.com/ggml-org/llama.cpp.git
```

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Compilar o llama-server

Entre na pasta do código-fonte e compile o servidor. O primeiro comando configura a compilação em modo Release com suporte a CUDA, para placas NVIDIA. Se você não tiver GPU e for usar só CPU, a página indica omitir a opção -DGGML_CUDA=ON. O segundo comando compila o alvo llama-server.

Os binários compilados ficam na pasta ./build/bin/. Resultado esperado: ao final da compilação, o executável llama-server está dentro dessa pasta, e é dali que o comando de execução deve ser rodado.

```
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON
cmake --build build --config Release --target llama-server -j
```

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-MLX>

## Subir o servidor local

Com o llama-server compilado, rode o comando abaixo a partir da pasta ./build/bin/, usando o arquivo quantizado Q4_K_M. Ele inicia um servidor compatível com a API da OpenAI na porta 8080, com o nome de modelo MiniCPM5-15B-A2.5B. A opção -c 8192 define o contexto em 8.192 tokens; você pode ajustar esse valor conforme sua memória.

A opção --min-p 0 merece atenção. Por padrão, o llama.cpp usa min_p=0.05, que descarta tokens com probabilidade abaixo de 5% do token mais provável. A página explica que esses tokens são justamente os que ajudam o modelo a sair de um laço de repetição, por isso o filtro é desligado no comando.

1. Entre na pasta ./build/bin/ onde o llama-server foi compilado. Resultado esperado: o terminal está nessa pasta e o executável está disponível.
2. Rode o comando de subida do servidor com o arquivo MiniCPM5-15B-A2.5B-Q4_K_M.gguf. Resultado esperado: o servidor inicia e fica escutando na porta 8080, pronto para receber requisições.

```
./llama-server -m MiniCPM5-15B-A2.5B-Q4_K_M.gguf -a MiniCPM5-15B-A2.5B --port 8080 -ngl 99 -fa on --min-p 0 -c 8192 --jinja
```

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Teste de pronto

- [ ] O terminal mostra o servidor iniciado e escutando na porta 8080, sem erro de carregamento do arquivo do modelo.
- [ ] Uma requisição enviada ao endereço http://localhost:8080/v1/chat/completions, com o nome de modelo MiniCPM5-15B-A2.5B e uma mensagem simples, devolve uma resposta do modelo no formato de chat.
- [ ] Com a opção de pensamento ligada, que é o padrão, a resposta pode começar com o bloco de raciocínio. Se isso atrapalhar, o modo sem pensamento pode ser pedido na requisição.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Ferramentas e servidor com vLLM

O modelo suporta chamada de ferramentas em várias rodadas e em paralelo. Para ativar isso no vLLM, a página indica as opções de chamada automática de ferramentas, o parser minicpm5 e o parser de raciocínio qwen3. O comando abaixo sobe o servidor com essas opções, na porta 8000.

O modo de pensamento vem ligado por padrão, com o bloco <think>...</think> antes das chamadas de ferramenta. Para desligar e ganhar latência, a página indica o parâmetro enable_thinking como false. Em fluxos de várias rodadas, a página recomenda devolver o raciocínio anterior ao modelo, para manter a continuidade e aproveitar o cache de prefixo.

```
vllm serve openbmb/MiniCPM5-15B-A2.5B --served-model-name MiniCPM5-15B-A2.5B --port 8000 \
--enable-auto-tool-choice --tool-call-parser minicpm5 --reasoning-parser qwen3
```

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Parâmetros de amostragem recomendados

A página recomenda valores específicos de amostragem por tipo de tarefa. Para tarefas gerais em modo de pensamento, use temperature=1.0, top_p=0.95 e min_p=0.0. Se aparecerem respostas repetitivas, a página sugere acrescentar repetition_penalty=1.05. Em modo sem pensamento para tarefas gerais, use temperature=0.7, top_p=0.80, top_k=20, min_p=0.0, presence_penalty=1.5 e repetition_penalty=1.0.

Para escrita criativa, a página indica temperature=0.7 e top_p=0.95 no modo de pensamento, com repetition_penalty=1.05, e presence_penalty=0.5 no modo sem pensamento. O suporte a esses parâmetros varia entre os frameworks de inferência, então confira o que o seu programa aceita.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Glossário

- Agente de IA: sistema em que um modelo decide os próximos passos de uma tarefa e usa ferramentas para executá-los.
- Harness: camada de software que entrega ferramentas ao modelo e controla o ciclo de uma tarefa.
- Token: pedaço de texto gerado pelo modelo, como uma palavra ou parte dela.
- Parâmetro: valor interno ajustado durante o treino, que define como o modelo responde.
- Mistura de especialistas (MoE): arquitetura em que só alguns blocos internos, os especialistas, são usados em cada passo.
- Esparso: diz que só uma parte do modelo é ativada a cada token.
- Prefetch: carregar com antecedência os dados que serão necessários, para não esperar por eles.
- Benchmark: conjunto padronizado de tarefas usado para comparar modelos.
- Quantização: redução da precisão dos números do modelo, que ocupa menos memória e pode alterar a qualidade.
- GGUF: formato de arquivo usado pelo llama.cpp para rodar modelos localmente.
- Servidor compatível com OpenAI: programa que recebe requisições no mesmo formato da API da OpenAI, o que permite usar clientes e agentes já existentes.
- Chamada de ferramenta (tool calling): quando o modelo pede a execução de uma função externa e usa o resultado na resposta.

## O que conferir antes de confiar

- A velocidade de 30 tokens por segundo vale para o iPhone 18 Pro Max com cerca de 3 GB em uso. Outro aparelho pode ter outro número, e o de 52 tokens por segundo vale só sem restrição de memória.
- A comparação com o Qwen3.6-35B-A3B é de capacidade geral. Ela não diz que o modelo supera o Qwen em todas as tarefas.
- A nota 11 no AA-Index e o resultado de 32 na IMO 2026 são medições e autoavaliações da OpenBMB. A medalha de ouro na CMO 2026 tem certificação oficial, mas o resultado de matemática não garante acerto em outros problemas.
- Os benchmarks de agente mostrados na página são os da própria OpenBMB. A melhora de 7,85 pontos sobre o SFT vale para eles.
- O modelo pode errar, produzir conteúdo impreciso ou tendencioso e ser manipulado por instruções cuidadosamente elaboradas. Confira qualquer resultado antes de usá-lo, sobretudo em temas de saúde, finanças, direito e política.
- Antes de depender do agente com arquivos pessoais, confira quais ferramentas ele tem permissão de usar e o que cada uma pode ler ou alterar.
- No llama.cpp, mantenha --min-p 0 no comando, como a página recomenda. Sem isso, o filtro padrão pode favorecer repetições.
- A licença Apache-2.0 permite o uso, mas a página pede uso lícito, configuração de salvaguardas próprias e rotulagem de conteúdo gerado por IA quando exigido.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Para onde ir depois

- Leia a página oficial do modelo no Hugging Face (huggingface.co/openbmb/MiniCPM5-15B-A2.5B) e confira os números que você usou, com o contexto de cada um.
- Se você usa Mac com Apple Silicon, veja a versão MLX 4-bit para MLX-VLM em huggingface.co/openbmb/MiniCPM5-15B-A2.5B-MLX.
- Pratique o servidor local: suba o llama-server, faça a requisição de teste e observe a resposta antes de conectar um harness.
- Conecte um harness que você já usa, como o Claude Code ou o Codex, ao servidor local, seguindo o Tool Usage Guide da página oficial.
- Experimente o modo sem pensamento em uma tarefa simples e compare a latência com o modo padrão.

Fonte: <https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B>

## Além do vídeo

- Os parâmetros de amostragem completos para cada tipo de tarefa, incluindo os valores do modo sem pensamento.
- A instalação e a subida do servidor com SGLang, com as opções de DSpark e de chamada de ferramentas.
- A decodificação especulativa com o modelo DSpark no vLLM e no llama.cpp, com seus parâmetros.
- A versão de 2B e a versão de 1B da mesma série MiniCPM5, com seus formatos.
- A lista completa de formatos publicados, como GPTQ, LiteRT-LM, GGUF para Ollama e LM Studio.
- As configurações de arquitetura, como a dimensão oculta de 2.048, o vocabulário de 130.560 e a atenção GQA com 32 cabeças de consulta e 2 de chave-valor.
- A receita de treino pelo UltraData, com as fases de pré-treino e mid-training e os conjuntos de dados publicados.
- Os guias de ajuste fino com TRL e PEFT, LLaMA-Factory, ms-swift e unsloth.
- O uso por meio da API da plataforma MiniCPM Open Platform, com o endereço https://api.modelbest.cn/v1.
- A execução com FlagOS em chips de diferentes fabricantes, incluindo o formato W4A8 para CPU ARM.
- O guia de contribuições e o repositório de cookbooks no GitHub com os tutoriais de implantação por framework.
- A reprodução da avaliação do IMO 2026 pelo código eval/imo-harness.
