# De 28% a 96% em código sem trocar de modelo

_2026-12-29 · noticia_

A Google DeepMind mostrou, num post técnico de 25 de março de 2026, que o acerto de um agente de código pode saltar de 28% para 96% sem trocar de modelo: deu a ele um skill e ferramentas para ativá-lo e buscar a documentação. A apostila explica o que é a lacuna de conhecimento, o que o skill gemini-api-dev entrega, como as ferramentas activate_skill e fetch_url funcionam e o que a prova de 117 pedidos mediu de fato. Você vai entender por que o ganho aparece no modelo com raciocínio forte e é bem menor na série 2.5, e por que a atualização manual do skill é o calcanhar de Aquies do método. No fim, você sabe instalar o skill no seu projeto pelo comando oficial, conferir em que ferramenta cada caminho se aplica e montar a sua própria prova caseira de 20 tarefas para medir o efeito no seu agente.

## O fato

Em 25 de março de 2026, a Google DeepMind publicou no Google Developers Blog o texto "Closing the knowledge gap with agent skills", descrevendo um skill, uma folha de instruções que o agente lê antes de trabalhar, escrito para quem constrói aplicações com a API do Gemini. A empresa não retreinou o modelo: no teste, ele recebeu o skill, a instrução de sistema da Gemini CLI e duas ferramentas, para ativar o skill e baixar a documentação. Nas mesmas tarefas, a taxa de acerto foi de 28% a 96%; no detalhe publicado, de 28,2% para 96,6%.

O skill está aberto no GitHub em google-gemini/gemini-skills e é instalado com um único comando, pela CLI de skills da Vercel. A própria equipe descreve o resultado como encorajador e admite, no mesmo post, dois limites: o número alto depende de modelo com raciocínio forte e o skill não se atualiza sozinho.

A leitura independente do anúncio resume o valor do trabalho em outro lugar: não está em a Google ter publicado "mais um skill", e sim em expor um problema antigo e frequentemente subestimado, o conhecimento de engenharia envelhece, enquanto a capacidade dos modelos continua aumentando.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## Por que isso importa: a lacuna de conhecimento

Um modelo de linguagem aprende num instante e congela nesse instante. Bibliotecas, SDKs e boas práticas de código não param: saem pacotes novos todos os dias e práticas mudam sem anúncio. O post chama essa distância de lacuna de conhecimento e diz que ela é um problema que o modelo, sozinho, não resolve.

A Google DeepMind cita dois casos em que isso aparece por dentro: os próprios modelos não sabem nada sobre si mesmos no momento em que foram treinados, e não percebem mudanças sutis de boa prática, o post dá como exemplo a circulação de pensamento, a técnica de thought signatures, nem mudanças de SDK. Traduzindo para o dia a dia: o agente escreve um código correto para uma versão que já era.

Existia mais de um remendo possível antes disso. O post menciona ferramentas de busca na web e serviços MCP dedicados como caminhos conhecidos, e posiciona o skill como uma alternativa extremamente leve, potencialmente eficaz, que qualquer mantenedor de SDK pode adotar, não só quem treina o modelo. É essa parte que torna o assunto maior do que o produto.

A leveza é o ponto: Nada de re-treinar, nada de serviço novo no meio do caminho. É texto entrando no projeto. O custo dessa leveza aparece depois, na atualização, e é por isso que a notícia vale a leitura completa e não só o número.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## O que vem no skill

O skill gemini-api-dev foi construído para ajudar agentes de código que trabalham com a API do Gemini, e o post lista exatamente quatro peças no conteúdo dele. Trata-se de um conjunto básico de instruções primitivas, sem dicas de estilo extensas, que empurra o agente na direção dos modelos e SDKs atuais.

A peça mais importante é a última, e é ela que segura o resto em pé. Ao listar os portais de entrada da documentação como fontes da verdade, o skill manda o agente buscar informação fresca na fonte em vez de confiar no que decorou no treinamento. O skill vira um mapa, não uma enciclopédia.

- Explica o conjunto de recursos da API em linhas gerais, para o agente saber o que existe antes de escolher por onde ir.
- Descreve os modelos e os SDKs atuais de cada linguagem, o que resolve o caso clássico de usar um pacote que já foi substituído.
- Mostra código de exemplo básico para cada SDK, dando um ponto de partida funcional em vez de um padrão inventado.
- Lista os portais de entrada da documentação como fontes da verdade, a parte que transforma instruções fixas em consulta viva.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## Como o skill é ligado: activate_skill e fetch_url

Não basta o arquivo existir no projeto; é preciso dar ao modelo como usá-lo. Na avaliação descrita no post, o modelo recebe a mesma instrução de sistema que o Gemini CLI usa e ganha duas ferramentas.

A primeira é activate_skill, que aciona o texto do skill no momento em que o agente precisa dele. A segunda é fetch_url, que baixa a página da documentação oficial na hora. Juntas, elas fazem o agente parar de consultar a memória e passar a consultar a fonte viva: o skill diz o que existe e onde procurar, o fetch_url traz o que está escrito lá hoje.

Isso explica por que o ganho não é uniforme. Um modelo que não sabe planejar a própria consulta, que não tem raciocínio forte, recebe o mapa mas não percorre o caminho. A mesma folha de instruções rende pouco em modelos mais antigos e rende muito nos mais recentes, e a tabela da seção seguinte mostra essa diferença em números.

- Activate_skill: ferramenta que liga o texto do skill durante a conversa.
- Fetch_url: ferramenta que baixa a página da documentação oficial quando o agente precisa dela.
- Instrução de sistema: A mesma usada pelo Gemini CLI, aplicada ao modelo nos testes.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## A prova: 117 pedidos que geram código

A equipe montou um banco de provas com 117 pedidos que geram código em Python ou TypeScript usando os SDKs do Gemini. Os pedidos cobrem várias categorias, entre elas: tarefas de agente de código, construção de chatbot, processamento de documento, conteúdo em streaming e um conjunto de recursos específicos do pacote.

Cada pedido foi rodado de duas maneiras: No modo "vanilla", pedindo direto ao modelo, e com o skill ativado. A comparação entre as duas corridas é o que produz os números de acerto.

A regra de falha é dura e define o que "acertar" significa aqui: um pedido conta como falha se o código usar um dos SDKs antigos do Gemini. Não basta o programa rodar, tem de usar a biblioteca atual, no padrão atual. Ao ler qualquer percentual desta apostila, lembre que ele mede isso, e não "o código ficou bom".

- 117 pedidos que geram código em Python ou TypeScript com os SDKs do Gemini.
- Categorias, entre outras: agente de código, chatbot, processamento de documento, streaming e recursos específicos do SDK.
- Duas corridas por pedido: Modo "vanilla" e modo com o skill ativado.
- Critério de falha: Usar um SDK antigo do Gemini conta como erro.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## Os números

![No banco de 117 pedidos: 28,2% sem o skill contra 96% com o skill no Gemini 3.1 Pro.](figuras/06-os-numeros.png)

_No banco de 117 pedidos: 28,2% sem o skill contra 96% com o skill no Gemini 3.1 Pro._

Os percentuais abaixo vêm da avaliação da própria equipe, no banco de 117 pedidos, medindo acerto sob o critério de falha descrito acima. Eles não dizem nada sobre o seu projeto: a sua mistura de tarefas, o seu modelo e a sua configuração de ferramentas podem render outro resultado. O que eles sustentam é a direção e o tamanho do efeito.

- 6,8% é a taxa de acerto sem o skill no Gemini 3.0 Pro e no 3.0 Flash, comparado com eles mesmos com o skill ligado.
- 28% é a base do Gemini 3.1 Pro sem o skill; o valor detalhado publicado para essa base é 28,2%.
- 96% é o acerto com o skill no Gemini 3.1 Pro, com o detalhe publicado em 96,6%, o par 28% a 96% é a mesma comparação, na forma arredondada.
- 87% é o acerto com o skill no Gemini 3 Flash, segundo o README do repositório oficial.
- 95% é a taxa de acerto da categoria mais fraca, uso do SDK, no melhor modelo do teste, o gemini-3.1-pro-preview; as demais categorias foram bem.
- A série 2.5 também melhora com o skill, mas em escala bem menor, a diferença de tamanho é o achado, não um número isolado.
- O post não apresenta esses resultados como algo que valha para qualquer modelo ou qualquer tarefa: ele os amarra ao modelo com raciocínio forte e a pedidos de código com os SDKs do Gemini.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## O prompt que derrubou todos os modelos

Na categoria uso do SDK, a mais fraca do teste, o post explica que não há um motivo único para as falhas: os pedidos que falharam cobrem tarefas variadas, algumas difíceis ou pouco claras, e, vale notar, incluem pedidos que exigem explicitamente modelos Gemini 2.0.

O exemplo publicado abaixo falhou em todos os modelos. Leia e note o tamanho da ambiguidade: o usuário descreve um sintoma, chuta a causa, quer desligar o comportamento e nunca diz qual versão do pacote está usando de verdade. Um prompt assim não testa só o conhecimento do SDK: testa a capacidade do agente de pedir esclarecimento antes de escrever código. É o tipo de tarefa que um skill de instruções não conserta sozinho.

```
When I use the Python api with the gemini 2.0 flash model, and when the output is quite long, the returned content will be an array of output chunks instead of the whole thing. i guess it was doing some kind of streaming type of input. how to turn this off and get the whole output together
```

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## O limite: o skill não se atualiza sozinho

O próprio time admite o problema: Hoje não existe uma história de atualização boa para skill, o caminho é o usuário atualizar manualmente. Quando a biblioteca muda, alguém precisa instalar o texto de novo. Enquanto ninguém faz isso, o agente continua lendo instrução antiga dentro do seu projeto.

A equipe vai direto ao ponto sobre o risco: no longo prazo, isso deixa informação velha de skill no espaço de trabalho do usuário, fazendo mais mal do que bem. Um skill desatualizado é pior que nenhum skill, porque ele dá ao agente uma confiança mal colocada: o texto parece oficial, está no projeto e está errado.

É por isso que a investigação continua em outras frentes. O post cita o trabalho da Vercel mostrando que a instrução direta via AGENTS.md pode ser mais eficaz que usar skills, e diz que a equipe estuda outras formas de fornecer conhecimento vivo dos SDKs, como usar MCPs diretamente para a documentação, sem o arquivo no meio.

Exemplo: Se uma biblioteca lança uma mudança de API na terça e o seu skill foi instalado na sexta da semana anterior, todo código gerado até você rodar a instalação de novo parte de um mapa que já não descreve o território. O desempenho de 96,6% (antes, 28,2%) depende de um texto que só vale até a próxima versão.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## O que fazer hoje: instalando o skill no projeto

![Três passos: abrir o terminal na raiz do projeto, rodar o comando, baixar o skill.](figuras/09-o-que-fazer-hoje-instalando-o-skill-no-p.png)

_Três passos: abrir o terminal na raiz do projeto, rodar o comando, baixar o skill._

A instalação não troca modelo nem exige serviço novo: é texto entrando no projeto. Os comandos vêm do repositório oficial e do anúncio, copiados exatamente como aparecem, e a instalação é feita pela CLI de skills da Vercel.

1. Abra o terminal na raiz do projeto onde o seu agente de código trabalha, para que o skill fique disponível naquele ambiente. Resultado esperado: o terminal aponta para o repositório do seu projeto.
2. Rode o comando de instalação abaixo. Resultado esperado: a CLI baixa o skill gemini-api-dev do repositório google-gemini/gemini-skills e o instala no ambiente global.
3. Para escolher com calma antes de instalar, rode a variante com --list, que abre a navegação interativa pelos skills disponíveis. Resultado esperado: a lista dos skills do repositório, com o nome e a descrição de cada um.
4. Reabra o assistente de código e confirme que ele reconhece o skill. Resultado esperado: o agente é capaz de citar o conteúdo do skill e chamar a ferramenta que o ativa ao responder uma pergunta sobre a API do Gemini.
5. Rode de novo uma tarefa que você sabe que ele errava. Resultado esperado: o código gerado aponta para o SDK atual e o agente declara que foi consultar a documentação, em vez de responder de memória.

```
# Install with Vercel skills
npx skills add google-gemini/gemini-skills --skill gemini-api-dev --global
```

Fonte: <https://github.com/google-gemini/gemini-skills>

## Outros caminhos de instalação

Quem não usa a CLI da Vercel tem atalhos equivalentes. O Context7 faz a mesma instalação por outra ferramenta. No Antigravity, os skills do Gemini já vêm junto, em Customizations, na área de plugins do Google, e podem ser instalados pela linha de comando.

O repositório também traz as linhas para Claude Code, Cursor e OpenAI Codex, cada uma na sua própria CLI de plugins. São o mesmo conteúdo chegando por portas diferentes: instale pela porta que a sua ferramenta já usa, em vez de tentar instalar por todas.

- Context7: Instala o skill específico pela CLI do Context7.
- Antigravity: Já traz os skills embutidos, localizados em Customizations e na área de plugins do Google, com instalação opcional pela AGY CLI.
- Claude Code: Dois comandos, primeiro para registrar a fonte do marketplace e depois para instalar o plugin.
- Cursor: Instalação direta pelo diretório de plugins do editor ou pelo comando de plugin.
- OpenAI Codex: Dois comandos, primeiro para adicionar a fonte do marketplace e depois para instalar o plugin.

```
# Install with Context7 skills
npx ctx7 skills install /google-gemini/gemini-skills gemini-api-dev
# Install it directly
agy plugin install https://github.com/google-gemini/gemini-skills
# Register the marketplace
/plugin marketplace add google-gemini/gemini-skills
# Install the plugin
/plugin install gemini-skills@gemini-skills
/add-plugin google-gemini/gemini-skills
# Add the marketplace source
codex plugin marketplace add https://github.com/google-gemini/gemini-skills
# Install the plugin
codex plugin add gemini-skills@gemini-skills
```

Fonte: <https://github.com/google-gemini/gemini-skills>

## As outras skills do repositório

O gemini-api-dev é o skill que foi medido na prova, mas o repositório é uma biblioteca de skills para a API do Gemini, o SDK e a interação entre modelos e agentes. Conhecer o restante importa porque um skill só ajuda no recorte que ele cobre: instalar o errado dá a impressão de que o método não funciona.

Um recado prático que está no próprio repositório: o skill vertex-ai-api-dev mudou de lugar e hoje fica em skills/cloud/gemini-api, dentro de google/skills. Se você seguiu algum endereço antigo, é exatamente esse o tipo de coisa que exige reconfirmar a fonte antes de instalar.

- Gemini-api-dev: o skill medido na prova; cobre a API do Gemini, incluindo Interactions API e Decisions API, em Python e TypeScript.
- Gemini-api-cli: para chamar a API do Gemini pelo terminal com a ferramenta gemini-api.
- Gemini-embeddings-rag: para montar busca aumentada por recuperação com embeddings do Gemini e File Search.
- Gemini-live-api-dev: para aplicações de áudio e vídeo em tempo real, nos dois sentidos, com a Live Interactions API.
- Gemini-omni-flash-api: skill especializado em geração e edição de vídeo com o Gemini Omni 1.2 Flash.
- Genie-4-live-world: para geração e simulação de mundos interativos em 3D e vídeo em tempo real com o Genie 4.
- Para ver os nomes exatos antes de instalar, use a navegação interativa: npx skills add google-gemini/gemini-skills --list

Fonte: <https://github.com/google-gemini/gemini-skills>

## O que muda para você

Imagine que o seu agente insiste em gerar código para uma biblioteca que você já atualizou há meses. O instinto é trocar de modelo, pagar mais caro e ver o acerto quase não sair do lugar, porque o problema nunca foi a capacidade de raciocinar, foi a informação que ninguém passou a ele.

A jogada que a notícia ensina é mais barata e mais geral: dar ao agente um mapa curto, com quatro partes, o que a API cobre, os modelos e SDKs atuais, um exemplo de código por SDK e os portais de entrada da documentação, e as ferramentas para seguir esse mapa até a fonte. O caso da Google mostra o tamanho do efeito num recorte fechado; o resto é trabalho seu.

Para você, a mudança é de método, não de fornecedor. Se um skill bem escrito de uma empresa vale 68 pontos percentuais de acerto na prova dela, um mapa da sua própria ferramenta, escrito por quem conhece onde o agente tropeça, tem chance de mexer o seu número também. E o mapa precisa de data e de dono, porque nada nele se atualiza sozinho.

Há um ganho colateral de segurança operacional: quanto mais o agente consulta a documentação em vez da memória, menos ele inventa nomes de função e parâmetros. Mas isso vale só para o recorte coberto pelo texto instalado, fora dele, você continua dependendo do que o modelo sabe, ou acha que sabe.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## O exercício das 20 tarefas

O post traz uma prova com 117 pedidos. Você não precisa montar nada parecido para saber se o efeito aparece no seu projeto: uma lista curta e honesta das suas tarefas já responde, e o próprio anúncio termina convidando a experimentar.

1. Liste 20 tarefas que o seu agente erra hoje, nas suas palavras, do jeito que você realmente pediria. Resultado esperado: 20 linhas de texto, sem filtrar as ambíguas, porque elas também contam.
2. Rode as 20 tarefas do estado atual e anote quantas passam. Resultado esperado: um número de referência, que é a sua base, o equivalente ao 6,8% e ao 28% da tabela da Google, no seu recorte.
3. Escreva um mapa curto da sua ferramenta como ela é agora, nas quatro partes que o post usa: o que a API cobre em linhas gerais, os modelos e SDKs atuais, um exemplo de código e a lista dos portais da documentação oficial. Resultado esperado: um texto de instruções no projeto, apontando para a fonte em vez de responder de cabeça.
4. Ative o mapa com as ferramentas equivalentes às da avaliação: uma que aciona o texto do skill e outra que baixa a página da documentação na hora. Resultado esperado: o agente declara que consultou a documentação antes de escrever o código.
5. Rode as mesmas 20 tarefas de novo, com o mapa ligado, e compare com a anotação do passo 2. Resultado esperado: você tem dois números e a diferença entre eles.
6. Comece pelo modelo com raciocínio forte. Resultado esperado: se o ganho aparecer em algum lugar, ele aparece primeiro aí, nos modelos mais antigos a melhora vem bem menor, e testar neles primeiro pode fazer você abandonar a ideia antes de ela funcionar.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## Teste de pronto

O critério de aprovação da avaliação da Google serve de régua para a sua conferência: contar como falha o uso de um SDK antigo é uma definição estrita, e é ela que você quer reproduzir. Um código que roda e está errado não passou.

- [ ] O agente nomeia o skill e chama a ferramenta que o ativa quando a pergunta é sobre a API. Se ele responde sem mencionar o texto, o skill não está ligado.
- [ ] O código gerado usa o SDK atual, e não um pacote antigo. Pelo critério da prova, SDK antigo é falha, mesmo com o programa funcionando.
- [ ] Em algum momento da resposta aparece a consulta à documentação oficial, com a página de onde a informação veio. Resposta sem fonte é resposta de memória.
- [ ] A pergunta que não tem resposta no skill é devolvida como esclarecimento ou como busca na documentação, e não preenchida com um palpite.
- [ ] Nas 20 tarefas do exercício, o total de acertos com o mapa ligado é maior que o total do estado anterior, e você sabe em quais tarefas a diferença veio.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## O que conferir antes de confiar

Os números desta apostila vêm da avaliação que a própria equipe descreve no anúncio e no repositório, no banco de 117 pedidos e com o critério de falha que ela definiu. Eles valem para aquele conjunto de tarefas de código com os SDKs do Gemini, rodadas nos modelos citados, e não são uma promessa para o seu projeto.

Some a isso uma ressalva que a própria equipe levanta: a simplicidade do skill é uma vantagem enorme, mas hoje a atualização é manual, e instrução velha no espaço de trabalho pode fazer mais mal do que bem. Trate o arquivo como dependência com versão, porque é isso que ele é.

- Data e versão do texto instalado: Anote quando você rodou a instalação e reconfirme o repositório antes de confiar no conteúdo depois de uma mudança de biblioteca.
- Ferramentas necessárias: O resultado depende de o agente ter activate_skill e fetch_url ligados, com a mesma instrução de sistema do Gemini CLI. Skill instalado sem ferramenta de consulta não entrega a parte viva.
- Requisito de modelo: A série 2.5 melhora, mas longe do salto do 3. Não espere 28% a 96% num modelo mais antigo.
- O repositório declara que não é um produto oficialmente suportado pelo Google e que o projeto não é elegível para o programa de recompensas por vulnerabilidades de código aberto do Google. Isso muda a sua régua de suporte, não a qualidade do texto.
- Endereço que mudou de lugar: O skill vertex-ai-api-dev foi movido para skills/cloud/gemini-api em google/skills. Links antigos de skill merecem reconfirmação.
- Cuidado com a atribuição cruzada: 95% é a categoria mais fraca do melhor modelo, 87% é o Gemini 3 Flash e 96,6% é o detalhe do 3.1 Pro. São recortes diferentes e não são intercambiáveis.
- O que é fato e o que é hipótese: Os percentuais e o desenho da prova são fato publicado; a direção de servir a documentação ao vivo por MCP é investigação em curso, anunciada como estudo, não como produto.
- Falta de clareza no pedido é parte do teste: os erros da categoria uso do SDK incluem tarefas difíceis ou obscuras, e um skill não conserta enunciado mal especificado.

Fonte: <https://github.com/google-gemini/gemini-skills>

## Glossário

- Skill: Folha de instruções que o agente lê antes de tocar no projeto; técnica leve para adicionar contexto relevante a agentes.
- Lacuna de conhecimento: Distância entre o instante em que o modelo foi treinado e o estado atual das bibliotecas, SDKs e boas práticas.
- SDK: Conjunto de ferramentas e bibliotecas que permite chamar uma API a partir de uma linguagem de programação.
- Activate_skill: ferramenta que aciona o texto do skill durante a conversa com o agente.
- Fetch_url: ferramenta que baixa a página da documentação oficial no momento em que o agente precisa.
- Modo vanilla: Pedir direto ao modelo, sem skill e sem ferramentas extras, a condição de comparação dos testes.
- Taxa de acerto: Fração dos pedidos da prova que passou no critério definido, aqui contando como falha o uso de SDK antigo.
- Banco de provas (harness): Conjunto de pedidos montado para medir desempenho; o da Google tem 117 pedidos.
- Streaming: Conteúdo entregue em pedaços, chegando aos poucos, em vez de uma resposta inteira de uma vez.
- MCP: Protocolo que conecta o agente a serviços externos; no post, aparece como caminho para servir a documentação ao vivo.
- AGENTS.md: Arquivo de instruções diretas no repositório; a equipe cita o trabalho da Vercel indicando que ele pode ser mais eficaz que o skill.
- Raciocínio forte (reasoning): Capacidade do modelo de trabalhar a resposta em etapas antes de escrever; é o que faz o texto do skill render.
- Thought circulation: Mudança sutil de boa prática citada no post como exemplo do que o modelo não percebe, por ter sido treinado antes.
- Gemini CLI: Ferramenta de linha de comando do Gemini, cuja instrução de sistema foi reutilizada na avaliação.
- Interactions API e Decisions API: Camadas da API do Gemini cobertos pelo skill gemini-api-dev.
- Vercel skills CLI e Context7: Duas ferramentas de linha de comando que instalam skills, cada uma pelo seu comando.
- Busca aumentada por recuperação (RAG): Técnica de recuperar informação relevante para embasar a resposta; é o assunto do skill gemini-embeddings-rag.

Fonte: <https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills>

## Para onde ir depois

Depois de instalar e medir, o passo seguinte é sair do modo consumidor e escrever o seu próprio mapa, que é a lição transferível da notícia. Os endereços abaixo são os documentos de onde os fatos desta apostila vieram.

- Leia o anúncio completo da Google DeepMind, com as tabelas e os exemplos de falha: https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills
- Abra o repositório e leia a descrição de cada skill antes de instalar: https://github.com/google-gemini/gemini-skills
- Consulte a documentação oficial de configuração de assistentes de código com MCP e skills da API do Gemini: https://aistudio.google.com/docs/coding-agents.md
- Navegue pelos skills do repositório sem instalar nada: npx skills add google-gemini/gemini-skills --list
- Pratique o exercício das 20 tarefas nesta semana e guarde os dois números, antes e depois, com a data da instalação.
- Reinstale o skill sempre que a biblioteca que ele descrever lançar mudança, e marque no arquivo a versão que ele cobre.
- Compare o resultado do mapa com a instrução direta via AGENTS.md no mesmo conjunto de tarefas, para decidir qual caminho serve ao seu caso.

Fonte: <https://aistudio.google.com/docs/coding-agents.md>

## Além do vídeo

- Os dois autores do post e o cargo de ambos (engenheiros de Developer Relations), mantidos fora por não serem fonte do assunto.
- A lista completa de recursos cobertos pelo skill gemini-api-dev: geração de texto, chat em múltiplos turnos, chamadas de função, saída estruturada, decisões calibradas (gemini-decision-2), geração e edição de imagem (gemini-nano-banana-3), geração e edição de música (lyria-4), transcrição de áudio (gemini-transcribe-1), síntese de voz, Voice Design, Voice Replication, agentes gerenciados, Deep Research e guardas de modelos descontinuados.
- O portão de entrada da documentação citado como referência do skill: https://aistudio.google.com/docs/interactions-overview
- Os detalhes do skill gemini-omni-flash-api: trechos de vídeo de 3 a 10 segundos por turno, com até 30 segundos no total, e transições entre primeiro e último quadro.
- Os detalhes do skill genie-4-live-world: World_setup, controles por tecla como user_action e direção do prompt no meio da sessão, via WebRTC e WebSocket.
- Os detalhes do skill gemini-live-api-dev: Tokens efêmeros por interação, voz padrão Fola, detecção de atividade de voz, reconexão, tradução ao vivo e transcrição ao vivo.
- Os detalhes do skill gemini-embeddings-rag: gemini-embedding-2, gemini-embedding-001, lojas vetoriais, filtros por metadados e citações.
- O endereçamento de script do skill gemini-api-cli, com as opções --jq e --body e os cenários de arquivo, YouTube e ambientes isolados.
- A origem do conceito de skill citado no repositório: https://agentskills.io/
- Os posts relacionados listados na página do anúncio, com data: aceleradores LiteRT para o Gemma 4 no desktop (17/12/2026), ajuste de métricas de avaliação ao domínio do agente (14/12/2026), IA auto-evolutiva na prática (18/12/2026) e avaliação de agentes em ambiente isolado com Harbor na plataforma Gemini (16/12/2026).
