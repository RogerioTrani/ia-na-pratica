# Robô perto de gente precisa de prova; IGX Thor já traz parte

_2026-12-01 · reportagem_

Esta apostila explica o anúncio da NVIDIA sobre o Halos, sua plataforma de segurança para IA física, e o chip IGX Thor, que recebeu certificação IEC 61508 da TÜV Rheinland. Você vai entender o que é a plataforma, por que a certificação de terceiros importa para quem integra robôs que trabalham perto de pessoas e o que a Agility, a Boston Dynamics e outras empresas do anúncio já fazem com ela. Ao final, você sabe conferir o que foi afirmado, separar o que é certificado do que é integração em andamento e começar pela documentação oficial da NVIDIA.

## O fato

A NVIDIA apresentou o Halos como a única plataforma de segurança full-stack para IA física, voltada a desenvolvedores que constroem robôs. Segundo o anúncio, ela combina o IGX Thor, uma plataforma de IA industrial de borda, com software de segurança e inspeção do sistema para certificação de terceiros. A proposta é ajudar o desenvolvedor a construir, validar e implantar robôs com mais segurança.

O anúncio também traz a informação central sobre o hardware: o system-on-a-chip IGX Thor recebeu certificação de conformidade com a IEC 61508, atestada pela TÜV Rheinland. A empresa afirma que isso dá às empresas de robótica uma plataforma verificada para escalar suas soluções com mais confiança.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## Por que isso importa

Um robô que trabalha ao lado de pessoas não pode ser apenas rápido e preciso. Ele precisa mostrar que, se algo falhar, o comportamento seguro continua garantido. Antes de ligar uma célula de trabalho em uma fábrica, quem integra o robô costuma ter de reunir provas de que o sistema é seguro. Quando essa prova não existe, a linha pode parar esperando laudo, e cada parada custa caro.

Segurança funcional é o termo para essa garantia de que um sistema reage de forma segura a falhas. A IEC 61508 é uma norma que trata desse assunto em sistemas elétricos e eletrônicos. Quando um componente chega com conformidade a essa norma, o integrador começa com uma base já verificada e concentra o esforço no comportamento específico do seu robô.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## O que é o Halos

![O Halos junta o IGX Thor, o software de segurança e a inspeção do sistema.](figuras/03-o-que-e-o-halos.png)

_O Halos junta o IGX Thor, o software de segurança e a inspeção do sistema._

O Halos não é um chip nem um programa isolado. Ele é uma plataforma que junta três partes: o IGX Thor, que é o hardware de IA industrial para processar na borda, ou seja, perto do robô e não em um servidor distante; o software de segurança; e a inspeção do sistema, que prepara o conjunto para ser avaliado por uma certificadora independente.

O nome full-stack indica que a plataforma cobre as camadas do projeto, do hardware ao software. Na prática, isso quer dizer que o desenvolvedor não precisa montar cada peça de segurança por conta própria. Ele parte de uma base que já foi pensada para ser validada por terceiros, e o trabalho passa a ser mostrar que o seu robô usa essa base corretamente.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## O IGX Thor e a certificação IEC 61508

A certificação citada no anúncio é da IGX Thor, o system-on-a-chip. Isso é importante: ela vale para esse chip, e o anúncio atribui a certificação a ele. O robô completo, com seus atuadores, sensores e a lógica da sua aplicação, precisa ser avaliado no conjunto. O que a certificação do chip entrega é uma base verificada sobre a qual o integrador constrói.

A TÜV Rheinland é a organização que atesta a conformidade. Para quem lê o anúncio, o ponto prático é este: a conformidade declarada cobre o chip, e o restante do sistema continua exigindo validação. Quem integra deve tratar a certificação como ponto de partida, e não como prova final da segurança do robô inteiro.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## Quem já usa: Agility, Boston Dynamics e as implantações citadas

A Agility usa o NVIDIA Isaac Lab e o Isaac Sim para treinar e validar os comportamentos do humanoide Digit em simulação, antes da implantação real. O anúncio cita aplicações de movimentação de materiais na fábrica da Schaeffler na Carolina do Sul e no centro da GXO na Geórgia. A empresa também está integrando Halos e IGX Thor ao sistema de detecção de pessoas do Digit 5, com o objetivo de escalar implantações em manufatura e logística.

A Boston Dynamics integrou o Halos aos seus robôs para dar suporte a operações de armazém ao lado de trabalhadores e de outras máquinas autônomas. Esse é o caso que mostra o uso do Halos em robôs que já operam com gente por perto. Já a integração da Agility com o Digit 5 é descrita no anúncio como em andamento. A diferença importa: uma coisa é a implantação em curso, outra é a segurança já comprovada em toda a operação.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## Outras aplicações citadas no mesmo anúncio

- Agricultura: a Carbon Robotics usa GPUs NVIDIA para identificar e atingir com laser 10.000 ervas daninhas por minuto, sem herbicidas. A empresa relata redução de custo de controle de ervas daninhas de até 80%.
- Agricultura: a Aigen usa o módulo NVIDIA Jetson Orin NX nos seus robôs Element, movidos a energia solar, para controle de ervas daninhas e análise de lavouras, ajudando produtores a reduzir o uso de químicos.
- Agricultura: a Bonsai Robotics usa NVIDIA Cosmos e computação acelerada no Bonsai World, uma aplicação de simulação, para preparar equipamentos agrícolas autônomos para terrenos e condições desconhecidos antes da operação em campo.
- Agricultura: a Burro usa o NVIDIA Isaac Sim junto com dados reais de mais de 800 robôs autônomos implantados em 17 países, para testar e refinar sua autonomia em reboque, transporte e manejo de vegetação.
- Construção: a Caterpillar está adotando o NVIDIA Jetson Thor para assistência ao operador e autonomia em equipamentos de construção, e usa bibliotecas NVIDIA Omniverse para simular e otimizar layouts de fábrica e o fluxo de materiais antes de mudanças no ambiente físico.
- Construção: a Bedrock Robotics usa a plataforma NVIDIA Jetson para rodar modelos de aprendizado de máquina na borda e automatizar equipamentos pesados. A empresa relata implantações de escavadeiras totalmente autônomas em obras comerciais, como inéditas no setor, em Nevada e no Texas, para clientes como Sundt Construction e Zachry Construction Corporation.
- Saúde: a Rovex usa o NVIDIA Jetson AGX Orin em robôs que se acoplam a macas de hospital, reduzindo o esforço físico das equipes de transporte de pacientes. Usa também o Isaac Sim para gerar dados sintéticos e testar cenários hospitalares antes da implantação.
- Saúde: a XRlabs usa o NVIDIA Holoscan, uma plataforma de processamento de sensores em tempo real, e o IGX Thor para combinar vídeo do scope cirúrgico, navegação e imagem em equipamentos cirúrgicos já existentes, com controle do scope sem usar as mãos. O primeiro uso em humano, em neurocirurgia craniana no Lenox Hill Hospital, demonstrou rastreamento de instrumentos, movimento do exoscópio e sobreposição sobre a anatomia do paciente.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## Os números

- IEC 61508: é o nome da norma de segurança funcional citada para a certificação do chip IGX Thor. Ela não é um selo para o robô inteiro; o número diz qual norma foi atendida, não quão seguro é o seu sistema.
- Mais de 100.000 totes: volume de caixas movimentadas na GXO, na unidade da Geórgia, segundo a própria GXO. O número mostra escala de uso, mas não dá taxa de erro, velocidade ou comparação com operação manual.
- Mais de 800 robôs autônomos em 17 países: base de dados reais que a Burro usa para refinar sua autonomia, segundo o anúncio. Mostra o tamanho da frota, não o desempenho de cada robô.
- 10.000 ervas daninhas por minuto: capacidade relatada pela Carbon Robotics. Mede a taxa de identificação e ataque, não o resultado agronômico em cada lavoura.
- Até 80%: redução de custo de controle de ervas daninhas relatada pela Carbon Robotics. É um teto, não uma média, e depende das condições de cada operação.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## O que muda para você

![Com base certificada, a equipe começa pela validação, não pela documentação do zero.](figuras/08-o-que-muda-para-voce.png)

_Com base certificada, a equipe começa pela validação, não pela documentação do zero._

Se você trabalha com automação, o ganho que o anúncio descreve é de ordem de tempo. Quem integra um robô recebe um componente com certificação e inspeção já encaminhadas, sem começar a documentação de segurança do zero. Isso não elimina o trabalho de validação, mas muda onde ele começa.

Exemplo: imagine uma equipe que vai instalar um braço robótico em uma linha onde operadores trabalham ao lado da máquina. Com uma base certificada no chip, a equipe pode dedicar mais esforço a testar como o braço reage quando uma pessoa entra na área de trabalho, que é a parte específica da sua aplicação.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## O que fazer hoje

![Caminho pela página de robótica e pelo artigo oficial da NVIDIA até o trecho sobre o Halos](figuras/09-o-que-fazer-hoje.png)

_Caminho pela página de robótica e pelo artigo oficial da NVIDIA até o trecho sobre o Halos_

1. Abra a página de robótica da NVIDIA em https://www.nvidia.com/en-us/industries/robotics/. Resultado esperado: a página descreve o desenvolvimento de robôs com IA, da simulação à implantação real, em nuvem e na borda, com o NVIDIA Isaac.
2. Leia o artigo oficial no blog da NVIDIA em https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/ e localize a parte sobre o Halos. Resultado esperado: você encontra a descrição do Halos como plataforma de segurança full-stack para IA física e a menção à inspeção para certificação de terceiros.
3. Se o seu projeto usa o IGX Thor, separe o que está certificado (o system-on-a-chip, segundo a IEC 61508 e a TÜV Rheinland) do que ainda precisa de validação (o comportamento do robô na sua aplicação). Resultado esperado: você tem uma lista com dois grupos claros, um para cada coisa.

## O que conferir

- A certificação IEC 61508 citada é do system-on-a-chip IGX Thor. Ela não vale automaticamente para o robô completo.
- A integração da Agility com o Digit 5 é descrita como em andamento. Não trate como concluída a detecção de pessoas do Digit 5 com Halos.
- Os números de volume e de redução de custo vêm de declarações das próprias empresas citadas. Confira o recorte de cada um: em que operação, com qual equipamento e em comparação com o quê.
- A inspeção do Halos prepara o sistema para certificação de terceiros, mas quem decide a conformidade final é a certificadora. Antes de confiar no sistema numa linha real, valide o comportamento do robô na sua aplicação.
- Os casos citados (Schaeffler, GXO, Burro, Carbon Robotics, Bedrock e outros) são exemplos de uso, e não garantia de desempenho em outra operação.

Fonte: <https://blogs.nvidia.com/blog/america-safer-robots-grow-build-produce/>

## Glossário

- IA física: inteligência artificial que controla máquinas que agem no mundo real, como robôs e veículos.
- Halos: plataforma de segurança da NVIDIA para robôs com IA física, que junta hardware, software e inspeção para certificação.
- IGX Thor: plataforma de IA industrial de borda da NVIDIA, usada como base de processamento do robô.
- IA de borda (edge AI): processamento de IA feito no próprio equipamento, perto de onde os dados são gerados, e não em um servidor distante.
- IEC 61508: norma internacional de segurança funcional para sistemas elétricos, eletrônicos e programáveis.
- Segurança funcional: garantia de que um sistema reage de forma segura quando ocorre uma falha.
- TÜV Rheinland: organização de inspeção e certificação que atestou a conformidade do chip IGX Thor.
- Certificação de terceiros: avaliação feita por uma organização independente do fabricante e do integrador.
- Integrador: empresa que monta e configura o robô completo para uma aplicação, combinando componentes de diferentes fornecedores.
- Full-stack: que cobre todas as camadas de uma solução, do hardware ao software.
- Digit: robô humanoide da Agility.
- Isaac Sim e Isaac Lab: ferramentas da NVIDIA para simular e treinar robôs antes de colocá-los em operação.
- Jetson: linha de módulos de computação da NVIDIA para robôs e outros equipamentos embarcados.
- Totes: caixas plásticas usadas para movimentar produtos em armazéns e centros de distribuição.
- Scope: equipamento de visualização usado em cirurgias, como o endoscópio, que traz imagem do interior do corpo.

## Para onde ir depois

- Leia o artigo completo no blog oficial da NVIDIA, que reúne os anúncios sobre robôs, agricultura, construção e saúde.
- Explore a página de robótica da NVIDIA para entender como a simulação com Isaac se liga à implantação real.
- Pratique: escolha uma tarefa de um robô da sua área, liste quem trabalha perto dele e descreva o que precisa ser validado antes da operação.

## Além do vídeo

- Figure: o anúncio cita implantações da empresa com clientes corporativos nos EUA e avanço em robôs domésticos, com uso de computação acelerada da NVIDIA.
- GrayMatter Robotics: integra Isaac Sim, Isaac Lab e Newton à sua plataforma Factory SuperIntelligence, para acabamento de superfícies e jateamento, lixamento e revestimento na Performance Composites e em um programa da HII.
- LG Electronics: implantou o humanoide CLOiD, construído sobre o modelo aberto NVIDIA Isaac GR00T, para manipular e montar peças em uma fábrica de máquinas de lavar no Tennessee.
- Skild AI: usa Isaac Lab e Cosmos para treinar um único cérebro de robô aplicável de braços industriais a quadrupedes e humanoides, e Isaac Lab com Newton para tarefas de precisão como montagem de racks de GPU.
- Windmill AI: usa o modelo aberto NVIDIA Alpamayo 2 Edge para quadrúpedes que navegam em obras, data centers e concessionárias.
