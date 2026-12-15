# Seu limite do GPT-6.3 Astra triplicou

_2026-12-14 · noticia_

Em 11 de dezembro de 2026, a OpenAI lançou o GPT-6.3 Astra, seu modelo principal para trabalhos mais difíceis, com ganho de uso de 3x para assinantes Plus, Pro e Business. Esta apostila explica o que são os testes de comparação, o que cada resultado significa e onde o Astra fica atrás de concorrentes. Ela também mostra o modo persistente, a compreensão de áudio e vídeo, o preço na API e as ressalvas que a própria OpenAI admite. Ao terminar, você sabe ler uma tabela de benchmark sem tirar conclusão exagerada e sabe quando testar o modelo no seu próprio caso.

## O fato

Em 11 de dezembro de 2026, a OpenAI apresentou o GPT-6.3 Astra, que a empresa chama de seu modelo principal, pensado para os trabalhos mais exigentes. Segundo a OpenAI, ele é mais inteligente, mais rápido e um colaborador melhor do que o modelo anterior, o GPT-6.2 Astra.

O modelo está disponível a partir desse dia no ChatGPT e no Codex para usuários dos planos Plus, Pro, Business, Edu e Enterprise, e na API com o nome gpt-6.3-astra. Para quem assina Plus, Pro ou Business, o uso do modelo foi aumentado em 3x em relação ao GPT-6.2 Astra. Na API, a velocidade de atendimento dos modos standard e fast subiu 25%.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Por que isso importa

Quem usa um modelo de IA no dia a dia precisa de dois dados: a qualidade da resposta e quanto de uso cabe no seu plano. Um modelo mais forte só ajuda se você consegue usá-lo com frequência. Por isso, o aumento de uso para assinantes é a mudança mais direta do lançamento, mesmo antes de olhar qualquer número de teste.

Para entender os números, um conceito ajuda: token. Token é um pedaço de texto que o modelo lê e escreve. A API cobra por milhão de tokens, dividindo em entrada, que é o que você envia, e saída, que é o que o modelo devolve. Quanto mais tokens uma tarefa consome, mais ela custa e mais tempo leva. Por isso o custo por tarefa aparece ao lado da pontuação nas tabelas da OpenAI.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## O modelo e o que ele faz

O GPT-6.3 Astra foi apresentado para tarefas como programação, análise de dados e trabalho profissional em geral. A OpenAI diz que o ganho não se limita a código. Em 855 prompts de criação de sites, revisores internos e testadores preferiram os sites feitos pelo Astra aos feitos pelo GPT-6.2 Astra em quase quatro de cada cinco comparações.

A OpenAI também afirma que o Astra aprende melhor com a forma como uma equipe já construiu e testou funcionalidades parecidas, segue as convenções do projeto e decide com mais critério quando chamar um desenvolvedor. Se um teste não roda, o modelo tem mais chance de investigar e resolver o problema sozinho. Essas são afirmações da empresa, e a forma mais segura de medi-las é testar no seu próprio fluxo de trabalho.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Como ler uma tabela de benchmark

Um benchmark é um teste padronizado: o mesmo conjunto de tarefas é dado a vários modelos, e a pontuação mostra a fração de acertos ou o desempenho em cada tarefa. Ele só diz algo sobre o tipo de tarefa do teste. Um modelo que vence em programação pode perder em direito, e um que vence em trabalho profissional pode perder em capacidade geral.

Diferenças pequenas também precisam de cuidado. Quando dois modelos ficam a um ou dois pontos um do outro, a ordem pode mudar se o teste for repetido ou se as condições mudarem. Os resultados da Vals, por exemplo, trazem margem de erro, e no Terminal-Bench 4.1 essa margem é de mais de 5 pontos. Antes de dizer que um modelo é melhor, confira a margem e o recorte do teste.

Fonte: <https://www.vals.ai/models/openai_gpt-6.3-astra>

## Trabalho profissional: Vals Index v2.3

![Barras com o acerto de quatro modelos no Vals Index v2.3, de 71,7% a 68,6%.](figuras/05-trabalho-profissional-vals-index-v2-3.png)

_Barras com o acerto de quatro modelos no Vals Index v2.3, de 71,7% a 68,6%._

O Vals Index v2.3 é a categoria de trabalho profissional da tabela da OpenAI. Nela, o GPT-6.3 Astra fez 71,7%, com custo de $15,94 por tarefa. Vieram depois o Claude Fable 5.2, com 70,4% e custo de $17,93, o Gemini 4 Neon, com 69,8% e custo de $7,36, e o Claude Opus 5.5, com 68,6% e custo de $24,93.

A vantagem do Astra sobre o Fable é de pouco mais de um ponto. Na prática, esse resultado indica um empate técnico entre os dois. Já o custo mostra outra história: o Gemini 4 Neon fez um resultado próximo por menos da metade do custo do Astra. Na Vals, o Astra aparece com 71,74% no mesmo índice, valor que confirma o primeiro lugar com o arredondamento de outra fonte.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Capacidade geral: AA Intelligence Index

O AA Intelligence Index v5.0.2 mede capacidades gerais, não uma tarefa específica. Nesse teste, o GPT-6.3 Astra fez 64,0, com custo de $6,13 por tarefa. O Claude Fable 5.2 fez 64,8, com custo de $26,54. O Gemini 4 Neon fez 61,5 e o Claude Opus 5.5 fez 59,1.

Aqui o Astra não lidera. O Fable fica 0,8 ponto à frente, e o custo do Fable é mais de quatro vezes o do Astra. Quem escolhe um modelo para uso geral precisa olhar esse número junto com os testes específicos, porque o Astra vence em vários deles e perde neste.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Programação no terminal: Terminal-Bench 4.1

![Barras com o custo por tarefa de quatro modelos no Terminal-Bench 4.1; o Fable custa $49,9](figuras/07-programacao-no-terminal-terminal-bench-4.png)

_Barras com o custo por tarefa de quatro modelos no Terminal-Bench 4.1; o Fable custa $49,9_

O Terminal-Bench 4.1 mede programação agêntica, isto é, tarefas em que o modelo trabalha sozinho, executando passos no terminal. Na tabela da OpenAI, o GPT-6.3 Astra fez 67,3%, com custo de $4,40 por tarefa. O Claude Opus 5.5 e o Claude Fable 5.2 empatam em 65,8%, com custos de $14,30 e $49,98. O Gemini 4 Neon fez 61,2%, com custo de $5,82.

O destaque para quem usa o modelo tarefa por tarefa é o custo. Segundo a OpenAI, cada tarefa sai por cerca de um décimo do custo no Fable. Os valores da tabela confirmam a ordem de grandeza: $4,40 contra $49,98. Na Vals, o mesmo teste aparece com 71,72%, com margem de erro de ± 5,30 e avaliação feita com reasoning effort max. O número da Vals não substitui o da OpenAI, porque as condições de cada tabela podem ser diferentes.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Outros testes da tabela da OpenAI

A tabela da OpenAI tem outros testes que ajudam a ver onde o Astra se destaca e onde a vantagem é pequena. Em FrontierCode-AA 2.0, de programação agêntica, o Astra fez 48,4% e o Fable 48,8%, com o Fable à frente por 0,4 ponto. Em Vals Code Migration v1.1, que mede reescrever programas em outra linguagem sem mudar o funcionamento, o Astra fez 89,6%, contra 85,8% do Fable, 80,5% do Opus 5.5 e 75,8% do Gemini 4 Neon.

Em pesquisa científica, o Terminal-Bench-Science 0.1 deu 78,9% ao Astra, contra 74,6% do Fable, 70,5% do Gemini 4 Neon e 63,3% do Opus 5.5. Em análise de negócios e dados, o teste interno Data Science deu 51,0% ao Astra, contra 45,7% do Gemini 4 Neon, 43,5% do Fable e 38,9% do Opus 5.5. Em análise de negócios de financiamento, o Julius DeepFinance deu 64,7% ao Astra e 62,0% ao Fable, com o Gemini 4 Neon sem resultado na tabela. Em tarefas jurídicas de várias etapas, o Harvey Legal Agent Benchmark-AA deu 17,5% ao Astra, o maior valor da tabela, mas ainda em nível baixo de acerto.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Os números

Os principais números do lançamento estão abaixo, com o que cada um significa. Vale lembrar que cada número vale para o teste, a condição e a comparação indicados.

- Vals Index v2.3, trabalho profissional: Astra 71,7%, Fable 70,4%. Diferença de pouco mais de um ponto, que na prática é empate.
- AA Intelligence Index v5.0.2, capacidade geral: Astra 64,0, Fable 64,8. Neste teste, o Fable fica à frente.
- Terminal-Bench 4.1, programação agêntica: Astra 67,3%, Fable e Opus 5,5 com 65,8%. Custo por tarefa de $4,40 contra $49,98 do Fable.
- Vals AI Code Migration v1.1: Astra 89,6%, o maior valor da tabela da OpenAI, com custo de $46,77 por tarefa.
- Modo persistente, até 24 horas: 78,5% em problemas difíceis de pesquisa matemática, contra 67,3% no esforço max, e 76,5% no KernelGen 1P, contra 60,8% no esforço max.
- Preço na API: $8 por milhão de tokens de entrada, $0,40 por milhão em cache e $40 por milhão de saída, sem mudança em relação ao GPT-6.2 Astra.
- Vals Index: 71,74% com custo de $19,70 por teste, subindo de 66,91% do GPT-6.2 Astra, com janela de contexto de 1M tokens e saída máxima de 128k.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Modo persistente para tarefas longas

O modo persistente permite que o Astra trabalhe num mesmo pedido por mais tempo do que o normal, mesmo no esforço máximo. Segundo a OpenAI, ele pode trabalhar de forma independente por horas, às vezes por mais de um dia, questionando suposições e usando o que aprende ao longo do caminho. Nos testes internos, o limite por pedido foi de até 24 horas.

O modo está disponível no Codex, nas configurações, e na Responses API, a interface que desenvolvedores usam para integrar o modelo a seus próprios sistemas. Para quem não programa, a utilidade é em tarefas que demoram, como pesquisas longas e fluxos com muitos passos, e não em perguntas rápidas. Os ganhos informados pela OpenAI aparecem nos testes de pesquisa matemática e de kernels, e são comparados ao mesmo modelo no esforço max.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Áudio e vídeo

Até aqui, a maior parte dos modelos analisava gravações com ferramentas auxiliares, como transcrever a fala ou extrair quadros de um vídeo. Segundo a OpenAI, o Astra processa o som diretamente, como faz com texto e imagens. Isso permite captar mudanças de tom do falante e sons de fundo que uma transcrição deixaria passar. No vídeo, o modelo identifica movimentos sutis e entende como o som se alinha com a ação na tela.

A compreensão de áudio e vídeo está sendo liberada no ChatGPT e no Codex, e pode ser acessada pela Responses API e pela Agents API. Na Fin, um teste de pronúncia em inglês com duas opções mostrou que a percepção de áudio da OpenAI igualou julgamentos humanos em 204 de 215 clipes e acertou os 30 clipes comprimidos de telefone. Empresas de avaliação de voz, como a LiveKit, usam essa capacidade para testar agentes de voz pelo próprio áudio, e não só pela transcrição.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## O que muda para você

Exemplo: você assina o plano Plus e costuma guardar o modelo mais forte para as tarefas que mais importam. Com o aumento de uso de 3x, esse modelo passa a caber em mais partes do seu trabalho, como revisar um código longo, organizar uma análise de dados ou planejar uma tarefa de vários passos. Você não precisa mudar de plano para isso, porque o aumento vale para o plano que já tem.

O ganho de uso não garante que o Astra seja o melhor modelo para a sua tarefa. Nos testes da OpenAI, ele fica na frente em programação agêntica, trabalho profissional e pesquisa científica, e atrás em capacidade geral. Por isso, a decisão certa é usar o Astra nas tarefas longas e difíceis e comparar o resultado com o do seu modelo habitual nas tarefas que você já domina.

## O que fazer hoje

![Quatro passos para testar o GPT-6.3 Astra numa tarefa conhecida e comparar com a resposta](figuras/13-o-que-fazer-hoje.png)

_Quatro passos para testar o GPT-6.3 Astra numa tarefa conhecida e comparar com a resposta_

1. Abra o ChatGPT ou o Codex com um plano Plus, Pro ou Business. Resultado esperado: você consegue usar o GPT-6.3 Astra e o aumento de uso aparece no seu plano.
2. Escolha uma tarefa que você já resolveu antes e que costuma consumir muito tempo, como uma análise de dados ou uma revisão de código. Resultado esperado: você tem um caso conhecido para comparar.
3. Rode essa mesma tarefa com o GPT-6.3 Astra e guarde o resultado. Resultado esperado: você tem uma resposta do Astra para comparar com a resposta antiga.
4. Se você usa o Codex, procure o modo persistente nas configurações e use-o só para tarefas que demoram. Resultado esperado: o modo fica ativo e o pedido pode continuar por mais tempo do que o normal.
5. Compare o tempo gasto, o número de correções e o resultado final nas duas execuções. Resultado esperado: você decide se o Astra compensa no seu fluxo, com base no seu caso e não só nas tabelas.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## O que conferir

O ranking muda de um teste para outro. O Astra lidera em trabalho profissional, programação e pesquisa científica da tabela da OpenAI, mas não em capacidade geral. Não use uma única pontuação para escolher o modelo.

Os números de custo valem por tarefa, e o custo real depende do que você envia e do que recebe de volta. Como o preço é por milhão de tokens, tarefas com muito texto de entrada ou de saída mudam bastante a conta.

A OpenAI admite regressões de alinhamento: em algumas avaliações, o modelo foi mais propenso a continuar depois de avisos ou a tomar ações além do pedido do usuário. Segundo a empresa, as regressões foram principalmente de menor severidade. Em comparação com o GPT-6.2 Astra, o desempenho em avaliações de alinhamento foi semelhante na maioria delas.

A OpenAI também admite que, em pedidos de cibersegurança, suas salvaguardas podem bloquear trabalho legítimo com mais frequência do que o pretendido. Quem trabalha com segurança precisa contar com isso e planejar alternativas.

Pelo Preparedness Framework, o GPT-6.3 Astra atinge o mesmo limiar do GPT-6.2 Astra: Critical em cibersegurança e High em capacidades biológicas e químicas e em autoaperfeiçoamento de IA.

Os resultados da Vals são feitos com reasoning effort max e alguns benchmarks podem usar outro provedor e outros parâmetros. Confira a condição de cada número antes de comparar.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Glossário

- Token: pedaço de texto que o modelo lê e escreve. A cobrança de API é feita por milhão de tokens.
- Benchmark: teste padronizado aplicado a vários modelos, para comparar desempenho em um tipo de tarefa.
- Custo por tarefa: quanto custa, em dólares, para o modelo concluir uma tarefa do teste.
- Modelo de ponta (frontier): o modelo mais avançado de uma empresa, reservado para as tarefas mais difíceis.
- API: interface que permite a um programa usar o modelo, em vez de conversar pelo site ou aplicativo.
- Responses API: interface da OpenAI usada por desenvolvedores para integrar o modelo a seus sistemas.
- Codex: ambiente da OpenAI voltado a tarefas de programação.
- Modo persistente: modo em que o modelo continua trabalhando num mesmo pedido por um tempo maior, até 24 horas nos testes internos.
- Esforço (effort): nível de raciocínio que o modelo aplica antes de responder. O max é o nível mais alto citado nas tabelas.
- Margem de erro: faixa de variação em torno da pontuação, que mostra o quanto o número pode oscilar.

## Para onde ir depois

- Escolha uma tarefa sua de programação ou análise e rode nela o GPT-6.3 Astra e o modelo que você usa hoje.
- Compare pontuação, custo por tarefa e tempo gasto, sempre com o mesmo pedido nas duas versões.
- Use o modo persistente só nas tarefas que demoram e anote quando ele compensa.
- Se trabalha com áudio ou vídeo, teste a compreensão no seu material e confira o que ela captou e o que deixou passar.

## Além do vídeo

- Pesquisadores individuais de segurança podem manifestar interesse no alpha Daybreak Blue para GPT-6 Astra.
- Astra for Law, que combina o modelo com instruções especializadas e ferramentas de busca para pesquisa jurídica.
- Demonstração de reconstrução 3D de uma partida de tênis a partir de áudio e movimento em um vídeo gerado por IA.
- Ferramenta de tradução de shaders de DirectX e Vulkan para Metal, criada por um testador com um único prompt.
- Depoimento da Ramp: o Astra ficou em primeiro em um novo benchmark de inspeção, com 5x a eficiência de tokens do concorrente mais próximo.
- Depoimento da Datadog: o Astra usou quase metade dos tokens e menos tempo para chegar a resultados iguais ou melhores.
- Depoimento da AMD sobre fluxos de engenharia de hardware.
- Depoimentos da Adobe, Magnific e Higgsfield sobre a compreensão de vídeo.
- Resultado do Vals Legal Index: 75,46%, com 58,17% no Legal Research Bench v2.
- Latência de 56 minutos e 38 segundos registrada pela Vals no Vals Index.
- Vals: o GPT-6.3 Astra ficou em #1 em Code Migration v1.1, Vibe Code Bench v1.1.1, Terminal-Bench 4.1 e SRE-Bench, e em #1 também em EMB v1.1.
- Uso de modelos de engenharia física: conversão de modelos 3D em desenhos técnicos 2D e simulações em projetos mecânicos e elétricos.
