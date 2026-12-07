# Desde 1/12 o n8n 3 é o padrão, e nós antigos pedem ajuste à mão

_2026-12-07 · noticia_

Desde 1/12/2026, a versão 3 é a padrão do n8n na nuvem, no Docker Hub e no GitHub. Quem já tem fluxo rodando precisa conferir o que muda, principalmente os nós de agente de IA abaixo da versão 2 e os modos antigos de agente, que não recebem migração automática. Ao fim desta apostila você sabe o que é cada peça, como usar o relatório de migração para achar o que precisa de ajuste e o que testar antes de colocar o agente no ar. Um exemplo de agente de WhatsApp para varejo mostra como as peças se ligam.

## O fato

Desde 1/12/2026, a versão 3 é a padrão do n8n. Ela já está disponível na nuvem, no Docker Hub e no GitHub, então quem instala o n8n do zero recebe a versão 3. A primeira versão estável dessa linha é a 3.4.1, segundo o post oficial da comunidade n8n, publicado em 2/12.

Para quem já tem fluxo rodando, a mudança de padrão não é só uma questão de número. O que importa é o que ficou para trás e precisa de ajuste, e isso é o que as próximas seções explicam.

Fonte: <https://community.n8n.io/t/n8n-version-3-is-now-stable/333164>

## Por que isso importa

O n8n é uma ferramenta que liga apps e serviços por meio de fluxos automáticos. Um fluxo é uma sequência de passos que roda sozinha quando algo acontece, como a chegada de uma mensagem. Cada passo do fluxo é um nó, uma peça com função própria.

Quando a versão padrão muda, as peças novas passam a ser o formato esperado. Peças antigas podem continuar funcionando de um jeito que a versão nova não reconhece como antes. Por isso, a pergunta prática não é só qual versão você instalou, e sim se os nós do seu fluxo ainda estão no formato atual.

## Nós de agente antigos

O que quebra de verdade é o que ficou para trás. Os nós de agente de IA abaixo da versão 2 e os modos antigos de agente não recebem migração automática. Migração automática seria um ajuste que a própria ferramenta faz no fluxo sem que você precise intervir.

Sem esse ajuste automático, a conta é sua: você abre o fluxo e ajusta cada nó à mão. É nesse ponto que um agente que funcionava pode deixar de funcionar do mesmo jeito. Vale começar pelo agente de WhatsApp, se ele existir no seu fluxo.

Fonte: <https://github.com/n8n-io/n8n/releases>

## Relatório de migração

O relatório de migração é a ferramenta que aponta o que precisa de ajuste. Ele fica nas configurações do n8n, na opção Migration Report, e mostra os itens que precisam de migração. Antes de mexer em qualquer nó, esse é o primeiro lugar a olhar.

O relatório só aparece a partir da versão 2.39. Se você não o encontrar, confira qual versão do n8n está rodando antes de procurar outro caminho.

## Política de segurança de conteúdo

Uma política de segurança de conteúdo passou a valer por padrão. Isso quer dizer que o fluxo já roda com ela ligada, sem que você precise ativá-la. Um agente que se comportava de um jeito antes pode responder de outro depois da atualização, justamente por causa dessa regra.

Por isso, o jeito seguro de validar a atualização é rodar o agente com mensagens reais de teste antes de colocar no ar. Assim você vê as respostas com a política já ativa, e não depois que um cliente recebeu uma resposta inesperada.

## Os números

Cada número abaixo tem um sentido próprio. Não misture a versão do n8n com a versão dos nós de agente, porque são coisas diferentes.

- 1/12/2026: data a partir da qual a versão 3 é a padrão do n8n na nuvem, no Docker Hub e no GitHub. Não diz nada sobre o seu fluxo, só sobre qual versão a instalação nova traz.
- 3.4.1: primeira versão estável da linha 3, segundo o post oficial da comunidade n8n. Serve para saber que número procurar ao instalar.
- 2/12: data do post oficial que traz a 3.4.1 como primeira versão estável.
- Nós de agente abaixo da versão 2: não recebem migração automática e pedem ajuste manual, nó por nó.
- 2.39: versão a partir da qual o relatório de migração aparece em Settings > Migration Report.

## O que muda para você

![Mensagem do WhatsApp chega pela API oficial, passa pelo webhook e vai ao agente de IA.](figuras/07-o-que-muda-para-voce.png)

_Mensagem do WhatsApp chega pela API oficial, passa pelo webhook e vai ao agente de IA._

Se você tem um agente de WhatsApp no n8n, a mudança aparece no nó de agente de IA, que é a peça que conversa com um modelo de linguagem. Se esse nó for antigo, ele precisa de ajuste à mão antes de você confiar nas respostas.

Exemplo: imagine um vendedor de IA no WhatsApp para varejo. A mensagem do cliente entra pela API oficial do WhatsApp Business e chega a um webhook, que é o endereço que recebe a mensagem assim que ela chega. Daí ela segue para o nó de agente de IA, que responde. Quando o cliente pede uma pessoa, a conversa pode passar para o Chatwoot, a caixa de atendimento humano.

Nesse desenho, o ponto de atenção é o nó de agente de IA. Se ele for um nó antigo, é ele que precisa de migração manual, e é ele que você deve testar com mensagens reais antes de pôr o atendimento no ar.

## Por onde começar

![Três passos: abrir o relatório de migração, ajustar os nós antigos e testar o agente.](figuras/08-por-onde-comecar.png)

_Três passos: abrir o relatório de migração, ajustar os nós antigos e testar o agente._

1. Abra Settings > Migration Report no n8n. Resultado esperado: o relatório mostra o que precisa de migração no seu fluxo. Se não aparecer, confira se a versão é a 2.39 ou mais recente.
2. Comece pelo agente de WhatsApp, se ele existir. Procure os nós de agente abaixo da versão 2 e os modos antigos de agente. Ajuste cada um à mão. Resultado esperado: o fluxo sem nós de agente antigos.
3. Rode o agente com mensagens reais de teste antes de colocar no ar. Resultado esperado: as respostas batem com o que você quer, já com a política de segurança de conteúdo ligada.

## O que conferir

- Confira a versão antes de tudo. O relatório de migração só aparece a partir da 2.39, então uma versão anterior deixa você sem esse ponto de partida.
- Migração automática não existe para os nós de agente abaixo da versão 2 nem para os modos antigos de agente. O ajuste é manual, e pode ser demorado se o fluxo tiver vários nós.
- Fluxo que já funcionava pode se comportar diferente depois da troca. Só o teste com mensagens reais mostra isso.
- A política de segurança de conteúdo já vem ligada por padrão. Não espere que as respostas do agente sejam iguais às de antes sem testar.
- Fato e hipótese: o post oficial trata da versão 3 e da migração. O exemplo de WhatsApp mostra uma montagem possível, não garante como o seu fluxo vai se comportar. Revise você mesmo as respostas do agente antes de deixá-lo atender clientes.

## Glossário

- n8n: ferramenta que liga apps e serviços por meio de fluxos automáticos.
- Fluxo: sequência de passos que roda sozinha quando algo acontece.
- Nó: cada peça de um fluxo, com função própria.
- Nó de agente de IA: peça do fluxo que conversa com um modelo de linguagem.
- Modelo de linguagem: sistema de IA que gera texto em resposta a uma entrada.
- Migração: ajuste que põe um fluxo ou nó no formato da versão nova.
- Migração automática: ajuste que a própria ferramenta faz, sem intervenção manual.
- API oficial do WhatsApp Business: canal oficial do WhatsApp para empresas trocarem mensagens com clientes.
- Webhook: endereço que recebe dados de outro sistema assim que eles acontecem.
- Chatwoot: caixa de atendimento humano, onde uma pessoa assume a conversa.
- Docker Hub: repositório onde se baixam imagens prontas de software para instalação com Docker.
- GitHub: plataforma onde projetos de software ficam publicados, com suas versões (releases).
- Política de segurança de conteúdo: regra que controla o conteúdo que o agente gera ou recebe; passou a valer por padrão na versão 3.

## Para onde ir depois

- Post oficial da comunidade n8n sobre a versão 3 estável: https://community.n8n.io/t/n8n-version-3-is-now-stable/333164
- Releases oficiais do n8n no GitHub: https://github.com/n8n-io/n8n/releases
- Próximo passo: abra o relatório de migração no seu n8n e liste os nós de agente antigos do seu fluxo. Depois, pratique o ajuste de um nó por vez e teste cada um com mensagens reais.
