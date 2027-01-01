# A SpaceX ajustou o Grok com respostas do Claude por mais de um ano

_2027-01-01 · noticia_

Esta apostila destrincha o caso em que a SpaceX ajustou o Grok com respostas do Claude, modelo da Anthropic, por mais de um ano, até a Anthropic reclamar e o acesso cair em definitivo. Você vai entender o que é destilação, por que ela é rotina no setor e ao mesmo tempo proibida pelos termos de serviço, e como um acervo de exemplos passo a passo virou o centro da discórdia. O texto percorre a sequência de bloqueios, as contas pessoais e serviços de terceiros usados para contornar limites, a trégua de abril, o anúncio do Grok Bot e o corte permanente com direito de auditoria, com os números do mercado e o que cada um significa. Ao terminar, você sabe ler os termos de serviço das ferramentas da sua equipe, mapear os caminhos de acesso que ficam abertos depois de um bloqueio e montar o seu próprio acervo de respostas aceitas sem mudança para escrever melhores instruções.

## O fato

A SpaceX usou respostas do Claude, modelo da Anthropic, para ajustar o Grok por mais de um ano. A sequência foi descrita numa reportagem do The New York Times, depois reproduzida em páginas de mercado. A Anthropic reclamou do uso do Claude no treino do concorrente, e o acesso caiu em definitivo.

O atrito gira em torno da destilação, técnica que usa as respostas de um modelo de IA para treinar outro. Ela é amplamente praticada no setor de tecnologia, e a Anthropic e a maioria das empresas de IA proíbem esse uso nos termos de serviço. Esse contrato de uso é o instrumento da reclamação.

Depois de conversas entre altos executivos das duas empresas, a SpaceX bloqueou o acesso dos funcionários às ferramentas da Anthropic e interrompeu os projetos que usavam o Claude para treinar o Grok. O mercado reagiu depois da reportagem: as ações da SpaceX, negociadas pelo código SPCX, caíram 3% e recuaram para US$ 149,81.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Por que isso importa

Quem compete em IA também compra IA de um fornecedor, e esse fornecedor pode fechar a torneira. O caso mostra o que acontece quando a compra de um lado é, ao mesmo tempo, matéria-prima do produto do outro: um contrato de capacidade computacional passa a conviver com a disputa pelo mesmo mercado de modelos.

Usar modelos de terceiros dentro de um processo interno de treino embute um risco que não aparece na fatura. A cláusula que proíbe reaproveitar respostas para treinar um modelo concorrente define o que é uso legítimo, e a leitura dessa cláusula é de quem a escreveu. Um corte de acesso interrompe trabalho em andamento, e um direito de auditoria muda quem enxerga o que dentro da sua operação.

Há também aprendizado de método. A técnica usada no caso é comum: comparar respostas, guardar as melhores e alimentar o treino com elas faz parte da rotina de muitas equipes. Saber onde termina o uso individual e começa o material de treino é o que separa uma prática aceita de uma violação de contrato.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## O bloqueio depois da conversa

A reportagem do The New York Times descreve uma sequência de blocos e acordos. Depois de conversas entre altos executivos das duas empresas, a SpaceX bloqueou o acesso dos funcionários às ferramentas da Anthropic, e os projetos que usavam o Claude para treinar o Grok foram interrompidos.

A preocupação era violar os termos de serviço, o contrato de uso que a Anthropic impõe a quem acessa o modelo. Esse corte tem efeito duplo: encerra o trabalho de treino que dependia das respostas do Claude e sinaliza internamente que a prática tinha dono e limite. Depois da fase geral de bloqueio, a relação ainda teria uma trégua.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Destilação, resposta por resposta

Destilação consiste em usar as respostas de um modelo de IA para treinar outro modelo, resposta por resposta. Um modelo já pronto serve de referência, e o modelo em construção é ajustado para reproduzir as saídas daquela referência.

A prática é comum no setor de tecnologia, e a Anthropic e a maioria das empresas de IA proíbem esse uso nos termos de serviço. É daí que vem a reclamação no caso do Grok, onde o processo durou mais de um ano antes de aparecer na reportagem.

Para medir o peso do contrato, pense no que uma resposta carrega. Ao guardar a saída de um modelo e reaproveitá-la como exemplo de treino, você transfere para o seu sistema um jeito de resolver que veio do produto pago de outra empresa, incluindo a ordem dos passos e o critério para encerrar a tarefa. A escala é o que transforma esse gesto individual em acervo.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Contas pessoais e serviços de terceiros

![A restrição na conta corporativa não alcança contas pessoais nem serviços de terceiros.](figuras/05-contas-pessoais-e-servicos-de-terceiros.png)

_A restrição na conta corporativa não alcança contas pessoais nem serviços de terceiros._

Depois que a Anthropic limitou o acesso, a reportagem afirma que os engenheiros da SpaceX contornaram as restrições repetidamente. Eles usaram contas pessoais e serviços de terceiros, como o Blackbox AI.

Cada conta nova reabria a janela que tinha acabado de fechar, e o trabalho seguiu por esse caminho enquanto ninguém bloqueava o acesso na origem. A lição vale para qualquer equipe: uma restrição aplicada na conta corporativa não alcança o caminho que passa por fora dela, nem o serviço intermediário que devolve a mesma resposta.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Comparar as duas saídas, rotular e aceitar

Outra frente era a comparação direta. Engenheiros da SpaceX e rotuladores de dados punham lado a lado a resposta do Grok e a dos modelos da Anthropic. Rotulagem de dados é o trabalho de preparar e avaliar exemplos para o treino.

Em alguns casos, a resposta do Claude entrava direto no Grok. Aí está o detalhe que costuma escapar nos processos de qualidade: a resposta aceita sem mudança vira dado. Uma tarefa isolada parece só um ajuste de comportamento, mas o conjunto dessas tarefas é o que serve de material de treino.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Um milhão de exemplos de raciocínio, parados em 100.000

Depois da fase de comparação veio um projeto maior. A SpaceX lançou uma coleta de um milhão de exemplos passo a passo de como o Claude resolvia tarefas de programação. O volume equivalia a cerca de meio trilhão de tokens, e token é cada pedaço de texto que o modelo processa.

A coleta foi interrompida em 100.000 exemplos, longe da meta. A preocupação da Anthropic estava no detalhe desse registro: a empresa temia que o processo exponha registros detalhados de como o Claude concluía tarefas, passo a passo, em programação, e que a SpaceX usasse esse histórico para aprimorar os próprios modelos de IA.

Por isso o acervo de exemplos passo a passo era a parte mais sensível do relato, e a coleta aparece como o alvo da reclamação. Um histórico de raciocínio ensina mais que a resposta final, porque mostra o caminho percorrido até a solução, e é exatamente esse caminho que o modelo em treino precisa aprender a refazer.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Abril: capacidade computacional alugada

Em abril a relação melhorou, e o motivo foi infraestrutura. A SpaceX concordou em alugar capacidade computacional para a Anthropic, ou seja, tempo de máquina potente para rodar modelos de IA, e muitos engenheiros da SpaceX recuperaram o acesso ao Claude naquele mês.

Elon Musk admitiu depois que estava errado sobre a Anthropic e descreveu a empresa como líder em IA naquele momento. Um contrato de máquina reabriu a porta que tinha acabado de fechar. O caso ganhou então a forma que ele tem hoje: as duas empresas competem no mercado de modelos e ao mesmo tempo são clientes uma da outra em infraestrutura.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Outubro: o Grok Bot e o concorrente no roteamento

Em outubro veio o anúncio do Grok Bot, o assistente que recebe uma tarefa e escolhe o modelo que vai respondê-la. Segundo Musk, ele delegaria determinadas tarefas ao modelo de IA que as fizesse melhor, incluindo o Claude, da Anthropic.

Esse ponto reacendeu a preocupação na Anthropic. Ao entregar tarefas ao Claude, o Grok Bot receberia informações extras sobre as respostas, e entraria ali também o raciocínio do modelo, o caminho que ele percorre até concluir. Um roteador que decide por comparação gera justamente o registro que a Anthropic queria preservar.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Corte permanente, direito de auditoria e trégua

A trégua durou até o corte final. O aviso chegou no mês anterior à reportagem, para engenheiros da SpaceX e da Tesla: o acesso às ferramentas da Anthropic seria desativado imediatamente. Alguns funcionários da Tesla recuperaram o acesso depois, e os engenheiros da SpaceX envolvidos no treino do Grok ficaram bloqueados em definitivo.

A Anthropic ainda ganhou o direito de auditar como a SpaceX usa os seus modelos. Esse item muda a relação de longo prazo, porque deixa de depender apenas da boa vontade de quem compra e passa a prever verificação formal do uso. O futuro do contrato de capacidade computacional entre as duas empresas segue incerto, e elas estão numa trégua temporária.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Dentro de casa: OpenAI restrita e Grok Build

O aperto interno não parou na Anthropic. A SpaceX também restringiu o acesso dos funcionários aos modelos da OpenAI, e o aviso foi direto: tentar usar ferramentas da OpenAI ou da Anthropic podia gerar medidas disciplinares.

Musk pressiona as equipes de SpaceX e Tesla a depender principalmente do Grok e a melhorar seus recursos, para reduzir a dependência de concorrentes. Um acordo mantém os modelos da OpenAI no Grok Build, ferramenta de programação antes chamada Cursor, e esse acordo traz regras mais rígidas sobre o uso das respostas.

A combinação é informativa para quem administra uma operação de IA: o produto externo continua dentro da ferramenta de trabalho, mas sob condições escritas. Quando a dependência de modelos de terceiros é tratada como risco estratégico, a resposta vem em contrato e em política interna, e não apenas na qualidade do modelo.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Os números

- 3%: queda das ações da SpaceX, código SPCX, na quarta-feira, depois da reportagem. É o movimento de um pregão e não diz nada sobre o período anterior.
- US$ 149,81: preço para onde a ação recuou nas negociações citadas, valor de um momento de mercado, sem função de referência de período.
- 7%: distância em relação ao preço de fechamento do dia da oferta pública inicial, a IPO, no verão. É um recorte acumulado desde a estreia em bolsa e não se soma aos 3% do dia.
- Mais de um ano: Tempo em que engenheiros da SpaceX usaram os modelos da Anthropic para aprimorar o Grok por destilação, antes de a prática aparecer na reportagem.
- Um milhão de exemplos: Meta do projeto de coleta passo a passo de como o Claude concluía tarefas de programação, o equivalente a cerca de meio trilhão de tokens.
- Meio trilhão de tokens: Volume de texto associado à meta. O número mede tamanho de material, e não custo, qualidade ou fração de programação.
- 100.000 exemplos: ponto em que a coleta foi interrompida, longe da meta de um milhão.
- Duas empresas atingidas pelo aviso: engenheiros da SpaceX e da Tesla receberam o corte imediato no mês anterior à reportagem, com reabertura parcial para alguns funcionários da Tesla.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## O que muda para você

Imagine que a sua equipe usa um modelo de IA para revisar código e que boa parte das sugestões é aceita sem nenhuma mudança. Essas respostas aceitas formam, na prática, o mesmo tipo de material que alimentou a comparação entre o Grok e o Claude: um histórico de decisões que alguém pode reaproveitar.

A escala separa o uso diário do acervo de treino. Uma resposta consultada e descartada fica no uso. Cem mil respostas guardadas, com o passo a passo de como foram resolvidas, compõem um conjunto capaz de ensinar um modelo a imitar aquele comportamento.

Para o seu trabalho, o efeito imediato é de contrato e de método. Antes de reaproveitar respostas de um fornecedor em processo interno, é preciso ler o que ele autoriza. Para melhorar instruções sem depender de material alheio, o caminho mais curto é o acervo próprio, feito das suas respostas aceitas sem alteração.

## O que fazer hoje

![As três providências: termos de serviço, caminhos de entrada e respostas aceitas.](figuras/14-o-que-fazer-hoje.png)

_As três providências: termos de serviço, caminhos de entrada e respostas aceitas._

1. Abra os termos de serviço de cada modelo de IA que sua equipe acessa e procure a cláusula sobre treinar ou aprimorar modelos com as respostas. Resultado esperado: você sabe se o reaproveitamento que já acontece na sua operação está autorizado.
2. Mapeie os caminhos de entrada numa planilha: contas corporativas, contas pessoais dos engenheiros e serviços de terceiros que devolvem resposta de modelo. Resultado esperado: você identifica por onde o acesso continua aberto depois de um bloqueio na conta da empresa.
3. Salve num arquivo só as respostas do seu modelo que você aceitou sem mudar nada. Resultado esperado: um acervo pequeno, escrito por você, com o seu jeito de resolver tarefas.
4. Na semana seguinte, use essas respostas como exemplo na hora de escrever a sua instrução. Resultado esperado: a instrução passa a apontar para o resultado que você já aceita, em vez de descrever um resultado ideal.
5. Releia o contrato de fornecimento de IA da sua empresa procurando cláusula de auditoria e de uso de dados. Resultado esperado: você sabe se um fornecedor pode exigir verificação formal do seu uso.

## O que conferir

- Boa parte dos fatos vem da reportagem do The New York Times, reproduzida pela página de mercado usada como fonte. Trate como relato aquilo que o texto atribui à apuração, como o contorno das restrições por contas pessoais e serviços de terceiros.
- Os 3% são o movimento de um pregão de quarta-feira, e os 7% partem do fechamento do dia da IPO, no verão: duas janelas de tempo diferentes, que não se somam.
- US$ 149,81 é o preço citado para aquele momento de negociação, sem função de valor justo da empresa nem de média de período.
- A meta era de um milhão de exemplos e a coleta parou em 100.000. Como a coleta foi interrompida, fica em aberto quanto dos dados reunidos chegou a virar treino.
- O contrato de capacidade computacional entre a Anthropic e a SpaceX segue sem definição, com as duas empresas numa trégua temporária. Leia qualquer reacendimento como fase em aberto.
- Direito de auditoria e medidas disciplinares aparecem como parte do acordo e do aviso interno descritos no relato. Antes de copiar a política para a sua equipe, confirme o que o seu contrato permite exigir.
- A página usada como fonte informa que ferramentas de IA auxiliaram na pesquisa e na elaboração do texto, com revisão de um editor antes da publicação, e que as opiniões são da redação que publicou. Confirme no jornal que apurou o caso antes de citar um detalhe em decisão de compra ou de contrato.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Glossário

- Destilação: Uso das respostas de um modelo de IA para treinar outro modelo, resposta por resposta.
- Token: Cada pedaço de texto que o modelo processa.
- Termos de serviço: Contrato de uso que o fornecedor impõe a quem acessa o modelo.
- Rotulagem de dados: Trabalho de preparar e avaliar exemplos para o treino.
- Capacidade computacional: Tempo de máquina potente para rodar modelos de IA.
- Raciocínio do modelo: O caminho que ele percorre até concluir a resposta.
- Direito de auditoria: Previsão contratual que permite ao fornecedor verificar como o cliente usa os seus modelos.
- Grok Bot: Assistente que recebe uma tarefa e escolhe o modelo que vai respondê-la.
- Grok Build: Ferramenta de programação da SpaceX antes chamada Cursor.
- Blackbox AI: Serviço de terceiros citado no relato como caminho usado para contornar o limite de acesso.

Fonte: <https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/>

## Para onde ir depois

- Trabalhe com o arquivo de respostas aceitas por uma semana e escreva instruções a partir dele. Compare a instrução de sexta com a de segunda: a diferença mostra o que o acervo próprio produziu.
- Reuna os contratos de acesso a IA da sua equipe num lugar só e marque a cláusula que trata de treino de modelos, para levar essa lista à próxima reunião de tecnologia.
- Faça uma comparação controlada: Ponha lado a lado a resposta do seu modelo principal e a de um segundo modelo em cinco tarefas reais e anote só a resposta que você aceitar. Você verá na prática o que a rotulagem de dados produz.
- Acompanhe o desfecho do contrato de capacidade computacional entre a Anthropic e a SpaceX e a evolução das regras do Grok Build na cobertura publicada em https://br.tradingview.com/news/invezz:64c65d4e9bc81:0/.

## Além do vídeo

- A SpaceX afirmou que poderia substituir a Anthropic por outros clientes, e a Anthropic não se comprometeu com os próprios planos.
- A página usada como fonte leva cerca de quatro minutos de leitura e organiza o caso entre ações dos Estados Unidos e estratégia, negócios e produtos.
- Os acordos citados no relato tratam de frentes diferentes: capacidade computacional alugadinha à Anthropic, acesso interno aos modelos das duas fornecedoras e regras de uso no Grok Build.
- O aperto interno e o corte de acesso acompanham uma pressão de Musk sobre as equipes de SpaceX e Tesla para melhorar os recursos do Grok.
