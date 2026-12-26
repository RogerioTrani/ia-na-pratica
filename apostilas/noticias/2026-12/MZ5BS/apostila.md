# A OpenAI inteira está convidada para um seminário de matemática

_2026-12-26 · noticia_

Esta apostila ensina a ler anúncios de resultados matemáticos obtidos com IA sem misturar as camadas: o que foi reivindicado, o que uma máquina conferiu e o que o Clay Mathematics Institute reconheceu. Você vai entender o convite do professor Deniz Genlik à OpenAI em 20 de dezembro, o documento da família 386 publicado em 19 de dezembro sobre a conjectura de Birch e Swinnerton-Dyer, a biblioteca Lean de 17.374.215 linhas descrita por Levent Alpöge e as checagens de 21 de novembro e 24 de dezembro, além das três condições cumulativas do Prêmio Millennium. Entra também o que o Lean de fato confere e onde a checagem para, com os comandos oficiais para montar o ambiente Lean e a Mathlib na sua máquina. No fim, você sabe aplicar a régua dupla, artefato conferível mais alguém que explique o método, e tem três perguntas para fazer antes de repetir qualquer número de um anúncio de IA.

## O fato

Em 20 de dezembro de 2026, Deniz Genlik, professor assistente de geometria algébrica na Universidade de Illinois em Urbana-Champaign, convidou Sam Altman, CEO da OpenAI, a apresentar no seminário dele os resultados que a empresa afirma ter resolvido. Genlik ofereceu a Altman passagem de ida e volta em classe econômica e hospedagem organizada. Altman respondeu que não se achava capaz de apresentar o trabalho adequadamente.

O convite não caiu. No mesmo dia 20 de dezembro, passou a valer para um representante que a OpenAI escolhesse, capaz de apresentar os resultados em uma série de palestras. Em 22 de dezembro, Genlik apontou outro caminho: escolher um dos 722 manuscritos que ele mesmo contabiliza como divulgados em 24 de setembro, contagem e data vêm dele —, sendo que esse manuscrito não é problema Millennium. Ele também se ofereceu para receber alguém e discutir resultados menos complexos. Na reportagem do The Verge de 22 de dezembro, dizia seguir sem resposta adicional.

A mesma cobrança alcança a Anthropic. Em 20 de novembro, o pesquisador Levent Alpöge anunciou no X que havia descoberto a prova da hipótese de Riemann trabalhando com o Claude. Em 23 de dezembro, o Clay Mathematics Institute (CMI), que administra o Prêmio Millennium, publicou nota: relevância histórica dos dois anúncios reconhecida, nenhum prêmio concedido. Cada problema dessa lista oferece US$ 1 milhão por solução válida.

Fonte: <https://www.theverge.com/ai-artificial-intelligence/1061344/mathematicians-challenge-openai-to-show-receipts-millennium-prize>

## Por que isso importa

O ponto da história é o rito, não o valor do prêmio. Laboratórios de IA e comunidade científica ainda se entendem mal sobre verificação, transparência e revisão por pares. Revisão por pares é a avaliação do trabalho por especialistas, muitas vezes como parte da decisão editorial de um periódico, e nem sempre ela vem antes de o trabalho circular: preprint e formalização já estão públicos aqui.

A cobrança é concreta: Sair do anúncio na rede social e entrar na sala onde alguém pode interromper. Quem entrega um resultado desse porte costuma enfrentar perguntas de colegas, e é nessa conversa que o método aparece. Sem o método, sobra para especialistas de fora o trabalho de examinar os resultados divulgados sem saber como eles foram obtidos.

Para quem usa IA no trabalho, o caso funciona como manual de leitura. Ele separa três camadas que os anúncios costumam apresentar juntas, a afirmação de que algo foi resolvido, a checagem mecânica da demonstração e o reconhecimento da comunidade, e mostra que nenhuma delas implica a seguinte. Mostra também o outro lado: o que já foi anunciado e financiado, para não se confundir ausência de palestra com ausência de participação.

Fonte: <https://olhardigital.com.br/2026-12-23/inteligencia-artificial/matematicos-cobram-provas-de-descobertas-da-openai-e-anthropic/>

## O convite de 20 de dezembro: passagem, recusa e convite ampliado

O convite nasceu de um problema específico, a conjectura de Birch e Swinnerton-Dyer, que está na lista dos desafios do Prêmio Millennium. Genlik é professor assistente de geometria algébrica, o campo que estuda as formas descritas por equações, e ofereceu o próprio seminário como lugar para a explicação. A oferta de passagem de ida e volta em classe econômica e hospedagem foi dirigida a Altman, não indistintamente a todos os funcionários da empresa.

Depois da resposta, o convite mudou de escala. Em 20 de dezembro, Genlik passou a aceitar um representante da OpenAI capaz de apresentar os resultados em uma série de palestras. Entre os problemas que a empresa reivindica está o de Navier-Stokes, cuja solução foi reivindicada em setembro. Em 22 de dezembro, ele apontou um exemplo fora dessa lista: um dos 722 manuscritos que contabiliza como divulgados em 24 de setembro.

Genlik também se dispôs a receber alguém para discutir resultados menos complexos. Até a reportagem de 22 de dezembro, não havia resposta adicional, e o professor disse acreditar que falta à empresa alguém capaz de explicar o que os modelos produziram, essa leitura é dele, não um veredito sobre a capacidade da empresa. Ficar em silêncio não demonstra incapacidade de explicar, e o estado descrito vale para a data daquela reportagem.

Guarde o enquadramento: O seminário é convite, não punição. É um formato acadêmico relevante para discutir o resultado, mas não é requisito autônomo do prêmio Millennium. Nada nas regras do CMI obriga palestra para que uma solução entre em avaliação.

Fonte: <https://x.com/Deniz_Genlik/status/2134717658532651056>

## O documento de 19 de dezembro e o catálogo de manuscritos

A linha do tempo começa em 19 de dezembro de 2026. Naquela noite de sábado, a OpenAI publicou o documento e registrou a família 386 no repositório oficial de matemática, github.com/openai/math. O registro traz o manuscrito sobre a conjectura de Birch e Swinnerton-Dyer para curvas elípticas sobre os racionais, o PDF e a documentação da formalização, em github.com/openai/math/blob/main/lean/docs/386.md.

Conjectura é uma proposição cuja verdade ainda se pretende demonstrar ou refutar. O que se reivindica aqui é a igualdade entre o posto algébrico e a ordem de anulação da função L em 1, que é a formulação de posto do prêmio. A fórmula do coeficiente líder segue indeterminada em geral sobre os racionais. Por isso o documento não equivale à solução reconhecida pelo CMI. Neste caso, quem delimita os teoremas formalizados é a documentação oficial da OpenAI.

A família 386 faz parte de uma coleção maior. O anúncio oficial dos progressos em matemática é de 6 de outubro, na página openai.com/index/sharing-ai-progress-in-mathematics/. Hoje o catálogo lista 756 manuscritos em 381 famílias, descritos como dados brutos de pesquisa, e nem todos foram formalizados. Publicar um manuscrito e formalizar um teorema são dois estados diferentes, e o índice do próprio repositório separa as famílias justamente para que se saiba onde está cada um.

Fonte: <https://github.com/openai/math/blob/main/CONTENTS.md#family-386>

## Anthropic: o texto de agosto e o anúncio de 20 de novembro

![Do texto de pesquisa de agosto ao anúncio de Alpöge no X em 20 de novembro.](figuras/05-anthropic-o-texto-de-agosto-e-o-anuncio-.png)

_Do texto de pesquisa de agosto ao anúncio de Alpöge no X em 20 de novembro._

A cronologia da Anthropic é instrutiva. Em agosto, a empresa publicou um texto de pesquisa sobre os avanços do Claude em matemática, em anthropic.com/research/riemann-zeta. Na ocasião, o modelo tentou a hipótese de Riemann e não conseguiu. Apareceu com progressos inesperados num problema relacionado, e foi desse trabalho que veio o limite explicado na próxima seção.

Em 20 de novembro, Levent Alpöge anunciou no X que havia descoberto a prova trabalhando com o Claude. No relato direto, ele descreve a própria participação e a formalização feita em conjunto com o modelo: não foi o modelo sozinho, nem ele sozinho. O documento pessoal dele, em alpo.ge/remark.pdf, descreve trabalho em dupla, não um modelo resolvendo sozinho.

A hipótese de Riemann trata de como os números primos se distribuem, e é um dos problemas do Prêmio Millennium. A disputa não era sobre a fama do modelo, e sim sobre duas coisas separadas: a prova está correta e alguém consegue contar como ela foi feita.

Depois da alegação, a Anthropic teve pouca participação pública. Matemáticos sugeriram que o próprio Alpöge, ou outro representante da empresa, apresentasse os resultados num ambiente acadêmico, e a reportagem do The Verge de 22 de dezembro registrou que não houve resposta pública a esse pedido. Até aquela data, nenhuma apresentação pública tinha sido anunciada. No documento pessoal, Alpöge declara que pretende aprofundar o entendimento, transmitir o resultado, falar sobre o argumento e escrevê-lo direito. São planos diferentes de calendário: ausência de resposta pública não é recusa pessoal. Ele não anunciou palestra específica nem confirmou presença no seminário.

Fonte: <https://alpo.ge/remark.pdf>

## O limite da função zeta: de 41,6% para 67,2%

![O limite inferior da proporção de zeros na linha crítica passou de 41,6% para 67,2%.](figuras/06-o-limite-da-funcao-zeta-de-41-6-para-67-.png)

_O limite inferior da proporção de zeros na linha crítica passou de 41,6% para 67,2%._

O resultado de agosto combinou trabalhos matemáticos anteriores num aprimoramento de limite. O alvo é a proporção assintótica dos zeros não triviais da função zeta que estão na linha crítica, e estar na linha crítica é exatamente a condição da hipótese de Riemann. Chamar um ponto de zero é dizer que aquela função vale exatamente nada ali.

O limite inferior dessa proporção passou de 41,6% para 67,2%. Trata-se do mínimo garantido para essa proporção, o que já muda o que se pode afirmar sobre qualquer conjunto grande de zeros. Também não é porcentagem da hipótese já demonstrada. Foi um limite melhor para a proporção, não a prova da hipótese de Riemann, e a Anthropic registrou que não esperava que as técnicas daquele avanço levassem à prova da hipótese em si.

Além de Levent Alpöge e Ralph Furman, os matemáticos Brian Conrey e Dan Goldston examinaram o trabalho, e o Claude colaborou com Eric Easley na formalização em Lean.

- Limite inferior anterior: 41,6% é o mínimo garantido, antes do trabalho de agosto, para a proporção assintótica dos zeros não triviais da função zeta que estão na linha crítica.
- Limite inferior novo: 67,2% é o mínimo garantido para a mesma proporção depois de combinar trabalhos matemáticos anteriores num aprimoramento de limite.
- O que não se conclui de nenhum dos dois: Não são fração observada de zeros, não são porcentagem da hipótese de Riemann demonstrada e não significam que a hipótese tenha sido provada.

Fonte: <https://www.anthropic.com/research/riemann-zeta>

## A biblioteca Lean e as checagens, dia a dia

Em 20 de novembro, Alpöge disponibilizou uma biblioteca Lean com 17.374.215 linhas. Dessas, 15.531.759 são linhas de código: o restante não foi classificado como código. A dependência direta era só a Mathlib, e a biblioteca de 20 de novembro não é a Mathlib em si.

Em 21 de novembro, o Lean FRO, que mantém a ferramenta, e a Mathlib declararam confiança no enunciado e na prova. Comparadores independentes confirmaram que o teorema corresponde à formulação do Mathlib, e verificadores examinaram a prova exportada. Nessa rodada de novembro, o modo paranoid da edição legível não rodou até o fim na máquina menor: faltou memória e esse item ficou sem veredito. As outras verificações foram aceitas.

Em 25 de novembro, saíram duas edições abreviadas, com 477.124 linhas na legível e 112.827 na compacta. Em 24 de dezembro, a página dessas edições foi atualizada. Andrew Sutherland, do MIT, compilou os exports e conferiu por fora: a conferência completa voltou em duas máquinas isoladas, com 15 checagens aprovadas e exports idênticos aos de novembro, e os mesmos cinco teoremas voltaram confirmados. A página da conferência fica em math.mit.edu/~drew/shortgrh.

Agora o recorte, que é a parte que se perde em post: a checagem dessas cinco afirmações não implica compreensão humana completa da prova. Estar verificado não é revisão acadêmica concluída nem prêmio concedido, e o debate sobre a apresentação continuava na data da última atualização registrada.

Fonte: <https://math.mit.edu/~drew/shortgrh/>

## As três camadas de um resultado: o que o Lean confere e o que fica fora

Lean é uma linguagem de programação feita para descrever provas, e a documentação oficial fica em lean-lang.org. O computador confere se a demonstração segue as regras e as premissas do sistema lógico. Isso é validade formal: não é a intenção do enunciado nem a estratégia humana por trás dela. Na formalização de Riemann houve checagem independente do enunciado em relação ao Mathlib e verificação por múltiplos verificadores.

O efeito prático é que a checagem vira um objeto que dá para rodar, e isso muda o jogo para quem recebe um anúncio de IA: a afirmação deixa de ser só texto. Quem tem o ambiente montado pode recompilar e conferir por fora, como Sutherland fez em 24 de dezembro.

Só que a formalização resolve parte do problema. Genlik considera importante que os próprios pesquisadores apresentem e discutam os resultados, porque o método usado ainda precisa vir à tona. E o Lean cabe quando a prova pode ser formalizada: não é exigência de cada ferramenta de IA. Guardar as três camadas separadas é o que evita confusão ao ler qualquer anúncio.

- Reivindicação: Laboratório ou pesquisador afirma ter resolvido. Em Birch e Swinnerton-Dyer, a afirmação é da OpenAI. No caso de Riemann, quem anunciou foi Alpöge, pesquisador da Anthropic, descrevendo uma prova obtida trabalhando com o Claude.
- Verificação formal: A máquina confere enunciado e prova. Foi o que fizeram o Lean FRO e a Mathlib no caso de Riemann, cujo enunciado e formalização foram examinados pela comunidade Lean/Mathlib.
- Reconhecimento: O caminho do CMI para fins do prêmio. Na nota de 23 de dezembro, o CMI reconhece a importância histórica dos anúncios sem adjudicar prêmio, e fala em relevância histórica e trabalho pela frente.
- Cada camada tem relógio próprio: A existência da segunda não acelera a terceira, e a oferta de seminário e a falta de resposta correspondem ao estado conhecido na data da reportagem, nada além disso.

Fonte: <https://lean-lang.org>

## Instalar Lean e compilar a Mathlib para ler uma formalização

Conferir uma formalização por fora começa pelo ambiente. O Lean é instalado pela página oficial, e a Mathlib é um projeto comum do ecossistema: você obtém o projeto, baixa os arquivos de build já compilados e compila o que quiser ler. O bloco de comandos abaixo é o conjunto de comandos published no README oficial da Mathlib, copiado como está, incluindo os comandos do guia de contribuição. Eles exigem que o Lean e as ferramentas de apoio estejam instalados e que você esteja na pasta do projeto.

1. Instale o Lean seguindo a página Install Lean, em lean-lang.org/install. Resultado esperado: o Lean disponível na máquina para criar e compilar projetos.
2. Obtenha o projeto da Mathlib: Clique no botão Open in GitHub Codespaces da página github.com/leanprover-community/mathlib4 para abrir um ambiente já pronto, ou siga as instruções detalhadas de instalação do Lean, do mathlib e das ferramentas de apoio em mathlib.org/get_started.html. Resultado esperado: a pasta do projeto aberta em uma linha de comando.
3. Rode lake exe cache get para baixar os arquivos olean pré-compilados. Resultado esperado: o cache baixado. Pular esse passo deixa o passo seguinte muito lento.
4. Rode lake build para compilar a Mathlib. Resultado esperado: a compilação concluída sem erros.
5. Rode lake test para compilar e executar todos os testes. Resultado esperado: a suíte de testes do projeto rodada.
6. Para compilar um arquivo específico, rode lake build seguido do caminho de importação, por exemplo lake build Mathlib.Algebra.Group.Defs. Resultado esperado: apenas aquele módulo compilado, o caminho rápido para ler uma parte da biblioteca.
7. Se algo der misteriosamente errado, rode lake clean ou remova a pasta de build com rm -rf .lake e tente lake exe cache get de novo. Quando for preciso re-baixar os arquivos mesmo existindo localmente, use lake exe cache get!. Resultado esperado: o cache refeito e a build destravada.
8. Rode lake exe cache sem argumentos para ver o menu de ajuda do utilitário de cache.
9. Se você for contribuir e tiver adicionado um arquivo novo, rode lake exe mk_all para atualizar o arquivo Mathlib.lean do projeto.

```
lake exe cache get
lake build
lake test
lake build Mathlib.Algebra.Group.Defs
lake clean
rm -rf .lake
lake exe cache get!
lake exe cache
lake exe mk_all
```

Fonte: <https://github.com/leanprover-community/mathlib4>

## As três condições do Prêmio Millennium

Cada problema do Prêmio Millennium oferece US$ 1 milhão por solução válida, o equivalente a aproximadamente R$ 5,7 milhões no câmbio de 23 de dezembro: uma conta do momento, não um valor fixo do prêmio. As condições para a avaliação entrar são três e cumulativas, e vale ler cada uma pelo que ela não diz.

Repare que nada disso é garantia de pagamento ao fim dos dois anos: são requisitos para a avaliação entrar. Não há exigência de que a aceitação venha antes de a contagem começar. As regras ainda pedem resposta satisfatória às questões da descrição oficial do problema e solução completa, e, em caso excepcional, o conselho pode aprovar critérios de publicação diferentes.

E não são sete prêmios ainda em aberto: Um dos sete problemas originais, o de Poincaré, foi resolvido por Grigori Perelman, que recusou o prêmio. A descrição completa das regras está em claymath.org/millennium-problems/rules.

- Publicação em veículo qualificado pelo CMI: é o que coloca o trabalho no caminho do prêmio. O prazo não dispara com a divulgação num site nem com o anúncio no X.
- Pelo menos dois anos decorridos desde essa publicação: é contagem a partir da publicação qualificada, não a partir do anúncio.
- Aceitação geral pela comunidade matemática mundial: não há exigência de que a aceitação venha antes de a contagem começar.
- Resposta satisfatória às questões da descrição oficial do problema e solução completa: resolver parte da formulação não é resolver o problema.
- Critério excepcional: Em caso excepcional, o conselho do CMI pode aprovar critérios de publicação diferentes.

Fonte: <https://www.claymath.org/millennium-problems/rules/>

## As notas do CMI: 11 de setembro e 23 de dezembro

No dia 23 de dezembro, o CMI deu um contraponto que vale ler com atenção. A instituição reconheceu a relevância histórica dos dois anúncios: de um lado, a prova da hipótese de Riemann divulgada em novembro; do outro, a proposta de Birch e Swinnerton-Dyer, formalmente verificada e divulgada em dezembro. Ao mesmo tempo, destacou o trabalho ainda necessário para chegar a um entendimento humano rigoroso, e registrou que nenhum prêmio foi concedido.

Fica aí o ajuste honesto que costuma se perder: a falta de uma palestra não equivale à inexistência de evidência matemática. As duas coisas podem ser verdade ao mesmo tempo, e é exatamente isso que a nota diz quando junta relevância histórica e trabalho pela frente.

Há uma segunda nota que ajuda a calibrar. A nota do CMI sobre Navier-Stokes é de 11 de setembro, e o balanço de 23 de dezembro remete à declaração de 10 de setembro: reconhece a empolgação com a solução alegada, não uma solução aceita. Navier-Stokes trata da existência e da regularidade das soluções tridimensionais das equações dos fluidos. Na prática, é saber se as contas do fluxo sempre têm resposta válida, sem quebrar no meio.

As duas notas estão em claymath.org, a de 23 de dezembro na página millennium-prize-problems-update-2 e a de Navier-Stokes na página navier-stokes-announcement.

Fonte: <https://www.claymath.org/news/millennium-prize-problems-update-2/>

## A crítica dos matemáticos e o dinheiro já anunciado

Genlik e outros matemáticos criticam o jeito como os laboratórios de IA divulgam resultados sem explicar detalhadamente e sem entrar na discussão acadêmica. Para esses pesquisadores, as descobertas funcionam principalmente como marketing para mostrar a capacidade dos modelos, e especialistas de fora ficam com o trabalho de examinar os resultados divulgados. Essa é a avaliação dos pesquisadores ouvidos, não um fato estabelecido sobre a motivação das empresas.

As duas empresas não responderam ao pedido de comentário do The Verge sobre seus planos de publicar ou apresentar as descobertas segundo as práticas acadêmicas, até 22 de dezembro. Ficar em silêncio não demonstra ausência de planos.

A conversa, porém, não começa do zero. A OpenAI declara ter consultado um comitê independente de matemática e IA sobre práticas de divulgação e publica protocolos de revisão e citação no repositório. Em 15 de outubro, a OpenAI anunciou US$ 5 milhões para essa iniciativa. No mesmo dia, a Simons Foundation anunciou um esforço de US$ 15 milhões com Anthropic e OpenAI.

Esse número de US$ 15 milhões é o compromisso combinado de financiamento e recursos das três organizações, não dinheiro integralmente desembolsado. Ele financia atividades e coloca ferramentas de IA e recursos computacionais à disposição de pesquisadores selecionados, e os US$ 5 milhões da OpenAI integram esse esforço. Nada disso responde ao convite específico nem encerra uma revisão, mas impede dizer que as empresas não participam de nenhuma discussão acadêmica. A cobrança alcança as duas do mesmo jeito.

Fonte: <https://www.simonsfoundation.org/news/simons-foundation-launches-15m-effort-to-help-mathematicians-navigate-ai-era/>

## Os números

Cada número abaixo vem de um lugar diferente, e o que ele significa importa mais do que o valor. A lista serve para você não repetir nenhum deles sem o recorte.

- US$ 1 milhão: Valor por solução válida em cada problema do Prêmio Millennium; cerca de R$ 5,7 milhões no câmbio de 23 de dezembro, conta do momento e não valor fixo do prêmio.
- 19 de dezembro de 2026: data em que a OpenAI publicou o documento e registrou a família 386 no repositório de matemática, numa noite de sábado.
- 386: número da família do repositório que contém o manuscrito sobre Birch e Swinnerton-Dyer. Número de família não é resultado nem pontuação.
- 722 manuscritos: quantidade divulgada em 24 de setembro, na contagem do próprio Genlik, que também forneceu a data.
- 756 manuscritos em 381 famílias: o catálogo atual do repositório, descrito como dados brutos de pesquisa; nem todos foram formalizados.
- 6 de outubro: data do anúncio oficial da coleção de resultados.
- 17.374.215 linhas: tamanho da biblioteca Lean disponibilizada em 20 de novembro; são linhas totais, não linhas de prova escrita à mão.
- 15.531.759 linhas: a parte classificada como código dentro dessa biblioteca; o restante não foi classificado como código.
- 477.124 e 112.827 linhas: as duas edições abreviadas de 25 de novembro, legível e compacta; são edições menores da mesma formalização, não provas diferentes.
- 15 checagens: aprovadas na conferência completa de 24 de dezembro, em duas máquinas isoladas, com exports idênticos aos de novembro.
- 5 teoremas: os mesmos confirmados na conferência de 24 de dezembro; conferir cinco afirmações não é compreender a prova inteira.
- Dois anos: O período mínimo que precisa decorrer da publicação em veículo qualificado antes de a avaliação do prêmio entrar.
- US$ 5 milhões e US$ 15 milhões: Anunciados em 15 de outubro, a OpenAI e a Simons Foundation com Anthropic e OpenAI. O segundo é compromisso combinado de financiamento e recursos das três organizações, não desembolso integral.
- 0: o número de prêmios Millennium concedidos na nota de 23 de dezembro.

## O que muda para você

![As camadas de um número de um anúncio: reivindicação, verificação formal, reconhecimento.](figuras/14-o-que-muda-para-voce.png)

_As camadas de um número de um anúncio: reivindicação, verificação formal, reconhecimento._

A régua que sobra daqui vale para qualquer entrega de IA no seu dia, e ela é dupla. Um artefato conferível, uma prova escrita em Lean, um teste que roda e mostra o resultado na frente de todo mundo, é evidência sob premissas explícitas. A explicação humana ajuda a compreender, mas sozinha não transforma uma afirmação em conhecimento nem substitui a avaliação especializada. Na nota do CMI, correção e aceitação ampla vinda do entendimento rigoroso são princípios distintos. No seu caso, peça os dois: de um lado, o objeto que dá para checar; do outro, quem sabe contar como foi feito.

Imagine que um modelo gerou a rotina que valida as faturas do seu time e alguém apresenta isso como resolvido. A primeira coisa a pedir é o artefato: o teste que roda e mostra o resultado, com os critérios explícitos sob os quais ele vale. A segunda é a pessoa: quem consegue explicar o método e defender as escolhas feitas na hora que alguém interrompe.

Vem o caso em que só a explicação aparece: você tem uma narrativa convincente, sem nada para recompilar. Vem o caso em que só o artefato aparece, verde e rodando: você tem validade sob premissas que ninguém leu, porque o teste também foi escrito por quem produziu a rotina, e o custo de conferir fica com quem está de fora — a crítica dos matemáticos aos anúncios é essa falta de explicação. Nenhum dos dois, sozinho, é conhecimento. E uma resposta fraca a um dos dois mostra pendência de validação proporcional ao risco, não que o resultado seja só promessa.

## O que fazer hoje

Nada aqui depende de você saber matemática avançada. São movimentos de leitura e de conversa, que funcionam para uma prova formalizada e para uma entrega comum de IA.

1. Separe cinco minutos por entrega de IA, com alguém ouvindo e fazendo perguntas: você fala, a pessoa pergunta. Resultado esperado: o ponto nebuloso aparece na hora, e você volta ao modelo antes de entregar, e não depois de entregar.
2. Antes de repetir um número de um anúncio, escreva de que camada ele é: reivindicação, verificação formal ou reconhecimento. Resultado esperado: você não passa a afirmar uma coisa que ainda está na primeira camada.
3. Peça o artefato conferível junto com a entrega, como teste que roda e mostra o resultado ou código que compila, lembrando que a formalização em Lean cabe quando a prova pode ser formalizada e não é exigência de cada ferramenta de IA. Resultado esperado: uma evidência que outra pessoa pode reproduzir.
4. Peça o nome de quem consegue explicar o método e defender as escolhas. Resultado esperado: você descobre se existe alguém do lado de quem produziu o resultado para sustentar a afirmação.
5. Anote o que ficou sem veredito, como a execução de uma checagem que não terminou por falta de memória. Resultado esperado: pendência registrada em vez de item apagado do histórico.
6. Monte o ambiente Lean e a Mathlib seguindo a seção de instalação. Resultado esperado: uma pasta de projeto em que você consegue compilar um módulo específico e rodar a suíte de testes.
7. Pratique a dupla checagem numa entrega que você já tem em mãos: rode o teste, depois explique em voz alta o que o resultado significa para alguém. Resultado esperado: você chega na reunião com resposta.

Fonte: <https://lean-lang.org/install/>

## O que conferir antes de acreditar

Três perguntas organizam a conferência. Elas são uma adaptação deste canal para qualquer entrega de IA, não um protocolo da comunidade matemática. Primeira: o que está resolvido, e com que definição de resolvido? Segunda, adaptada para uma entrega comum: que teste ou evidência independente permite conferir o resultado sob critérios explícitos? Terceira: quem consegue explicar o método e defender as escolhas feitas?

O lugar onde a conferência humana entra é justamente depois da máquina. A checagem formal diz que a demonstração segue as regras e as premissas do sistema lógico; não diz que o enunciado é o que você queria dizer, nem revela a estratégia usada. Por isso, no caso de Birch e Swinnerton-Dyer, quem delimita os teoremas formalizados é a documentação oficial da OpenAI: ler a formalização exige ler o recorte que o autor dela definiu.

- Verificado não é revisado por pares: Estar verificado não é revisão acadêmica concluída nem prêmio concedido.
- Formal não é compreendido: A checagem das cinco afirmações confirmadas em 24 de dezembro não implica compreensão humana completa da prova.
- Limite não é contagem nem porcentagem demonstrada: 41,6% e 67,2% são limites inferiores de uma proporção, e não fração da hipótese de Riemann já provada.
- Documento não é solução reconhecida: Com a fórmula do coeficiente líder indeterminada em geral sobre os racionais, o documento da família 386 não equivale à solução reconhecida pelo CMI.
- Manuscrito não é formalização: No catálogo, os 756 manuscritos em 381 famílias são descritos como dados brutos de pesquisa e nem todos foram formalizados.
- Contagem tem dono: Os 722 manuscritos e a data de 24 de setembro vêm da contabilização do próprio Genlik.
- Valor anunciado não é valor desembolsado: US$ 15 milhões é o compromisso combinado de financiamento e recursos das três organizações, e a conversão de US$ 1 milhão para R$ 5,7 milhões é conta de um câmbio de momento.
- Prazo não começa no anúncio: Site e post no X não disparam os dois anos do prêmio, e os dois anos são condição para a avaliação entrar, não garantia de pagamento.
- Recorte de data: A oferta de seminário, a ausência de resposta e os planos de publicação correspondem ao estado conhecido na data da reportagem, e nenhuma resposta de uma empresa é recusa pessoal de um pesquisador.
- Requisito é do problema, não da ferramenta: o prêmio exige resposta satisfatória às questões da descrição oficial do problema e solução completa.
- Seminário é convite, não punição: Formato relevante para discutir o resultado, mas não é requisito autônomo do prêmio Millennium.
- Sugestões deste canal são sugestões: Os cinco minutos de triagem não são método validado de ciência, o seminário proposto segue sendo proposta, sem benefício medido, e nem a palestra nem a triagem garantem correção, aceitação, revisão por pares ou prêmio.
- Custo de ambiente é real: Pular o download do cache pré-compilado deixa a compilação muito mais lenta, e a edição grande da prova não rodou até o fim em máquina menor por falta de memória.
- Premio não é estoque: Não são sete prêmios em aberto, porque o problema de Poincaré foi resolvido por Grigori Perelman, que recusou o prêmio.

Fonte: <https://www.claymath.org/millennium-problems/rules/>

## Glossário

- Conjectura: Proposição cuja verdade ainda se pretende demonstrar ou refutar.
- Prêmio Millennium: Conjunto de desafios do Clay Mathematics Institute, cada um com US$ 1 milhão por solução válida.
- CMI (Clay Mathematics Institute): Instituição que administra o Prêmio Millennium e publicou a nota de 23 de dezembro.
- Geometria algébrica: Ramo da matemática que estuda as formas descritas por equações.
- Curva elíptica sobre os racionais: Equação desse tipo em que as soluções procuradas são números racionais, as frações de inteiros.
- Posto algébrico: Número associado a uma curva elíptica que mede o tamanho da parte infinita das suas soluções racionais.
- Função L: Função construída a partir de um objeto aritmético, cuja comportamento num ponto específico é comparado ao posto algébrico na conjectura.
- Ordem de anulação em 1: Quantas vezes a função L zera no ponto 1.
- Coeficiente líder: O primeiro termo não nulo do desenvolvimento da função L perto de 1; a fórmula para ele segue indeterminada em geral sobre os racionais.
- Hipótese de Riemann: Afirmação sobre como os números primos se distribuem.
- Função zeta: A função cujos zeros a hipótese de Riemann estuda.
- Zero de uma função: Ponto em que a função vale exatamente nada.
- Zero não trivial: Zero da função zeta que não é um dos zeros imediatamente visíveis, e portanto conta para a hipótese.
- Linha crítica: O conjunto de pontos onde a hipótese de Riemann espera encontrar os zeros não triviais da função zeta.
- Proporção assintótica: Fração limite de um conjunto, obtida olhando para uma quantidade cada vez maior de elementos.
- Limite inferior: O mínimo garantido para um valor; o valor real pode ser maior, e o resultado apenas exclui os menores.
- Equações de Navier-Stokes: Equações que descrevem o fluxo de fluidos; o problema Millennium pergunta pela existência e pela regularidade das soluções tridimensionais.
- Lean: Linguagem de programação feita para descrever provas, com documentação em lean-lang.org.
- Mathlib: Biblioteca com matemática já formalizada, mantida pela comunidade; a biblioteca de 20 de novembro não é a Mathlib em si.
- Lean FRO: A organização que mantém a ferramenta Lean.
- Formalização: Reescrita de uma demonstração em código que um verificador consegue conferir.
- Prova exportada: A versão da prova gerada para ser conferida fora do ambiente em que foi escrita.
- Modo paranoid: Checagem adicional da formalização; na rodada de novembro, a execução completa na edição legível não terminou na máquina menor por falta de memória e ficou sem veredito.
- Compilar: Processar o código-fonte até produzir a versão executável ou conferível.
- Lake: ferramenta de build usada nos projetos Lean e Mathlib para baixar cache, compilar e rodar testes.
- Olean: formato dos arquivos de build pré-compilados da Mathlib, obtidos pelo cache.
- GitHub Codespaces: Ambiente de desenvolvimento aberto direto do repositório, sem instalar nada localmente.
- Preprint: Trabalho científico tornado público antes da avaliação formal por periódico.
- Revisão por pares: Avaliação do trabalho por especialistas, muitas vezes como parte da decisão editorial de um periódico.
- Veículo qualificado: Tipo de publicação reconhecido pelo CMI para abrir o prazo; site e anúncio no X não contam.
- X: Rede social onde esse tipo de anúncio costuma aparecer primeiro.

## Para onde ir depois

As leituras abaixo estão todas na fonte primária: as regras do prêmio, as notas do CMI, o documento da OpenAI, o texto da Anthropic e a documentação do Lean e da Mathlib. Comece pelo que você pretende fazer: entender a regra, ler o que foi publicado ou rodar a checagem.

- Leia as regras do Prêmio Millennium em claymath.org/millennium-problems/rules e, ao lado de qualquer anúncio, marque qual das três condições já foi cumprida.
- Leia a nota do CMI de 23 de dezembro em www.claymath.org/news/millennium-prize-problems-update-2 e compare o vocabulário com a nota sobre Navier-Stokes, em www.claymath.org/news/navier-stokes-announcement.
- Abra o manuscrito da família 386 no repositório github.com/openai/math e leia primeiro a documentação da formalização em lean/docs/386.md, que define o que foi formalizado.
- Consulte o anúncio oficial dos progressos em matemática em openai.com/index/sharing-ai-progress-in-mathematics/ para ver como a coleção de resultados foi apresentada.
- Leia o comunicado do Lean FRO e da Mathlib sobre a hipótese de Riemann em leanprover-community.github.io/blog/posts/riemann-hypothesis/, que é o registro do que a comunidade declarou em 21 de novembro.
- Abra a página da conferência independente de Andrew Sutherland em math.mit.edu/~drew/shortgrh/ e veja o que significa rodar a checagem em duas máquinas isoladas.
- Leia o texto de pesquisa da Anthropic sobre o limite da função zeta em anthropic.com/research/riemann-zeta e o documento pessoal de Levent Alpöge em alpo.ge/remark.pdf.
- Comece pelo Lean na documentação oficial: Lean-lang.org/install, o Theorem Proving Tutorial em lean-lang.org/theorem_proving_in_lean4 e o Functional Programming in Lean em lean-lang.org/functional_programming_in_lean.
- Explore a Mathlib pelo repositório github.com/leanprover-community/mathlib4 e pela documentação gerada em leanprover-community.github.io/mathlib4_docs/index.html.
- Refaça o caminho prático: Clone ou abra o projeto, baixe o cache, compile e rode a suíte de testes; depois compile um módulo só.
- Aplique as três perguntas ao próximo anúncio de IA que você encontrar, antes de compartilhar qualquer número dele.
- Agende os cinco minutos de triagem para a sua próxima entrega de IA, com alguém fazendo perguntas enquanto você explica.

Fonte: <https://lean-lang.org>

## Além do vídeo

- A Mathlib exige que contribuições sigam guia de estilo, convenção de nomes e guia de documentação próprios, documentados no site do projeto.
- Boa parte da discussão da comunidade acontece numa sala de chat no Zulip, aberta a perguntas de todos os níveis, e existe arquivo público dessas discussões para consulta rápida.
- O repositório oficial do Lean traz notas de release a partir da v4.0.0-m3 e instruções separadas para compilar o Lean a partir do código-fonte.
- A Mathlib publica a lista de mantenedores organizados por área de atuação, com uma lista separada de mantenedores anteriores.
- A documentação HTML da Mathlib é gerada automaticamente a partir dos arquivos-fonte .lean, por um repositório próprio, o mathlib4_docs.
- Além dos guias oficiais, a Mathlib mantém uma visão geral para matemáticos e um phrasebook para começar rápido numa teoria já formalizada, e o repositório tem página de exemplos no site do Lean.
- O repositório de matemática da OpenAI mantém um arquivo de histórico com uma entrada por data de divulgação, incluindo a nota de 19 de dezembro de 2026, além do índice de famílias.
- As regras do Prêmio Millennium existem em duas versões no site do CMI: a página do regulamento e um PDF.
