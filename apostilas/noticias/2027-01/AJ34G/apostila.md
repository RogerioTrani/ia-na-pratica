# Muse desenhou 12 cenas sem trocar o rosto do personagem

_2027-01-02 · noticia_

O Muse, agente de IA gratuito da Meta, foi posto à prova num teste nosso: contar uma lenda brasileira em 12 cenas, com uma skill escrita para isso e chamada História em Cenas. O personagem principal chegou à última cena com o mesmo rosto da primeira, e um objeto que ficou fora da descrição mudou de desenho no caminho. Esta apostila explica por que a coerência visual é o gargalo de quem conta história com imagem gerada, como a ficha de personagem resolve isso, o que a conferência automática verifica antes de gastar geração e onde o método falha. Você termina sabendo baixar a skill, escrever a ficha de cada personagem e objeto, rodar o script de conferência, aprovar o visual com três cenas e controlar a cota para não parar na metade.

## O fato

A Meta distribui o Muse como agente de IA pessoal gratuito, para instalar no computador. Rodamos esse agente num teste em casa com uma história nossa: 12 cenas de uma lenda da mata, sobre um caçador que atira no escuro e encontra a protetora dos bichos. O personagem principal apareceu na décima segunda cena com o mesmo rosto da primeira. A peça que segurou essa coerência foi um arquivo de instruções anexado à conversa, a skill História em Cenas, escrita do zero e publicada em código aberto, com licença MIT.

Duas coisas não funcionaram. A espingarda do caçador mudou de desenho entre a cena 3 e a cena 5, porque o objeto não entrou na ficha. E a cota gratuita se esgotou depois das imagens, de modo que o vídeo final não chegou a ser gerado.

Este texto desmonta o método peça por peça: a ficha do personagem, a conferência automática, o teste de três cenas e o caminho para repetir tudo na sua máquina, com os comandos que usamos.

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## Por que isso importa

Uma ferramenta de imagem trabalha cena por cena. Ela desenha o que está escrito no pedido daquele momento, e o pedido seguinte é outra chamada, com outra frase. Peça um homem de chapéu, e sai um homem. Peça o mesmo homem correndo, descrito de outro jeito, e aparece outro sujeito, com outro rosto, outra barba e outro chapéu. O resultado é um conjunto de ilustrações caprichadas que não contam a mesma história.

A coerência visual separa um storyboard de uma pilha de imagens soltas. Sem ela, cada troca de cena apresenta ao público um personagem novo, e a narrativa se perde no meio. A saída vem da animação clássica, onde a ficha do personagem existe antes da primeira cena: idade, corpo, rosto, barba, roupa e a cor de cada peça. Levar essa prática para o gerador de imagem custa algumas linhas de texto e resolve boa parte do problema.

O lado econômico pesa tanto quanto o estético. Cada imagem consome parte da cota gratuita. Com a ficha errada, você descobre depois de gastar o lote inteiro; com a ficha conferida antes, descobre gastando três gerações. Em conta gratuita, o custo de descobrir o erro define quantas vezes você ainda pode tentar.

## A ficha: descrever uma vez só

Ficha de personagem é um bloco de texto fixo com tudo que precisa aparecer igual em toda cena. Ela é escrita uma vez e colada palavra por palavra dentro de cada pedido. De uma cena para outra mudam apenas a ação e o enquadramento.

Repetir o texto literalmente faz parte do método, e não é preciosismo. Sinônimos abrem espaço para a ferramenta decidir sozinha: trocar camisa ocre remendada por camisa gasta de tecido grosso muda cor, tecido e desenho do remendo, e a figura deixa de ser a mesma pessoa. Quanto mais estável o texto que descreve o personagem, menos margem sobra para a ferramenta escolher detalhes por conta própria.

Lugares também recebem ficha. A mata da primeira cena precisa ser a mata da última, com o mesmo tipo de árvore, o mesmo chão e a mesma escuridão entre as copas. O teste usou dois lugares, a mata e a casa, cada um com sua descrição fixa. A regra prática é dar ficha a tudo que reaparece.

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## O que é uma skill

Skill é um manual de instruções que você entrega para a IA. A partir daí ela trabalha daquele jeito dentro da conversa: segue a ordem, usa os formatos e faz as checagens que o arquivo manda. Trata-se de texto que organiza o trabalho do agente, anexado como arquivo.

- Diferença para um prompt avulso: o prompt vale para uma resposta e é reescrito na vez seguinte, enquanto a skill fica num arquivo versionado e pode ser anexada em qualquer conversa com um agente que leia arquivos e rode Python.
- O que a História em Cenas fez no teste: recebeu uma frase de ideia e devolveu roteiro, fichas e a lista de cenas com os prompts prontos.
- Origem do pacote: O método veio de um vídeo de outro canal, e a versão publicada foi escrita do zero, incluindo o script de conferência.

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## O que a skill História em Cenas entrega

A skill transforma uma ideia de uma linha em história pronta para gerar. A saída tem quatro partes, e cada uma tem um uso diferente no fluxo.

- Roteiro para narração: O texto que será falado por cima das imagens, e que define o tamanho de cada cena.
- Ficha de personagens e de lugares: a descrição fixa que vai ser repetida em todos os pedidos.
- Cenas de 2 a 5 segundos, cada uma com seu prompt: a história cortada em unidades curtas de ação.
- Conferência automática antes de gastar geração: o script que lê o arquivo de cenas e devolve avisos de forma.

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## A conferência antes de gastar geração

Antes de qualquer imagem, um programa pequeno que vem no pacote lê a história inteira e devolve avisos. A conferência olha a forma do pedido, o ponto em que a montagem tem chance de produzir um resultado que a ferramenta não segura. A qualidade da história continua sendo decisão sua.

O script roda em Python 3, sem instalar dependência e sem acessar a internet, então o arquivo de cenas não sai da sua máquina para ser revisado. Zero avisos é uma afirmação sobre a forma: nenhuma cena longa, nenhum plano repetido, nenhum personagem sem ficha, nenhuma letra dentro da imagem. No nosso teste, o arquivo passou com 0 avisos.

- Cena longa, quando o corte passa do tempo que o método prevê para uma geração.
- Dois enquadramentos iguais em cenas seguidas, o plano repetido.
- Personagem que entra em cena sem ficha, o caso que produz um rosto diferente a cada chamada.
- Letra escrita dentro da imagem, erro comum dos geradores.
- Fato sem link de origem, aviso voltado a conteúdo informativo.

```
python scripts/confere.py exemplo/cenas.json
```

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## O teste: o caçador e a Caipora

A história escolhida é uma lenda da mata. Bento é um caçador que já levou para casa mais do que consegue carregar e quer só mais um bicho. Ele atira no escuro, e a Caipora, protetora dos animais, aparece. Para sair dali, precisa devolver o que levou.

A partir de uma frase, a skill montou o roteiro de narração, perto de 47 segundos, e cortou a história em 12 cenas, com dois lugares fixos, a mata e a casa. A conferência rodou antes de qualquer geração e devolveu 0 avisos. As fichas saíram prontas: Bento com barba grisalha, chapéu de palha rasgado, lenço vermelho e camisa ocre remendada; a Caipora com cabelo vermelho até a cintura, olhos cor de âmbar e lança de madeira.

O Muse gerou primeiro as três cenas de teste e, com elas aprovadas, as 12 cenas. O teste foi feito em casa, numa conta gratuita comum, e esse é o recorte que vale para todos os números desta apostila.

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## As três cenas antes das doze

![As três cenas do protagonista antes das doze: gerar, comparar os traços e corrigir a ficha](figuras/08-as-tres-cenas-antes-das-doze.png)

_As três cenas do protagonista antes das doze: gerar, comparar os traços e corrigir a ficha_

A skill não manda gerar tudo de uma vez. Ela pede três cenas do personagem principal e para ali.

1. Peça três cenas do protagonista: uma de longe, uma de meio corpo e uma do rosto. Resultado esperado: três imagens do mesmo personagem em três enquadramentos diferentes.
2. Coloque as três lado a lado e confira os traços da ficha. No nosso teste, a barba grisalha, o chapéu de palha rasgado, o lenço vermelho e a camisa ocre remendada se mantiveram nas 12 cenas.
3. Se algum traço mudou, corrija a ficha e gere de novo, sem pedir as cenas restantes. Nessa hora o erro custa três imagens em vez de doze.
4. Se as três bateram com a ficha, peça o lote inteiro. A nossa história saiu da noite ao amanhecer com o Bento reconhecível em todas as cenas.

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## Doze cenas, o mesmo Bento

Com o teste aprovado, pedimos o resto. Vieram as 12 cenas, da noite até o amanhecer, e o caçador é a mesma pessoa em todas: rosto, barba grisalha, chapéu de palha rasgado, lenço vermelho e camisa ocre remendada. A Caipora também se manteve, com o cabelo vermelho até a cintura, os olhos cor de âmbar e a lança de madeira.

A luz seguiu a história. As cenas em que Bento está perdido vêm em azul, e as do caminho de casa vêm em dourado. No método, a luz faz parte do texto da cena: como a descrição do ambiente se repete, a mudança de cor vem de uma escolha escrita na ficha, cena após cena.

O recorte importa. Isso aconteceu numa história de 12 cenas, com fichas longas repetidas literalmente, geradas pelo Muse em conta gratuita. Cada geração é uma chamada nova, então a ficha aumenta a chance de o resultado bater com o descrito, e o teste das três cenas existe justamente para medir essa chance antes do lote.

## Onde o teste quebrou

A espingarda de Bento muda de desenho entre a cena 3 e a cena 5. O motivo é direto: a ficha descrevia o homem e o lugar, e a arma ficou de fora. O que não está na descrição é decidido pela ferramenta a cada geração, e ela decide diferente.

A correção para o próximo lote amplia a regra: personagem, lugar e todo objeto que aparece mais de uma vez recebem ficha. Uma lança, um chapéu, um carro, um robô ou uma ferramenta de trabalho têm a mesma importância de quem os segura.

A segunda quebra foi de cota. O Muse é gratuito, com limite de uso, e a nossa cota acabou depois das imagens, então o vídeo não foi gerado. Quem planeja uma animação completa deve contar imagem e vídeo no mesmo orçamento de uso, e deixar o vídeo por último aumenta o risco de parar no meio do caminho.

Fonte: <https://ai.meta.com/muse/download/>

## O que o Muse faz no computador

A página oficial de download apresenta o Muse como agente de IA pessoal para usar no computador de mesa. A descrição lista tarefas de produtividade: organizar arquivos, preencher formulários e puxar informações de Mensagens, Calendário e Notas, sempre com a permissão do usuário. O texto da página cita instalação para macOS ou Windows.

Gerar 12 imagens de uma história foi o que pedimos no nosso teste, e é nesse uso que este texto se apoia. As tarefas de arquivo e calendário são a função anunciada pela página; as duas coisas têm donos diferentes e não devem ser confundidas ao avaliar o resultado.

Fonte: <https://ai.meta.com/muse/download/>

## Os números

Cada número do teste diz uma coisa específica, e nenhum deles vale como promessa para a sua história.

- 12 cenas: as imagens geradas para contar a história da noite ao amanhecer, com o protagonista reconhecível em todas.
- Perto de 47 segundos: É o tempo da narração, medido no texto que seria falado por cima das cenas, e não a duração de um vídeo pronto, que não chegou a ser gerado.
- 2 a 5 segundos: a faixa de duração que a skill atribui a cada cena ao cortar a história.
- 3 personagens e 2 lugares: o conjunto de fichas do teste, ou seja, quantas descrições fixas tiveram de ser escritas uma vez e repetidas em todas as cenas.
- 3 cenas antes das 12: as gerações gastas para validar o rosto, que saem antes das 12 cenas do lote.
- 0 avisos: o resultado da conferência no arquivo do teste, afirmação sobre a forma do pedido, sem juízo sobre a qualidade da história.
- Cenas 3 e 5: As duas imagens em que a espingarda aparece com desenho diferente, o traço visível que ficou fora da ficha.

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## O que muda para você

Quem conta história com imagem gerada precisa de um arquivo de referências antes de pensar em gerar. A ficha é escrita uma vez e gasta dezenas de vezes, e o custo de escrevê-la é uma fração do custo de refazer o lote.

Imagine que a sua história tem um robô numa oficina e uma chave inglesa que aparece em três cenas. Escreva a ficha do robô com os traços que não podem mudar, a ficha da oficina com o cenário e a ficha da chave, com tamanho, cor e desgaste. Gere depois uma cena de longe, uma de meio corpo e uma do robô segurando a chave, e leia as três imagens lado a lado. Só então peça as demais. Se a chave sair diferente nessa primeira fornada, a correção custa três gerações e o objeto esquecido vira mais uma linha no arquivo.

Muda também o hábito em volta da geração. Rodar a conferência antes de gerar leva segundos e coloca a revisão no ponto mais barato do processo, onde corrigir é editar texto, e não recomprar cota.

## O que fazer hoje

O caminho do download até a primeira imagem passa por três ferramentas: o navegador, a conversa com o agente e o terminal.

1. Abra a página do repositório da skill, toque em Code e depois em Download ZIP. Resultado esperado: o pacote com a skill e o script de conferência salvo no seu computador.
2. Anexe o zip numa conversa com um agente que leia arquivos e rode Python. Resultado esperado: o agente reconhece o arquivo e confirma que passou a trabalhar pelas instruções dele.
3. Escreva a sua ideia em uma frase e peça a skill. Resultado esperado: roteiro de narração, fichas e a lista de cenas em arquivo.
4. Confira o arquivo no terminal com o comando abaixo. Resultado esperado: a lista de avisos de forma; sem aviso, você pode seguir para a geração.
5. Gere três cenas do protagonista e compare cada imagem com a ficha. Resultado esperado: os mesmos traços nas três, o sinal de que o lote pode seguir.
6. Peça as cenas restantes e acompanhe a cota disponível. Resultado esperado: a história completa em imagens, com o vídeo gerado se a cota ainda alcançar.

```
python scripts/confere.py cenas.json
```

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## O prompt que liga a skill

O pedido do teste tem três partes, na ordem: a instrução para a skill entrar em ação, a ideia em uma linha e as especificações de saída, aqui 45 segundos e formato vertical.

Troque a lenda pela sua história e ajuste duração e formato ao lugar onde o seu vídeo vai ser exibido. Uma frase basta, porque a skill escreve o seu roteiro, monta as fichas e corta as cenas; o refinamento vem depois, quando você lê as fichas.

```
Use esta skill. A lenda da Caipora, 45 segundos, vertical.
```

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## O que conferir

Antes de repetir o teste, vale ter claro o que cada peça garante e o que continua sendo hipótese.

- A skill não gera imagem nem vídeo sozinha: a geração depende da ferramenta onde você usa a skill, e a cota é da ferramenta, e não do arquivo.
- A conferência pega erro de forma, e não garante que a história seja boa nem que a fonte citada esteja certa. A decisão de conteúdo é humana.
- Todo objeto que aparece mais de uma vez precisa de ficha, sob o risco de mudar de desenho entre as cenas, como a espingarda fez.
- O Muse tem limite de uso na conta gratuita, e no nosso teste a cota acabou depois das imagens.
- A instalação descrita na página de download é para macOS ou Windows, no computador de mesa.
- A conferência precisa de Python 3. O script não instala nada e não acessa a internet, então o arquivo de cenas não sai da máquina.
- A skill está sob licença MIT, que permite usar e modificar o código desde que o aviso de licença seja mantido.
- O resultado de coerência é do nosso teste, com uma história de 12 cenas e fichas repetidas literalmente. Trocando de história, o trabalho de ajustar a ficha volta a existir.

Fonte: <https://ai.meta.com/muse/download/>

## Glossário

- Agente de IA: Programa de IA que executa uma tarefa em várias etapas, em vez de responder a uma única pergunta.
- Skill: Manual de instruções anexado à conversa, que passa a orientar o trabalho do agente.
- Ficha de personagem: Descrição fixa dos traços que não podem mudar, repetida palavra por palavra em todos os pedidos.
- Prompt: O texto que você envia para pedir uma imagem, uma cena ou uma tarefa.
- Enquadramento: O corte da imagem, do plano aberto ao close no rosto. Dois enquadramentos iguais em cenas seguidas geram aviso na conferência.
- Cota: Limite de uso que o plano gratuito impõe às gerações.
- Conferência: Checagem automática de forma feita pelo script confere.py.
- ZIP: Arquivo compactado baixado na página do repositório, com a skill e os scripts.
- JSON: Formato de texto estruturado usado pelo arquivo de cenas que o script lê.
- Python 3: Versão da linguagem em que o script de conferência roda.
- Licença MIT: Autorização de uso que permite usar e modificar o código, mantendo o aviso de licença.
- Vertical: Formato de vídeo na altura da tela do celular.

## Para onde ir depois

- Escreva a ficha de um personagem seu com os campos que a ficha pede: idade, corpo, rosto, barba, roupa e cor de cada peça.
- Dê ficha ao lugar onde a história se passa e a cada objeto que reaparece em mais de uma cena.
- Corte uma ideia em cenas de 2 a 5 segundos e salve o resultado no arquivo que o script lê.
- Rode a conferência no seu arquivo e corrija os avisos antes de pedir a primeira imagem.
- Gere três cenas do protagonista e leia as imagens lado a lado, para decidir se a ficha está pronta.
- Abra o código de confere.py no repositório para ver as checagens que ele faz e adaptar à sua rotina.
- Calcule a cota da sua conta antes de pedir um lote longo e deixe o vídeo para o fim, quando a cota ainda alcançar.

Fonte: <https://github.com/RogerioTrani/historia-em-cenas>

## Além do vídeo

- A queixada entra como terceiro personagem da história, ao lado de Bento e da Caipora.
- O texto da página de download descreve o app para macOS ou Windows, direto no computador de mesa.
- No Claude Code, a skill é instalada copiando a pasta para ~/.claude/skills/historia-em-cenas.
- O repositório traz um arquivo de exemplo em exemplo/cenas.json, para ver o resultado esperado da conferência antes de escrever a própria história.
