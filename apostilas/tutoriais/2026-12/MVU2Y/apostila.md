# Sua bibliografia tem citação que não existe?

_2026-12-14 · tutorial_

Esta apostila ensina a instalar o Academic Research Skills (ARS), um conjunto de skills para o Claude Code que organiza pesquisa, escrita e revisão de artigos acadêmicos. Ao final, você registra e instala o pacote, abre o Claude Code na pasta do rascunho e entra no pipeline com um artigo já escrito. Também aprende a conferir cada referência pelo título e pelo primeiro autor, a checar se a fonte sustenta a afirmação e a converter as citações para o estilo da revista, incluindo LaTeX. Por fim, você sabe ativar a verificação com segundo modelo, escolher o escalonamento de modelos por agente e testar se a porta de bloqueio funciona. A decisão sobre cada afirmação continua com o autor.

## O que você terá no fim

No fim deste guia, o ARS estará instalado no Claude Code e você terá passado um artigo pelo caminho de conferência. O pacote cobre três frentes: pesquisa, escrita e revisão. Para quem já tem rascunho, a parte que mais economiza tempo é a conferência de referências e a formatação.

O resultado concreto é este: cada referência conferida no título e no primeiro autor, cada afirmação checada contra a fonte citada, o texto convertido para o estilo da revista e, se você quiser, o arquivo LaTeX. Em cada etapa o pipeline para e espera a sua confirmação antes de avançar.

O guia parte do princípio de que o rascunho já está escrito. Se você ainda está começando, o plano guiado do passo 4 ajuda a montar a estrutura dos capítulos antes de qualquer conferência.

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Como isso funciona

![Estimativa conservadora de citações inventadas só em 2025, segundo Zhao et al.](figuras/02-como-isso-funciona.png)

_Estimativa conservadora de citações inventadas só em 2025, segundo Zhao et al._

Conferir se cada referência existe, e se diz o que o texto afirma, consome horas de quem escreve. Um levantamento de Zhao et al., publicado em maio de 2026, auditou 111 milhões de referências em 2,5 milhões de artigos de arXiv, bioRxiv, SSRN e PMC. A estimativa conservadora foi de 146.932 citações inventadas só em 2025, com uma virada observada em meados de 2024. O ARS trata esse problema dentro da máquina de quem escreve, com verificações que você pode ligar e desligar.

Uma skill é uma instrução que ensina o agente a fazer uma tarefa específica. O ARS reúne skills, agentes e comandos num plugin, que é o pacote que o Claude Code instala. O catálogo onde o plugin é encontrado se chama marketplace. A engrenagem tem quatro peças: o time de pesquisa, com 13 agentes e 8 modos, de revisão sistemática a checagem de fatos; o time de escrita; o painel de revisão; e o orquestrador, que conduz as dez etapas do pipeline e para em cada checkpoint esperando o seu aval.

Dois portões de integridade, nas etapas 2.5 e 4.5, são obrigatórios. Cada um roda um checklist de sete modos de falha. Não há atalho silencioso: todo desvio exige uma justificativa sua, registrada para o histórico do processo. Cada citação carrega uma âncora de localização, que indica o trecho da fonte onde a afirmação deveria estar. A auditoria de afirmações, ligada com a variável ARS_CLAIM_AUDIT, busca a fonte em cada âncora e julga se ela sustenta o que o texto diz.

O projeto escolhe manter o pesquisador no centro por uma razão medida. Num estudo randomizado de Brodeur et al. (2026, PNAS), 288 pesquisadores em 103 equipes reproduziram resultados quantitativos publicados em ciências sociais. Equipes só humanas reproduziram 94%, equipes com IA como apoio, 91%, e equipes com IA liderando, 37%. As equipes com apoio de IA também detectaram menos erros graves de código do que as só humanas. O ARS lê esse resultado como razão para manter a verificação liderada por humanos em cada checkpoint, e não como prova de que os próprios checkpoints funcionam.

O princípio do projeto é que a IA ajuda a escrever, mas as decisões ficam com o autor, que responde por cada afirmação que submete.

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Antes de começar

Você precisa de três coisas: o Claude Code na versão mais recente, porque o empacotamento como plugin exige versões recentes; a chave da Anthropic, exportada no ambiente ou informada na primeira execução do comando claude; e o rascunho do artigo numa pasta. No Windows, instale o Claude Code pelo PowerShell com o comando abaixo. A documentação do Claude Code traz outras formas de instalação.

Pandoc, para gerar DOCX, e tectonic, para compilar o PDF em APA 7.0, são opcionais. Sem eles, a saída em Markdown funciona. Python real também é opcional: ele é necessário ao guard de escrita por papel e a alguns comandos opcionais, porque o núcleo das skills é guiado por prompt. Se o artigo tiver texto em chinês ou japonês, o PDF exige uma fonte CJK instalada. O guia de instalação do projeto trata das notas para Windows, incluindo Git Bash e o stub do Python da Microsoft Store.

```
irm https://claude.ai/install.ps1 | iex
```

Fonte: <https://github.com/anthropics/claude-code>

## Passo 1: registrar o marketplace

O marketplace é o catálogo que o Claude Code consulta para encontrar plugins. Registrar o repositório do ARS é o que torna o pacote visível para instalação.

1. Ação: rode o comando dentro do Claude Code, com a sessão aberta. Onde: na sessão do Claude Code. Resultado esperado: o Claude Code passa a consultar o repositório Imbad0202/academic-research-skills como catálogo de plugins.
2. Se aparecer um aviso de marketplace, use uma versão do pacote em que o registro já foi consolidado. As notas de release dizem que, depois do merge, os avisos de marketplace desapareceram.

```
/plugin marketplace add Imbad0202/academic-research-skills
```

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Passo 2: instalar o pacote

O projeto recomenda a instalação por plugin desde a versão 3.7. Um plugin entrega comandos, agentes e skills de uma vez, sem que você aponte pastas na mão. Cada skill declara o que pode ler e como responde, e o Claude Code carrega apenas a skill que foi chamada.

1. Ação: rode o comando de instalação na mesma sessão, depois do passo 1. Onde: no Claude Code. Resultado esperado: o pacote aparece como instalado e os comandos do ARS passam a responder na sessão. O passo 4 confere isso.

```
/plugin install academic-research-skills
```

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Passo 3: abrir o Claude Code na pasta do artigo

O ARS só trabalha com os arquivos que a sessão enxerga. Abrir na pasta errada significa conferir um texto que não é o seu.

1. Ação: entre na pasta do rascunho no terminal e digite o comando. Onde: no terminal, dentro da pasta do projeto. Resultado esperado: a sessão interativa abre e, na primeira execução, a chave da Anthropic é pedida.
2. O guard de escrita por papel usa Python real para impedir que um agente altere o arquivo reservado a outro. Sem Python, as skills principais continuam funcionando, mas esse guard não.

```
claude
```

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Passo 4: validar a instalação com o plano guiado

O modo de plano conduz um diálogo socrático: a ferramenta faz perguntas em vez de escrever o texto. A conversa monta com você a estrutura dos capítulos, e o escopo que sai daí orienta o que o ARS despacha depois.

1. Ação: rode o comando e descreva o artigo que você escreve ou pretende escrever. Onde: na sessão aberta no passo 3. Resultado esperado: o ARS abre o diálogo e pergunta sobre o público-alvo e a contribuição do trabalho.
2. Se a habilidade não responder no seu idioma, a documentação indica acrescentar os seus termos ao bloco de gatilhos. O passo 14 mostra como fazer isso.

```
/academic-research-skills:ars-plan
```

Fonte: <https://github.com/Imbad0202/academic-research-skills/blob/main/docs/SETUP.md>

## Passo 5: rodar um teste de disparo único

O disparo único é uma pergunta que vai direto ao time de pesquisa, sem diálogo prévio. Serve para ver o pacote respondendo a um pedido direto. O time tem 13 agentes e roda em 8 modos, entre eles revisão sistemática e checagem de fatos.

1. Ação: rode o comando trocando «your topic» pelo seu tema. Onde: na sessão aberta. Resultado esperado: uma revisão de literatura sobre o tema volta numa única resposta.

```
/academic-research-skills:ars-lit-review "your topic"
```

Fonte: <https://github.com/Imbad0202/academic-research-skills/blob/main/docs/SETUP.md>

## Passo 6: entrar no pipeline com o artigo pronto

![Com o rascunho pronto, a checagem começa no estágio 2.5, pela bibliografia, antes dos come](figuras/09-passo-6-entrar-no-pipeline-com-o-artigo-.png)

_Com o rascunho pronto, a checagem começa no estágio 2.5, pela bibliografia, antes dos come_

Quando o rascunho já existe, o caminho certo é entrar pelo portão de integridade. Com a frase abaixo, o orquestrador começa no estágio 2.5 e pula a escrita. A entrada pelo estágio 4 serve a quem já recebeu comentários de revisores, e não a quem tem só o rascunho.

1. Ação: diga a frase na sessão e aponte o arquivo do rascunho. Onde: na sessão, com o artigo dentro da pasta. Resultado esperado: a verificação de integridade começa pela bibliografia, antes de qualquer comentário de revisão.
2. A verificação de integridade é obrigatória e não tem atalho silencioso. Cada desvio registrado pede a sua justificativa, que entra no histórico do processo no estágio 6.

```
I already have a paper, review it
```

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Passo 7: declarar se você rodou experimentos

O ARS pergunta se o artigo reporta experimentos ou análises de dados feitos por você. A resposta é registrada com as suas palavras. O sistema não deduz a resposta do texto, porque a declaração é obrigatória em todo passaporte de material, inclusive nos trabalhos só de literatura. Sem ela, o portão de integridade não presume nada e marca a procedência como insuficiente.

Os experimentos que você rodou fora do ARS são declarados um a um, com identificador, planejado versus executado, resultados negativos e limitações. O ARS não roda experimentos.

1. Ação: responda à pergunta. Onde: no checkpoint depois do Estágio 1 ou, se a corrida começar depois dele, na entrada. Resultado esperado: a resposta fica registrada no passaporte de material (Material Passport). Uma resposta negativa também é registrada, com o campo no_experiments_declared.

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Passo 8: checar cada citação

O modo de checagem percorre o texto referência por referência e procura cada entrada em bases externas de resolução bibliográfica, entre elas Semantic Scholar, OpenAlex, Crossref e arXiv. Um resultado só vale com dois critérios cumpridos: o título precisa ser igual depois de normalizado, e o sobrenome do primeiro autor precisa bater. Título parecido com autor diferente é recusado, e título que normaliza para vazio é descartado na hora.

1. Ação: diga a frase na sessão. Onde: no artigo com as referências no texto. Resultado esperado: cada referência recebe um resultado de conferência. Uma referência com aviso de retratação aparece como disputed.
2. Se uma referência legítima for recusada, confira se o título no seu artigo tem grafia idêntica à da base, antes de concluir que a referência está errada.

```
Check citations
```

Fonte: <https://github.com/Imbad0202/academic-research-skills/blob/main/CHANGELOG.md>

## Passo 9: ligar a auditoria de afirmações

Existência confirmada não basta, porque a referência pode existir e mesmo assim não sustentar a afirmação. A auditoria de afirmações confere a fonte atrás de cada âncora e julga se a afirmação se sustenta naquela fonte. Desde a versão 3.8, essa verificação é opcional e fica ligada pela variável ARS_CLAIM_AUDIT.

Os alertas de nível alto recusam a saída na porta final do formatador. São cinco classes: afirmação sem suporte, violação de restrição negativa, referência fabricada, âncora ausente e violação de restrição sem citação.

1. Ação: defina a variável no shell com o valor 1 antes de abrir o Claude Code. Onde: no shell, na pasta do projeto. Resultado esperado: cada âncora passa a ser confrontada com a fonte citada e recebe um julgamento.
2. A calibração embutida roda com um juiz sintético sobre um conjunto de teste. Ainda não há resultado de juiz ao vivo registrado no projeto.

```
ARS_CLAIM_AUDIT=1
```

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Passo 10: converter o estilo das citações

Cada revista tem a sua regra de marcação no texto. O ARS cobre APA 7.0 como padrão, além de Chicago, MLA, IEEE e Vancouver. Em Vancouver, o número da citação vai entre parênteses, e em IEEE, entre colchetes.

Se uma rodada de revisão mexer numa citação, a checagem roda de novo antes da formatação, e o formatador trabalha sobre essa nova conferência, e não sobre o rascunho antigo.

1. Ação: diga a frase trocando o nome do estilo pelo da sua revista. Onde: na sessão. Resultado esperado: o texto sai com as marcações no estilo escolhido.
2. Fora do APA, o agente de conformidade relata achados, mas ainda não corrige tudo sozinho, e alguns achados podem estar errados. Confira cada um antes de aceitar.

```
Convert citations to IEEE
```

Fonte: <https://github.com/Imbad0202/academic-research-skills/blob/main/CHANGELOG.md>

## Passo 11: gerar o LaTeX e o PDF do artigo

O texto do artigo sai em Markdown. A partir dele, o ARS gera DOCX com Pandoc, quando o Pandoc está instalado, e monta o LaTeX em APA 7.0, com alternativas para IEEE e Chicago. O PDF sai compilando esse LaTeX com o tectonic. Os formatos saem do mesmo trabalho, por isso uma correção feita no Markdown se reflete nos outros.

1. Ação: diga a frase na sessão. Onde: na sessão, depois da checagem de citações. Resultado esperado: o arquivo LaTeX com as seções mapeadas e as referências prontas para compilar.
2. Sem Pandoc não há DOCX, e sem tectonic não há PDF. O Markdown funciona sem nenhum dos dois. Texto em chinês ou japonês exige uma fonte CJK instalada para o PDF.

```
Convert to LaTeX
```

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Passo 12: ativar a checagem com segundo modelo

A verificação cruzada envia trechos escolhidos a um modelo de outra empresa, e só acontece com o seu consentimento. O objetivo é que o segundo modelo não compartilhe o viés do primeiro. Antes de ativar, leia o mapa de dados do projeto, que mostra o que sai da máquina, o que fica em cache local, por quanto tempo, e como desligar cada caminho.

O verificador indicado hoje é o GPT-6.2 Astra, da OpenAI, marcado como provisório nas notas de versão. Ele passou no teste de entrada apenas pela rota de assinatura, e não há avaliação comparativa de promoção registrada. Na rota da API de Respostas, o guard recusa os níveis none, minimal e ultra antes de a requisição sair. A rota de assinatura usa um conjunto de níveis próprio.

1. Ação: defina a variável no shell antes de abrir o Claude Code. Onde: no shell. Resultado esperado: os trechos autorizados vão ao segundo modelo e o veredito volta na sessão.

```
export ARS_CROSS_MODEL="gpt-6.2-astra"
```

Fonte: <https://github.com/Imbad0202/academic-research-skills/blob/main/docs/DATA_FLOWS.md>

## Passo 13: escolher o nível de modelo por agente

O escalonamento de modelos dá modelos de porte diferente a agentes de tarefas diferentes. Com economy, os agentes de execução rodam um degrau abaixo do modelo da sessão, sem descer abaixo da classe Opus. Com quality-boost, indicado para sessões abaixo do modelo de fronteira, os agentes de julgamento nos portões de integridade e na revisão final sobem para o modelo de fronteira.

1. Ação: defina a variável no shell antes de abrir o Claude Code, com economy ou quality-boost. Onde: no shell. Resultado esperado: com a variável definida, o escalonamento segue essas regras.
2. Sem a variável, o comportamento é igual ao das versões anteriores ao escalonamento, o que deixa a mudança fácil de auditar.

```
export ARS_MODEL_TIERING="economy"
```

Fonte: <https://github.com/Imbad0202/academic-research-skills/blob/main/shared/model_tiering.md>

## Passo 14: ajustar os gatilhos para o português

Cada habilidade tem um bloco de palavras de gatilho, que decide se a skill é acionada. O pacote já traz gatilhos em inglês e em chinês tradicional. Se uma habilidade não dispara quando você pede em português, acrescente os termos que você realmente usa, escritos como você escreveria num chat.

O modo socrático (deep-research) e o modo de plano (academic-paper) são ativados por intenção, não por palavra exata, então não precisam dessa edição.

1. Ação: acrescente os termos em português ao bloco Trigger Keywords do arquivo SKILL.md de cada habilidade. Onde: no arquivo da habilidade. Resultado esperado: a habilidade passa a responder ao seu pedido em português, sem que você troque a frase.

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Quanto custa rodar o pipeline

Rodar o pipeline completo num artigo de 15 mil palavras sai por US$ 3 a 7, em preços de lista de setembro de 2026, antes de qualquer desconto de cache. O desconto de cache entra por fora desse número, e a faixa vale para o artigo inteiro, não para uma etapa isolada.

O número mede o processamento, não o tempo que você gasta decidindo nos checkpoints. A conferência de referências e de afirmações roda enquanto você faz outras coisas, e o pipeline para em cada checkpoint esperando o seu aval. É essa parada que mantém a decisão com você.

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Exemplo completo

![Ordem na sessão: entrada, experimentos, checagem de citações, estilo IEEE e LaTeX.](figuras/19-exemplo-completo.png)

_Ordem na sessão: entrada, experimentos, checagem de citações, estilo IEEE e LaTeX._

Imagine que você tem um rascunho de artigo de 15 mil palavras numa pasta e precisa enviá-lo a uma revista que pede IEEE. Antes de abrir a sessão, você define no shell as variáveis da auditoria de afirmações e do escalonamento de modelos. Depois abre o Claude Code na pasta do rascunho.

Na sessão, a ordem prática é esta: diga a frase de entrada com o artigo pronto, declare a situação dos experimentos no checkpoint, peça a checagem de citações com a frase Check citations e, depois, troque o estilo para IEEE. Por último, peça a conversão para LaTeX. Se a auditoria marcar uma referência como fabricada, a saída não passa pela porta do formatador, e a correção começa por reanalisar a citação antes de formatar de novo.

Ao longo do processo, o comando status mostra o andamento do pipeline e o checkpoint que espera o seu aval.

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Teste de pronto

- [ ] Rode o comando status na sessão e confira que a resposta mostra o andamento do pipeline.
- [ ] Rode o comando do plano guiado e confirme que o ARS faz perguntas sobre o artigo, em vez de escrever o texto.
- [ ] Depois da checagem de citações, cada referência do seu artigo tem um resultado registrado, e as que têm aviso de retratação aparecem como disputed.
- [ ] Com ARS_CLAIM_AUDIT definido, a auditoria passa a julgar cada âncora contra a fonte citada.
- [ ] Se houver uma referência fabricada, a saída é recusada pela porta do formatador e não sai do pipeline.

```
status
```

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Erros comuns e cuidados

Confira estes pontos antes de confiar no resultado. O ARS aponta onde a citação não existe e onde a afirmação não se sustenta na fonte citada. O que isso significa para o argumento continua sendo decisão do autor.

- Pasta errada: o ARS só trabalha com os arquivos que a sessão enxerga. Confira a pasta antes de rodar qualquer skill.
- Integridade não prova dado autêntico: o ARS confere o manuscrito e o processo relatado, incluindo existência de citação, alinhamento entre afirmação e fonte e declaração de experimentos. Ele não estabelece que os procedimentos foram realmente feitos, que os dados são autênticos ou que os resultados se reproduzem. Uma fabricação relatada de forma consistente pode passar.
- Auditoria de afirmações: a calibração embutida roda com um juiz sintético sobre um conjunto de teste, e ainda não há resultado de juiz ao vivo registrado no projeto. Trate o veredito como apoio, não como prova.
- Verificação cruzada: ela envia trechos a outro modelo. Ative só depois de ler o mapa de dados e com o seu consentimento. O verificador recomendado é provisório e não deve ser tratado como definitivo.
- Gatilho que não dispara: confira se o termo em português está no bloco Trigger Keywords da habilidade. Nos modos de plano e socrático, a ativação é por intenção.
- Formatação fora do APA: o agente de conformidade relata achados e não corrige tudo sozinho. Confira o que ele apontou.
- PDF e DOCX: sem tectonic não há PDF, e sem Pandoc não há DOCX. O Markdown funciona sem os dois.
- Escalonamento de modelos: economy não desce abaixo da classe Opus, e sem a variável nada muda no comportamento.
- Custo: o valor de US$ 3 a 7 é de preços de lista de setembro de 2026, antes do desconto de cache.

Fonte: <https://github.com/Imbad0202/academic-research-skills/blob/main/CHANGELOG.md>

## Glossário

- Claude Code: ferramenta de linha de comando da Anthropic que roda no terminal e executa tarefas com comandos em linguagem natural.
- Skill: instrução que ensina o agente a fazer uma tarefa específica.
- Plugin: pacote que entrega comandos, agentes e skills de uma vez.
- Marketplace: catálogo de plugins que o Claude Code consulta para encontrar um pacote.
- Agente: componente do pipeline que cuida de uma tarefa específica.
- Orquestrador: componente que conduz as etapas do pipeline e para nos checkpoints.
- Checkpoint: pausa em que o ARS espera a sua confirmação antes de avançar.
- Portão de integridade: etapa obrigatória, nos estágios 2.5 e 4.5, que confere citações e afirmações antes de seguir.
- Âncora de localização: marcação em cada citação que indica o trecho da fonte onde a afirmação deveria estar.
- Verificação cruzada: conferência feita por outro modelo, de outra empresa, com o seu consentimento.
- Escalonamento de modelos: uso de modelos de porte diferente conforme a tarefa de cada agente.
- Passaporte de material (Material Passport): registro da origem, da configuração e das limitações de cada insumo do trabalho.
- Pandoc: conversor de formatos de texto, usado para gerar DOCX.
- tectonic: compilador de LaTeX que gera o PDF.
- Gatilho: palavra ou intenção que faz uma habilidade ser acionada.

## Plano de 7 dias

- Dia 1: passos 1 a 3, registrar o marketplace, instalar o pacote e abrir o Claude Code na pasta do artigo.
- Dia 2: passos 4 e 5, validar com o plano guiado e rodar o teste de disparo único.
- Dia 3: passos 6 e 7, entrar com o artigo pronto e declarar a situação dos experimentos.
- Dia 4: passos 8 e 9, checar cada citação e ligar a auditoria de afirmações.
- Dia 5: passos 10 e 11, converter o estilo das citações e gerar o LaTeX.
- Dia 6: passos 12 a 14, ativar a verificação com segundo modelo, escolher o escalonamento e ajustar os gatilhos.
- Dia 7: teste de pronto com o comando status, e releitura dos cuidados antes de confiar no resultado.

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Para onde ir depois

No repositório do projeto, leia primeiro o guia de instalação (docs/SETUP.md) e o mapa de dados (docs/DATA_FLOWS.md) antes de ligar qualquer caminho que envie dados para fora.

Depois, leia a arquitetura do pipeline (docs/ARCHITECTURE.md) e a lista de riscos conhecidos (docs/RISK_REGISTER.md), que mostra quais controles cobrem cada risco e o que ainda está aberto. O guia de desempenho (docs/PERFORMANCE.md) traz os orçamentos de tokens por modo.

Pratique com um artigo que você já conhece: rode o pipeline num capítulo, compare os vereditos da checagem com o que você sabe das fontes e anote onde discordou. Essa comparação mostra onde termina o que a máquina confere e começa o que é seu.

Fonte: <https://github.com/Imbad0202/academic-research-skills>

## Além do vídeo

- Instalação pelo claude.ai ou pelo Claude Desktop, em planos pagos: o caminho é Customize, Plugins, Add marketplace, com o mesmo repositório. Hooks e agentes de plugin não rodam no chat comum.
- Importação pelo Claude Science: as cinco skills podem ser importadas pelo GitHub, mas comandos de barra, hooks e orquestração por subagentes não são transferidos. A importação é um retrato do momento e precisa ser refeita a cada atualização.
- Outras distribuições: há uma versão nativa para o Codex CLI e um wrapper para o Pi. Já a distribuição comunitária para o DeepSeek Harness não porta os hooks do Claude Code e não foi auditada pelo mantenedor do ARS.
- Experiment Agent: skill companheira para rodar experimentos entre a etapa de pesquisa e a etapa de escrita, sem exigir mudança no ARS.
- Academic Paper Reviewer: painel de sete agentes para revisão por pares, com modo de calibração. As revisões ao vivo ainda não estão calibradas, e nenhum número total é mapeado para aceitar ou rejeitar.
- SR-Screener: triagem protocolada de estudos para revisões sistemáticas, com dois revisores cegos por IA e um adjudicador que decide os conflitos.
- Stage 6 do pipeline: gera um registro do processo de criação com avaliação de colaboração em seis dimensões, em notas de 1 a 100.
