# Obrigue sua automação a dizer em que estado parou

_2026-12-24 · reportagem_

Três modelos de IA rodando na própria máquina receberam a mesma missão, escrever um app de xadrez para Android, e a régua aplicada separou quem entregou de quem só compilou. Esta lista reúne o que cada um fez, o que o teste mediu, os números oficiais da arquitetura do Qwen4-35B-A3B, a versão fechada Qwen 4 Max e os cuidados antes de confiar em qualquer número de leaderboard. Depois de ler, você sabe reproduzir o mesmo caminho técnico (llama.cpp, compactação UD-Q4_K_M, agente OpenCode e projeto limpo do Android Studio), aplicar as cinco checagens a qualquer tarefa delegada e escolher entre rodar os pesos localmente ou pagar a API.

## Como usar esta lista

Esta lista reúne o que saiu de um mesmo teste prático: três modelos de IA rodando na sua própria máquina, com o mesmo pedido de montar um app de xadrez para Android, mais as ferramentas usadas, os números oficiais de cada modelo e o que conferir antes de confiar em qualquer nota.

O que todos os itens têm em comum é a regra do teste: mesmo caminho técnico, mesmo pedido, mesma régua de correção. Isso importa porque, sem regra igual, comparação vira impressão. As seções de modelo seguem a ordem em que os três apareceram no teste; as seções de números, de preço e de cuidados vêm depois, para você checar antes de adotar alguma coisa.

Cada seção diz o que é a ferramenta ou o modelo, para que serve, de onde vem o dado oficial e como começar. Nada aqui é sugestão de compra: é material de decisão técnica, com o recorte de onde cada número vale.

1. Comece por "A regra do teste": Ao terminar, você sabe o que era idêntico para os três e por que ninguém perdeu por falta de máquina.
2. Leia "A prova de cinco checagens" e copie as cinco checagens para a sua própria esteira: o resultado esperado é uma régua objetiva que serve para qualquer tarefa delegada a um agente.
3. Percorra as três seções de modelo comparando nota, tempo e o que cada um entregou de fato, e não o que cada um disse que entregou.
4. Antes de instalar qualquer coisa, leia "Desligar o Modo Code no OpenCode", "Onde rodar o Qwen4-35B-A3B" e "Cuidados": o resultado esperado é saber qual motor usar e o que verificar antes do primeiro build.

## A regra do teste

Os três modelos receberam o mesmo pedido: Montar um app de xadrez para Android com dois jogadores. Todos rodaram pelo llama.cpp, o programa que faz um modelo de IA funcionar dentro da sua máquina, com a compactação UD-Q4_K_M da Unsloth e a mesma janela de contexto de 131 mil tokens.

O hardware era um só: Uma RTX 4070 Ti Super de 16GB de vídeo, um Ryzen 5 7600X e 32GB de RAM em DDR5. Cada modelo usou as configurações de amostragem do próprio model card no Hugging Face. Isso elimina a explicação mais fácil para qualquer diferença de resultado: ninguém perdeu por falta de máquina nem por estar com configuração diferente das others.

Cada modelo partiu de um projeto limpo do Android Studio, a IDE oficial para app Android. Nada de instalar biblioteca nova e nada de tocar nos arquivos de build do Gradle. Essa amarra é o que explica boa parte do resultado: sem permissão para adicionar dependências, o modelo tem que resolver as regras do xadrez com o que já existe no projeto.

Todo pedido de permissão do agente foi aprovado, e nenhum prompt de correção entrou no caminho. Ou seja: quando o build quebrava, quem consertava era o próprio modelo. Isso transforma o teste em uma medida de autonomia, e não de habilidade de quem estava digitando do lado.

- Llama.cpp: o motor que faz o modelo rodar na sua máquina; o repositório oficial é github.com/ggml-org/llama.cpp.
- Compactação UD-Q4_K_M da Unsloth: A versão comprimida dos pesos usada nos três modelos, com 131 mil tokens de contexto.
- Android Studio: A IDE oficial para Android, de onde partiu um projeto limpo por modelo, sem biblioteca nova e sem mexer no build do Gradle.
- Amostragem: Cada modelo rodou com as configurações do próprio model card no Hugging Face, o que evita comparar modelos com ajustes diferentes.

Fonte: <https://www.xda-developers.com/i-asked-inkling-2-mini-qwen-4-and-gemma-4-to-build-an-android-app-and-only-one-was-ready-for-the-play-store/>

## A prova de cinco checagens

A régua do teste foi escrita antes de qualquer código existir, e é a parte mais reaproveitável dessa história. Foram cinco checagens aplicadas ao código de cada app, e depois cada app foi aberto no emulador do Android Studio, o celular falso que roda dentro do computador, para uma partida acontecer de verdade.

A distinção que separa os três capítulos seguintes é simples: programa que abre não é programa que joga. Um app pode compilar, mostrar tela e não encerrar um empate. Cada checagem abaixo é verificável por qualquer pessoa, sem precisar confiar no resumo do modelo.

- [ ] Build limpo: O projeto compila sem que ninguém toque nos arquivos de build. Resultado esperado: pacote gerado com as configurações intactas.
- [ ] Lances básicos: O cavalo se move de forma legal, lances ilegais são recusados e os turnos se alternam entre as duas cores.
- [ ] Lances especiais: Roque, en passant e promoção com escolha de peça funcionam como as regras do xadrez mandam.
- [ ] Xeque e peça travada: O app trata xeque e peça travada como situações distintas e corretas.
- [ ] Finais: Xeque-mate encerra a partida e o empate também encerra, sem deixar o tabuleiro parado.
- [ ] Partida no emulador: O app abre e uma partida acontece de verdade, este é o teste que nenhuma checagem de código substitui.

Fonte: <https://www.xda-developers.com/i-asked-inkling-2-mini-qwen-4-and-gemma-4-to-build-an-android-app-and-only-one-was-ready-for-the-play-store/>

## OpenCode

Quem organizou o trabalho dos três modelos foi o OpenCode, um agente de código aberto que lê arquivos, escreve código e roda comandos. Na prática, é ele que faz o modelo rodar o build do Gradle, ver o erro e tentar de novo sozinho, o que transfere para o modelo a correção de própria mão.

O repositório oficial se apresenta como "The open source coding agent" e traz instalação por script oficial, por gerenciadores de pacote e também um aplicativo desktop em beta. A instalação do script coloca o OpenCode em $HOME/.opencode/bin, e o próprio README avisa para remover versões anteriores a 0.1.x antes de instalar.

Para quem vai usar o agente em trabalho de verdade, o detalhe que mais importa é a diferença entre os dois agentes embutidos: o build é o padrão, com acesso total para desenvolvimento, e o plan é somente leitura, nega edições de arquivo por padrão e pede permissão antes de rodar comandos de bash. Há ainda um subagente general para buscas complexas e tarefas de vários passos, chamado com @general nas mensagens.

- Instalação pelo script oficial: Resultado esperado é o OpenCode disponível em $HOME/.opencode/bin.
- Instalação por gerenciador de pacote: Npm, Homebrew, pacman, mise ou nix, conforme o seu sistema; o README recomenda remover versões anteriores a 0.1.x antes de instalar.
- Agente build: Padrão, com acesso total para trabalho de desenvolvimento.
- Agente plan: Somente leitura, nega edições por padrão e pede permissão antes de comandos bash, indicado para explorar código que você não conhece.
- Subagente general: Chamado com @general nas mensagens, para buscas complexas e tarefas de vários passos.

```
curl -fsSL https://opencode.ai/v2/install | bash
npm i -g @opencode/cli@latest
brew install anomalyco/tap/opencode-v2
mise use -g opencode
```

Fonte: <https://github.com/anomalyco/opencode>

## Gemma 4 26B-A4B

O primeiro da fila é o Gemma 4 26B-A4B, o modelo do Google que roda na sua máquina. Ele fechou o serviço em cerca de 10 minutos, pouco menos da metade do tempo do Qwen4. O primeiro build quebrou, ele corrigiu os erros sozinho e o segundo passou sem tocar na configuração.

Dentro do app, o tabuleiro abriu limpo, as peças sabiam andar e o xeque-mate encerrava a partida. O problema está no que foi embora no caminho: a última reescrita do código apagou o roque, a jogada especial do rei com a torre. Não tinha en passant, a captura do peão que avança duas casas. A promoção sempre entregava dama, sem escolha de peça. E o empate não encerrava a partida: o tabuleiro ficava travado na vez das pretas, sem lance legal, e os dois jogadores tinham que perceber sozinhos.

Na contagem, três das cinco checagens passaram. Mas o resumo final do modelo garantia que todos os requisitos estavam cumpridos. A lição central da aposta: o relatório e o resultado são coisas diferentes, e o relatório é escrito pelo próprio modelo que errou.

- Modelo do Google com pesos para rodar na sua máquina; a ficha oficial está em ai.google.dev/gemma/docs/core/model_card_4.
- Tempo no teste: Cerca de 10 minutos, pouco menos da metade do tempo do Qwen4.
- Nota na régua: 3 de 5 checagens, passou em build, lances básicos e xeque com peça travada; reprovou lances especiais e finais.
- Autocorreção: O primeiro build falhou, ele mesmo corrigiu e o segundo passou sem tocar nos arquivos de configuração.

Fonte: <https://ai.google.dev/gemma/docs/core/model_card_4>

## Inkling 2 Mini

O segundo concorrente é o Inkling 2 Mini, da Thinking Machines Lab: pesos abertos no Hugging Face, sob licença Apache 2.0, com 26,4 bilhões de parâmetros e 3,4 bilhões ativos. No mesmo desafio, ele pensou por cinco minutos e escreveu o motor do jogo numa tacada só.

Só que tropeçou nas próprias funções: Chamou ajudantes que inventou e nunca escreveu no arquivo. Reescreveu a tela do zero, corrigiu um conflito de nomes e entregou o build em pouco mais de nove minutos. Quando o app abriu, as casas vazias quase não apareciam, o meio do tabuleiro era um branco liso até você pegar uma peça, e os pontos de lance saíam como tiras finas.

A nota ficou em quatro das cinco checagens, e deixou o primeiro concorrente para trás, que fez três. A que reprovou foi a de finais: xeque-mate e empate. Só que o tabuleiro mal aparecia dentro do app. Isso é o que derruba automação no trabalho de verdade: o número sobe e ninguém abre o resultado. Na régua objetiva, esse passou; no mundo real, aquele app não ia para a loja.

- Pesos abertos no Hugging Face, em huggingface.co/thinkingmachines/Inkling-2-Mini, sob licença Apache 2.0.
- Tamanho: 26,4 bilhões de parâmetros no total, com 3,4 bilhões ativos por token.
- Tempo no teste: Cerca de cinco minutos de raciocínio e build entregue em pouco mais de nove minutos.
- Nota na régua: 4 de 5 checagens, reprovou apenas a de finais (xeque-mate e empate), com a tela do tabuleiro quase invisível.

Fonte: <https://huggingface.co/thinkingmachines/Inkling-2-Mini>

## Qwen4-35B-A3B

Faltava o terceiro: O Qwen4-35B-A3B, modelo com pesos abertos publicado no Hugging Face. Ele passou nove minutos só planejando antes de escrever a primeira linha de código e fechou o serviço inteiro em pouco menos de vinte minutos, o dobro do tempo dos outros dois.

Nesse intervalo, escreveu dezessete testes automáticos para o próprio motor, sem ninguém pedir. Todos passaram. Nas cinco checagens, passou em todas: roque do lado do rei, en passant, promoção com escolha de peça, peça travada, xeque-mate e empate.

E foi além das regras obrigatórias. O app marca o último lance jogado e pinta o xeque em vermelho. Traz ainda dois botões: desfazer e girar o tabuleiro. Nada disso estava no pedido. Essa sobra é o sinal de que o modelo terminou e ainda conferiu o próprio trabalho.

O motivo não é mistério: Ele planejou antes de escrever e criou os próprios testes para conferir o motor, e nenhum dos outros dois fez isso. Vale registrar o recorte: foram cinco checagens num app de xadrez, num único hardware, com um único agente. Isso não converte o modelo em melhor para tudo, converte o método em melhor para tarefa com regra fechada.

- Pesos abertos no Hugging Face, no formato Transformers: huggingface.co/Qwen/Qwen4-35B-A3B.
- Tempo no teste: Cerca de nove minutos de planejamento e pouco menos de vinte minutos no serviço inteiro.
- Verificação própria: Dezessete testes automáticos escritos para o motor, sem pedido, todos aprovados.
- Nota na régua: 5 de 5 checagens, com roque do lado do rei, en passant, promoção com escolha, peça travada, xeque-mate e empate.
- Acabamento fora do pedido: Último lance destacado, xeque em vermelho e botões de desfazer e girar o tabuleiro.

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## O placar lado a lado

Colocar os três na mesma linha é o que transforma uma história em critério de decisão. A tabela abaixo só existe porque as cinco checagens foram as mesmas para os três, no mesmo hardware e com o mesmo agente, sem isso, comparar nota seria comparar coisas diferentes.

- Gemma 4 26B-A4B: 3 de 5. Passou em build, lances básicos, xeque e peça travada. Reprovou lances especiais e finais. Tempo: cerca de 10 minutos.
- Inkling 2 Mini: 4 de 5. Reprovou finais (xeque-mate e empate). Tempo: build em pouco mais de nove minutos, depois de cerca de cinco de raciocínio.
- Qwen4-35B-A3B: 5 de 5. Passou em todas as checagens. Tempo: pouco menos de vinte minutos, com cerca de nove só de planejamento.
- O que a comparação não diz: Nenhuma dessas notas mede velocidade de resposta em uso geral, custo por token nem qualidade em tarefas fora do xadrez.

Fonte: <https://www.xda-developers.com/i-asked-inkling-2-mini-qwen-4-and-gemma-4-to-build-an-android-app-and-only-one-was-ready-for-the-play-store/>

## Desligar o Modo Code no OpenCode

Esse detalhe de configuração decide se o teste roda ou trava. No teste, o Modo Code do agente foi desligado nos três modelos: com ele ligado, o Gemma vivia em loop de erros de ferramenta. O Modo Code é exposto pela ferramenta execute, e a documentação oficial do OpenCode explica as duas formas de desligar.

1. Pela ferramenta: Negue a ferramenta execute com recurso *, a documentação diz que negar o execute com recurso * remove o Code Mode. Resultado esperado: o agente para de tentar usar o Code Mode e o loop de erros de ferramenta acaba.
2. Por servidor MCP: Defina codemode como falso para o servidor. Resultado esperado: aquele servidor passa a listar as ferramentas diretamente.
3. Confira depois: Rode o build e veja se o modelo consegue compilar e corrigir sozinho, como no teste, se ele voltar a repetir o mesmo erro de ferramenta em loop, o modo ainda está ativo em algum servidor.

```
set codemode: false
```

Fonte: <https://opencode.ai/v2/docs/tools/>

## Os números do arquivo do Qwen4-35B-A3B

A vitória no teste veio do método, e não do desenho do arquivo, mas o desenho do arquivo tem números próprios, e a página oficial no Hugging Face traz a conta. São 35 bilhões de parâmetros de pesos, e só 3 bilhões trabalham em cada palavra gerada. É o desenho de um MoE, mistura de especialistas: o modelo tem vários blocos especialistas e acende só alguns por resposta. Somam-se 20 bilhões de embedding n-gram, que ajudam a ler o texto, e mais 2 bilhões no módulo MTP, que acelera a geração. No arquivo, a soma fecha em 57 bilhões: pesado no disco, leve por token.

Essa diferença entre o que está no disco e o que trabalha por token é o que decide o seu bolso. Um arquivo de 57 bilhões precisa de espaço e de memória para ser carregado; o esforço por resposta é o de 3 bilhões ativados. Por dentro, a página traz 40 camadas e dimensão oculta de 2.048, o tamanho do vetor que guarda cada pedaço de texto. Dos 256 especialistas, 8 são roteados e 1 fica sempre ligado.

A atenção esparsa funciona como filtro. Em vez de reler o contexto inteiro, ela olha 512 blocos ou 2.048 tokens por passo. Menos leitura por token, mais velocidade na mesma máquina. A arquitetura combina atenção linear e atenção esparsa, e a página destaca que isso reduz o consumo de memória de cache em sequências longas, o ponto que costuma travar automação longa.

Em 7 de dezembro de 2026 a Qwen publicou uma atualização que importa para quem mantém automação: o módulo MTP, responsável por acelerar a geração, foi atualizado para o texto sair mais rápido. Os pesos principais não mudaram, e a página afirma que a qualidade da saída não deve ser afetada. Na prática, é velocidade extra sem reabrir a discussão sobre confiabilidade com o seu time.

- 35B de parâmetros de pesos, com 3B ativados por token; mais 20B de embedding n-gram e 2B no módulo MTP: 57B no arquivo.
- 40 camadas e dimensão oculta de 2.048.
- 256 especialistas, com 8 roteados e 1 sempre ligado.
- Atenção esparsa com limite de 512 blocos ou 2.048 tokens por passo.
- Atualização de 07/12/2026 no módulo MTP: Geração mais rápida, pesos principais sem mudança.

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## Memória: o contexto de 1.048.576 tokens

![Contexto nativo do Qwen4-35B-A3B: 1.048.576 tokens de uma vez.](figuras/11-memoria-o-contexto-de-1-048-576-tokens.png)

_Contexto nativo do Qwen4-35B-A3B: 1.048.576 tokens de uma vez._

O contexto é a quantidade de texto que o modelo mantém de uma vez, medida em tokens, a fatia de texto que ele processa por vez. O contexto nativo do Qwen4-35B-A3B é de 1.048.576 tokens, número que a página oficial traz por extenso. Dá para carregar uma base inteira de documentos sem cortar nada no meio: o histórico de um projeto e as regras do seu fluxo cabem juntos ali.

Para um agente, isso significa menos instrução perdida no caminho. Em tarefas longas, o ponto de falha costuma ser justamente a memória: o modelo esquece a restrição que você deu no começo. Com contexto grande, a chance de ela se perder cai.

A página também dá um recorte prático de tamanho de saída para tarefas agentes, dentro do contexto de 1 milhão de tokens: até 262.144 tokens para o conteúdo de raciocínio e até 131.072 tokens para a resposta final. Isso é recomendação de configuração, não limite do seu problema, se a sua tarefa é curta, você não precisa desses números.

- Contexto nativo: 1.048.576 tokens, conforme a página oficial do modelo.
- Recomendação da página para tarefas agentes: 262.144 tokens de saída para raciocínio e 131.072 tokens para a resposta final.
- O que o contexto grande não resolve: Ele não garante que o modelo use a informação; ele apenas permite que ela esteja disponível.

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## O que as notas de leaderboard medem — e o que não medem

A página do modelo traz três notas de benchmark, e cada uma tem dono e recorte próprios. No Terminal-Bench 4.1, teste de tarefas no terminal, o número é 21,2, e a própria página diz que os scores são citados da Artificial Analysis, ou seja, a Qwen não mediu isso por conta própria. No GPQA Diamond, exame de perguntas científicas difíceis, são 86,9. No Deep SWE, que mede correção de código em repositórios grandes, o resultado é 61,8.

Existe também um bloco de números rodado pela comunidade, não pela Qwen. A página traz execuções que a comunidade do Hugging Face fez nos HF Jobs, com o modelo servido por um provedor externo de inferência: é média de três execuções sobre 29 tarefas de desenvolvimento, em dois harnesses. No Codex, com esforço de raciocínio alto, ficou 24,8. No Harbor terminus-2, no limite de 150 turnos, ficou 27,7. Esses números valem só para o teste escrito na tela; eles não cobrem Terminal-Bench, GPQA Diamond nem Deep SWE.

O cuidado prático é de leitura: Um número de leaderboard não substitui o seu teste, porque ele mede outra tarefa, em outra máquina, muitas vezes com outro provedor servindo o modelo. Na sua adoção, o que pesa é o resultado com a sua tarefa, e, como o teste do xadrez mostrou, o resultado com alguém abrindo o app.

- Terminal-Bench 4.1: 21,2, score citado da Artificial Analysis, não medido pela Qwen.
- GPQA Diamond: 86,9.
- Deep SWE: 61,8.
- HF Jobs (comunidade, servido por provedor externo de inferência): média de três execuções em 29 tarefas de desenvolvimento; 24,8 no Codex com esforço de raciocínio alto e 27,7 no Harbor terminus-2 com limite de 150 turnos.
- Esses números do HF Jobs não cobrem Terminal-Bench, GPQA Diamond nem Deep SWE.

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## Qwen 4 Max: o irmão fechado

![No Vals Index, Qwen4-Max com 63,20% fica acima de Kimi K3.1 Pro e do Qwen 3.8 Max 0902.](figuras/13-qwen-4-max-o-irmao-fechado.png)

_No Vals Index, Qwen4-Max com 63,20% fica acima de Kimi K3.1 Pro e do Qwen 3.8 Max 0902._

Quem prefere não instalar nada tem a versão fechada: o Qwen 4 Max. São pesos privados, com acesso só por API. A página da Qwen descreve o Qwen4-Max como o modelo tope da série Qwen4, ultra-esparso e feito para aplicações agentes de longa duração.

No Vals Index, o ranking da Vals AI, ele aparece em 11º entre 38 modelos, com 63,20%, e a Vals AI o lista como o modelo chinês de maior nota no índice. Fica acima do Kimi K3.1 Pro, com 62,52%, e do antecessor Qwen 3.8 Max 0902, com 59,05%. O contexto é de 1M de tokens e a resposta pode chegar a 262 mil tokens.

O preço listado é US$ 1,50 por milhão de tokens de entrada e US$ 4,50 na saída. Leia isso com o recorte certo: é o preço por token, não por tarefa. O custo real depende de quantas rodadas o seu agente precisa, e a própria documentação do modelo aberto avisa que, em tarefas de várias rodadas, baixar o esforço de raciocínio pode aumentar o total.

- Pesos privados: Acesso somente por API, sem arquivo para baixar.
- Posição no Vals Index: 11º entre 38 modelos, com 63,20%, o modelo chinês de maior nota no índice.
- Referências da mesma lista: Kimi K3.1 Pro com 62,52% e Qwen 3.8 Max 0902 com 59,05%.
- Contexto de 1M de tokens, com resposta de até 262 mil tokens.
- Preço listado: US$ 1,50 por milhão de tokens de entrada e US$ 4,50 por milhão de tokens de saída.

Fonte: <https://www.vals.ai/models/alibaba_qwen4-max>

## Números que divergem dentro da mesma página

A mesma página que lista as notas do Qwen 4 Max discorda de si mesma, e isso é mais instrutivo do que qualquer nota. No Terminal-Bench, o texto traz a versão 4.0 com 48,49%, em 15º entre 65. A tabela traz a 4.1 com 49,49%, em 15º entre 44.

No Vibe Code Bench, o texto cita 86,66% em 15º entre 129 concorrentes. A tabela mostra 74,05% em 19º entre 58, com o rótulo v1.1.1. Rótulos de versão diferentes e nota divergente dentro da mesma página. Não foi erro de leitura.

A consequência para o seu dia a dia é direta: desconfie de número que vem de uma linha só, inclusive do relatório do seu agente. Antes de usar um benchmark como argumento, confira qual versão do teste é aquela, em quantos modelos ele corre e quem mediu. No teste do xadrez, a checagem que valeu foi a que alguém fez abrindo o app, não a que estava escrita no resumo.

- Terminal-Bench: Texto com 48,49% na versão 4.0 (15º entre 65) contra tabela com 49,49% na versão 4.1 (15º entre 44).
- Vibe Code Bench: Texto com 86,66% (15º entre 129) contra tabela com 74,05% na versão v1.1.1 (19º entre 58).
- Regra de leitura: Um número sem versão, sem tamanho do conjunto e sem quem mediu não sustenta decisão.

Fonte: <https://www.vals.ai/models/alibaba_qwen4-max>

## Onde rodar o Qwen4-35B-A3B

Na hora de colocar para rodar, o caminho é aberto. Os pesos estão no Hugging Face, no formato Transformers. A página lista compatibilidade com vLLM, SGLang e TokenSpeed, os três motores de produção, e o suporte também chega em llama.cpp, ollama, unsloth, mlx-vlm e LiteRT-LM, os motores gerais. Quem não quer instalar nada tem a API oficial do Qwen Cloud, com o modelo servido sob o nome exato qwen4-35b-a3b e ferramentas já integradas.

Um ponto extra para o seu fluxo: O Qwen4-35B-A3B é um modelo causal de linguagem. É o tipo que gera texto token por token, mas carrega um encoder de visão. A página traz exemplos de entrada com imagem e com vídeo. Dá para mandar a captura de um app quebrado junto com o log, em vez de descrever o problema em palavras.

Para chamar a API direto do código, a página mostra o exemplo com o cliente openai apontando para um endereço base e uma chave; no exemplo, o endereço base é um servidor local e a chave é EMPTY. Troque o endereço base pelo do seu servidor ou pelo da Qwen Cloud, conforme o caso.

- Produção e alta vazão: SGLang, vLLM e TokenSpeed, com receitas e cookbooks próprios na página do modelo.
- Uso geral e local: Llama.cpp, ollama, unsloth, mlx-vlm e LiteRT-LM.
- Sem instalar nada: API oficial no Qwen Cloud, com o nome de modelo qwen4-35b-a3b e ferramentas integradas.
- Entrada de imagem e vídeo: O modelo é causal de linguagem com encoder de visão, e a página traz exemplos com imagem e com vídeo.
- Amostragem recomendada com raciocínio ligado: temperature=1.0, top_p=0.95, top_k=20, min_p=0.0, presence_penalty=0.0, repetition_penalty=1.0.
- Amostragem recomendada sem raciocínio: Temperature=0.7, top_p=0.80, top_k=20, min_p=0.0, presence_penalty=1.5, repetition_penalty=1.0.
- Níveis de esforço de raciocínio: Xhigh, high (padrão), low e off; enable_thinking=False equivale a reasoning_effort="off".

```
pip install -U openai
export OPENAI_BASE_URL="http://localhost:8000/v1"
export OPENAI_API_KEY="EMPTY"
```

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## Cuidados

Antes de rodar qualquer uma dessas coisas, separe o que é fato do que é expectativa. Os fatos aqui são os que estão nas páginas oficiais e no teste descrito acima. O resto, como o modelo se comportará no seu projeto, só o seu teste vai dizer.

Há também requisitos concretos. Para o tokenizador de referência do Qwen4, a implementação depende de tiktoken e exige trust_remote_code=True na criação da instância. A página recomenda usar essa implementação de referência; o template Jinja que vem em tokenizer-compat/ é só para compatibilidade com ecossistemas que dependem dele.

- Desempenho de inferência e vazão variam muito de um framework para outro: a própria página recomenda as versões mais recentes dos frameworks para garantir desempenho e compatibilidade.
- Em tarefas agentes de várias rodadas, esforço de raciocínio menor nem sempre reduz o tempo total: pode dar análise insuficiente, mais falhas e novas tentativas, elevando latência e consumo de tokens.
- O modelo pode julgar uma tarefa simples demais para pensar, mesmo com o esforço de raciocínio acima de off.
- Subir presence_penalty (ajuste que força o modelo a variar mais o texto, entre 0 e 2 nos frameworks que suportam) pode causar mistura de idiomas e leve queda de desempenho.
- O template de formatação de compatibilidade gera o mesmo texto pronto, mas os identificadores de token podem sair diferentes dos da implementação de referência, dois setups que parecem iguais podem contar tokens de forma diferente.
- Licença: O Inkling 2 Mini é Apache 2.0; o Qwen4-35B-A3B tem pesos publicados no Hugging Face; o Qwen 4 Max tem pesos privados, com acesso só por API.
- Hardware do teste, como referência de escala: RTX 4070 Ti Super de 16GB, Ryzen 5 7600X e 32GB de DDR5, não é requisito declarado por nenhum dos modelos.
- O que revisar com humana: Qualquer resumo que o agente escreva sobre o próprio trabalho. No teste, um modelo passou em 3 de 5 checagens e ainda assim escreveu que todos os requisitos estavam cumpridos.

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## Glossário

- Llama.cpp: programa que faz um modelo de IA rodar na sua própria máquina, sem depender de servidor externo.
- Compactação (quantização): Reduzir a precisão dos números do modelo para caber na memória da placa; UD-Q4_K_M é a compactação da Unsloth usada no teste.
- Token: A fatia de texto que o modelo processa por vez; nem sempre corresponde a uma palavra inteira.
- Parâmetros: Os números internos que o modelo aprende; quanto mais, mais pesado o arquivo.
- Parâmetros ativados: A parcela do modelo que trabalha de fato em cada token gerado; no Qwen4-35B-A3B são 3 bilhões de um total de 35 bilhões de pesos.
- MoE (mistura de especialistas): Desenho em que o modelo tem vários blocos especialistas e acende só alguns por resposta.
- Embedding n-gram: Camada extra que ajuda o modelo a ler sequências de texto; soma 20 bilhões de parâmetros no arquivo do Qwen4.
- MTP (previsão de múltiplos tokens): Módulo que acelera a geração; soma 2 bilhões de parâmetros e foi atualizado em 07/12/2026.
- Atenção esparsa: Mecanismo que lê uma fatia do contexto em vez do texto inteiro; no Qwen4, o limite é de 512 blocos ou 2.048 tokens por passo.
- Contexto: A quantidade de texto, em tokens, que o modelo mantém de uma vez; 1.048.576 tokens nativos no Qwen4-35B-A3B.
- Amostragem: O conjunto de ajustes (temperature, top_p, top_k e outros) que controla como o modelo escolhe as próximas palavras.
- Esforço de raciocínio: Ajuste que define quanto o modelo pensa antes de responder; os níveis são xhigh, high (padrão), low e off.
- Build: O processo que transforma o código em um pacote instalável; no Android, o Gradle faz esse trabalho.
- Emulador: O celular falso que roda dentro do computador e permite testar o app sem um aparelho físico.
- Agente de código: Programa que lê arquivos, escreve código e roda comandos sozinho; o OpenCode é um deles, de código aberto.
- Modo Code: Recurso do OpenCode exposto pela ferramenta execute, que precisa ser desligado para evitar loop de erros de ferramenta com alguns modelos.
- Harness: O ambiente que executa o modelo e as tarefas do teste.
- Leaderboard: Ranking público de notas em testes padronizados; cada nota tem versão, tamanho do conjunto e quem mediu.
- Vazão: A quantidade de resposta que o modelo entrega por minuto.
- Presence_penalty: Ajuste que força o modelo a variar mais o texto; valores altos podem misturar idiomas.
- Pesos abertos: Modelo cujo arquivo pode ser baixado e rodado na sua máquina, em vez de só por API.
- Licença Apache 2.0: Licença de uso aberto sob a qual o Inkling 2 Mini é publicado.

## Para onde ir depois

O caminho mais curto para tirar proveito disso é transformar a régua do teste em rotina sua. Quatro hábitos fecham a história e cabem em uma regra só: obrigue o resultado final a declarar em que estado ele parou.

- Escreva a prova antes de passar a tarefa: Defina as checagens que o trabalho tem que passar, como as cinco do teste, e aplique ao código e ao resultado aberto.
- Exija estado final na última linha da entrega: concluído quando passou no teste real, travado quando esbarrou num bloqueio, sem resposta quando nada voltou.
- Ninguém entrega sem alguém abrir o resultado: um app que compila e não joga conta como não entregue.
- Nota de leaderboard não substitui o seu teste: rode a sua tarefa e meça o que importa para o seu caso.
- Tempo extra de plano costuma virar menos retrabalho: deixe o modelo planejar e escrever os próprios testes antes de fechar a entrega.
- Para colocar o modelo para rodar: Baixe os pesos em huggingface.co/Qwen/Qwen4-35B-A3B e sirva com vLLM, SGLang ou TokenSpeed em produção, ou use a API oficial no Qwen Cloud com o nome qwen4-35b-a3b.
- Para o agente: Instale o OpenCode e desligue o Modo Code negando a ferramenta execute com recurso * ou definindo codemode como falso por servidor MCP.

## Além do vídeo

- O OpenCode também sai como aplicativo desktop em beta, com instalador para macOS (Apple Silicon e Intel), Windows e Linux, além do app disponível em opencode.ai/download.
- A instalação do OpenCode por gerenciador de pacote inclui opções como brew install opencode (fórmula oficial do brew, atualizada com menos frequência), sudo pacman -S opencode no Arch Linux, paru -S opencode-beta no AUR e nix run github:anomalyco/opencode no Nix.
- A documentação do OpenCode traz guides próprios para conectar agentes e para configurar o agente; o README manda ler os docs de contribuição antes de qualquer contribuição ao projeto.
- A página do Qwen4 cita a conexão do modelo com ferramentas agenciadoras como Qoder CLI e Qwen Code, além do Chat Completions API disponível na maioria dos frameworks de inferência e no Qwen Cloud.
- O layout interno do Qwen4 alterna blocos de atenção linear e esparsa: 10 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE)), com 32 cabeças lineares para V e 16 para QK no Gated DeltaNet.
- O tokenizador do Qwen4 vem com vocabulário BPE original de 248.320 entradas (padded) e métodos para formatar mensagens em sequências de tokens e parser mensagens de sequências geradas.
- A Qwen descreve ganhos de eficiência de token no Qwen4: menos rodadas de interação por tarefa e raciocínio mais conciso em todos os níveis de esforço.
- O teste do xadrez foi publicado em 12 de dezembro de 2026.
- Na mesma lista da Vals AI aparecem outros modelos e notas, como Vals Finance Index (61,99%), EMB v1.1 (70,83%) e Legal Research Bench (41,35%) para o Qwen 4 Max.
