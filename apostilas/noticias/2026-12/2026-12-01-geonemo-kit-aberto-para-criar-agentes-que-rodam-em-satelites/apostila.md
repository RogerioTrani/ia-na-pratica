# GeoNeMo: kit aberto para criar agentes que rodam em satélites

_2026-12-01 · noticia_

A NVIDIA abriu o GeoNeMo, um kit para criar agentes de IA geoespacial que podem rodar em satélites, em vez de depender só do processamento no solo. Ele serve para quem trabalha com dados de satélite em missões de tempo crítico, como detecção de incêndio e resposta a desastres. Depois de ler, você vai entender o problema do atraso entre a imagem e a decisão, quais são as peças do kit e o que cada uma faz. Também vai saber quais empresas e instituições estão testando a tecnologia e o que ainda é exploração, e não uso consolidado.

## O fato

A NVIDIA anunciou o GeoNeMo, um kit aberto para desenvolvedores criarem modelos fundacionais e agentes geoespaciais. O objetivo é acelerar a análise de dados de satélite tanto em ambientes de solo quanto em ambientes orbitais. Segundo o anúncio oficial, o kit foi pensado para missões de tempo crítico, como detecção de incêndios florestais e resposta a desastres.

Os dados de satélite ajudam comunidades a detectar incêndios, acompanhar plantações e responder a desastres. O problema, segundo a própria NVIDIA, é que transformar essas observações em informação útil pode levar horas ou dias, atrasando a resposta e colocando vidas em risco.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## Por que isso importa

![Do dado de satélite até a decisão: baixar, processar, interpretar e decidir.](figuras/02-por-que-isso-importa.png)

_Do dado de satélite até a decisão: baixar, processar, interpretar e decidir._

Uma imagem de satélite é um dado bruto. Para virar alerta, ela precisa ser baixada, processada e interpretada, e então alguém precisa decidir o que fazer. Hoje, boa parte desse caminho acontece em computadores no solo. Cada etapa soma tempo, e em um incêndio que cresce rápido, horas de espera podem tirar o valor da informação.

A ideia por trás do GeoNeMo é encurtar esse caminho. Se o agente de IA roda no próprio satélite, a análise pode começar onde o dado é gerado, sem esperar que tudo seja enviado ao solo para depois ser processado. Esse conceito é conhecido como computação de borda, ou edge computing: processar perto da origem do dado. No caso espacial, a origem é a própria órbita.

## O que é o GeoNeMo

![O GeoNeMo como centro, ligado a quatro grupos de componentes.](figuras/03-o-que-e-o-geonemo.png)

_O GeoNeMo como centro, ligado a quatro grupos de componentes._

O GeoNeMo não é um modelo pronto. É um conjunto de ferramentas para construir modelos e agentes. O anúncio lista quatro grupos de componentes: habilidades e ferramentas para agentes, bibliotecas aceleradas para processamento geoespacial e de radar, um design de referência e ferramentas de ajuste de modelo.

Na prática, isso quer dizer que o kit ajuda a montar as partes de uma solução. Um agente precisa de ferramentas para agir, uma base para processar os dados e um modelo adaptado ao tipo de tarefa. O GeoNeMo reúne essas peças em um só lugar.

- Habilidades e ferramentas de agente: funções que o agente usa para executar tarefas sobre os dados.
- Bibliotecas aceleradas: cuGeo e cuRF, para processamento geoespacial e de radar.
- Design de referência: uma arquitetura de exemplo para montar a solução.
- Ferramentas de ajuste de modelo: adaptam modelos fundacionais a tarefas específicas de IA geoespacial.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## cuGeo e cuRF

O anúncio cita duas bibliotecas aceleradas da NVIDIA: cuGeo e cuRF. A primeira é voltada ao processamento de dados geoespaciais. A segunda trata do processamento de radar, que é um tipo de sinal muito usado em observação da Terra porque funciona mesmo com nuvens.

Bibliotecas aceleradas são conjuntos de rotinas otimizadas para rodar na GPU. Elas servem para que o processamento pesado seja mais rápido. O anúncio não dá números de ganho de desempenho, então o que você pode concluir é apenas que as bibliotecas existem para acelerar essas duas tarefas.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## Ajuste de modelo

Um modelo fundacional é um modelo grande, treinado de forma geral, que pode ser adaptado para outras tarefas. No GeoNeMo, as ferramentas de ajuste de modelo servem para adaptar esse tipo de modelo a tarefas específicas de IA geoespacial.

Esse passo importa porque um modelo geral não conhece, por padrão, os detalhes de cada tipo de dado ou de problema. O ajuste é o que faz o modelo servir a uma tarefa concreta, como identificar sinais de risco em uma região de interesse.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## Quem está testando

O anúncio cita empresas e instituições que estão explorando o kit, com níveis de envolvimento diferentes. A AWS está explorando opções de implantação do GeoNeMo em sua nuvem. A Esri está fazendo engenharia conjunta de sistemas geoespaciais e de IA geoespacial acelerados com a NVIDIA. Cesium, Leidos, MITRE, NCSA e Planet Labs PBC estão explorando fluxos de dados de satélite acelerados por GPU, com agentes construídos com o GeoNeMo.

Pesquisadores da Universidade de Wisconsin–Madison, da San José State University e da Universidade da Flórida também estudam como o kit pode apoiar a previsão e a simulação de incêndios, a avaliação de risco de desastres e a resposta a eles, além de pesquisa geoespacial em geral. Ou seja, boa parte do trabalho ainda está em fase de exploração.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## O ecossistema espacial

O anúncio também mostra que a computação no espaço já tem clientes. Loft Orbital e Aethero estão entre as empresas que usam a plataforma Jetson, de borda da NVIDIA, para computação espacial. Os trabalhos citados incluem monitoramento hiperespectral, análise de imagens e observação de incêndios.

Hiperespectral significa captar a luz em muitas faixas de comprimento de onda ao mesmo tempo, o que permite distinguir materiais e condições do terreno que uma foto comum não mostra. O GeoNeMo entra nesse cenário como uma camada de software para construir agentes que rodam nessas plataformas.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## O que muda para você

![Antes, a órbita só enviava dados brutos; depois, a análise acontece na órbita.](figuras/08-o-que-muda-para-voce.png)

_Antes, a órbita só enviava dados brutos; depois, a análise acontece na órbita._

Se você trabalha com dados de satélite, a mudança mais importante é a forma de pensar o fluxo. Em vez de tratar a órbita só como fonte de dados brutos, a arquitetura pode incluir análise já na órbita, e enviar ao solo apenas o que interessa para a decisão.

Exemplo: uma equipe que monitora uma região sujeita a incêndios recebe imagens de um satélite. Com um agente a bordo, a triagem de sinais de risco pode acontecer antes do envio, e a equipe no solo recebe um alerta em vez de uma pilha de imagens para analisar. O anúncio não detalha como esse fluxo seria implementado, então este é um cenário para entender a lógica, não uma descrição do produto.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## O que fazer hoje

1. abra o anúncio oficial da NVIDIA sobre o GeoNeMo. Resultado esperado: você encontra a descrição do kit e a lista de componentes.
2. separe os quatro grupos de componentes (habilidades e ferramentas de agente, bibliotecas aceleradas, design de referência e ajuste de modelo). Resultado esperado: você consegue dizer, em uma frase, o papel de cada um.
3. verifique se o seu trabalho envolve dados de satélite e decisões com prazo curto. Resultado esperado: você sabe se o problema de atraso descrito no anúncio é o seu.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## O que conferir

Antes de confiar no que o anúncio promete, separe o que já está em uso do que está em exploração. O texto diz que AWS, Cesium, Leidos, MITRE, NCSA, Planet Labs e Esri estão explorando ou fazendo engenharia conjunta com o kit. Isso não significa que a solução esteja pronta para produção em cada caso.

Também vale notar o recorte dos casos citados. Os usos de Jetson em órbita são de Loft Orbital e Aethero e tratam de computação espacial em geral. Não é o mesmo que dizer que essas empresas usam o GeoNeMo. Os pesquisadores universitários também estão explorando, não relatam resultados no texto.

O anúncio não traz números de desempenho, custo ou latência. Se você precisa de esses dados para decidir, eles precisam vir de testes próprios ou de documentação técnica da NVIDIA.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## Glossário

- Agente de IA: sistema que usa um modelo para executar tarefas em etapas, usando ferramentas.
- Modelo fundacional: modelo grande treinado de forma geral, que pode ser adaptado a tarefas específicas.
- Computação de borda (edge computing): processamento feito perto de onde o dado é gerado.
- GPU: processador muito usado para cálculos paralelos pesados, como os de IA e de imagens.
- Sensoriamento remoto: obtenção de informações sobre a superfície da Terra a partir de satélites ou aviões, sem contato direto.
- Radar: tecnologia que usa ondas de rádio para detectar objetos e medir o terreno, funcionando também com nuvens.
- Hiperespectral: imagem que registra muitas faixas de luz, permitindo distinguir materiais.
- Jetson: plataforma de computação de borda da NVIDIA, usada em robótica e equipamentos embarcados.
- Programa Inception: programa da NVIDIA para startups de tecnologia.

## Para onde ir depois

- Leia o anúncio oficial da NVIDIA sobre o GeoNeMo para conferir os detalhes de cada componente.
- Pratique a leitura de anúncios de IA separando fato confirmado de exploração em andamento.
- Acompanhe a evolução das plataformas Jetson para computação espacial, que é a base concreta deste anúncio.

Fonte: <https://blogs.nvidia.com/blog/geonemo-open-toolkit/>

## Além do vídeo

- Lista de organizações citadas no anúncio como colaboradoras da engenharia conjunta: Esri e Bentley Systems (Cesium).
- Citação de Roland Barcia, da AWS, sobre o Spatial Data Management on AWS, com linhagem, proveniência e controle de acesso.
- Citação de Jim McKinney, da Esri, sobre levar dados geoespaciais e análise para modelos de IA.
- Citação de Patrick Cozzi sobre o GeoNeMo e o ecossistema 3D com OpenUSD e 3D Tiles.
- Citação de Alex Philp, da MITRE, sobre modelagem, simulação e visualização geoespacial.
- Parceria com as organizações sem fins lucrativos Clay, Overture Maps Foundation e Taylor Geospatial para ciência geoespacial aberta.
- Empresas do programa Inception que exploram o GeoNeMo: Array Labs, Atomic Maps, FireScore.Ai, Globeholder AI, Legend AI, SAND e Wherobots.
- Transmissões ao vivo das sessões de destaque da NVIDIA GTC Washington, D.C.
