# Bend: paraleliza sem threads, locks nem kernels em 4.096 núcleos

_2026-12-04 · noticia_

A Bend é uma linguagem de programação nova que promete rodar rápido, provar correção automaticamente e paralelizar código sem você escrever threads nem locks. Nesta apostila você entende como a Bend divide uma chamada em milhares de núcleos de GPU, por que usa leis e provas matemáticas para bloquear erros de IA, quais são os números reais por trás das promessas de velocidade e onde a linguagem ainda exige cuidado, incluindo a limitação de não funcionar no Windows.

## Bend: uma linguagem nova para código gerado por IA

A Bend é apresentada como a linguagem para a economia depois da AGI, na qual humanos deixariam de escrever e ler código, mas ainda precisariam de uma linguagem sem ambiguidade para comunicar intenções às IAs que constroem o mundo ao redor. A proposta central tem três pilares: leis, que tornam as intenções mais precisas do que a linguagem natural; provas, que verificam mecanicamente se a IA implementou corretamente o que foi pedido; e um compilador rápido, capaz de rodar o código no pico de desempenho da máquina.

A Bend é uma linguagem específica: “Isso é Bend, e nada mais.” Ela não é uma ferramenta genérica nem um framework. É um sistema completo em torno de três ideias — velocidade, verificação e paralelismo —, todas amarradas a um mesmo mecanismo.

Fonte: <https://github.com/bendlang/bend>

## Velocidade: o alvo é competir com C na CPU e CUDA na GPU

A promessa de velocidade da Bend tem um alvo explícito: ser tão rápida quanto C no processador, e tão rápida quanto CUDA na GPU. Esse desempenho vem de três características da linguagem (tipos fortes, pureza e linearidade), que permitem compilar executáveis rápidos. No caso do CPU, o resultado é comparável ao de código C escrito à mão em um único núcleo; no caso da GPU, o texto afirma que a linguagem fica "even faster (on 10000s cores)".

Isso importa porque velocidade não é detalhe: é a razão pela qual a Bend tenta atrair quem escreve código pesado para GPUs. Há um limite importante: compilar para nativo é lento, usando clang, CUDA ou Metal. Para desenvolvimento rápido, a recomendação do próprio produto é usar JavaScript como alvo.

Fonte: <https://github.com/bendlang/bend>

## Verificação rápida: provas em menos de um segundo

O segundo pilar da Bend é a verificação. O compilador consegue verificar provas matemáticas, algo geralmente lento, em menos de um segundo, superando vários assistentes de prova em uso de memória (OOM). A ideia é tornar a prova prática: em vez de uma etapa lenta e manual, a checagem acontece automaticamente no fluxo de trabalho.

Na prática, o usuário pede à IA para formalizar regras do aplicativo em um arquivo LAWS.bend. Depois de editar qualquer código, roda `bend PROOF.bend`. Se a alteração violar alguma lei declarada, a mudança é bloqueada até que uma prova mostre que ela não viola nada.

```
bend PROOF.bend
```

Fonte: <https://github.com/bendlang/bend>

## Paralelismo sem threads nem locks: como a divisão funciona

![O paralelismo divide o trabalho até cada um dos 4.096 núcleos de GPU receber uma tarefa.](figuras/04-paralelismo-sem-threads-nem-locks-como-a.png)

_O paralelismo divide o trabalho até cada um dos 4.096 núcleos de GPU receber uma tarefa._

O terceiro pilar é o paralelismo. A Bend elimina a necessidade de escrever threads, locks ou kernels personalizados para GPU. O mecanismo é recursivo e divide-and-conquer: uma função chama a si mesma com metade do trabalho, e a linguagem espalha essas chamadas pelos núcleos disponíveis até que cada núcleo tenha uma única tarefa. Depois, os resultados são juntados.

O exemplo é `pow2(20n)`, que calcula 2^20 dividindo o problema em metades sucessivas até chegar a uma tarefa por núcleo. No caso, são 4.096 núcleos de GPU, com um trabalho para cada um. A imagem mostra essa árvore de divisão e a recolha dos resultados no fim.

O ponto-chave é que o paralelismo só rende quando as chamadas têm tamanho equilibrado. Se uma metade do trabalho for muito maior que a outra, o ganho se perde. Há uma limitação: “O paralelismo exige chamadas equilibradas.” Flexible parallelism will be added later."

Fonte: <https://github.com/bendlang/bend>

## LAWS.bend: escrevendo leis que o programa não pode violar

![Após a edição da IA, o compilador exige prova; se ela falhar, a alteração é bloqueada.](figuras/05-laws-bend-escrevendo-leis-que-o-programa.png)

_Após a edição da IA, o compilador exige prova; se ela falhar, a alteração é bloqueada._

O arquivo LAWS.bend é onde você declara regras que a aplicação nunca deve quebrar. Exemplos incluem “o saldo total da carteira sempre fecha em zero”, “jogadores nunca atravessam paredes sólidas” e “list_sort() sempre retorna números em ordem crescente”. Essas leis são escritas em linguagem simples, mas com precisão suficiente para o compilador entender.

Quando a IA edita o código, o compilador exige uma prova matemática de que a mudança não viola nenhuma lei declarada. Se a prova falhar, a alteração é bloqueada. Isso é um mecanismo de garantia: o compilador impõe as leis, sem depender de revisão humana.

```
# LAWS.bend
law you_cant_win:
  for moves: List<Game.Move>
  board = Game.replay(Game.start(), moves)
  {Game.is_won(board) == False{} : Bool}
```

Fonte: <https://github.com/bendlang/bend>

## O caso do jogo que a lei bloqueia

![Sem a lei, o erro entra no código; com a lei, a mudança que permite vencer é bloqueada.](figuras/06-o-caso-do-jogo-que-a-lei-bloqueia.png)

_Sem a lei, o erro entra no código; com a lei, a mudança que permite vencer é bloqueada._

Um exemplo de jogo usa uma única lei: vencer é impossível. Sem LAWS.bend, quando a IA recebe o pedido "faça o tabuleiro dar a volta nas bordas", o erro entra no projeto e o jogador atravessa a parede e pega a bandeira — as leis são violadas e o erro é "merged" (juntado ao código).

Com LAWS.bend, o compilador exige prova de que a mudança não permite vitória. Como a lei diz que vencer é impossível, a alteração é bloqueada até a IA reformular — por exemplo, adicionando uma parede na borda distante. Há um limite importante: a prova impede o erro, mas não escolhe o conserto certo. A IA precisa tentar novamente até encontrar algo que passe pela verificação.

Fonte: <https://github.com/bendlang/bend>

## Limites reais da Bend: o que ainda não funciona

A Bend é nova e jovem, com uma lista extensa de limitações. Entre elas estão a ausência de suporte para Windows (funciona via WSL), a inexistência de tipos como U64 ou F64, strings implementadas como listas encadeadas que tornam processamento de texto lento, e a falta de TLS, biblioteca HTTP, JSON ou regex.

Há também limitações estruturais: um único GPU por programa, um único event loop, um único arquivo C por programa (sem compilação separada nem builds incrementais), e paralelismo que exige chamadas equilibradas — com paralelismo flexível previsto para o futuro. O compilador é 99% escrito por IA e ainda não foi totalmente auditado; o verificador (`--verdict`) usa um núcleo provado, mas o parser e a tradução para o kernel não são provados.

Fonte: <https://github.com/bendlang/bend>

## Como instalar e usar no dia a dia

Primeiro, instala-se o compilador com um comando que baixa o script oficial do site da Bend. Depois, instrui-se a IA a usar a linguagem adicionando orientações ao arquivo AGENTS.md do projeto. Por fim, basta dizer "use Bend" para ativar o modo de programação assistida.

Vale notar uma particularidade: a ferramenta `bend` ignora arquivos `bunfig.toml` e `.env` de um projeto. Isso significa que, ao usar `bend`, você está fora do controle desses arquivos de configuração — útil para checar código não confiável, mas algo a considerar em ambientes sensíveis.

```
curl -fsSL https://bend-lang.com/install.sh | sh
```

Fonte: <https://github.com/bendlang/bend>

## Exemplo completo: calculando potências em paralelo na GPU

A função `pow2` recebe um número natural e retorna um U32. Para calcular 2^d, ela divide o problema: se d é zero, retorna 1; caso contrário, calcula `pow2(p)` duas vezes (com p = d - 1) e soma os resultados — uma árvore de profundidade d, com uma folha por unidade.

A chamada principal usa o prefixo `!` para rodar na GPU: `result = pow2!(20n)`. O resultado é impresso. Esse exemplo mostra a ideia central: em vez de escrever threads ou kernels, você escreve a regra de divisão e deixa a linguagem distribuir o trabalho pelos núcleos disponíveis.

```
def pow2(+d: Nat) -> U32:
  match d:
    case 0n:
      1
    case 1n+p:
      a b = pow2(p) pow2(p)
      (a + b : U32)
def main() -> IO(Unit):
  result = pow2!(20n)
  IO.print(U32.show(result))
```

Fonte: <https://github.com/bendlang/bend>

## Provas: leis e definições lado a lado

Na Bend, as leis funcionam como afirmações matemáticas, e as provas são funções que demonstram essas afirmações. No exemplo, a lei diz que para todo natural x, somar zero não muda o valor: "x + 0 equals x". A prova é feita por indução sobre x, com uma reescrita (`%`) a cada passo.

Isso conecta os dois pilares de verificação da linguagem: as LAWS.bend declaram o que nunca deve acontecer, e as provas em PROOF.bend mostram que o código atual cumpre essas leis. Sem essa formalização, a confiança no código gerado por IA fica apenas na inspeção humana — que é justamente o problema que a Bend tenta resolver.

Fonte: <https://github.com/bendlang/bend>

## O que conferir antes de confiar na Bend

A Bend é nova e tem limitações documentadas. Antes de adotar a linguagem em um projeto, vale saber onde ela é frágil: o verificador (`--verdict`) não prova tudo — ele verifica os termos traduzidos, mas o parser e a tradução para o kernel não são provados. Isso significa que podem existir bugs no verificador, embora o núcleo usado seja comprovado.

Outro ponto de atenção é o paralelismo desequilibrado: se as subchamadas tiverem tamanhos muito diferentes, o ganho de velocidade desaparece. E há a questão do ambiente: sem Windows, sem suporte a F64, sem JSON ou HTTP nativo. Projetos que dependem desses recursos precisarão de adaptações ou extensões externas.

Fonte: <https://github.com/bendlang/bend>

## Glossário

- Bend: linguagem de programação nova que combina tipos dependentes, verificação por prova e execução paralela em GPU.
- LAWS.bend: arquivo onde você declara leis que o programa nunca deve violar.
- PROOF.bend: arquivo com definições que provam matematicamente que uma edição de código não viola as leis declaradas.
- Lei (law): afirmação do tipo "isso nunca pode acontecer no programa", escrita em linguagem simples mas precisa.
- Prova (proof): demonstração matemática exigida pelo compilador após cada edição, garantindo que a lei continua valendo.
- Erro merged: erro incorporado ao código sem bloqueio — o caso que LAWS.bend existe para impedir.
- Erro blocked: alteração rejeitada pelo compilador porque violaria uma lei declarada.
- Affine values: valores em que closures e arrays não podem ser compartilhados, uma restrição de tipo da linguagem.
- Target (alvo): C, Metal, CUDA e JavaScript são os alvos atuais; Lua, Luau e Python estão planejados.

## Para onde ir depois

Se o interesse for aprofundar, o caminho natural é ler o guia oficial da Bend, acessível por `bend guide` ou no arquivo GUIDE.md do repositório. Os exemplos de demos e a base (base.bend) mostram como estruturar leis, provas e paralelismo em projetos reais.

Para entender melhor o mecanismo de verificação, vale estudar os papers BendTT (sobre o tipo dependente afim) e BendRT (sobre o runtime paralelo para CPUs e GPUs). Quem quiser testar na prática pode começar instalando a linguagem e pedindo à IA que escreva uma lei simples e rode `bend PROOF.bend` após pequenas edições.

## Fora do vídeo: limitações e detalhes que não couberam

- Bend 1 e HVM (Haskell Virtual Machine) não migram para a versão 2 — são linguagens separadas.
- O JavaScript é o alvo recomendado para desenvolvimento rápido, mas roda em um único núcleo e sem gráficos ou áudio.
- Buffers UDP têm limite de 65.507 bytes, correspondente ao máximo de payload IPv4.
- Não há suporte a if-then-else: cada ramo é escrito como um match sobre True ou False.
- Strings são implementadas como listas encadeadas de caracteres, o que torna processamento de texto lento na linguagem.
- O compilador para nativo usa clang/CUDA/Metal e é lento; para iteração rápida, use JavaScript.
- A ferramenta de edição disponível só formata código; erros e hover dependem do servidor comunitário bend2-lsp.
- Não existe framework de testes nem documentação além do guia oficial.
- O compilador é 99% escrito por IA e ainda não foi totalmente auditado.
- O verificador (`--verdict`) usa um núcleo provado, mas o parser e a tradução para o kernel não são provados.
- Uma GPU por programa, um único event loop e nenhuma execução multi-máquina no momento.
- Um arquivo C por programa: sem compilação separada e sem builds incrementais.
