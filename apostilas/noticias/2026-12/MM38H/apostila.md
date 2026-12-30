# Ling-3.3-flash anunciado como modelo aberto

_2026-12-30 · noticia_

O Ling-3.3-flash foi anunciado como modelo aberto: um MoE nativo multimodal com 560 bilhões de parâmetros no total, 25 bilhões ativos por token e janela de contexto de 1M de tokens. Esta apostila explica o que cada número desse anúncio quer dizer, por que a arquitetura de mistura de especialistas torna um arquivo desse tamanho utilizável e como ler a tabela de testes que acompanha o lançamento sem se enganar com as comparações. Depois de ler, você sabe montar um teste próprio com o modelo aberto nos três tipos de tarefa que o anúncio demonstra, construir cena em 3D, recriar uma cena complexa e ler documento longo —, sabe o que verificar antes de confiar num índice divulgado pelo próprio laboratório e sabe o que ainda não foi liberado, começando pelo acesso via API, marcado como próxima etapa no anúncio.

## O fato

No dia 25 de dezembro, em um post de anúncio, a equipe responsável pelo Ling-3.3-flash escreveu: "Today we're open-sourcing Ling-3.3-flash, a native multimodal MoE model with 560B total parameters, 25B active per token and a 1M-token context window." Na mesma mensagem vêm três coisas: a combinação de características do modelo, os exemplos que ele produz e a informação de que a API está por vir.

Traduzindo a frase técnica peça por peça: "open-sourcing" significa que o modelo está sendo aberto, ou seja, distribuído para que outras pessoas possam obtê-lo; "native multimodal" significa multimodal nativo, feito para receber mais de um tipo de entrada desde a origem; "MoE" é mixture of experts, mistura de especialistas, a arquitetura explicada adiante; "560B total parameters" são 560 bilhões de parâmetros no total; "25B active per token" são 25 bilhões de parâmetros ativos para cada token gerado; e "1M-token context window" é a janela de contexto de 1 milhão de tokens abertos de uma só vez.

O anúncio acompanha a afirmação com demonstrações: "See it build 3D games, recreate the Forbidden City and analyze PDFs.", construir jogos em 3D, recriar a Cidade Proibida e analisar PDFs. E fecha com "API coming soon", a API como próxima etapa.

O recorte importa: O que o anúncio traz são um modelo aberto, os números de arquitetura, três exemplos e a promessa de API.

## Modelo aberto: o que essa expressão carrega

Modelo aberto é o modelo cujos pesos são distribuídos pela equipe que o treinou para que qualquer pessoa possa obtê-los e usá-los no seu próprio ambiente. O contraste prático é com o modelo que só existe atrás de um serviço fechado, acessível somente por chamada de API: no segundo caso, quem usa depende do fornecedor para disponibilidade, preço e prazo; no primeiro, a dependência vira uma questão de infraestrutura própria.

Para quem constrói produto, isso muda três decisões. Primeiro, o controle: rodando o modelo na sua máquina, você decide onde o dado entra e o que sai dele. Segundo, o custo: em vez de pagar por chamada, você paga pelo hardware onde roda. Terceiro, o tempo: o modelo fica disponível mesmo quando o fornecedor muda de plano, descontinua uma versão ou tem indisponibilidade.

Abrir o modelo não significa que ele caiba em qualquer lugar. Um arquivo com 560 bilhões de parâmetros é pesado justamente porque todos os pesos existem no arquivo, mesmo que só parte deles trabalhe a cada token. A arquitetura MoE resolve o custo de calcular por token, não o custo de armazenar os pesos. Essa distinção é a coisa mais importante para entender antes de planejar um teste.

Exemplo: Imagine que sua equipe tem um acervo de documentos e quer um assistente de leitura sobre esse acervo. Com um modelo aberto, o experimento pode acontecer dentro do seu ambiente, com seus documentos, sem enviar nada para fora. O trabalho que entra é o de colocar o arquivo para rodar e medir a qualidade nos seus próprios documentos reais, que é exatamente o tipo de teste descrito adiante.

## Multimodal nativo: por que "nativo" é a palavra que importa

Multimodal quer dizer que o modelo aceita mais de um tipo de entrada. Nativo acrescenta algo específico: os tipos de entrada fazem parte do desenho do modelo desde a origem, em vez de serem encaixados depois por cima de um modelo de texto.

A diferença aparece no comportamento. Um arranjo não nativo costuma funcionar como dois sistemas conversando: um componente converte a entrada em algo que o modelo de texto entende, e o modelo de texto responde sobre essa descrição. Cada conversão é uma oportunidade de perder detalhe, um gráfico pode virar um resumo textual que ignora a escala de um eixo, um layout de página pode desaparecer por completo.

No desenho nativo, o texto, a imagem e o documento entram pelo mesmo modelo e são tratados como parte da mesma conversa. O modelo não está lendo a descrição de um gráfico; está trabalhando em cima da representação daquela imagem junto com a do texto. Isso é o que sustenta os casos de leitura de documento longo e de reconstrução de cena complexa que o anúncio demonstra.

O anúncio demonstra texto, imagem e documento passando pelo mesmo modelo, e o exemplo de PDF é o mais direto de reproduzir: um arquivo entra e o modelo responde sobre o que está nele. Na hora de testar no seu material, trate cada tipo de entrada separadamente, um modelo pode ir muito bem em documento com texto denso e mal em gráfico com muitos elementos pequenos, e só o teste no seu material mostra onde está a fronteira.

## A arquitetura: mistura de especialistas

![Como o MoE funciona: o roteador escolhe quais especialistas atendem a cada token.](figuras/04-a-arquitetura-mistura-de-especialistas.png)

_Como o MoE funciona: o roteador escolhe quais especialistas atendem a cada token._

MoE, mixture of experts, mistura de especialistas, é a arquitetura que permite ao modelo ter 560 bilhões de parâmetros no arquivo e acender apenas 25 bilhões por token. O princípio: em vez de uma rede densa em que todo parâmetro participa de todo cálculo, o modelo é dividido em vários subconjuntos, os especialistas, e um roteador decide, a cada token, quais especialistas atendem àquele token.

Pense como uma clínica com muitos especialistas e uma recepção. O arquivo de 560 bilhões é a clínica inteira, com todos os profissionais disponíveis. O roteador é a recepção. Os 25 bilhões ativos por token são quantos profissionais entram em ação para atender cada paciente específico. O custo de manter a clínica aberta não muda por paciente, mas o custo do atendimento é muito menor do que se todos os profissionais revisassem cada caso.

Isso explica por que um arquivo desse tamanho é utilizável. A memória e o espaço em disco acompanham o total de parâmetros, o arquivo é grande porque todos os pesos existem. Já o trabalho de cada resposta acompanha os parâmetros ativos, que são muito menores. Sem MoE, um modelo com 560 bilhões de parâmetros densos pagaria esse preço em cada token gerado.

O efeito prático para quem avalia o modelo é duplo. A capacidade potencial cresce com o total, porque há mais conhecimento armazenado e mais especialistas disponíveis. A capacidade realmente mobilizada depende do roteamento: se o roteador escolher mal para um tipo de tarefa, os parâmetros continuam lá sem trabalhar. Anúncios de MoE raramente detalham o roteamento, e é por isso que a comparação entre dois modelos só vale quando a tarefa deles é parecida.

## Contexto de 1M de tokens

Janela de contexto é a quantidade máxima de tokens que o modelo consegue considerar de uma só vez, somando o que você manda e o que ele gera. O anúncio traz 1M de tokens, um milhão abertos de uma só vez.

Contexto longo resolve um problema concreto de documento: a escolha forçada entre cortar o texto ou resumir o texto antes de mandar. Com uma janela pequena, um contrato de cem páginas precisa ser fatiado, e a resposta sobre a cláusula 4 pode perder o que estava na cláusula 2, porque as duas nunca estiveram na mesma conversa. Com uma janela desse porte, o documento entra inteiro e o modelo pode cruzar informação de pontos distantes dele.

Isso é o que sustenta o caso que o próprio anúncio demonstra, a análise de PDF. O exemplo não é um truque de vitrine: leitura de documento longo é o tipo de tarefa em que contexto curto obriga a gambiarras de pipeline e contexto longo permite uma pergunta direta sobre o arquivo completo.

O que a janela não faz: Ela não garante qualidade de atenção ao longo de todo o texto carregado no contexto. Colocar um documento inteiro na conversa não quer dizer que o modelo vá usar bem tudo o que está lá, informação no meio de um texto muito longo é historicamente o ponto mais frágil desses modelos. E contexto consome recurso: quanto maior a conversa, mais memória e mais tempo de cálculo. Uma janela de um milhão de tokens é o teto permitido, não uma recomendação de uso.

## O quadro de testes do anúncio

O post é acompanhado de uma tabela de comparação que coloca o Ling-3.3-flash ao lado de outros modelos. Os testes aparecem organizados em grupos: Language (linguagem), Coding (codificação), Agentic (agentes), STEM, Vision Language (visão e linguagem), com blocos de Multimodal Perception & Reasoning (percepção e raciocínio multimodais), Document Intelligence (inteligência de documento) e Agentic Multimodal Intelligence (inteligência multimodal agêntica).

Os nomes de teste que aparecem na tabela são o índice do que foi medido: no bloco de linguagem e codificação, por exemplo, Terminal-Bench4.1, SWE-AtlasQnA, DeepSWEv1.1, NL2Repo, ProgramBench, CWE-Bench e CyberGym-E2E; no bloco agêntico, AutomationBench-AAv1.5, SkillsBench, Toolathlon, DocOps, BrowseComp, OfficeQAProv2 e APEX-Agents v1.1; no bloco de STEM, Terminal-Bench-Science0.1 e AA-Omnisciencev1.1, este listado em duas linhas, Accuracy (taxa de acerto) e Hallucination Rate (taxa de alucinação); no bloco de visão e documento, MMMU-Pro, HLE-Diamond, MedXpertQA-MM, Chartography_with_tools, GDP.pdf (AA v1.1) e JobBench.

Leia esses grupos como um mapa das pretensões do modelo. Um lançamento que traz Terminal, SWE, Repo e Cyber juntos está se apresentando para trabalho de engenharia de software e de terminal. Um lançamento que traz BrowseComp, Toolathlon, DocOps e AutomationBench está se apresentando para automação que usa ferramentas. Um lançamento que traz Chartography, GDP.pdf e Document Intelligence está se apresentando para leitura de documento e gráfico.

O que a tabela não faz por você: Ela é a medição divulgada pelo próprio laboratório, na configuração que o laboratório escolheu. Nomes com sufixos como -AA, -Pro, -v1.1 e -E2E são versões distintas de um mesmo teste, e resultados de versões diferentes não são comparáveis entre si. Ao ver um número de divulgação, a primeira checagem é qual versão exatamente foi rodada e contra quais modelos, na mesma configuração.

Os números individuais dessa tabela não entraram nesta apostila porque não foram confirmados na fonte. O que fica útil é a estrutura: os grupos e os nomes de teste são o que você vai procurar quando quiser comparar o anúncio com uma medição independente.

## Os números

![Parâmetros do Ling-3.3-flash: 560 bilhões no arquivo e 25 bilhões ativos por token.](figuras/07-os-numeros.png)

_Parâmetros do Ling-3.3-flash: 560 bilhões no arquivo e 25 bilhões ativos por token._

Cada número abaixo vem do texto do anúncio. O que interessa não é decorar o valor, e sim saber o que ele permite concluir e o que ele não permite.

- 560 bilhões (560B) de parâmetros totais: é o tamanho do arquivo do modelo, isto é, quantos pesos existem. Diz quanto armazenamento e memória o modelo ocupa. Não diz quanto trabalho ele faz para responder uma pergunta, e não é medida de qualidade.
- 25 bilhões (25B) de parâmetros ativos por token: é a parte da rede que entra em ação para gerar cada token. Explica por que um arquivo de 560 bilhões responde sem pagar o preço de um modelo denso desse tamanho. É uma comparação dentro do próprio modelo, não diz que ele seja mais leve ou mais rápido que outro modelo qualquer.
- 1M (um milhão) de tokens de contexto: o teto de tokens que o modelo pode considerar de uma vez, somando entrada e saída. É o que sustenta a leitura de documento longo mostrada no exemplo do PDF. Não garante que o modelo vá usar bem tudo o que coube na janela.
- Multimodal nativo, com texto, imagem e documento passando pelo mesmo modelo: é uma característica de projeto, não um número. O anúncio demonstra três casos; se um tipo de entrada específico resolve o seu problema, isso só aparece no seu teste.
- API: Anunciada como próxima etapa, com "API coming soon", sem prazo. O caminho liberado no anúncio é o modelo aberto. Qualquer afirmação sobre data de disponibilidade da API é extrapolação do texto.

## O que muda para você

Para quem trabalha com material longo, contratos, relatórios, bases de documentação, cadernos de análise —, a combinação de contexto de 1M de tokens, leitura de documento e modelo aberto é a parte relevante do anúncio. Contexto longo reduz a necessidade de fatiar o documento antes de perguntar; o modelo aberto permite fazer isso dentro do seu ambiente, com seus arquivos.

Para quem constrói agente, os grupos agênticos da tabela indicam a pretensão do lançamento em automação com uso de ferramentas, terminal e navegação. Isso é sinal de onde o modelo foi desenhado para brilhar, não prova de que ele vai funcionar no seu fluxo, fluxo próprio exige teste próprio.

Para quem só consome modelo por API de terceiros, a mudança é menor no curto prazo: o anúncio libera o modelo aberto e marca a API como próxima etapa, sem prazo. Quem não tem onde rodar um arquivo desse porte continua dependendo do serviço chegar.

Imagine que seu time mantém um acervo grande de documentação técnica e hoje responde perguntas sobre esse acervo com um pipeline de recuperação: o texto é quebrado, os pedaços mais parecidos são escolhidos e um modelo responde em cima deles. Um modelo com contexto desse porte oferece um caminho diferente, mandar o documento inteiro e perguntar direto. Os dois métodos não são equivalentes: o segundo resolve o problema de escolher o pedaço errado e cria o problema de custo por documento e de atenção ao longo do texto. A escolha é de medição, não de moda.

O ganho real para a maioria das pessoas neste momento é de entendimento: você passa a saber ler um anúncio desses. Total de parâmetros, ativos por token, arquitetura MoE, multimodal nativo e janela de contexto são cinco peças que se encaixam, e a combinação diz mais sobre o modelo do que qualquer um dos números isolados.

## O que fazer hoje

![Sequência de teste: escolher o caso de uso, fixar um objetivo e usar o pior caso.](figuras/09-o-que-fazer-hoje.png)

_Sequência de teste: escolher o caso de uso, fixar um objetivo e usar o pior caso._

O modelo aberto é o caminho anunciado agora, e o teste que faz sentido é o teste no seu material. A sequência abaixo usa apenas o que o anúncio demonstra: construção de cena em 3D, recriação de cena complexa e análise de PDF.

1. Escolha o caso de uso que o modelo aberto sustenta no anúncio: leitura de documento longo, construção de cena ou tarefa agêntica com ferramentas. Resultado esperado: um objetivo único, descrito em uma frase, para o resto do teste.
2. Separe um material seu que represente o pior caso, não o melhor: o documento mais longo, o PDF com mais gráfico, a tarefa que seu modelo atual erra. Resultado esperado: um conjunto pequeno de casos difíceis que você já conhece bem o suficiente para reconhecer quando a resposta está errada.
3. Obtenha o modelo aberto no seu ambiente e confirme o par que você está realmente rodando: 560 bilhões de parâmetros totais e 25 bilhões ativos por token. Resultado esperado: você sabe qual versão está testando e consegue repetir o teste depois com o mesmo material.
4. Rode os três tipos de tarefa do anúncio no seu material, construir cena em 3D, recriar uma cena detalhada e analisar um documento longo. Resultado esperado: três saídas concretas que você pode comparar com o resultado que seu modelo de referência produz no mesmo material.
5. Teste o limite da janela de contexto com um documento seu que caiba inteiro na conversa, e depois com um que não caiba. Resultado esperado: você sabe onde está a fronteira entre "pergunta direto no arquivo" e "precisa de pipeline", no seu tipo de documento.
6. Guarde as saídas com o prompt exato usado em cada uma. Resultado esperado: um registro que permite comparar o modelo com outra opção ou com uma versão futura dele sem recriar as condições.
7. Segure a decisão de integrar por API até que o acesso anunciado como próxima etapa exista de fato, e confira na origem o que já foi liberado. Resultado esperado: você não planeja uma integração que depende de um acesso que o anúncio ainda não traz.

## O que conferir

Um lançamento com esse porte de números atrai interpretações rápidas. As checagens abaixo são as que evitam retrabalho.

Peso do arquivo e custo por token são grandezas diferentes: quem lê "560 bilhões" e conclui que o modelo é caro de responder lê errado; quem lê "25 bilhões ativos" e conclui que o modelo é leve no armazenamento lê errado duas vezes. O total manda no espaço e na memória, os ativos mandam no cálculo por token.

A tabela de comparação não informa a origem dos resultados nem as condições de medição. Isso não os torna falsos; torna necessário verificar antes de usar. E um índice de terceiros também é uma escolha de testes e de configuração, a checagem serve para os dois lados, não só para o anúncio.

- Versão exata do teste: Um sufixo muda o resultado. Ao ver um número ligado a um nome de teste, confira qual versão foi rodada antes de comparar com outro número que você já tem.
- Comparabilidade entre modelos: A tabela coloca o Ling-3.3-flash ao lado de outros modelos, mas só faz sentido como comparação se os concorrentes foram medidos no mesmo teste, na mesma versão e na mesma configuração. Sem isso, é uma lista de números, não um ranking.
- Modalidade por modalidade: O anúncio demonstra texto, imagem e documento passando pelo mesmo modelo. Se o seu problema é um tipo específico de entrada, teste esse tipo, ir bem em PDF não significa ir bem em gráfico denso.
- Contexto disponível contra contexto útil: A janela de 1M de tokens é o teto. Teste com um material do tamanho real do seu e confira se a resposta usa informação que está longe do começo do documento.
- Custo do arquivo: 560 bilhões de parâmetros totais é um arquivo pesado, e o anúncio não especifica requisito de hardware nem memória necessária. Antes de planejar容量, trate qualquer especificação que circular como não confirmada na origem.
- Licença antes de produto: O anúncio diz que o modelo está sendo aberto, e abrir um modelo vem acompanhado de termos de uso. Antes de colocar o modelo num produto, leia os termos na página onde o modelo for obtido, uso comercial é questão de licença, não de o arquivo estar disponível.
- O que ainda não existe: A API é anunciada como próxima etapa, sem prazo. Qualquer material que afirme disponibilidade de API, preço ou data neste momento está indo além do anúncio.
- Fato contra hipótese: Nesta apostila, fato é o texto do anúncio e o que a tabela dele mostra. Hipótese é qualquer explicação sobre comportamento esperado que não foi medida no seu material, e é exatamente aí que o teste próprio entra.

## Glossário

- Token: A unidade menor de texto que o modelo lê e escreve. Tudo que entra e sai do modelo é contado em tokens, inclusive parte do que vem de imagem e de documento.
- Parâmetro: Um número ajustável dentro do modelo, aprendido no treinamento. A contagem total de parâmetros descreve o tamanho do arquivo, não a qualidade das respostas.
- Parâmetros ativos: Os parâmetros que efetivamente participam do cálculo de um token. No anúncio, 25 bilhões ativos por token.
- MoE (mixture of experts, mistura de especialistas): arquitetura em que o modelo é dividido em especialistas e um roteador escolhe quais atendem cada token, em vez de acender a rede inteira.
- Roteador: A parte de um modelo MoE que decide quais especialistas entram em ação para cada token.
- Multimodal nativo: Desenho de modelo que recebe mais de um tipo de entrada desde a origem, em vez de ganhar entradas extras encaixadas depois sobre um modelo de texto.
- Janela de contexto: A quantidade máxima de tokens que o modelo considera de uma só vez, somando entrada e saída.
- Modelo aberto: Modelo cujos pesos são distribuídos para que outras pessoas possam obtê-lo e usá-lo no próprio ambiente.
- API: Interface de programação para chamar um modelo como serviço, sem rodar o arquivo por conta própria. No anúncio, a API é a próxima etapa.
- Teste agêntico: Avaliação que mede o modelo executando tarefas com etapas, uso de ferramentas e resultado verificável, em vez de responder uma pergunta única.
- Taxa de alucinação: Quanto de conteúdo gerado pelo modelo não é sustentado pelo que foi pedido ou pelo material de entrada. Em linhas do tipo Accuracy / Hallucination Rate, são medidas diferentes e uma não substitui a outra.
- Documento longo: Aqui, material com extensão suficiente para não caber em janelas de contexto curtas, o caso do PDF demonstrado no anúncio.

## Para onde ir depois

Depois do teste no seu material, o caminho natural é transformar a impressão em critério. Um resultado solto não sobrevive à próxima comparação; um conjunto de casos com prompt guardado sobrevive.

Acompanhe o anúncio na origem para o que ainda não foi liberado, começando pelo acesso por API, marcado como próxima etapa. Antes de usar o modelo em produto, leia os termos de uso na página onde você obtiver o modelo, porque o que autoriza uso comercial é o termo, não a disponibilidade do arquivo.

Para praticar, monte um roteiro curto de três provas, um PDF longo seu, uma tarefa de construção de cena e uma tarefa que exija usar uma ferramenta, e rode as três com o modelo atual do seu time como referência. O resultado que decide alguma coisa não é a nota, é a diferença observável nos documentos que você já conhece.

- Reproduza o caso de documento: Um PDF longo seu, com perguntas que cruzam informação de pontos distantes do arquivo.
- Reproduza o caso de construção: Uma cena pedida a partir de texto, para ver o que o modelo monta sem material de referência.
- Compare com seu modelo de referência nas mesmas três provas, mantendo o prompt idêntico entre os dois.
- Escreva uma frase por prova com o veredito do seu material, e releia quando sair a API, para testar se o comportamento se mantém no acesso por serviço.
- Guarde a lista de grupos e nomes de teste da tabela do anúncio como checklist de checagem: é onde você vai olhar quando aparecer um índice independente sobre o mesmo modelo.

## Além do vídeo

- A tabela do anúncio organiza os testes em blocos nomeados: Language, Coding, Agentic, STEM, Vision Language, com Multimodal Perception & Reasoning, Document Intelligence e Agentic Multimodal Intelligence.
- Nomes de teste que aparecem na tabela do anúncio e não foram citados no vídeo: Terminal-Bench4.1, SWE-AtlasQnA, DeepSWEv1.1, NL2Repo, ProgramBench, CWE-Bench, CyberGym-E2E, AutomationBench-AAv1.5, SkillsBench, Toolathlon, DocOps, BrowseComp, OfficeQAProv2, APEX-Agents v1.1, Terminal-Bench-Science0.1, AA-Omnisciencev1.1 (Accuracy e Hallucination Rate), MMMU-Pro, HLE-Diamond, MedXpertQA-MM, Chartography_with_tools, GDP.pdf (AA v1.1), JobBench, GDPval-AAv2.1, AA-Briefcasev1.1.
- A tabela também lista, no mesmo gráfico, modelos concorrentes com sufixos de configuração entre parênteses, o que indica que a comparação depende de qual variante de cada modelo foi rodada.
- A expressão "3D games" no anúncio está no plural, e o vídeo descreve o exemplo como um jogo em 3D.
- O anúncio não traz requisito de hardware nem memória necessária para o arquivo de 560 bilhões de parâmetros, o vídeo também não, e a lacuna merece ser conhecida como lacuna.
- A linha de inteligência multimodal agêntica na tabela do anúncio combina os dois blocos (agêntico e multimodal) que o vídeo apresenta em cenas separadas.
