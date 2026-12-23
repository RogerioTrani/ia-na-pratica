# Seu PDF virou programa de áudio com até dez vozes

_2026-12-23 · noticia_

O Google anunciou em 16 de julho de 2026 que o NotebookLM passou a se chamar Gemini Notebook: é o mesmo produto independente, agora mais integrado ao ecossistema Google e equipado com um computador seguro na nuvem, capaz de escrever e executar código dentro do caderno. Junto dessa mudança veio o Immersive Audio Overviews, formato ainda em beta que transforma o resumo de áudio em programa, com música, efeito sonoro, sotaques novos e até 10 apresentadores com papel definido. Esta apostila explica o que cada parte do anúncio significa, quem já tem acesso a cada recurso, onde estão os limites e as promessas ainda não entregues. No fim você sabe entrar no modo imersivo, gerar o áudio a partir do que já carregou no caderno, comparar a versão imersiva com a comum e decidir, com critério, onde vale colocar um documento seu.

## O fato

![As três camadas da mudança: o nome, a capacidade técnica e o formato de saída.](figuras/01-o-fato.png)

_As três camadas da mudança: o nome, a capacidade técnica e o formato de saída._

Em 16 de julho de 2026, o Google anunciou que o NotebookLM agora é Gemini Notebook. O texto do anúncio é assinado por Josh Woodward, VP do Google Labs, do Gemini app e do AI Studio, no blog oficial do Google.

A mudança vem em três camadas. A primeira é o nome: o produto deixa de carregar a marca NotebookLM e passa a se chamar Gemini Notebook. A segunda é a capacidade técnica: cada caderno recebeu um computador seguro na nuvem, que permite ao próprio Gemini Notebook escrever e executar código sobre as fontes que você carregou. A terceira é o formato de saída: o resumo falado ganhou o Immersive Audio Overviews, um formato em beta que inclui música, efeito sonoro, sotaques novos e até 10 apresentadores por áudio, cada um com papel definido.

O Google informa que mais de 30 milhões de pessoas e mais de 600 mil organizações usam o produto, números apresentados junto do anúncio do nome novo. O ponto de partida histórico também está no anúncio: a ferramenta foi introduzida no Google I/O de 2023 como Project Tailwind, com a meta declarada de ajudar as pessoas a aprender.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## Por que isso importa

Renomear produto costuma ser maquiagem. O nome novo indica que a ferramenta foi reposicionada dentro da família Gemini e continua sendo um aplicativo próprio. A empresa descreve o produto como a mesma experiência independente, agora fazendo mais coisas dentro do ecossistema Google, inclusive dentro do Gemini app e da Busca.

A parte que muda o trabalho de verdade é o código. Até então, o caderno devolvia texto, resumo e áudio a partir das suas fontes. Com o computador seguro na nuvem, o sistema pode escrever um programa e rodá-lo ali mesmo, dentro do caderno, para fazer análise de dados com base nas fontes carregadas. Na prática, a ferramenta deixa de responder apenas "o que está escrito aí?" e passa a calcular, ordenar e cruzar o que está nos seus arquivos.

O formato de áudio diz respeito a outra frente: a atenção. Um resumo falado tradicional compete com a leitura, e quase sempre perde. Um programa com trilha, efeito sonoro e vozes conversando compete com podcast, e aí a comparação faz sentido. Para quem produz conteúdo interno, treinamento ou material de estudo, isso abre uma rota: um documento parado no drive pode virar episódio.

O Google cita dois tipos de usuário que já usam o produto assim: donos de negócio criando material de integração interativo e estudantes convertendo anotações em resumos de áudio e vídeo. É o contexto em que o formato novo chega, com uma base grande de uso já instalada.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## A troca de nome: o que muda e o que não muda

O que não muda: O produto continua independente, com app próprio, mantendo a função declarada de ferramenta de pesquisa e estudo. O anúncio é explícito ao dizer que ele permanece um produto autônomo, focado em ser a ferramenta principal de pesquisa de quem usa.

O que muda é o entorno. A empresa passa a tratar o caderno como parte do Gemini, e isso aparece em dois movimentos concretos: o acesso e a criação de notebooks já funcionam dentro do Gemini app, com sincronização completa entre o app e a versão avulsa, e a promessa é levar os notebooks para dentro do AI Mode da Busca.

Para quem usa hoje, a leitura é simples: O endereço e a marca mudam, o conteúdo do caderno fica. Se você tem fontes carregadas, bibliotecas e histórico, o ganho esperado com o novo nome é alcance, não reconstituição de material. Ainda assim, antes de confiar plenamente na transição, confira se os seus cadernos aparecem normalmente nos dois lugares e se a sincronização está ativa na sua conta.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## O computador seguro na nuvem: código dentro do caderno

O anúncio descreve uma atualização que dá a cada caderno um computador seguro na nuvem. Isso permite que o Gemini Notebook escreva e execute código nativamente, para análises de dados mais complexas, com base nas suas fontes. A expressão-chave é "com base nas suas fontes": o código roda em cima dos documentos que você carregou, e não em conhecimento solto do modelo.

Por que isso muda o tipo de pergunta que você pode fazer. Antes, uma pergunta que exige conta, média, ordenação ou comparação devolvia um texto interpretando o documento, e o risco de erro de aritmética era real, porque o modelo estava "estimando" a resposta em linguagem. Quando o sistema escreve um programa e o executa, o cálculo é feito por código, e o resultado de uma soma bem escrita é determinístico. É a diferença entre pedir a alguém que calcule de cabeça e pedir que use uma calculadora.

"Seguro na nuvem" quer dizer que o processamento acontece num ambiente isolado, fora da sua máquina: você não instala interpretador, não abre terminal e não vê o código rodando no seu computador. O resultado chega ao caderno, junto das fontes.

O efeito colateral que merece atenção: Código que roda bem sobre um dado errado continua rodando bem. A execução não valida se a fonte está certa, se falta coluna, se a data está em formato misto ou se a amostra é pequena demais para a conclusão que você quer tirar. A análise fica mais confiável no mecanismo e continua dependendo do julgamento humano na pergunta e na leitura do resultado.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## Immersive Audio Overviews: o resumo que virou programa

O Immersive Audio Overviews é o nome do formato novo de resumo de áudio no Gemini Notebook, apresentado como beta. Em relação ao áudio comum, a diferença está no tipo de produto, e não na qualidade de voz. Música e efeito sonoro entram como parte do resultado final, e não como enfeite depois, e as vozes ganham sotaques novos.

Isso muda o que você ouve. Um resumo de áudio tradicional é alguém lendo o documento em voz alta, com pausas. O formato imersivo se parece com um programa: há abertura, há troca de falas, há marcação sonora de mudança de assunto. A aposta do Google é que essa dramaturgia segura a atenção por mais tempo, e é essa a métrica que importa aqui, e não a quantidade de informação entregue.

Por ser beta, o formato está em fase de teste. Isso tem consequência prática direta: o comportamento pode mudar entre um mês e outro, a qualidade pode variar de um material para outro e a empresa mantém, no próprio resultado, a nota de que a IA generativa é experimental. Quem depende de um áudio estável para um processo fixo deve tratar o imersivo como experiência, não como esteira.

## Até 10 apresentadores, com papel definido

O controle central do formato é o elenco. Você escolhe quantos apresentadores aparecem, com um máximo de 10 por áudio, e define o papel de cada um antes de gerar. Os exemplos de papel citados pelo Google são os de co-apresentadores e o de apresentador com convidado.

"Até 10" é um teto, não uma cota. Um programa com 10 vozes não é melhor que um com duas; em material denso, mais vozes tendem a diluir o fio da explicação e a cansar quem ouve. Comece pequeno, em duas vozes, e aumente só quando o assunto pedir contraponto.

O outro controle é o formato de programa. O sistema sugere modelos prontos, os "shows", e você também pode montar o seu. A ordem das decisões importa: como o áudio sai do conteúdo que já está carregado no caderno, a qualidade da conversa é limitada pela qualidade e pela organização das suas fontes. Escolher o elenco depois de carregar um conjunto de fontes confuso não conserta as fontes.

O bloco abaixo está copiado exatamente como o Google descreve o formato.

```
— Add music and sound effects — Customize the number of hosts (up to 10!) and their roles (co-anchors, host+guest, etc) — Select from a suggested “show” format or customize your own
```

## O caminho de quatro cliques até o programa

![Dentro do caderno: carregar as fontes, selecionar o resumo e clicar em imersivo.](figuras/07-o-caminho-de-quatro-cliques-ate-o-progra.png)

_Dentro do caderno: carregar as fontes, selecionar o resumo e clicar em imersivo._

O percurso é curto e todo dentro do caderno: nada precisa ser instalado. Ele parte do princípio de que as fontes já estão carregadas, porque o áudio é gerado a partir delas no caderno, e não de um texto digitado na hora.

1. Carregue as fontes no caderno antes de qualquer outra coisa: o programa sai do que já está carregado nele, então o resultado esperado aqui é um caderno com as fontes selecionadas e processadas.
2. Selecione o resumo de áudio. O resultado esperado é abrir o painel de geração de áudio, onde o formato é escolhido.
3. Clique em imersivo. O resultado esperado é o formato mudar para o modo imersivo, com as opções de programa e de apresentadores.
4. Escolha um dos programas sugeridos ou monte o seu próprio. O resultado esperado é ter um formato de programa definido, com número de apresentadores e papel de cada um.
5. Aperte gerar. O resultado esperado é um áudio que é um programa, feito a partir das suas fontes, com música, efeito sonoro e sotaques.
6. Confira o número de vozes e os papéis antes de gerar. O resultado esperado é não descobrir depois, ouvindo, que o programa ficou com mais apresentadores do que o assunto pedia.

```
Select audio overview. Click immersive. Choose one of the recommended shows or customize your own. Hit generate.
```

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## Quem tem acesso a quê, hoje

O pacote não chega igual para todo mundo, e misturar as camadas é o erro mais comum nesta história. Executar código dentro do caderno está disponível hoje para quem assina o Google AI Ultra e para clientes Workspace business com AI Ultra Access ou AI Expanded Access.

Para quem paga o Google AI Pro na web, a empresa informa que a execução de código chega ao longo das próximas semanas. "Próximas semanas", num anúncio, é promessa de cronograma, não recurso ativo: se o seu plano é o Pro e você precisa disso para um trabalho com data marcada, a suposição segura é que você ainda não tem.

O Immersive Audio Overviews é beta e está em outra faixa de consideração: ser beta fala do estágio de maturidade do formato, e não do plano de pagamento. Ao testar, confira na sua própria conta o que está habilitado, em vez de assumir pela manchete.

Existe ainda uma terceira camada, que é o lugar onde o caderno aparece. Acesso e criação de notebooks dentro do Gemini app, com sincronização completa entre o app e a versão avulsa, já existem. A entrada dos notebooks no AI Mode da Busca foi anunciada para em breve.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## Fora do app: o caderno vai para o Gemini e para a busca

O movimento anunciado é de ubiquidade. A comparação usada no anúncio é direta: assim como um caderno físico vai a qualquer lugar, o caderno digital deveria estar onde a pessoa trabalha. Por isso o passo atual é permitir abrir e criar notebooks dentro do Gemini app, com sincronização completa entre o app e a experiência avulsa.

O próximo passo é o AI Mode do Search, o modo de resposta da Busca, que ainda não aconteceu no momento do anúncio: a empresa coloca isso como novidade para "em breve". As fontes que você já carregou continuam valendo quando a integração chegar, porque o caderno é o mesmo e a sincronização é entre superfícies, não cópias separadas.

Para quem trabalha pesquisando, isso muda a rotina de um jeito concreto: a consulta começa na busca e o caderno deixa de ser um aplicativo que você precisa lembrar de abrir. A contrapartida é que aumenta a responsabilidade sobre o que está dentro do caderno, já que o conteúdo passa a circular por mais de uma porta de entrada.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## Os números do anúncio

![Número apresentado pela empresa junto do anúncio: mais de 30 milhões de pessoas usando.](figuras/10-os-numeros-do-anuncio.png)

_Número apresentado pela empresa junto do anúncio: mais de 30 milhões de pessoas usando._

Os números abaixo são os que a empresa apresenta junto do anúncio. Eles medem alcance e limite de recurso, e cada um tem um significado próprio, que vale ler com cuidado antes de virar argumento de reunião.

- 16 de julho de 2026: é a data do anúncio oficial do renomeamento no blog do Google, e o marco a partir do qual o nome Gemini Notebook passa a ser usado.
- Google I/O de 2023: O ano em que a ferramenta foi apresentada como Project Tailwind. Serve como referência de idade do produto: três anos de evolução até o nome atual.
- Mais de 30 milhões de pessoas usando: É o público informado pela própria empresa, número de adoção, e não de audiência do novo formato de áudio. Não permite concluir quantas dessas pessoas usam código ou o modo imersivo.
- Mais de 600 mil organizações: A mesma natureza do número anterior, agora no lado corporativo. Indica que o recurso nasce com plateia empresarial, mas a empresa não detalha de que tipo de organização nem de que plano.
- Até 10 apresentadores por áudio: É um teto configurável, não um padrão. Você escolhe quantos, e o papel de cada um antes de gerar.
- 4 passos no caminho até o programa: é a quantidade de ações descritas pelo Google, do resumo de áudio até apertar gerar, sem contar o carregamento das fontes.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## O que muda para você

Imagine que você tem uma ata de reunião de 8 páginas ou um roteiro curto já escrito. Hoje isso vive como arquivo que quase ninguém relê. No caderno, o mesmo documento pode virar um programa de áudio com duas vozes comentando as decisões, e pode também ser a base sobre a qual o sistema roda código para contar prazos, responsáveis e itens sem dono.

A mudança relevante está em o documento passar a ter duas saídas que antes exigiam trabalho manual. A primeira é a distribuição, porque um episódio se consome em deslocamento e a ata escrita não. A segunda é a análise, porque números sobre o seu material são calculados em vez de resumidos em prosa.

Exemplo de uso que não é seu: Um dono de negócio montando material de integração de equipe nova. O documento de processo vira áudio imersivo para o novato ouvir na primeira semana, e a planilha de tarefas do treinamento vira base para o código rodar dentro do caderno e responder o que ainda não foi concluído.

Exemplo para quem estuda: Anotações de uma disciplina viram resumo em áudio. A versão comum serve para revisão rápida de conteúdo; a versão imersiva serve para os trajetos longos, em que a leitura falada não segura a atenção. O critério de escolha deixa de ser "qual é melhor" e passa a ser "qual eu escuto inteira".

Exemplo para quem produz conteúdo: Um relatório que ninguém abriria vira episódio para publicar como material de apoio. Nesse caso, a escolha de material para o primeiro teste deve ser de baixo risco, já que o formato está em beta.

## O que fazer hoje

O exercício abaixo leva cerca de meia hora e não exige plano novo: é um teste de atenção, feito com material que você já tem e que não custa nada se sair ruim.

1. Escolha um material curto e sem risco: Uma ata de reunião, um roteiro ou duas páginas de anotação. O resultado esperado é ter um documento que não prejudica ninguém se o áudio sair ruim.
2. Carregue as fontes no caderno e espere o processamento. O resultado esperado é ver as fontes listadas e prontas no caderno.
3. Gere o resumo de áudio no modo comum. O resultado esperado é um áudio de referência, com o conteúdo que o caderno extraiu das fontes carregadas.
4. Gere o mesmo material no modo imersivo. O resultado esperado é o programa, com música, efeito sonoro e as vozes nos papéis que você definiu.
5. Escute o começo das duas versões e anote qual delas você levaria até o fim. O resultado esperado é uma comparação sua, com material idêntico, que responde à única pergunta que importa neste formato: atenção.
6. Compare o conteúdo do áudio com o documento original. O resultado esperado é identificar o que o programa acrescentou de energia e o que perdeu de precisão.
7. Se você tem acesso liberado para código, peça uma análise numérica sobre a mesma fonte. O resultado esperado é ver a diferença entre um número calculado no caderno e um número resumido em texto.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## O que conferir antes de confiar

Nesta mudança, três coisas são fato confirmado no anúncio, três são promessa e uma é hipótese de mercado. Confundir os grupos é o jeito mais rápido de construir um processo sobre um recurso que você não tem.

São fatos: O renomeamento para Gemini Notebook em 16 de julho de 2026, a existência do computador seguro na nuvem com execução de código já disponível para Google AI Ultra e para Workspace business com AI Ultra Access ou AI Expanded Access, o acesso e a criação de notebooks dentro do Gemini app com sincronização completa, e o formato imersivo em beta com até 10 apresentadores configuráveis.

São promessas com prazo declarado pela empresa: a execução de código para todos os usuários Pro na web, prevista para as próximas semanas, e a entrada dos notebooks no AI Mode da Busca, anunciada para em breve. Nada disso deve entrar num cronograma seu como garantia.

É hipótese, e vale dizer como tal: A ideia de que o formato imersivo retém mais atenção que o resumo falado comum. O anúncio apresenta o formato e o estado beta; a comparação de permanência no áudio é uma expectativa de produto, e só o seu teste com o seu material produz resposta.

- Confira na sua conta o que está habilitado: plano, disponibilidade de execução de código e presença do modo imersivo. Não assuma pela manchete.
- Trate o beta como instável: O comportamento do formato pode mudar, e um áudio aprovado hoje pode sair diferente amanhã.
- Mantenha a ressalva que a própria empresa coloca no resultado: a IA generativa é experimental. Isso vale também para o áudio gerado.
- Confira número por número o que o programa fala, se você for usar o áudio em contexto de decisão. Som e entusiasmo deixam um erro mais apresentável, não mais correto.
- Verifique o que você está colocando como fonte: o áudio sai das fontes carregadas no caderno, então fonte incompleta gera programa incompleto.
- Não use material sensível no primeiro teste. Escolha um documento que não cause prejuízo se o resultado vazar para um áudio mal formulado.
- Confirme os números de uso como informação da empresa, divulgados junto do anúncio, e não como auditoria independente.
- Se você usa o caderno no trabalho, confirme com a administração do seu Workspace se o seu domínio tem AI Ultra Access ou AI Expanded Access antes de desenhar fluxo com código.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## Glossário

- Gemini Notebook: Nome atual do NotebookLM, desde o anúncio de 16 de julho de 2026. Continua sendo um produto independente, focado em pesquisa sobre as suas fontes.
- Project Tailwind: O nome com que a ferramenta foi apresentada no Google I/O de 2023, antes de virar NotebookLM.
- Caderno (notebook): O espaço onde você reúne as fontes de um assunto e gera resumos, áudios e análises a partir delas.
- Computador seguro na nuvem: Ambiente isolado, fora da sua máquina, onde o Gemini Notebook escreve e executa código sobre as suas fontes.
- Executar código: Fazer o sistema escrever um programa e rodá-lo para calcular, ordenar e cruzar dados, em vez de responder apenas em prosa.
- Immersive Audio Overviews: Formato em beta de resumo de áudio no Gemini Notebook, com música, efeito sonoro, sotaques novos e várias vozes.
- Beta: Versão em teste, que ainda pode mudar de comportamento e de qualidade.
- Show (formato de programa): O modelo de apresentação do áudio, escolhido entre sugestões prontas ou montado por você.
- Co-anchors: Formato de programa com dois apresentadores dividindo a condução, citado pelo Google como um dos papéis possíveis.
- Host + guest: Formato de programa com um apresentador conduzindo e um convidado respondendo.
- Google AI Ultra: Plano de assinatura da Google que dá acesso hoje à execução de código no caderno.
- Workspace business: A linha de planos do Google para empresas; com AI Ultra Access ou AI Expanded Access, a execução de código já está liberada.
- Google AI Pro: Plano que, segundo a empresa, recebe a execução de código na web ao longo das próximas semanas.
- Gemini app: O aplicativo do Gemini, onde já é possível acessar e criar notebooks com sincronização com a versão avulsa.
- AI Mode do Search: O modo de resposta da Busca do Google, para onde os notebooks devem ir em breve.
- IA generativa experimental: Nota que a própria empresa mantém nos resultados gerados, indicando saída de modelo, não verificação humana.

## Para onde ir depois

- Leia o anúncio oficial do renomeamento no blog do Google, que é a fonte primária de datas, números e condições de acesso desta história.
- Depois do primeiro teste, repita o exercício com um material mais longo e mais técnico, para ver em que ponto o formato imersivo começa a perder precisão.
- Compare, no seu próprio histórico, quanto de cada áudio você escutou: guarde o número das suas duas primeiras gerações e use-o como linha de base antes de decidir qualquer fluxo de conteúdo.
- Se o seu trabalho envolve dados, teste a execução de código sobre uma planilha simples e confira o resultado manualmente, para calibrar quanto você pode confiar na análise gerada.
- Acompanhe as páginas do produto sobre resumos de áudio, qualidade das respostas e novos formatos de saída publicados pelo Google ao longo das próximas semanas.
- Reveja a configuração do seu plano quando a empresa informar a chegada da execução de código aos usuários Pro na web, para saber se o recurso foi liberado na sua conta.

Fonte: <https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/>

## Além do vídeo

- O anúncio oferece a versão em áudio do próprio post, com controle de velocidade em 0,75x, 1x, 1,5x e 2x, e um resumo gerado por IA do texto.
- O texto do anúncio cita casos de uso específicos: donos de negócio criando materiais de integração interativos e estudantes convertendo anotações em resumos de áudio e vídeo.
- A empresa afirma que a execução de código abre caminho para formatos de saída inteiramente novos, além das análises mais profundas.
- Outra publicação do Google no mesmo período trata de elevar o padrão de qualidade no Gemini Notebook, assinada por Anuja Agrawal e Rahul Nagurtha.
- O Google também anunciou criação de quadrinhos (comics) com o Gemini Notebook, outro formato de saída a partir das fontes do caderno.
- Há um anúncio de transformação de notas, pesquisa e fontes em sites interativos com o Gemini Notebook, assinado por Maria Ines Aranguren.
- O Google informou que o Gemini Notebook disponibiliza centenas de livros didáticos para ajudar estudantes a aprender, em publicação de Priya Venkatraman.
- A lista de publicações relacionadas do mesmo período inclui o post "Gemini Intelligence: New features, on more devices", sobre recursos novos em mais aparelhos, por Karthir Thirumalai, na linha Android.
