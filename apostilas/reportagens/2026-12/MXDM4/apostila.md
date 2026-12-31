# A CRA pode barrar seu produto na Europa, não só multar

_2026-12-31 · reportagem_

Esta apostila explica como montar um SBOM útil dentro do pipeline de CI e conectar esse inventário às obrigações da Cyber Resilience Act (CRA). Você vai entender quais produtos entram no escopo, quando começam os deveres de notificação, como escolher entre SPDX e CycloneDX e como tratar falsos positivos com VEX, KEV e VDR. Também vai conhecer geradores genéricos, específicos de ecossistema e a sbomify-action, com configurações prontas para uso. Depois de ler, conseguirá colocar a geração no build, separar componentes, escolher o formato que o cliente lê e definir um responsável por manter a lista atualizada.

## Como usar esta lista

A lista reúne ferramentas de geração, padrões que acompanham o inventário e regras da CRA que definem quando o documento passa a ser exigido. Ela serve para equipes que distribuem software, oferecem SaaS ou produzem hardware conectado para o mercado europeu, inclusive sem escritório na União. O SBOM é a lista das bibliotecas e versões que compõem o produto distribuído. Ele mostra o que roda em produção e permite aplicar políticas de licença, como bloquear GPL 3 por regra interna.

A CRA é um regulamento europeu e vale diretamente em todos os Estados-membros, sem lei nacional de transposição. Ela exige criar e manter o inventário, sem exigir sua publicação pública. O documento precisa estar correto, guardado e disponível para auditoria. A obrigação de notificar vulnerabilidades ativamente exploradas e incidentes graves pelo artigo 14 começou em 11 de setembro de 2026. A aplicação plena, incluindo as obrigações principais e a marcação CE de cibersegurança, chega em 11 de dezembro de 2027.

Para começar, escolha um produto que você vende para a Europa e trate o SBOM como artefato de build. A geração deve acompanhar cada entrega, porque uma lista desatualizada leva a decisões erradas. O pipeline produz o arquivo, e uma pessoa identificada responde pela leitura, pela correção e pela ação quando chega um alerta.

1. Por onde começar, escolha o produto que você vende para a Europa, separe o que pode ser bloqueado no mercado europeu do que não pode e anote um responsável com nome e sobrenome pelo inventário; o resultado esperado é um escopo inicial e um dono definido.
2. Gere um primeiro SBOM dentro do CI com syft, trivy ou sbomify-action e confira o arquivo produzido; o resultado esperado é sair do zero com um inventário ligado ao build, ainda que a qualidade seja refinada depois.
3. Divida a aplicação em componentes e gere um SBOM para cada um, mesmo que isso produza três ou quatro arquivos; o resultado esperado é separar melhor as dependências em vez de misturar runtime, build e sistema operacional.
4. Escolha o formato conforme quem vai consumir o documento e produza no formato nativo do ecossistema quando houver gerador adequado; o resultado esperado é um SBOM que a outra ponta consegue ler.
5. Aplique VEX às CVEs cuja função vulnerável seu código não alcança e use KEV para ordenar a prioridade; o resultado esperado é reduzir a triagem de falsos positivos sem apagar as evidências da decisão.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## O calendário e o alcance da CRA

O produto alvo da lei é o produto com elementos digitais, definição ampla que cobre software vendido, SaaS entregue e hardware conectado quando chegam ao mercado da União. O risco alcança uma empresa brasileira que vende a clientes europeus, ainda que não tenha estrutura local. Os fabricantes têm dever de notificação, enquanto os stewards de software livre têm regra própria, com início em 11 de dezembro de 2027.

A CRA entrou em vigor em 10 de dezembro de 2024. As regras para os organismos notificados começaram em 11 de junho de 2026, e a notificação obrigatória do artigo 14 passou a valer em 11 de setembro de 2026. Nessa data, o BSI, órgão alemão de segurança, passou a coordenar as notificações; seus poderes de sanção valem a partir de 11 de dezembro de 2027. A aplicação plena em 11/12/2027 também é o marco da marcação CE de cibersegurança.

Violar os requisitos essenciais e as obrigações centrais sujeita o fabricante a multas de até 15 milhões de euros ou 2,5% do faturamento anual global. O bloqueio ou a retirada do produto do mercado europeu pode representar perda comercial maior que o teto financeiro. Petersson resume esse risco na fala segundo a qual, ao descobrir uma violação, seus produtos podem ser bloqueados do mercado europeu.

Fonte: <https://digital-strategy.ec.europa.eu/en/policies/cra-reporting>

## Notificação e os quatro prazos

Os dois gatilhos listados pela Comissão Europeia são vulnerabilidade ativamente explorada e incidente grave, ambos afetando a segurança do produto com elementos digitais. Uma CVE catalogada não é, por si só, prova de exploração ativa. O conhecimento de que existe exploração em curso é o que abre a contagem curta. Sem inventário atualizado, fica difícil estabelecer rapidamente quais componentes do produto estão envolvidos e qual dever se aplica.

Todos os prazos são contados do momento em que você toma conhecimento. O alerta inicial de vulnerabilidade ativamente explorada sai em até 24 horas, e a notificação completa em até 72 horas. O relatório final de vulnerabilidade sai em até 14 dias depois de a medida corretiva estar disponível. O relatório final de incidente grave vem em até um mês.

O fabricante reporta uma só vez pela Single Reporting Platform, ou SRP, mantida pela ENISA, com destino ao CSIRT de sua sede. Esse dever está em vigor desde 11 de setembro de 2026 para os fabricantes abrangidos. A unidade do processo, com um canal único de envio, não reduz a necessidade de internamente decidir rápido se o evento se enquadra em algum gatilho.

Fonte: <https://digital-strategy.ec.europa.eu/en/policies/cra-reporting>

## Outras frentes que pedem inventário

O SBOM não nasce apenas com a legislação europeia. A Ordem Executiva 14028, de 2021, nos Estados Unidos levou quem vende software ao governo americano a fornecer SBOM no processo de compra. A FDA já exige SBOM para equipamento médico vendido nos EUA, e o PCI DSS 4.0 pede inventário de software para quem lida com cartão. Cada regra tem seu território e sua aplicação própria.

A consequência prática para uma empresa é poder reutilizar a mesma capacidade de geração em diferentes contextos comerciais e regulatórios. Um inventário produzido continuamente no CI atende melhor a esses pedidos do que uma lista montada separadamente para cada auditoria. Petersson aposta que SOC 2 e ISO seguirão o mesmo caminho. Essa projeção é uma expectativa dele, não uma norma vigente.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## SPDX

SPDX é o formato mais antigo entre os dois apresentados: nasceu em 2010, na Linux Foundation, com foco em rastrear licenciamento de código-fonte. Petersson o descreve como feito por máquinas, para máquinas, uma característica que pesa quando uma pessoa precisa inspecionar o arquivo diretamente. Ele domina em sistemas operacionais e componentes de baixo nível, e o Docker usa SPDX.

Escolha SPDX quando o cliente, a plataforma ou o firmware que recebe o inventário já trabalha com ele. Esse critério evita produzir um arquivo tecnicamente correto que precisa ser convertido antes de ser consumido. Para um cliente de plataforma ou de firmware, há boa chance de o formato esperado ser SPDX. O destino do documento pesa mais que a preferência individual do time.

- Tecnologia e origem: Formato da Linux Foundation, criado em 2010 para rastreio de licenças.
- Como começar: Gere em SPDX quando o recebedor espera esse formato ou quando o inventário cobre sistema operacional e componentes de baixo nível.
- Codificação: Os dois formatos exportam majoritariamente em JSON; XML é suportado, mas pouco usado.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## CycloneDX

CycloneDX nasceu em 2017 dentro do Dependency-Track, projeto da ServiceNow, com foco original em segurança e análise de dependências. Tende a ser mais legível para pessoas e domina em linguagens que trabalham com lockfile, o arquivo que fixa a versão exata de cada dependência. Em Python, quase todos os dados de SBOM já circulam em CycloneDX.

Para serviços em Python e outros projetos orientados por lockfile, esse formato costuma oferecer o caminho mais curto entre o build e um documento consumido sem adaptação. Os dois formatos fazem praticamente a mesma coisa por caminhos diferentes, então a convergência prática é grande. A decisão deve considerar a adoção do ecossistema e a forma de leitura do cliente.

- Tecnologia e origem: Formato criado em 2017 no Dependency-Track, com origem na análise de segurança e dependências.
- Como começar: Escolha CycloneDX para linguagens com lockfile e confirme com o destinatário se esse formato atende à expectativa dele.
- Versão padrão na sbomify-action: CycloneDX JSON 1.6, que pode ser alterada pela variável SPEC_VERSION.

Fonte: <https://github.com/sbomify/sbomify-action>

## protobom

Protobom é um projeto que propõe uma camada de abstração para exportar o mesmo trabalho em qualquer um dos dois formatos. A proposta permite escrever uma vez e reduzir a dependência do ecossistema de cada cliente. Essa ideia seria útil para um fornecedor que precisa atender destinatários com preferências distintas.

Petersson é cético sobre quando essa camada vai ser amplamente adotada. A prática recomendada hoje é gerar no formato que a outra ponta já lê, em vez de condicionar a entrega a uma adoção futura. Um formato escolhido pelo consumidor resolve a entrega presente sem exigir conversão adicional do lado dele.

- Tecnologia e propósito: Camada de abstração capaz de exportar SBOM em SPDX ou CycloneDX.
- Como começar: Considere o projeto para cenários de exportação para os dois formatos, mas mantenha a entrega atual alinhada ao formato já aceito pelo cliente.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## VEX

Apontar um SBOM para uma ferramenta de análise de vulnerabilidades pode devolver uma longa lista de CVEs. Parte delas é falso positivo para o produto: a falha afeta uma função específica da biblioteca que o seu código nunca chama. A presença da biblioteca é real, mas isso não demonstra que a aplicação seja afetada pela falha naquelas condições.

VEX, de Vulnerability Exploitability eXchange, registra formalmente a declaração de que você conhece a CVE, mas não é afetado. O documento pode ser separado ou embutido no próprio SBOM. Ele mantém a CVE visível e anexa o argumento da análise, evitando que o alerta seja simplesmente apagado sem explicação.

Petersson apresenta VEX como o padrão tangencial mais adotado entre VEX, KEV e VDR, ainda que esteja em estágio inicial e sem um padrão único consolidado. Por isso, documente o processo de decisão: quem analisou, qual condição foi verificada e como a declaração será revisada. Uma afirmação de não afetação precisa acompanhar a evolução do código e do inventário.

- Tecnologia e função: Documento de explotabilidade que justifica por que uma CVE não afeta o produto.
- Como começar: Use VEX para declarar as CVEs que sua aplicação não alcança e registre a decisão também no processo interno.
- Na sbomify-action: O valor vex está disponível para o parâmetro bom-type, cuja variável de ambiente correspondente é BOM_TYPE.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## KEV e VDR

KEV é o catálogo de vulnerabilidades conhecidas como exploradas no mundo real. Ele serve como filtro de prioridade: quando uma entrada aparece no KEV e também no seu inventário, o caso vira pauta imediata. O restante continua sendo analisado, mas deixa de competir no mesmo nível com uma exploração já observada. Esse filtro reduz o trabalho de times pequenos que não conseguem tratar toda a saída de um scanner como emergência.

O KEV também ajuda a ligar prioridade interna e avaliação regulatória, porque exploração conhecida é diferente de simples catalogação. Ainda assim, a presença no catálogo não substitui a verificação do componente e da versão efetivamente presentes no produto. A lista de componentes precisa estar atualizada para que esse cruzamento seja útil.

VDR é o relatório de divulgação de vulnerabilidade. Ele conta ao cliente o que foi encontrado e o que foi feito. SBOM e VEX alimentam principalmente o trabalho interno de análise; o VDR é a peça destinada a quem recebe o produto. Quando chega uma pergunta por e-mail, esse relatório oferece uma resposta escrita sem transformar cada consulta em uma reunião de emergência com o jurídico do cliente.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## syft e trivy

Syft e trivy são ferramentas genéricas indicadas como ponto de partida para gerar SBOM no CI. Elas aceitam quase qualquer entrada e produzem SPDX ou CycloneDX. Sua principal vantagem é permitir sair do zero rapidamente, com geração integrada ao pipeline. A ressalva é a qualidade inferior à de geradores que conhecem profundamente um ecossistema.

Essas ferramentas não entendem a fundo todas as convenções do projeto que varrem. Quando apontadas para um container monolítico, também não conseguem separar claramente as dependências de build das de runtime. O resultado pode funcionar como primeiro inventário e, ainda assim, ser fraco para análise de vulnerabilidades ou licenças.

Use syft ou trivy para colocar a geração no build imediatamente e planeje a migração para o gerador nativo da linguagem. No caso específico da sbomify-action, Syft aparece como gerador de SPDX e como uma das opções de fallback, limitado a SPDX até a versão 2.3 na geração fornecida pela ação.

- Tecnologia: Geradores genéricos compatíveis com SPDX e CycloneDX, indicados para começar dentro do CI.
- Como começar: Inclua um deles no pipeline, gere por componente e migre gradualmente para geradores específicos.
- Limite a conferir: A presença de uma lista de dependências não garante dados completos de fornecedor, licença, descrição e hashes.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## CycloneDX Python

CycloneDX Python é um gerador específico para o ecossistema Python. Ele lê as informações de dependência do projeto e entende melhor o lockfile e as convenções da linguagem. Por isso tende a produzir SBOM de qualidade superior à ferramenta genérica que faz apenas uma varredura ampla.

A ferramenta é especialmente indicada quando você distribui serviços em Python e precisa responder a clientes sobre bibliotecas e versões. Em Python, quase todos os dados de SBOM já circulam em CycloneDX, reduzindo a necessidade de converter o documento para outro formato. Na sbomify-action, cyclonedx-py consta entre os geradores nativos por ecossistema.

A regra prática é procurar primeiro o gerador nativo de cada linguagem. Ele aproveita o conhecimento que o próprio gerenciamento de dependências já tem do projeto, em vez de tentar reconstruir tudo depois que o pacote foi montado. Isso também importa para código escrito com auxílio de agentes de IA: o inventário deve refletir as dependências reais do projeto.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## CycloneDX Cargo

CycloneDX Cargo atende ao ecossistema Rust e aproveita as informações que o gerenciador de pacotes já conhece sobre o projeto. Petersson o coloca junto de CycloneDX Python no grupo de geradores específicos, associados a SBOMs de maior qualidade. A razão é a mesma: a ferramenta entende as convenções e as dependências do ecossistema que está analisando.

Essa geração é útil quando o produto publica binários e o cliente solicita o inventário correspondente. Na sbomify-action, cargo-cyclonedx aparece entre os geradores nativos e Cargo.lock consta na lista de arquivos de bloqueio suportados. Comece gerando a partir do arquivo do projeto em vez de escolher uma varredura de diretório quando existe lockfile. A varredura de diretório continua sendo uma afirmação mais fraca sobre as dependências efetivas.

Fonte: <https://github.com/sbomify/sbomify-action>

## Yocto

Yocto é um projeto de build de sistemas embarcados que já produz SBOM diretamente na compilação. Para obter esse resultado, basta habilitar uma flag. A geração não precisa ser montada como uma etapa separada depois do build, porque o sistema de compilação já dispõe da árvore de dependências usada para montar o sistema.

O inventário aproveitado da compilação é descrito como de alta qualidade. Essa origem evita parte do problema de tentar adivinhar, depois do empacotamento, quais componentes entraram em cada etapa. Se o seu produto nasce em Linux embarcado, verifique primeiro se a saída já produzida pelo Yocto atende ao que você precisa. A sbomify-action também prevê processamento em lote de SBOMs SPDX provenientes de builds Yocto.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## Zephyr

Zephyr é o sistema operacional para dispositivos embarcados apresentado no mesmo grupo de geração integrada à compilação. Com uma flag habilitada, o SBOM sai do build com alta qualidade. Para firmware, isso reduz o trabalho de reconstruir manualmente as dependências depois que a imagem foi produzida.

Hardware conectado que chega ao mercado europeu está no recorte da CRA. Habilitar a geração nativa no firmware é uma ação pequena comparada ao custo de manter uma lista paralela feita à mão. Ela deve continuar acompanhada de revisão humana, atualização a cada entrega e definição de quem responde pelo conteúdo.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## sbomify-action

Sbomify-action é a ação open source mantida pela sbomify para encapsular geradores e automatizar etapas do inventário. Ela roda como GitHub Action, como imagem de container em qualquer CI ou localmente com uvx. A configuração usa variáveis de ambiente e funciona da mesma forma nesses ambientes. Geração, aumento e enriquecimento funcionam sem conta na plataforma sbomify.

A ferramenta escolhe o gerador adequado ao ecossistema e pode encapsular opções nativas, com cdxgen e Syft como fallbacks. Entre os geradores nativos listados estão cyclonedx-py, cargo-cyclonedx, cyclonedx-gomod, cyclonedx-maven, cyclonedx-gradle e cyclonedx-sbt. Ela gera a partir de lock files de 17 ecossistemas, imagens de container ou diretórios, em CycloneDX ou SPDX.

A ferramenta também injeta pacotes ausentes no lockfile, incluindo código vendored, dependências de runtime e bibliotecas de sistema. Na etapa de augmentação, acrescenta metadados de negócio como fornecedor, autores, licenças e fase do ciclo de vida. O enriquecimento consulta fontes como PyPI, crates.io, pub.dev, Conan Center, deps.dev e ecosyste.ms. Há ainda registro de modificações com horários UTC, formando uma trilha de auditoria.

Um scanner comum entrega nome, versão e PURL, mas deixa campos como fornecedor, licença, descrição e hashes vazios. Esses são justamente dados exigidos por referências como NTIA, CISA e CRA. Uma lista bruta de dependências não cumpre automaticamente o papel de um SBOM completo, e a sbomify-action existe para ampliar esse resultado dentro do build.

O preço de delegar a escolha é passar a depender do julgamento da ferramenta. Confira a saída na primeira entrega e mantenha revisão humana. Para as entradas, prefira o lockfile: a varredura de diretório é uma evidência mais fraca.

Fonte: <https://github.com/sbomify/sbomify-action>

## Configuração da sbomify-action no pipeline

![Etapas do assistente interativo da sbomify-action executado localmente.](figuras/16-configuracao-da-sbomify-action-no-pipeli.png)

_Etapas do assistente interativo da sbomify-action executado localmente._

Há dois caminhos rápidos para colocar a ferramenta no pipeline: o assistente interativo ou configuração manual. O assistente deve ser executado na sua máquina, a partir da raiz do repositório, e não dentro do CI. Ele procura lock files, faz a autenticação na sbomify, registra os componentes correspondentes e grava um workflow em .github/workflows/sboms.yml.

A opção manual dispensa conta quando UPLOAD está como false. O exemplo abaixo lê requirements.txt, grava sbom.cdx.json e enriquece os componentes com metadados de registros de pacotes. Para SPDX, defina SBOM_FORMAT como spdx.

Em outro CI, passe as mesmas variáveis ao container. A documentação alerta para manter o mount e o diretório de trabalho em sincronia: os arquivos são gravados relativamente ao diretório de trabalho. Um mount sem o -w correspondente pode deixar o SBOM dentro do container.

1. Execute o assistente com --dry-run quando quiser apenas pré-visualizar o plano, sem alterações na API nem gravação de arquivos; confira a prévia antes de liberar o fluxo com escrita.
2. Use a configuração manual quando quiser controlar diretamente lockfile, arquivo de saída, enriquecimento e upload; o resultado esperado é um sbom.cdx.json enriquecido, sem envio para a plataforma.
3. Em CI baseado em container, monte o repositório em /workspace e mantenha o diretório de trabalho correspondente; o resultado esperado é encontrar o arquivo de saída no repositório após a execução.

```
docker run --rm -it \
  -v "$(pwd):/workspace" \
  ghcr.io/sbomify/sbomify-action \
  sbomify-action wizard
```

Fonte: <https://github.com/sbomify/sbomify-action>

## Exemplo completo: CycloneDX no GitHub Actions

![Fluxo gera SBOM CycloneDX no GitHub Actions sem conta obrigatória.](figuras/17-exemplo-completo-cyclonedx-no-github-act.png)

_Fluxo gera SBOM CycloneDX no GitHub Actions sem conta obrigatória._

Imagine que seu serviço em Python tem requirements.txt e você precisa começar a gerar SBOM a cada execução do GitHub Actions. O bloco abaixo usa CycloneDX como formato, requirements.txt como lockfile e sbom.cdx.json como saída. ENRICH=true adiciona metadados de registros de pacotes, enquanto UPLOAD=false impede o upload para a sbomify.

O resultado esperado é um arquivo CycloneDX produzido no pipeline, sem conta obrigatória. Confira depois se o documento contém os componentes e versões esperados e se os campos de negócio necessários foram preenchidos. Para atender ao destinatário, combine esse resultado com a versão de especificação aceita e com o formato que o cliente solicita.

```
- uses: sbomify/sbomify-action@master
  env:
    LOCK_FILE: requirements.txt
    OUTPUT_FILE: sbom.cdx.json
    ENRICH: true
    UPLOAD: false
```

Fonte: <https://github.com/sbomify/sbomify-action>

## Aumento, enriquecimento e assinatura

O blueprint desenvolvido por um grupo de trabalho da CISA propõe quatro etapas: criação, aumento, enriquecimento e assinatura. Petersson copreside esse grupo ao lado de Ian Dunbar-Hall, da Lockheed Martin, e o documento levou cerca de um ano para ser escrito. Duas regras orientam a recomendação: usar ferramentas open source ou, no mínimo, com código-fonte disponível e sem lock-in, e gerar dentro do CI.

O aumento, ou augmentation, injeta dados que a geração automática não conhece, como informações de fornecedor. É a etapa mais frágil e ainda frequentemente feita com scripts improvisados. Durante o trabalho do grupo, a Lockheed Martin usou scripts com jq para inserir esses dados no JSON. Esse remendo vira dívida quando cada produto exige seu próprio script e a entrega muda toda semana.

Enriquecimento cruza o inventário com informação externa para dar contexto aos alertas. A etapa de aumento, seguida de enriquecimento e assinatura, ainda não tem toda a padronização que a geração alcançou. Na distribuição, a Transparency Exchange API também ainda carece desse mesmo nível de padronização para uso em escala. Enquanto cada fornecedor combina a entrega do seu jeito, pergunte ao cliente como ele espera receber o SBOM.

Cosign entra na assinatura por meio de attestation. Conformidade legal continua dependendo da exatidão, da cobertura e da manutenção do inventário.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## Versões, padrões e exigências do BSI

A versão do formato afeta validação e requisitos contratuais. A sbomify-action gera CycloneDX JSON 1.2 a 1.7 e valida 1.3 a 1.7, com 1.6 como padrão. Para SPDX JSON, gera 2.2 e 2.3 e valida essas mesmas versões, com 2.3 como padrão. SPDX JSON-LD tem suporte de geração apenas para pacotes adicionais e validação de 3.0.0 e 3.0.1.

SPDX 2.2.1 é ISO/IEC 5962:2021, publicado em agosto de 2021 e a única versão de SPDX com número ISO nessa referência. SPDX 3.0 é uma especificação OMG, formal/24-11-01, de março de 2025, não coberta por ISO/IEC 5962:2021. Uma cláusula que menciona o padrão ISO de SBOM pode, portanto, exigir uma escolha de versão específica.

A BSI TR-03183-2 v2.1.0 §4 pede SPDX 3.0.1 ou superior, ou CycloneDX 1.6 ou superior, para SBOMs recém-gerados. SPDX 3 não pode ser extraído diretamente do código pela ação, porque Syft para em 2.3.

Existem duas rotas para produzir SPDX 3.0.1 nessa ferramenta: fornecer um documento existente por SBOM_FILE, para validação e reescrita na versão declarada, ou definir LOCK_FILE como none e listar pacotes em ADDITIONAL_PACKAGES. CycloneDX 1.2 pode ser gerado, mas não é validado porque não há schema 1.2 incluído. Escolha 1.3 ou superior para validação por schema e 1.6 ou superior para ultrapassar o piso do BSI.

Fonte: <https://github.com/sbomify/sbomify-action>

## Cuidados

Não confunda gerar o arquivo com cumprir o dever inteiro. O SBOM precisa estar correto e atualizado, enquanto a obrigação europeia apresentada é criar e mantê-lo, sem publicação geral obrigatória. A distribuição ao cliente, quando solicitada ou necessária ao processo comercial, segue a forma acordada com quem recebe.

Evite o atalho do container único de 2,5 GB. Quando a aplicação inteira é varrida como uma imagem gigante, dependências de runtime, de build e do sistema operacional se misturam. Esse arranjo prejudica tanto análise de vulnerabilidades quanto análise de licenças. Separe em componentes e aceite vários arquivos quando isso representar melhor o produto.

Antes de confiar em scripts de aumento, verifique sua manutenção e a procedência dos dados injetados. Antes de aceitar uma declaração VEX, verifique se o raciocínio continua válido após mudanças de versão ou código. Antes de tratar uma assinatura Cosign como evidência de conformidade, lembre que ela comprova ligação com a chave e o artefato, não a verdade da declaração.

Por fim, controle as versões declaradas pelo documento. SPDX 2.3 atende às escolhas ISO-adjacentes geráveis pela ação, enquanto CycloneDX 1.6 atende ao piso do BSI sem depender de um documento produzido em outro lugar. Confira também se o cliente espera SPDX ou CycloneDX e por qual canal recebe o arquivo.

Fonte: <https://imasters.com.br/noticia/sbom-sai-do-papel-e-vira-peca-central-do-ci-cd-antes-do-prazo-da-cra-europeia>

## Glossário

- SBOM (Software Bill of Materials): inventário dos componentes de software e das versões que compõem um produto.
- CRA (Cyber Resilience Act): Regulamento europeu aplicado diretamente nos Estados-membros, com requisitos para produtos com elementos digitais.
- CI/CD: Esteira que integra, constrói e publica software; nela o SBOM é gerado a cada build ou entrega.
- CVE: Identificador público de uma vulnerabilidade catalogada; sua presença não significa exploração ativa.
- VEX: Documento que declara formalmente a situação de afetação de uma CVE e justifica a conclusão.
- KEV: Catálogo de vulnerabilidades conhecidas como exploradas, usado para priorizar casos urgentes.
- VDR: Relatório que comunica a um cliente o que foi encontrado e quais medidas foram tomadas.
- Lockfile: Arquivo que fixa versões exatas de dependências para que o projeto seja reproduzido.
- SPDX: Formato de SBOM originado no licenciamento de código-fonte e forte em sistemas operacionais.
- CycloneDX: Formato de SBOM com origem na análise de segurança e dependências, forte em ecossistemas com lockfile.
- Attestation: Declaração anexada a um artefato e associada a uma assinatura, usada para rastreabilidade.
- Cosign: Ferramenta usada para assinar a declaração que acompanha o artefato.
- SRP: Single Reporting Platform da ENISA, canal único pelo qual o fabricante reporta às autoridades.
- CSIRT: Equipe responsável por responder a incidentes de segurança, para a qual segue o reporte direcionado.
- BSI: Órgão alemão de segurança que coordena notificações desde 11/09/2026 e terá poderes de sanção a partir de 11/12/2027.

## Para onde ir depois

- Amanhã, escolha um único produto vendido para a Europa e gere o SBOM no CI por componente, com o gerador nativo disponível e no formato que o cliente lê.
- Abra a página oficial da Comissão Europeia sobre obrigações de reporte e transforme os prazos de 24 horas, 72 horas, 14 dias e um mês em um procedimento interno com responsáveis. O endereço é https://digital-strategy.ec.europa.eu/en/policies/cra-reporting.
- Consulte a documentação completa da sbomify-action em https://sbomify.com/sbomify-action/ e os guias de execução em https://sbomify.com/sbomify-action/runtimes/ para adaptar a configuração ao seu CI.
- Pratique com uma CVE conhecida do seu inventário: verifique o componente e a versão, consulte se há exploração conhecida, registre a análise em VEX quando cabível e escreva a versão cliente em linguagem de VDR.
- Feche cada entrega conferindo três pontos: o arquivo foi gerado dentro do pipeline, o inventário reflete os componentes da entrega e o nome do responsável por sua revisão está definido.

## Além do vídeo

- A documentação oficial do repositório lista suporte de entrada a 17 ecossistemas e arquivos específicos como package-lock.json, poetry.lock, uv.lock, pom.xml, go.mod, Cargo.lock, Gemfile.lock e composer.lock.
- A sbomify-action detecta imagens base Chainguard e pode reutilizar o SBOM do publicador em vez de fazer uma varredura.
- A ferramenta oferece detecção automática de informações de controle de versão em plataformas como GitHub Actions, GitLab CI e Bitbucket; DISABLE_VCS_AUGMENTATION=true desliga esse comportamento.
- O enriquecimento inclui hashes de integridade vindos do lockfile e datas CLE de fim de suporte para pacotes de sistema operacional e runtimes acompanhados.
- A ação permite upload para sbomify ou Dependency Track, marcação de versões de produto, attestation com proveniência de build do GitHub e publicação sem token por OIDC no GitHub Actions.
- Pela categoria Documents, a ferramenta publica evidências que o SBOM não carrega, como relatórios de pentest, atestações SOC 2, modelos de ameaça e declarações de conformidade, associados ao mesmo componente e release.
- Além de requirements.txt, a ação lê para Python poetry.lock, Pipfile.lock, uv.lock e pyproject.toml; quando recebe um manifesto acompanhado de lockfile, lê o lockfile correspondente.
- Um manifesto package.json, por exemplo, cede a leitura para package-lock.json quando ambos estão ao lado; a mesma lógica vale para pyproject.toml e poetry.lock.
- O parâmetro bom-type aceita sbom, vex, cbom e hbom, com sbom como valor padrão.
- A especificação SPDX pode ser alterada por SPEC_VERSION ou pela entrada spec-version, e o formato padrão da ação é cyclonedx.
- O repositório apresenta gravação da trilha de auditoria de todas as modificações com timestamps UTC para attestation e conformidade.
- A documentação lista execução em GitLab CI, Bitbucket, Jenkins, CircleCI, Azure DevOps, TeamCity e runners genéricos de container, além de GitHub Actions e execução local.
