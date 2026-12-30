# No Vibe, um artigo virou simulador no seu navegador

_2026-12-30 · noticia_

O Mistral Discovery é a equipe de ciência que a Mistral anunciou no blog da empresa em 22 de dezembro de 2026, e esta apostila percorre, item por item, tudo o que veio junto com ela. Depois da leitura você sabe dizer o que cada peça faz e o que ainda é plano: os modelos Mistral 5 Flash e Mistral 5 Nano com suas contagens de parâmetros e o que elas não dizem sobre memória, o agente de terminal Vibe CLI e sua instalação oficial, o visualizador quasi2d-webgpu e o caminho de três peças que o gerou, o modelo de impacto Crashtral, o trabalho com a ASML, os dois pré-prints com a École Polytechnique e a declaração de intenção com o CERN. Você também consegue ler as notas da Olimpíada Internacional de Matemática, do Putnam e dos problemas de Erdős com o recorte que as produziu: avaliação automatizada, não oficial, em ambiente isolado, sem web e sem ferramentas. Sai da leitura sabendo conferir licença, requisito e condição de teste antes de rodar qualquer uma dessas peças, e com um exercício montado para transformar um documento parado da sua equipe em um simulador interativo.

## Como usar esta lista

Esta lista reúne, um por um, os entregáveis que a Mistral apresentou junto do anúncio do Mistral Discovery, publicado no blog da empresa em 22 de dezembro de 2026. Estão aqui uma equipe de pesquisa, dois modelos, um agente de código de terminal, um visualizador científico, três frentes de trabalho aplicado, uma declaração de intenção com o CERN, as condições de uso dos pesos e um conjunto de vagas. O fio comum é o mesmo do anúncio: o caminho curto entre um documento e uma coisa funcionando, com metodologia, conjuntos de dados e registros de raciocínio publicados para outra pessoa repetir a travessia.

A lista serve a três perfis. Quem faz pesquisa quer saber o que já pode baixar, rodar e citar. Quem desenvolve quer entender o que muda no dia a dia de um agente no terminal e o que ele faz sem perguntar. Quem decide contratação, parceria ou compra de modelo precisa separar o que está pronto do que é plano e o que foi medido do que foi estimado.

Dois cuidados atravessam todos os itens. Primeiro: as notas de matemática e física relatadas vieram de avaliação automatizada e não oficial, cada uma com seu recorte de teste, e nenhuma delas prova que um modelo inteiro caiba em qualquer notebook. Segundo: licença de código de exemplo não é licença de modelo, e as duas têm regras diferentes.

Fonte: <https://mistral.ai/news/mistral-discovery>

## Por onde começar

A ordem abaixo segue o que já está disponível hoje, do anúncio para o código e do código para a máquina. Cada passo diz onde fazer e o que você deve ver ao terminar, para saber se deu certo.

1. Abra o anúncio em mistral.ai/news/mistral-discovery e localize as duas missões da equipe: pesquisar junto de cientistas de dentro e de fora da Mistral, e usar os problemas mais duros para moldar os próximos modelos e ferramentas abertas. Ao terminar, você distingue o resultado publicado da promessa de trabalho.
2. Entre no repositório da release, em https://github.com/mistral/mistral-5-discovery-release-20261222, e leia a pasta quasi2d-webgpu. Você encontra o visualizador descrito em TypeScript, com partículas, campos, parâmetros ajustáveis e testes físicos, exigindo Node.js 22 e navegador com suporte a WebGPU, sob licença MIT.
3. Abra os traces de matemática em https://github.com/mistral/mistral-5-discovery-release-20261222/tree/main/maths_traces e confira as notas questão por questão, incluindo as marcas de possível lembrança. O número passa a vir com o teste que o produziu.
4. Confirme que o gerenciador de pacotes uv está instalado e instale o Vibe CLI pela documentação oficial. Ao terminar, o comando vibe fica disponível na sua linha de comando.
5. Abra um terminal na raiz do projeto e inicie o Vibe com o comando abaixo. Na primeira execução aparece o assistente de configuração, pedindo para entrar com a conta da Mistral ou colar uma chave de acesso.
6. Leia a licença dos pesos antes de qualquer uso comercial, em https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md. Você sai sabendo se o seu caso cai em algum dos gatilhos de licença comercial separada.

```
vibe
```

Fonte: <https://docs.mistral.ai/getting-started/quickstarts/vibe-code/install-cli>

## Mistral Discovery: a equipe e as duas missões

Mistral Discovery é uma equipe de pesquisa e parceria criada dentro da Mistral para trabalhar em descoberta científica. O anúncio a descreve como cerca de uma dúzia de cientistas, somando cientistas de domínio, pesquisadores de IA e engenheiros, já operando havia alguns meses antes do anúncio e com intenção declarada de crescer de forma significativa em 2027, com apoio dos recursos de pesquisa, engenharia e computação da empresa.

A justificativa do anúncio é política tanto quanto técnica. Ele argumenta que os cientistas cujo trabalho tornou possíveis os avanços recentes em matemática e ciência da computação cada vez não têm garantia de acesso aos modelos que sua pesquisa ajudou a construir, e que esse acesso, junto com o que é permitido pedir ao modelo, fica nas mãos de poucas empresas. A premissa que organiza a equipe é outra: ninguém deveria depender do orçamento da própria instituição para rodar um modelo de fronteira.

O desenho do trabalho tem duas pontas. Uma é pesquisar junto com cientistas de dentro e de fora da Mistral em problemas fundamentais, no espírito que eles citam do Bell Labs, o laboratório que virou fábrica de invenção. A outra é usar os problemas mais duros para moldar os próximos modelos abertos e as ferramentas com que os cientistas vão construir em cima deles. Na prática, isso significa que a equipe não entrega só artigo: entrega instrumento.

O argumento metodológico é o que sustenta o resto. O anúncio afirma que a ciência avança quando instrumentos novos ampliam o que se pode medir e simular, e não quando se automatiza a tarefa repetitiva antiga, e ancora isso em exemplos que a aprendizado de máquina já acelerou: dobramento de proteínas, dinâmica molecular e previsão do tempo. A promessa de reprodução é o compromisso explícito de publicar metodologias, conjuntos de dados e registros de raciocínio para que qualquer cientista refaça o caminho.

- Missão 1: Pesquisa ambiciosa com cientistas de dentro e de fora da Mistral.
- Missão 2: Usar os problemas científicos mais difíceis para moldar a próxima geração de modelos abertos e ferramentas de IA.
- Tamanho e prazo: Cerca de uma dúzia de cientistas, operando havia meses, com crescimento previsto para 2027.
- O que se compromete a publicar: Metodologias, conjuntos de dados e registros de raciocínio.

Fonte: <https://mistral.ai/news/mistral-discovery>

## Mistral 5 Flash

![No Mistral 5 Flash, 422,1 bilhões de parâmetros no total contra 24,1 bilhões ativos por to](figuras/04-mistral-5-flash.png)

_No Mistral 5 Flash, 422,1 bilhões de parâmetros no total contra 24,1 bilhões ativos por to_

O Mistral 5 Flash é o modelo de fronteira que fez o trabalho pesado do visualizador científico. Ele tem 422,1 bilhões de parâmetros no total, dos quais 24,1 bilhões ficam ativos por token gerado. É a arquitetura de especialistas misturados: vários caminhos menores dentro de um modelo só, e o processamento escolhe alguns deles para cada trecho de texto. Por isso a contagem total e a contagem ativa dizem coisas diferentes, e nenhuma das duas diz quanto de máquina o serviço exige.

A janela de contexto chega a 1 milhão de tokens e a resposta pode ir até 256 mil tokens. Contexto é o que o modelo consegue manter disponível de uma vez, entre a sua pergunta, os arquivos que um agente lê e a resposta que ele escreve; saída máxima é o teto do que ele devolve num único turno. Para trabalho de agente, que lê projeto inteiro e escreve patches longos, esses dois números importam mais do que a fama do modelo.

O quanto de hardware isso pede é outra conta, e ela não está fechada na documentação: depende do checkpoint, da quantização, do cache e da infraestrutura, e a ficha pública do modelo não lista requisito de placa. O Flash está em prévia pública, com os pesos disponíveis sob licença própria, e a página de pesquisa da Mistral o posiciona para cargas de agente e de código, combinando raciocínio de fronteira com eficiência de serviço.

A origem também explica o comportamento. O modelo foi pré-treinado em conjunto com a NVIDIA na Nemotron Coalition e pós-treinado pela Mistral, o que coloca a etapa de adaptação a tarefas científicas dentro de casa, nas mãos da mesma equipe que define o que os modelos devem saber fazer.

- Parâmetros: 422,1 bilhões totais, 24,1 bilhões ativos por token.
- Contexto de 1 milhão de tokens e saída de até 256 mil.
- Arquitetura: Especialistas misturados, aberta, pré-treinada com a NVIDIA e pós-treinada pela Mistral.
- Como começar: Pela ficha do modelo e pelos pesos públicos, lembrando que a condição de uso vem na licença dos pesos.
- Endereços: Https://docs.mistral.ai/models/mistral-5-flash e https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview

Fonte: <https://docs.mistral.ai/models/mistral-5-flash>

## Mistral 5 Nano

O Mistral 5 Nano é o modelo pequeno da dupla: 95,2 bilhões de parâmetros totais e 6,7 bilhões ativos por token, números que o anúncio arredonda para 95 bilhões e 7 bilhões. A proposta dele é outra frente do mesmo problema: raciocínio científico custando pouco o bastante para que errar saia barato, o que muda quantas hipóteses um pesquisador consegue testar no mesmo orçamento. Na descrição da Mistral, ele é o modelo para alto volume e cargas sensíveis a latência e a custo, também com janela de contexto de 1 milhão de tokens.

É do Nano que vem o resultado que mais mexe com quem pesquisa: ele apresentou quatro soluções em problemas de Erdős, os desafios 205, 457, 871 e 1202, sendo três respostas negativas e uma afirmativa. A aceitação veio do avaliador automático e foi informal, sem prova em Lean e sem validação humana independente informada; três dos quatro problemas já tinham solução pública em 2026, e no quarto a exposição aos dados de treino não foi julgada à parte. Isso não apaga o resultado, mas define o tamanho da afirmação que ele sustenta.

A corrida dos problemas de Erdős usou Python offline, e três das soluções usaram um índice de literatura congelado antes de 1 de janeiro de 2026, sem web ao vivo. É uma condição diferente da Olimpíada e do Putnam, que rodaram sem ferramentas e sem internet, e essa diferença precisa ir junto quando o número é citado.

O custo estimado relatado é de menos de 3 dólares, num notebook de estudante, mas a Mistral não especifica a máquina nem garante que todos os pesos caibam na memória local; no anúncio técnico, o Nano roda numa GPU NVIDIA Hopper ou pela API. Parâmetros não são medida de memória nem de velocidade, e a comparação de tamanho com concorrentes diz respeito à contagem de parâmetros.

- Parâmetros: 95,2 bilhões totais, 6,7 bilhões ativos por token, arredondados no anúncio para 95 bilhões e 7 bilhões.
- Janela de contexto: 1 milhão de tokens.
- Onde é indicado: Alto volume e carga sensível a latência e custo.
- Como começar: Pela ficha pública do modelo, em https://docs.mistral.ai/models/mistral-5-nano, conferindo a condição de uso dos pesos.

Fonte: <https://docs.mistral.ai/models/mistral-5-nano>

## As medidas: Olimpíada, Putnam, Erdős e os benchmarks

Todas as notas desta seção vêm do repositório de traces publicado com a release e do anúncio, e é preciso ler o método antes do número. As provas rodaram em ambiente isolado, sem acesso à web e sem ferramentas, com medidas para excluir contaminação por dados de treino, e a correção veio de um avaliador automático independente, o Astra 6.3, e não de juízes humanos. É avaliação não oficial: não é medalha, não é proclamação de comité, e não é preço de API.

Os valores em dólares são custo estimado da execução relatada, e o valor do concorrente vem de outra fonte citada, não necessariamente do mesmo ensaio controlado. Da mesma forma, a afirmação de liderança no campo aberto é da Mistral e vale apenas para os benchmarks que ela cita, com procedências diferentes dentro do mesmo gráfico.

O que dá para concluir daqui: Os dois modelos entregam raciocínio matemático de nível de competição a um custo de poucos dólares por execução relatada, com uma fração pequena de provas que não passou nos controles de proveniência. O que não dá: dizer que o modelo é infalível, que cabe em qualquer máquina ou que é o melhor em ciência de forma geral.

- Olimpíada Internacional de Matemática: Flash fez 42 de 42 e Nano, 38 de 42, acima do limiar de 29 pontos que a Mistral cita como marca de medalha de ouro. São notas de avaliação automatizada e não oficial.
- Custo estimado da execução relatada, em dólares: abaixo de 1 no Flash, cerca de 2 no Nano e 51 no Claude Fable 5, valor vindo de outra fonte citada. Não é preço de API.
- Controles de proveniência no Flash: As seis provas passaram pela revisão matemática, mas duas delas, P3 e P6, tiveram indicação de possível lembrança, sem recuperação externa detectada. Só quatro passaram nos dois controles.
- William Lowell Putnam, competição de 5 de dezembro de 2026: os dois modelos somaram 119 de 120 pontos, com nota máxima em 11 problemas. C2 no Nano e D3 no Flash ficaram em 9 de 10, e não em zero, o que não é uma questão inteira errada.
- Revisão independente no Putnam: As 12 provas do Nano foram aceitas e 11 das do Flash, com a D3 rejeitada e a B1 marcada como possível lembrança.
- Erdős: Quatro soluções apresentadas pelo Nano, três negativas e uma afirmativa, aceitação informal do avaliador automático, sem prova em Lean e sem validação humana independente informada.
- CritPt v2, subconjunto difícil de física de pesquisa: 53,5 contra 52,5 do Claude Fable 5.1. RiemannBench v1.1: 73,3 contra 71,2, faixa em que o Gemini 4 Argon aparece com 74,4.
- Procedência das notas de RiemannBench: A do Flash vem de execução da própria Mistral no harness Surge Terminus 2 com raciocínio máximo, e as demais vêm do leaderboard de 21 de dezembro de 2026.
- Comparação de tamanho: O Kimi K3.1 Pro tem 2,8 trilhões de parâmetros contra 422 bilhões do Flash, cerca de 6,6 vezes mais. É contagem de parâmetros totais, não proporção uniforme entre Nano e Flash, nem medida de memória ou velocidade.

Fonte: <https://github.com/mistral/mistral-5-discovery-release-20261222/tree/main/maths_traces>

## Vibe CLI

![O fluxo do Vibe CLI: da descrição em linguagem natural até o comando rodado no projeto.](figuras/07-vibe-cli.png)

_O fluxo do Vibe CLI: da descrição em linguagem natural até o comando rodado no projeto._

O Vibe é um agente de código que vive na linha de comando. Você descreve a tarefa em linguagem natural, ele lê o projeto, edita arquivos e roda comandos, e é por ali que um doutorando em física estatística pediu ao Mistral 5 Flash um simulador interativo e foi ajustando os detalhes visuais com o modelo, em voltas sucessivas, até sair com o visualizador que roda no navegador.

O comportamento de autorização é o ponto que mais confunde quem chega. No modo accept-edits, o agente aprova edições de arquivo sem perguntar cada uma, mas pede autorização para comandos de shell e para ferramentas sensíveis, e esse comportamento muda conforme as permissões configuradas no seu projeto. Antes de deixar o agente solto num repositório que importa, leia a página de segurança, aprovações e permissões e confira o que está liberado ali.

A instalação oficial passa pelo gerenciador de pacotes uv com o Python 3.14. A documentação usa essa versão porque ela mantém o uv fora de versões de Python que algumas dependências do Vibe ainda não suportam, e o uv baixa o Python 3.14 se necessário. O macOS e o Linux são as plataformas primárias, com instalador oficial da Mistral; o Windows funciona, mas é tratado como plataforma secundária, e ali é preciso ter o uv instalado antes.

Depois de instalado, o agente é chamado na pasta do projeto e complete o assistente de entrada com a sua conta da Mistral ou com uma chave de acesso. A conta só é necessária para modelos hospedados pela Mistral: a documentação descreve uso com chave de qualquer provedor compatível com OpenAI e também com modelos locais, offline.

Duas licenças convivem aqui e não se misturam: o Vibe CLI é Apache 2.0, que não é a licença dos pesos dos modelos. No fim de dezembro, o perfil da Mistral no GitHub exibia 30 repositórios públicos, contagem da página, e não uma medida de quão aberta é a empresa inteira.

- Licença do CLI: Apache 2.0.
- Requisito: Uv instalado; no Windows, instale o uv antes.
- Plataformas: MacOS e Linux como principais, Windows como secundária.
- Autenticação: Conta da Mistral, chave de acesso de provedor compatível com OpenAI, ou modelos locais.
- Se um upgrade travar ou falhar, a documentação indica reinstalar com a opção de força do uv.
- Endereços: Https://docs.mistral.ai/getting-started/quickstarts/vibe-code/install-cli, https://docs.mistral.ai/vibe/code/safety-approvals-permissions e https://github.com/mistralai/mistral-vibe

```
uv tool install --python 3.14 mistral-vibe
```

Fonte: <https://docs.mistral.ai/getting-started/quickstarts/vibe-code/install-cli>

## quasi2d-webgpu: o visualizador do artigo de 2018

![As três peças que viraram o visualizador quasi2d-webgpu.](figuras/08-quasi2d-webgpu-o-visualizador-do-artigo-.png)

_As três peças que viraram o visualizador quasi2d-webgpu._

O exemplo mais concreto do anúncio não foi escrever um simulador do zero. O caminho teve três peças: um artigo de 2018 sobre hidrodinâmica estocástica, a área que estuda fluidos que se agitam com ruído aleatório; a implementação CUDA de um colega, já pronta para a placa de vídeo; e o pedido em linguagem natural ao Mistral 5 Flash dentro do Vibe, seguido das voltas que o doutorando deu nos detalhes visuais junto com o modelo. O artigo base é o https://arxiv.org/abs/1802.07356.

O que saiu disso é um visualizador em TypeScript e WebGPU, a tecnologia que deixa o navegador usar a placa de vídeo para desenhar. A Mistral descreve partículas e campos numa tela cheia de controles, com testes físicos incluídos, e relata centenas de milhares de partículas em tempo real, com a transformada de Fourier escrita pela própria casa. O README do exemplo pede Node.js 22 e um navegador compatível com WebGPU.

Imagine que você move um controle de parâmetro enquanto a simulação roda e vê as partículas e os campos reagirem na hora. É esse tipo de interação que encurta a distância entre ler um artigo e ter um instrumento: a hipótese deixa de ser uma frase no texto e vira algo que se mexe.

O limite precisa ir junto. A escala de centenas de milhares de partículas em tempo real é o que a Mistral relata, e isso não prova desempenho em qualquer GPU nem validação científica independente do resultado. O código do exemplo está no repositório da release sob licença MIT, que não é a licença dos modelos: abrir o exemplo não abre o pesos.

- Código do exemplo: Https://github.com/mistral/mistral-5-discovery-release-20261222/tree/main/quasi2d-webgpu, sob licença MIT.
- Artigo base: Https://arxiv.org/abs/1802.07356, de 2018, sobre hidrodinâmica estocástica.
- Tecnologia: TypeScript mais WebGPU, com transformada de Fourier própria.
- Requisitos: Node.js 22 e navegador compatível com WebGPU.
- O que o repositório traz: Simulação com partículas e campos, parâmetros ajustáveis e testes físicos.

Fonte: <https://github.com/mistral/mistral-5-discovery-release-20261222/tree/main/quasi2d-webgpu>

## Crashtral

O Crashtral é um modelo de física apresentado pela equipe de IA para engenharia da Mistral. Ele prevê a deformação estrutural do veículo num impacto frontal, e a empresa fala em erro de escala milimétrica nas próprias avaliações e em previsões que saem em segundos. É um modelo da família de modelos forjados, isto é, especializados para um domínio específico, e não um modelo de linguagem generalista adaptado.

O valor dele está na ordem das etapas. Numa montadora, a simulação de alta fidelidade e o ensaio físico são caros e lentos, então só algumas variantes chegam ao teste. Um preditor rápido deixa a equipevarrer um espaço grande de hipóteses antes de escolher o que merece simulação pesada, e é aí que o custo do projeto de carro muda de escala.

O que o anúncio mantém de fora da promessa é o que importa para quem vai usar: a simulação de alta fidelidade, o ensaio físico e a aprovação de engenharia continuam necessários para validar e certificar. O erro milimétrico é relatado nas avaliações próprias, e certificação é outra conversa, com outro responsável.

Estado atual: O Crashtral está em prévia de avaliação, e os pesos estão prometidos para janeiro de 2027, ainda não publicados. Quem precisa hoje de um modelo aberto para impacto está lendo um anúncio de prévia, não baixando um modelo.

- O que faz: Prevê deformação estrutural de veículo em impacto frontal.
- Relato de desempenho: Erro de escala milimétrica nas avaliações próprias da Mistral, com previsões em segundos.
- O que não substitui: Simulação de alta fidelidade, ensaio físico e aprovação de engenharia.
- Disponibilidade: Prévia de avaliação; pesos prometidos para janeiro de 2027.
- Endereço: Https://mistral.ai/news/mistral-crash-dynamics/

Fonte: <https://mistral.ai/news/mistral-crash-dynamics/>

## O trabalho com a ASML (arXiv 2610.14687)

![O surrogate com a ASML troca a integração passo a passo pela previsão direta do campo.](figuras/10-o-trabalho-com-a-asml-arxiv-2610-14687.png)

_O surrogate com a ASML troca a integração passo a passo pela previsão direta do campo._

No time aplicado saiu o trabalho com a ASML, registrado como 2610.14687 no arXiv, a biblioteca pública de artigos. O artefato é um surrogate de equações diferenciais parciais: uma rede que aprende a responder o que a simulação numérica tradicional responderia, mas muito mais rápido, porque troca a integração passo a passo por uma previsão direta do campo.

O modelo prevê campos como pressão e velocidade a partir das propriedades do material e da geometria. A contribuição técnica citada é o acoplamento unidirecional somado à normalização adaptativa por blocos, a PAdaNorm, uma forma de a rede tratar de maneira diferente as partes do problema que têm escalas diferentes entre si. O objetivo declarado é reduzir o custo computacional dessa previsão.

O recorte importa: O artigo trata da previsão desses campos condicionados a propriedades e geometria, e não do comportamento genérico de qualquer material. É instrumento novo para engenharia de precisão, no sentido que a própria equipe defende quando diz que quer ampliar o que se pode simular, e não apenas automatizar tarefa repetitiva.

- O que é: Surrogate de equações diferenciais parciais baseado em transformer.
- Prevê: Campos como pressão e velocidade, a partir de propriedades do material e da geometria.
- Técnicas citadas: Acoplamento unidirecional e normalização adaptativa por blocos, a PAdaNorm.
- Ganho declarado: Corte de custo computacional em relação à simulação tradicional.
- Endereço: Https://arxiv.org/abs/2610.14687

Fonte: <https://arxiv.org/abs/2610.14687>

## Os dois pré-prints com a École Polytechnique

A física teórica ganhou duas ferramentas novas, em trabalho com a École Polytechnique, em Paris. Pré-print é o artigo depositado antes da revisão por pares: ele registra o método e o resultado, mas ainda não carrega o aval de quem revisou. Os dois códigos são 2612.08449 e 2612.15105, publicados nos endereços https://arxiv.org/html/2612.08449v2 e https://arxiv.org/html/2612.15105v1.

O primeiro trabalho usa estados quânticos neurais e um ansatz de quasipartícula para estimar energias, pesos espectrais e funções espectrais em sistemas bidimensionais. Traduzindo: a rede neural representa o estado quântico de um material plano, e uma construção guiada por quasipartículas, que são as excitações coletivas que se comportam como partículas dentro do material, serve de ponto de partida para a conta. O que sai é o conjunto de números que descrevem quanta energia o sistema tem em cada configuração e como ele responde quando algo o excita.

O segundo calcula a suscetibilidade de fidelidade numa cadeia de Ising de campo transversal e de longo alcance, usando estados quânticos neurais diferenciais. A cadeia de Ising é o modelo clássico de spins alinhados ou opostos numa linha, o campo transversal é o empurrão perpendicular que os faz competir, e de longo alcance significa que cada spin conversa com vizinhos distantes, o que encarece muito a simulação direta. A suscetibilidade de fidelidade é uma lente sensível para transições de fase, porque mede o quanto o estado quântico muda quando você mexe num parâmetro do Hamiltoniano.

Por que isso interessa: A justificativa do anúncio é que prever propriedades de materiais com efeitos quânticos fortes é difícil e importante para desenhar materiais novos, e que simular átomos, moléculas, materiais e proteínas custa caro demais hoje, o que limita o que o cientista consegue testar. São dois estudos específicos em pré-print, e não simulação de materiais já aplicada na indústria nem resultado certificado por experimento.

- Pré-print 2612.08449: Estados quânticos neurais com ansatz de quasipartícula para energias, pesos espectrais e funções espectrais em sistemas bidimensionais, em https://arxiv.org/html/2612.08449v2
- Pré-print 2612.15105: Suscetibilidade de fidelidade em cadeia de Ising de campo transversal e longo alcance, com estados quânticos neurais diferenciais, em https://arxiv.org/html/2612.15105v1
- Parceiro acadêmico: École Polytechnique, em Paris.
- Status: Pré-prints, antes de revisão por pares, sem certificação experimental declarada.

Fonte: <https://mistral.ai/news/mistral-discovery>

## A declaração de intenção com o CERN

Com o CERN, o que existe é uma declaração de intenção, assinada em 15 de outubro de 2026 para uma parceria estratégica. Não é contrato comercial fechado e não é modelo pronto: é o documento que marca a decisão de construir juntos, com escopo declarado. O anúncio e a publicação do CERN descrevem o mesmo desenho.

O plano é treinar um único modelo de base em bilhões de colisões próton-próton simuladas do LHC, o acelerador de partículas. Os objetivos declarados são reconstruir as colisões, identificar partículas e ajudar a avaliar projetos de detectores, o que coloca o modelo no meio do fluxo de trabalho do experimento, entre o sinal bruto e a decisão de engenharia sobre o instrumento.

Um modelo de base é diferente de um modelo para uma tarefa: ele é pré-treinado para aprender a estrutura geral dos dados e depois adaptado às tarefas específicas, o que permite que reconstrução, identificação e avaliação de detector saiam da mesma representação. Um único modelo para tudo isso é uma aposta de eficiência, e também um risco concentrado, porque uma falha na base contamina as pontas.

Fora desse acordo, e em construção, está o dataset matemático aberto com o CNRS, o INRIA e matemáticos de vários países. É iniciativa separada, não uma entrega do acordo com o CERN, e o próprio anúncio diz que nada disso permanece aberto a menos que continue sendo construído em aberto.

- Documento: Declaração de intenção de 15 de outubro de 2026, para parceria estratégica.
- O que se pretende treinar: Um único modelo de base em bilhões de colisões próton-próton simuladas do LHC.
- Objetivos declarados: Reconstruir colisões, identificar partículas e ajudar a avaliar projetos de detectores.
- O que ainda não existe: Modelo pronto ou validado cientificamente, e contrato fechado.
- Endereço: Https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/

Fonte: <https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/>

## Onde os pesos rodam e sob que licença

Flash e Nano foram anunciados em prévia no dia 17 de dezembro, pré-treinados com a NVIDIA na Nemotron Coalition e pós-treinados pela Mistral. Os pesos estão disponíveis, com condições de uso: a licença é a Mistral 5 Ecosystem Open-Weight License, uma MIT modificada, e a diferença está exatamente nas condições comerciais.

A regra central é esta: É preciso licença comercial separada quando quem usa opera o modelo como serviço, ou quando a receita agregada passa de 1 bilhão de dólares em 12 meses consecutivos. São dois gatilhos independentes, e não a soma dos dois: cair em qualquer um deles já acende a exigência. A licença prevê exceções expressas para teste interno temporário, sem terceiros, e para uso por meio dos produtos oficiais.

O anúncio aponta três portas de entrada: API, pesos e acesso para assinantes pagos do Vibe. A implantação própria depende dos recursos de cada organização, e o requisito de máquina de cada modelo não vem fechado na ficha, como se viu na seção do Flash.

A empresa também mostra efeito em prazo curto em casos de cliente. Na seção de clientes da página da Mistral, o BNP Paribas fala em checagem de cliente de semanas para dias, e o escritório europeu de patentes, em transcrição de dias para minutos. São depoimentos da página institucional, atribuídos à relação com a Mistral, e não resultado medido do trabalho da Discovery nem atribuição específica dos dois modelos.

Exemplo de leitura correta de uma condição: se uma consultoria quiser oferecer o modelo como serviço a clientes dentro de um projeto de teste, o gatilho de serviço se aplica independentemente de receita, e a exceção de teste interno temporário não cobre uso por terceiros.

- Licença dos pesos: Mistral 5 Ecosystem Open-Weight License, uma MIT modificada.
- Gatilho 1: Operar o modelo como serviço. Gatilho 2: receita agregada acima de 1 bilhão de dólares em 12 meses consecutivos. Qualquer um dos dois exige licença comercial separada.
- Exceções declaradas: Teste interno temporário, sem terceiros, e uso pelos produtos oficiais.
- Caminhos de acesso: API, pesos no Hugging Face e acesso para assinantes pagos do Vibe.
- Endereço da licença: Https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md

Fonte: <https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md>

## Vagas e colaboração no Mistral Discovery

A equipe não é feita só de gente contratada: o anúncio abre colaboração para quem está fora. A convocação vale para universidade, instituto de pesquisa e laboratório industrial, com duas modalidades, colaborar de longe ou pesquisar dentro da Mistral, pelo formulário de contato indicado no próprio anúncio. A lógica declarada é que o acesso de um cientista aos melhores modelos não deveria depender de quem assina o pagamento dele.

Isso não é discurso de rodapé: Parte da equipe já está dentro da escola. Membros da Discovery dão aula na École Polytechnique e na École Normale Supérieure, em Paris, organizam e participam de oficinas, recebem cientistas e estudantes visitantes e participam do desenho e da execução de projetos de fronteira com parceiros.

A contratação está aberta em todos os níveis, de especialista de domínio a físico quântico. Os cinco links de candidatura publicados no anúncio estão listados abaixo, e as vagas podem mudar a qualquer momento, então a página do anúncio é o lugar de conferir a lista viva antes de montar a candidatura.

Para quem vai escrever, o recorte que a descrição das frentes sugere é o do anúncio: problemas que estão fora do alcance de um único grupo de pesquisa, com respaldo de modelos de fronteira e de capacidade de computação. É perfil de quem trabalha na ponte entre domínio e modelo, e não só de quem treina modelo.

- Domain Experts, para química, ciência de materiais, física, matemática, biologia e ciências médicas: https://jobs.ashbyhq.com/mistral.ai/94fa2529-f84f-4261-a209-95d92e35cc79
- Pesquisador de LLM para fluxos de trabalho e raciocínio em tarefas científicas: https://jobs.ashbyhq.com/mistral.ai/9873f968-d5b2-4fb0-b268-7a274a4a2029
- Estágio de pesquisa, escolhendo Discovery science como área de especialização: https://jobs.ashbyhq.com/mistral.ai/f7245b49-92a0-4111-bba1-343183de7d97
- Liderança em química computacional e ciência de materiais: https://jobs.ashbyhq.com/mistral.ai/813b772d-fb37-4f5d-b276-2f15a50ea59d
- Físicos quânticos para elevar fluxos de simulação com IA: https://jobs.ashbyhq.com/mistral.ai/e9d8c642-2348-43e3-885e-1d2a765574d5
- Colaboração institucional: Pelo formulário de contato indicado em mistral.ai/news/mistral-discovery

Fonte: <https://mistral.ai/news/mistral-discovery>

## Exercício: um documento parado virando simulador

O exercício abaixo reproduz o caminho do visualizador, na escala de uma equipe comum. Ele não é promessa de resultado, é prática de método, e a parte de validação vem no fim de propósito: quem só passa o olho no dado não aprende o dado, e é essa a diferença que um visualizador interativo produz.

Pegue o documento mais parado que você tem, aquele relatório ou planilha que ninguém abre, e trabalhe com dados sintéticos ou autorizados.

1. Escolha um documento parado e defina as três perguntas que sua equipe repete toda segunda-feira, começando pequeno, por exemplo uma tabela de vendas. Resultado esperado: três perguntas com número correspondente, escritas antes de qualquer código.
2. Peça ao seu modelo uma versão interativa desse documento, com campo para mudar a hipótese e ver o número reagir. Resultado esperado: uma tela com controles e um valor que muda quando você mexe neles.
3. Documente a hipótese de cada número dentro do próprio visualizador. Resultado esperado: ao ver um valor na tela, você sabe de qual suposição ele veio.
4. Compare cada número gerado com um cálculo de referência feito por você, em planilha ou em conta própria. Resultado esperado: divergência zero, ou uma lista do que está diferente e por quê.
5. Revise linha por linha o código gerado antes de distribuir, procurando dados hardcoded, unidades trocadas e regras de arredondamento escondidas. Resultado esperado: você consegue explicar cada cálculo que aparece na tela.
6. Teste os limites do simulador: Valores extremos, entrada vazia, faixa fora do sensato. Resultado esperado: comportamento previsível nas bordas, ou correção antes do envio.
7. Só então distribua, registrando que o visualizador ajuda a explorar hipótese e não substitui validação. Resultado esperado: quem receber souber o que a tela responde e o que ela não responde.

Fonte: <https://github.com/mistral/mistral-5-discovery-release-20261222/tree/main/quasi2d-webgpu>

## Cuidados antes de confiar

Duas licenças convivem nesse anúncio e a troca entre elas é o erro mais barato de cometer. O código da demo e os traces de matemática estão no repositório da release sob licença MIT; os pesos dos modelos seguem a Mistral 5 Ecosystem Open-Weight License, uma MIT modificada, com gatilhos de licença comercial separada. Usar o exemplo não autoriza servir o modelo, e servir o modelo a terceiros não cabe na exceção de teste interno.

As notas, os custos e as soluções de matemática têm procedência explícita: avaliação automatizada e não oficial pelo Astra 6.3, em ambiente isolado, sem web e sem ferramentas, com a ressalva de proveniência em provas específicas. Trate liderança no campo aberto como afirmação da Mistral, restrita aos benchmarks citados, e custo estimado de execução relatada como estimativa de custo de rodar o teste, não como preço de contrato.

Há divergência de arredondamento na própria página de pesquisa da Mistral para o Nano: o cabeçalho indica 7 bilhões de parâmetros ativos e o texto, 6,7 bilhões. Use o número com a fonte ao lado, e confira a ficha antes de citar.

Requisitos que costumam aparecer tarde: O visualizador pede Node.js 22 e navegador compatível com WebGPU, e o Vibe CLI pede uv e roda a linha com o Python 3.14, com o Windows como plataforma secundária. Nada na documentação garante que o Flash ou o Nano inteiro caiba em notebook, e a memória depende de checkpoint, quantização, cache e infraestrutura.

- Licença MIT do exemplo não é licença dos pesos: confira a licença oficial dos pesos Mistral 5 Flash e Nano antes de uso comercial; o anúncio não indica repositório.
- Os dois gatilhos da licença são alternativos, não cumulativos: operar como serviço OU passar de 1 bilhão de dólares de receita agregada em 12 meses consecutivos.
- Avaliação automatizada não oficial não é medalha nem proclamação de comité, e o custo em dólares não é preço de API.
- Só quatro das seis provas do Flash na Olimpíada passaram nos dois controles, com P3 e P6 marcadas como possível lembrança.
- No Putnam, a revisão independente rejeitou a prova D3 do Flash e marcou a B1 como possível lembrança: 11 de 12 provas aceitas, contra 12 do Nano.
- As soluções de Erdős tiveram aceitação informal do avaliador automático, sem prova em Lean, sem validação humana independente informada, e três dos quatro problemas já tinham solução pública em 2026.
- A liderança aberta nos benchmarks é afirmação da Mistral, com a nota do Flash em RiemannBench vinda de execução da própria empresa no harness Surge Terminus 2 e as concorrentes do leaderboard de 21 de dezembro de 2026.
- Crashtral está em prévia de avaliação, com pesos prometidos para janeiro de 2027, e não substitui simulação de alta fidelidade, ensaio físico e aprovação de engenharia.
- Pré-prints são artigos antes da revisão por pares: nem simulação industrial em produção, nem resultado certificado por experimento.
- Com o CERN existe declaração de intenção de 15 de outubro de 2026; o modelo não está pronto nem validado cientificamente, e o dataset com CNRS e INRIA é iniciativa separada, em construção.
- No modo accept-edits o agente aprova edições de arquivo sem perguntar cada uma: revise o diff e confira as permissões configuradas no projeto antes de soltá-lo.
- Não execute scripts de instalação sem verificar a procedência nem desative proteções do sistema para fazer o instalador rodar.
- Depoimentos de cliente na página institucional não são medida do trabalho da Discovery nem resultado específico dos dois modelos.
- Os 30 repositórios públicos são a contagem exibida no GitHub da Mistral no fim de dezembro, não uma medida de abertura da empresa.

Fonte: <https://mistral.ai/news/mistral-discovery>

## Glossário

- WebGPU: API que permite ao navegador usar a placa de vídeo para desenhar e calcular, o que viabiliza simulação com muitas partículas numa aba comum.
- CUDA: Plataforma de programação da NVIDIA para rodar cálculo na placa de vídeo; foi a implementação pronta de um colega que serviu de base ao visualizador.
- Especialistas misturados (MoE): Arquitetura com vários subcaminhos dentro de um modelo só, em que o processamento escolhe alguns para cada trecho; por isso existem a contagem total e a contagem ativa de parâmetros.
- Parâmetros ativos por token: Quantos pesos entram em jogo para gerar cada unidade de texto, número que diz mais sobre custo de cálculo do que a contagem total.
- Token: Unidade de texto que o modelo lê e escreve; a janela de contexto é quanto cabe de uma vez, e a saída máxima é o teto do que ele devolve.
- Quantização: Representação dos pesos com menos bits, que reduz memória e muda precisão; é uma das variáveis que definem quanta máquina um modelo pede.
- Transformada de Fourier (FFT): Conta que decompõe um sinal em ondas, usada para tratar o campo de velocidade na simulação.
- Hidrodinâmica estocástica: Estudo de fluidos sujeitos a ruído aleatório, o tema do artigo de 2018 que virou o visualizador.
- Pré-print: Artigo depositado em repositório público antes da revisão por pares.
- ArXiv: biblioteca pública de artigos científicos onde os trabalhos citados foram registrados.
- Estado quântico neural: Função de onda representada por rede neural, usada para estimar propriedades de sistemas quânticos.
- Ansatz de quasipartícula: Construção inicial do estado guiada pelas excitações coletivas que se comportam como partículas dentro do material.
- Cadeia de Ising de campo transversal: Linha de spins sob um campo perpendicular, modelo padrão para estudar transições de fase.
- Suscetibilidade de fidelidade: Grandeza que mede o quanto o estado quântico muda quando um parâmetro é alterado, sensível a transições de fase.
- Surrogate de equações diferenciais parciais: rede treinada para prever o resultado de uma simulação numérica diretamente, sem integrar passo a passo.
- PAdaNorm: Normalização adaptativa por blocos, aplicada no trabalho com a ASML para tratar partes do problema em escalas diferentes.
- PAC-bayesiano? Não confundir: Acoplamento unidirecional significa que uma física alimenta a outra sem retorno, e não que as duas são resolvidas juntas.
- Problemas de Erdős: Questões em aberto propostas pelo matemático Paul Erdős, muitas vezes esperando uma demonstração.
- Putnam: Competição anual de matemática entre estudantes universitários da América do Norte.
- Lean: Assistente de prova em que uma demonstração é verificada mecanicamente; sem prova em Lean, a aceitação fica informal.
- Astra 6.3: Avaliador automático usado para corrigir as provas, em avaliação não oficial.
- Harness Surge Terminus 2: Ambiente de execução usado para gerar a nota do Flash em RiemannBench, com raciocínio máximo.
- MaaS (modelo como serviço): Oferecer o modelo rodando para terceiros, um dos gatilhos de licença comercial separada.
- Uv: gerenciador de pacotes e de ambientes Python veloz, usado para instalar o Vibe CLI.
- Nemotron Coalition: Arranjo de pré-treinamento com a NVIDIA do qual Flash e Nano saíram.
- KYC: Checagem de conhecimento do cliente, processo bancário citado como caso de uso na página da Mistral.

## Para onde ir depois

O caminho mais curto para transformar esta leitura em prática tem três etapas: abrir o código do exemplo, rodar o agente na sua máquina e ler a licença antes de qualquer uso comercial. Depois, escolha um documento parado seu e repita o exercício, com dados sintéticos ou autorizados e comparação com cálculo de referência.

- Leia o anúncio do Mistral Discovery, com todos os resultados e os links de vaga: https://mistral.ai/news/mistral-discovery
- Abra o repositório da release e os traces de matemática para conferir nota por nota: https://github.com/mistral/mistral-5-discovery-release-20261222 e https://github.com/mistral/mistral-5-discovery-release-20261222/tree/main/maths_traces
- Rode o visualizador com Node.js 22 e navegador compatível com WebGPU: https://github.com/mistral/mistral-5-discovery-release-20261222/tree/main/quasi2d-webgpu
- Instale o Vibe CLI e siga o quickstart de primeiro pedido: https://docs.mistral.ai/getting-started/quickstarts/vibe-code/install-cli
- Estude o que o agente pode fazer sem perguntar antes de soltá-lo num projeto real: https://docs.mistral.ai/vibe/code/safety-approvals-permissions
- Consulte as fichas dos dois modelos antes de estimar máquina: https://docs.mistral.ai/models/mistral-5-flash e https://docs.mistral.ai/models/mistral-5-nano
- Leia a licença dos pesos com os dois gatilhos em mente: https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/blob/main/LICENSE.md
- Pratique o que cada item ensina: Pegue um relatório parado, peça uma versão interativa ao seu modelo com dados sintéticos, documente a hipótese, compare com um cálculo de referência, revise o código gerado e teste os limites antes de distribuir.
- Se a sua área é química, materiais, física, matemática, biologia ou ciências médicas, leia as cinco vagas listadas na seção correspondente e considere a colaboração de longe pelo formulário indicado no anúncio.

## Além do vídeo

- O anúncio lista parcerias também com a Samsung, ao lado de CNRS, INRIA, universidades, CERN e ASML.
- Na seção de clientes da página da Mistral, a ASML aparece identificando erros de subsistema 70% mais rápido.
- A TotalEnergies é citada na mesma seção de clientes como cliente que acelera exploração de reservatórios com dados de geociência de um século.
- A Mistral se declara número 1 em IA soberana na própria home, com modelos abertos, customização no Forge, agentes no Studio e execução on-prem ou hospedada.
- Mistral Large 4 é apresentado na página de pesquisa como o melhor modelo aberto para agentes de código e ciberdefesa.
- A página de pesquisa lista o Voxtral Small Transcribe 3 como o de maior precisão em transcrição e o Voxtral Mini Transcribe 3 como a variante eficiente de baixa latência, com o Voxtral Mini Transcribe Realtime 3 em latência abaixo de 500 ms.
- Ministral 3 é descrito como Cascade Distillation para modelos compactos, nas variantes de 3B, 8B e 14B, com base, instruct e raciocínio.
- Timestral reúne modelos de série temporal de 5M a 209M de parâmetros, com previsão probabilística e execução em CPU.
- Leanstral 1.5 trata de engenharia de prova e verificação em Lean 4, com 119B totais e 6B ativos, e o Shieldstral faz classificação de segurança de texto e imagem contra política escrita em linguagem natural.
- Robostral Navigate faz navegação só com câmera RGB em várias plataformas de robô, e o Clipstral é o modelo aberto de embeddings para imagem, vídeo e texto num espaço compartilhado.
- A página de pesquisa organiza a produção em áreas como raciocínio e multimodalidade, inteligência documental, áudio, segurança, simulação e robótica, além de publicar os títulos das linhas de física, como os surrogados para turbulência de plasma e escoamento automotivo.
- A peça audiovisual da Discovery é apresentada como uma perspectiva dentro de um trabalho coletivo, com uma cientista da equipe mostrando as ferramentas computacionais.
