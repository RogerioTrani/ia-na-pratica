# GLM 5.2 roda no seu PC com a internet caída

_2027-01-01 · reportagem_

Esta apostila percorre os anúncios da OpenAI em dezembro de 2026 e faz a conta de rodar um modelo aberto no próprio computador. Você vai entender o que a licença MIT do GLM 5.2 permite, quais ferramentas de execução local a página oficial do modelo lista e o que cada número da ficha técnica quer dizer. Do outro lado, aparece a leitura das etiquetas da OpenAI, do GPT-6.3 Astra no financeiro ao GPT-6.2 Cyber na correção de falhas, com os números que a empresa publicou e as condições em que eles valem. A apostila explica também a diferença entre RAM e disco, o peso dos R$ 50.000 de hardware e o custo de token na nuvem. Você sai sabendo escolher uma tarefa da sua semana para testar no PC, comparar com a assinatura que já paga e montar a checklist de processo antes de aprovar um sistema novo.

## O contexto: um modelo aberto na sua máquina e uma lista nova na nuvem

Dezembro de 2026 teve dois movimentos paralelos no noticiário de IA. O primeiro veio de fora das grandes empresas americanas: pesos abertos que qualquer pessoa baixa e executa sem conexão, caso do GLM 5.2, publicado pela zai-org no Hugging Face sob licença MIT.

Os dois caminhos respondem à mesma pergunta de quem trabalha com IA: quanto custa fazer a tarefa e quem controla a máquina que a faz. Um modelo local elimina assinatura e dependência de internet, mas exige hardware que, num modelo grande, passa de R$ 50.000. A nuvem entrega modelo novo toda semana e cobra pelo texto que o modelo lê e escreve.

Comece pela conta da máquina, passe pelas etiquetas da página da OpenAI e termine em passos objetivos: qual tarefa você move para o PC, qual fica na assinatura e o que entra na checklist antes de aprovar um sistema novo na sua empresa.

Fonte: <https://openai.com/>

## Modelo aberto: o GLM 5.2 na página pública do Hugging Face

Modelo de código aberto quer dizer uma coisa concreta: o arquivo do modelo é público. No caso do GLM 5.2, a página pública fica em huggingface.co/zai-org/GLM-5.2, aberta para download. Você baixa os pesos, instala numa máquina sua e usa sem conexão e sem assinatura, com os dados da conversa ficando no seu disco em vez de sair para um servidor de terceiros.

A ficha descreve essa postura como Pure Open: licença MIT, sem restrição regional. Na prática, a licença MIT é o tipo mais permissivo de contrato de uso de software: autoriza uso, modificação e redistribuição, inclusive comercial, com poucas obrigações. E o ponto regional importa porque um modelo em nuvem pode ser retirado do ar para você, e há regra do governo dos Estados Unidos sobre o que você pode usar.

Servir um modelo local significa carregar esses pesos num runtime que recebe suas mensagens e devolve texto.

Antes de instalar qualquer coisa, vale comparar as opções de execução local e ver qual combina com o seu uso.

- SGLang: versão mínima a confirmar na documentação da própria ferramenta.
- Servir o modelo localmente é o passo que vem antes de qualquer instalação.
- Transformers: versão mínima a confirmar na documentação própria da biblioteca.
- Depois disso, vale conferir quanto cada opção de execução pesa na sua máquina.
- Unsloth: versão mínima a confirmar no guia da própria ferramenta.
- Fora do x86: A página também cita execução na plataforma Ascend NPU com vLLM-Ascend, xLLM e SGLang.

Fonte: <https://huggingface.co/zai-org/GLM-5.2>

## Os números da ficha do GLM 5.2

Todos os valores abaixo vêm da ficha técnica publicada pela zai-org, nas condições que a própria ficha descreve, e com o GLM 5.2 comparado a modelos concorrentes no mesmo quadro. Número de benchmark não é nota de qualidade geral: ele mede um teste específico, com parâmetros de amostragem e limite de tokens definidos por quem rodou. Para comparar com o seu caso, o que interessa é a distância entre o seu resultado e o do modelo que você usa hoje.

Na comparação que o canal fez, o GLM 5.2 saiu na frente do Llama 4 em vários casos. Na série oficial da Meta, os modelos públicos são o Llama 4 Scout e o Llama 4 Maverick, publicados no Hugging Face.

- Contexto: A ficha anuncia 1 milhão de tokens de contexto sólido, pensado para tarefas longas. O número diz quanto texto cabe numa sessão, e não quão boa é a resposta.
- Tamanho: 753 bilhões de parâmetros, em safetensors e tipos BF16 e F32. É esse volume que precisa caber na memória da sua máquina.
- Arquitetura: O IndexShare reusa o mesmo indexador a cada quatro camadas de atenção esparsa, com 2,9 vezes menos FLOPs por token num contexto de 1 milhão; a camada MTP ajustada aumenta o comprimento de aceitação em até 20% na decodificação especulativa.
- Adoção: 880.087 downloads no último mês, com 149 quantizações e 25 finetunes derivados listados na página.
- Raciocínio: HLE 40,5 contra 49,8 do Claude Opus 4.8 e 41,4 do GPT-5.5; com ferramentas, o GLM 5.2 sobe para 54,7. Os resultados marcados com asterisco na ficha vêm do conjunto completo de perguntas, e o padrão divulgado é o subconjunto de texto.
- Matemática: AIME 2026 em 99,2, HMMT Nov. 2025 em 94,4, HMMT Feb. 2026 em 92,5 e IMOAnswerBench em 91,0; GPQA-Diamond em 91,2.
- Código: SWE-bench Pro 62,1 contra 69,2 do Claude Opus 4.8 e 58,6 do GPT-5.5; ProgramBench 63,7 contra 71,9 do Claude Opus 4.8; Terminal Bench 2.1 no Terminus-2 em 81,0 contra 85 e 84.
- Tarefas longas e agentes: FrontierSWE (Dominance) 74,4 contra 75,1 do Claude Opus 4.8; MCP-Atlas (Public Set) 76,8 contra 77,8; SWE-Marathon 13,0 contra 26,0; DeepSWE 46,2 contra 58.

Fonte: <https://huggingface.co/zai-org/GLM-5.2>

## A conta da máquina: RAM, disco e os R$ 50.000

![O que a RAM faz e o que o disco faz: não é o espaço livre que faz o modelo rodar bem.](figuras/04-a-conta-da-maquina-ram-disco-e-os-r-50-0.png)

_O que a RAM faz e o que o disco faz: não é o espaço livre que faz o modelo rodar bem._

O ponto que pesa numa instalação local é a memória RAM, a memória de curto prazo do computador, que determina quantas tarefas rodam ao mesmo tempo. Disco é outra coisa: ele guarda arquivos. Muita gente fala que o computador tem 500 GB de memória querendo dizer espaço de arquivo, e essa confusão encarece a decisão, porque não é o espaço livre que faz o modelo rodar bem.

Baixar o modelo no HD não resolve, porque falta poder de processamento para usar o que foi baixado. O vínculo com o GLM 5.2 é direto: são 753 bilhões de parâmetros em BF16, volume que precisa caber em memória para o modelo responder. A conta para rodar um modelo grande desse porte na sua máquina passa de R$ 50.000 em hardware. É um valor de compra de equipamento, comparável a uma frota de assinaturas mensais por muitos anos, e não a um resultado de qualidade.

O lado da nuvem também tem custo, e ele aparece em outra unidade. Token é cada pedaço de texto que o modelo lê ou escreve, e o preço incide sobre os tokens consumidos. Houve empresa que pagou mais por tokens do que teria gasto para fazer exatamente o mesmo trabalho com pessoas, e há quem esgote a janela de tokens em poucos minutos sem concluir nada. A janela é o limite de contexto da conversa: quando enche, o modelo para de ver o que foi dito antes.

É por isso que a assinatura de 20 ou 200 dólares na OpenAI, na Anthropic e no Google continua fazendo sentido para muita gente. O critério que separa os dois caminhos é o que você precisa guardar, mais do que o preço de tabela: o modelo local traz independência de conexão, dados na sua máquina e proteção contra um modelo de nuvem que pode ser banido ou limitado por regra do governo dos Estados Unidos.

Exemplo: Imagine uma tarefa que roda todo dia com documentos internos que não podem sair da empresa. Nessa hipótese, o hardware caro compete com a assinatura; se a tarefa é eventual e o conteúdo não é sensível, a assinatura ganha a discussão.

Fonte: <https://huggingface.co/zai-org/GLM-5.2>

## Voyager, Skydive e as etiquetas da página da OpenAI

O OpenAI Voyager aparece na página da empresa com a etiqueta Lançamento, datado de 21 de dezembro de 2026. O Skydive aparece como Produto, com 14 de dezembro de 2026. As duas datas e as duas categorias são o que a página declara.

As etiquetas separam lançamento, produto, ciência, empresa, pesquisa e segurança e alinhamento. A etiqueta diz o que já é produto disponível no ChatGPT e o que é texto de estudo, e essa distinção economiza reunião: um item rotulado como pesquisa ainda não é aquilo que você coloca em produção.

Leia a etiqueta antes de anotar a data. O GPT-6.3 Astra aparece como Produto, com 11 de dezembro, e o ChatGPT para serviços financeiros também aparece como Produto, com 22 de dezembro; nos dois casos, a categoria indica item disponível no ChatGPT. Já A Sonnet for Another Machine, de 23 de dezembro, vem na faixa Segurança e alinhamento, que é documento de processo.

Fonte: <https://openai.com/>

## GPT-6.3 Astra no ChatGPT para serviços financeiros

O GPT-6.3 Astra aparece na página da OpenAI como produto, com data de 11 de dezembro de 2026. Em 22 de dezembro, a empresa ampliou o ChatGPT para serviços financeiros, também como produto, e anunciou a ampliação na sua página de serviços financeiros.

A resposta sobre o que move o desempenho de uma empresa vem com citação às divulgações financeiras originais. Com o GPT-6.3 Astra, a análise separa quanto do crescimento veio de aquisição e quanto veio do negócio subjacente, conectando informações entre documentos financeiros. A OpenAI avalia o modelo em 56 tarefas internas de investment banking: nota média de 50,9%, contra 46,8% do Claude Fable 5.2, com custo por tarefa cerca de 70% menor. Cada modelo recebeu toda a informação necessária, o que isola raciocínio e julgamento em vez de acesso a dados. O recorte é de avaliação interna da empresa, e não de um teste independente.

A busca também mudou. A OpenAI construiu um índice financeiro sobre a mesma infraestrutura da busca web do ChatGPT e fez o modelo processar e resumir documentos antes de você pesquisar, para achar detalhes enterrados em filings longos e notas de rodapé. No anúncio, a empresa cita o caso de um relatório anual que mostra US$ 800 milhões de dívida vencendo no ano seguinte enquanto uma nota de trimestre posterior revela que US$ 500 milhões foram refinanciados com prazo estendido em cinco anos. Medido nos benchmarks externos FrontierFinance e Finance Agent v2.1, da Vals AI, o GPT-6.3 Astra pontuou mais alto com o índice novo em todos os cinco níveis de esforço de raciocínio testados.

- Company Screeners: Monta uma lista de empresas que atendem aos seus critérios. O exemplo da OpenAI é filtrar software de capital aberto com crescimento anual de receita acima de 10% e margem operacional positiva, e depois perguntar o que explica esse crescimento, com citação nas divulgações.
- Email with ChatGPT: O banker encaminha o term sheet original e o revisado e recebe comparação lado a lado na própria caixa de entrada, com destaque de mudanças em juros, taxas e limites de endividamento.
- Complementos atualizados de Excel, Word e PowerPoint: histórico compartilhado do ChatGPT, skills, plugins, memória de conta e sugestões inteligentes de prompt, permitindo pesquisar a empresa no ChatGPT e continuar no Excel ou montar a apresentação no PowerPoint com os modelos do escritório.
- Earnings Calls & Live Events: o pesquisador pula de uma linha da transcrição do resultado para o momento correspondente da gravação e confere se a empresa confirmou uma nova data de embarque ou apenas deu estimativa.
- Dados embutidos: Estimativas de consenso da LSEG I/B/E/S e dados de empresas privadas da Grata Intelligence, ao lado de Daloopa, PitchBook Data Essential Feed, LSEG News, Quartr, Crunchbase, Nasdaq, FMP e Fiscal.ai.
- Conexões: O diretório do ChatGPT tem mais de 10.000 plugins, e a empresa trabalha com S&P Global, MSCI e Moody's para uso dos dados já cobertos pelas assinaturas do escritório; a integração com Datasite abre documentos de diligência via MCP, mantendo as permissões dentro do Datasite.
- Controles de empresa: Administradores definem quais apps e fontes de dados cada função acessa, publicam modelos aprovados para Excel e PowerPoint e separam workspaces para manter barreiras de informação entre equipes.
- Entrada: Disponível para instituições financeiras, incluindo bancos, gestoras e casas de investimento. Clientes do ChatGPT Enterprise pedem acesso pelo account team e novos clientes falam com vendas.

Fonte: <https://openai.com/index/chatgpt-financial-services-updates/>

## GPT-6.2 Cyber, do exploit ao patch testado, e o Daybreak

O GPT-6.2 Cyber é produto lançado em 21 de dezembro de 2026 para achar exploits. Ele escreve a correção e testa o conserto antes do lançamento. Esse teste é o red teaming: alguém ataca o sistema para ver se a correção segura. O trabalho corre junto com os mantenedores dos projetos, para a falha fechar no dia em que aparece, e a defesa recomendada é usar o modelo de fronteira, o mais avançado disponível.

Aqui o modelo aparece dentro do fluxo de correção, e não só na descoberta. Nos casos descritos pela OpenAI, o modelo achou vulnerabilidades em software compilado e firmware, aplicou patch direto no binário e testou o conserto em dispositivos físicos ou em emuladores que ele mesmo montou. A expressão usada pela empresa para isso é scan what you ship: analisar o produto exatamente como ele é distribuído, incluindo bibliotecas de terceiros e firmware proprietário, porque um atacante começa a analisar uma atualização no momento em que ela fica pública.

Antes de fechar um release de segurança, a orientação da OpenAI é fazer três perguntas ao modelo: o patch barraria o ataque original, um atacante conseguiria contorná-lo e o que a atualização revela sobre sistemas que seguem sem correção.

- ExploitBench Plus: Execução arbitrária de código em 82,7% dos casos, contra 63,5% do Gemini Titanium e 36,5% do Mythos 5.2, usando mais de 5 vezes menos tokens de saída que o Gemini Titanium. O teste verifica o uso de uma vulnerabilidade conhecida para executar código no renderizador do Chrome.
- ExploitGym e Binary ExploitBench: O GPT-6.2 Cyber e o GPT-6.3 Astra desenvolveram exploits funcionais em mais de 75% das tentativas no ExploitGym e acima de 90% no Binary ExploitBench; no DeepBinary, cada um encontrou vulnerabilidades de kernel do Windows avaliadas em mais de US$ 1 milhão em bounties estimados.
- RemoteExploitBench: No esforço máximo de raciocínio, o GPT-6.2 Cyber completou 100% das tarefas e o GPT-6.3 Astra, 0%. O GPT-6.2 Cyber foi desenhado para apoiar teste ofensivo autorizado que o GPT-6.3 Astra normalmente recusa.
- Resistência a proteção: No ExploitGym com ASLR e canary de pilha habilitados, a taxa de sucesso caiu de 78,3% para 75,4%, perda de 2,9 pontos percentuais, contra 13,7 pontos de queda do GPT-6 Cyber.
- Casos reais citados: Seis vulnerabilidades encadeadas entre kernel e userspace num aparelho proprietário de segurança de rede, com acesso root remoto sem credenciais; um bypass de autenticação num firewall exposto à internet identificado em cerca de duas horas; e um patch de firmware de roteador aplicado diretamente no binário.
- Daybreak Red: O GPT-6.2 Cyber está disponível para clientes selecionados, inclusive pela Amazon Bedrock, e todos os clientes do Daybreak Red receberam acesso ao GPT-6.3 Astra com menos recusas, mantidas as restrições em certas tarefas ofensivas.
- Daybreak Blue: A OpenAI convidou um conjunto maior de pessoas e empresas a testar o GPT-6 Astra e o GPT-6.1 Sol com menos recusas, enquanto prepara a ampliação de acesso aos modelos críticos para cibersegurança.
- Guardas: A empresa informa ter apertado a segurança de conta, melhorado o monitoramento de uso indevido e adicionado controles que bloqueiam atividade de risco mesmo para usuários aprovados.

Fonte: <https://openai.com/index/introducing-gpt-6-2-cyber/>

## GPT-Live-1.2 e a conversa com vídeo em tempo real

![Full-duplex: a conversa corre contínua, com imagem, em vez de esperar a vez.](figuras/08-gpt-live-1-2-e-a-conversa-com-video-em-t.png)

_Full-duplex: a conversa corre contínua, com imagem, em vez de esperar a vez._

O GPT-Live-1.2 é lançamento apresentado em 18 de dezembro de 2026 com vídeo full-duplex. Full-duplex quer dizer que os dois lados falam e escutam ao mesmo tempo, então a conversa não espera a vez, como acontece no esquema turno por turno.

Dá para interromper no meio da resposta e o modelo continua recebendo o que você diz, como numa chamada de vídeo. O formato muda: a conversa corre contínua, com imagem, em vez de esperar um bloco completo de entrada para devolver um bloco completo de saída.

Para quem projeta produto, a mudança é estrutural. Um fluxo turno por turno permite tratar cada mensagem como unidade independente; numa conversa contínua, a aplicação precisa lidar com fala sobreposta e com informação visual que chega o tempo todo, e isso afeta o desenho do que a IA escuta enquanto responde.

Fonte: <https://openai.com/>

## Safety cases: o documento que vem antes do modelo

Em 22 de dezembro de 2026, a OpenAI atualizou a sua abordagem de safety cases. Safety case é o documento em que a equipe reúne as razões para tratar um risco como controlado. Ele vem antes de o modelo sair, o que inverte a lógica do teste depois do lançamento: a argumentação sobre o risco é parte da preparação, e não resposta a um incidente.

No dia 23 de dezembro aparece A Sonnet for Another Machine, o item mais recente da lista de segurança e alinhamento na página da empresa, rotulado como Segurança e alinhamento.

Para quem opera IA em empresa, o item é de processo: entra na checklist antes de aprovar um sistema novo. Na prática, isso significa pedir o documento que sustenta o controle do risco, ver quais cenários ele cobre e conferir se o seu caso de uso aparece ali.

Fonte: <https://openai.com/>

## Hebbia, Qodo e a gestora: os números de cliente

A Hebbia chega à resposta certa com 40% menos etapas usando o GPT-6.3, caso publicado em 21 de dezembro de 2026. A Qodo revisa código 1,5x mais rápido usando 50% menos tokens, caso de 18 de dezembro. No mesmo dia aparece o texto sobre uma pequena gestora que trabalha com o ChatGPT e o Codex, a ferramenta da OpenAI para tocar código, e com os dots.

Os dois números medem coisas diferentes, e misturá-los é o erro mais comum nessa leitura. O caso Hebbia corta passos na busca até a resposta; o caso Qodo corta texto enviado e recebido pelo modelo, que é a unidade de cobrança na nuvem. Na rotina de produto, o primeiro vira tempo devolvido à equipe e o segundo vira custo menor por tarefa.

São casos publicados pela própria fornecedora, com o recorte declarado no título: menos etapas no GPT-6.3, no primeiro caso, e velocidade e tokens na revisão de código, no segundo. Isso não transforma os números em medição do seu processo, e a comparação que vale é a que você roda na sua fila de tarefas.

Fonte: <https://openai.com/pt-BR/>

## Ciência, pesquisa e histórias de uso na lista de dezembro

Na física, o GPT-Ada aparece em 21 de dezembro de 2026, na categoria Ciência, ajudando pesquisadores a avançar problemas que estavam parados há décadas. Quem trabalha com dados científicos vê a IA entrar na etapa de descoberta, e não só na redação.

A lista de pesquisa do período traz itens com naturezas diferentes, e vale separar benchmark de resultado. MedChemBench, de 20 de novembro, testa modelos de IA em química medicinal, ou seja, é um instrumento de medição. Reconstrução de estruturas moleculares com IA, de 10 de dezembro, é resultado de pesquisa.

- GPT-Ada helps physicists make progress on decades-old problems: Ciência, 21 de dezembro de 2026.
- Reconstructing molecular structures with AI: Pesquisa, 10 de dezembro de 2026.
- MedChemBench: Benchmarking AI for medicinal chemistry: Pesquisa, 20 de novembro de 2026.
- Animating worlds: Pesquisa, 23 de dezembro de 2026.
- The next generation of game development: Publicação, 21 de dezembro de 2026.
- Usando o ChatGPT para detectar incêndios florestais precocemente: história de uso, 14 de setembro de 2026.
- Acelerando a descoberta de antibióticos com o ChatGPT: história de uso, 9 de setembro de 2026.
- Apoio à comunidade de cegos com o ChatGPT: história de uso, 9 de setembro de 2026.

Fonte: <https://openai.com/>

## Como funciona na prática

Imagine uma equipe de três pessoas que faz análise competitiva. Toda semana ela reúne relatórios, procura duas informações fixas em cada documento e monta um resumo num modelo de slides. Uma parte desse trabalho envolve material que não pode sair da empresa, e outra parte é só texto público.

A leitura da lista de dezembro separa esses pedaços. A parte sensível e repetitiva é candidata ao modelo local: o arquivo público do GLM 5.2 roda sem conexão e mantém o texto na máquina, com o contexto de 1 milhão de tokens comportando vários relatórios na mesma sessão. A parte que exige procedência fica na nuvem, porque ali a resposta vem com citação nas divulgações originais, como faz o ChatGPT para serviços financeiros ao separar crescimento orgânico de crescimento por aquisição.

O critério de escolha fica objetivo. Se a tarefa precisa de citação auditável e de dados que mudam toda semana, ela pertence à nuvem. Se a tarefa precisa de sigilo e se repete o suficiente para justificar o equipamento, ela pertence à sua máquina. A fronteira depende do que o seu processo exige como prova, não da qualidade do modelo.

Na mesma situação, a etiqueta da página muda o plano da semana: um item rotulado como Produto pode entrar na demonstração para o cliente; um item de Pesquisa serve para argumentação técnica, e não para promessa de entrega.

Fonte: <https://openai.com/index/chatgpt-financial-services-updates/>

## Linha do tempo de dezembro de 2026

![Datas declaradas na página da OpenAI com a categoria de cada item de dezembro de 2026.](figuras/13-linha-do-tempo-de-dezembro-de-2026.png)

_Datas declaradas na página da OpenAI com a categoria de cada item de dezembro de 2026._

As datas abaixo são as declaradas na página da OpenAI, com a categoria que aparece ao lado de cada item. A coluna de categoria é a informação que diz se aquilo já é produto ou ainda é texto de estudo.

- 20 de novembro: MedChemBench, na faixa Pesquisa.
- 10 de dezembro: Reconstrução de estruturas moleculares com IA, Pesquisa.
- 11 de dezembro: GPT-6.3 Astra, Produto.
- 14 de dezembro: Skydive, Produto.
- 15 de dezembro: AI use is accelerating. So is the gap between companies., Empresa.
- 18 de dezembro: GPT-Live-1.2 com vídeo full-duplex, Lançamento; caso Qodo; caso da pequena gestora com ChatGPT e Codex.
- 21 de dezembro: OpenAI Voyager, Lançamento; GPT-6.2 Cyber, Produto; GPT-Ada na física, Ciência; A próxima geração do desenvolvimento de jogos, Publicação; caso Hebbia.
- 22 de dezembro: ChatGPT para serviços financeiros, Produto; atualização da abordagem da OpenAI aos safety cases, Segurança e alinhamento.
- 23 de dezembro: A Sonnet for Another Machine, Segurança e alinhamento; Animating worlds, Pesquisa.
- Setembro de 2026: Histórias de uso com detecção precoce de incêndios, 14 de setembro, e descoberta de antibióticos e apoio a pessoas cegas, ambas de 9 de setembro.

Fonte: <https://openai.com/>

## Quem ganha e quem perde

Ganha quem tem tarefa repetitiva com documento sensível: ali a licença MIT sem restrição regional e a execução offline resolvem um problema que a nuvem não resolve, que é o dado que não pode sair. O texto de mercado publicado pela OpenAI em 15 de dezembro diz que o uso de IA está acelerando e que a distância entre as empresas também. Quem já tem processo rodando com o modelo aumenta essa distância a próprio favor.

Ganha também quem defende software. A combinação de um modelo que acha a falha, escreve o conserto e testa o patch, com trabalho coordenado com os mantenedores, encurta o intervalo entre divulgação e correção, que é a janela em que o ataque acontece.

Fica em desvantagem quem pretendia instalar um modelo grande em casa sem dimensionar hardware: a barreira de R$ 50.000 em máquina continua de pé, e os 753 bilhões de parâmetros explicam por quê. Perde espaço quem tratava a assinatura como simples atalho de preço, porque a conta de token já ultrapassou, em pelo menos um caso, o custo de fazer o mesmo trabalho com pessoas.

Nos casos de cliente publicados pela OpenAI, a vantagem aparece no processo que roda com o modelo, e não no simples fato de ter o modelo. Essa é a leitura que unifica o período: a lista de dezembro trata mais de função do que de acesso.

Fonte: <https://openai.com/>

## O que você pode fazer

1. Escreva as três tarefas de IA que mais se repetem na sua semana, uma por linha, com o tipo de material que cada uma consome. Ao terminar, você tem a lista de candidatas a modelo local.
2. Abra a página do plano de assinatura que você já paga e anote quanto cada tarefa pesa no uso do mês. O resultado esperado é um número por tarefa, que é o que transforma a discussão em conta.
3. Acesse huggingface.co/zai-org/GLM-5.2 e confira a licença e a lista de ferramentas de execução. Você deve ver a licença MIT no texto da ficha e os cinco frameworks com suas versões mínimas; o menu da página mostra os comandos separados por ferramenta, incluindo os de vLLM e os de Docker Model Runner.
4. Compare o peso da tarefa com a sua máquina. Se o hardware não chega perto da conta de R$ 50.000 para um modelo grande, mantenha a tarefa na nuvem e procure uma versão reduzida na lista de quantizações da página do modelo.
5. Comece por uma tarefa só no modelo local e coloque o resultado lado a lado com o do chat online. O resultado esperado é uma diferença que você consegue apontar no texto produzido, e não uma impressão geral.
6. Na página da OpenAI, filtre a lista de dezembro pela etiqueta e anote, ao lado de cada item que interessa ao seu time, se é Produto, Lançamento, Pesquisa ou Segurança e alinhamento. Isso separa o que entra na demonstração do que entra no memorando técnico.
7. Se a sua empresa aprova sistemas novos de IA, peça por escrito a análise de risco do seu caso de uso antes da assinatura e registre a resposta na checklist.
8. Se você mantém software usado por outras pessoas, teste o fluxo de correção com um patch já publicado: confirme se a correção barra o ataque, se existe contorno e o que ela revela sobre versões antigas.

Fonte: <https://huggingface.co/zai-org/GLM-5.2>

## O que ainda não se sabe e o que conferir

Números de benchmark são condições de teste, e não garantia no seu uso. A ficha do GLM 5.2 informa os parâmetros com que cada resultado foi obtido, e os valores marcados com asterisco vêm de um subconjunto diferente do divulgado como padrão. Os resultados do financeiro e do ciber são avaliações internas da OpenAI sobre conjuntos próprios, como as 56 tarefas de investment banking, então eles comparam modelos da empresa entre si, e não o seu fluxo.

- Requisito de máquina: A ficha técnica do modelo não é uma lista de compra. As condições de teste das tarefas agenticas rodam em contêiner com 8 GB de RAM e 2 CPUs por tarefa, o que mede o ambiente do teste e não o hardware necessário para carregar 753 bilhões de parâmetros.
- Nome do modelo comparado: A série Llama 4 tem, no catálogo público da Meta, o Llama 4 Scout e o Llama 4 Maverick. Antes de repetir uma comparação, confira qual modelo exato foi testado.
- Versão do modelo aberto: O Hugging Face apresenta o GLM 5.2 como versão anterior, com uma mais nova listada no topo da página, e a ficha mostra a quantização escolhida. Peso diferente muda o hardware exigido.
- Licença: MIT autoriza uso e modificação, mas a obrigação de manter o aviso de licença acompanha o arquivo. Guarde a página de licença junto com o registro da instalação.
- Disponibilidade no financeiro: O ChatGPT para serviços financeiros exige acesso institucional, pedido pelo account team para quem já é Enterprise ou pelo time de vendas para quem não é. Ter o ChatGPT comum não libera os dados da LSEG e da Grata Intelligence.
- Acesso ao cyber: O GPT-6.2 Cyber está com clientes selecionados do Daybreak Red, e o convite do Daybreak Blue é para testar o GPT-6 Astra e o GPT-6.1 Sol com menos recusas. A entrada declarada no anúncio é pedir o Daybreak.
- Revisão humana: Os exemplos de correção de firmware e de firewall descritos no anúncio passaram por divulgação coordenada com fabricantes. A decisão de aplicar um patch continua sendo de quem mantém o sistema.
- Custo de token: Há registro de empresa que pagou mais por tokens do que pelo mesmo trabalho com pessoas e de uso que esgota a janela em poucos minutos. Antes de migrar uma tarefa, meça os tokens da conversa inteira, e não da primeira pergunta.
- Hipótese, não fato: a conta de R$ 50.000 é a estimativa do canal para rodar um modelo grande localmente, e o valor varia com a versão e a quantização escolhidas.

Fonte: <https://openai.com/index/introducing-gpt-6-2-cyber/>

## Glossário

- Modelo de código aberto: Modelo cujo arquivo de pesos é público e pode ser baixado e executado na sua máquina.
- Licença MIT: Contrato permissivo de uso de software, que autoriza uso, modificação e redistribuição com poucas obrigações.
- Parâmetro: Número interno de ajuste do modelo. Mais parâmetros significam mais memória necessária para carregá-lo.
- BF16: Formato numérico de 16 bits usado para armazenar os pesos, que define parte do tamanho do arquivo.
- Quantização: Versão do modelo com pesos comprimidos para caber em menos memória.
- Token: Cada pedaço de texto que o modelo lê ou escreve; é a unidade cobrada na nuvem.
- Janela de contexto: Quantidade máxima de texto que o modelo enxerga numa sessão. Cheia, ele deixa de ver o começo.
- Inferência local: Rodar o modelo na sua máquina para gerar respostas, em vez de chamar um servidor externo.
- SGLang, vLLM, Transformers, KTransformers e Unsloth: ferramentas listadas na ficha do GLM 5.2 para servir ou carregar o modelo.
- RAM: Memória de curto prazo do computador, que define quantas tarefas rodam ao mesmo tempo.
- FLOPs por token: Quantidade de cálculo necessária para gerar cada pedaço de texto.
- Decodificação especulativa: Técnica que propõe vários tokens de uma vez para acelerar a geração; o comprimento de aceitação mede quantos deles são aproveitados.
- Full-duplex: Comunicação em que os dois lados falam e escutam ao mesmo tempo.
- Turno por turno: Conversa em que uma parte termina para a outra começar.
- Exploit: Código que aproveita uma vulnerabilidade para executar algo não autorizado.
- Vulnerabilidade zero-day: Falha descoberta antes de existir correção publicada.
- Patch: Correção aplicada sobre o software vulnerável.
- Binário e firmware: Programa já compilado e software que roda dentro do hardware, respectivamente, ambos analisáveis sem código-fonte.
- ASLR e canary de pilha: proteções de memória que dificultam a exploração de uma falha.
- Red teaming: Ataque controlado a um sistema para verificar se a defesa aguenta.
- Modelo de fronteira: O modelo mais avançado disponível no momento.
- Safety case: Documento que reúne as razões para tratar um risco como controlado, antes de o modelo sair.
- MCP: Protocolo que conecta o chatgpt a ferramentas e repositórios externos mantendo as permissões de origem.
- Consenso de mercado: Média das projeções de analistas para uma empresa, distribuída pela LSEG no I/B/E/S.
- Benchmark: Teste padronizado usado para comparar modelos.

## Para onde ir depois

- Rode amanhã a tarefa mais repetitiva da sua lista no modelo local e salve a resposta ao lado da versão do chat online, com data e versão do modelo.
- Guarde a ficha do GLM 5.2 em huggingface.co/zai-org/GLM-5.2 como referência de licença, versões mínimas de SGLang, vLLM, Transformers, KTransformers e Unsloth e as condições de cada teste.
- Salve a página da OpenAI, aberta em openai.com ou na versão em português em openai.com/pt-BR/, e confira o rótulo antes de citar qualquer item em reunião.
- Para o trabalho financeiro, leia openai.com/index/chatgpt-financial-services-updates/ e identifique quais bases faltam no seu processo, começando por LSEG I/B/E/S e Grata Intelligence.
- Para segurança de código, abra openai.com/index/introducing-gpt-6-2-cyber/, veja as condições do Daybreak Red e do Daybreak Blue e anote qual é o seu fluxo atual entre a falha aparecer e o patch sair.
- Confira os modelos Llama 4 no catálogo da Meta em huggingface.co/meta-llama e o anúncio oficial em ai.meta.com/blog/llama-4-multimodal-intelligence/ para comparar com o teste do canal.
- Comece a usar o ChatGPT em chatgpt.com/overview/, que inclui o Codex e o download do aplicativo.

Fonte: <https://chatgpt.com/overview/>

## Além do vídeo

- A página do GLM 5.2 no Hugging Face informa que existe uma versão mais nova do modelo, zai-org/GLM-5.3-BF16.
- A ficha aponta a comunidade da zai-org em WeChat e Discord, o blog do GLM 5.2 e o relatório técnico GLM-5, além do serviço de API na plataforma da Z.ai.
- Nas condições de teste da ficha, as tarefas de raciocínio usam temperatura 1.0 e top_p 0,95, com comprimento máximo de geração de 163.840 tokens e o GPT-5.5 em modo medium como modelo juiz.
- Na avaliação de HLE com ferramentas, a empresa usou contexto máximo de 300.000 tokens, sem estratégia de gestão de contexto.
- O SWE-bench Pro do GLM 5.2 foi rodado com OpenHands, em janela de contexto de 400 mil tokens e até 32 mil tokens novos por resposta.
- O anúncio financeiro cita as instituições com que a OpenAI trabalha: BBVA, Evercore, Millennium, Cantor Fitzgerald e a16z, com declaração do chief information officer da Evercore e da responsável global por adoção de IA do BBVA.
- O anúncio do financeiro descreve que empresas podem escolher onde o ChatGPT armazena o conteúdo e, em regiões suportadas, onde roda a inferência, além de enviar requisições de modelos suportados direto para a Amazon Bedrock pelo ChatGPT Work, ou acessar os modelos via Microsoft Foundry no Azure e Google Cloud.
- Dados de negócio são criptografados em trânsito e em repouso e não são usados para treinar os modelos por padrão, com políticas de retenção configuráveis e exportação de logs para os sistemas de auditoria da firma.
- Greg Brockman aparece no anúncio do GPT-6.2 Cyber como quem usou o modelo para achar cadeias exploráveis num sistema operacional popular e num dispositivo de segurança de hardware, além de falhas remotamente exploráveis num roteador e num celular com a versão mais recente do software.
- Depoimentos de executivos de Calif, Cathedral, Method Security, NETGEAR, Intel e Trail of Bits acompanham o anúncio do GPT-6.2 Cyber.
- Na série Llama 4 existe também o Behemoth, que não foi lançado.
- O menu do site da OpenAI traz Research, API Platform, Stories e More, com as entradas em português Investigações, Plataforma de API e Business.
