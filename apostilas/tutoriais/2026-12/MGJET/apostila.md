# Suas notas no Claude respondem preço, sem chutar

_2026-12-28 · tutorial_

Você vai montar um atendente que responde preço, dúvida de serviço e regra de contrato a partir das suas próprias notas, e ainda aponta de qual nota tirou cada resposta. No fim, você tem um cofre no Obsidian com quatro notas, um projeto no Claude carregado com esses arquivos e um pedido pronto que proíbe chute. A apostila explica por que a estrutura da nota vale mais que a redação, onde o plano grátis trava, como o Cowork funciona no plano pago e quais são os dois testes que separam atendimento confiável de resposta inventada. Depois de ler, você consegue montar o sistema, testar a recusa e decidir se vale assinar um plano pago.

## O que você terá no fim

No fim do caminho você tem um atendente que conhece o seu negócio. Ele responde o valor exato de um serviço e diz de qual nota aquele valor saiu. Quando você pergunta algo que nunca anotou, ele avisa que a informação não está nas notas, em vez de chutar um número. As duas coisas juntos é o que muda o atendimento: resposta com valor e resposta com origem.

Isso serve para quem atende cliente e repete a mesma informação o dia inteiro. Treinar gente custa caro, e a memória não fica na empresa: fica na pessoa que vai embora. Notas escritas no Obsidian viram arquivo em disco, e arquivo em disco é o que o Claude consegue ler. São quatro notas pequenas, um projeto e um pedido bem escrito.

Nada aqui depende de programar para começar. O trabalho pesado é escrever o que você já sabe e manter atualizado. O que dá resultado é o jeito de escrever a nota e o jeito de escrever o pedido. O pedido é ele que manda o Claude dizer de qual nota tirou cada resposta, e o teste no fim confere se ele cumpriu.

## Como isso funciona: o Claude lê arquivos, não a sua memória

O ponto de partida é entender o que a IA recebe. O Claude responde com o que você entrega a ele: arquivos das notas ou texto colado. Por isso a pasta importa mais do que parece. Cada nota que você escreve no Obsidian vira um arquivo markdown dentro da pasta do cofre, com o título que você escreveu como nome. É esse nome que volta quando ele aponta a fonte da resposta.

O segundo ponto é o contêiner. Projeto, no Claude, é o lugar onde o que você sobe vale para toda conversa nova. Sem projeto, cada chat abre zerado e você reconta a história do serviço do zero é por isso que atendimento genérico parece amnésico. Com projeto, a memória do atendimento fica do lado do negócio, não do lado de quem está digitando.

O terceiro ponto é o que muita gente espera vir pronto: a citação da nota não é garantia do produto. Subir o arquivo inteiro deixa a nota completa dentro do projeto, mas não garante que ele cite a origem. Quem faz a resposta apontar a origem é o pedido que você cola. A ordem interna do pedido importa: primeiro ele precisa saber que só as notas respondem, depois que precisa dizer onde achou cada informação, e por último que deve recusar em vez de chutar. Sem essa trava, o modelo completa a lacuna com o que parecer razoável. Com a trava, chute vira caso raro e resposta honesta vira padrão.

O quarto ponto é por que o formato da nota importa tanto. Quando a IA precisa de um número, ela procura a linha do serviço e lê o valor ali do lado. Estrutura vale mais que redação bonita: texto corrido esconde o número, linha pareada entrega. Um título vago, do mesmo jeito, volta como uma fonte vaga na resposta.

## O que o plano grátis abre e o que é dos planos pagos

![O plano grátis do Claude permite até 5 projetos.](figuras/03-o-que-o-plano-gratis-abre-e-o-que-e-dos-.png)

_O plano grátis do Claude permite até 5 projetos._

O caminho principal desta apostila inteiro funciona no plano grátis do Claude. A sua conta de conversa serve para os projetos, sem cadastro à parte, e o Obsidian é grátis, inclusive para uso comercial, com licença comercial opcional. Ou seja, dá para montar, subir e testar tudo hoje, sem pagar nada. O plano grátis permite até 5 projetos.

Existe um segundo limite no plano grátis, e ele decide o tamanho do seu lote de notas: a base inteira precisa caber na janela de contexto, e o modo de pesquisa é dos planos pagos. Na prática, isso significa que o plano grátis não vai caçar informação em uma biblioteca grande: ele responde com o que coube ali dentro. Quatro notas curtas por projeto é o desenho que cabe.

O Cowork, que é o caminho sem upload, não abre no plano grátis: exige Pro, Max, Ultra, Team ou Enterprise. O mais barato é o Pro, US$ 20 por mês no plano mensal ou US$ 17 por mês no plano anual. Ele não substitui o caminho grátis: ele acrescenta leitura e escrita direta na pasta conectada, com uma condição de execução que mudou em 6 de outubro de 2026 e que está detalhada mais adiante.

Quando o Claude roda dentro de outra ferramenta, o pagamento é feito por uma chave de API da Anthropic ou pelo crédito da própria ferramenta, e não pela assinatura do app. A chave é uma senha que deixa outro programa usar o Claude, cobrada pelo quanto ele trabalha, e se cria no Claude Console, em platform.claude.com, que é uma conta separada do claude.ai, com crédito pago à parte, na página API keys, clicando em Create key. Antes de colocar para funcionar com clientes reais, defina um limite de gasto na página Spend limits. Isso é o caminho de automação, não o caminho de projeto desta apostila.

- Plano grátis: Até 5 projetos, base inteira dentro da janela de contexto, sem o modo de pesquisa.
- Plano pago: Libera o modo de pesquisa e o Cowork; o mais barato é o Pro, US$ 20 por mês no mensal ou US$ 17 por mês no anual.
- Obsidian: Grátis, inclusive para uso comercial; a licença comercial é opcional.
- Automação fora do app: Cobrada por chave de API ou crédito da ferramenta, com limite de gasto definido antes de atender cliente de verdade.

## Antes de começar

São três requisitos e nenhum deles é código. Você precisa de uma conta no Claude, e o plano grátis já dá conta; dá para entrar com a conta do Google. Precisa do Obsidian aberto no computador. E precisa do que só o seu negócio sabe: preço, dúvida de cliente, forma de atender e modelo de contrato. A IA não vai inventar esses quatro blocos por você ela só vai devolver o que estiver escrito.

Os nomes dos menus do Claude aparecem em inglês, e é assim que eles aparecem aqui. Este é o texto que você vai ver na tela, e é esse texto que serve de referência quando você pedir ajuda.

Imagine que você já tem tudo isso e vai só conferir a lista antes de abrir o projeto. Se faltar alguma das quatro informações, o trabalho é escrever a nota primeiro, não abrir o Claude.

- Conta no Claude criada em claude.ai, com o plano grátis ativo.
- Obsidian instalado e aberto no computador.
- As quatro matérias-primas do negócio à mão: tabela de preços, perguntas repetidas de cliente, forma de atender e modelo de contrato.
- Disposição para escrever pouco e escrever certo: uma linha por fato, em vez de parágrafo explicando a empresa.

Fonte: <https://claude.ai>

## Passo a passo: do cofre no Obsidian ao projeto no Claude

A sequência abaixo já parte do Obsidian e do Claude abertos. Cada item diz o que fazer, onde fazer e qual resultado você deve ver. Se o resultado não aparecer, não avance: os dois últimos passos dependem de os primeiros terem ficado certos.

1. No Obsidian, defina o cofre, que é a pasta do computador onde as notas vão ficar, escolhendo um lugar só para o negócio, longe das anotações pessoais. Resultado esperado: a pasta do cofre abre no Obsidian e cada nota nova nasce dentro dela.
2. Crie a nota de preços dentro do cofre, com o título Preços 2026, um serviço por linha e o valor ao lado do serviço. Resultado esperado: a nota aparece na lista do cofre com um serviço por linha e o valor ao lado.
3. Crie a nota das dúvidas repetidas: Pense nas cinco últimas conversas com clientes e escreva o que voltou mais de uma vez, uma pergunta por linha, com a resposta curta ao lado. Resultado esperado: uma nota com pergunta e resposta pareadas, uma linha para cada dúvida.
4. Crie a nota de atendimento, contando o seu processo do primeiro contato à entrega: quanto tempo leva para responder, quem cuida de cada etapa, o que você não faz, se tem horário de atendimento e se existe aprovação antes de fechar. Resultado esperado: a nota do jeito de atender aparece na lista do cofre junto das outras.
5. Crie a nota do contrato, colando o texto base numa nota nova do mesmo cofre, sem dado de cliente dentro, incluindo multa, prazo de garantia e forma de pagamento se existirem. Resultado esperado: a nota do contrato aparece na lista do cofre com o texto base dentro.
6. Abra a pasta do cofre no computador e confira os quatro arquivos .md, um por nota, com o título da nota como nome. Troque título vago agora e apague a versão velha de arquivo duplicado. Resultado esperado: os quatro arquivos das notas aparecem listados dentro da pasta do cofre.
7. No Claude, clique em Projects na barra lateral, ou abra claude.ai/projects, e crie um projeto novo com o nome do negócio. Resultado esperado: o projeto novo abre, esperando os arquivos das notas.
8. Dentro do projeto, adicione os arquivos das quatro notas, selecionando tudo de uma vez na pasta do cofre, e confira um por um depois de subir. Resultado esperado: a lista do projeto mostra os quatro títulos, um arquivo por nota.
9. Se um arquivo não subir, não insista no mesmo caminho: abra a nota, selecione o texto inteiro e cole no projeto como texto, começando pelo título da nota na primeira linha. Resultado esperado: o conteúdo da nota entra no projeto mesmo sem o arquivo.
10. No projeto, cole o pedido pronto, troque cada trecho entre colchetes pela informação real do negócio e apague todos os colchetes antes de enviar. Resultado esperado: a resposta chega curta, já apontando a nota de onde veio a informação.
11. Antes de subir qualquer coisa, filtre o lote: suba só o que a resposta precisa e deixe dado sensível fora. Resultado esperado: as notas de teste mostram informação de serviço, sem dado pessoal de cliente.
12. Rode os dois testes: Uma pergunta com resposta na nota e uma pergunta sem resposta em lugar nenhum. Resultado esperado: a primeira resposta traz o valor e a nota de origem; a segunda diz que a informação não está nas notas.

```
Projects
```

Fonte: <https://claude.ai/projects>

## Como escrever cada nota para a IA achar o número

Preço é a primeira nota porque é o que mais derruba atendimento. O título leva o ano, para você saber qual tabela está valendo quando houver dúvida dentro de seis meses. Dentro dela, um serviço por linha e o valor ao lado. Nada de texto corrido, nada de combinar depois: quando a IA precisa de um número, ela procura a linha do serviço e lê o valor ali do lado. Mudou o preço? Muda a nota e só.

Se o preço muda por tamanho, prazo ou pacote, escreva as três faixas separadas, cada uma com o seu valor. Nota sem valor não vira resposta: escreva o número ao lado de cada serviço. A regra geral é simples: uma unidade de informação por linha, com o nome do que você vende e quanto custa na mesma linha.

As perguntas que se repetem pedem nota separada. Comece pela dúvida que mais custa dinheiro quando fica sem resposta de madrugada, e escreva a resposta que você daria hoje: curta e sem enrolação. É essa lista que segura o atendimento quando o assunto foge do preço. Sem ela, a resposta vem educada e não diz nada. Não coloque dado de cliente aqui, só o padrão da pergunta. Se a resposta muda conforme o caso, escreva a regra geral e marque o que muda.

A nota de atendimento é a que dá personalidade ao resto, e é onde a IA mais erra sozinha: é o conhecimento que escapa quando alguém atende no seu lugar. Escreva em frases curtas, do jeito que você falaria no balcão. No fim, releia pensando num cliente que nunca te viu: se ele entende o seu jeito de trabalhar, a nota está boa.

O modelo de contrato é a mais delicada das quatro. Ele serve para responder dúvida de escopo, prazo e pagamento sem inventar cláusula, e é aí que a IA mais chuta quando não encontra o número. Trate como referência, não como parecer jurídico: o atendimento explica o padrão, fechar continua sendo seu. Quatro notas pequenas cobrem a maior parte do que um cliente precisa num primeiro contato.

- Preços: Um serviço por linha, valor ao lado; faixas separadas quando o preço muda por tamanho, prazo ou pacote.
- Perguntas: Pergunta e resposta pareadas, uma por linha, resposta curta, regra geral marcada quando o caso muda a resposta.
- Atendimento: Tempo de resposta, responsável por cada etapa, o que você não faz, horário e etapa de aprovação.
- Contrato: Texto base sem dado de cliente, com multa, prazo de garantia e forma de pagamento escritos explicitamente.
- Título de nota é fonte citável: Troque todo título vago antes de subir, porque é ele que aparece na resposta como origem.

```
Preços 2026
```

Fonte: <https://obsidian.md>

## Exemplo completo: você pergunta

Imagine que são 23h e uma mensagem chega no WhatsApp do seu negócio perguntando quanto custa um serviço. Ninguém responde. De manhã, o cliente já marcou com outro. A IA não responde porque não conhece o seu negócio. Agora imagine que, ao ver a mensagem, você faz a mesma pergunta no projeto: ele tem as quatro notas, e o pedido que você colou manda responder só com o que está nelas e dizer em qual nota achou cada informação.

A resposta chega com o valor que está na linha do serviço dentro da nota de preços e com o nome da nota apontada. Isso é o que torna a resposta auditável: você não precisa confiar de olhos fechados, você abre o arquivo e confere a linha. Se vier só o valor, sem a origem, reforce o pedido pedindo a origem é o pedido que faz a citação acontecer, não o upload.

Agora imagine a segunda pergunta, a que separa atendimento de chute: o cliente pergunta o preço de um serviço que você não faz, ou de um preço que já mudou e a nota antiga ficou fora do lote. A resposta certa é a negativa: dizer que a informação não está nas notas. Se ele cravar um número que não existe na nota, alguma nota ficou fora do projeto ou a frase de não chutar ficou fraca no pedido.

O mesmo raciocínio vale para a nota de contrato. Cliente pergunta se existe garantia, e a resposta precisa sair da cláusula escrita, não de um padrão de mercado que pareça razoável. É por isso que o texto base do contrato entra no projeto inteiro, e é por isso também que fechar continua sendo decisão sua: o atendente explica o padrão, não assusta ninguém com parecer jurídico.

## Prompt pronto: o pedido que exige a nota citada

Este é o pedido do caminho grátis. Cole no projeto, troque cada trecho entre colchetes pela informação real do negócio e apague os colchetes. Na primeira pergunta, escreva a dúvida que um cliente teria à noite: é ela que você vai usar no teste.

A frase do meio carrega todo o peso. Ela diz ao mesmo tempo a fonte permitida (só as notas), a obrigação de citar (diga em qual nota achou cada informação) e a saída honesta (quando não estiver nas notas, diga isso em vez de chutar). As três juntas é o que transforma um chat genérico em atendente com fonte de verdade.

```
Estas são as notas do meu negócio. Responda minhas perguntas usando só o que está nelas e diga em qual nota achou cada informação. Quando a resposta não estiver nas notas, diga isso em vez de chutar. Primeira pergunta: [sua pergunta].
```

## Cowork: o caminho sem upload, no plano pago

O Cowork é o caminho que dispensa o upload: um modo que trabalha direto nos seus arquivos, disponível no app do computador, na web e no mobile. Ele exige plano pago, então trate como upgrade do caminho que você já montou, não como pré-requisito. Para mexer na pasta do cofre, o caminho é o app do computador: só as pastas conectadas entram, e apenas enquanto o app estiver aberto.

1. Baixe e instale o app do Claude para computador em claude.com/download, se você ainda não tem. Resultado esperado: o app abre com a sua conta, sem cadastro novo.
2. Assine um plano pago: Pro, Max, Ultra, Team ou Enterprise. O mais barato é o Pro, US$ 20 por mês no mensal ou US$ 17 por mês no anual. Resultado esperado: o Cowork passa a abrir na sua conta.
3. Na página inicial, escolha Cowork no canto inferior esquerdo da caixa de mensagem e descreva a tarefa. Na nova experiência unificada não há seletor: basta descrever a tarefa em qualquer conversa. Resultado esperado: a tarefa começa sem que você precise subir arquivo nenhum.
4. Conecte a pasta do cofre no app. Resultado esperado: com a pasta conectada e o app aberto, a nota alterada na pasta vale na hora, sem reenvio de arquivo.
5. Conte com execução na nuvem: Desde 6 de outubro de 2026, nos planos Pro, Max e Ultra, a tarefa roda na nuvem e não existe mais a opção de rodar só no computador. Resultado esperado: sem a pasta conectada, o disco não entra.

Fonte: <https://support.claude.com/pt/articles/15520349-use-claude-cowork-na-web-desktop-e-mobile>

## Teste de pronto

O teste tem duas perguntas e leva um minuto. A primeira confere se ele acha e cita; a segunda confere se ele recusa. Só depois das duas certas o atendimento está pronto para cliente de verdade.

A segunda pergunta é a que vale mais, porque é ela que mostra se a trava do pedido funcionou. Um atendente que responde tudo é um atendente que inventa.

- [ ] Pergunte o preço de um serviço que está na sua nota. Passou: a resposta vem com o valor e com a nota de onde ele saiu.
- [ ] Se vier só o valor, reforce o pedido pedindo a origem e pergunte de novo. Passou: a nova resposta aponta a nota.
- [ ] Pergunte algo que nenhuma nota responde, pode ser um serviço que você não faz ou um preço que já mudou. Passou: a resposta diz que a informação não está nas notas.
- [ ] Repita a mesma pergunta e compare as duas respostas lado a lado. Passou: as duas apontam a mesma nota e o mesmo valor.
- [ ] Se ele cravar um número que não existe na nota, algo ficou fora: confira se as quatro notas estão na lista do projeto e se não sobrou arquivo velho duplicado.
- [ ] Se insistiu e inventou número, volte ao pedido e reforce a frase de não chutar, depois rode os dois testes de novo.

## Erros comuns e cuidados

Quase todo fracasso deste sistema vem de ajuste de borda: nome de arquivo, colchete que sobrou, limite do plano grátis. Cada item abaixo tem um sintoma que você percebe na resposta e uma correção que você faz no arquivo ou no pedido.

Existe também o erro de arquitetura, que é o mais caro: misturar dois clientes no mesmo projeto faz um responder com dado do outro. E existe o erro de privacidade, que é subir conversa real para dentro das notas de teste.

Por último, separe o que é fato do que é comportamento esperado. Que o plano grátis permite até 5 projetos, que a base precisa caber na janela de contexto, que o modo de pesquisa e o Cowork são dos planos pagos e que desde 6 de outubro de 2026 a tarefa do Cowork roda na nuvem nos planos Pro, Max e Ultra: isso está descrito nas condições de uso. Que ele vai citar a nota em toda resposta: isso é o que o seu pedido exige e é o que o teste confere.

- Colchete que fica no texto vira instrução literal: apague todos os colchetes antes de enviar.
- Título vago volta como fonte vaga: O nome do arquivo é o que ele cita quando aponta a origem da resposta.
- Arquivo duplicado no cofre faz ele responder pela versão velha: apague a versão antiga antes de subir.
- Nota antiga fora do lote é o pior silêncio: projeto com nota faltando responde como se soubesse, e você descobre depois.
- Nota cortada gera resposta pela metade: Depois de colar o texto manualmente, releia a última linha para conferir se nada foi perdido.
- Dois clientes no mesmo projeto fazem um responder com dado do outro. Separe um projeto por negócio, não por assunto: preço, perguntas, atendimento e contrato ficam juntos porque as respostas cruzam esses textos.
- Separar por assunto faz você perder a resposta que junta valor com prazo.
- No plano grátis, são até 5 projetos: passou deles, reorganize as notas antes de pensar em plano pago.
- Dado sensível não entra: Nada de saúde, documento ou cadastro de cliente nas notas de teste. Quanto menos dado pessoal entra no projeto, menor o estrago quando uma resposta sai do controle.
- Regra de handoff escrita na nota de atendimento: se a pergunta exigir olhar o cadastro de um cliente, outra pessoa responde. Deixe sempre a frase posso te passar para alguém da equipe nas instruções, porque canal de atendimento erra.
- Contrato no projeto é referência, não parecer jurídico: o atendimento explica o padrão, fechar continua sendo seu.
- Chave de API não é assinatura: O plano pago vale para o app, e quando o Claude roda dentro de outra ferramenta quem cobra é a chave de API ou o crédito da ferramenta, com limite de gasto definido antes de atender cliente real.
- Uma vez por semana, releia as duas últimas respostas do atendimento. Uma nota por vez mantém o sistema confiável, sem virar hobby.

## Skills oficiais do Obsidian para quem usa agente

O cofre que você acabou de montar é feito de formatos abertos: cada nota é um arquivo markdown em disco. Isso é o que permite que outra ferramenta leia as mesmas notas sem depender de exportação. Existe um repositório oficial do Obsidian que ensina agentes a trabalhar com esses arquivos, incluindo markdown do Obsidian, Bases e JSON Canvas.

No Claude Code CLI, as skills entram pelo marketplace do repositório. Se você usa outro agente que aceita skills, a instalação é pelo pacote de skills da linha de comando. Para receber skills novas depois, existe o comando de update da própria plugin.

Atenção ao recorte: Esses comandos são para o Claude Code CLI e para agentes que instalam skills do repositório, não para o caminho de projetos no claude.ai que você acabou de montar. Os dois podem coexistir: o projeto lê arquivos enviados, não a pasta.

As skills disponíveis cobrem criação e edição de nota no formato do Obsidian, Bases com views e fórmulas, arquivos de canvas, interação com o cofre pela linha de comando, sincronização sem o app de mesa, limpeza de página da web para markdown e geração de arquivos em lote a partir de dados.

```
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
```

Fonte: <https://github.com/obsidianmd/obsidian-skills>

## Glossário

- Cofre: A pasta do computador onde as notas do Obsidian ficam; cada nota vira um arquivo ali dentro.
- Nota: Um arquivo markdown (.md) dentro do cofre, com o título da nota como nome do arquivo.
- Projeto: O contêiner do Claude onde você sobe os arquivos das notas; o que entra ali vale para toda conversa nova.
- Pedido pronto: Texto que você copia e cola na caixa de mensagem do Claude e envia, trocando antes tudo o que está entre colchetes pelas informações do seu negócio e apagando os colchetes.
- Janela de contexto: O volume de texto que o modelo consegue levar na cabeça de uma vez; no plano grátis, a base inteira precisa caber ali.
- Modo de pesquisa: Recurso dos planos pagos do Claude, usado quando a base não cabe na janela de contexto.
- Cowork: Modo do Claude que trabalha direto nos seus arquivos, no app do computador, na web e no mobile; exige plano pago.
- Pastas conectadas: As pastas que você autorizou no app do computador; só elas entram no Cowork, e apenas enquanto o app estiver aberto.
- Conector: A ligação entre o Claude e outro serviço, como Gmail ou Canva; depois de ligado, o Claude pode ler e usar o que está lá.
- Fluxo: Uma sequência automática, do tipo chegou mensagem, o Claude lê, responde e marca na agenda.
- Tarefa agendada: Um pedido que o Claude executa sozinho, num horário marcado, sem você abrir a conversa; existe só nos planos pagos.
- Chave de API: Uma senha que deixa outro programa usar o Claude, cobrada pelo quanto ele trabalha e separada da assinatura do app.
- Handoff: A regra de passar a conversa para uma pessoa quando o caso exige olhar cadastro ou decidir algo que o padrão não cobre.

## Plano de 7 dias

A semana abaixo não acrescenta nada novo: Ela só reparte, em dias, os passos que já existem. A ordem é a de execução, porque cada dia depende do resultado do anterior. Se um dia não fechar, repita ele no dia seguinte antes de avançar.

- Dia 1: Crie o cofre no Obsidian em uma pasta só do negócio e escreva a nota Preços 2026, com um serviço por linha e o valor ao lado.
- Dia 2: Escreva a nota das perguntas que todo cliente faz, lembrando das cinco últimas conversas, uma pergunta por linha com a resposta curta ao lado.
- Dia 3: Escreva a nota de atendimento, respondendo quanto tempo leva para responder, quem cuida de cada etapa, o que você não faz, se há horário e se há aprovação antes de fechar.
- Dia 4: Cole o texto base do contrato em nota própria, sem dado de cliente, e confirme na pasta que os quatro arquivos .md existem, com títulos claros e sem duplicata.
- Dia 5: Crie o projeto no Claude com o nome do negócio e adicione os quatro arquivos; se algum falhar, cole o texto começando pelo título na primeira linha.
- Dia 6: Filtre o lote, tirando dado sensível e escrevendo na nota de atendimento a regra de passar para outra pessoa quando a pergunta exigir olhar cadastro, e envie o pedido pronto sem colchetes.
- Dia 7: Rode as duas perguntas de teste, compare as respostas lado a lado e reforce o pedido ou o lote até a recusa aparecer certa.

## Para onde ir depois

A escolha do próximo passo depende de onde dói hoje. Comece pelo problema que mais custa: se você perde cliente no atendimento noturno, a nota que resolve isso é a primeira a subir; se o problema é de manhã, é outro caminho.

Montar tudo de uma vez é o jeito mais rápido de não terminar nada. Escolha, siga os passos até o teste funcionar e só então parta para a próxima nota ou o próximo projeto.

- Escolha o serviço que mais gera pergunta repetida esta semana, suba uma nota só e faça a pergunta na hora: a diferença aparece já na primeira resposta com a nota citada.
- Reorganize as notas antes de pensar em plano pago, se o limite de 5 projetos do plano grátis não chegar para os seus negócios.
- Suba uma nota por vez e teste depois de cada uma, em vez de carregar tudo de uma vez e descobrir a falha depois.
- Decida o plano pago pelo Cowork apenas se você precisa que a nota alterada na pasta valha na hora, com a pasta conectada e o app aberto.
- Atendimento que não chuta é atendimento com fonte de verdade: nota bem escrita vale mais que modelo novo, então o investimento que rende é revisar as notas, não trocar de ferramenta.
- Se você já usa agente na linha de comando, instale as skills do repositório oficial do Obsidian e deixe o cofre aberto para esses agentes.

Fonte: <https://obsidian.md>

## Além do vídeo

- O material de origem traz oito sistemas montáveis no fim de semana com o Claude; o vídeo cobriu apenas o de notas e projeto.
- Site a partir do Google Maps: O Netlify Drop publica sem conta, mas o endereço fica protegido por senha temporária e o site sai do ar em 1 hora se ninguém assumir o site; a conta grátis do Netlify custa US$ 0, com limite de uso.
- Atendente de WhatsApp: O n8n na nuvem começa em 20 euros por mês no plano anual, com teste grátis sem cartão, e a versão gratuita exige conhecimento técnico para instalar.
- Atendente de WhatsApp: Cada número tem 1.000 mensagens de atendimento grátis por mês na Meta, e a cobrança por mensagem voltou em 01/10/2026.
- Atendente de WhatsApp: Depois que o cliente manda mensagem, há 24 horas para responder livremente; passou disso, só com mensagem padrão cadastrada e aprovada pela Meta.
- Atendente de WhatsApp: O número do negócio precisa ser cadastrado e não pode estar em uso no aplicativo normal do celular, etapa que mais demora pela aprovação da Meta.
- Atendente por voz: A ElevenLabs tem plano grátis com 15 minutos de ligação por mês; o Starter custa US$ 6 por mês, com o primeiro mês a US$ 1, e 75 minutos, cobrando US$ 0,08 por minuto extra.
- Vídeo do imóvel: O Higgsfield cobra em créditos, o plano Starter custa US$ 19 por mês com 270 créditos, e créditos grátis na criação de conta não são garantidos.
- Ideias de anúncio: Na Biblioteca de Anúncios da Meta, anúncios rodando há meses indicam o que está trazendo resultado, porque quem paga anúncio costuma tirar do ar o que não funciona.
- Carrossel e resumo do dia dependem da tarefa agendada, que só existe nos planos pagos; os conectores de Gmail e Google Agenda estão disponíveis também no plano grátis.
- As marcas de dificuldade: Fácil cabe numa tarde, médio pede um fim de semana, difícil depende de aprovação de outra empresa e pode levar dias.
- Alguns sistemas pedem cartão de crédito internacional, porque os preços em dólar ou euro vêm de ferramentas externas.
