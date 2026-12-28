# A deep-research do Gemini vence 90 de 100 às cegas

_2026-12-28 · noticia_

O DemoLab reúne as 4 skills que o time do Gemini usou para construir e reproduzir os demos: deep-research, gemini-frontend-design, nano-banana-parallax e research-visuals, todas com o caminho de instalação no README. Nos testes internos com o Gemini 4, a deep-research ficou com mais de 90% da preferência dos juízes nas comparações cegas, e a dupla com a research-visuals venceu 78 de 80 comparações dirigidas contra relatórios com diagramas Mermaid. Esta apostila explica o método de cada skill, o que ela exige do modelo, do ambiente e da sua conta, e como ler os números sem trocar preferência de juiz por acerto. Ao terminar, você sabe instalar uma skill pelo nome no skills CLI da Vercel ou no Context7, e o plugin completo no Claude Code, no Cursor, no Codex e no Antigravity, e montar o teste lado a lado que mede se a deep-research melhora a pesquisa que você já roda.

## O fato

O time do Gemini publicou no GitHub o DemoLab, repositório com as skills que a equipe usou para construir e reproduzir os demos dos próprios modelos. São quatro: deep-research, para pesquisa longa em tema difícil; gemini-frontend-design, para interface web; nano-banana-parallax, para site de rolagem em camadas; e research-visuals, para transformar evidência checada em visual. O endereço é github.com/google-gemini/demolab, a licença é Apache 2.0 e as quatro têm o caminho de instalação publicado.

O número que apresentou o projeto: Nos testes internos com o Gemini 4, a deep-research ficou com mais de 90% da preferência dos juízes nas comparações cegas. A documentação não diz contra o que a saída foi comparada, nem detalha o protocolo dessas avaliações, e a medição é interna, do próprio time.

O que você vai saber fazer depois de ler: Escolher a skill certa para o tipo de tarefa, instalar uma só pelo nome em dois canais diferentes, entender o que cada skill exige de modelo, chave e permissão antes de rodar, e conduzir um teste comparativo com a sua própria pesquisa, com fonte aberta e registro de lacunas, tempo e custo.

Fonte: <https://github.com/google-gemini/demolab>

## Por que isso importa: o que é uma skill

Skill é a técnica leve e aberta de dar orientação reutilizável ao agente de código quando a tarefa pede. Na prática, é o método de um trabalho escrito por quem já o fez bem, entregue ao agente no momento em que uma tarefa parecida aparece, em vez de ficar inchando todo prompt.

Isso importa porque o agente não parte do zero no seu time: ele parte do comportamento geral do modelo, que tem vícios próprios de pesquisa e de design. A skill entra com duas coisas que o modelo não traz sozinho, o caminho, como fatiar um tema, o que checar e em que ordem, e o padrão de acabamento, como a tela de abertura de um site ou o visual de uma evidência.

A diferença para um prompt é reuso. Um prompt você reescreve a cada conversa e ele morre ali. Uma skill fica no ambiente, sobrevive entre tarefas e vale para todas as tarefas daquele tipo. Por ser arquivo, ela também é auditável: dá para ler a instrução, discordar dela e editar, coisa que um prompt solto na conversa raramente sobrevive a ponto de permitir.

Fonte: <https://github.com/google-gemini/demolab>

## O repositório: 12 commits, Apache 2.0 e sem suporte oficial

O repositório se chama demolab e fica na organização google-gemini, no GitHub. A descrição é curta e literal: "Skills, prompts, and scripts used to build and reproduce Gemini model demos". São 12 commits no branch principal. Na coleta de 25/12/2026 da página do GitHub, eram 10 mil estrelas e 629 forks, números de popularidade, que não funcionam como comprovação de eficácia de nada.

Dentro estão a pasta das skills e os arquivos de instalação dos editores: skills/, .agents/plugins, .claude-plugin, .codex-plugin, .cursor-plugin e o plugin.json. Cada skill tem a sua pasta e o arquivo SKILL.md, que é a instrução que o agente passa a seguir. Cada editor pede a sua configuração, e é isso que explica existirem vários comandos de instalação para o mesmo pacote.

Duas marcações do time vêm junto com o download. A licença é Apache 2.0. E o demolab não é um produto oficialmente suportado do Google: o repositório fica fora do Google Open Source Software Vulnerability Rewards Program, o programa de recompensa por vulnerabilidade da empresa. Na prática, não há canal de suporte nem bounty aberto: quem adota testa, sustenta a própria configuração e assume a manutenção do que instalar.

Fonte: <https://api.github.com/repos/google-gemini/demolab>

## deep-research: como a skill quebra o tema

A primeira da lista é a deep-research, feita para pesquisa longa em tema difícil. Ela não é para busca factual simples: se a pergunta tem uma resposta curta e verificável, a skill está sendo usada fora do propósito e você só paga o custo de mais etapas, mais chamadas e mais tempo.

O método é dividir. Um tema amplo vira 3 a 5 perguntas que não se sobrepõem, e esse é o fluxo previsto para pesquisa longa. Em modelo lento ou de alto esforço de raciocínio, o teto indicado é de 2 a 3 perguntas, porque cada frente puxa um trabalho pesado e o custo e o tempo crescem na mesma proporção do número de frentes abertas.

Cada recorte vai para um subagente, em paralelo. Subagente é o ajudante temporário: ele busca, confere a fonte primária e devolve o resultado do próprio recorte, sem depender do resultado dos outros. A instrução prevê o caminho sem paralelismo: se o agente não oferece subagentes, o assistente percorre as trilhas diretamente, uma depois da outra, e o relatório chega do mesmo jeito, só mais devagar.

No fim, o relatório traz referências clicáveis e uma seção de lacunas ou conflitos, que é onde a skill mostra o que não fechou em vez de esconder. Duas coisas precisam ficar claras antes de você confiar: a instrução não assegura que toda citação corresponda à fonte nem que toda pergunta seja respondida. O relatório é material para conferir, não veredito pronto.

- Fica em skills/deep-research, com o arquivo SKILL.md, onde você lê a instrução completa que o agente vai seguir.
- O valor da skill não é a resposta mais bonita: é transformar a pesquisa em material auditável, com trilha de fonte e lista explícita do que faltou.

Fonte: <https://github.com/google-gemini/demolab/blob/main/skills/deep-research/SKILL.md>

## A avaliação que deu mais de 90%

O time mediu a deep-research em centenas de avaliações cegas com os modelos Gemini 4. O mecanismo é simples de entender e importante de saber ler: um juiz recebe dois relatórios, sem saber qual veio de onde, e escolhe o que prefere. Em mais de 90% das vezes a escolha caiu no relatório feito com a skill.

A documentação não diz contra o que a saída foi comparada; a medição é interna, do próprio time, não um benchmark externo. O número é preferência dos juízes, não taxa de acerto: um relatório pode ser melhor organizado, melhor escrito e mais completo no formato e ainda assim trazer um dado errado, porque preferência mede escolha entre duas opções, não verificação contra a realidade.

Isso muda a leitura do anúncio. O que a avaliação sustenta é que a orientação muda o produto final do agente no julgamento de quem compara os dois lado a lado. O que ela não sustenta é que a conclusão da pesquisa esteja correta, nem que o mesmo ganho apareça em outros modelos, em outras configurações ou no seu caso de uso específico.

Fonte: <https://github.com/google-gemini/demolab#performance>

## gemini-frontend-design: a interface calibrada no Gemini 4

A segunda skill cuida de site e aplicativo web. Ela define o formato da primeira tela, o layout, a cor, a tipografia, a imagem, o texto e o movimento. São exatamente os sete pontos que separam uma interface gerada por instinto de uma interface com direção, e o texto deixa claro que a skill cobre os dois casos: criar e redesenhar.

A premissa é que cada modelo tem seus vícios de design, e a skill foi escrita para extrair o melhor dos Gemini 4. Isso torna o resultado específico por construção: a orientação foi calibrada contra o comportamento daqueles modelos, então esperar o mesmo efeito em um modelo diferente é hipótese, não conclusão que se transfira.

O efeito aparece em duas comparações de preferência, com bases diferentes. No teste com usuários, quem comparou dois designs escolheu a versão com a skill em 67% das vezes, contra o agente trabalhando sem nenhuma skill. Contra skills de frontend populares de terceiros, a preferência chegou a 75%. Os dois valores são preferência reportada pelo próprio time, em avaliações internas, e cada um vale apenas contra o concorrente com que foi medido.

Fonte: <https://github.com/google-gemini/demolab#performance>

## nano-banana-parallax: o site de rolagem em camadas

A terceira skill entrega um site de história em camadas. Você rola a página e cada plano anda numa velocidade diferente, o que produz a sensação de profundidade chamada parallax. A orientação é para páginas de rolagem 2.5D, com cada camada de imagem em 3840×2160.

A transparência vem do Gemini Nano Banana 3, o primeiro da linha a entregar transparência de imagem de fábrica, o que dispensa recortar o fundo depois de gerar. O tratamento das imagens roda em Node.js, com a biblioteca sharp, num pipeline de camadas RGBA, e a saída é pensada para 4K.

A geração tem requisitos que não se resolvem com a instalação. O pipeline de camadas exige GEMINI_API_KEY ou GOOGLE_API_KEY no ambiente e usa o SDK oficial @google/genai, com a orientação explícita de não embutir chave no código, no repositório ou no site distribuído. Instalar a skill não dá acesso ao modelo: chave e limites no serviço de imagens são responsabilidade sua, e é aí que entra custo de verdade nesse trabalho.

Uma distinção que economiza susto: A página final é estática e não chama a API durante a navegação. A API serve para gerar os recursos, não para servi-los, então o visitante não consome a sua cota ao rolar a tela. Depois da geração vêm o teste de contraste com Playwright em vários tamanhos de tela, a inspeção visual e a checagem no desktop, somados às provas que a documentação cita: consistência de layout, assunto não obstruído e contraste WCAG.

Fonte: <https://github.com/google-gemini/demolab/blob/main/skills/nano-banana-parallax/SKILL.md>

## research-visuals: a evidência virando gráfico

A quarta skill é companheira da deep-research: uma checa a fonte, a outra transforma a evidência em visual. Ela entrega gráfico, diagrama, mapa e ilustração editorial ou de ciência, incluindo corte de hardware, e traça dados quantitativos verificados e diagramas precisos em HTML e SVG.

O Gemini Nano Banana 3 pode entrar nas ilustrações e nos recortes transparentes, mas não é pré-requisito de todo output. A research-visuals prevê gráficos e diagramas quantitativos em HTML e SVG inclusive quando falta ferramenta de imagem ou chave de API. É o comportamento oposto ao da nano-banana-parallax, que depende do modelo de imagem para existir: aqui a imagem é opcional e a estrutura do dado é o núcleo.

Duas decisões de projeto merecem atenção de quem vai aplicá-las em trabalho sério. As tabelas continuam em Markdown ou HTML nativo, para você copiar o número e conferir em vez de ler um número desenhado dentro de um PNG. E um pedido exclusivamente textual gera zero visuais: a skill não empurra ilustração onde o trabalho pedia só texto.

Os PNGs finais passam por revisão antes de fechar o entregável, e a régua de qualidade é explícita: a veracidade do dado vem da checagem da fonte, não do desenho. Um visual bem feito não empresta credibilidade a um número que não foi conferido.

Fonte: <https://github.com/google-gemini/demolab/blob/main/skills/research-visuals/SKILL.md>

## A dupla que mais ganhou: deep-research com research-visuals

Outra avaliação cega mede as duas juntas, com 40 temas e um juiz multimodal de IA, nos modelos Gemini 4. Juiz multimodal é o modelo que avalia texto e imagem juntos, condição necessária quando o objeto do teste inclui visual, porque um juiz de texto não enxerga o gráfico que está sendo comparado.

A referência desse comparável é a deep-research acompanhada de diagramas Mermaid renderizados, feitos por código, no comparável descrito na documentação do projeto. Isso precisa ficar dito com precisão: não é a saída obrigatória do agente em toda pesquisa, e o teste não mede a deep-research sem diagrama nenhum, e sim a deep-research com diagrama gerado por código contra a dupla com a skill de visual.

Nesse recorte, a dupla venceu 78 de 80 comparações dirigidas, o que dá 97,5% de vitórias. Nos pares em que a ordem foi invertida, o placar foi 38 vitórias, nenhuma derrota e 2 empates, resultado que agrupa, dentro dessas mesmas 80 comparações, os pares apresentados na ordem contrária. Não são 40 avaliações novas somadas às 80.

O time mediu também o peso da instrução em si. A combinação que inclui a research-visuals foi comparada à versão anterior da skill, de 57 linhas de instrução. Nos 39 temas iguais, o placar foi 54 vitórias, 17 derrotas e 7 empates em 78 comparações; no bloco com a ordem invertida, ficaram 24 vitórias, 6 derrotas e 9 empates. Nessa avaliação, o subconjunto DeepSearchQA de pergunta e resposta com fonte fechou 5 de 5, ou 100%, e é a nota desse conjunto pequeno, não do benchmark completo. A leitura honesta do 54-17-7 é ganho líquido com derrotas reais acontecendo, e não dominância.

Fonte: <https://github.com/google-gemini/demolab#performance>

## Os números

![Preferências medidas em bases diferentes: juízes, sem skill e contra terceiros.](figuras/10-os-numeros.png)

_Preferências medidas em bases diferentes: juízes, sem skill e contra terceiros._

Cada valor abaixo vale apenas dentro do teste em que foi medido, contra o concorrente indicado. Fora desse recorte, ele é hipótese a verificar, não resultado a esperar.

- Mais de 90%: preferência dos juízes pelo relatório feito com a deep-research, em centenas de avaliações cegas internas com os modelos Gemini 4. Não é taxa de acerto nem benchmark externo.
- 67%: preferência dos usuários pelo design com a gemini-frontend-design, contra o agente trabalhando sem nenhuma skill.
- 75%: preferência da mesma skill contra skills de frontend populares de terceiros. Base de comparação diferente, portanto os dois valores não se somam nem se comparam entre si.
- 78 de 80 (97,5%): vitórias da dupla deep-research com research-visuals contra a deep-research acompanhada de diagramas Mermaid renderizados, em 40 temas avaliados por juiz multimodal de IA.
- 38-0-2: vitórias, derrotas e empates nos pares com a ordem invertida, dentro das mesmas 80 comparações.
- 54-17-7: a combinação com a research-visuals contra a versão anterior de 57 linhas, em 78 comparações de 39 temas iguais; ganho líquido, com 17 derrotas.
- 24-6-9: o mesmo confronto no bloco com a ordem invertida.
- 5 de 5 (100%): acurácia do subconjunto DeepSearchQA nessa avaliação, e não do benchmark completo.
- 3 a 5: perguntas não sobrepostas em que a deep-research divide um tema amplo; 2 a 3 é o teto indicado em modelo lento ou de alto esforço de raciocínio.
- 3840×2160: resolução de cada camada de imagem da nano-banana-parallax.
- 0: número de visuais gerados quando o pedido é exclusivamente textual, na research-visuals.
- 12 commits, 10 mil estrelas e 629 forks: histórico e popularidade do repositório na consulta de 25/12/2026. Popularidade não mede eficácia.
- Apache 2.0: Licença do repositório, que não é produto oficialmente suportado do Google e não participa do programa de recompensa por vulnerabilidade.

Fonte: <https://github.com/google-gemini/demolab#performance>

## Instalar uma skill pelo skills CLI da Vercel

Instalar uma skill leva um comando, no skills CLI da Vercel, publicado em skills.sh. A linha recomendada pela documentação do DemoLab é a que escolhe a skill pelo nome, como a deep-research: você recebe só a orientação que vai usar, em vez do pacote inteiro.

1. Rode a linha da skill desejada no terminal, na pasta do projeto onde o agente está configurado. Resultado esperado: aquela skill entra no agente, sem arrastar as outras três.
2. Para conferir o que existe antes de escolher, use `npx skills add google-gemini/demolab --list`. Resultado esperado: a consulta devolve as skills disponíveis no repositório. Repare que essa linha consulta a lista: ela não confirma nada já instalado.
3. Para o pacote completo, o guia do skills CLI da Vercel descreve o comando que adiciona o repositório inteiro, sem a opção de seleção. Resultado esperado: as quatro skills entram no ambiente, inclusive as que pedem chave e limites de imagem para funcionar.

```
npx skills add google-gemini/demolab --skill deep-research
npx skills add google-gemini/demolab --skill gemini-frontend-design
npx skills add google-gemini/demolab --skill nano-banana-parallax
npx skills add google-gemini/demolab --skill research-visuals
```

Fonte: <https://github.com/google-gemini/demolab#installation>

## Instalar uma skill pelo Context7

O Context7, em context7.com, tem o próprio caminho para o mesmo repositório, com o prefixo ctx7 no comando. A lógica é espelhada na da Vercel: com o nome da skill, você instala uma só; sem o nome, o comando abre a navegação interativa.

1. Rode a linha com o nome da skill no terminal. Resultado esperado: a skill nomeada é instalada no ambiente, sem tocar nas outras.
2. Para escolher na hora, rode a linha sem o nome da skill. Resultado esperado: abre a navegação interativa, onde você marca o que quer instalar.

```
npx ctx7 skills install /google-gemini/demolab deep-research
npx ctx7 skills install /google-gemini/demolab
```

Fonte: <https://github.com/google-gemini/demolab#installation>

## Instalar nos assistentes: Claude Code, Cursor, Codex e Antigravity

O pacote também entra nos assistentes que você já usa, cada um com o seu comando, e os quatro caminhos são os listados na documentação do DemoLab, dentro da configuração de cada ambiente. Não há promessa de compatibilidade universal com qualquer versão de qualquer agente: o que está posto são estas quatro integrações, mais os dois canais de linha de comando das seções anteriores.

1. Claude Code: Registre o marketplace do demolab e, em seguida, instale o plugin. Resultado esperado: o demolab aparece como plugin instalado no Claude Code.
2. Cursor: Rode o comando de adicionar plugin dentro do editor, e não no terminal. Resultado esperado: o pacote é adicionado pelo próprio editor.
3. Codex, da OpenAI: Adicione a fonte do marketplace pelo endereço completo do repositório e depois puxe o demolab. Resultado esperado: o plugin instalado a partir do marketplace que você acabou de registrar.
4. Antigravity: Instale pela linha de comando dele, o agy. Resultado esperado: o plugin instalado no ambiente do Antigravity.
5. Em todos os quatro: Confira depois se o agente expõe as skills instaladas e se o modelo, as ferramentas e as permissões de que a skill precisa estão disponíveis. Resultado esperado: a skill aparece e roda; se ela aparece e não roda, o buraco é de ambiente, não de instalação.

```
/plugin marketplace add google-gemini/demolab
/plugin install demolab@demolab
/add-plugin google-gemini/demolab
codex plugin marketplace add https://github.com/google-gemini/demolab
codex plugin add demolab@demolab
agy plugin install https://github.com/google-gemini/demolab
```

Fonte: <https://github.com/google-gemini/demolab#installation>

## O que muda para você

Imagine que você já rodou uma pesquisa longa no seu agente de código sem nenhuma skill instalada e guardou o relatório que saiu daquela rodada. Instala a deep-research, roda o mesmo tema de novo com a mesma tarefa, o mesmo modelo e a mesma configuração dos dois lados, e põe os dois relatórios lado a lado. A diferença que você vai procurar não é de eloquência: é de procedência. De um lado, um texto que afirma; do outro, afirmações com referência clicável e uma seção declarando lacunas e conflitos, que é a parte que quase nunca aparece em relatório espontâneo de agente.

Num caso de interface, o efeito é parecido por outro caminho. Imagine pedir uma landing page sem orientação nenhuma e depois pedir a mesma coisa com a gemini-frontend-design, no mesmo modelo. O segundo resultado chega com decisão sobre o formato da primeira tela, a paleta, a tipografia, o tipo de imagem, o texto e o movimento, que é justamente o conjunto em que o modelo sozinho costuma reproduzir os próprios vícios. O ganho aqui também é medido como preferência de quem comparou dois designs, 67% contra o trabalho sem skill e 75% contra skills de frontend populares de terceiros, e não como prova de conversão ou de desempenho no seu produto.

O ganho final é de processo, não de mágica: um relatório que pode ser conferido afirmação por afirmação antes de virar decisão de produto ou proposta de cliente. É isso que a dupla com a research-visuals acrescenta, quando o número aparece desenhado a partir de dado checado e a tabela continua em Markdown ou HTML nativo para você copiar e conferir.

Fonte: <https://github.com/google-gemini/demolab/blob/main/skills/deep-research/SKILL.md>

## O que fazer hoje

O teste que vale fazer não precisa de projeto novo. Ele precisa de uma tarefa que você já rodou, para ter com o que comparar.

1. Escolha uma pesquisa que você já rodou no agente sem skill nenhuma e recupere o relatório daquela rodada. Onde: no seu histórico de conversas ou no arquivo que você salvou. Resultado esperado: a mesma tarefa disponível dos dois lados da comparação.
2. Instale a deep-research pelo nome, no terminal, pela linha recomendada. Onde: na pasta do projeto onde o agente está configurado. Resultado esperado: a skill passa a existir no ambiente e o agente declara a orientação disponível.
3. Rode o mesmo tema de novo com a skill, usando a mesma tarefa, o mesmo modelo e a mesma configuração dos dois lados. Resultado esperado: um segundo relatório comparável, sem variação de condição misturada no resultado.
4. Ponha os dois relatórios lado a lado e conte quantas afirmações chegam com a fonte aberta. Resultado esperado: um número de cobertura de fonte por relatório, e não uma impressão geral de que um parece melhor.
5. Abra cada fonte indicada e registre se ela sustenta a afirmação correspondente. Resultado esperado: a lista das citações que fecham e das que não fecham com o texto da fonte.
6. Anote cobertura, qualidade, lacunas, tempo e custo de cada rodada. Resultado esperado: condição de decidir se a skill vale o acréscimo de tempo e de consumo no seu fluxo, em vez de decidir por aparência.
7. Se der, repita a mesma tarefa em condições equivalentes. Resultado esperado: uma leitura que não depende de uma única resposta, porque a resposta do agente varia entre execuções.

Fonte: <https://github.com/google-gemini/demolab#installation>

## O que conferir antes de confiar

Os números do projeto vêm das avaliações do próprio time, e cada um vale dentro do recorte em que foi medido. Antes de citar qualquer um deles em uma decisão, confira a base, o concorrente e o que exatamente ele mede.

O ponto estrutural é este: Instalar o pacote não garante os modelos, as ferramentas, os subagentes, a navegação e as permissões de que a skill precisa. A skill é orientação; capacidade de execução é do ambiente, e é aí que a maioria das decepções acontece.

- Preferência não é acerto: Mais de 90%, 67% e 75% medem escolha de juiz ou de usuário em avaliações internas, não verificação do conteúdo contra a realidade.
- Recorte é parte do dado: 78 de 80 é da dupla contra a deep-research com diagramas Mermaid renderizados, e não da deep-research sozinha contra qualquer outro formato.
- 5 de 5 é a nota do subconjunto DeepSearchQA naquela avaliação, e não a nota do benchmark completo.
- Calibragem é específica: A gemini-frontend-design foi escrita para extrair o melhor dos modelos Gemini 4; transferir o resultado para outro modelo é hipótese sua, não resultado do teste.
- Instalar não dá acesso por si aos modelos. A nano-banana-parallax e os recortes gerados pedem o Gemini Nano Banana 3, com chave no ambiente e limites no serviço de imagens.
- A research-visuals é o caminho quando falta chave de imagem: ela faz gráficos e diagramas quantitativos em HTML e SVG mesmo sem o modelo de imagem.
- Chave nunca embutida: GEMINI_API_KEY ou GOOGLE_API_KEY ficam no ambiente, não no código, não no repositório e não no site distribuído.
- A instrução não assegura que toda citação corresponda à fonte nem que toda pergunta seja respondida; a checagem humana das referências continua sendo do pesquisador, e os PNGs finais da research-visuals passam por revisão.
- Sem subagentes no seu agente, a deep-research percorre as trilhas diretamente, sem paralelismo: o relatório chega, mas o tempo muda.
- Tema pequeno não pede a skill: Ela não é para busca factual simples, e em modelo lento ou de alto esforço de raciocínio o teto indicado é de 2 a 3 perguntas.
- Popularidade não é eficácia: Cerca de 10 mil estrelas e 629 forks, na coleta de 25/12/2026, medem atenção.
- Suporte e segurança têm limite declarado: Apache 2.0, sem suporte oficial do Google e fora do programa de recompensa por vulnerabilidade da empresa.
- O caminho recomendado é instalar uma skill específica, como a deep-research, em vez do plugin inteiro.

Fonte: <https://github.com/google-gemini/demolab#performance>

## Glossário

- Skill: Técnica leve e aberta de dar orientação reutilizável ao agente de código quando a tarefa pede, sem inchar todo prompt.
- Agente de código: Assistente que executa tarefas de programação e pesquisa no seu ambiente, com ferramentas e permissões próprias.
- Subagente: Ajudante temporário lançado pelo agente para um recorte da tarefa; busca, confere a fonte primária e devolve o resultado.
- Avaliação cega: Teste em que quem julga recebe duas saídas sem saber qual veio de onde e escolhe a que prefere.
- Preferência de juiz: Fração das vezes em que o juiz escolheu um lado. Não é taxa de acerto, que mediria correspondência com a verdade.
- Juiz multimodal: Modelo que avalia texto e imagem juntos, necessário quando o objeto do teste inclui visual.
- Comparação dirigida: Avaliação em que os dois lados são postos um contra o outro num par definido.
- Ordem invertida: Repetição do mesmo par trocando a posição das saídas, para reduzir o efeito da ordem na escolha do juiz.
- Parallax 2.5D: Efeito de rolagem em que cada plano de imagem anda numa velocidade diferente, produzindo sensação de profundidade.
- RGBA: Formato de imagem com canal de alfa, que é o que permite transparência.
- Sharp: biblioteca Node.js usada para tratamento de imagem, aqui no pipeline de camadas.
- Playwright: Ferramenta de automação de navegador usada para rodar testes na página, inclusive de contraste em vários tamanhos de tela.
- WCAG: Conjunto de referências de acessibilidade, usado aqui como régua de contraste de cor.
- SVG: Formato de imagem vetorial, usado para gráficos e diagramas em que o número precisa continuar legível e conferível.
- Markdown: Formato de texto simples para tabelas, que mantém o número copiável em vez de desenhado.
- Diagrama Mermaid: Diagrama gerado por código a partir de texto, usado como referência na comparação da dupla.
- DeepSearchQA: Subconjunto de pergunta e resposta com fonte usado na avaliação, com nota própria e separada do benchmark completo.
- Benchmark: Teste padronizado e público; os números do DemoLab vêm de avaliações internas, não disso.
- Fork: Cópia do repositório feita por outro usuário; mede atenção, não resultado.
- Commit: Um envio de mudança no arquivo; o branch principal tem 12.
- Marketplace de plugin: Fonte registrada no assistente a partir da qual o plugin é instalado.
- CLI: Ferramenta de linha de comando, como o skills CLI da Vercel e o ctx7 do Context7.

## Para onde ir depois

A sequência natural é ler a instrução antes de rodar, instalar uma skill só e fechar o teste comparativo com uma tarefa que você já tem.

- Abra o SKILL.md da deep-research e leia a instrução que o agente vai seguir, antes de instalar: https://github.com/google-gemini/demolab/blob/main/skills/deep-research/SKILL.md
- Confira a seção de desempenho do README, onde estão as avaliações citadas nesta apostila: https://github.com/google-gemini/demolab#performance
- Leia a seção de instalação e compare os seis caminhos com o seu ambiente, para escolher um só: https://github.com/google-gemini/demolab#installation
- Se o seu trabalho é chamar a API, a Live API e os SDKs, o time mantém um repositório separado, o gemini-skills: https://github.com/google-gemini/gemini-skills
- Consulte o guia oficial de configuração dos agentes de código: https://aistudio.google.com/docs/coding-agents.md
- Guarde as ferramentas citadas na instalação: https://skills.sh e https://context7.com
- Pratique o protocolo da comparação com uma tarefa sua, com tarefa, modelo, configuração e fontes equivalentes, antes de usar um relatório em decisão de produto ou proposta de cliente.

Fonte: <https://github.com/google-gemini/demolab>

## Além do vídeo

- A tabela do README descreve os gráficos da research-visuals como subtrativos ("subtractive charts").
- Os recortes transparentes nativos do Gemini Nano Banana 3 são citados para diagramas rotulados de hardware e de anatomia.
- Por padrão, a nano-banana-parallax foca em sites de storytelling movidos por fotografia; páginas extras, como fluxo de checkout, entram se você pedir ao agente.
- A seção de instalação do Context7 traz as quatro linhas com o nome de cada skill, uma por skill.
- No repositório gemini-skills, as avaliações do time registram 87% de acerto na geração de código de API com o Gemini 3 Flash e 96% com o Gemini 3.1 Pro, em outro conjunto de modelos.
- A skill vertex-ai-api-dev do gemini-skills foi movida para skills/cloud/gemini-api, no repositório google/skills.
- No Antigravity, as skills do gemini-skills já vêm no pacote, em ⚙️ → Customizations → Build with Google Plugins, além do comando agy plugin install.
- O demolab traz na raiz CONTRIBUTING.md e LICENSE, além dos arquivos de plugin de cada editor.
- O README define skill com link para agentskills.io, a referência do formato.
- Na página da organização, o demolab aparece como repositório público.
