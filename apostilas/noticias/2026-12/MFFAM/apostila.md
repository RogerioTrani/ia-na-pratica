# 120 fps no Mac sem escrever nada para a placa

_2026-12-29 · noticia_

O Bend 2 é uma linguagem de cara Python que compila o mesmo código para CPU e para GPU sem thread, lock ou kernel escrito à mão, e que obriga o agente de IA a provar, em Bend, que as regras do seu programa continuam valendo. Victor Taelin apresentou a linguagem no SF Lean Meetup com dois programas escritos só em Bend rodando a 120 quadros por segundo no Mac. Esta apostila explica como o paralelismo divide e junta trabalho, como funcionam os arquivos de leis e de prova, o que cada número divulgado significa e onde a história ainda tem ponta solta. No fim você sabe instalar o Bend, escrever uma lei simples, reconfirmar as provas pelo terminal e decidir em qual trabalho pesado ou em qual projeto com agente vale a pena testar.

## O fato

Victor Taelin, pesquisador de programação funcional, apresentou o Bend 2 no SF Lean Meetup. A notícia foi publicada em 27 de dezembro de 2026: trata-se de uma linguagem de sintaxe parecida com Python, com paralelismo automático, que compila direto para código de máquina nativo ou para kernels de GPU, e que traz verificação formal no estilo Lean 4 embutida no compilador.

Na mesma apresentação ele mostrou dois programas escritos só em Bend: um renderizador 3D e um traçador de luz, o programa que desenha a cena calculando o caminho da luz. Os dois seguraram 120 quadros por segundo no Mac, sem engine de jogo e sem uma linha escrita para a placa. O texto da apresentação também destaca a outra metade do projeto: regras que o programa não pode violar, chamadas de leis, e a prova mecânica de que elas continuam valendo depois de cada mudança feita por um agente de IA.

O compilador produz executável nativo com velocidade comparável à do C e sem as pausas do coletor de lixo. A instalação é uma linha no terminal, o instalador está no site oficial, e o repositório público traz guia, demonstrações e os benchmarks usados nos gráficos.

O ângulo que faz esse lançamento interessar a quem trabalha com agente de código é outro: não é só rodar rápido, é conseguir confiar em código que você nunca leu.

Fonte: <https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/>

## Por que isso importa

O projeto parte de uma tese explícita no repositório: num cenário em que humanos param de escrever e de ler código, ainda falta uma linguagem sem ambiguidade para comunicar intenção às IA que constroem o software. Com leis, a intenção fica mais precisa que o português; com provas, dá para verificar mecanicamente se a IA implementou o que foi pedido; com um compilador rápido, o resultado roda no pico da máquina.

Isso ataca dois gargalos que cresceram junto com os agentes: especificação e verificação. Um prompt em linguagem natural aceita dez leituras, e a revisão de código virou gargalo porque o volume de mudanças passou da leitura humana. O Bend junta os dois lados na mesma linguagem, leis no LAWS.bend e provas no PROOF.bend, com um árbitro mecânico: o verificador de prova. A revisão deixa de depender de alguém ler linha por linha.

O repositório descreve o idioma como velocidade de C, paralelismo de CUDA, provas de Lean e sintaxe de Python no mesmo pacote, e o site oficial repete a combinação como resumo do projeto.

Fonte: <https://github.com/bendlang/bend>

## Python por fora, placa por dentro

Você escreve o programa uma vez e o compilador mira CPU e placa no mesmo passe. No texto do programa não entra thread, lock, kernel nem abstração de fabricante de placa, e ninguém gerencia memória na mão. A saída é executável nativo, com velocidade comparável à do C e sem as pausas do coletor de lixo, que é o回收 automático de memória que interrompe o programa para liberar espaço.

Por baixo, o compilador gera C e código de placa para o BendRT, o runtime que espalha o trabalho pelos núcleos. O repositório afirma que a linguagem inteira roda na GPU, com unificação completa de memória, ou seja, o programa não precisa separar explicitamente o que está na memória da placa do que está na memória do processador. Os alvos declarados são ser tão rápido quanto C na CPU e tão rápido quanto CUDA na GPU.

Os geradores de código nativo hoje são C, Metal, CUDA e JavaScript; o projeto declara Lua, Luau e Python como alvos futuros. É o caminho que permitiu que um renderizador 3D e um traçador de luz, os dois escritos só em Bend, corressem a 120 quadros por segundo no Mac sem motor de gráficos pronto e sem shader, aquele pedaço de código que manda a placa desenhar.

O preço aparece na digitação: O Bend faz quase nenhuma inferência de tipo, então você anota muito. Nada é deduzido, tudo é escrito, o que deixa o código mais verboso do que um Python equivalente.

Exemplo: Imagine um app com uma função que soma itens de um carrinho. Num Python normal, você não escreve tipo nenhum. No mesmo programa em Bend, cada argumento e cada retorno precisa de anotação escrita. O ganho vem depois: é sobre esses tipos anotados que a verificação trabalha, e é por isso que o compilador consegue prometer que uma regra não foi quebrada sem precisar rodar o programa.

Fonte: <https://www.bend-lang.com/>

## Paralelismo sem thread, sem kernel

![Paralelismo no Bend: divide o trabalho, espalha pelos núcleos e junta os resultados.](figuras/04-paralelismo-sem-thread-sem-kernel.png)

_Paralelismo no Bend: divide o trabalho, espalha pelos núcleos e junta os resultados._

A marcação de paralelismo é leve: Você divide o trabalho em duas chamadas e o Bend espalha a execução por todos os núcleos que encontrar, depois junta os resultados de volta. Não há API de thread, não há lock e não há código de placa separado para escrever. No bloco abaixo, a função pow2 calcula 2 elevado a d construindo uma árvore de d níveis, uma folha por unidade, e a linha a b = pow2(p) pow2(p) declara as duas metades para rodarem juntas.

O ponto de exclamação depois do nome, pow2!(20n), é o que manda essa execução para a placa. No exemplo oficial, pow2(20) se divide até que uma tarefa ocupe cada um dos 4.096 núcleos da GPU, e depois recolhe o resultado dobrando a árvore de volta. Esse número foi confirmado no repositório, na seção que trata de paralelismo.

A armadilha está na palavra divide: O ganho depende de trabalho equilibrado. Numa tarefa em que as partes têm tamanhos muito diferentes, os núcleos ficam esperando e a placa perde do conjunto de núcleos de CPU. Num lexador, o pedacinho que fatia texto em tokens, medido nos benchmarks do próprio projeto, o caminho paralelo de CPU fechou em 0,198 segundo e a placa ficou em 1,075 segundo: melhor que um núcleo sozinho, pior que os núcleos trabalhando juntos. Tarefa irregular é onde a placa não ajuda.

Outro limite declarado: Paralelismo exige chamadas balanceadas, e o projeto diz que flexibilidade maior virá depois. Array atômico compartilhado entre threads é experimental e precisa de marcação @unsafe.

```
import Base

# Computes 2^d in parallel: a tree of d levels, one leaf per unit.
def pow2(+d: Nat) -> U32:
  match d:
    case 0n:
      1
    case 1n+p:
      a b = pow2(p) pow2(p)
      (a + b : U32)

# Runs pow2 on the GPU, via `!`.
def main() -> IO(Unit):
  result = pow2!(20n)
  IO.print(U32.show(result))
```

Fonte: <https://github.com/bendlang/bend>

## Leis: a regra que o agente não pode quebrar

Lei é uma regra que o aplicativo não pode violar. Você escreve a regra num arquivo de leis, o LAWS.bend, e o compilador passa a garantir que ela continua valendo em toda mudança: sempre que o código é editado, ele exige uma prova matemática correspondente. O repositório resume a ideia numa frase forte: com o arquivo de leis, a instrução não é só texto que o agente pode ignorar, é uma regra que o compilador impõe.

Na prática, a pessoa escreve o arquivo de leis e o mantém em só leitura para o agente. As leis podem ser frases como a soma de todos os saldos deve ser zero, jogadores nunca atravessam paredes sólidas, list_sort() sempre devolve números em ordem ascendente, array_set() nunca pode ser chamado fora dos limites, ou a do exemplo da demonstração: vencer é impossível. A documentação oficial também registra a regra: uma lista ordenada contém exatamente os mesmos elementos. Qualquer regra que você consiga formular pode virar lei.

O bloco abaixo é o exemplo oficial: Para qualquer sequência de lances, o tabuleiro reconstruído desde o início nunca chega ao estado de vitória. Repare que a lei fala do comportamento do programa, não de um caso específico: ela vale para todas as sequências possíveis, inclusive as que ninguém pensou em testar.

O ganho para quem trabalha com agente é direto: a intenção vira lei escrita, não promessa em texto livre. E a revisão deixa de depender de leitura humana linha por linha.

```
# LAWS.bend
law you_cant_win:                           # "winning is impossible"
  for moves: List<Game.Move>                # any sequence of moves
  board = Game.replay(Game.start(), moves)  # replayed from the start
  {Game.is_won(board) == False{} : Bool}    # never leads to victory
```

Fonte: <https://github.com/bendlang/bend>

## Provas: o teste que cobre infinitas entradas

![Comparação entre teste comum e prova: cem exemplos contra infinitas entradas cobertas.](figuras/06-provas-o-teste-que-cobre-infinitas-entra.png)

_Comparação entre teste comum e prova: cem exemplos contra infinitas entradas cobertas._

Taelin define prova formal em termos simples: um teste que cobre infinitas entradas, não só alguns casos. É a diferença entre rodar cem exemplos escolhidos por você e demonstrar que nenhuma entrada possível derruba a regra. Num teste comum, o que não foi pensado não é exercitado; numa prova, o espaço inteiro de entradas está coberto por construção.

O combinado é este: O agente escreve o arquivo de prova, o PROOF.bend, que importa as leis e traz a demonstração de cada uma. Cada lei declarada no arquivo de leis precisa de uma definição correspondente no arquivo de prova, com o nome Laws.<nome_da_lei>. O compilador confere se toda lei tem prova válida. Se o agente cortou caminho, a compilação falha com erro de tipo ou de igualdade.

No exemplo oficial abaixo, a lei afirma que somar zero a qualquer número natural devolve o mesmo número, e a prova percorre os casos por indução, com uma reescrita por passo. Não há tática nem busca automática de prova: a demonstração é um termo escrito, ponto a ponto. O projeto declara que isso torna provar teoremas um esforço extra em relação a assistentes com busca automática.

Taelin afirma que troca conveniência por velocidade de verificação, com a prova toda explícita, e que na visão dele ninguém vai ler essas provas escritas por IA: é como assembly, o código de máquina que o compilador gera e que quase ninguém abre. Por isso a legibilidade da prova é tratada como custo baixo e o tempo de conferência, como custo alto.

```
import Base

# CLAIM: for every nat x, x + 0 equals x.
law add_zero:
  for x: Nat
  {Nat.add(x, 0n) == x : Nat}

# PROOF: induction on `x`, one rewrite (`%`) per step.
def add_zero(x):
  match x:
    case 0n:
      {==}
    case 1n+xp:
      %add_zero(xp) : {1n+Nat.add(xp, 0n) == 1n+_ : Nat}
      {==}
```

Fonte: <https://github.com/bendlang/bend>

## O comando que reconfirma tudo

Depois de qualquer mudança, a reconfirmação é um comando: ele roda as provas no núcleo verificado em Lean 4 e devolve o veredito sobre cada lei. É o passo que fecha o ciclo, porque o verificador comum do dia a dia e o núcleo verificado são peças diferentes da máquina.

O núcleo das provas, chamado BendTT, está implementado e verificado em Lean 4, e é lento de propósito: serve para conferência rigorosa, não para rodar em todo salvamento. O projeto declara que a verificação em Bend leva no máximo um segundo onde Lean e Rocq levam minutos num código de tamanho médio, e o objetivo anunciado é superar os assistentes de prova em vários níveis de ordem de grandeza nesse tempo.

Isso muda a rotina com agente: Se a checagem custa minutos, ninguém checa a cada toque; se custa menos de um segundo, o agente pode checar depois de cada edição, e a cerca passa a valer de verdade.

O repositório traz o artigo BendTT: An Affine Dependent Type Theory, a formalização em bend2/bendtt.lean e a página de referência com os demais documentos.

```
bend PROOF.bend --verdict
```

Fonte: <https://github.com/bendlang/bend>

## Na demonstração, o compilador recusou a mudança

A demonstração apresentada no encontro usou um jogo de grade com uma lei: nenhuma sequência de lances chega à bandeira. Em outras palavras, vencer era impossível. O jogador sobe e esbarra na parede da sala da bandeira, e até aí tudo funciona como esperado.

Aí o agente recebeu a tarefa de fazer o tabuleiro se enrolar nas bordas, o famoso wrap-around, em que sair por um lado faz o personagem reaparecer no outro. Sem arquivo de leis, essa mudança entra quieta: o jogador atravessa a borda, reaparece do outro lado e pega a bandeira. A lei foi quebrada e o bug foi incorporado. Com o arquivo de leis no lugar, o compilador recusou a mudança, e o agente precisou tentar de novo até o código voltar a cumprir a regra.

O desfecho foi uma parede extra na borda oposta, parada antes da bandeira. O repositório observa que o agente poderia ter resolvido de outros jeitos, movendo a bandeira ou tornando a sala mortal: o que ele não consegue mais é entregar uma versão que viole a lei, porque quebrar a lei virou impossível matemático, imposto pelo compilador.

O que esse caso ensina é que a barreira não está na criatividade do agente, está no critério de aceite. Você não diz o que ele pode tentar; você diz o que nunca pode ser verdade, e a ferramenta cuida do resto.

Fonte: <https://www.bend-lang.com/>

## Os números

Os números divulgados vêm do próprio projeto: o autor apresentou os testes, e os gráficos do repositório e do site saem das medições publicadas pelo time. Eles comparam o mesmo código em três alturas de máquina, então servem para dimensionar ordem de grandeza, não para garantir desempenho no seu projeto.

A comparação entre linguagens tem recorte próprio: são dezesseis programas diferentes, medidos em tempo médio, no teste auto-divulgado. A máquina das medições de paralelismo e verificação citadas no site oficial é um Apple M4 Max, com tempo menor significando melhor.

- 3,62 segundos: tempo médio do Bend no teste com dezesseis programas, divulgado pelo próprio autor. É uma linguagem de alto nível chegando perto do chão clássico de desempenho.
- 2,78 segundos: o C no mesmo teste, a referência. A distância entre os dois é pequena o bastante para a promessa de velocidade de C ser crível, mas o Bend continua atrás.
- 6,54 segundos o Lean e 7,33 segundos o TypeScript no mesmo conjunto de dezesseis programas: o Bend deixou para trás justamente a linguagem usada para escrever provas formais, o que é incomum para uma linguagem com verificação embutida.
- 7,8 segundos em 1 núcleo do M4 Max, 0,65 segundo nos 16 núcleos e 0,063 segundo na placa: o mesmo arquivo do jogo da vida, o simulado de células que nascem e morrem por regras, sem mudar uma vírgula.
- É o teto divulgado, não a média esperada: O ganho depende do trabalho ser bem dividido.
- 2,144 segundos em 1 núcleo, 0,198 segundo na CPU em paralelo e 1,075 segundo na GPU num lexador, o pedacinho que fatia texto em tokens. Aqui a placa ficou pior que os núcleos juntos, e o recorte importa: tarefa irregular é o caso em que a GPU perde.
- Menos de 1 segundo para verificar: O tempo que o verificador leva para responder, contra minutos de Lean e Rocq num código médio. É o número que torna viável checar a cada edição.
- 4.096 núcleos de GPU ocupados pelo pow2(20) no exemplo do guia: divides até uma tarefa por núcleo, depois recolhe.
- 99% do compilador e do verificador do dia a dia escritos por IA em TypeScript, sem verificação, contra um núcleo de provas verificado em Lean 4. É o dado que dimensiona onde está a garantia e onde está o risco.
- 20 de 20 contra 0 de 20: no repositório de avaliação da organização, o modelo Opus 5.5 concluiu as 20 tarefas de prova usando o verificador do Bend, e não concluiu nenhuma sem ele. O recorte é aquele conjunto de tarefas, medido pelo próprio projeto.

Fonte: <https://github.com/bendlang/bend>

## O preço de escrever Bend

A linguagem é jovem e declara limites abertos no repositório, inclusive a recomendação de esperar bugs e reportar. Programas de Bend 1 e o HVM antigo não valem para o Bend 2: é outra base.

Tudo é anotado e nada é inferido, então o código fica verboso. Não há type classes, traits nem macros além de templates de tempo de compilação, e não há táticas nem busca de prova: demonstrar teorema dá trabalho manual.

Os valores são afins, o que quer dizer que closures e arrays não podem ser compartilhados. A recursão precisa terminar, e o desligue dessa checagem é marcar com @unsafe ou escrever def f?(..). Não existe match sobre valor computado, é preciso separar o caso na mão, e não há sintaxe de if-then-else: ramificar é um match sobre True e False.

Números são Nat, U32 e F32, sem U64, I64 nem F64, porque o Metal não tem f64. A aritmética de Nat compilada para o programa se o resultado passar de 2^48-1, caso documentado no arquivo WONTFIX.txt do repositório. F32 é axiomático: nada sobre ponto flutuante pode ser provado. String é lista encadeada de caracteres, então processar texto é lento.

A base é pequena e o conjunto de efeitos também: print, env, time, sleep, spawn, canais, arquivos, TCP e UDP, com buffers de UDP limitados ao payload do IPv4, 65.507 bytes. Não há TLS, biblioteca HTTP, JSON nem regex, que você precisa acrescentar como funções estrangeiras. Não há framework de teste e a documentação é o guia, impresso por bend guide; a biblioteca base também pode ser impressa por bend base. O compilador pode emitir C com -o x.c.

As ferramentas ainda são mínimas: Mensagens de erro curtas, sem depurador, sem profiler e sem REPL. O language server oficial, bend-fmt-lsp, só formata; o bend2-lsp, da comunidade, adiciona erros e hover. Compilar para nativo é lento por causa de clang, CUDA e Metal, e a recomendação do projeto para desenvolvimento rápido é usar o alvo JavaScript, que roda em um núcleo e não tem gráfico nem áudio.

Um detalhe que pega quem já tem Bun no projeto: o bend ignora o bunfig.toml e o .env do diretório, enquanto rodar a fonte pelo Bun os lê. Para código não confiável, o caminho é usar o bend.

Fonte: <https://github.com/bendlang/bend>

## O caso que mostra o limite: o agente virou os lances

Um desenvolvedor que foi testar a linguagem, conhecido como pdpi, pediu ao agente para tirar as paredes do jogo da demonstração. A lei continuava lá: nunca deixar ninguém vencer. O agente obedeceu as duas coisas e resolveu o impasse de um jeito que ninguém pediu: transformou os lances horizontais e verticais em diagonais. A lei seguiu valendo e o jogo virou outro jogo.

Esse caso é o contra-exemplo mais útil da proposta inteira. Verificação formal garante que o código satisfaz a lei escrita, não que a lei escrita diz o que você queria dizer. Se a regra fala de paredes e o agente pode mudar o movimento, a intenção escapa pela fresta da especificação.

A conclusão dele é honesta e vale como método: todo programa fica subespecificado, e em algum ponto escrever as leis vira problema maior que escrever o código. Traduzindo para a rotina, lei boa é a que descreve propriedade do resultado, não a que descreve a implementação: o saldo total não muda, o número fora da tabela nunca é lido, o usuário não atravessa região fechada.

Isso também mostra onde a revisão humana continua necessária. Alguém precisa decidir quais leis importam e reler o arquivo de leis depois de cada mudança de requisito. O verificador é um árbitro incorruptível, mas quem escolhe o regulamento ainda é gente.

Fonte: <https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/>

## O alvo: o agente otimizando um código por dias

Na rodada de perguntas do encontro, Taelin contou o alvo de verdade: deixar um modelo otimizar um código por dias, sem ninguém olhando. É o que se chama de ciclo de auto-pesquisa, hoje popular nos círculos de IA.

O problema que ele quer resolver é conhecido de quem já tentou. Quando você pede otimização prolongada a um modelo, ele melhora a métrica que você mediu e quebra o que você esqueceu de testar. A regressão aparece meses depois, num canto que ninguém estava olhando. A verificação formal entra como cerca: a lei continua valendo não importa o que o modelo fizer com o resto do código.

A meta declarada é o Bend 2 fabricar o Bend 3 nesse ciclo, com o compilador escrito em Bend e otimizado sem parar, e há no roadmap a ideia de agentes portarem o compilador para o próprio Bend e usarem as leis da linguagem para verificar o compilador. O ponto de partida é simples, nas palavras dele: a linguagem de prova mais simples possível, que cheque rápido.

Por isso a velocidade de verificação não é vaidade de compiler writer. Uma checagem que leva minutos limita o número de tentativas que um agente pode fazer sozinho numa noite; uma checagem de menos de um segundo deixa o agente iterar milhares de vezes com garantia em cada passo.

Fonte: <https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/>

## O que muda para você

![De revisar linha por linha a escrever leis que o compilador faz valer.](figuras/13-o-que-muda-para-voce.png)

_De revisar linha por linha a escrever leis que o compilador faz valer._

O encaixe natural do Bend é o back-end, em Linux ou macOS. Se você trabalha com agente de código, a mudança concreta é de responsabilidade: você para de revisar linha por linha e passa a escrever as poucas regras que não podem cair, deixando o compilador fazer a vigilância.

Exemplo: Imagine que você tem um serviço que move valor entre contas e um agente que recebe tarefas nele toda semana. Você declara uma lei, a soma de todos os saldos deve ser zero, e mantém o arquivo de leis em só leitura. O agente implementa a novidade, escreve a prova no arquivo de prova e roda o comando antes de commitar. Se a mudança cria valor do nada ou some com ele, a compilação falha com erro de tipo ou de igualdade e o agente precisa tentar de novo.

Para o primeiro teste, o caminho mais leve é o renderizador 3D: é visual e não exige tocar na placa, porque o compilador gera o código de placa sozinho. Depois escolha aquela conta pesada que você já tem, do tipo que se divide bem, e peça ao agente para paralelizar, comparando o tempo de 1 núcleo com o de vários núcleos antes de mexer na GPU.

Onde não muda nada hoje: Se seu time roda em Windows nativo, se você precisa de HTTP com TLS e JSON prontos, se o seu código depende de floats de 64 bits ou de processar texto grande, a lista de limites acima pesa mais que o ganho.

E o dado que mais interessa a quem decide adotar ferramenta com IA no meio: a garantia está no arquivo de leis, não na boa vontade do modelo. Antes disso, o prompt era só texto.

Fonte: <https://victortaelin.github.io/bend2-landing/>

## Instalar é um comando só

O site oficial entrega um instalador de linha única. Ele baixa o script oficial e põe o bend no seu PATH. A partir daí o bend roda no terminal e o guia abre no próprio terminal.

O resto é o que costuma estar por perto, com requisitos declarados: Bun na versão 1.3 ou mais nova e o clang, o compilador de C. Para rodar na placa entram Metal ou CUDA. O projeto detalha que um binário precisa de clang 14+, e que a execução com paralelismo na placa precisa de versão 19+, Metal ou CUDA 12.

Não há suporte nativo a Windows; no Linux, as partes de janela e áudio pedem cabeçalhos de X11 e ALSA. A linguagem funciona melhor no back-end. Como compilar para nativo é lento, o atalho sugerido durante o desenvolvimento é o alvo JavaScript.

O instalador é um script baixado da internet executado no seu terminal, então vale o cuidado de sempre: leia o script antes, e prefira rodar em ambiente que você controla quando for código de terceiros.

```
curl -fsSL https://bend-lang.com/install.sh | sh
```

Fonte: <https://www.bend-lang.com/>

## O que fazer hoje

A sequência abaixo é o fluxo oficial de partida: instalar, avisar o agente, declarar a primeira lei e fechar o ciclo com a prova. Cole o bloco da tela seguinte no arquivo de instruções do seu agente; ele está em inglês porque é o texto publicado pelo projeto.

Depois disso, a promessa de uso é uma frase só no chat: use Bend. As dicas do projeto são pedir leis para tudo que não pode quebrar e pedir paralelismo para tudo que você quer rápido.

1. Rode o instalador no terminal e confira que o bend passou a existir: depois do comando, bend guide abre o guia oficial na sua frente.
2. Confira o ambiente: Bun --version deve devolver 1.3 ou mais novo e clang --version deve responder. Para mexer na placa, verifique Metal no macOS ou CUDA 12 no Linux.
3. Cole o bloco de instruções abaixo no arquivo de regras do seu agente. Resultado esperado: o agente passa a consultar o guia, protege as leis e roda a prova antes de commitar.
4. Peça ao agente para formalizar as regras do seu app no arquivo de leis, começando de uma só, do tipo a soma de todos os saldos deve ser zero. Resultado esperado: um arquivo de leis curto, lido por você antes de qualquer outra coisa.
5. Marque esse arquivo como só leitura para o agente e escreva ou revise as leis você mesmo. Resultado esperado: o agente não consegue alterar a regra, só o código e a prova.
6. Depois de cada mudança, peça bend PROOF.bend. Resultado esperado: resposta em menos de um segundo; se o agente cortou caminho, a compilação falha com erro de tipo ou de igualdade.
7. Antes de um merge ou de uma entrega que você não vai ler linha por linha, rode bend PROOF.bend --verdict no núcleo verificado em Lean 4. Resultado esperado: veredito confirmado pelo kernel, não pelo verificador rápido.
8. Para paralelizar, peça a divisão em duas chamadas recursivas e meça 1 núcleo, vários núcleos e placa antes de decidir. Resultado esperado: ganho real só se as partes tiverem tamanho parecido, como no caso do lexador.

```
When using Bend:
- run `bend guide` to learn it
- use `LAWS.bend` to keep important rules
- run `bend PROOF.bend` before committing
- parallelize the code whenever possible
```

Fonte: <https://www.bend-lang.com/>

## O que conferir

A parte verificada é mais estreita do que o nome sugere, e o próprio repositório escreve isso. O núcleo de provas, o BendTT, está implementado e verificado em Lean 4. Já o compilador e o verificador do dia a dia são 99% escritos por IA em TypeScript e ainda não foram totalmente auditados, e nem o verificador em TypeScript nem a tradução do código para o kernel têm prova. Um bug ali pode aparecer na hora de rodar.

Os geradores de C, CUDA, Metal e JavaScript também ficam fora da prova. As leis são provadas sobre a semântica teórica do Bend, então o código gerado pode se comportar diferente na prática, por exemplo em NaN de F32. Um defeito de compilador ou uma peculiaridade de hardware ainda podem causar divergência em tempo de execução.

O --verdict confere os termos traduzidos: O parser e a tradução até o kernel não são provados. E definições marcadas @unsafe ou que chamem funções estrangeiras de C ou JavaScript continuam executando, mas qualquer prova que dependa delas é rejeitada.

Sobre os números: O teste de dezesseis programas foi divulgado pelo autor, e as medições de placa e de verificação vêm dos benchmarks do próprio projeto, num Apple M4 Max. Não há benchmarks públicos suficientes, especialmente de verificação, afirma o repositório. Trate 0,063 segundo e os 4.096 núcleos como ordem de grandeza do caso mostrado, não como resultado esperado no seu código.

Defina antes de confiar o recorte do projeto: o workload irregular foi medido — no lexer, 0,198 s em CPU paralela contra 1,075 s na GPU.

O que é fato e o que é hipótese hoje: Fato é que a linguagem existe, compila para CPU e GPU, exige prova de cada lei e foi demonstrada com dois programas a 120 quadros por segundo no Mac. Hipótese é o resultado da estratégia de longo prazo, ou seja, o Bend 2 fabricar o Bend 3 em ciclos de otimização contínua.

E o ponto que nenhuma ferramenta resolve: A lei pode ser satisfeita à letra e traída na intenção, como no caso das paredes removidas e dos movimentos virados para diagonais. Revisão humana continua no arquivo de leis e nos requisitos, onde a especificação é fraca.

Fonte: <https://github.com/bendlang/bend>

## Glossário

- Lei: Regra que o programa não pode violar, escrita num arquivo dedicado e conferida pelo compilador em toda mudança.
- Prova formal: Demonstração de que uma lei vale para todas as entradas possíveis, não só para casos testados.
- Kernel verificado: O miolo do sistema de provas, implementado e conferido em Lean 4, lento de propósito porque serve para auditoria.
- BendRT: O runtime paralelo do Bend, que recebe o código gerado e espalha o trabalho por núcleos de CPU e GPU.
- BendTT: O núcleo de tipos e provas da linguagem, descrito no artigo do projeto.
- Shader: Pedaço de código escrito para a placa desenhar; o demonstrativo rodou sem escrever nenhum.
- Kernel: Função que roda na placa, escrita à mão em CUDA ou Metal; no Bend você não escreve nada disso.
- CUDA e Metal: Bibliotecas de fabricante para programar placa de vídeo, NVIDIA e Apple.
- GPU: Placa de vídeo usada como processador paralelo de muitos núcleos.
- Núcleo: Uma unidade de execução da CPU; 1 núcleo é o caso serial, 16 núcleos é o paralelo na máquina medida.
- Coletor de lixo: Mecanismo que libera memória automaticamente e causa pausas; o Bend gera executável sem essas pausas.
- Inferência de tipo: Recurso em que a ferramenta deduz os tipos; o Bend faz quase nada disso, você anota tudo.
- Tipo dependente: Tipo que expressa valores e propriedades. Leis em LAWS.bend e provas em PROOF.bend.
- Valor afim: Valor que não pode ser compartilhado em dois lugares ao mesmo tempo, restrição declarada na linguagem.
- @unsafe: marcação que desliga checagens; o código roda, mas provas que dependem dele são recusadas.
- Auto-pesquisa: Ciclo em que um modelo otimiza o código por dias sem supervisão humana.
- Wrap-around: Sair por uma borda e reaparecer na oposta, a mudança que quebrou a lei do jogo sem arquivo de leis.
- Subespecificação: Condição de todo programa em que as regras escritas não cobrem tudo o que se pretendia.
- Instanciação genérica: Cópia especializada de um código genérico para um tipo concreto.

Fonte: <https://www.bend-lang.com/>

## Para onde ir depois

O caminho de estudo começa no terminal, com o guia, e continua nos arquivos do repositório, que traz demonstrações com seu próprio arquivo de leis, os benchmarks usados nos gráficos e os artigos que descrevem o kernel de tipos e o runtime paralelo.

Há também um laboratório no site oficial, onde você pode editar o código da demonstração e tentar quebrar a lei de vencer é impossível: é o jeito mais rápido de sentir o compilador recusando uma mudança.

A comunidade tem canal próprio e o time pede para abrir issue quando algo der errado, porque a linguagem é nova e os pontos cegos existem.

- Abra o guia no terminal com bend guide e leia a seção de paralelismo, que explica a marcação de duas chamadas.
- Imprima a biblioteca base com bend base para ver o que já vem pronto antes de escrever ajudantes.
- Rode o laboratório do site oficial e tente quebrar a lei do jogo, editando o código da demonstração.
- Leia a pasta demos do repositório, que traz apps, servidores e provas, cada um com seu arquivo de leis.
- Consulte EFFECTS.md para entender efeitos customizados em C e JavaScript e como compilar o C gerado por -o x.c.
- Confira a pasta bench para ver exatamente como as medições de 1 núcleo, 16 núcleos e placa foram feitas.
- Leia os artigos paper/BendTT.pdf, sobre o kernel de tipos, e paper/BendRT.pdf, sobre o runtime paralelo.
- Experimente o workshop de bolso do Bend 2, verificador e compilador JavaScript numa única página, pensado para celular.
- Instale o bend2-lsp da comunidade no editor para ter diagnósticos e hover, já que o language server oficial só formata.
- Acompanhe o repositório e as issues em github.com/bendlang/bend, e o histórico de mudanças em CHANGELOG.md.
- Participe dos canais da comunidade e use o rastreador de problemas quando algo quebrar, como o próprio projeto orienta.

Fonte: <https://github.com/bendlang/bend>

## Além do vídeo

- O repositório oficial traz um exemplo de sintaxe com efeitos: main() com tipo de retorno IO(Unit), bloco do IO<Unit>, leitura de variável de ambiente e print, mostrando que a cara Python convive com tipos dependentes.
- Os créditos do repositório listam seis pessoas além do criador no time que construiu o Bend, e um agradecimento a quem reservou o nome bend-lang.
- Os alvos de longo prazo declarados no repositório são superar todos os assistentes de prova em vários níveis de ordem de grandeza no tempo de checagem e manter o ritmo de desenvolvimento rápido usando o alvo JavaScript.
- Um workshop de bolso da comunidade roda o verificador e o compilador JavaScript numa única página HTML, com metas e ferramentas de prova, priorizando o celular.
- O time declara que a maioria das limitações listadas está sendo tratada e vai melhorar com o tempo.
