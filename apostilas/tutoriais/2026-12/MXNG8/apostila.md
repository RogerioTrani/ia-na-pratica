# Monte uma skill no Claude Code sem escrever código

_2026-12-20 · tutorial_

Esta apostila monta a sua primeira skill no Claude Code sem escrever uma linha de código. Você escolhe uma tarefa que repete, escreve o método dela em texto simples, define por escrito quando o método entra em ação e salva tudo no caminho certo dentro do projeto. No fim, você sabe abrir o Claude Code a partir da pasta do projeto, confirmar no prompt que a skill carregou e rodar duas rodadas de teste para ver se ela assume o pedido sozinha. Você também aprende a corrigir o erro que mais derruba skill, a descrição vaga, e a distinguir o que a skill resolve do que ela não resolve.

## O que você terá no fim

No fim da leitura você terá uma skill funcionando no Claude Code: um arquivo seu, dentro do projeto, que guarda o jeito como você faz uma tarefa. Na prática, o resultado é uma tarefa que se repete toda semana saindo pronta com uma única frase, dita do jeito natural como você pediria a um colega.

Isso serve para quem usa IA no trabalho e cansou de explicar tudo de novo a cada conversa. O jeito de sempre falha por um motivo simples: a conversa começa sem memória do seu método. Cada conversa vira uma explicação nova, o esforço se repete e o resultado muda toda vez, porque depende de quanto você conseguiu detalhar naquele dia.

A skill resolve isso mudando onde o método mora. Ele deixa de viver dentro da conversa e passa a viver num lugar fixo, fora do chat. O Claude Code lê aquele arquivo quando reconhece a situação descrita nele, e aplica o método do mesmo jeito em toda rodada. Você ensina uma vez e para de explicar de novo.

## Como isso funciona

Uma skill é o seu método escrito, num arquivo, com uma etiqueta que diz quando ele deve ser usado. A etiqueta é a descrição. O corpo é o passo a passo da tarefa, em texto simples. Quando você faz um pedido, o Claude Code compara o pedido com as descrições das skills do projeto e, quando a descrição casa com o que você pediu, ele abre a skill e trabalha seguindo o método que está lá.

Por isso o trabalho todo se apoia em duas peças: um texto que descreve o método com critérios concretos e um texto curto que diz quando aquele método entra em ação. Nada de programação, nada de treinar modelo, nada de configuração complicada. Se você consegue explicar uma tarefa a um colega novo, consegue escrever uma skill.

Vale entender o deslocamento que isso representa. Dois engenheiros da Anthropic disseram, num palco, que pararam de construir agentes e começaram a construir skills. A lógica por trás disso é que o agente já sabe executar; o que faltava era o seu método, escrito em algum lugar que ele possa consultar. Quem escreve o método uma vez e o deixa guardado economiza a explicação seguinte, em cada tarefa parecida.

Fonte: <https://code.claude.com/docs/en/skills>

## O que vai dentro de uma skill

Uma skill é um arquivo Markdown de nome fixo, o SKILL.md. No topo do arquivo vêm os metadados, escritos em YAML, com dois campos: name, o nome da skill, e description, a frase que diz o que ela entrega e em que situação o Claude deve acionar a skill automaticamente. Abaixo do cabeçalho de metadados vem o corpo: as instruções do método, em texto simples.

O nome não é decorativo. Ele vem da frase curta que você escreveu para batizar a tarefa, e é esse nome que a skill carrega no cabeçalho do arquivo e que você usa quando precisa chamar a skill na mão. A descrição, por sua vez, é campo obrigatório e é por ela que o Claude Code decide chamar a skill sozinho. Descrição ruim não deixa a skill mais lenta: deixa a skill invisível.

O corpo é a parte da skill que transforma o seu conhecimento tácito em documento. Escreva as etapas na ordem, diga o que entra, o que deve sair e o que nunca pode acontecer. Se você já tem um checklist, um modelo de resposta ou um procedimento que passa para o pessoal novo, ele serve de corpo sem precisar ser reescrito do zero.

- Name: o nome da tarefa, escrito na frase curta que você usou para defini-la.
- Description: uma ou duas frases dizendo o que a skill entrega e em que situação ela entra em ação; é o gatilho da chamada automática.
- Corpo em texto simples: As etapas da tarefa na ordem, com o que entra, o que deve sair e o que não pode acontecer.

Fonte: <https://code.claude.com/docs/en/skills>

## Antes de começar

A preparação é curta porque a ferramenta faz o trabalho pesado. Você precisa do Claude Code disponível no computador, de uma pasta de projeto onde criar a estrutura de skills e de uma tarefa repetida em mente. A partir do momento em que você tem o nome da tarefa escrito, o resto é preencher.

1. Confirme que o Claude Code está instalado e roda no seu terminal, e que você tem uma pasta de projeto onde trabalhar. Resultado esperado: você abre o terminal e consegue entrar nessa pasta.
2. Escreva o nome da tarefa repetida em uma frase curta, antes de tocar em qualquer arquivo. Resultado esperado: uma linha que você reconheceria como o pedido que faz toda semana.
3. Tenha claro qual é o caminho de skills do projeto, a pasta .claude/skills, onde cada tarefa vira uma subpasta com o SKILL.md dentro. Resultado esperado: você sabe onde o arquivo precisa existir para que a ferramenta o encontre.

Fonte: <https://code.claude.com/docs/en/skills>

## Passo a passo: da tarefa à skill funcionando

Os cinco passos abaixo são a ordem que funciona. Não pule a descrição nem o teste: a escolha da tarefa define o valor da skill, a descrição define se ela será usada, e o teste define se ela é de verdade automática ou só parece.

1. Passo 1, escolher a tarefa: Escolha algo frequente, que segue mais ou menos a mesma sequência, como montar o relatório semanal ou responder um tipo de e-mail, e feche escrevendo o nome da tarefa em uma frase curta. Resultado esperado: uma tarefa repetida, nomeada em uma frase, que é o nome que a skill carrega no cabeçalho.
2. Passo 2, escrever o método: Liste as etapas na ordem, como se explicasse a um colega que acabou de chegar, dizendo o que entra, o que deve sair e o que nunca pode acontecer, em texto simples. Resultado esperado: um texto com as etapas da tarefa, em ordem, sem programação.
3. Passo 3, descrever quando a skill entra: Escreva uma ou duas frases dizendo o que ela entrega e em que situação usa, usando as palavras que você mesmo usaria ao pedir a tarefa. Resultado esperado: uma descrição curta e específica, que é o campo que dispara a chamada automática.
4. Passo 4, salvar no lugar certo: Crie uma pasta com o nome da tarefa dentro da pasta de skills do projeto e coloque nela o arquivo principal, com cabeçalho, método e descrição. Resultado esperado: o arquivo principal da skill criado dentro da pasta de skills do projeto.
5. Passo 5, pedir e comparar: Entre na pasta do projeto, rode o Claude Code a partir dela e peça a tarefa com as suas palavras do dia a dia, sem citar a skill pelo nome. Resultado esperado: uma resposta que segue as etapas e os critérios do seu método, com a skill aparecendo na tela antes da resposta.

Fonte: <https://code.claude.com/docs/en/skills>

## Onde a skill fica salva

A skill precisa ficar na pasta de skills do seu projeto, no caminho abaixo. Cada tarefa vira uma pasta com o nome dela, e dentro vai um único arquivo, de nome fixo.

O caminho não é negociável. Salvar fora da pasta de skills é o tropeço clássico: fora dela, a skill simplesmente não está lá para a ferramenta, por melhor que o método esteja escrito. Como o método passa a morar num arquivo do projeto, ele vive fora da conversa e a mesma skill pode ser reaproveitada em outro projeto.

```
.claude/skills/<nome-da-skill>/SKILL.md
```

Fonte: <https://code.claude.com/docs/en/skills>

## Abrir o Claude Code dentro do projeto

O Claude Code enxerga as skills do projeto a partir da pasta onde ele foi aberto. Por isso o teste começa entrando na pasta do projeto e rodando a ferramenta de lá, e não o contrário.

Se você abrir a ferramenta fora da pasta do projeto, a skill não aparece, mesmo existindo em disco. Nesse caso, o problema está no ponto de partida, não na skill. Entre na pasta e rode de lá.

```
cd caminho/do/projeto && claude
```

Fonte: <https://code.claude.com/docs/en/skills>

## A descrição é o que faz a skill ser chamada

A descrição é o único trecho da skill que a ferramenta lê antes de decidir se usa a skill. Ela é campo obrigatório do cabeçalho e é por ela que o Claude Code decide chamar a skill sozinho, sem você precisar invocar nada. Uma descrição boa responde a duas perguntas: o que ela entrega e em que situação entra em ação.

A diferença entre uma skill viva e uma skill esquecida está em dois exemplos concretos. Uma descrição do tipo ajuda com textos é tão ampla que não casa com nenhum pedido específico, e a skill fica parada no arquivo sem nunca ser usada. Já uma descrição como monta o relatório semanal de vendas é o tipo de frase que você realmente digitaria, e a skill é chamada na hora.

A regra prática é simples: Use as palavras que você mesmo usaria ao pedir a tarefa. Se você costuma escrever vendas da semana, a descrição precisa conter vendas da semana. Descrição genérica é erro de apontamento: a skill existe, está bem escrita e continua invisível.

Enquanto a descrição não estiver afinada, você pode chamar a skill na mão, digitando o nome dela no prompt. Isso mantém a skill utilizável durante o ajuste, mas não substitui o objetivo, que é a chamada automática no pedido natural.

Fonte: <https://code.claude.com/docs/en/skills>

## Exemplo completo

Imagine que a tarefa seja o relatório semanal de vendas, algo que você monta toda segunda-feira e que hoje exige explicar de novo, a cada conversa, o formato, o tom e o público. No passo 1, o nome sai de uma frase curta: relatório semanal de vendas. Esse é o nome que a skill carrega no cabeçalho.

No passo 2, o método é escrito em texto simples abaixo do cabeçalho, com as etapas na ordem: o que entra, o que deve sair e o que nunca pode acontecer. Aqui entram os critérios concretos, e não a vontade genérica de qualidade. Tamanho do texto, tom e quem vai ler são os três fatores que mudam o resultado.

No passo 3, a descrição recebe as palavras do pedido real: monta o relatório semanal de vendas. Repare que a descrição não resume o método nem lista as etapas; ela apenas diz o que a skill entrega e quando usar, que é exatamente a informação de que a ferramenta precisa para chamá-la.

No passo 4, tudo isso vai para dentro de .claude/skills/relatorio-semanal-de-vendas no lugar da pasta, leia <nome-da-skill> do caminho oficial, e o arquivo se chama SKILL.md. Uma pasta por tarefa, um arquivo principal por pasta.

No passo 5, você abre o Claude Code a partir da pasta do projeto e digita o pedido como digitaria num chat de trabalho, sem falar a palavra skill. A confirmação de que deu certo vem de dois sinais na tela: a skill aparece sendo lida antes da resposta e a resposta segue a ordem e os critérios que você escreveu.

Fonte: <https://code.claude.com/docs/en/skills>

## Teste de pronto

A skill está pronta quando ela é chamada sozinha, no pedido natural, e entrega o mesmo resultado em duas rodadas feitas com palavras diferentes. O teste tem três checagens: carregamento, primeira rodada e segunda rodada.

- [ ] Digite a barra no prompt do Claude Code: O menu de autocompletar aparece listando as skills carregadas do projeto, e a sua está nessa lista.
- [ ] Chame a skill na mão, com a barra seguida do nome dela: ela responde seguindo o seu método, o que prova que o arquivo está no caminho certo e foi lido.
- [ ] Peça a tarefa com as suas palavras do dia a dia, sem citar a skill: o terminal mostra a skill sendo lida antes de gerar a resposta.
- [ ] Compare a resposta com o método escrito: As etapas vieram na ordem combinada e os critérios de tamanho, tom e público foram respeitados.
- [ ] Peça a mesma tarefa com outras palavras, na segunda rodada: a skill continua sendo chamada e o resultado é o mesmo da primeira rodada.
- [ ] Se a skill é chamada na mão mas some no pedido natural, o teste falhou na descrição, não no método: reescreva a descrição com os termos que você usa quando vai pedir a tarefa e repita até as duas rodadas entregarem o mesmo resultado.

```
/ → lista as skills carregadas · /<nome-da-skill> chama a skill direto
```

Fonte: <https://code.claude.com/docs/en/skills>

## Erros comuns e cuidados

Quase todo problema de skill está em três pontos: a tarefa escolhida, o nível de concretude do método e a descrição. Antes de culpar a ferramenta, confira a ordem abaixo.

Vale separar o que é fato do que é diagnóstico. É fato que a descrição é o campo obrigatório que define a chamada automática e que a skill só existe para a ferramenta se estiver na pasta de skills do projeto. Já a afirmação de que uma resposta genérica vem da descrição é um padrão de ajuste, não uma garantia: reescreva a descrição primeiro e, se o problema persistir, revise os critérios do método.

- Tarefa grande demais: Divida em partes e comece pela menor, porque uma skill que tenta resolver um processo inteiro tende a virar instruções vagas.
- Tarefa única: Não compensa, porque a skill só paga o esforço quando é reaproveitada.
- Instrução genérica no método, do tipo faça um bom relatório: troque por critérios concretos de tamanho, tom e quem vai ler.
- Descrição vaga demais, do tipo ajuda com textos: use os termos exatos que você usa ao pedir a tarefa, como monta o relatório semanal de vendas.
- Skill salva fora da pasta de skills: Refaça dentro da pasta, com o nome da tarefa, porque fora dela a skill não está lá para a ferramenta.
- Claude Code aberto fora da pasta do projeto: entre na pasta e rode a ferramenta a partir dela, porque é daí que ela enxerga as skills daquele projeto.
- Citar a skill pelo nome no teste: Não cite. O objetivo do teste é ver se ela aparece sozinha; a chamada manual serve apenas para confirmar o carregamento.
- Nome do arquivo trocado: O arquivo principal é o SKILL.md, de nome fixo, dentro da pasta da tarefa.
- Conferir antes de confiar: Se a resposta veio fora da ordem, leia o arquivo e confira se o método está escrito como etapas ordenadas e não como um parágrafo de intenção.

Fonte: <https://code.claude.com/docs/en/skills>

## Glossário

- Skill: Seu método de trabalho guardado num arquivo do projeto, que a IA lê e aplica sozinha quando reconhece a situação descrita nele.
- SKILL.md: O arquivo principal da skill, de nome fixo, que guarda cabeçalho, método e descrição.
- Cabeçalho de metadados: Bloco YAML no topo do arquivo, com os campos name e description, que identifica a skill e diz quando usá-la.
- Description: Campo obrigatório do cabeçalho com uma ou duas frases sobre o que a skill entrega e em que situação entra em ação; é o gatilho da chamada automática.
- Corpo da skill: A parte do arquivo abaixo do cabeçalho, com as instruções do método em texto simples.
- Pasta de skills: Pasta .claude/skills dentro do projeto, onde cada tarefa vira uma subpasta com o arquivo principal dentro.
- Chamada automática: Quando o Claude Code decide usar a skill sozinho, a partir da comparação entre o seu pedido e a descrição.
- Chamada manual: Quando você invoca a skill pelo nome, com a barra no prompt, sem depender do reconhecimento automático.
- Prompt: A caixa onde você digita o pedido no Claude Code; é ali que aparece a lista das skills carregadas.
- Rodada: Um pedido de teste completo, do enunciado até a resposta, usado para comparar se a skill se comportou igual em palavras diferentes.

## Plano de 7 dias

O plano não acrescenta nada ao método: Ele só distribui os cinco passos e o teste ao longo da semana, para a skill nascer ajustada em vez de nascer pronta e quebrada.

- Dia 1: Escolha a tarefa que você repete e escreva o nome dela em uma frase curta; se a tarefa parecer grande demais, divida e fique com a menor parte.
- Dia 2: Escreva o método em texto simples, como se explicasse a um colega que acabou de chegar, listando as etapas na ordem.
- Dia 3: Revise o método trocando instrução genérica por critérios concretos de tamanho, tom e quem vai ler, e registre o que nunca pode acontecer.
- Dia 4: Escreva a descrição em uma ou duas frases, com as palavras que você mesmo usaria ao pedir a tarefa.
- Dia 5: Crie a pasta da tarefa dentro da pasta de skills do projeto, salve o SKILL.md com cabeçalho, método e descrição e abra o Claude Code a partir da pasta do projeto.
- Dia 6: Confirme no menu de autocompletar que a skill está listada, chame na mão uma vez e depois faça a primeira rodada de pedido natural, comparando a resposta com o método.
- Dia 7: Faça a segunda rodada com outras palavras; se a skill sumiu ou o resultado divergiu, reescreva a descrição com os termos do seu dia a dia e repita até as duas rodadas entregarem o mesmo resultado.

## Para onde ir depois

Uma skill é um ativo que você escreve uma vez: cada tarefa repetida que vira skill economiza a explicação seguinte. Depois da primeira funcionando, o ganho cresce na repetição.

- Pegue a tarefa que mais te cansa de repetir, como a resposta a clientes ou o resumo de reuniões, e transforme em skill seguindo os mesmos cinco passos.
- Monte uma skill por tarefa em vez de uma skill guarda-chuva: cada tarefa vira uma pasta com o nome dela, e descrições específicas são o que faz cada uma ser chamada na hora certa.
- Repita o teste de duas rodadas a cada descrição reescrita, até que o pedido natural e o pedido com outras palavras entreguem o mesmo resultado.
- Guarde as descrições que funcionaram: Elas são o vocabulário real dos seus pedidos e servem de modelo para a próxima skill.

Fonte: <https://code.claude.com/docs/en/skills>

## Além do vídeo

- A chamada manual da skill pelo nome, com a barra no prompt, existe como alternativa ao reconhecimento automático e não foi explorada como uso permanente no vídeo.
- A exigência de que a descrição seja campo obrigatório do cabeçalho YAML, ao lado do name, aparece no vídeo só de passagem.
- O critério de que o Claude Code enxerga as skills a partir da pasta onde foi aberto não foi dito como regra no vídeo, apenas como procedimento.
- A orientação de dividir tarefa grande em partes e começar pela menor ficou como erro de passo, sem virar instrução detalhada.
- A substituição de instrução genérica por critérios de tamanho, tom e público foi citada, mas sem modelo de como escrever esses critérios.
- O ciclo de reescrever a descrição até as duas rodadas entregarem o mesmo resultado aparece como fechamento do teste, sem ser destacado como rotina de manutenção.
