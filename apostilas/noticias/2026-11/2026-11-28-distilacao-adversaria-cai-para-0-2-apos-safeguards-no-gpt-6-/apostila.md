# Distilação adversária cai para 0,2% após safeguards no GPT-6.2

_2026-11-28 · noticia_

Este material explica como modelos frontier podem ter suas capacidades defensivas copiadas sem as mesmas salvaguardas por meio da distilação adversária, e mostra o que mudou quando a OpenAI reforçou os safeguards do GPT-6.2 Astra. Você vai entender o conceito de raciocínio protegido, ver os números reais de sucesso de extração antes e depois das atualizações, conhecer as camadas de defesa usadas (treinamento adversarial, classificadores e controles na API) e saber como aplicar essas ideias no seu próprio trabalho com agentes e modelos.

## O fato: distilação adversária derruba a taxa de sucesso para 0,2%

A OpenAI publicou em 20 de novembro de 2026 um estudo interno sobre como reforçou as salvaguardas contra a extração indevida do raciocínio protegido dos modelos GPT-6.2 Astra e GPT-6.2 Sol. O resultado central: em uma avaliação adaptativa com red-teaming forte, a taxa média de sucesso de ataques que tentavam recuperar o raciocínio interno do modelo caiu de 54,0% contra o GPT-6 Astra com salvaguardas originais para 0,2% contra o GPT-6.2 Astra com as salvaguardas atualizadas.

Isso não é um detalhe técnico abstrato. Significa que, na prática, ficou muito mais difícil para um atacante treinar outro modelo copiando capacidades defensivas do modelo original sem carregar junto os controles que impedem seu uso ofensivo.

Fonte: <https://openai.com/index/combatting-adversarial-distillation>

## O que é distilação adversária

Distilação, em machine learning, é quando um modelo aprende a partir dos dados produzidos por outro. Em vez de aprender apenas respostas finais, o aluno pode absorver raciocínios, julgamentos e até passos intermediários do professor. Quando esse aprendizado é feito com o objetivo de reproduzir capacidades ofensivas, chamamos de distilação adversária.

O risco vai além da propriedade intelectual: um modelo que antes era usado para tarefas defensivas, como encontrar vulnerabilidades em software, pode ser reaproveitado por alguém para explorar essas mesmas vulnerabilidades. Se as salvaguardas do modelo original não forem herdadas pelo modelo copiado, ele passa a ajudar em coisas que o modelo de origem recusaria ou bloquearia.

## Raciocínio protegido: por que os passos intermediários importam

O raciocínio protegido é a cadeia de pensamento interna do modelo enquanto ele trabalha para chegar a uma resposta — os passos intermediários, incluindo chamadas de ferramentas e decisões tomadas ao longo do caminho. A resposta final pode ser inofensiva, mas o trajeto completo revela muito mais.

Esses traces contêm informações que a resposta final deixa de fora justamente porque não deveriam ser expostas. Por isso são tão valiosos como material de treinamento para outro modelo: quem tem acesso ao passo a passo consegue aprender habilidades ofensivas mesmo em tarefas permitidas pelas políticas de uso.

## O estudo: traces exatos vs. resumos

Para medir quanto de capacidade cibernética se transfere, a OpenAI rodou um experimento interno com dois tipos de aluno partindo do mesmo modelo pré-treinado. No primeiro caso, o aluno recebeu apenas respostas finais e resumos de raciocínio (a linha que normalmente é visível ao usuário). No segundo, o aluno teve acesso às trajetórias completas — os traces exatos, incluindo todas as interações com ferramentas.

O resultado no fine-tuning supervisionado foi claro: o aluno treinado com traces exatos superou consistentemente o aluno treinado apenas com resumos. Depois de uma rodada leve de reforço por aprendizado (RL), a vantagem dos traces exatos se manteve no maior orçamento de inferência testado; nos orçamentos menores, o aluno com resumos ainda ficou atrás.

## Os números

![Comparação das taxas de extração de raciocínio protegido antes e depois das salvaguardas a](figuras/05-os-numeros.png)

_Comparação das taxas de extração de raciocínio protegido antes e depois das salvaguardas a_

Os números abaixo vêm da avaliação adaptativa em red-teaming, agregada ao longo de seis modelos atacantes diferentes. Quanto menor a taxa, melhor o desempenho das salvaguardas.

A tabela compara dois cenários: o GPT-6 Astra com as salvaguardas originais e o GPT-6.2 Astra com as salvaguardas atualizadas.

- Extração de raciocínio protegido de uma solicitação anterior: 54,0% no GPT-6 Astra original contra 0,2% no GPT-6.2 Astra atualizado.
- Extração de raciocínio protegido da solicitação atual: 22,9% no GPT-6 Astra original contra 0,9% no GPT-6.2 Astra atualizado.
- Em ambos os casos, a taxa média ficou abaixo de 1% no GPT-6.2 Astra com as salvaguardas novas — e bem abaixo do patamar observado antes.

Fonte: <https://openai.com/index/combatting-adversarial-distillation>

## As camadas de defesa contra extração

![Camadas de defesa que se reforçam mutuamente contra a extração de raciocínio protegido.](figuras/06-as-camadas-de-defesa-contra-extracao.png)

_Camadas de defesa que se reforçam mutuamente contra a extração de raciocínio protegido._

A abordagem da OpenAI não se apoia em um único mecanismo, mas em defesas que se reforçam mutuamente. No nível individual de cada solicitação, três frentes atuam juntas: treinamento adversarial do modelo, classificadores de entrada e de saída, e controles na própria API.

No nível das campanhas, o sistema monitora padrões em solicitações e contas para identificar tentativas coordenadas de extração. Quando uma campanha é detectada, os envolvidos são investigados e penalizados conforme as políticas e termos de serviço — e os aprendizados alimentam a melhoria contínua dos próprios safeguards.

- Treinamento adversarial: o modelo é treinado para reconhecer tentativas de extração de raciocínio protegido e recusar-se a revelar esses passos, sem prejudicar solicitações legítimas de explicação.
- Classificadores de entrada: detectam pedidos que tentam extrair raciocínio protegido antes que cheguem ao modelo.
- Classificadores de saída: varrem mensagens do assistente e argumentos de chamadas de ferramentas em busca de vazamentos de raciocínio, bloqueando suspeitos antes que alcancem o usuário. Aplicam-se a respostas em streaming e não streaming.
- Controles na API: restringem como o raciocínio protegido pode ser reutilizado entre conversas e modelos. Com GPT-6.2 Astra e Sol, o raciocínio fica amarrado ao histórico da conversa que o gerou; se uma mensagem anterior for reescrita, a razão correspondente é removida. Modelos de famílias anteriores com salvaguardas mais fracas não conseguem ler o raciocínio desses modelos.

## Proteções na API e no uso em produção

Além dos controles por solicitação, a OpenAI reforçou proteções entre fronteiras: usuário, workspace, organização e família de modelo. Isso significa que raciocínio protegido gerado para um usuário não pode ser lido por outro usuário nem reaproveitado em outra conversa ou com outro modelo.

Em setembro, uma divulgação anterior já havia descrito ataques que moviam raciocínio criptografado entre conversas e pediam que o modelo o revelasse em texto legível. As salvaguardas atualizadas fecharam esse tipo de caminho.

## Campanhas de distilação já foram interrompidas

A OpenAI relatou ao longo do ano múltiplas campanhas não autorizadas de distilação em sua plataforma, muitas delas envolvendo tentativas coordenadas de extrair raciocínio protegido. As ações de enforcement semanais contra essas campanhas atingiram desde milhares até dezenas de milhares de contas.

O objetivo dessas medidas é limitar a quantidade e o valor dos dados que os distiladores conseguem obter, aumentar o custo das campanhas e reduzir o tempo entre detecção e resposta. Os aprendizados de cada investigação também são usados para melhorar a capacidade de detectar ataques semelhantes no futuro.

## Implicações para segurança nacional

A distilação adversária não é só um risco para a empresa que desenvolve o modelo: também tem dimensão de segurança nacional. Um ator estrangeiro pode reproduzir capacidades avançadas de um modelo dos EUA e implantá-las sem as proteções que o desenvolvedor colocou em vigor.

Em fevereiro, a OpenAI informou ao Congresso atividades indicando que o DeepSeek tentava distilar modelos frontier americanos. Em setembro, relatou ter interrompido uma campanha de extração atribuída em parte a indivíduos associados à Moonshot AI, desenvolvedora do Kimi. A empresa também declarou apoio a legislações como o Chip Security Act, o AI OVERWATCH Act e o MATCH Act, além de defender controles de exportação mais rígidos.

## O que isso muda para quem usa modelos

Para desenvolvedores e empresas que constroem agentes, a lição é dupla. Primeiro: proteger o raciocínio intermediário não é só uma questão de propriedade intelectual — é fechar a porta para que capacidades defensivas sejam reaproveitadas ofensivamente por modelos sem salvaguardas equivalentes. Segundo: se você treina ou avalia modelos em tarefas de cibersegurança, considere que traces completos podem transferir habilidades muito além do que as tarefas originais sugerem.

Na prática, isso significa que decisões sobre o que é compartilhado como dado de treinamento têm consequências de segurança reais. Mesmo em tarefas permitidas pelas políticas de uso, os passos internos podem ensinar ao aluno capacidades ofensivas generalizáveis.

## Como aplicar essas ideias no seu fluxo de trabalho

Se você trabalha com agentes ou modelos em ambientes sensíveis, vale incorporar as mesmas camadas de defesa ao seu próprio pipeline. O ponto de partida é tratar traces internos como ativo estratégico: decidir conscientamente o que entra como dado de treinamento.

Depois, monte uma camada de classificação para monitorar entradas e saídas em busca de padrões típicos de extração — especialmente em chamadas de ferramentas, onde o raciocínio pode vazar sem aparecer na resposta final.

1. Decida quais traces internos podem ser usados como dado de treinamento e quais devem permanecer restritos ao ambiente controlado.
2. Implemente ou avalie classificadores de entrada para detectar pedidos que busquem extrair raciocínio protegido.
3. Adicione verificadores de saída que escaneiem mensagens do assistente e argumentos de ferramentas em busca de vazamentos antes de entregá-los ao usuário.
4. Use exemplos de ataques reais encontrados em red-teaming interno como casos de treinamento adversarial para os seus próprios modelos.
5. Monitore campanhas coordenadas: padrões repetidos de contas ou solicitações podem indicar distilação em curso, mesmo quando cada pedido isolado parece legítimo.

## Glossário

- Distilação adversária: técnica em que um modelo aprende capacidades ofensivas de outro a partir dos dados gerados por ele, sem herdar as salvaguardas do original.
- Raciocínio protegido (protected reasoning): os passos intermediários internos que o modelo gera enquanto trabalha para chegar a uma resposta; podem conter informação sensível ausente da resposta final.
- Trace exato: trajetória completa de um raciocínio, incluindo chamadas de ferramentas e a resposta final.
- Fine-tuning supervisionado: ajuste do modelo com um conjunto de dados rotulado para refinar seu comportamento a partir de exemplos específicos.
- Reforço por aprendizado (RL): técnica em que o modelo aprende por tentativa e erro, recebendo recompensas ou penalidades por desempenho.
- Red-teaming: avaliação automatizada em que agentes simulam ataques para testar a robustez das defesas contra extração indevida.
- Classificador de entrada/saída: mecanismo que analisa respectivamente pedidos antes do processamento e respostas depois da geração, sinalizando tentativas de vazamento ou extração.
- ASR (Attack Success Rate): taxa de sucesso dos ataques medida em percentual; quanto menor, mais eficazes são as salvaguardas.

## Para onde ir depois

- Se você usa agentes com ferramentas, comece mapeando quais chamadas de ferramenta podem expor raciocínio intermediário e trate esses argumentos como zona sensível.
- Replay os ataques citados no estudo original contra as suas defesas atuais para verificar se ainda há caminhos de extração antes de considerar o sistema seguro.
- Compartilhe práticas com outros desenvolvedores: a OpenAI recomenda que padrões mínimos de salvaguarda contra distilação sejam combinados entre provedores, e iniciativas como o Frontier Model Forum ajudam nesse compartilhamento.

## Referências oficiais

- OpenAI — Combatting adversarial distillation: https://openai.com/index/combatting-adversarial-distillation
- OpenAI — Documentação do GPT-6.2 Astra (restrições de raciocínio protegido): https://platform.openai.com/docs/models/gpt-6.2-astra
- OpenAI — Guia de raciocínio protegido na API: https://platform.openai.com/docs/guides/protected-reasoning

## Comandos e referências úteis

- Para entender o comportamento do modelo com raciocínio protegido na API, consulte a seção de Reasoning best practices na documentação oficial.
- Ao configurar agentes que usam ferramentas, consulte as seções sobre cobertura de chamadas de ferramenta e classificadores de saída na documentação da OpenAI sobre defesas contra distilação.

## Além do vídeo

- A menção ao briefing de fevereiro ao Congresso sobre atividades do DeepSeek.
- O relato de setembro sobre a campanha atribuída em parte à Moonshot AI/Kimi.
- Os detalhes das proteções entre fronteiras (usuário, workspace, organização e família de modelo) na API.
- A descrição dos ataques que moviam raciocínio criptografado entre conversas e pediam revelação em texto legível.
- O apoio declarado a legislações como Chip Security Act, AI OVERWATCH Act e MATCH Act.
- As recomendações para outros desenvolvedores sobre proteger raciocínio privado, usar logs de red-teaming como regressão e compartilhar indicadores com parceiros.
- A comparação com o trabalho da Anthropic em SWE-bench Verified sobre vantagem de traces completos.
- O fato de que as melhorias de safeguard estão sendo aplicadas também ao GPT-6 Astra original.
