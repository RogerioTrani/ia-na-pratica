# Quick Docs: revisão de IA com histórico no mesmo arquivo

_2026-12-02 · reportagem_

A Amazon abriu a prévia do Quick Docs, um editor em que pessoas e agentes de IA trabalham no mesmo documento. Você vai entender como o agente sugere mudanças com a origem de cada informação e por que o histórico no mesmo arquivo ajuda a conferir uma proposta antes de ela sair. Também vê quem pode pedir acesso, em quais regiões e a partir de quando. No fim, você faz um treino com um chat que já usa, pedindo uma proposta e uma tabela que confere cada afirmação.

## O fato

A Amazon abriu a prévia do Quick Docs, um editor de documentos em que pessoas e agentes de IA trabalham no mesmo texto. O agente pode criar o primeiro rascunho, responder a comentários e sugerir mudanças. Cada sugestão mostra de onde vem a informação.

O documento guarda o contexto e o histórico de edição no mesmo arquivo. Quem abre a proposta vê o texto, as notas que o sustentam e as mudanças feitas ao longo do tempo, sem precisar de outro lugar para procurar.

Fonte: <https://techcrunch.com/2026/11/30/amazon-launches-ai-native-docs-sheets-and-slides-to-challenge-microsoft-and-google/>

## Por que isso importa

Quem escreve propostas acumula notas de reunião, emails, versões antigas e dados do cliente. Com o tempo, uma informação desatualizada pode ficar no texto ao lado de uma informação nova. O problema não é só a escrita: é misturar o que era verdade em uma data com o que é verdade hoje.

Esse risco aparece com mais força quando se usa IA para escrever. O texto sai rápido e costuma parecer bem escrito, então a leitura corrida não revela que uma nota antiga pesa mais que um dado novo. Por isso o que importa é a rastreabilidade: saber de qual nota, de qual email e de qual data vem cada afirmação.

## Como o agente trabalha no documento

![O agente propõe a mudança, a origem aparece e a pessoa decide se ela entra.](figuras/03-como-o-agente-trabalha-no-documento.png)

_O agente propõe a mudança, a origem aparece e a pessoa decide se ela entra._

O agente tem dois papéis descritos pela Amazon: criar o primeiro rascunho e responder a comentários dentro do próprio documento. Quando ele sugere uma mudança, a sugestão aparece com a origem da informação. Ela não entra no texto como um trecho novo que ninguém viu chegar.

Na prática, quem revisa vê o que mudou e decide o que entra. A pessoa aprova; o agente propõe. Essa divisão é o ponto central do Quick Docs e a diferença para colar um rascunho em um chat e copiar o resultado para o arquivo final.

## O histórico no mesmo arquivo

O histórico de edição e o contexto ficam no mesmo arquivo que o texto revisado. Isso permite voltar à origem de cada parte sem reconstruir a proposta de memória. Em uma proposta que passa por várias versões ao longo de dias, essa diferença pesa na hora de conferir.

Há um limite que precisa ficar claro. A ferramenta mostra a origem, mas não decide se a informação é correta nem se ainda vale. Quem aprova continua sendo a pessoa responsável pelo documento.

## Onde e quando

![O acesso ao Quick Docs começa em dezembro; Quick Sheets e Quick Slides vêm depois, em jane](figuras/05-onde-e-quando.png)

_O acesso ao Quick Docs começa em dezembro; Quick Sheets e Quick Slides vêm depois, em jane_

O Quick Docs está em prévia, e o acesso não é aberto a qualquer usuário. Ele depende de solicitação ao administrador da conta, e o acesso começa em dezembro, apenas para organizações aceitas.

- Prévia mediante solicitação do administrador.
- Acesso começa em dezembro para organizações aceitas.
- A AWS lista Sydney entre as regiões da prévia, além de regiões nos Estados Unidos e na Europa.
- A Amazon não publicou data de disponibilidade geral.

## Quick Sheets e Quick Slides

A Amazon também anunciou o Quick Sheets, para planilhas, e o Quick Slides, para apresentações. Os dois foram anunciados para uma prévia posterior, em janeiro.

Eles ainda não são produtos liberados para uso geral. Para quem planeja a adoção, a conta é simples: hoje o que está disponível em prévia é o Quick Docs, e os outros dois dependem de uma etapa que ainda não chegou.

## O que muda para você

![Sem origem à vista, o valor antigo pode seguir no texto; com ela, cada fonte é conferida.](figuras/07-o-que-muda-para-voce.png)

_Sem origem à vista, o valor antigo pode seguir no texto; com ela, cada fonte é conferida._

Exemplo: você prepara uma proposta de serviço com notas de uma reunião, um email do cliente e um valor que mudou depois. Sem rastreabilidade, a versão antiga do valor pode continuar no texto sem que ninguém perceba. Com as mudanças sugeridas e a origem de cada frase à vista, você confere a fonte de cada afirmação antes de aprovar.

Esse ganho vale mesmo sem o Quick Docs. O método é o mesmo: separar cada afirmação, anotar de onde ela vem e marcar se foi confirmada antes de seguir o arquivo para o cliente.

## Prompt para testar hoje

Use este prompt em um chat que você já usa, colando antes notas fictícias de um serviço. Ele pede a proposta, a tabela de conferência e a regra de não alterar o texto aprovado sem mostrar a sugestão.

```
Crie uma proposta de uma página. Depois, faça uma tabela com cada afirmação, a frase de origem e o status Confirmada ou Falta confirmar. Não altere o texto aprovado sem mostrar a sugestão.
```

## O que fazer hoje

1. Escolha um chat que você já usa e cole notas fictícias de um serviço. Resultado esperado: as notas ficam no chat, prontas para servir de base ao pedido.
2. Envie o prompt da seção anterior. Resultado esperado: o chat devolve um rascunho de uma página.
3. Confira se a tabela traz cada afirmação, a frase de origem e o status Confirmada ou Falta confirmar. Resultado esperado: cada linha tem uma frase de origem e um dos dois status.
4. Peça que nenhuma parte aprovada mude sem a sugestão aparecer antes. Resultado esperado: qualquer alteração chega como sugestão separada do texto aprovado.
5. Guarde o rascunho junto da tabela. Resultado esperado: você tem a entrega esperada, um rascunho acompanhado de uma trilha de conferência.

## Como saber que funcionou

- [ ] A tabela tem uma linha para cada afirmação da proposta.
- [ ] Cada linha traz a frase de origem da informação.
- [ ] Cada linha tem o status Confirmada ou Falta confirmar.
- [ ] Nenhuma parte aprovada mudou sem uma sugestão aparecer antes.

## O que conferir

Antes de aprovar uma proposta, confira cada frase na fonte, e não de memória. Esse hábito vale com ou sem ferramenta nova.

Lembre que o acesso ao Quick Docs é restrito. Ele depende de solicitação ao administrador e começa em dezembro, para organizações aceitas. Não há data de disponibilidade geral, então não prometa prazo à equipe com base nesse lançamento.

O status Confirmada só vale quando a frase de origem existe e diz o mesmo que a afirmação. Quando faltar essa confirmação, a linha fica como Falta confirmar até alguém checar.

## Glossário

- Prévia: versão inicial de um produto, liberada para teste antes do uso geral.
- Agente: programa de IA que executa tarefas, como escrever um rascunho ou responder a comentários.
- Rascunho: primeira versão de um texto, ainda não aprovada por ninguém.
- Histórico de edição: registro das mudanças feitas no texto ao longo do tempo.
- Disponibilidade geral: momento em que o produto passa a estar aberto a todos os clientes.
- Frase de origem: a parte da nota, do email ou do dado de onde saiu uma afirmação do texto.
- Confirmada: afirmação com frase de origem que a sustenta.
- Falta confirmar: afirmação sem origem verificada, que precisa de checagem antes de seguir.

## Para onde ir depois

Pratique o método com notas fictícias no chat que você usa, como descrito acima, até que a tabela de conferência saia do jeito que você espera.

Quando a prévia estiver disponível para a sua organização, peça o acesso ao administrador da conta e teste o Quick Docs com uma proposta que você já conhece. Compare o que o agente sugeriu com o que você sabe ser verdade.
