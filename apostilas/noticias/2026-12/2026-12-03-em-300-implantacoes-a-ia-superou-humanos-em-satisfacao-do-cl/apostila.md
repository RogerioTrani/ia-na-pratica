# Em 300 implantações, a IA superou humanos em satisfação do cliente

_2026-12-03 · noticia_

Esta apostila explica o relato do CEO da RichPanel, Amit, sobre cerca de 300 implantações de atendimento automatizado com IA feitas nos últimos seis meses. Você vai entender por que o gargalo do atendimento costuma estar nas ferramentas e nos procedimentos em volta do modelo, e não no modelo em si. Também vai ver como a operação separa um agente chefe, que usa um modelo mais forte, de uma linha de frente, que usa um modelo mais barato em grande volume. No fim, você terá um roteiro simples para checar se a sua operação depende de processos que ninguém escreveu.

## O fato

Amit, CEO da RichPanel, afirmou que a empresa ajuda clientes a automatizar o atendimento e a rodar centrais de contato com uma equipe bem menor. Segundo ele, a RichPanel fez cerca de 300 implantações nos últimos seis meses, desde o lançamento dessa abordagem. Em cada uma delas, a IA superou agentes humanos de suporte em satisfação do cliente.

O relato foi publicado pela OpenAI, e a RichPanel usa modelos da OpenAI em cada um dos agentes da plataforma. O número mais citado é o de equipe: segundo o CEO, os clientes passaram a precisar de cerca de metade da equipe que antes exigiam.

Fonte: <https://openai.com/business/customer-stories/intuit>

## Por que isso importa

Atendimento ao cliente costuma crescer junto com o volume de conversas. Quanto mais gente pede ajuda, mais atendentes a empresa contrata, e a conta cresce na mesma proporção. Automatizar com IA só faz sentido econômico se a IA responder bem e custar pouco por conversa.

O ponto do relato é que a qualidade da resposta depende de mais do que o modelo. Um modelo bem escolhido ainda precisa de ferramentas para consultar e agir, e de regras claras para saber o que fazer em cada caso. Sem isso, a IA até entende a pergunta, mas não consegue resolver.

Fonte: <https://openai.com/business/customer-stories/intuit>

## O gargalo está em volta do modelo

![O modelo depende de ferramentas conectadas e de processos escritos para agir.](figuras/03-o-gargalo-esta-em-volta-do-modelo.png)

_O modelo depende de ferramentas conectadas e de processos escritos para agir._

Segundo o CEO, a lição que a RichPanel aprendeu com a maioria dos clientes é que o problema quase nunca é a inteligência do modelo. O travamento vem de dois lugares: ferramentas que não estão conectadas ao modelo e processos que ninguém escreveu.

Ferramenta, aqui, é qualquer recurso que a IA usa para agir, como consultar um cadastro ou registrar uma solicitação. Se essa ferramenta não está ligada ao modelo, ele não consegue usá-la, mesmo sendo capaz. Procedimento não escrito, ou SOP, é a regra de como o atendimento deve ser feito. Quando ela existe só na cabeça da equipe, a IA não tem o que seguir.

Fonte: <https://openai.com/business/customer-stories/intuit>

## Dois níveis: agente chefe e linha de frente

![O agente chefe cria ferramentas e procedimentos; a linha de frente atende os clientes.](figuras/04-dois-niveis-agente-chefe-e-linha-de-fren.png)

_O agente chefe cria ferramentas e procedimentos; a linha de frente atende os clientes._

A operação da RichPanel tem dois níveis. No topo está um agente chefe, que a empresa chama de Boss AI. Ele é responsável por criar as ferramentas e os procedimentos que os agentes de atendimento vão seguir. Como esse trabalho exige precisão e profundidade, ele usa um modelo de fronteira, o mais forte disponível.

Na linha de frente estão os agentes que conversam com os clientes. Como o volume pode chegar a centenas de milhares de conversas, o que pesa ali é o equilíbrio entre custo e inteligência. Por isso a operação usa um modelo mais barato nessa etapa.

Exemplo: imagine uma central que atende milhares de pedidos de troca por dia. O agente chefe define, uma vez, o passo a passo de uma troca e a ferramenta que consulta o pedido. A linha de frente repete esse passo em cada conversa, e o custo de cada uma importa muito. Trocar tudo pelo modelo mais barato, porém, não funciona: o trabalho de construir as regras exige o modelo mais forte.

Fonte: <https://openai.com/business/customer-stories/intuit>

## Por que tarefas longas ficaram viáveis

Uma tarefa longa é um fluxo com muitos passos encadeados, em que cada resposta depende das anteriores. Segundo o CEO, esse tipo de fluxo costumava pesar demais na conta, e por isso ficava de fora da automação.

Com modelos que sustentam tarefas longas a um custo eficiente, esse trabalho passou a rodar sem tirar a operação do orçamento. É isso que abre espaço para agentes de IA em tarefas que antes eram caras demais.

Fonte: <https://openai.com/business/customer-stories/intuit>

## Os números

- Cerca de 300 implantações: número de operações de atendimento feitas pela RichPanel desde o lançamento, nos últimos seis meses. Ele mostra escala, mas não diz quanto cada operação se parece com a sua, nem o tamanho de cada uma.
- Metade da equipe: segundo o CEO, o número de pessoas necessárias caiu para cerca de metade do que era preciso antes da implantação. Ele mede a equipe, não a qualidade do atendimento, e vale para a operação dos clientes da RichPanel.
- Seis meses: período em que as implantações foram feitas. Com esse prazo, não dá para concluir como o resultado se comporta ao longo de anos.

Fonte: <https://openai.com/business/customer-stories/intuit>

## O que muda para você

Se você leva atendimento ou operação, a lição prática é olhar para a sua equipe antes de olhar para o modelo. Antes de escolher uma IA, vale responder: quais ferramentas o atendimento usa hoje, e a IA consegue acessá-las? Quais regras a equipe segue, e elas estão escritas?

Exemplo: uma equipe quer automatizar o atendimento de dúvidas sobre entrega. Se a regra de reembolso só existe na memória do atendente mais antigo, a IA vai responder de forma diferente a cada vez. Escrever a regra e conectar a ferramenta de consulta de pedidos ao modelo resolve mais do que trocar de modelo.

Fonte: <https://openai.com/business/customer-stories/intuit>

## O que fazer hoje

![Quatro passos para organizar o atendimento antes de automatizar com IA.](figuras/08-o-que-fazer-hoje.png)

_Quatro passos para organizar o atendimento antes de automatizar com IA._

1. Liste os processos que a sua equipe faz sem nenhum texto escrito. Resultado esperado: uma lista de procedimentos que hoje dependem só da memória de alguém.
2. Verifique, uma a uma, se as ferramentas que o atendimento usa estão conectadas ao modelo. Resultado esperado: você sabe quais ferramentas a IA não consegue usar.
3. Escreva cada procedimento da lista como passo a passo, com a situação, a ação e o resultado. Resultado esperado: a IA e a equipe passam a seguir o mesmo roteiro.
4. Separe o trabalho de criar regras, que pede o modelo mais forte, do trabalho repetitivo de atender, que pode usar um modelo mais barato. Resultado esperado: você sabe em que etapa cada modelo se justifica.

Fonte: <https://openai.com/business/customer-stories/intuit>

## O que conferir

- O dado de satisfação e o de equipe vêm do relato do CEO da RichPanel, que descreve o próprio serviço. Trate como relato do fornecedor, não como medição independente.
- Só com esse relato não dá para saber qual é o perfil das 300 implantações, nem se o resultado vale para qualquer tipo de operação. Antes de confiar, compare com o seu volume e com o tipo de conversa que a sua equipe atende.
- Conectar uma ferramenta ao modelo não garante que ela esteja certa. Teste cada uma antes de deixar a IA usá-la com clientes reais.
- Trocar o modelo para o mais barato na linha de frente exige revisão do que ele responde. O relato não detalha como essa checagem é feita, então ela precisa ser definida na sua operação.
- Um procedimento escrito só ajuda se estiver atualizado. Quando a regra mudar, o texto precisa mudar junto.

Fonte: <https://openai.com/business/customer-stories/intuit>

## Glossário

- Agente de IA: programa que usa um modelo de linguagem para executar uma tarefa, podendo consultar ferramentas e seguir regras.
- Agente chefe: agente que cria as ferramentas e os procedimentos usados pelos agentes de atendimento.
- Linha de frente: agentes que atendem diretamente os clientes, em grande volume.
- Modelo de fronteira: modelo mais avançado e mais caro de cada geração, usado quando precisão e profundidade importam mais que o custo.
- Procedimento escrito (SOP): descrição de como uma tarefa deve ser feita, passo a passo, para que qualquer pessoa ou IA a execute do mesmo jeito.
- Tarefa longa: fluxo com muitos passos encadeados, em que cada etapa depende das anteriores.
- Ferramenta: recurso que a IA usa para agir, como consultar um cadastro ou registrar uma solicitação.

## Para onde ir depois

- Releia a seção Os números e anote, para o seu caso, qual medida de equipe ou de satisfação você acompanharia.
- Faça o levantamento dos procedimentos que existem só na memória da equipe e escolha o primeiro a ser escrito.
- Teste uma ferramenta conectada ao modelo com um caso real de baixo risco e observe se a resposta segue a regra escrita.

## Além do vídeo

- A RichPanel tem vários agentes dentro da própria plataforma, e todos usam modelos da OpenAI, cada um na etapa que precisa.
- O agente chefe da RichPanel é o que treina a IA da linha de frente, criando as ferramentas e os procedimentos que ela segue.
