# Com EUA apertando exportação, DeepSeek roda modelo na Huawei

_2026-12-02 · noticia_

Esta apostila explica o anúncio da DeepSeek de que publicou código para rodar seu modelo mais recente, o V4.1 Flash, em chips Ascend, da Huawei. Você vai entender o que é o DeepInfer, por que a inferência pesa no custo de servir IA e por que os controles de exportação dos EUA entram nessa história. Também vai separar o que é fato do que é alegação da empresa e ver o limite de depender de uma plataforma específica. No fim, terá um roteiro para checar o repositório oficial e a licença antes de agir.

## O fato

A DeepSeek, empresa de inteligência artificial sediada em Hangzhou, na China, anunciou um marco: conseguiu rodar seus modelos em chips da Huawei Technologies. Segundo a reportagem do South China Morning Post publicada em 2 de dezembro de 2026, a empresa disse, na terça-feira, que publicou como código aberto a versão otimizada de inferência do DeepInfer, o framework que executa seu modelo mais recente, o DeepSeek V4.1 Flash, na plataforma Ascend, da Huawei.

Código aberto quer dizer que o código fica publicado para que outras pessoas possam ler e usar, dentro das regras da licença que o acompanha. Nesse caso, o que foi liberado é a parte que faz o modelo rodar de forma otimizada nesses chips, e não o modelo em si.

Fonte: <https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny>

## Por que isso importa

O anúncio acontece em um momento de pressão sobre o acesso a chips. Os Estados Unidos apertaram os controles de exportação, que são regras do governo que limitam a venda de tecnologia avançada para outros países. A Nvidia, principal fabricante de chips usados em IA, está sob escrutínio e sujeita a controles mais rígidos. Na China, a indústria de IA tenta usar semicondutores desenvolvidos no próprio país para sustentar serviços em grande escala.

Para entender a importância, é preciso separar treinamento de inferência. Treinar um modelo é o processo longo de ensiná-lo. Inferência é usar esse modelo já pronto para responder a uma pergunta ou gerar um texto. Cada resposta consome computação, e um serviço com muitos usuários faz isso milhões de vezes. Por isso a inferência aparece na conta mensal de quem opera IA em escala, e é por aí que a disputa por hardware chega ao bolso.

Fonte: <https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny>

## O que a DeepSeek publicou: o DeepInfer

![O modelo V4.1 Flash roda no DeepInfer, que executa na plataforma Ascend, da Huawei.](figuras/03-o-que-a-deepseek-publicou-o-deepinfer.png)

_O modelo V4.1 Flash roda no DeepInfer, que executa na plataforma Ascend, da Huawei._

O DeepInfer é um framework, ou seja, um conjunto de programas que organiza a execução de um modelo de IA. Ele funciona como o motor que roda os modelos da empresa. Em outubro, a DeepSeek já tinha publicado o framework como código aberto. Agora, ela liberou o código de inferência otimizado para a plataforma Ascend, o que faz o V4.1 Flash rodar em chips feitos na China, como alternativa direta ao hardware da Nvidia.

O repositório oficial está em github.com/deepseek-ai/DeepInfer. Ali estão os arquivos do projeto. Quem quer estudar a parte otimizada para Ascend deve começar por esse endereço, e não por cópias ou resumos de terceiros.

Fonte: <https://github.com/deepseek-ai/DeepInfer>

## A alegação de desempenho e de uso real

Segundo a própria DeepSeek, com o código otimizado, o framework atingiu níveis de latência de inferência e de eficiência de custo que a empresa descreve como líderes no mundo. Latência é o tempo entre o pedido e a resposta: quanto menor, mais rápido o serviço parece para quem usa. Eficiência de custo mede quanto de computação e de dinheiro é gasto para entregar cada resposta.

A empresa também afirma que a versão atualizada já atende grandes volumes de tráfego de usuários em produção, ou seja, em uso real e não em teste. Essas são afirmações da DeepSeek, e a reportagem as apresenta como declaração da empresa. Elas indicam o que a companhia quer mostrar, mas não substituem medição independente, comparação direta com outras soluções ou números detalhados.

Fonte: <https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny>

## O objetivo: reduzir o custo operacional

O objetivo claro da empresa é o custo operacional. O código foi publicado para baratear serviços que rodam em chips Ascend, da Huawei, sobretudo serviços grandes, com muitos usuários ao mesmo tempo. Custo operacional é o gasto contínuo de manter um serviço no ar: energia, equipamento, computação e manutenção.

Isso muda a disputa. Ela deixa de ser só sobre quem tem o maior modelo e passa a ser sobre quem consegue servir modelos grandes com hardware próprio a um preço que se sustente.

Fonte: <https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny>

## O limite: o ganho fica preso à Ascend

![O ganho do código aparece na Ascend 950DT; em Nvidia ou outro fabricante, não de imediato.](figuras/06-o-limite-o-ganho-fica-preso-a-ascend.png)

_O ganho do código aparece na Ascend 950DT; em Nvidia ou outro fabricante, não de imediato._

Mas há um limite técnico: o código mira a plataforma Ascend, então o ganho fica preso a esse hardware. O repositório descreve otimizações de inferência para NPUs Huawei Ascend 950DT rodando o modelo DeepSeek-V4.1-Flash. NPU é um processador feito para os cálculos das redes neurais que formam os modelos de IA.

Na prática, quem roda modelos em outra infraestrutura, com chips da Nvidia ou de outro fabricante, não ganha isso de imediato. Antes de tirar conclusões para o seu caso, é preciso saber qual hardware você usa. O anúncio fala de produção, e produção exige mais do que um código publicado: exige equipamento, operação e manutenção.

Fonte: <https://github.com/deepseek-ai/DeepInfer>

## Os números

![Sequência de datas: código aberto em outubro, anúncio na terça-feira e reportagem em 2 de](figuras/07-os-numeros.png)

_Sequência de datas: código aberto em outubro, anúncio na terça-feira e reportagem em 2 de_

A reportagem traz poucos números, e cada um pede cuidado para ser lido.

- 2 de dezembro de 2026: data de publicação da reportagem do South China Morning Post sobre o anúncio. Não é a data em que o código foi publicado, e sim a data da matéria.
- Terça-feira: dia em que, segundo a reportagem, a DeepSeek anunciou o código otimizado. A matéria não diz o horário exato do anúncio.
- Outubro: mês em que o DeepInfer já tinha sido publicado como código aberto, antes da versão otimizada para Ascend.
- Ascend 950DT: modelo de NPU da Huawei indicado no repositório para rodar o DeepSeek-V4.1-Flash. Vale apenas para esse hardware e esse modelo.

Fonte: <https://github.com/deepseek-ai/DeepInfer>

## O que muda para você

Se você só usa um chatbot de IA no celular, nada muda de imediato. A escolha de chips acontece nos bastidores dos serviços, e o usuário sente o efeito, se sentir, em preço e velocidade ao longo do tempo.

Exemplo: imagine uma empresa que oferece atendimento automático para milhares de clientes por dia. Ela paga a inferência de cada resposta. Se um código como esse reduzisse o custo por resposta em um hardware que ela já possui, a conta mensal mudaria. Mas isso só vale se a empresa usar chips Ascend e o modelo indicado, e só depois de medir o resultado no próprio serviço.

## O que fazer hoje

1. Abra o repositório oficial em https://github.com/deepseek-ai/DeepInfer. Resultado esperado: a página do projeto DeepInfer, com os arquivos publicados pela DeepSeek.
2. Leia a licença indicada no repositório. Resultado esperado: você confirma que o código está sob a licença Apache 2.0 e sabe o que pode fazer com ele.
3. Confira qual hardware você usa. Resultado esperado: você sabe se é Ascend 950DT ou outra família de chips, e se o código se aplica ao seu caso.
4. Leia a reportagem do South China Morning Post para ver o contexto completo do anúncio. Resultado esperado: você separa o que a reportagem relata do que é alegação da empresa.

Fonte: <https://github.com/deepseek-ai/DeepInfer>

## O que conferir

Antes de confiar em qualquer número de desempenho, separe o que é fato do que é hipótese. Fato: a DeepSeek publicou o código, e o repositório existe no endereço indicado. Alegação da empresa: os níveis de latência e de custo descritos como líderes no mundo e o uso em produção com grandes volumes de usuários.

O ganho descrito vale para a plataforma Ascend. Se você não usa esse hardware, não tire conclusões diretas. Anúncio de código aberto também não é o mesmo que um serviço rodando em escala: a reportagem relata o anúncio, e os resultados de cada operação dependem de como o código é usado.

- Trate a latência e o custo citados como afirmações da DeepSeek até ter medições próprias.
- O código tem como alvo a Ascend: sem esse hardware, o ganho não se aplica diretamente.
- A licença Apache 2.0 define o que você pode fazer com o código. Leia-a antes de usar ou redistribuir.
- Não confunda código publicado com serviço em produção: são etapas diferentes.

Fonte: <https://github.com/deepseek-ai/DeepInfer>

## Glossário

- Inferência: uso de um modelo de IA já treinado para gerar respostas.
- Treinamento: processo longo de ensinar um modelo a partir de dados.
- Latência: tempo que passa entre o pedido e a resposta.
- Framework: conjunto de programas que organiza a execução de um modelo de IA.
- Ascend: família de chips de IA desenvolvida pela Huawei.
- NPU: processador feito para os cálculos das redes neurais.
- Código aberto: código publicado para que outros possam ler e usar, conforme a licença.
- Licença Apache 2.0: licença de código aberto que define as regras de uso do código.
- Controles de exportação: regras do governo que limitam a venda de tecnologia para outros países.
- Nvidia: fabricante de chips muito usados em IA.

## Para onde ir depois

- Leia o repositório oficial em github.com/deepseek-ai/DeepInfer e a licença antes de qualquer uso.
- Leia a reportagem completa do South China Morning Post para entender o contexto do anúncio.
- Pratique: explique com as suas palavras a diferença entre treinar e fazer inferência de um modelo.
- Ao comparar serviços de IA, pergunte qual é o custo de inferência por resposta, e não só o tamanho do modelo.

## Além do vídeo

- O DeepInfer já tinha sido publicado como código aberto em outubro, em versão separada da otimização para Ascend.
- O código otimizado está sob a licença Apache 2.0, segundo o repositório oficial.
- O repositório descreve otimizações para NPUs Huawei Ascend 950DT rodando o modelo DeepSeek-V4.1-Flash.
- A reportagem foi publicada pelo South China Morning Post em 2 de dezembro de 2026.
