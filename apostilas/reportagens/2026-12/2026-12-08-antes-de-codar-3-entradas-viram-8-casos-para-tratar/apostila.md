# Antes de codar, 3 entradas viram 8 casos para tratar

_2026-12-08 · reportagem_

Esta apostila ensina a desenhar um sistema antes de programá-lo. Você vai ver por que o desenho inicial evita escopo que cresce sem controle, retrabalho e dívida técnica. O exemplo é um sistema que lê transações de um arquivo CSV, filtra um mês e gera um relatório por categoria. Ao final, você saberá listar os casos de uso a partir das entradas, transformar cada caso em requisito, separar o sistema em componentes com funções próprias e decidir quando usar TDD e telemetria.

## O contexto

Escrever código é uma tarefa cada vez mais comum, porque computadores estão presentes em quase todas as áreas, da saúde às finanças. Sistemas que sustentam essas operações precisam ser eficientes, fáceis de escalar, de manter e de depurar. Também precisam permitir que outras pessoas contribuam sem dificuldade.

Um desenho ruim produz problemas conhecidos: escopo que cresce sem controle, equipe desalinhada, atrasos, recursos mal distribuídos e sistemas que ninguém consegue entender direito. Sem um desenho sólido, a equipe acumula dívida técnica, que é o custo de manutenção que volta mais tarde e atrasa o progresso de longo prazo.

Desenhar antes de implementar reduz riscos e evita descobertas tardias. Quando as regras e os casos de borda estão definidos no papel, a reescrita tende a chegar mais cedo e com menos custo. O objetivo é aplicar esses elementos de forma correta, para que o projeto dê certo no curto e no longo prazo.

## Os elementos do desenho

O desenho de software tem cinco elementos principais. O primeiro é a declaração do problema, uma descrição clara e concisa do que precisa ser resolvido, com o seu escopo. O segundo são os casos de uso, que listam todas as interações possíveis do usuário com o software para chegar ao resultado desejado. Eles alimentam a arquitetura, porque ajudam a cobrir tanto os casos comuns quanto os casos de borda.

O terceiro são os requisitos, que definem o que o software deve fazer, seus limites, comportamentos e capacidades em cada caso de uso. O quarto é a arquitetura, a estrutura de alto nível que mostra como atender aos requisitos, com componentes, interações e o fluxo dos dados. O quinto é o desenho detalhado, que refina a arquitetura em projetos específicos de cada componente, prontos para implementação.

Dois fatores valem durante todas as etapas. Um deles são as premissas, que precisam ser identificadas e declaradas, pois podem aparecer em qualquer fase e influenciam o foco e a complexidade. O outro é a documentação, que deve acompanhar cada etapa. Ela é o registro formal do desenho e ajuda em apresentações para a gestão, na integração de novas pessoas e no retorno ao projeto depois de uma pausa, porque ninguém deve confiar apenas na própria memória.

## Problema e escopo

Todo projeto bem definido começa pela definição do problema, antes do desenho e da implementação. Um problema bem definido garante que o software atenda às necessidades do usuário, seja fácil de manter e cresça bem ao longo do tempo. O exemplo desta apostila é um sistema de categorização de despesas financeiras, que processa e analisa dados de transações. Ele faz parte de uma solução maior de gestão financeira e precisa ser fácil de depurar, manter e escalar.

A declaração do problema, neste exemplo, é: projetar uma solução de software que categorize despesas mensais e gere um relatório a partir de uma lista de transações. O escopo detalha as tarefas menores que levam a esse objetivo. Ele inclui a leitura de uma lista de transações fornecida como entrada, o filtro das transações de um mês, a análise e categorização, e a geração de um relatório para cada categoria de despesa. Desempenho e otimização de memória ficam de fora, por causa do alcance limitado do exemplo. Mesmo assim, convém pensar na escalabilidade futura, porque escolhas simples, como a estrutura de dados, evitam reescritas grandes quando o sistema crescer.

As premissas deste exemplo são três: a lista de transações chega como um arquivo CSV com as colunas Date, Description, Amount, Type, Category Label; as categorias de despesa chegam por um arquivo JSON; e o software roda em um ambiente de shell, com as entradas recebidas como argumentos de linha de comando.

## Casos de uso: três entradas, oito cenários

Casos de uso mostram como o usuário usa o sistema para cumprir um objetivo. Eles precisam ser precisos e válidos. Se faltar algum caso, o desenho fica incompleto e pouco robusto, e as redefinições custam tempo e recursos. Por outro lado, listar casos sem avaliar se são viáveis torna o desenho complexo demais para manter no curto prazo.

No exemplo, o usuário fornece três entradas ao rodar o programa no shell: um CSV com as transações, um número de mês e um JSON com as categorias de despesa. Cada entrada pode ser válida ou inválida. Com duas possibilidades por entrada, há oito casos possíveis. Também é preciso considerar como as entradas se relacionam, porque elas podem interagir de maneiras que não aparecem à primeira vista. Os critérios de validade são estes:

- CSV: válido se estiver no formato da premissa, com as colunas Date, Description, Amount, Type, Category Label.
- Número do mês: válido se estiver entre 1 e 12.
- JSON: válido se contiver as categorias de despesa no formato JSON correto.
- Qualquer entrada é inválida se não atender ao critério definido ou se estiver ausente.

## Requisitos

Os requisitos definem o comportamento esperado, os limites e as capacidades de cada caso de uso. Eles são a base da arquitetura, das especificações e da implementação. Por isso, cada caso inválido precisa de uma resposta definida: erro com encerramento, ou tratamento específico.

- O script recebe três entradas: um CSV de transações, um número de mês e um JSON de categorias de despesa.
- O script verifica todas as entradas.
- O script mostra um erro e encerra se o CSV não puder ser aberto ou não seguir o formato da premissa.
- O script mostra um erro e encerra se o JSON não puder ser aberto.
- O script mostra um erro se o número do mês não estiver entre 1 e 12.
- O script lê cada transação e a carrega em uma estrutura de dados.
- O script filtra as transações pelo mês informado.
- O script carrega as categorias de despesa do JSON em uma estrutura de dados.
- O script categoriza as transações pelo rótulo de categoria informado no CSV.
- O script lança uma exceção se um rótulo do CSV não existir entre as categorias do JSON.
- O script usa uma função de categorização para atribuir as transações às categorias do JSON.
- Uma classe encapsula as transações categorizadas e oferece interfaces para modificá-las e acessá-las.
- O script calcula estatísticas e gera o relatório das transações categorizadas.

## Arquitetura: cada parte com uma função

A arquitetura é o plano geral do sistema. Ela organiza as funções do software em componentes distintos, mostra como eles se relacionam e mapeia o fluxo de controle e de dados. Um bom desenho segue o princípio da modularidade: o sistema é dividido em componentes autocontidos, com funções específicas. Isso facilita testar, manter e escalar cada parte.

Os componentes devem ter acoplamento fraco. Cada um interage com os outros por interfaces ou APIs bem definidas, com dependências mínimas. Os detalhes internos ficam encapsulados, e apenas as informações necessárias para a interação são expostas. Cada componente também deve tratar seus próprios erros e exceções, o que garante robustez e isolamento de falhas.

Em alguns casos, porém, convém centralizar o tratamento de erros. Isso reduz redundância, melhora a consistência e facilita a manutenção. A escolha entre tratar erros localmente ou de forma centralizada depende da complexidade do sistema e da forma como os componentes interagem.

## Componentes da arquitetura

O fluxo começa na verificação das entradas. Depois, as transações são filtradas pelo mês e categorizadas. O registro financeiro guarda o resultado, e a geração de relatório usa esses dados. A telemetria acompanha o conjunto. Cada componente tem uma função:

- Carregar e verificar entradas: recebe o CSV, o JSON e o número do mês, verifica a validade e carrega os dados em estruturas.
- Filtro por tempo: filtra as transações pelo mês informado e guarda o resultado em uma estrutura de dados.
- Categorização por rótulo: classifica as transações pelo rótulo de categoria do CSV.
- Categorização por descrição: classifica as transações com um algoritmo baseado na descrição de cada uma.
- Registro financeiro: guarda todas as transações categorizadas para o processamento posterior. Ele separa o pós-processamento da categorização e oferece métodos para atualizar ou recuperar os conjuntos de dados.
- Geração de relatório: produz os relatórios de despesa a partir dos dados categorizados.
- Telemetria: acompanha o desempenho dos outros componentes, o fluxo das transações e a garantia de que cada uma foi categorizada por rótulo ou por descrição.

## Telemetria e TDD

Telemetria é o registro do comportamento do software em uso. Ela é muito útil para depurar e avaliar desempenho em ambientes reais. Em sistemas pequenos, um registro simples de erros e de desempenho pode bastar. A decisão de implementar telemetria deve considerar a complexidade do sistema e as exigências operacionais. Como ela fornece um retorno útil para melhorar o desenho nas próximas iterações, vale incluí-la na lista de componentes.

TDD, o desenvolvimento guiado por testes, é a abordagem em que o teste de cada componente é escrito antes da implementação. Assim, a regra nasce definida. O desenho considera os testes desde o início para garantir que cada componente atenda aos requisitos. Essa prática é forte para a qualidade do código, mas não serve para todos os projetos. Em prototipagem rápida ou desenvolvimento exploratório, os testes podem ficar em segundo plano nas primeiras iterações.

## Linguagem e estruturas de dados

A escolha da linguagem depende de vários fatores. Ela precisa atender aos requisitos do software, ser estável e ter uma comunidade de desenvolvedores ativa e com bom suporte. Também pesam o desempenho, a escalabilidade e o suporte às principais plataformas. Quem vai implementar o desenho precisa dominar a linguagem escolhida. No exemplo, a escolha é Python, por atender aos requisitos do projeto, ter uma comunidade robusta e ser estável.

As transações são carregadas do CSV em um DataFrame do Pandas, uma tabela em memória, com linhas e colunas, própria para analisar e processar dados tabulares. Para o relatório, as transações categorizadas ficam em uma classe de conjunto de dados, junto com estatísticas como o total de transações, a média e o valor máximo. Essa separação deixa o conjunto de dados responsável pelo processamento e o relatório responsável pela apresentação. Ela facilita o reaproveitamento, a manutenção e a extensão do sistema. A classe tem como membros o nome da categoria, a descrição, o DataFrame das transações, a contagem, a média e o máximo, além de métodos para definir e obter o DataFrame e para salvá-lo em CSV, útil na depuração. Veja a inicialização da classe:

```
self.dataframe = pd.DataFrame(columns=keys)
```

## Registro financeiro

O registro financeiro organiza os conjuntos de dados de cada categoria de despesa. Ele mantém uma coleção estruturada de DataFrames, cada um com as transações e as estatísticas resumidas. Os nomes válidos de categoria ficam em uma tupla, e o registro recusa qualquer nome que não esteja nela. As colunas padronizadas dos conjuntos são definidas assim:

Ao receber um novo DataFrame para uma categoria, o registro junta esses dados aos que já existem. Um DataFrame vazio não é adicionado. Para recuperar um conjunto, o usuário informa o nome da categoria. Os nomes do exemplo, como Investment, Expense e Savings, servem apenas como ilustração.

```
KEYS = ( "Date" , "Description" , "Amount" , "Transaction Type" , "Category" , "Account Name" , "Labels" , "Notes" )
```

## Relatório e estatísticas

O componente de relatório lê os conjuntos de dados categorizados do registro e calcula as estatísticas principais: o valor máximo, a média e a contagem de transações. Ele também pode exibir as transações de cada categoria de forma organizada no shell. O cálculo usa NumPy, e a formatação das tabelas no shell pode usar o Tabulate, se for necessário.

Os testes desse componente conferem se média, máximo e total estão corretos e se a exibição dos conjuntos no shell é fiel aos dados. Quando o conjunto está vazio, o cálculo não é feito. Os valores monetários são arredondados para duas casas decimais.

## Como funciona na prática

Como o mês está fora da faixa de 1 a 12, o requisito manda mostrar um erro e encerrar. O caso é inválido por uma única entrada, e a resposta é a mesma: o programa para e informa o problema.

Exemplo: o usuário roda o programa com um CSV válido, um JSON válido e o mês 3. Uma das transações traz um rótulo de categoria que não existe no JSON. Esse é o caso difícil desta combinação. O requisito prevê uma exceção nesse ponto, mas o tratamento completo, como continuar o processamento ou parar, precisa ser decidido pelo projeto antes da implementação.

## O que ainda não se sabe

- A implementação fica para depois do desenho. Durante o desenvolvimento costumam surgir desafios novos, e isso exige revisar requisitos, arquitetura e especificações.
- Desempenho e otimização de memória ficam fora deste escopo. A escolha de estruturas de dados, porém, já influencia o crescimento futuro.
- O caso de rótulo de categoria que não existe no JSON precisa de tratamento definido antes de programar. O requisito prevê uma exceção, mas o restante do comportamento depende do projeto.
- TDD não serve a todos os projetos. Em prototipagem rápida, os testes podem ser priorizados depois das primeiras iterações.
- O tratamento de erros pode ser local ou centralizado. A escolha depende da complexidade do sistema e da forma como os componentes interagem.
- A telemetria deve ser proporcional ao sistema. Em sistemas pequenos, um registro simples de erros pode ser suficiente.
- A escolha da linguagem e do conjunto de bibliotecas depende do conhecimento de quem implementa, do tempo disponível e dos recursos do projeto.

## O que você pode fazer

1. escreva a declaração do problema em uma frase clara, com o objetivo principal. Resultado esperado: uma frase que diz o que o software faz e para quem.
2. liste o que entra e o que fica de fora do escopo, e registre as premissas. Resultado esperado: três listas separadas, de inclusões, exclusões e premissas.
3. liste as entradas e marque cada uma como válida ou inválida. Resultado esperado: a combinação completa de casos, com dois possíveis por entrada.
4. transforme cada caso em requisito, dizendo o que o programa faz. Resultado esperado: cada caso inválido tem um comportamento definido, seja erro com encerramento, seja tratamento específico.
5. desenhe a arquitetura, com os componentes, suas interações e o fluxo de dados. Resultado esperado: cada componente com uma função única e interfaces definidas.
6. detalhe cada componente, com as estruturas de dados e os testes que ele precisa passar. Resultado esperado: uma lista de testes por componente, escrita antes do código.
7. documente cada etapa. Resultado esperado: um registro que serve para apresentações, para integrar novas pessoas e para retomar o projeto depois de uma pausa.

## Glossário

- Escopo: o que o software inclui e o que fica de fora para atingir o objetivo.
- Caso de uso: uma forma como o usuário interage com o sistema para chegar a um resultado.
- Requisito: comportamento, limite ou capacidade que o sistema precisa ter.
- Arquitetura: estrutura de alto nível, com componentes, interações e fluxo de dados.
- Premissa: suposição adotada no desenho, que precisa ser declarada.
- Acoplamento fraco: componentes que dependem uns dos outros o mínimo possível, por meio de interfaces bem definidas.
- Dívida técnica: custo de manutenção que aparece quando decisões de desenho foram adiadas ou mal feitas.
- TDD: desenvolvimento guiado por testes, em que o teste de cada componente é escrito antes da implementação.
- Telemetria: registro do comportamento do software em uso, para depuração e avaliação de desempenho.
- CSV: arquivo de texto com valores separados por vírgula, organizados em linhas e colunas.
- JSON: formato de texto que organiza dados em pares de chave e valor.
- DataFrame: tabela em memória, com linhas e colunas, usada para analisar dados em Python.
- Exceção: sinal de erro que interrompe o fluxo normal do programa até ser tratado.

## Para onde ir depois

- Escolha um problema pequeno do seu dia a dia e aplique os sete passos desta apostila antes de escrever qualquer código.
- Pratique a contagem de casos: para cada entrada, liste o que é válido e o que é inválido, e depois combine as possibilidades.
- Quando começar a implementar e surgirem problemas novos, volte aos requisitos e à arquitetura antes de mudar o código.

## Além do vídeo

- Trecho de calculateStats que converte os valores de débito em negativos antes de calcular a média, o máximo e a contagem, com retorno antecipado quando o conjunto está vazio.
- Método setExampleDatasetToRegistry, que junta o novo DataFrame aos dados já existentes na categoria e ignora DataFrame vazio.
- Método getValue, que mostra um aviso e devolve None quando a coluna pedida não existe, evitando KeyError.
- Mensagem de erro do registro financeiro quando o nome da categoria não é válido, com a lista dos nomes aceitos.
