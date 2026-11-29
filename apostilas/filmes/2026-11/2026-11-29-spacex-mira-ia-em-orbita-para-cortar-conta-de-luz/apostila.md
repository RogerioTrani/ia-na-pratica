# SpaceX mira IA em órbita para cortar conta de luz

_2026-11-29 · filme_

Esta apostila explica por que a computação de IA em órbita é uma proposta de engenharia, e não só uma ideia de ficção científica. Você vai entender os cinco obstáculos principais: energia solar, calor no vácuo, radiação nos processadores, comunicação por laser e escala de milhares de satélites. Também vai ver o que Google e SpaceX já anunciaram, quais datas e números têm base oficial e o que ainda é plano declarado. Ao final, você saberá separar fato confirmado de hipótese e onde ler a documentação de cada projeto.

## O contexto

A demanda por IA cresceu muito nos últimos anos, e treinar e rodar modelos consome uma quantidade grande de eletricidade. Esse consumo pesa na conta de energia e depende da rede elétrica terrestre, que tem limites de capacidade e de expansão.

A proposta de levar computadores de IA para o espaço parte de uma pergunta simples: e se o processamento fosse feito onde há energia solar constante? Em órbita, um satélite pode captar luz solar sem a interferência da atmosfera, o que torna a ideia atraente do ponto de vista energético.

Mas a energia é só o primeiro passo. Um data center espacial enfrenta problemas que não existem na Terra, como calor, radiação, comunicação entre máquinas e manutenção de milhares de unidades. Entender esses obstáculos em ordem é a forma mais clara de avaliar o projeto.

## Energia: a primeira exigência

![Antes, o computador puxa energia da rede terrestre; depois, o satélite gera a própria ener](figuras/02-energia-a-primeira-exigencia.png)

_Antes, o computador puxa energia da rede terrestre; depois, o satélite gera a própria ener_

Computadores de IA consomem eletricidade em larga escala. Para rodar esses equipamentos no espaço, a proposta prevê colocá-los em satélites equipados com painéis solares grandes, que convertem a luz do Sol em eletricidade.

A lógica é deslocar o consumo: em vez de puxar energia da rede terrestre, o satélite gera a própria energia a partir do Sol. O objetivo declarado é reduzir parte da dependência da infraestrutura elétrica da Terra.

Ter energia resolve a alimentação, mas não resolve o que acontece com ela depois. Quase toda a eletricidade consumida por um processador vira calor, e esse calor precisa sair do equipamento. É por isso que o próximo obstáculo é térmico.

## Calor: o problema do vácuo

Na Terra, o calor de um computador sai por condução, quando o metal passa energia para o ar e para outras peças, e por convecção, quando o ar quente se move e leva o calor embora. No espaço, não há ar. Sem ar, nenhuma dessas duas formas funciona.

O único caminho que resta é a radiação infravermelha. Um corpo quente emite calor como onda, e é assim que um satélite precisa rejeitar o excesso de energia. Para isso, a engenharia usa radiadores implantáveis (deployable radiators), estruturas que se abrem após o lançamento e dissipam o calor direto para o espaço. Também são usados tubos de calor (heat pipes), que transportam o calor dos componentes até essas superfícies.

Por isso, resfriar um computador em órbita pode ser mais difícil do que na Terra. A intuição de que o frio do espaço resolveria o problema não se sustenta: o frio está lá, mas sem um meio para conduzir ou convectar o calor, o que conta é ter uma superfície grande o bastante para irradiá-lo. Quanto mais calor o processador gera, maior precisa ser essa superfície.

Fonte: <https://www.nasa.gov/smallsat-institute/sst-soa/thermal-control/>

## Radiação: a ameaça aos processadores

Fora da atmosfera, os equipamentos ficam expostos a partículas energéticas de origem cósmica. Quando uma dessas partículas atinge um processador, ela pode provocar bit-flips, que são inversões aleatórias de bits causadas por radiação cósmica. Um bit que vira de 0 para 1 (ou o contrário) pode alterar um cálculo sem que ninguém perceba.

A resposta combina três frentes: blindagem, para reduzir a quantidade de partículas que chega aos componentes; redundância, para que um componente possa cobrir o erro de outro; e sistemas de correção de erro, conhecidos como ECC (Error-Correcting Code), que detectam e corrigem bits invertidos automaticamente.

Essa camada de proteção é um custo escondido. Ela aumenta peso, complexidade e preço de cada satélite, e precisa funcionar por anos sem manutenção direta. Para quem avalia a proposta, este é um dos pontos que mais separam um protótipo de um sistema de produção.

## Comunicação: transformar satélites em uma máquina

Um satélite isolado com um processador é só um computador em órbita. Para que milhares deles funcionem como um sistema único, eles precisam trocar dados entre si. A proposta usa enlaces ópticos a laser entre os satélites, que transmitem informação por feixes de luz em altíssima velocidade.

Esse vínculo muda a natureza do projeto. Sem ele, cada satélite processa suas tarefas separadamente. Com ele, a carga de trabalho pode ser distribuída, e a constelação passa a se comportar como um único data center.

Na prática, o laser entre satélites exige alinhamento preciso e movimento coordenado, porque todos estão em órbita e se deslocam em velocidade alta. Quanto mais satélites, mais enlaces precisam ser mantidos.

Fonte: <https://research.google/blog/exploring-a-space-based-scalable-ai-infrastructure-system-design/>

## Escala: colisões, reposição e logística de frota

Fabricar e lançar milhares de satélites é um desafio. Manter todos eles operando é outro. É preciso evitar colisões entre eles e substituir os que apresentarem defeito. Por isso, a proposta depende de foguetes reutilizáveis, que reduzem o custo de colocar satélites em órbita, e de sistemas automatizados de navegação.

A Starlink opera em produção um sistema autônomo de prevenção de colisão a bordo. Quando a probabilidade de colisão passa do limiar de segurança, o satélite executa uma manobra automatizada com propulsores iônicos. Segundo a SpaceX, são mais de 1.000 manobras automatizadas por dia.

Complementa esse sistema a plataforma Stargaze, de consciência situacional espacial, que ajuda a acompanhar o que está em órbita ao redor de cada satélite. Sem esse conhecimento contínuo, não há como decidir quando desviar. Quando o assunto é escala, a discussão deixa de ser só de desenho e passa a ser de logística de frota.

Fonte: <https://space-safety.starlink.com/docs/space-safety-articles/starlink_cola_conops/>

## Quem está nisso: Google e SpaceX

O Google Research apresentou o Project Suncatcher, uma iniciativa para infraestrutura de IA movida a energia solar em órbita terrestre baixa. A proposta usa chips TPU, unidades de processamento desenvolvidas pelo Google para IA, e links ópticos a laser entre satélites. Segundo o anúncio, a iniciativa foi anunciada em novembro de 2025 e teve um protótipo colocado em órbita em 2026.

A SpaceX apresentou o Projeto Starmind, com uma constelação de satélites alimentados por energia solar para atuar como data centers de IA em órbita. A FCC, agência reguladora de comunicações dos Estados Unidos, autorizou o projeto em novembro de 2026.

Os dois projetos têm o mesmo objetivo declarado: reduzir a dependência da rede elétrica terrestre. Eles diferem em detalhes técnicos e em estágio de execução, e vale ler cada documentação separadamente antes de comparar.

Fonte: <https://research.google/blog/exploring-a-space-based-scalable-ai-infrastructure-system-design/>

## Como funciona na prática

Imagine que você faz uma pergunta no celular para um assistente de IA. Em um cenário como o descrito, o pedido não seria processado em um galpão na sua cidade, e sim por computadores em satélites a centenas de quilômetros de altitude.

O caminho da pergunta passa por enlaces entre satélites, que distribuem o trabalho, e depois volta para a Terra com a resposta. Cada etapa depende dos obstáculos anteriores: a energia vem do Sol, o calor sai por radiadores, os bits são protegidos contra radiação e os satélites se comunicam por laser.

Para você, a diferença seria a origem do processamento. A resposta continuaria chegando pelo mesmo tipo de conexão, mas parte da carga de cálculo sairia da rede elétrica terrestre.

## Linha do tempo

- Novembro de 2025: o Google anuncia o Project Suncatcher, iniciativa de infraestrutura de IA movida a energia solar em órbita.
- 2026: o protótipo do Project Suncatcher é colocado em órbita.
- Novembro de 2026: a FCC autoriza o Projeto Starmind, da SpaceX, com uma constelação de satélites solares para atuar como data centers de IA em órbita.

## Quem ganha e quem perde

Em tese, quem mais ganha com a proposta são as empresas que operam IA em grande escala e pagam caro pela energia consumida. Se parte da carga for levada para órbita, a dependência da rede elétrica terrestre diminui, o que pode aliviar custos e limites de expansão.

Também ganham as empresas que dominam lançamento, fabricação de satélites e operação de frotas, porque o projeto depende dessas capacidades em escala.

Quem assume riscos são as empresas que investem em engenharia pesada antes de ver a operação funcionar. Calor, radiação, comunicação e colisões exigem soluções caras e testadas por anos. O custo de um erro, em órbita, é alto e difícil de corrigir.

## O que ainda não se sabe

- Fato confirmado: a Starlink opera hoje um sistema autônomo de prevenção de colisão a bordo, com mais de 1.000 manobras automatizadas por dia segundo a SpaceX.
- Fato confirmado: a FCC autorizou o Projeto Starmind em novembro de 2026.
- Plano declarado: a constelação do Starmind como data center de IA em órbita ainda é uma proposta, e não uma operação em funcionamento.
- Plano declarado: a aplicação de IA em órbita, com ganho real de energia e de custo na Terra, ainda depende de execução e de resultados que o público ainda não tem.
- Cuidado com comparações: o Project Suncatcher e o Starmind são iniciativas diferentes, com estágios e documentações distintos. Cada número vale só para o projeto que o divulgou.
- Revisão humana: antes de citar datas, números ou capacidades técnicas, confira na documentação oficial de cada empresa.

## O que você pode fazer

1. leia a seção 7.0 Thermal Control da NASA, sobre controle térmico de pequenos satélites. Resultado esperado: você consegue explicar por que a radiação infravermelha é o caminho para o calor no vácuo.
2. leia a documentação de prevenção de colisão da Starlink. Resultado esperado: você identifica o que o sistema faz automaticamente e quando ele aciona uma manobra.
3. leia a página do Stargaze, da Starlink. Resultado esperado: você entende a diferença entre o sistema de prevenção de colisão e a consciência situacional espacial.
4. leia a publicação do Google Research sobre o Project Suncatcher. Resultado esperado: você diferencia o protótipo em órbita das ideias de longo prazo.
5. leia a página oficial do Starmind, da SpaceX. Resultado esperado: você separa a autorização da FCC do que ainda é plano de constelação.

## Glossário

- Bit-flip: inversão aleatória de um bit, quando um 0 vira 1 ou o contrário, geralmente causada por partícula de radiação.
- ECC (Error-Correcting Code): código de correção de erro que detecta e corrige bits invertidos automaticamente.
- Radiação infravermelha: forma de emitir calor como onda, a única que um satélite usa para se resfriar no vácuo.
- Radiador implantável (deployable radiator): superfície que se abre após o lançamento para dissipar calor por radiação infravermelha.
- Tubo de calor (heat pipe): componente que transporta calor de um ponto a outro, levando-o até os radiadores.
- Convecção: transporte de calor pelo movimento de um fluido, como o ar, que não existe no vácuo.
- Enlace óptico a laser: conexão que transmite dados por feixes de luz entre dois pontos, aqui entre satélites.
- TPU (Tensor Processing Unit): chip desenvolvido pelo Google para processar cargas de IA.
- Órbita terrestre baixa: órbita relativamente próxima da superfície da Terra, usada por grande parte dos satélites.
- Propulsor iônico: motor que gera empuxo expelindo íons, usado para ajustar a posição de satélites.
- Consciência situacional espacial: conhecimento contínuo sobre objetos em órbita e os riscos de aproximação entre eles.
- FCC (Federal Communications Commission): agência reguladora de comunicações dos Estados Unidos.
- Data center: instalação com grande número de computadores para armazenar e processar dados.
- Constelação: conjunto de satélites que trabalham juntos como um sistema.

## Para onde ir depois

- Leia a documentação oficial da SpaceX sobre prevenção de colisão da Starlink (https://space-safety.starlink.com/docs/space-safety-articles/starlink_cola_conops/) e a plataforma Stargaze (https://starlink.com/updates/stargaze).
- Leia a publicação do Google Research sobre infraestrutura de IA espacial (https://research.google/blog/exploring-a-space-based-scalable-ai-infrastructure-system-design/) e os fatos oficiais do Project Suncatcher (https://blog.google/innovation-and-ai/models-and-research/google-research/google-project-suncatcher-facts/).
- Leia a página oficial do Projeto Starmind, da SpaceX (https://www.spacex.com/spacexai/starmind).
- Estude controle térmico de satélites na seção 7.0 da NASA (https://www.nasa.gov/smallsat-institute/sst-soa/thermal-control/).
- Pratique: escreva, com suas palavras, por que o calor é o principal desafio do vácuo e por que a radiação infravermelha resolve parte dele.

## Além do vídeo

- Documentação da SpaceX sobre o sistema de detecção e remediação de colisões, em https://www.spacex.com/technology/cdra/, que trata do mesmo tema de colisões em outros termos.
- Artigo da NASA sobre computação espacial alimentada por energia solar, em https://science.nasa.gov/jetpropulsion-lab/solar-powered-space-computing-challenges-and-opportunities/, com desafios e oportunidades desse tipo de sistema.
- Relatório da Google DeepMind sobre o consumo de energia da IA, em https://deepmind.com/research/publications/deepmind-ai-impact-report/, com contexto sobre a demanda energética que motiva a proposta.
