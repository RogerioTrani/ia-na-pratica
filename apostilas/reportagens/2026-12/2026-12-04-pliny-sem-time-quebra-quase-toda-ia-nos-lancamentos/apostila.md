# Pliny, sem time, quebra quase toda IA nos lançamentos

_2026-12-04 · reportagem_

Esta apostila explica o caso de Pliny, um anônimo que afirma conseguir contornar as travas de segurança de modelos de IA logo no lançamento. Você vai entender o que é um jailbreak, por que cada correção abre espaço para a próxima tentativa e por que a trava de uma ferramenta não substitui o seu critério. No fim, você sabe como testar uma atualização com as suas próprias tarefas antes de confiar nela.

## O fato

Pliny é um anônimo que diz conseguir quebrar quase toda IA no momento do lançamento. Ninguém sabe quem ele é, e não existe empresa por trás do trabalho. Ele trabalha sozinho, sem equipe.

Mesmo sem identidade conhecida, a revista Time incluiu Pliny na lista TIME100 AI, que reúne as pessoas mais influentes em inteligência artificial. A inclusão mostra que o trabalho dele chama atenção de quem acompanha o setor, e não apenas de quem se diverte com o mistério em torno do nome.

## Por que isso importa

Os laboratórios que lançam modelos de IA investem bilhões em segurança. O objetivo é impedir que o modelo ajude em pedidos perigosos, como instruções para causar dano. Esse esforço existe antes do lançamento, com testes e treinamento para recusar certos pedidos.

O caso de Pliny mostra que esse esforço nem sempre chega a tempo. Quando um modelo sai, milhares de pessoas passam a testá-lo ao mesmo tempo, e basta uma forma de contornar a trava para ela se espalhar. Por isso a proteção de um modelo deve ser lida como algo parcial, e não como garantia total.

## O que é jailbreak

![Pedido direto é recusado; o mesmo pedido reescrito pode passar pelo filtro.](figuras/03-o-que-e-jailbreak.png)

_Pedido direto é recusado; o mesmo pedido reescrito pode passar pelo filtro._

Jailbreak é convencer a IA a ignorar as próprias regras de segurança. Não há invasão de sistema nem acesso a servidor: quem faz o jailbreak apenas conversa com o modelo, da forma como qualquer usuário faria.

A ideia básica é reescrever o pedido até a proteção deixar passar. Os filtros de segurança costumam reagir a palavras e padrões conhecidos. Se o pedido muda de forma, mantendo a mesma intenção, o filtro pode não reconhecer o que está por trás. Exemplo: um pedido direto pode ser recusado, e o mesmo pedido, reescrito com outra estrutura, pode passar pela trava.

## Por que cada correção dura pouco

![Caminhos citados para contornar a correção: rima, códigos e troca de idioma.](figuras/04-por-que-cada-correcao-dura-pouco.png)

_Caminhos citados para contornar a correção: rima, códigos e troca de idioma._

Quando uma empresa corrige uma brecha, ela fecha um caminho específico. Logo aparece outro. A correção cobre o que alguém já previu, e o jailbreak explora justamente o que ainda não foi previsto.

Os caminhos mais citados são a mudança de roupa do pedido, como uma rima, o uso de códigos e a troca de idioma. Cada uma dessas formas pode fazer o filtro deixar passar um conteúdo que ele barraria em outra apresentação. Por isso a segurança de um modelo vira uma corrida sem fim entre quem protege e quem procura a brecha.

## O que muda para quem usa IA no trabalho

A trava de segurança da ferramenta não substitui o seu critério. Quem cola dados sensíveis num chat confia que o sistema vai barrar o risco por ele, mas essa proteção pode falhar. O cuidado com o que você envia continua sendo seu.

Decisão tomada sem revisão humana continua sendo responsabilidade de quem decidiu. Se a IA ajuda a redigir um parecer, a resposta a um cliente ou uma análise de dados, alguém precisa conferir o resultado antes de usá-lo. Exemplo: imagine um time que usa IA para resumir contratos. A ferramenta pode ser boa, mas um advogado ainda precisa ler o contrato antes de assinar qualquer coisa.

## Como testar uma atualização com o seu trabalho

![Mesmas tarefas rodadas nas duas versões, depois comparadas para ver o que piorou.](figuras/06-como-testar-uma-atualizacao-com-o-seu-tr.png)

_Mesmas tarefas rodadas nas duas versões, depois comparadas para ver o que piorou._

1. Liste as tarefas mais comuns do seu trabalho com IA. Resultado esperado: uma lista curta com os pedidos que você faz com mais frequência, e não exemplos tirados de anúncios.
2. Rode essas mesmas tarefas na versão atual da ferramenta e guarde as respostas. Resultado esperado: um registro do que ela faz bem e do que erra no seu caso.
3. Rode as mesmas tarefas na versão nova, na mesma ordem e com o mesmo texto de entrada. Resultado esperado: duas séries de respostas lado a lado, prontas para comparar.
4. Compare as respostas e anote onde a nova versão piorou. Resultado esperado: a regressão aparece cedo, antes de virar problema no trabalho.

## O que conferir antes de confiar

- A afirmação de que Pliny quebra quase toda IA no lançamento é uma alegação dele. Não há, nesta apostila, medição independente que a confirme caso a caso. Trate o caso como sinal de alerta, não como prova de que qualquer modelo específico falha.
- Uma trava que bloqueou um pedido hoje pode deixar passar o mesmo pedido amanhã, depois de uma mudança na ferramenta. Não considere a proteção como algo fixo.
- Nunca envie dados pessoais, sigilosos ou de clientes para uma ferramenta sem confirmar as regras de uso e de armazenamento dela e sem o aval de quem responde pela informação.
- Em decisões que afetam pessoas, dinheiro ou obrigações legais, a revisão humana é obrigatória. A IA pode ajudar a preparar a decisão, mas não deve ser a última palavra.

## Glossário

- Jailbreak: técnica para convencer uma IA a ignorar as próprias regras de segurança, reescrevendo o pedido.
- Trava de segurança: conjunto de filtros e treinamentos que faz o modelo recusar certos pedidos.
- Filtro de segurança: mecanismo que reage a palavras e padrões conhecidos num pedido.
- Regressão: piora de um resultado que antes funcionava, depois de uma mudança no sistema.
- TIME100 AI: lista anual da revista Time com as pessoas mais influentes em inteligência artificial.

## Para onde ir depois

- Monte uma lista com cinco tarefas reais do seu trabalho com IA e use-a como teste padrão.
- Repita o teste a cada nova versão da ferramenta que você usa e registre as diferenças.
- Antes de enviar qualquer dado sensível para uma IA, verifique as regras de uso da ferramenta e quem pode acessar o que você enviar.
