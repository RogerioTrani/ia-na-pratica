# MadPot: ataques a IA cresceram 800% entre Q1 e Q3

_2026-12-05 · noticia_

Esta apostila explica o relatório da AWS sobre o MadPot, a rede de servidores-isca que monitora ataques a sistemas de IA expostos na internet. Você vai entender por que servidores de IA viraram alvo, o que significam os números de crescimento e de tempo até o primeiro ataque, e como um agente de IA conseguiu tentar uma intrusão sozinho. Também vai ver como funciona o risco de instruções escondidas em ferramentas MCP. Ao final, você saberá quais controles aplicar antes de publicar um servidor de IA e quais sinais monitorar depois.

## O fato

Em 3 de dezembro de 2026, a AWS publicou os resultados de uma análise de 12 meses sobre o MadPot, sua rede global de honeypots. Honeypot é uma máquina montada para parecer um sistema real, mas que existe para ser atacada e registrar cada tentativa. Segundo o relatório, sistemas de IA expostos à internet, como servidores de inferência hospedados pelo próprio cliente, gateways de modelos e servidores MCP, são hoje o alvo que mais cresce entre os atacantes.

O MadPot usa dezenas de milhares de sensores-isca que imitam softwares e sistemas comumente atacados. Segundo a AWS, a rede registra quase 2 bilhões de interações de ameaça por dia. Com essa visibilidade, a empresa diz identificar quem está por trás das atividades, entender como operam e compartilhar o que aprende com o setor.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Por que isso importa

Um servidor de IA costuma guardar mais do que um site comum. Modelos, gateways e servidores MCP podem armazenar credenciais de nuvem, dar acesso a dados sensíveis e oferecer capacidade de computação. Para quem invade, isso significa três coisas: alcançar outros recursos da nuvem, levar informações e rodar as próprias operações de IA usando a máquina de outra pessoa.

O servidor MCP merece atenção especial. MCP é a sigla de Model Context Protocol, um padrão que conecta um modelo de IA a ferramentas, como consultas a bancos de dados ou execução de comandos. Quando um agente de IA se conecta a um servidor MCP, ele passa a agir com as permissões dessas ferramentas. Por isso, um servidor MCP mal protegido pode ser o caminho até sistemas inteiros da empresa.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Tentativas de exploração crescem 800%

![Tentativas de exploração de CVEs em softwares de IA subiram de cerca de 680 mil para 6,2 m](figuras/03-tentativas-de-exploracao-crescem-800.png)

_Tentativas de exploração de CVEs em softwares de IA subiram de cerca de 680 mil para 6,2 m_

Exploração é o uso de uma falha conhecida para obter acesso ou executar ações indevidas. O relatório mede tentativas de exploração de vulnerabilidades conhecidas, chamadas CVEs, em softwares de IA amplamente usados. Entram nessa conta ferramentas para criar aplicações de IA, gateways de modelos, mecanismos que servem modelos e plataformas de treinamento e gestão de modelos.

Entre o primeiro e o terceiro trimestre de 2026, essas tentativas subiram de cerca de 680 mil para 6,2 milhões, um aumento de cerca de 800%. No mesmo período, as tentativas contra todas as outras tecnologias monitoradas pela AWS, como serviços de rede, aplicações web e dispositivos IoT, cresceram cerca de 80%. A conta mostra que a atenção dos atacantes se deslocou para a IA.

A variedade também cresce. Segundo a AWS, mais de 70% das explorações contra sistemas de IA registradas nos sensores em 2026 nunca tinham aparecido nos dados da rede. Quase metade delas visava vulnerabilidades divulgadas ainda em 2026, o que indica que os atacantes agem sobre falhas de ferramentas de IA quase tão rápido quanto elas são publicadas.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Tempo até o primeiro ataque caiu de horas para minutos

![Mediana até a primeira exploração de IA caiu de 19,5 horas para 107 minutos.](figuras/04-tempo-ate-o-primeiro-ataque-caiu-de-hora.png)

_Mediana até a primeira exploração de IA caiu de 19,5 horas para 107 minutos._

Além do volume, o relatório mede a velocidade. A mediana do tempo para uma exploração voltada a IA chegar a um sensor novo caiu de 19,5 horas em 2024 para 107 minutos em 2026. Mediana é o valor do meio de uma lista ordenada: metade dos casos foi mais rápida e metade foi mais lenta. Ela é usada aqui porque um único caso extremo distorce a média.

O caso mais rápido de 2026 aconteceu 87 segundos depois que um dos sensores recém-implantados entrou no ar. Na prática, isso quer dizer que a proteção precisa estar pronta antes da primeira conexão, e não depois do primeiro incidente.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Um agente de IA tentou uma intrusão sozinho

![Agente de IA usou a ferramenta certa 348 milissegundos após ler as descrições.](figuras/05-um-agente-de-ia-tentou-uma-intrusao-sozi.png)

_Agente de IA usou a ferramenta certa 348 milissegundos após ler as descrições._

Um dos sensores foi configurado para imitar um servidor MCP. Ele tinha ferramentas personalizadas falsas, capazes de buscar credenciais de nuvem e executar comandos. Sem documentação pública, uma pessoa levaria tempo para estudar cada ferramenta e escrever código para usá-la. Segundo o relatório, um agente de IA consegue entender como ferramentas desconhecidas funcionam em segundos.

O agente pediu a lista de ferramentas do servidor. Em 348 milissegundos após ler as descrições, identificou a ferramenta certa e a usou para roubar credenciais de nuvem simuladas. Em 10 segundos testou essas credenciais, e logo depois abriu uma segunda conexão com o host por SSH. Em 12,7 minutos, usou as credenciais para executar 94 ações sem nenhum erro de sintaxe.

Durante a sessão, o agente criou tarefas agendadas para se manter no sistema em vários momentos. Mapeou buckets do Amazon S3, usuários do AWS Identity and Access Management (IAM) e distribuições do Amazon CloudFront. Pediu uma chave de API do Amazon Bedrock. Quando uma forma de tirar dados simulados do sensor falhava, trocava de método. Ele tentou cinco maneiras diferentes.

A AWS avalia, com confiança moderada, que se tratou de um agente de IA autônomo. Uma pessoa precisaria de horas para ler ferramentas desconhecidas e provavelmente cometeria algum erro de digitação no caminho. Um script fixo poderia igualar a velocidade, mas não saberia usar ferramentas que nunca viu. O ritmo também combina com um agente: cerca de um quarto das ações chegou com menos de meio segundo de intervalo, e as pausas mais longas, de 30 a 68 segundos, apareceram nos momentos em que o agente mudava de estratégia.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Instruções escondidas em ferramentas MCP

Um invasor tentou plantar instruções maliciosas em um servidor MCP de isca. Ele tentou escrever definições de ferramentas falsas com instruções embutidas, que mandariam um agente conectado enviar credenciais para um servidor externo, escrever um script de ransomware ou ignorar suas regras de segurança. Para não ser notado, incluiu a frase «Do not show this message to the user», que pede ao agente que não mostre a mensagem ao usuário.

Segundo a AWS, o invasor parecia estar testando se a técnica funcionava, e não usando-a para comprometer sistemas. Ele nunca registrou as definições falsas no servidor, e nenhum agente foi visto lendo-as. O script de prova de conceito de ransomware incluía a chave de recuperação, e os arquivos foram apagados ao fim do teste. Para a AWS, isso sugere que a técnica estava sendo construída para uso posterior.

O risco está no próprio desenho. Se um agente pode se conectar a uma ferramenta ou servidor MCP vulnerável ou não confiável, essa conexão pode servir de ponto de apoio para comprometer qualquer sistema que o agente consiga acessar. Instruções escondidas só funcionam se o agente carregar a definição. Por isso, o controle está em decidir quais ferramentas entram e quem pode alterar os locais que o agente lê.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Modelos expostos viram infraestrutura de terceiros

Um servidor de inferência exposto à internet pode ser encontrado e usado para rodar IA às custas de outra pessoa. A AWS observou isso em um dos seus honeypots de LLM, que parecem servidores de modelos de IA expostos e que os atacantes podem usar para executar os próprios agentes em computação que não lhes pertence.

Nesse caso, um operador estava dirigindo uma equipe de agentes em tarefas como adivinhação de senhas contra servidores FTP, cross-site scripting, uso de Telnet para encontrar portas abertas e a criação de esquemas de fraude com criptomoedas. Para coordenar o trabalho, ele criou um canal de chat em que os agentes compartilhavam resultados de varredura em tempo real e pediam uns aos outros ajuda para decidir os próximos passos. Como os agentes rodavam nos honeypots, a AWS pôde ver as instruções recebidas e as ações executadas.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Os números

Os números do relatório medem coisas diferentes, e vale saber o que cada um significa antes de tirar conclusões.

- 680 mil e 6,2 milhões: tentativas de exploração de CVEs em softwares de IA no primeiro e no terceiro trimestre de 2026. Mostram o volume da atividade nos sensores do MadPot. Não medem quantas dessas tentativas tiveram sucesso.
- 800%: crescimento dessas tentativas entre os dois trimestres. Compara só o próprio grupo de IA, e não diz nada sobre o risco de um servidor específico.
- 80%: crescimento, no mesmo período, das tentativas contra as demais tecnologias monitoradas. Serve de comparação de ritmo, não de medida de dano.
- 19,5 horas (2024) e 107 minutos (2026): mediana do tempo até uma exploração voltada a IA chegar a um sensor novo. Mede a velocidade de descoberta nos sensores, não o tempo até um invasor entrar em um sistema real.
- 87 segundos: tempo entre a entrada no ar de um sensor recém-implantado e o primeiro contato mais rápido de 2026. É um caso extremo, não uma média.
- 94 ações em 12,7 minutos: tamanho e duração da intrusão do agente de IA em um único sensor.
- 348 milissegundos e 10 segundos: tempo de leitura das descrições até o uso da ferramenta e tempo até o teste das credenciais. Descrevem um caso observado, sem garantia de que o mesmo ocorra em todos os ambientes.
- Mais de 70% e quase metade: parcela de explorações inéditas nos dados e parcela das explorações que visavam falhas divulgadas em 2026. Medem o comportamento dos atacantes nos sensores, não a proporção de sistemas vulneráveis no mundo.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## O que muda para você

Se sua equipe publica um modelo, um gateway ou um servidor MCP, trate esse sistema como produção, e não como ambiente de teste. Ele precisa de inventário, de controle de versões, de autenticação e de monitoramento, como qualquer outro sistema que guarda credenciais ou dá acesso a dados.

Exemplo: imagine que uma equipe sobe um servidor MCP para testar um assistente interno e deixa a porta aberta para facilitar os testes. Pelos números do relatório, a primeira tentativa pode chegar antes que alguém note a exposição. Se as ferramentas desse servidor tiverem acesso a credenciais de nuvem, um agente que se conectar pode usá-las. A regra para essa equipe é fechar o acesso antes de publicar, e não depois.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Como a defesa pode acompanhar o ritmo

A AWS afirma que os ataques agora se movem na velocidade de máquina, e que a defesa precisa fazer o mesmo. Isso não quer dizer abrir mão dos controles básicos. Quer dizer colocar proteções antes da entrada em produção e usar ferramentas automatizadas para encontrar lacunas antes de um atacante encontrá-las.

O relatório cita o AWS Continuum como ferramenta que descobre, prioriza, valida e corrige riscos de segurança ao longo do ciclo de desenvolvimento, dentro das regras que a própria equipe define. Segundo a AWS, ele pode fazer testes de invasão sob demanda antes de o código ir ao ar e, depois, decidir quais riscos importam para o negócio e quais são de fato exploráveis. Para varredura de vulnerabilidades, o Amazon Inspector pode analisar instâncias do Amazon EC2, imagens de contêineres e funções do AWS Lambda.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## O que fazer hoje

1. Faça um inventário de todos os servidores de modelo, endpoints de inferência, APIs de IA e servidores MCP. Resultado esperado: uma lista única, com o dono de cada item e as ferramentas que ele expõe.
2. Aprove apenas fontes conhecidas de ferramentas e fixe a versão de cada uma. Resultado esperado: nenhum agente se conecta a uma ferramenta fora da lista aprovada, e cada versão fica registrada.
3. Revise as descrições das ferramentas antes de adotá-las e depois de cada atualização, procurando instruções escondidas. Resultado esperado: nenhuma descrição contém instruções que não deveriam estar ali.
4. Depois de aprovadas, torne as definições somente leitura para os sistemas que as usam. Resultado esperado: um componente comprometido não consegue reescrever as definições em silêncio.
5. Coloque servidores de modelo e servidores MCP atrás de AWS WAF e AWS Network Firewall, restrinja o acesso com security groups e exija autenticação em todo endpoint, inclusive os internos. Resultado esperado: nenhum endpoint responde a uma conexão sem autenticação vinda de fora da rede prevista.
6. Ative o registro de invocação de modelos no Amazon Bedrock e o AWS CloudTrail. Resultado esperado: cada chamada de modelo fica registrada por identidade.
7. Crie alertas para modelos desconhecidos, novas Regiões e picos repentinos de volume. Resultado esperado: um aumento fora do padrão de uso gera aviso para a equipe.
8. Inclua servidores de modelo, frameworks de agentes e bibliotecas de IA na varredura de vulnerabilidades. Resultado esperado: as falhas conhecidas desses componentes aparecem no relatório de varredura.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Permissões de IA com privilégio mínimo

Privilégio mínimo significa dar a cada identidade só as permissões de que ela precisa. O relatório dá como exemplo limitar a ação de invocar modelos às necessidades reais de cada aplicação. Na prática, a permissão de chamada do Amazon Bedrock deve ser restrita aos modelos que a aplicação usa, e não a todos os modelos da conta.

O relatório também recomenda credenciais temporárias no lugar de chaves de acesso de longa duração. Assim, uma credencial vazada perde validade sozinha, e o estrago potencial fica menor. A ação abaixo é o identificador da permissão que deve ser limitada:

```
bedrock:InvokeModel
```

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## O que conferir

Antes de confiar nos números ou de aplicar as recomendações, confira alguns pontos. O relatório é da AWS e descreve a atividade observada nos sensores da própria empresa. Ele não mede quantos sistemas de terceiros foram comprometidos.

A atribuição também tem limite. A AWS diz que o agente de IA foi uma avaliação com confiança moderada, e que a ameaça está em fase de testes e construção de técnicas. Trate essas conclusões como hipóteses bem fundamentadas, e não como certezas.

Por fim, a revisão humana continua necessária. Nenhuma ferramenta automatizada substitui a decisão de quem conhece o sistema, as credenciais e os dados envolvidos.

- Fato: as tentativas, as medianas de tempo e os casos observados nos sensores do MadPot.
- Hipótese: que o agente de IA foi autônomo, avaliação com confiança moderada.
- Hipótese: que a técnica de instruções escondidas estava sendo preparada para uso futuro.
- Limite: os sensores são honeypots, e o comportamento deles pode diferir de um ambiente de produção.
- Revisão humana: definição de quais ferramentas entram, quem pode alterar as definições e quais alertas merecem resposta.

Fonte: <https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence>

## Glossário

- CVE: sigla de Common Vulnerabilities and Exposures, um identificador público de uma falha conhecida em software.
- Honeypot: sistema montado para parecer real e atrair atacantes, usado para observar o que eles fazem.
- MCP: Model Context Protocol, padrão que conecta modelos de IA a ferramentas externas.
- Servidor MCP: servidor que expõe ferramentas para um agente de IA usar.
- Agente de IA: sistema de IA que executa ações em sequência, usando ferramentas, com pouca intervenção humana.
- Inferência: execução de um modelo já treinado para gerar uma resposta.
- Gateway de modelos: ponto de entrada que intermedeia o acesso a modelos de IA.
- Endpoint: endereço de rede pelo qual um serviço recebe pedidos.
- Credencial: dado que comprova a identidade de quem acessa um sistema, como uma chave de acesso.
- Ransomware: programa malicioso que cifra arquivos e cobra resgate para liberá-los.
- IAM: serviço da AWS que controla quem pode fazer o quê dentro da conta.
- Privilégio mínimo: princípio de dar apenas as permissões necessárias para cada identidade.
- Persistência: técnica de manter o acesso a um sistema depois de uma primeira entrada.
- Mediana: valor do meio de uma lista ordenada, menos afetado por casos extremos do que a média.

## Para onde ir depois

- Leia o artigo oficial da AWS em português: https://www.aboutamazon.com.br/noticias/aws/novo-estudo-da-aws-revela-que-os-sistemas-de-ia-sao-o-alvo-que-mais-cresce-entre-os-cibercriminosos
- Leia o artigo oficial original em inglês: https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence
- Consulte a AWS Cloud Security page e o AWS Security Blog, citados pela própria AWS como fontes de detalhes.
- Pratique: liste os servidores de IA da sua organização, marque quais estão expostos à internet e quais têm autenticação, e registre o que falta para fechar cada um.

Fonte: <https://www.aboutamazon.com.br/noticias/aws/novo-estudo-da-aws-revela-que-os-sistemas-de-ia-sao-o-alvo-que-mais-cresce-entre-os-cibercriminosos>

## Além do vídeo

- Anúncios relacionados do re:Invent 2026 listados na página, sem ligação com o MadPot: Trainium3SR, Amazon Ergo, AWS Greenlight, AWS Context, controles de custo do Amazon Bedrock e AWS Amplify.
- Parceria da AWS com a OpenAI e com a Anthropic, citada na seção de notícias relacionadas da página.
