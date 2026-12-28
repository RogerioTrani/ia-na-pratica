# Os 200 bilhões do DGX Spark vêm de 128 GB de memória

_2026-12-28 · noticia_

A NVIDIA pôs o DGX Spark à venda como estação local de IA: uma caixa de 1,2 kg com o superchip GB10 Grace Blackwell e 128 GB de memória unificada, declarada para modelos de até 200 bilhões de parâmetros em inferência. Esta apostila explica por que o número que sustenta o anúncio é a memória, e não o compute, e como ler cada especificação escrita como máximo. Você vai aprender a comparar as faixas declaradas de 100 a 700 bilhões de parâmetros, a entender o que consome memória além dos pesos, a montar um cluster de duas a quatro máquinas com o arranjo de cabos correto e a separar ajuste fino de inferência. Vai saber o que já vem de fábrica, o que se opera do notebook pelo NVIDIA Sync, o que mudou no software desde a estreia e o que ainda é demonstração da fabricante. No fim, sai com um roteiro de dimensionamento e teste para decidir, com números próprios, se faz sentido tirar um fluxo de IA da nuvem.

## O fato

A NVIDIA colocou o DGX Spark à venda como estação local de IA: uma caixa de 1,2 kg construída sobre o superchip GB10 Grace Blackwell, feita para rodar modelos grandes e agentes autônomos na mesa, com possibilidade de integração a serviços remotos. Na configuração de 128 GB, a empresa declara capacidade para modelos de até 200 bilhões de parâmetros em inferência. A linha tem também uma variante de 64 GB, anunciada em 2 de outubro de 2026 com disponibilidade comercial apontada para 23 de outubro de 2026, exclusiva de parceiros OEM participantes.

O anúncio vem em três partes. A máquina chega com a pilha de software de IA da NVIDIA de fábrica, sobre o DGX OS, um Linux baseado em Ubuntu. O utilitário NVIDIA Sync permite operar a Spark a partir de um notebook com Windows, macOS ou Ubuntu. E a rede ConnectX-7 liga até quatro unidades para trabalhar em modelos maiores: quatro máquinas com 512 GB somados alcançam 700 bilhões de parâmetros, na escala declarada pela empresa.

O que sustenta o número-título é a memória, não o compute. São os 128 GB unificados que abrem espaço para os pesos de um modelo grande, o contexto da conversa e o runtime, tudo fora de um data center. Os tetos de parâmetros, de desempenho e de núcleos aparecem todos escritos como máximo pela NVIDIA, que assina a página do produto e o material de compra.

Fonte: <https://nvidia.com/en-us/products/workstations/dgx-spark>

## Por que isso importa

Quem roda IA em serviço remoto depende de um servidor de cada vez que gera tokens. A NVIDIA enquadra o DGX Spark exatamente nesse ponto: rodar agentes e modelos grandes localmente reduz a necessidade de recursos de geração de tokens na nuvem. O detalhe que dá peso ao argumento é o tipo de carga escolhida. Um agente é o programa de IA que executa tarefas em várias etapas sem você pedir cada passo, e a empresa posiciona a máquina para agentes que rodam de forma persistente, de plantão na mesa. Carga contínua é justamente a que mais pesa numa conta de inferência remota, porque o consumo não acompanha a sua atenção.

A escolha do gargalo também é informativa. Numa caixa de mesa, o espaço que os pesos ocupam limita um modelo grande, mais do que a velocidade de cálculo. Por isso a arquitetura aqui é de memória unificada: processador e GPU dividem o mesmo estoque, e não existe uma fronteira entre a memória do sistema e a memória da placa travando o tamanho do modelo. É essa decisão que permite à empresa escrever um número de parâmetros que antes pertencia a equipamento de rack.

Para quem planeja IA na empresa, a mudança prática é de pergunta. Em vez de «qual provedor de API nós contratamos», passa a ser «qual modelo, com qual precisão, e quantos gigabytes a máquina tem». A resposta decide antes de qualquer teste se a conta fecha. O limite desse raciocínio é claro: os tetos publicados são capacidade declarada pela fabricante, em condições compatíveis, e não uma garantia de executar qualquer modelo de 200 bilhões de parâmetros.

Fonte: <https://developer.nvidia.com/topics/ai/local-ai>

## O superchip GB10, a base da máquina

Toda a ficha técnica parte do GB10, o superchip Grace Blackwell que vai dentro da caixa. É a mesma família de arquitetura dos servidores de data center da NVIDIA, o que explica por que a máquina roda o mesmo tipo de stack de software das plataformas DGX maiores. Trata-se da família de arquitetura compartilhada com o chip de um servidor, e essa distinção importa quando alguém tentar transferir um número de benchmark de rack para a mesa.

Dentro dele há 20 núcleos de CPU Arm, divididos em 10 Cortex-X925 e 10 Cortex-A725. É a CPU que cuida das tarefas comuns, do sistema operacional, do carregamento de dados e de tudo que não é cálculo de rede neural. Em processadores modernos essa divisão em dois tipos de núcleo existe para que trabalho pesado e trabalho de fundo não disputem energia e espaço do mesmo jeito.

A GPU é Blackwell, com Tensor Cores de 5ª geração, RT Cores de 4ª geração e CUDA Cores da geração Blackwell. Tensor Cores são as unidades dedicadas ao cálculo matricial que move um modelo de IA, e a 5ª geração traz suporte a FP4, o formato numérico que comprime os pesos do modelo em 4 bits para ele rodar mais rápido e ocupar menos memória. Comprimir a precisão faz um modelo de centenas de bilhões de parâmetros caber em 128 GB: quanto menos bits por peso, menos bytes o modelo inteiro ocupa.

A NVIDIA declara até 1 petaFLOP de desempenho em FP4. Duas palavras limitam esse número. Pico teórico quer dizer que ele descreve o teto da arquitetura numa condição ideal, não uma medição de workload real. Com esparsidade quer dizer que o valor pressupõe que boa parte dos cálculos pode ser ignorada porque os pesos correspondentes são zero, o que depende do modelo, da camada e de como a ativação é tratada. Não é medida de tokens por segundo, não é velocidade de resposta e não é promessa de aceleração para qualquer modelo.

Fonte: <https://nvidia.com/en-us/products/workstations/dgx-spark>

## A memória unificada é o que decide

A versão principal traz 128 GB de LPDDR5X, com barramento de 256 bits e 273 GB/s de passagem de dados. A linha tem também configuração de 64 GB. LPDDR5X é memória de baixa potência do tipo usado em dispositivos que precisam de volume grande de dados sem o consumo e o calor de memória de servidor, o que combina com uma caixa de 1,2 kg sobre a mesa. O barramento de 256 bits é a largura do caminho por onde os dados andam, e 273 GB/s é quanto passa por ele por segundo.

Esses dois números medem coisas diferentes e não se convertem um no outro. Capacidade decide se o modelo cabe. Largura de banda decide com que frequência os pesos conseguem chegar ao cálculo enquanto o modelo gera a resposta. Um modelo pode caber nos 128 GB e ainda assim responder devagar, porque a banda de 273 GB/s limita o ritmo de leitura. Somar memória em mais máquinas amplia o teto de parâmetros; não multiplica velocidade.

Unificada quer dizer que processador e GPU dividem o mesmo estoque. Isso elimina a fronteira que normalmente trava o tamanho do modelo, mas o estoque não é todo do modelo. O sistema operacional, o runtime de inferência, os buffers de entrada e saída e o cache de contexto também consomem memória, e o cache cresce conforme a conversa ou o documento analisado fica longo. A documentação de cache KV do Transformers trata justamente desse consumo adicional além dos pesos.

Consequência direta: O número de parâmetros sozinho não decide se o modelo cabe. Cabe ou não depende da precisão em que os pesos estão carregados, do tamanho da janela de contexto usada e da estratégia de cache escolhida, e estratégias diferentes gastam quantidades diferentes de memória. Imagine um modelo que entra justo nos 128 GB em FP4: sem sobra para o cache de contexto, o que aparece como falha de memória no meio de uma sessão longa é contexto, não peso. Por isso as faixas de parâmetros publicadas valem em condições compatíveis, e não como lista de modelos garantidos.

Fonte: <https://huggingface.co/docs/transformers/main/kv_cache>

## A escala declarada: de 100 a 700 bilhões de parâmetros

O que separa as versões da máquina é a memória. A NVIDIA publica uma escala que sobe conforme os gigabytes somados, e a leitura correta é de teto: cada faixa existe porque o modelo precisa de espaço para caber, em condições compatíveis. Repare que duas Spark de 64 GB somam 128 GB e alcançam o mesmo teto de uma única Spark de 128 GB. Isso mostra que quem manda é a memória total disponível, não a quantidade de caixas na mesa.

A faixa de 700 bilhões aparece no arranjo de quatro máquinas com 512 GB juntos. É o cenário de maior porte declarado, montado sobre quatro nós ligados, e serve como referência de capacidade da NVIDIA, não de latência.

Some memória, não some velocidade de forma linear. O trabalho de um modelo grande dividido em várias máquinas exige trocar dados entre elas a cada etapa, e essa troca consome a rede que liga as caixas. Antes de tratar a escala como orçamento, confira se o seu modelo existe numa variante quantizada compatível com FP4 ou NVFP4 e se o arranjo de rede planejado está entre os documentados.

- 1× DGX Spark 64 GB: até 100 bilhões de parâmetros. É o piso da linha; o que sobra dos 64 GB depois de sistema, runtime e cache é o espaço real do modelo.
- 1× DGX Spark 128 GB: até 200 bilhões de parâmetros. É o teto declarado para inferência numa máquina só e o número que abre o anúncio.
- 2× DGX Spark 64 GB com 128 GB somados: até 200 bilhões de parâmetros. Mostra que a faixa depende da memória total, não do número de unidades.
- 2× DGX Spark 128 GB com 256 GB somados: até 400 bilhões de parâmetros.
- 4× DGX Spark 128 GB com 512 GB somados: até 700 bilhões de parâmetros.

Fonte: <https://nvidia.com/en-us/products/workstations/dgx-spark>

## Juntando até quatro Spark na rede

Para passar dos 200 bilhões, a NVIDIA liga várias máquinas pela rede ConnectX-7, a porta rápida atrás de cada caixa. Cada DGX Spark tem duas portas QSFP na traseira, e cada porta entrega até 200 Gigabits por segundo, com a velocidade efetiva dependendo também do cabo usado. A topologia muda conforme o número de unidades: duas se ligam com um cabo QSFP em ligação direta; três formam um anel direto com três cabos; quatro funcionam com um switch externo de 200 GbE ou com quatro cabos em anel direto e configuração manual, como no HPC Developer Kit. Quem afirmava que quatro máquinas exigem switch obrigatoriamente, ou que três bastava um cabo, estava com a leitura incompleta do playbook.

A fabricante recomenda usar um número potência de dois de máquinas, duas ou quatro, porque isso facilita o paralelismo e o equilíbrio do trabalho. É recomendação de desempenho prático, não exigência: o arranjo funciona em outros tamaños, com distribuição menos simétrica.

Os cabos aprovados são de duas marcas, com modelo e comprimento definidos: Amphenol NJAAKK-N911 (QSFP to QSFP112, 32AWG, 400mm, LSZH), tendo NJAAKK0006 como a versão de 0,5 m desse cabo, e Luxshare LMTQF022-SD-R (QSFP112 400G DAC Cable, 400mm, 30AWG). Se a opção for o switch externo, os requisitos mínimos documentados são 4 portas QSFP56-DD com breakout para 25/50/100/200/400 G, velocidade máxima recomendada de 200G a 400G por porta, uma porta de gerenciamento Ethernet 1/10GbE, suporte a RoCE v2 e capacidade de chaveamento entre 0,8 e 1,6 Tbps. RoCE v2 é o protocolo que faz o tráfego de RDMA andar sobre Ethernet, e é ele que sustenta a comunicação rápida entre nós.

Há um resultado concreto que liga memória a desempenho. No teste da NVIDIA com o Qwen 3.8 de 27 bilhões de parâmetros, duas unidades de 64 GB em cluster chegaram a até 1,7× a velocidade de uma unidade. É o número daquele teste, com aquele modelo, e não um multiplicador geral aplicável a qualquer carga: ele mostra o ganho possível de dividir o trabalho, não garante 70% a mais no seu fluxo.

- Duas máquinas: Um cabo QSFP em ligação direta, sem switch.
- Três máquinas: Anel direto com três cabos.
- Quatro máquinas com switch: Switch externo de 200 GbE que atenda aos requisitos mínimos de portas, breakout, gerenciamento, RoCE v2 e capacidade de chaveamento.
- Quatro máquinas sem switch: Anel direto com quatro cabos e configuração manual, o arranjo do HPC Developer Kit.

```
https://build.nvidia.com/spark/connect-multiple-sparks/cable-devices
```

Fonte: <https://build.nvidia.com/spark/connect-multiple-sparks/cable-devices>

## Ajuste fino até 70 bilhões, inferência até 200 bilhões

![Configuração de 128 GB: inferência até 200 bilhões, ajuste fino até 70 bilhões.](figuras/07-ajuste-fino-ate-70-bilhoes-inferencia-at.png)

_Configuração de 128 GB: inferência até 200 bilhões, ajuste fino até 70 bilhões._

São duas contas diferentes, e as duas descrevem a configuração de até 128 GB. A inferência é usar o modelo para responder: carregar os pesos, alimentar com o pedido e gerar a saída. O ajuste fino é adaptar um modelo pré-treinado aos seus dados, treinando de novo uma parcela dos pesos a partir de exemplos seus. Ajuste fino custa mais memória e mais cálculo do que inferência porque o modelo precisa manter, junto com os pesos, o estado do treinamento, e é por isso que o teto cai de 200 bilhões para 70 bilhões de parâmetros.

Ajuste fino de até 70 bilhões não é pré-treinar um modelo desse porte do zero. Pré-treinar é construir o modelo a partir de um corpus bruto, trabalho de data center. O que a Spark faz é especializar um modelo que já existe, e o tamanho suportado muda conforme o método usado, a precisão escolhida e os recursos disponíveis durante a execução. Compare sempre o limite com o método que você pretende aplicar, não com o número da manchete.

Fora dos modelos de linguagem, a NVIDIA lista ciência de dados pesada e desenvolvimento na borda. A combinação de memória unificada grande e throughput paralelo de 1 petaFLOP em FP4 é apresentada para cargas analíticas e de machine learning complexas rodando na mesa. Nos frameworks de borda, Isaac, Metropolis e Holoscan cobrem robótica, cidade inteligente e visão computacional, cada um com seu próprio conjunto de ferramentas.

Nesse caso a especialização acontece em outro lugar e a máquina fica com a parte de servir, o que também é o desenho que a NVIDIA sugere para protótipo: desenvolver e validar localmente e avaliar, para ajuste final ou implantação, a migração para o NVIDIA DGX cloud ou outra infraestrutura acelerada.

Fonte: <https://nvidia.com/en-us/products/workstations/dgx-spark>

## O ambiente de software: o que chega de fábrica e o que você opera de longe

A máquina vem com o DGX OS, um Linux derivado do Ubuntu, o mesmo tipo de sistema usado nos servidores DGX maiores, e com a pilha de IA da NVIDIA. Isso encurta um caminho que costuma ser a parte chata do projeto: ambiente, driver e runtime já alinhados, e o mesmo sistema que aparece no servidor reduz a diferença entre testar na mesa e subir para produção.

O sistema vem com ou dá suporte a um catálogo amplo de ferramentas. Estão ali o NeMo, framework para ajuste fino, as bibliotecas RAPIDS para dados acelerados, os Blueprints para montar aplicações de IA agêntica, o NIM, microserviço de inferência com modelos prontos e otimizados, e frameworks comuns como PyTorch, Python e Jupyter. O catálogo onde você busca modelos e ferramentas é o NGC. A inscrição no NVIDIA Developer Program é gratuita e libera o NGC, mas a gratuidade do cadastro não se estende a todo software nem às licenças empresariais: ferramenta disponível no catálogo é uma coisa, licença de produção é outra. E vale a leitura exata: a documentação descreve o sistema como fornecido com ou com suporte a esse catálogo, o que não equivale a dizer que cada item já está instalado individualmente na sua máquina.

Deixar a caixa na mesa não significa trabalhar do lado dela. O NVIDIA Sync é o utilitário para Windows, macOS e Ubuntu que administra o acesso remoto: cuida das conexões SSH, do encaminhamento de portas e dos túneis para abrir a Spark, lançar as IDEs e montar clusters. Pelo notebook você vê o status do sistema, instala atualizações e abre o Cursor ou o VS Code apontando para a máquina. O Cluster Assistant, apresentado junto com a variante de 64 GB, junta até quatro máquinas no arranjo com switch; quatro unidades em anel direto pedem configuração manual.

Um ponto de atenção antes de adotar ferramenta. O AI Workbench aparece entre as ferramentas remotas, mas a documentação oficial anuncia a retirada do produto para 15 de janeiro de 2027, com os downloads do aplicativo de desktop, da CLI e da distribuição Podman saindo em 8 de janeiro e a documentação em 26 de fevereiro. Quem já instalou pode continuar usando, sem suporte e sem atualizações. Para um projeto novo, o caminho indicado pela própria documentação é uma alternativa mantida e contêineres próprios. Planejar uma dependência de ferramenta com data de retirada é retrabalho marcado na agenda.

Fonte: <https://docs.nvidia.com/dgx/dgx-spark/nvidia-sync.html>

## Tamanho, energia e o ruído declarado

A caixa mede 150 mm de largura por 150 mm de profundidade por 50,5 mm de altura e pesa 1,2 kg. A fonte é de 240 watts. O TDP do GB10 é de 140 watts, e essa sigla significa Thermal Design Power: o calor que o chip precisa dissipar, cobrindo CPU e GPU do GB10 juntas. TDP não é a medição de consumo na tomada do sistema inteiro, que inclui memória, armazenamento, rede e a própria fonte, e também não autoriza concluir autonomia ou gasto constante.

O ruído é declarado conforme a norma ECMA-109, de junho de 2025, e a norma separa duas grandezas que costumam ser confundidas. A potência sonora emitida pela máquina, medida em câmara, fica em 19 decibéis em repouso e 35 decibéis sob estresse máximo da GPU a 25 °C de ambiente. No posto do operador, onde você está sentado, a pressão sonora medida é de 13 decibéis em repouso e 29 decibéis sob estresse. São números do sistema de 128 GB especificado, medidos em condição controlada, e não a promessa de silêncio em qualquer ambiente, com qualquer carga ou dentro de um gabinete fechado.

O armazenamento vai a até 4 TB de SSD NVMe M.2 com autocriptografia, o que interessa diretamente a quem roda agentes de plantão: os arquivos locais que o agente consulta e produz ficam cifrados no disco, e o modelo de segurança da máquina parte da ideia de que dado e pesos permanecem no equipamento.

Na parte de conexão, além das portas QSFP há 1x HDMI 2.1a e até 3x DisplayPort over USB-C pelo modo DP Alt Mode, além de 4x USB Type-C. Uma máquina pensada para ficar na mesa mantém vídeo e periféricos locais, o que a diferencia de um nó de rack acessado apenas por rede.

Fonte: <https://www.nvidia.com/en-us/products/workstations/dgx-spark>

## Agentes de plantão e os quatro componentes do ecossistema

O alvo declarado da máquina é o agente: O programa de IA que executa tarefas em várias etapas sem você pedir cada passo. A NVIDIA posiciona o DGX Spark como plataforma completa para agentes persistentes e privados, dizendo que já vêm prontos, no stack preinstalado, os instrumentos de orquestração, avaliação e implantação local segura. O desenho cobre do protótipo de um agente só até fluxos com vários agentes, o ciclo completo de desenvolvimento agêntico.

No NVIDIA Local AI, a empresa descreve uma arquitetura para inferência e agentes locais que reduz a dependência da nuvem. A ressalva é necessária e vem do próprio tema: os dados permanecem no equipamento quando o modelo, as ferramentas, o armazenamento e as rotas usados são realmente locais. Conectores, inferência híbrida e políticas de rede merecem exame à parte, porque cada um deles pode abrir um caminho de saída que não aparece na descrição geral. Capacidade local não equivale a isolamento de rede nem a segurança garantida.

O ecossistema de agentes aparece em quatro componentes, cada um com uma função, e confundi-los leva a decidir errado. Um deles é família de modelos, outro é runtime de execução, outro é coleção de blueprints abertos e o último é desenho de referência de segurança. Antes de tratar qualquer um deles como feature incluída na Spark, confirme na página do componente o que é software, o que é arquitetura de referência e o que é infraestrutura à parte.

- NVIDIA OpenShell: Runtime seguro para agentes, com ambientes de execução em sandbox e aplicação de políticas que limitam o que o agente pode fazer. É a camada de controle sobre o comportamento em execução.
- NVIDIA NemoClaw: Coleção de blueprints abertos e componentes de governança para agentes que raciocinam, planejam e agem em fluxos reais. A documentação o descreve como uma stack de referência que adiciona privacidade e segurança ao OpenClaw.
- NVIDIA Nemotron: Família de modelos abertos, multimodais e eficientes, feitos para agentes de longa duração, da borda à nuvem. São modelos, não um mecanismo de proteção por si só.
- NVIDIA Open Agent Safety Platform: Plataforma de software aberta e desenho de referência construído com indústria, pesquisa e setor público. Hoje a página apresenta a arquitetura de referência da OpenShell e inclui componentes de infraestrutura, como BlueField-4 e Sentry. Isso não significa que a arquitetura industrial inteira venha dentro da Spark.

Fonte: <https://www.nvidia.com/en-us/solutions/ai/agent-safety/>

## O que o software ganhou desde a estreia

A plataforma seguiu mudando depois do lançamento, e os anúncios de desempenho são específicos: cada ganho vem com modelo, formato e arranjo de teste próprios. Em 5 de janeiro de 2026 a NVIDIA divulgou otimizações que levaram a uma média de 35% de ganho nos modelos MoE, com atualizações do llama.cpp, e a até 2,6× no Qwen-235B em relação ao FP8, usando NVFP4 e decodificação especulativa em duas Spark ligadas. Não existe aí um ganho geral de 2× produzido por uma versão única do software.

Vale entender o que cada condição significa antes de repetir o número. MoE, mixture of experts, é a família de modelos que ativa só parte dos parâmetros por token, e o ganho médio publicado é justamente desse tipo de modelo. Llama.cpp é o backend de execução envolvido na mudança. Decodificação especulativa gera tokens candidatos com um modelo pequeno e os valida em lote no modelo grande, o que acelera a geração quando a hipótese acerta. E 2,6× é um resultado medido em duas máquinas, com NVFP4, comparado ao FP8, não um salto do modelo em si.

A segunda data é de hardware e gestão. Em 2 de outubro de 2026 a NVIDIA anunciou a configuração de 64 GB, com disponibilidade comercial anunciada para 23 de outubro, junto com o Sync Cluster Assistant, o recurso que pareia as máquinas para cargas maiores. A FAQ do produto confirma que os recursos de gestão empresarial criados para a versão de 128 GB também se aplicam à versão de 64 GB, o que importa para quem administra frota e não quer dois caminhos de operação.

O padrão desses anúncios ensina a ler material de fabricante. Ganho de software chega atrelado a backend, formato numérico, arranjo de máquinas e comparação de referência. Ao citar um número assim numa decisão de compra, leve a condição junto: sem o backend, a precisão e o arranjo, o número perde o sentido.

Fonte: <https://developer.nvidia.com/blog/new-software-and-model-optimizations-supercharge-nvidia-dgx-spark/>

## O que a NVIDIA já mostrou rodando

A empresa apresentou a máquina em cena algumas vezes, sempre por material de demonstração próprio. No vídeo publicado em 20 de fevereiro de 2026 aparece o estande da CES 2026: uma Spark movia o robô Reachy Mini numa cabine de fotos montada com a Pollen Robotics, do Hugging Face. A data do vídeo não é a data da feira. Em 12 de fevereiro de 2026 a empresa descreveu uso em universidades, do laboratório do campus até projetos no Polo Sul. Na série ao vivo, a Perplexity mostrou análise de documentos sensíveis dentro do aparelho, com subida opcional para a nuvem apenas quando o usuário escolhe. São demonstrações da fabricante, não medição independente de desempenho, e a demonstração com documentos sensíveis não prova que toda utilização do produto seja offline.

Nas transmissões ao vivo aparecem dois casos práticos, e são duas demonstrações separadas. No primeiro, um agente NemoClaw rodando o modelo Qwen3-Coder migrou uma aplicação antiga de x86 para Arm. O servidor MCP da Arm entra ali como apoio: o repositório oficial o descreve como servidor de busca de conhecimento e habilidades para migração, desenvolvimento e otimização. Ou seja, o servidor fornece informação estruturada ao agente; quem executa o trabalho continua sendo o agente, e não o servidor sozinho.

No segundo caso, um modelo juiz, leve, avalia cada pedido que chega e decide se a resposta vem da Spark ou da nuvem. É o desenho híbrido: o modelo local absorve o que é rotineiro, sensível ou barato de responder ali, e o serviço remoto entra no que exige mais capacidade. O critério de escolha é o que o serviço realmente precisa, e não existe métrica universal de qualidade para essa decisão. Quem adota roteamento híbrido precisa definir a própria régua, medida no próprio fluxo.

Imagine que sua equipe quer entender se dá para tirar um fluxo da nuvem: esses casos mostram o tipo de demonstração que existe hoje e o padrão de prova que falta. Demonstração de fabricante responde «isto roda». A sua decisão precisa de «roda com qual latência, com qual qualidade e com quantos usuários simultâneos no meu dado», e essa medição só aparece com teste seu.

```
https://github.com/arm/mcp
```

Fonte: <https://www.nvidia.com/en-us/products/workstations/dgx-spark>

## Os números

Os valores abaixo vêm da própria NVIDIA, que assina a página do produto, o material de compra e os anúncios citados. Quase todos aparecem escritos com «até», e essa palavra é parte do dado: descreve um teto declarado em condição compatível, não uma medição de workload real. A comparação que dá sentido a cada número está indicada em cada item, junto do que não se pode concluir dele.

- 128 GB de LPDDR5X: memória unificada da versão principal, compartilhada entre CPU e GPU. É o que sustenta o teto de parâmetros anunciado. Não é espaço livre para pesos: sistema, runtime, buffers e cache de contexto usam a mesma reserva.
- 64 GB: a outra configuração da linha, disponível exclusivamente por parceiros OEM participantes. Suporte de hardware é de quem vendeu.
- 256 bits e 273 GB/s: largura do caminho de memória e volume que passa por ele por segundo. Decidem ritmo de leitura dos pesos, não quantos tokens por segundo um modelo específico vai gerar.
- Até 200 bilhões de parâmetros: Teto declarado para inferência na configuração de até 128 GB. Não é garantia de rodar qualquer modelo desse porte.
- Até 70 bilhões de parâmetros: Teto declarado para ajuste fino na mesma configuração. É menos que o teto de inferência porque adaptar pesos exige estado de treinamento além dos pesos, e o tamanho suportado varia com método, precisão e recursos.
- Até 1 petaFLOP em FP4: Pico teórico com esparsidade. Não é tokens por segundo nem aceleração garantida para qualquer modelo.
- 20 núcleos Arm (10 Cortex-X925 + 10 Cortex-A725): a CPU do GB10, declarada como máximo.
- 1× 64 GB até 100B, 1× 128 GB até 200B, 2× 64 GB até 200B, 2× 128 GB até 400B, 4× 128 GB até 700B: a escala de memória somada. Amplia o teto de parâmetros; não soma velocidade de forma linear.
- Até 1,7×: O ganho de duas unidades de 64 GB em cluster sobre uma unidade, no teste da NVIDIA com o Qwen 3.8 de 27 bilhões de parâmetros. Resultado daquele teste, não multiplicador geral de carga.
- Média de 35% em modelos MoE e até 2,6× no Qwen-235B: ganhos anunciados em 5 de janeiro de 2026. O primeiro vem com atualizações do llama.cpp; o segundo com NVFP4 e decodificação especulativa em duas Spark, contra FP8.
- 19 dB em repouso e 35 dB sob estresse máximo da GPU a 25 °C: potência sonora média declarada na norma ECMA-109. No posto do operador, a pressão sonora declarada é de 13 e 29 dB. Valores do sistema de 128 GB especificado, não promessa de silêncio em qualquer ambiente.
- 240 W de fonte e 140 W de TDP: a capacidade da fonte e o calor que CPU e GPU do GB10 juntas precisam dissipar. TDP não é consumo medido na tomada.
- 1,2 kg e 150 × 150 × 50,5 mm: volume físico da caixa, o argumento de que é equipamento de mesa.
- Até 4 TB de SSD NVMe M.2 com autocriptografia: armazenamento local cifrado em disco, onde ficam pesos e documentos do agente.
- Duas portas QSFP por máquina, até 200 Gb/s cada: o caminho de rede do cluster, com a velocidade efetiva dependendo do cabo.
- 4.999 dólares, anunciados para 23 de outubro de 2026 por Acer, ASUS, Dell, Gigabyte, HP e MSI: valor daquele anúncio da variante de 64 GB, em dólar. Não é oferta atual nem preço no Brasil.

Fonte: <https://nvidia.com/en-us/products/workstations/dgx-spark>

## O que muda para você

Quando alguém na sua equipe fala em IA local, a conversa começa por dois números: qual modelo e quantos gigabytes de memória a máquina tem. Com esses dois a conta fecha antes de qualquer teste. Depois entram a precisão dos pesos, a janela de contexto e o cache de contexto. Faltam ainda o backend escolhido, a velocidade que o serviço exige e quantos usuários ou agentes atendem ao mesmo tempo. A faixas de 100, 200 e 700 bilhões são referência de capacidade, não critério suficiente para concluir sobre latência ou viabilidade.

Para quem desenvolve para Arm, a demonstração da NVIDIA com NemoClaw e Qwen3-Coder aponta um uso que não é de chat: portar aplicação legada de x86 para Arm com um agente trabalhando no código, apoiado pelo servidor MCP da Arm. Para quem tem dado sensível, o desenho com Perplexity mostra o padrão de manter a análise no aparelho e subir para a nuvem só quando você escolhe. Em nenhum dos dois casos a demonstração substitui a sua medição.

O caminho barato para sair da discussão é começar pequeno. Pegue um fluxo real da equipe, rode com dados fictícios ou autorizados, meça velocidade e qualidade e valide as políticas de rede antes de mover dado sensível. Se o dado da sua operação não pode sair da empresa, já existe onde colocar essa máquina: ela está à venda no NVIDIA Marketplace.

Fonte: <https://developer.nvidia.com/topics/ai/local-ai>

## O que fazer hoje

![A ordem de decisão: primeiro a conta de memória, depois o arranjo, depois o teste.](figuras/15-o-que-fazer-hoje.png)

_A ordem de decisão: primeiro a conta de memória, depois o arranjo, depois o teste._

As ações abaixo seguem a ordem de decisão: Primeiro a conta de memória, depois o arranjo, depois o teste. Cada item diz onde fazer e qual resultado esperar, para você saber se deu certo.

1. Anote qual modelo sua equipe quer rodar e quantos gigabytes de memória a máquina候选 tem. Resultado esperado: você consegue dizer em qual faixa declarada o caso cai, 100, 200, 400 ou 700 bilhões de parâmetros.
2. Some o que consome memória além dos pesos: Sistema, runtime, buffers e cache de contexto, e registre a precisão em que o modelo seria carregado. Resultado esperado: você deixa de tratar o número de parâmetros como decisão de cabimento.
3. Compare as variantes de 64 GB e 128 GB na página oficial e confirme que a variante de 64 GB sai só por parceiros OEM participantes, com suporte de hardware de quem vende. Resultado esperado: você sabe desde o início quem responde pelo equipamento.
4. Consulte as opções de venda no NVIDIA Marketplace e trate o valor anunciado de 4.999 dólares como referência histórica daquele anúncio. Resultado esperado: a sua cotação vem de condição de compra atual, não do número do comunicado.
5. Registre-se no NVIDIA Developer Program, que é gratuito, para liberar o acesso ao NGC e buscar modelos e ferramentas. Resultado esperado: você tem o catálogo aberto, sabendo que a gratuidade do cadastro não cobre todo software nem licenças empresariais.
6. Instale o NVIDIA Sync no seu Windows, macOS ou Ubuntu e conecte-o à Spark. Resultado esperado: você vê o status da máquina, instala atualizações e abre o Cursor ou o VS Code remotamente, sem trabalhar ao lado da caixa.
7. Se o plano envolve cluster, escolha a topologia antes de comprar cabo: duas unidades com um cabo QSFP, três em anel direto com três cabos, quatro com switch de 200 GbE ou anel direto de quatro cabos com configuração manual. Confira os modelos de cabo e os requisitos de switch no playbook oficial. Resultado esperado: a fiação que você pede é a que o arranjo planejado exige.
8. Rode um fluxo real da equipe com dados fictícios ou autorizados, meça velocidade e qualidade e valide as políticas de rede antes de mover dado sensível. Resultado esperado: sua decisão sai com número seu, não com a demonstração da fabricante.

```
https://marketplace.nvidia.com/en-us/enterprise/personal-ai-supercomputers/?superchip=GB10&page=1&limit=15
```

Fonte: <https://nvidia.com/en-us/products/workstations/dgx-spark>

## O que conferir

A maior parte do valor de leitura está em separar fato de hipótese. Fato é o que a NVIDIA declara e assina na página do produto e nos anúncios: as especificações, as faixas de parâmetros, os ganhos medidos em testes próprios, o canal de venda e as datas. Hipótese é tudo o que você transporta para fora da condição testada, como aplicar o 1,7× a uma carga diferente ou esperar latência proporcional à memória somada.

Confira também o que o anúncio não cobre: O ruído declarado vale para o sistema de 128 GB especificado em condição de laboratório, o preço é de um anúncio em dólar, e o AI Workbench tem retirada marcada em documentação. Em material de fabricante, demonstração é prova de possibilidade, não de desempenho no seu caso.

- «Até» é parte do dado: 200 bilhões de parâmetros, 1 petaFLOP e 20 núcleos aparecem todos escritos como máximo pela NVIDIA.
- O teto de 200 bilhões vale para inferência na configuração de 128 GB e não significa rodar qualquer modelo desse porte; o espaço depende de precisão dos pesos, contexto e runtime.
- 1 petaFLOP é pico teórico em FP4 com esparsidade. Não converta em tokens por segundo nem em promessa de aceleração para o seu modelo.
- Ligar até quatro unidades amplia o teto de parâmetros e também acelera a inferência.
- Os ganhos de 5 de janeiro de 2026 têm condição própria: média de 35% em modelos MoE com llama.cpp e até 2,6× no Qwen-235B com NVFP4 e decodificação especulativa em duas Spark, contra FP8.
- A variante de 64 GB é exclusiva de parceiros OEM participantes e o suporte de hardware é do vendedor. Não espere suporte direto da fabricante nesse item.
- O valor não tem confirmação oficial. Não é oferta atual nem preço no Brasil.
- O AI Workbench tem retirada anunciada para 15 de janeiro de 2027, com downloads de desktop, CLI e distribuição Podman saindo em 8 de janeiro e documentação em 26 de fevereiro. Instalações atuais seguem funcionando sem suporte e sem atualizações.
- 140 W é TDP do GB10, calor que o chip dissipa, e não consumo medido na tomada; 240 W é a capacidade da fonte.
- Os números de ruído são potência sonora e pressão sonora declaradas na norma ECMA-109 para o sistema de 128 GB especificado, medidos a 25 °C de ambiente. Não autorizam chamar a máquina de silenciosa em qualquer condição.
- Capacidade local não equivale a isolamento de rede: confira conectores, inferência híbrida e políticas de rede antes de afirmar que nenhum dado sai do equipamento.
- Nemotron é família de modelos, não mecanismo de proteção; a Open Agent Safety Platform apresenta arquitetura de referência e componentes de infraestrutura como BlueField-4 e Sentry, sem que a arquitetura inteira venha na Spark.
- Cadastro gratuito no NVIDIA Developer Program libera o NGC, mas a gratuidade não se estende a todo software nem às licenças empresariais.
- O cache de contexto consome memória além dos pesos e muda de tamanho conforme a estratégia adotada; a documentação de cache KV do Transformers é a referência para esse cálculo.
- Casos como o robô Reachy Mini na CES 2026, o uso universitário e a demonstração com a Perplexity são material de demonstração da NVIDIA, não medição independente de desempenho.

Fonte: <https://huggingface.co/docs/transformers/main/kv_cache>

## Glossário

- Parâmetro: Número que o modelo ajusta durante o treinamento. É a unidade de tamanho de um modelo e o que define quanto espaço ele ocupa.
- Memória unificada: Estoque de memória que processador e GPU dividem, sem fronteira fixa entre os dois lados.
- LPDDR5X: Geração de memória de baixa potência usada no DGX Spark, em configuração de 64 GB ou 128 GB.
- Barramento de memória: Largura do caminho por onde os dados andam entre memória e processador. Aqui é de 256 bits.
- Largura de banda: Volume de dado que passa por segundo pelo barramento. Aqui, 273 GB/s.
- FP4: Formato numérico de 4 bits que comprime os pesos do modelo para ocupar menos espaço e calcular mais rápido.
- NVFP4: Variante do formato em ponto flutuante de 4 bits usada pela NVIDIA nas demonstrações de maior porte.
- Esparsidade: Condição em que parte dos cálculos pode ser ignorada porque os pesos correspondentes são zero. Entra no cálculo do pico teórico.
- PetaFLOP: unidade de desempenho equivalente a um quatrilhão de operações de ponto flutuante por segundo, no pico.
- Inferência: Usar o modelo carregado para gerar resposta, sem alterar pesos.
- Ajuste fino: Retreinar parcialmente um modelo pré-treinado com dados próprios para especializá-lo.
- Pré-treinar: Construir o modelo a partir de um corpus bruto, etapa que não se confunde com ajuste fino.
- Quantização: Reduzir a precisão numérica dos pesos para caber o modelo em menos memória.
- Janela de contexto: Quantidade de texto que o modelo considera de uma vez na entrada.
- Cache de contexto (cache KV): Memória usada para guardar o estado da conversa ou do documento durante a geração, somando-se ao espaço dos pesos.
- MoE: Mixture of experts, família de modelos que ativa apenas parte dos parâmetros por token.
- Decodificação especulativa: Técnica em que um modelo leve propõe tokens e o modelo grande os valida em lote, acelerando a geração.
- Backend: O motor de execução que carrega e roda o modelo, como o llama.cpp citado nos anúncios.
- Token: Unidade de texto que o modelo lê e gera; a geração remota de tokens é o que a inferência na nuvem cobra.
- Agente: Programa de IA que executa tarefas em várias etapas sem receber um pedido para cada passo.
- Modelo juiz: Modelo leve que avalia cada pedido e decide se ele vai para o ambiente local ou para a nuvem.
- Servidor MCP: Serviço que fornece conhecimento e habilidades ao agente em formato consultável, como o servidor da Arm para migração.
- Sandbox: Ambiente isolado de execução, onde o agente roda sob regras que limitam o que ele pode fazer.
- Blueprint: Receita de arquitetura pronta para montar uma aplicação, como os blueprints abertos do NemoClaw.
- Microserviço (NIM): Serviço enxuto que entrega um modelo pronto e otimizado para inferência.
- Borda: Processamento feito perto do ponto de uso, fora do data center.
- QSFP: Tipo de conector de rede de alta velocidade usado nas portas traseiras da Spark.
- 200 GbE: rede Ethernet de 200 gigabits por segundo, o patamar do switch externo citado para quatro máquinas.
- RoCE v2: Protocolo que transporta operações RDMA sobre Ethernet, listado como requisito do switch.
- Anel direto: Topologia em que as máquinas se ligam em ciclo sem switch externo.
- Cluster: Conjunto de máquinas trabalhando como um grupo sobre a mesma carga.
- SSH: Protocolo para operar remotamente o terminal de outra máquina, administrado pelo NVIDIA Sync.
- Encaminhamento de portas e túnel: Técnica para acessar um serviço que roda na Spark a partir do notebook.
- TDP: Thermal Design Power, o calor que o chip precisa dissipar, somando CPU e GPU.
- ECMA-109: Norma sob a qual os valores de ruído são declarados.
- DB A-ponderado: medida de nível sonoro ajustada à sensibilidade do ouvido humano, usada nos valores de ruído.
- OEM: Fabricante que revende a máquina montada; é pelo canal OEM que a variante de 64 GB sai.
- DGX OS: Sistema Linux baseado em Ubuntu que vem na máquina, o mesmo tipo usado nas plataformas DGX.
- NGC: Catálogo da NVIDIA de modelos, contêineres, SDKs e ferramentas.

Fonte: <https://nvidia.com/en-us/products/workstations/dgx-spark>

## Para onde ir depois

Depois de ler a especificação, o próximo passo é material de prática: os playbooks da plataforma trazem receitas passo a passo para sair do zero em projetos, e a documentação de gestão empresarial é o ponto de partida para quem precisa operar mais de uma máquina em ambiente corporativo.

- Abra os playbooks do DGX Spark e escolha um roteiro do seu domínio, do protótipo de agente ao desenvolvimento de alto desempenho.
- Consulte a documentação de NVIDIA Sync para montar o acesso remoto antes de encostar na caixa.
- Leia o playbook de cabos e switch para comparar o seu plano de cluster com as topologias documentadas.
- Estude a página de gestão empresarial do DGX Spark, cujos recursos valem tanto para a versão de 128 GB quanto para a de 64 GB.
- Percorra o catálogo NGC para ver modelos e ferramentas disponíveis, com o NVIDIA Developer Program como porta de entrada gratuita.
- Confira a documentação do NeMo, das bibliotecas RAPIDS, do PyTorch e do Jupyter para montar o ambiente de ajuste fino e de dados.
- Estude o repositório do Qwen3-Coder e o servidor MCP da Arm para reproduzir o caso de migração de x86 para Arm.
- Leia a página de NVIDIA Local AI e as páginas de OpenShell, NemoClaw, Nemotron e Open Agent Safety Platform para separar modelos, runtime e governança.
- Veja as postagens de 5 de janeiro e de 2 de outubro de 2026 sobre otimizações de software e a chegada da variante de 64 GB.
- Antes de adotar qualquer ferramenta de projeto, confirme a documentação do AI Workbench sobre a retirada anunciada e planeje contêineres próprios.

Fonte: <https://docs.nvidia.com/dgx/dgx-spark/enterprise-manageability.html>

## Além do vídeo

- O código de produto listado na ficha técnica é 940-54242-0000, descrito como GB10 Grace Blackwell Superchip com 20 núcleos Arm (10 Cortex-X925 + 10 Cortex-A725), 128 GB LPDDR5x e até 4 TB de SSD NVMe M.2.
- A ficha técnica traz 1x NVENC e 1x NVDEC, os blocos dedicados de codificação e decodificação de vídeo.
- Conectividade sem fio da caixa: WiFi 7 e Bluetooth 5.4.
- Saída de áudio por HDMI multicanal e uma porta Ethernet RJ-45 de 10 GbE, além das portas QSFP.
- A tabela de ruído declara o somador estatístico de verificação Kv em 3 decibéis nos dois modos de operação, e informa medições feitas em conformidade com a norma ECMA-74 e declaradas pela ECMA-109.
- A página menciona os sistemas DGX Spark de parceiros OEM preferenciais, como opção de compra de máquinas já montadas por esses fabricantes.
- O material de recursos cita a postagem de 16 de março de 2026 sobre escalar agentes autônomos e cargas de trabalho no DGX Spark.
- Entre os vídeos listados estão o de 15 de outubro de 2025 sobre a entrega de DGX Spark a desenvolvedores, pesquisadores, estúdios criativos e robótica, e o de 5 de janeiro de 2026 sobre montar um assistente de IA com Hugging Face na plataforma.
- A FAQ descreve o perfil de usuário da máquina: desenvolvedores de IA, pesquisadores, cientistas de dados e estudantes que precisam de computação local permanente, sozinhos ou como parte de uma frota empresarial.
- No repositório citado como referência de ajuste fino, a versão anunciada é a NeMo Speech 3.1.0, disponível também como contêiner NGC 26.11, com requisitos mínimos de Python 3.12 ou acima e PyTorch 2.7 ou acima.
- A página apresenta o DGX Spark HPC Developer Kit como o arranjo de quatro nós ligados em anel direto, sem switch de alta velocidade, para desenvolver e depurar aplicações e testar fluxos multi-nó.
- A plataforma é posicionada para inferência, ajuste fino, ciência de dados e desenvolvimento de borda com modelos de linguagem, imagem, vídeo e multimodais, no mesmo enquadramento de quem prototipa local e avalia migração para o NVIDIA DGX cloud.
