# Troque a imagem parada por um arquivo que se mexe

_2026-12-20 · noticia_

A Mistral abriu em 17 de dezembro de 2026 o preview público do Mistral 5 Flash e do Mistral 5 Nano, dois modelos de pesos abertos construídos com a NVIDIA e apresentados com demonstrações como uma cena de mar escrita em um único arquivo HTML. Nesta apostila você entende o que são parâmetros totais e parâmetros ativos, o que cada nota independente e cada teste interno realmente mede, quanto cada modelo cobra por milhão de tokens e quanto sai por tarefa na medição da Artificial Analysis. Você também vê onde o Flash fica atrás dos rivais, o que a licença abre e onde ela cobra acordo comercial, e como entrar nesses modelos pela API, pelo OpenRouter, pelos pesos no Hugging Face ou pelo Mistral Vibe. No fim, sai daqui com um caminho para testar os dois nas suas próprias tarefas antes de trocar o que já roda.

## O fato

Em 17 de dezembro de 2026, a Mistral, empresa francesa que treina os próprios modelos, abriu em preview público o Mistral 5 Flash e o Mistral 5 Nano, os dois apelidados pela casa de NemoChonks. Preview quer dizer duas coisas ao mesmo tempo: dá para usar hoje, e a própria Mistral avisa que vêm melhorias por cima.

Os dois foram desenvolvidos em parceria com a NVIDIA e a Nemotron Coalition. Os pesos ficaram públicos no Hugging Face, o depósito onde a comunidade baixa modelo aberto e roda por conta própria; o uso também sai pela API da Mistral e pelo OpenRouter.

Entre as demonstrações que a empresa publicou está uma chamada NemoChonk Sets Sail: um navio baleeiro francês cortando uma água turquesa, com uma baleia-azul passando por baixo do casco. É código escrito e refinado pelo Flash, entregue como um único arquivo HTML que o navegador abre. Ninguém abriu programa de vídeo.

Fonte: <https://mistral.ai/news/mistral-5>

## Por que isso importa

Os modelos de intelligence geral mais fortes hoje passam de 1 trilhão de parâmetros. Esse tamanho tem um preço duplo: caro para servir e caro para hospedar. Por isso a Mistral posicionou os dois novos modelos como uma aposta em eficiência, inteligência de fronteira em corpo bem menor, com a argumento de que dá para colocar o modelo dentro do próprio datacenter ou da própria VPC da empresa, e não só chamar uma API de fora.

A arquitetura é a chave disso. Os dois são Mixture-of-Experts, um desenho em que o modelo é grande por fora, mas só uma parcela dele entra em ação em cada resposta. É essa parcela ativa que segura parte do custo de uma resposta, sozinha, ela não define o preço, que também depende de quanto texto entra e sai.

A outra metade do argumento é sobre dependência. A Mistral defende que API fechada de modelo cria uma dependência externa, em que o provedor pode mudar preço, restringir acesso geográfico ou suspender serviço em pouco tempo. Com pesos abertos, a empresa roda a capacidade em casa. Isso pesa especially em cenários como o de ciberdefesa, que a empresa tratou em bloco próprio no anúncio.

Para quem usa IA no trabalho, a consequência prática é simples: existe mais uma opção barata e hospedável na mesa, e ela chega em preview, com número próprio para testar.

Fonte: <https://mistral.ai/news/mistral-5>

## A cena da baleia: o que o modelo escreveu dentro do arquivo

A demonstração NemoChonk Sets Sail parece trabalho de estúdio de animação. Não é: é código. Dentro do arquivo há três trabalhos distintos. O casco é procedural, o que significa que o código desenha a forma em vez de alguém modelar peça por peça num editor 3D. A água vem de shaders escritos para WebGPU, a tecnologia que liga o navegador direto à placa de vídeo. Some a isso a iluminação e a câmera, e a cena fecha.

Nada disso pediu uma timeline nem um editor de 3D. A Mistral descreve os modelos como fortes em transformar ideias simples em mundos 3D e experiências visuais: com a capacidade multimodal e de código, o modelo inspeciona as próprias renderizações e refina o trabalho em etapas, escrevendo shaders, iluminação, animação e geometria procedural sob medida.

Duas coisas precisam ficar claras para você não esperar o errado. Primeiro, o modelo entregou código, não vídeo: o que abre no navegador é HTML, e o movimento vem do navegador renderizando. Segundo, o HTML abre sem instalar nada, mas a animação depende de ambiente compatível com WebGPU, abrir o arquivo num navegador sem esse suporte pode deixar a cena sem renderizar.

Imagine que você precisa de uma peça em movimento para abrir uma apresentação. Em vez de aceitar um quadro parado, você pede um arquivo HTML único com a cena. Se a água está escura demais ou a câmera está longe, você conversa e pede o ajuste: muda a cor da água, aproxima a câmera, tira o que sobrou. O custo de tentar é um arquivo a mais na pasta.

Fonte: <https://mistral.ai/news/mistral-5>

## Flash e Nano: o tamanho de cada um e o que ele significa

![Mistral 5 Flash: 422,1 bilhões de parâmetros totais e 24,1 ativos; Nano: 95,2 e 6,7](figuras/04-flash-e-nano-o-tamanho-de-cada-um-e-o-qu.png)

_Mistral 5 Flash: 422,1 bilhões de parâmetros totais e 24,1 ativos; Nano: 95,2 e 6,7_

O Mistral 5 Flash soma 422,1 bilhões de parâmetros totais e 24,1 bilhões ativos por resposta. Parâmetro é o número que o modelo ajustou durante o treino; a parcela ativa é a que trabalha de fato em cada frase. A conta que a Mistral faz é essa: o modelo é grande por fora, e a conta por resposta continua pequena.

O Mistral 5 Nano vai para o outro extremo: 95,2 bilhões de parâmetros totais e 6,7 bilhões ativos. Isso é cerca de um décimo do tamanho médio de um modelo frontier, a turma dos mais fortes do mercado. A casa diz que o Nano supera o Mistral Large 4 rodando mais de 15 vezes mais rápido, número da própria Mistral, sobre o próprio comparador dela.

Sobre rodar por conta própria, a ficha dos pesos lista uma NVIDIA H100 ou H200 para a configuração documentada do Nano. É placa de datacenter, não uma promessa para qualquer GPU da sua máquina. Ou você sobe o modelo aberto na infraestrutura que já tem, ou chama pela API.

Um cuidado de leitura: O anúncio arredonda os números para 422 e 24 bilhões no Flash e 95 e 7 bilhões no Nano, e as notas de lançamento e as fichas técnicas dão 6,7 bilhões ativos no Nano. Quando a precisão importa, na conta de memória, por exemplo, use os valores das fichas, não os arredondamentos do texto.

Fonte: <https://docs.mistral.ai/models/mistral-5-nano>

## Onde os dois ficam nos rankings independentes

A Artificial Analysis, casa independente que testa modelos, deu 40,4 ao Flash no Intelligence Index versão 5.0.2, medido no esforço máximo, e 36 ao Nano no mesmo esforço. Nesse recorte, o Flash fica em terceiro e o Nano em quinto entre os modelos de pesos abertos, com o Kimi K3.1 Pro (47) no topo da lista. A leitura da casa coloca o Flash como o modelo aberto de maior intelligence desenvolvido fora da China.

Entre os abertos dos Estados Unidos, o Flash fica à frente: o Amazon Ergo marca 38,0. Esse posto é nesse índice, não em todas as tarefas. O índice é um conjunto de avaliações de trabalho real que cobre trabalho de conhecimento, programação, ciência e intelligence geral, uma média, não um veredicto por área.

A leitura por parâmetros ativos é o que sustenta a tese de eficiência. O Nano, com 7 bilhões de ativos, aparece na fronteira de Pareto dos pesos abertos: nenhum modelo aberto com menos de 16 bilhões de parâmetros ativos pontua acima dele. E o Flash, com 24 bilhões de ativos, pontua acima do Amazon Ergo, que tem 55 bilhões ativos, e do Tencent Hy4, com 50 bilhões.

Outra comparação útil: O ganho do Flash sobre o Mistral Large 4 nesse índice é de 14 pontos (o Large 4 marca 26 no esforço alto). É um salto grande no índice, e, como você vê adiante, um salto bem menor em tarefas específicas de agente de código.

Fonte: <https://artificialanalysis.ai/articles/mistral-5-flash-and-nano>

## Os testes que a Mistral fez dentro de casa

O primeiro teste usa o próprio trabalho da empresa. A Mistral pegou 200 pull requests já aceitos no monorepo, o pedido de mudança que alguém manda para o código do time, todos mantidos fora do treinamento, e os transformou em tarefas de código com resposta que dá para verificar. A ideia é medir o modelo em trabalho real que ele não viu pronto. Na régua que a própria casa criou, o progresso foi de 6% (Devstral 2) para 60% (Mistral Large 4, em outubro) e 77% (Mistral 5 Flash).

O segundo teste é de agentes: 301 tarefas em várias etapas, com correção apertada por rubrica própria, porque em trabalho real um agente pode dizer que rodou testes que pulou, ignorar uma correção, esquecer uma restrição ou repetir numa chamada de ferramenta que falhou. No gráfico interno, o Flash marca 72,1% e o Mistral Large 4 fica em 27,6%, diferença de 44,5 pontos percentuais, que o texto do anúncio arredonda para 45.

O front-end, justamente a área da baleia, não é vitória limpa. Nesse mesmo gráfico interno, o Flash faz 74,6% e o concorrente DeepSeek 76,7%, o anúncio chama esse modelo de 1012 no texto e o rotula como V4.1 Flash 1214 no gráfico, e por isso a versão exata não se crava. A avaliação usou 100 tarefas em 12 idiomas, tiradas de pedidos reais anonimizados e cobrindo sites, painéis, web apps, jogos e cenas 3D, com um juiz agente corrigindo cada build de ponta a ponta em funcionalidade, qualidade de interface e design visual. O Flash supera o Kimi K3.1 Pro e o Claude Haiku 5.5 nesse benchmark.

No benchmark interno de planilhas, o Flash marca 69,5% e o Nano 68,5%, com o Kimi K3.1 Pro em 68,7% e o GPT-6.1 Sol Pro à frente, em 70,0%. Existe ainda um dado interno de contexto: as contribuições semanais no monorepo cresceram mais de cinco vezes só em novembro. Esse crescimento é outro número da casa, sobre outra coisa, e não mede um efeito do Flash.

Fonte: <https://mistral.ai/news/mistral-5>

## O que os avaliadores de fora disseram

Fora de casa, o número mais citado vem do Surge AI Blind Win Rate: avaliadores comparam as respostas sem saber qual modelo escreveu cada uma, em tarefas de programação com agentes. O percentual indica a proporção de vezes em que o Flash ficou acima do concorrente na classificação final dos avaliadores, e não a proporção de tarefas resolvidas. Foi 68% contra o Kimi K3.1 Pro e 64% contra o DeepSeek V4.1 Flash 1214.

No ciber, o Artificial Analysis Cyber Index dá 65 ao Flash, com o Nano e o Kimi K3.1 Pro empatados em 64, sendo que o Kimi tem 28 vezes o tamanho do Nano, na descrição da Mistral. Os dois modelos Mistral ficam na fronteira de Pareto do índice em relação ao custo por tarefa, a cerca de um quinto (Flash) e de um octavo (Nano) do custo por tarefa do Kimi K3.1 Pro.

Teste a teste, contra o Kimi K3.1 Pro, o Flash lidera em CWE-Bench-AA, com 68% contra 61%, e em DeepsecBench-AA, com 45% contra 37%. No FrontierCode-AA 2.0, o avanço do Flash sobre o Large 4 aparece como 25% contra 20%.

No FrontierCode 2.0, mais amplo, a Mistral descreve o Flash como competitivo com os pares de pesos abertos, sem reivindicar liderança ali. Vale guardar a distinção: em uns testes ele está à frente do rival, em outros atrás.

Fonte: <https://artificialanalysis.ai/articles/mistral-5-flash-and-nano>

## Onde o Flash fica atrás

A maior desvantagem do Flash aparece no CyberGym-E2E-AA: 82% contra 95% do Kimi K3.1 Pro. Nesse teste ele fica atrás; a mesma análise mostra o Flash à frente desse rival nos outros dois citados.

Na programação com agentes, o ganho sobre a geração anterior é modesto. No Mistral Vibe, o Flash no esforço máximo marca 43 no Coding Agent Index da Artificial Analysis, dois pontos acima do Mistral Large 4 no esforço alto (41). E no SWE-Atlas-QnA-AA a linha fica praticamente plana: 58% contra 59%.

A maior distância para o DeepSeek V4.1 Flash 1214 aparece em dois testes: no Terminal-Bench 4.1, são 47% contra 54%; no SWE-Atlas-QnA-AA, 58% contra 63%. Guarde esses três pares antes de trocar de modelo no meio de um projeto: eles dizem onde a troca pode custar desempenho.

Some a isso que boa parte das notas altas nasceu dentro de casa, os 200 pull requests, as 301 tarefas de agentes, o benchmark de planilhas e o Internal Frontend Benchmark são avaliações da própria Mistral, sobre tarefas que ela mesma construiu.

Fonte: <https://artificialanalysis.ai/articles/mistral-5-flash-and-nano>

## Como foram treinados e a parte de cibersegurança

A montagem é parceria. Os modelos saíram da DSX AI Factory Platform, da NVIDIA, como parte da Nemotron Coalition. O pré-treino foi feito em conjunto entre as equipes de pré-treino da Mistral e da Nemotron; o pós-treino ficou com a Mistral.

Na segurança, entram CyberSecEval 4, StrongREJECT e JailbreakBench, testes que medem quantos pedidos maliciosos o modelo recusa. Nos testes que a Mistral reporta, Flash e Nano recusam mais pedidos de cyber do que os modelos que ela colocou na comparação. No recorte de cibersegurança do JailbreakBench, Flash, Nano e Large 4 empatam em 100%, empate, não superioridade em cada teste.

A própria empresa formula o problema com honesty: as habilidades que encontram e corrigem uma vulnerabilidade são as mesmas que podem explorá-la. Por isso, o acesso a trabalho ofensivo autorizado, red teaming, pentest, passa por um programa de parceiros avaliados, com processo Know Your Customer. Isso é condição desse programa, não uma cláusula da licença dos pesos.

O argumento da Mistral para isso é defensivo: quem defende precisa encontrar e corrigir falhas primeiro, e cyber é assimétrico, o atacante precisa de uma falha, o defensor tem que corrigir todas. Rodar isso na própria infraestrutura, na visão da empresa, tira a dependência de termos de terceiro.

Fonte: <https://mistral.ai/news/mistral-5>

## Ciência, silício e desenho mecânico

Em tarefas de ciência, o destaque é física. No CritPt v2 (Hard Subset), um benchmark em que modelos raciocinam por problemas teóricos de nível de pesquisa, a Mistral diz que o Flash é o melhor modelo aberto e pontua acima do Claude Fable 5.1. O raciocínio do texto é revelador: o que torna física difícil para modelos é a cadeia, ou seja, escolher a aproximação certa, aplicá-la de forma consistente e saber quando ela quebra.

Em design de chip, o CVDP da NVIDIA avalia RTL e verificação reais contra simuladores de EDA de código aberto. O Flash supera o DeepSeek V4.1, fica a menos de dois pontos do muito maior Kimi K3.1 e traz o chip design aberto para cerca de cinco pontos dos fechados Gemini 4 Neon e Opus 5.5. O contexto que a empresa cita é o de times que protegem silicon IP sensível e precisam rodar o modelo dentro da infraestrutura soberana.

Em engenharia mecânica, o Agentic CAD-QA é uma avaliação interna da Mistral de inspeção de CAD e raciocínio geométrico sobre modelos 3D que não podem sair da rede interna. Nesse teste, Flash e Nano superam os abertos DeepSeek V4.1 e Kimi K3.1 e o fechado Opus 5.5, bringing o raciocínio CAD aberto a dois pontos do Gemini 4 Neon.

No trabalho de conhecimento, a casa reporta que o Flash rivaliza com o Gemini 4 Neon no AA-Briefcase e com o Claude Fable 5.2 no GDP.pdf, com destaque para tarefas de conhecimento financeiro.

Fonte: <https://mistral.ai/news/mistral-5>

## O preço por token e o que cada modelo aceita

Token é o pedaço de texto que o modelo lê ou escreve, e a cobrança da API da Mistral é feita por categoria de token, por milhão. Os valores abaixo são as tarifas da casa no preview público, valem por milhão de tokens em cada categoria na API da Mistral, e não são a tarifa de qualquer provedor.

Além do preço, o pacote técnico é o que pesa numa tarefa de produção. Os dois modelos aceitam texto e imagem e entregam texto, com janela de contexto de 1 milhão de tokens, entrada máxima de 1 milhão e até 256 mil tokens de saída. Eles suportam function calling, structured outputs, batching e connectors, além de Chat Completions, Agents e Conversations e ferramentas internas.

Contexto é o que o modelo consegue olhar de uma vez. Esse 1 milhão é o limite da janela, não a garantia de que uma base de código inteira caiba dentro dela. E há um detalhe de esforço que muda a conta: os modelos têm níveis low, high e max, e o padrão da API é high, enquanto boa parte das notas citadas aí foram medidas no esforço máximo.

- Mistral 5 Flash: US$ 0,21 por milhão de tokens de entrada; US$ 0,025 por milhão de entrada guardada em cache; US$ 0,60 por milhão de tokens de saída. São os valores em preview da API da Mistral.
- Mistral 5 Nano: US$ 0,105 de entrada, US$ 0,0125 de entrada em cache e US$ 0,30 de saída por milhão de tokens, exatamente a metade do Flash em cada categoria.
- Identificadores dos modelos na API: Mistral-5-flash e mistral-5-0-flash; mistral-5-nano e mistral-5-0-nano.
- Esforço disponível: Low, high e max, com high como padrão na API. As notas no esforço máximo não são a nota do comportamento padrão.

Fonte: <https://docs.mistral.ai/models/mistral-5-flash>

## O custo real por tarefa

Token barato não fecha conta menor no fim do mês. Na comparação que a Artificial Analysis fez dentro do Vibe, com o Flash no esforço máximo contra o Large 4 no alto, o Flash usou cerca de 1,8 vez o total de tokens: 17,4 milhões contra 9,4 milhões por tarefa. Mesmo assim, o custo por tarefa ficou na metade, US$ 0,67 contra US$ 1,34 do Large 4, nessa medição.

Ou seja: O modelo raciocina mais, gasta mais texto e ainda sai mais barato. Isso é o que a conta por tarefa mostra, num recorte específico (Coding Agent Index, no Vibe, em duas configurações de esforço), não uma regra que vale para qualquer carga de trabalho.

No Intelligence Index, o custo por tarefa da Artificial Analysis dá US$ 0,83 ao Flash no esforço máximo, ligeiramente menos que o DeepSeek V4.1 Flash 1214 (US$ 0,86) e metade do Amazon Ergo (US$ 1,67). No Nano, são US$ 0,48 por tarefa, cerca de quatro vezes menos que o Claude Haiku 5.5 (US$ 1,87) com nota parecida, embora o Muse Ember 1.1 pontue mais alto (41) por US$ 0,08, cerca de um sexto do custo do Nano.

No Cyber Index, o custo por tarefa fica em torno de US$ 0,60 no Flash e US$ 0,36 no Nano, contra US$ 2,81 do Kimi K3.1 Pro. A leitura prática: o preço por token é o começo da conta; o que decide é quanto texto o modelo precisa gastar para fechar a sua tarefa.

Fonte: <https://artificialanalysis.ai/articles/mistral-5-flash-and-nano>

## O que muda para você

Mudou o tipo de pedido que vale a pena fazer. A cena da baleia mostra um caminho encurtado: você descreve, o modelo escreve, o navegador mostra, e você ajusta até ficar sua. Quando a necessidade é explicar algo em movimento, pedir um arquivo HTML único em vez de um quadro parado virou uma opção real, para capa de apresentação, protótipo de interface ou demonstração para um cliente.

Leva quatro coisas dessa demonstração. Você pede um arquivo, não uma imagem. Abre no navegador com suporte a WebGPU, sem instalar nada. O que não curtiu você ajusta conversando: muda a cor da água, aproxima a câmera, tira o que sobrou. E serve para capa, protótipo e apresentação, com custo de tentativa de um arquivo a mais na pasta.

A segunda mudança é de portfólio de modelos. O Flash e o Nano entraram na lista como saída barata para tarefa de agente: corpo pequeno, preço por token baixo, contexto de 1 milhão e suporte a function calling e structured outputs. Exemplo: imagine que você tem um fluxo que hoje roda num modelo caro e precisa de muitas chamadas curtas com ferramenta, esse é o tipo de carga em que a diferença de tarifa aparece na fatura.

O que não muda é o método. Teste no seu próprio trabalho, com as suas tarefas, antes de trocar o que já roda. Nota de anúncio e nota independente são ponto de partida, não decisão.

Fonte: <https://mistral.ai/news/mistral-5>

## Como entrar neles hoje

1. Baixe os pesos de um dos modelos no Hugging Face, os pesos do Mistral 5 Nano estão em huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview, e a ficha do Flash em huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview. Resultado esperado: você tem os arquivos do modelo e, na configuração documentada do Nano, sabe que a rota local exige uma NVIDIA H100 ou H200.
2. Sem hospedar nada, chame o modelo pela API da Mistral em docs.mistral.ai, usando os IDs mistral-5-flash ou mistral-5-0-flash. Resultado esperado: as primeiras respostas chegam, cobradas por token nas tarifas de preview do modelo escolhido.
3. Se você quer uma conta só para modelos de várias casas, passe pelo OpenRouter, em openrouter.ai, que também entrega os dois modelos. Resultado esperado: você troca de modelo sem montar uma integração nova para cada provedor.
4. Já é assinante pago da Mistral? Abra o Mistral Vibe, que reúne o assistente de trabalho e o Vibe for code, o agente de programação. Resultado esperado: os dois modelos respondem dentro das ferramentas que você já usa, sem chave de API separada.
5. Precisa de modelo próprio, com os dados sob controle? O caminho de modelos customizados e Sovereign AI é atendido pelo Mistral Forge, que usa suas avaliações, fluxos de trabalho e feedback de produção. Resultado esperado: você tem uma rota para um modelo customizado em vez de depender só do modelo pronto.
6. Antes de trocar o que roda, rode as suas tarefas nos dois e compare resultado e conta. Resultado esperado: você decide com medição própria, com os pares de números que você mesmo coletou, e não só com a nota de anúncio.

Fonte: <https://docs.mistral.ai>

## Licença: o que é livre e onde mora o freio

A licença se chama Mistral 5 Ecosystem Open-Weight License, uma MIT modificada. Você testa, mede e publica resultados sem pagar: essa exceção de teste é temporária, interna e não disponibiliza o modelo ou derivados a terceiros. O uso é gratuito salvo quando você ganha muito dinheiro com ele, o caso de quem hospeda modelo para terceiros e de empresas grandes.

- Exige acordo comercial com a Mistral: Operar Model-as-a-Service como a licença define, ou ter receita agregada acima de US$ 1 bilhão em quaisquer 12 meses consecutivos da organização e das afiliadas.
- Fica fora dessa exigência: Quem acessa pelos produtos oficiais da Mistral.
- Não é cláusula da licença: O processo Know Your Customer é condição do programa de parceiros avaliados que libera acesso a teste ofensivo autorizado em cyber.
- O que ler antes de decidir: O documento da licença publicado junto aos pesos do Flash no Hugging Face, porque os limites dependem de como a licença define Model-as-a-Service e de como se conta a receita da organização e das afiliadas.

Fonte: <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/LICENSE.md>

## O que conferir antes de confiar nos números

- Preview: Os dois são releases de preview e a própria Mistral avisa que vêm melhorias por cima. O que você mede hoje pode não ser o que mede em três meses.
- Esforço: As notas mais altas citadas são no esforço máximo, enquanto a API roda no padrão high por baixo. Compare na mesma configuração.
- Versão da régua: A Artificial Analysis publicou em 18 de dezembro de 2026 a versão 5.1 do Intelligence Index. A queda média de cerca de 3 pontos é entre versões da régua e não se subtrai da nota de cada modelo.
- Origem do número: Os 200 pull requests, as 301 tarefas de agentes, o benchmark de planilhas e o Internal Frontend Benchmark são avaliações internas da Mistral, com régua criada por ela.
- Recorte do teste: Win rate em avaliação cega não é percentual de tarefas resolvidas, e posto no Intelligence Index não vale para todas as tarefas.
- Divergências de rótulo: O anúncio chama o concorrente de front-end de 1012 no texto e o rotula como V4.1 Flash 1214 no gráfico; e o tamanho ativo do Nano aparece como 7 bilhões no post e 6,7 bilhões nas notas de lançamento.
- Hardware: A placa única citada para o Nano é NVIDIA H100 ou H200, configuração de datacenter documentada na ficha dos pesos, não é promessa para GPU de máquina pessoal.
- Renderização: A demonstração da baleia precisa de navegador e ambiente compatíveis com WebGPU; o arquivo abre e a animação pode não renderizar.
- Preço: Os valores em dólar são tarifas da API da Mistral, por milhão de tokens em cada categoria no preview, não a tarifa de qualquer provedor.
- Cyber: Superioridade em recusa e em um recorte não significa liderança em todos os testes, no JailbreakBench ciber, Flash, Nano e Large 4 empatam em 100%, e no CyberGym-E2E-AA o Flash fica atrás do Kimi K3.1 Pro.

Fonte: <https://artificialanalysis.ai/articles/mistral-5-flash-and-nano>

## Glossário

- Parâmetro: Número que o modelo ajustou durante o treino; é a medida usual do tamanho dele.
- Mixture-of-Experts (MoE): Arquitetura em que o modelo tem muitos parâmetros no total, mas só uma parcela deles é usada em cada resposta.
- Parâmetros ativos: A parcela de parâmetros que trabalha de fato em cada resposta; explica parte do custo, mas não define o preço sozinho.
- Pesos abertos (open weights): Os arquivos do modelo treinado disponíveis para download, para quem quer rodar por conta própria.
- Token: O pedaço de texto que o modelo lê ou escreve; é a unidade de cobrança da API.
- Contexto: O que o modelo consegue olhar de uma vez, medido em tokens.
- Preview: Versão liberada para uso imediato, com melhorias previstas por cima.
- Pull request: O pedido de mudança que alguém manda para o código do time.
- Multi-turno: Trabalho em várias etapas, em que o modelo age, vê o resultado e continua.
- Rubrica: O conjunto de critérios usado para corrigir cada execução de uma tarefa.
- Effort (esforço): Nível de raciocínio configurável do modelo, low, high e max, que muda nota e custo.
- WebGPU: Tecnologia que liga o navegador direto à placa de vídeo.
- Geometria procedural: Forma desenhada por código, em vez de modelada peça por peça.
- Shader: Programa que roda na GPU e define como a imagem é calculada, como a água de uma cena.
- Surge AI Blind Win Rate: Avaliação cega em que revisores comparam respostas sem saber qual modelo as escreveu, e o número é a proporção de vezes em que um modelo ficou acima do concorrente na classificação final.
- Know Your Customer (KYC): Processo de identificação e avaliação de quem pede acesso a capacidade sensível.
- Model-as-a-Service: Negócio de hospedar o modelo para terceiros, caso que a licença trata separadamente.
- Sovereign AI: Modelo customizado rodando dentro da infraestrutura e do controle de dados do próprio cliente.

Fonte: <https://docs.mistral.ai>

## Para onde ir depois

- Leia o anúncio oficial em mistral.ai/news/mistral-5 para ver as demonstrações NemoChonk e o desenho das avaliações que a casa montou.
- Abra a ficha técnica do Mistral 5 Flash em docs.mistral.ai/models/mistral-5-flash e a do Mistral 5 Nano em docs.mistral.ai/models/mistral-5-nano, para conferir janela de contexto, limites de entrada e saída e recursos por modelo.
- Leia as notas de release do preview público de 17 de dezembro de 2026 em docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview, que listam preços, capacidades e identifiers dos dois modelos.
- Consulte a análise da Artificial Analysis sobre os dois modelos em artificialanalysis.ai/articles/mistral-5-flash-and-nano, com o detalhe teste a teste em ciber e em agente de código.
- Leia o documento da licença nos pesos do Flash no Hugging Face antes de qualquer decisão comercial sobre hospedar ou redistribuir.
- Pratique a demonstração: Peça um arquivo HTML único com uma cena sua, abra num navegador com suporte a WebGPU e itere conversando até a cena ficar sua.
- Pratique a decisão de modelo: Escolha duas tarefas reais do seu dia, rode nos dois e anote resultado e custo por tarefa. Esse é o número que decide, não a nota de índice.

Fonte: <https://mistral.ai/news/mistral-5>

## Além do vídeo

- No FrontierCode-AA 2.0, o ganho do Flash sobre o Mistral Large 4 aparece como 25% contra 20%.
- No Coding Agent Index, o Mistral 5 Nano (max) marca 31, comparável ao Claude Haiku 5.5 (max, 30), com custo por tarefa de US$ 0,35 contra US$ 2,25.
- Entre os pesos abertos, só o DeepSeek V4.1 Flash 1214 (16B ativos) e o Kimi K3.1 Pro (104B ativos) pontuam acima do Flash no Intelligence Index.
- A empresa entrega o Mistral 5 dez semanas depois do Mistral Large 4, e atribui parte da velocidade às próprias ferramentas de engenharia.
- O Mistral 7B, de três anos antes, é apresentado pela casa como referência de tamanho pequeno que rendia mais do que parecia.
- Outras demonstrações da Mistral com os mesmos modelos: NemoChonk Rebuilds Notre Dame, NemoChonk Inspects the North Sea e NemoChonk Lights Up Paris.
- A disponibilidade em detalhes também passa pelo Mistral Vibe em planos pagos, conforme a lista da própria Artificial Analysis.
- A Artificial Analysis lista as páginas de modelo de cada um: artificialanalysis.ai/models/mistral-5-0-flash e artificialanalysis.ai/models/mistral-5-0-nano.
