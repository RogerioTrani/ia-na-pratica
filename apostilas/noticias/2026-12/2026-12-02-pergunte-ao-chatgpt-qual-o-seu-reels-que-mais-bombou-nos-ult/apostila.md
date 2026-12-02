# Pergunte ao ChatGPT qual o seu Reels que mais bombou nos últimos 30 dias

_2026-12-02 · noticia_

Esta apostila explica como ligar o Claude ao seu Instagram e ao Google Drive para ler métricas, responder mensagens diretas e agendar posts. Você vai entender o que é um conector MCP e por que a forma de conexão define o que dá para automatizar. Também vai conhecer os três caminhos existentes: ferramenta parceira com métricas e agendamento, ferramenta só de leitura e servidor técnico ligado à API da Meta. No fim, você terá os passos para escolher o caminho certo, os comandos exatos e os cuidados para não colocar a sua conta em risco.

## O fato

O Claude pode se conectar à sua conta do Instagram e ao seu Google Drive. Com essa ligação, ele lê as métricas do perfil, aponta quais publicações funcionaram, ajuda a responder mensagens diretas e agenda posts usando arquivos guardados no Drive, com legenda.

Segundo a divulgação, a conexão é feita pela API oficial da Meta ou por ferramentas parceiras homologadas. O ponto central é esse: a integração foi apresentada como dentro das regras da plataforma, sem automação pirata que possa colocar a sua conta em risco.

Fonte: <https://claude.com>

## Por que isso importa

![Assistente, conector MCP, API e conta: a ponte que liga o Claude ao Instagram.](figuras/02-por-que-isso-importa.png)

_Assistente, conector MCP, API e conta: a ponte que liga o Claude ao Instagram._

Para entender a novidade, é preciso saber o que é um conector MCP. MCP é um protocolo aberto que permite a um assistente de IA, como o Claude, conversar com ferramentas externas: um arquivo guardado no Drive, a conta de uma rede social, uma planilha. Cada ponte que liga o assistente a um serviço externo é chamada de conector ou servidor MCP.

A API é a porta oficial que um serviço deixa aberta para outros programas. No caso do Instagram, a Meta oferece a Graph API, que permite ler dados da conta e publicar conteúdo. Quando o Claude se conecta por essa porta, a conta segue as regras de uso da própria Meta.

O que muda para você é que o caminho da conexão decide o que dá para fazer. Algumas ferramentas só leem dados. Outras leem e também agendam. E há ainda a via técnica, que dá mais controle, mas exige mais trabalho. Escolher bem é o primeiro passo para usar a integração sem susto.

Fonte: <https://modelcontextprotocol.io/>

## Ler métricas e apontar o que funciona

Com a conexão ativa, você pode fazer perguntas sobre a sua conta em linguagem comum. Por exemplo, perguntar qual reel trouxe mais seguidores no mês. O Claude responde com base nos dados reais do perfil, sem que você precise exportar uma planilha.

Na resposta, ele cruza alcance, retenção e engajamento. Isso ajuda a comparar publicações e a decidir o que vale repetir. Você consegue essa leitura em segundos, em vez de abrir o painel, copiar números e comparar um por um.

Atenção ao limite: os dados mostram o que aconteceu no passado. Eles não garantem que o próximo post vai viralizar. Use a análise como indicação para testar, não como certeza.

Fonte: <https://developers.facebook.com/documentation/instagram-platform/content-publishing>

## Agendar posts a partir do Google Drive

![Do arquivo no Drive à fila de agendamento, com a sua aprovação no fim.](figuras/04-agendar-posts-a-partir-do-google-drive.png)

_Do arquivo no Drive à fila de agendamento, com a sua aprovação no fim._

O agendamento usa o conector oficial do Google Drive, disponível no diretório de conectores do Claude. Depois de ligado, o conector permite que o Claude acesse a pasta que você escolher e pegue o arquivo de vídeo ou o carrossel que você quer publicar.

Com o arquivo em mãos, o Claude escreve a legenda no seu tom e envia a publicação para a fila de agendamento. Você não precisa subir cada arquivo manualmente, e a rotina deixa de depender de você lembrar de cada post.

Antes de publicar, você aprova. A legenda gerada é um rascunho e deve ser revisada por você, principalmente quando envolve preço, promessa ou dado sobre o negócio.

Fonte: <https://support.claude.com/en/articles/10166901-use-google-workspace-connectors>

## Responder mensagens diretas

Outra função citada é a caixa de entrada. Quando alguém comenta uma palavra-chave, como INFORMACAO, o Claude pode responder por mensagem direta com a informação pedida. Depois, segue com uma pergunta para avançar a conversa.

Esse modelo é o mesmo que ferramentas de automação de DM, como o ManyChat, fazem. A diferença está em como o assistente monta a resposta, que pode variar a cada conversa. Por isso, a mensagem precisa ser conferida antes de ir para o público, principalmente quando envolve oferta ou dado de cliente.

## Os três caminhos de conexão

Hoje existem três formas práticas de conectar o Instagram ao Claude. A escolha depende de três coisas: se você quer só ler dados ou também agendar, quanto controle quer ter e quanto está disposto a configurar.

O primeiro caminho usa ferramentas parceiras da Meta, que já leem métricas e agendam posts. É o mais simples para quem publica com frequência. O segundo caminho é só leitura, para analisar dados públicos da conta. O terceiro é técnico: um servidor open source ligado direto à Graph API da Meta, instalado por linha de comando.

Fonte: <https://www.facebook.com/business/marketing-partners>

## Caminho 1: ferramentas parceiras

Este caminho usa ferramentas parceiras homologadas que já trazem métricas e agendamento. Entre as citadas estão o Metricool e o Reportei. O Metricool tem página própria explicando como agendar posts no Instagram com o Claude. A referência de agendamento com IA para o Reportei está em https://www.agenciamestre.com/inteligencia-artificial/agendar-posts-com-ia/.

Como a ferramenta é de terceiros, você conecta a sua conta pela plataforma parceira e segue as regras dela. Isso costuma ser o caminho de menos trabalho, com a contrapartida de depender de um serviço externo.

- Ferramentas: Metricool ou Reportei.
- Faz: métricas e agendamento de posts.
- Quando escolher: quando você quer praticidade e publica com frequência.

Fonte: <https://metricool.com/pt/agendar-posts-instagram-claude/>

## Caminho 2: leitura com HasData

A HasData oferece um servidor MCP para Instagram focado em análise de dados públicos. Ela serve para ler o perfil e as métricas públicas com o Claude. Ela não agenda posts e não publica nada.

Escolha este caminho quando o seu objetivo é só acompanhar números e entender o desempenho. Se você também quer publicar, o primeiro ou o terceiro caminho é o indicado.

- Ferramenta: HasData Instagram MCP.
- Faz: leitura de perfil e métricas públicas.
- Não faz: agendamento ou publicação.
- Pacote: https://www.npmjs.com/package/@hasdata/instagram-mcp

Fonte: <https://www.npmjs.com/package/@hasdata/instagram-mcp>

## Caminho 3: servidor MCP direto na API da Meta

O terceiro caminho liga o Claude diretamente à Graph API da Meta, por meio do pacote @mcpware/instagram-mcp. É um servidor open source com 23 ferramentas conectadas à Graph API oficial. Ele dá mais controle sobre o que o Claude faz, mas exige que você trabalhe no terminal.

O comando abaixo adiciona o servidor ao Claude Code. A parte npx -y faz o Node.js baixar e rodar o pacote sem pedir confirmação. Copie a linha exatamente como está.

- Requisito: Claude Code instalado para usar o comando de CLI.
- Origem oficial: repositório no GitHub indicado na fonte.

```
claude mcp add instagram -- npx -y @mcpware/instagram-mcp
```

Fonte: <https://github.com/mcpware/instagram-mcp>

## Instalação alternativa por npm

Se você preferir instalar o pacote antes de usá-lo, pode fazê-lo pelo npm. A instalação global deixa o pacote disponível no seu computador. Depois, a configuração do Claude precisa apontar para ele.

Use este caminho se você quer controlar a versão instalada. Para quem só quer conectar rápido, o comando de linha única da seção anterior basta.

```
npm install -g @mcpware/instagram-mcp
```

Fonte: <https://github.com/mcpware/instagram-mcp>

## O que muda para você

![Antes: painel, números e upload manual. Depois: perguntas ao Claude e você aprova.](figuras/11-o-que-muda-para-voce.png)

_Antes: painel, números e upload manual. Depois: perguntas ao Claude e você aprova._

Exemplo: você publica três vezes por semana e gasta uma parte do dia abrindo o painel, comparando números e subindo arquivos um por um. Com o Claude conectado ao Drive e a uma ferramenta de métricas, você pergunta qual publicação funcionou, pede a legenda e manda o arquivo para a fila. Você ainda aprova cada post, mas deixa de executar o trabalho braçal.

Exemplo: você tem uma palavra-chave que as pessoas comentam para receber informação. A resposta por mensagem direta é montada pelo Claude, e você confere o texto antes de ativar a resposta para o público.

Antes de escolher, decida o que você quer automatizar. Se for só análise, a leitura basta. Se for agendar, precisa de um caminho com agendamento. Se quiser controle total, a via técnica é a indicada.

## O que fazer hoje

1. Escolha o caminho. Escolha ferramenta parceira para praticidade com agendamento, HasData para só leitura ou o servidor da Meta para controle técnico. Resultado esperado: você sabe qual dos três caminhos atende ao que você quer fazer.
2. Se for usar o Google Drive, abra o diretório oficial de conectores do Claude em https://claude.com/marketplace/connectors-plugins e localize o conector oficial do Google Drive. Resultado esperado: você encontra o conector e consegue ativá-lo na sua conta do Claude.
3. Se for usar a via técnica, abra o terminal onde o Claude Code está instalado e cole a linha de comando da seção do Caminho 3. Resultado esperado: o servidor instagram passa a constar na configuração do Claude Code.
4. Teste com uma pergunta simples sobre a sua conta, como qual publicação teve mais alcance no mês. Resultado esperado: o Claude responde com dados da conta, não com estimativas genéricas.

Fonte: <https://claude.com/marketplace/connectors-plugins>

## O que conferir

O primeiro cuidado é a forma de conexão. Use a API oficial da Meta ou ferramentas parceiras homologadas. Evite qualquer automação que prometa atalhos fora dessas vias, porque ela pode colocar a sua conta em risco.

O segundo cuidado é a origem do que você instala. No caminho técnico, confira se o pacote é o oficial indicado no repositório do GitHub antes de rodar qualquer comando. Antes de confiar, veja se a fonte é o endereço indicado nesta apostila.

O terceiro cuidado é a revisão humana. Legendas, respostas de mensagem direta e qualquer conteúdo que envolva preço, promessa ou dado de cliente devem ser lidos por você antes de sair. A aprovação é a sua última barreira.

Por fim, lembre-se do que cada caminho faz. A ferramenta só de leitura não agenda. A integração de métricas não garante resultado. O que o Claude mostra é o histórico da conta, não uma previsão.

Fonte: <https://www.facebook.com/business/marketing-partners>

## Glossário

- MCP: protocolo que permite ao Claude conversar com ferramentas e serviços externos.
- Conector: ponte pronta que liga o Claude a um serviço, como o Google Drive.
- Servidor MCP: programa que faz a ponte entre o Claude e uma API ou serviço.
- API: porta oficial que um serviço oferece para que outros programas leiam ou enviem dados.
- Graph API: interface da Meta que dá acesso aos dados e às funções das contas de Instagram e Facebook.
- Ferramenta parceira homologada: serviço de terceiros reconhecido pela Meta como parceiro oficial.
- Open source: software com código aberto, que qualquer pessoa pode examinar.
- Terminal: janela de texto em que se digitam comandos para o computador.
- npx: comando do Node.js que roda um pacote sem precisar instalá-lo antes.
- Direct: sistema de mensagens privadas do Instagram.

## Para onde ir depois

O próximo passo é ler a documentação oficial dos conectores do Claude em https://code.claude.com/docs/en/mcp e o protocolo MCP em https://modelcontextprotocol.io/. Assim você entende como novos conectores são adicionados e quais permissões eles pedem.

Para a via da Meta, leia a documentação oficial da Instagram Platform e da Content Publishing API em https://developers.facebook.com/documentation/instagram-platform/content-publishing. Para o conector do Google Drive, a referência é o guia oficial do Claude Help Center e a documentação do servidor MCP do Google Drive.

Pratique com uma conta de teste ou com uma publicação já feita. Comece por perguntas de leitura, depois teste o agendamento com um arquivo só, e só então amplie a rotina.

Fonte: <https://code.claude.com/docs/en/mcp>

## Além do vídeo

- Sistema completo de venda pelo Direct, com a sequência de perguntas que avança a conversa até a oferta.
- Comparação detalhada com o ManyChat e suas funções de automação de DM.
