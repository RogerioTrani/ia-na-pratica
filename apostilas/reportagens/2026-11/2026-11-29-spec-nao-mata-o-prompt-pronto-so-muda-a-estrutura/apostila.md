# SPEC não mata o prompt pronto, só muda a estrutura

_2026-11-29 · reportagem_

Esta apostila explica o que a especificação, a SPEC, muda na forma de pedir trabalho à inteligência artificial e por que ela não elimina os prompts prontos. Uma SPEC é um prompt bem estruturado, que a IA e a pessoa conseguem ler e validar juntas. Você vai entender como a organização das informações funciona, por que um documento de referência ajuda a IA a não se perder durante o desenvolvimento e quais são os limites dessa evidência. Ao final, saberá escrever uma tarefa como especificação e conferir o resultado contra ela, sem deixar de usar os prompts que já funcionam para você.

## O contexto

Entre quem usa IA para programar, circula a ideia de que a SPEC, ou especificação, veio para acabar com os prompts prontos. Prompt pronto é um texto escrito de antemão e guardado para ser reutilizado sempre que uma tarefa parecida aparece. Quem mantém uma biblioteca desses textos costuma ouvir que a especificação seria a substituta natural.

Essa leitura mistura duas coisas: a técnica de organizar um projeto com práticas de engenharia de software e a forma do texto que se entrega à IA. Engenharia de software é o conjunto de práticas para planejar, construir e manter software. Adotar essas práticas pode mudar a estrutura do pedido, mas o pedido continua sendo um texto enviado à IA.

## A especificação é um prompt bem construído

Uma especificação é um documento que descreve o que deve ser construído, com as regras do projeto e o resultado esperado. Quando ela é entregue à IA, funciona como um prompt, porque é uma instrução que a IA lê e segue. A diferença está no grau de organização. Um prompt solto costuma reunir os pedidos numa mensagem só, enquanto a especificação separa essas informações em partes que podem ser conferidas uma a uma.

O texto tem dois leitores. A inteligência artificial lê a especificação para saber o que fazer, e a pessoa lê o mesmo texto para validar o resultado. Por isso ele precisa ser claro para os dois. Quando a pessoa e a IA entendem o mesmo texto, fica mais fácil discutir se o que foi feito está certo.

## O que muda: a forma de organizar as informações

![Regras espalhadas em várias mensagens, contra regras reunidas na seção de regras.](figuras/03-o-que-muda-a-forma-de-organizar-as-infor.png)

_Regras espalhadas em várias mensagens, contra regras reunidas na seção de regras._

O conteúdo do pedido pode ser o mesmo de sempre. O que muda é a forma como as informações são organizadas. Na especificação, as regras do que deve ser construído ficam escritas em um só lugar, e não espalhadas entre várias mensagens.

Imagine que você pede a uma IA um sistema de cadastro de clientes. Num prompt solto, uma regra importante pode aparecer só na terceira mensagem, depois de a IA já ter criado outra parte do sistema. Numa especificação, essa regra fica na seção de regras, e a IA volta a ela sempre que mexer no cadastro.

## A especificação como âncora

O autor chama a especificação de âncora: um documento de referência ao qual a IA pode voltar durante todo o desenvolvimento para conferir se o que está sendo construído é o que deveria ser construído.

Sem esse documento, a IA depende do histórico de conversa e de uma sequência de prompts para entender o que precisa fazer. Histórico de conversa é o registro das mensagens trocadas numa sessão. Conforme a sessão cresce, instruções antigas ficam para trás e podem ser esquecidas. Com a especificação, a referência não depende da ordem em que as mensagens foram enviadas. A ideia é que isso reduz bastante a chance de a IA se perder durante o desenvolvimento.

## O teste com alunos

O autor relata um teste feito com os próprios alunos, em cerca de quatro turmas da área de agentes inteligentes com desenvolvimento de software. Cada turma construiu exatamente o mesmo software, usando as mesmas especificações.

Segundo o relato, o resultado ficou muito próximo entre as turmas. O ganho, porém, depende de como a especificação foi estruturada, porque é a estrutura que faz diferença.

## Como funciona na prática

![Entrega, conferência e retorno ao documento quando a IA se afasta do combinado.](figuras/06-como-funciona-na-pratica.png)

_Entrega, conferência e retorno ao documento quando a IA se afasta do combinado._

Imagine que você quer criar uma pequena ferramenta com ajuda de IA. Você escreve a especificação com o que a ferramenta deve fazer, as regras e o resultado esperado. Quando a IA entrega a primeira parte, você confere se ela segue a especificação e aponta o trecho que saiu do combinado.

Mais adiante, quando a IA se afasta do combinado, ela volta ao documento em vez de depender apenas do que foi dito antes na conversa. A referência escrita fica disponível para as duas partes ao longo de todo o trabalho.

## O ganho: a IA e a pessoa validam juntas

![A especificação é a referência comum para a IA e para a pessoa validarem o resultado.](figuras/07-o-ganho-a-ia-e-a-pessoa-validam-juntas.png)

_A especificação é a referência comum para a IA e para a pessoa validarem o resultado._

Com a especificação escrita, a IA e a pessoa olham o mesmo texto para validar o resultado. Fica mais fácil apontar o que saiu do combinado antes de seguir para a próxima etapa, porque a referência é a mesma para os dois.

Quem já usa prompts prontos ganha principalmente nesse ponto. Os prompts continuam úteis, e a especificação organiza melhor o que a tarefa exige, sem apagar o que já funciona.

## O que ainda não se sabe

- O teste com alunos é informal e foi conduzido pelo próprio autor. Trate o resultado como indício, e não como uma comparação controlada.
- A descrição do resultado é qualitativa: as turmas ficaram muito próximas, sem medida de qualidade ou de tempo. Não dá para saber a diferença exata entre elas.
- O ganho depende da estrutura da especificação. Um texto mal organizado não cria a âncora descrita nesta apostila.
- A redução na chance de a IA se perder é uma expectativa do método, e não uma medição feita aqui. Confira o resultado a cada etapa.
- A validação continua sendo feita por uma pessoa que confere o resultado contra o texto da especificação.

## O que você pode fazer

1. Escolha uma tarefa que você já pediria com um prompt pronto. Resultado esperado: você tem uma tarefa concreta para testar.
2. Escreva a tarefa como especificação, separando o que deve ser construído, as regras e o resultado esperado. Resultado esperado: o texto tem o mesmo sentido para a IA e para você.
3. Entregue a especificação à IA e peça que ela siga esse texto. Resultado esperado: a IA começa o trabalho a partir de uma referência escrita.
4. Confira cada etapa contra a especificação e aponte o que saiu do combinado antes de seguir. Resultado esperado: os desvios aparecem cedo, antes da próxima etapa.

## Glossário

- Especificação (SPEC): documento que descreve o que deve ser construído, com as regras e o resultado esperado.
- Prompt: texto de instrução que você envia à IA.
- Prompt pronto: prompt escrito de antemão e guardado para reutilizar em tarefas parecidas.
- Engenharia de software: conjunto de práticas para planejar, construir e manter software.
- Âncora: documento de referência fixo ao qual a IA volta durante o desenvolvimento.
- Histórico de conversa: registro das mensagens trocadas numa sessão com a IA.
- Validação: conferência de que o resultado segue o que foi combinado no texto.

## Para onde ir depois

- Experimente escrever uma tarefa real como especificação e compare o resultado com o que você obteria com o prompt de sempre.
- Continue usando os prompts prontos que já funcionam para você.
- Volte à especificação sempre que a IA perder o fio do desenvolvimento, para verificar o que deveria ser construído.
