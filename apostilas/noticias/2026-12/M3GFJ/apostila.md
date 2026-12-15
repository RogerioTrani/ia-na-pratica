# Uma máquina de mesa pode proteger dado da empresa?

_2026-12-15 · noticia_

A Dharma-AI, uma das startups escolhidas pela Lenovo e pela NVIDIA, montou em um hackathon de dois dias um sistema que protege dados confidenciais antes que qualquer pedido saia da empresa rumo a uma IA externa. Esta apostila explica por que filtrar CPF não basta, como funciona a regra de três níveis de sensibilidade e o papel do anonimizador, do OCR e do modelo de decisão. Também mostra o que os números medidos dizem e o que não dizem. Ao final, você saberá avaliar uma proposta parecida: quais perguntas fazer, quais métricas olhar e por que uma única entidade perdida pode vazar um documento inteiro.

## O fato

Em 28 e 29 de novembro, cinco integrantes da Dharma-AI passaram o fim de semana na fábrica da Lenovo, em Indaiatuba, num hackathon promovido pela Lenovo e pela NVIDIA. A tarefa era construir algo na ThinkStation PGX, uma máquina desktop da Lenovo com o chip NVIDIA GB10 Grace Blackwell e 128 GB de memória unificada.

Nesses dois dias, a equipe treinou dois modelos, quantizou dois, serviu quatro ao mesmo tempo e montou dois laços de aprendizado contínuo, que atualizaram os modelos treinados quatro vezes durante a noite. Tudo rodou em uma única máquina. O objetivo era permitir que as pessoas usem os assistentes de IA de que já dependem sem que informações sensíveis da empresa saiam junto com cada pedido. O relato foi publicado em 9 de dezembro de 2026.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Por que isso importa

A IA generativa já faz parte do trabalho diário, inclusive em empresas que a proíbem. Numa pesquisa da Gartner com 302 líderes de cibersegurança, feita de março a maio de 2025, 69% das organizações suspeitavam ou tinham evidência de funcionários usando ferramentas de IA generativa públicas que a empresa havia proibido. Proibir, portanto, não impede o uso. Sem um perímetro, a informação sensível já sai, sem controle e sem registro.

A Gartner também projeta que, até 2030, mais de 40% das empresas devem sofrer incidentes de segurança ou de conformidade causados por esse uso sem autorização. Conformidade quer dizer seguir as regras da empresa e da lei. Por isso a pergunta muda: não é mais se o uso acontece, e sim o que pode atravessar a fronteira e quem decide isso.

O conceito por trás do sistema é o perímetro: uma linha que separa o que pode sair da empresa do que deve ficar na máquina da própria empresa. O sistema da Dharma-AI decide, para cada pedido, de que lado ele cai.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Por que filtrar dado pessoal não basta

A saída mais comum é filtrar dados pessoais antes de o pedido sair. A equipe testou essa ideia com documentos de demonstração e ela falhou em três pontos.

Primeiro, propriedade intelectual não tem CPF. Fórmulas de produto, código-fonte, roadmap e dados de pesquisa e desenvolvimento não trazem identificador de pessoa. Exemplo: uma ata de reunião de conselho com teto de aquisição de R$ 195 milhões, reajuste de 12,4% e corte de 140 vagas não tem nenhuma entidade pessoal. Um filtro de dado pessoal perfeito deixaria esse documento passar inteiro.

Segundo, segredo não é dado pessoal. Senhas de banco de dados, chaves de API, chaves da AWS e tokens JWT guardados em log exigem outra regra. O CPF, que é o número de pessoa física brasileiro, é só uma parte do problema.

Terceiro, algumas tarefas dependem do dado real. Validar um CPF exige o número verdadeiro, e um marcador como [CPF_1] não tem dígito verificador para conferir. Por isso a decisão sobre o que sai não pode depender só do dado pessoal. Ela precisa considerar o que o conteúdo é e do que a tarefa precisa.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## A política de três níveis

![Os três níveis de sigilo, do conteúdo que segue normal ao que fica na máquina.](figuras/04-a-politica-de-tres-niveis.png)

_Os três níveis de sigilo, do conteúdo que segue normal ao que fica na máquina._

Cada pedido, de qualquer pessoa da empresa, é classificado na máquina em um de três níveis de sigilo. A classificação é feita página por página. O nível depende do que torna o conteúdo sensível.

No primeiro nível, o conteúdo não é sensível e segue normalmente. No segundo, o conteúdo é anonimizável: os valores sensíveis viram marcadores, e o valor real fica guardado na própria máquina. No terceiro, o conteúdo não pode ser anonimizado, e o pedido inteiro fica no computador. Basta uma página desse tipo para tudo ficar local.

A linha entre o primeiro e o segundo nível é o que torna o conteúdo sensível. Exemplo: um comprovante de PIX é sensível por causa dos nomes, CPFs e números de conta que traz. Sem eles, a tarefa ainda faz sentido, então a página é anonimizável. Já uma proposta de licitação é sensível por causa dos seus números, e esses números são a própria tarefa. Ela não pode ser anonimizada sem perder o sentido.

O sistema falha fechado: se o anonimizador ou o cofre de marcadores cai, nada sai da máquina. Se o modelo local cai, o usuário recebe um erro, e nunca uma passagem silenciosa para a nuvem.

O fluxo funciona assim. O pedido chega de um cliente de IA que o funcionário já usa, com uma instrução e um anexo em PDF, foto, Word, CSV ou Excel. O OCR local lê os anexos. A primeira decisão classifica a sensibilidade. A segunda avalia a complexidade do pedido como fácil, média ou complexa. No modo automático, o trabalho fácil fica no modelo local Nemotron, o médio vai ao Claude Sonnet e o complexo vai ao Claude Opus. Quando a resposta volta, a máquina troca os marcadores pelos valores reais, lidos de um cofre que não sai do equipamento. Toda decisão vai para um registro, usado em auditoria e no treino seguinte. A segunda decisão também é uma decisão de custo: trabalho fácil nunca paga chamada de API.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Anonimizador: 2 bilhões de parâmetros e 19 rótulos

O anonimizador é o modelo que encontra o dado sensível e o troca por um marcador. Ele é o Qwen3.5-2B, com um ajuste leve chamado LoRA de rank 16. O LoRA altera só pequenas camadas extras do modelo, sem retreinar tudo. O modelo tem 2 bilhões de parâmetros, que são os valores internos que guardam o que ele aprendeu.

Ele foi treinado para devolver apenas cada valor sensível e o seu rótulo. Quem monta os marcadores é o código, e não o modelo. Assim, o modelo não precisa manter a contagem nem a consistência em um documento longo. Os 19 rótulos seguem a LGPD, a lei brasileira de proteção de dados, e orientações da ANPD, a autoridade nacional de proteção de dados. Entre eles estão pessoa, CPF, conta bancária, chave PIX, endereço, dado de saúde e segredos.

O treino rodou na própria máquina durante o evento: 7.695 documentos, duas épocas e 68 minutos, com pico de memória de 10,95 GB. Com dados sintéticos, a troca funciona assim: a entrada « Pague a Marina Tavares, CPF 946.580.982-96 » sai como « Pague a [PESSOA_hash], CPF [CPF_hash] ». O modelo devolve a lista de valores e rótulos, e o código faz a substituição.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## DharmaOCR V2: vocabulário feito para o português

OCR é a leitura que transforma foto e PDF em texto. Antes de qualquer decisão, o texto precisa existir. Num benchmark publicado de documentos brasileiros, o DharmaOCR, na versão do artigo, marcou 0,925, contra 0,833 do Claude Opus 4.6, que a equipe descreve como o melhor modelo geral que testou. A versão usada no evento é outra, posterior à do artigo, e a nota de 0,925 não se aplica a ela.

Modelos gerais dividem o vocabulário entre dezenas de idiomas. Cada pedaço de palavra, chamado token, ocupa espaço na leitura e na escrita. Para o português, a equipe refez o tokenizador em duas etapas. Na primeira, removeu as escritas que nunca aparecem no corpus. O vocabulário do Qwen original caiu de 248.320 para 145.863 tokens, e depois foram mantidas 72.000 subpalavras, as mais úteis no corpus. O corpus tem 297 milhões de caracteres, metade texto jurídico e metade português brasileiro geral.

Na segunda etapa, a equipe juntou expressões que se repetem no português, chamadas macros. Foram mineradas 10.827 macros em cinco níveis: palavra, frase, cláusula, n-grama e estrutura. Cada uma virou um único token. A citação « nos termos do art. 42, parágrafo único, da Lei nº 8.078/1990 » caiu de 28 para 17 tokens. O vocabulário final ficou com 83.831 tokens, cerca de um terço do original.

Menos tokens significam menos trabalho por passo e menos passos por página. O treino seguiu três estágios: um aquecimento que atualiza só os vetores novos, depois o ajuste supervisionado e, por fim, uma etapa de preferência com DPO mascarado.

Quantização é reduzir a precisão dos números do modelo para ele ocupar menos memória. O DharmaOCR V2 roda em NVFP4, um formato de 4 bits da NVIDIA, com operações em hardware. Segundo a NVIDIA, esse formato corta a memória do modelo em cerca de 1,8 vez em relação ao FP8, e a perda de precisão é de 1% ou menos no DeepSeek-R1. Esses são números da NVIDIA para outro modelo. Numa máquina em que todos os processos dividem os mesmos 128 GB, essa economia decide quantos modelos cabem ao mesmo tempo.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Ressalva: recall de 96,2% ainda deixa vazar

Recall é a fração das entidades sensíveis que o sistema encontra. Um recall de 96,2% parece perto do fim, mas depende de como o documento é medido. A avaliação foi feita no pipeline completo como é servido, com modelo, validação da saída e expressões regulares, em 28 de novembro, com amostras fixas de cinco conjuntos.

No conjunto de segredos, os documentos têm de 10 a 20 entidades cada um. Perder uma só já deixa o documento vazar. Nesse conjunto, 15% dos documentos tiveram vazamento. Por isso, para um perímetro, o número que importa é o de documentos sem vazamento, e não só o recall médio.

Credenciais são o caso mais difícil para esse modelo. A equipe deixou esse problema para depois do hackathon e o colocou no topo da lista de melhorias. O modelo devolveu JSON válido em 100% dos 1.313 documentos testados.

Quantizado em NVFP4, o anonimizador encolhe para 2,8 GB e perde cerca de um ponto de recall. Mesmo com 128 GB disponíveis, a equipe o serviu sem quantizar, porque, nesse caso, uma entidade perdida pesa mais que a memória economizada.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Modelo de decisão: 98,5% no laboratório, 68,0% no tráfego real

![Resultado do modelo de decisão: 98,5% no laboratório e 68,0% no tráfego real.](figuras/08-modelo-de-decisao-98-5-no-laboratorio-68.png)

_Resultado do modelo de decisão: 98,5% no laboratório e 68,0% no tráfego real._

O modelo de decisão diz se o conteúdo pode sair, e em qual nível. É um ajuste fino do d1-600M, com 600 milhões de parâmetros. Ele não escreve texto. Recebe a instrução e o conteúdo e devolve uma probabilidade para cada opção, sem gerar tokens de saída. Por isso cada decisão leva cerca de 60 ms.

Há dois tipos de chamada local. A de sensibilidade roda por página e classifica em não sensível, anonimizável ou não anonimizável. A de complexidade roda por pedido, sobre o texto já anonimizado, e classifica em fácil, média ou complexa.

O treino usou dados sintéticos: 3.000 documentos com instruções, em dois blocos, um para cada chamada. Foram 2.403 documentos de treino, 3 épocas e 726 passos, com 51,4 minutos no PGX. O teste reservado tinha 298 documentos, 481 páginas e 137 pedidos. Na sensibilidade por página, a acurácia foi de 98,5% e o F1 macro de 98,3%. Na complexidade, a acurácia foi de 98,5%, com subestimação em 0,7% dos pedidos.

A precisão em conteúdo sensível foi de 100%: o modelo não deu alarmes falsos. Os 7 erros de sensibilidade foram todos no sentido de deixar algo sair. Das 93 páginas não anonimizáveis, 5 não foram reconhecidas: 2 sairiam como marcadores e 3 sairiam em texto claro.

Esse teste usa dados do mesmo gerador que produziu o treino, e isso deixa a nota otimista. Quando o modelo foi levado a rodadas ponta a ponta com os documentos de demonstração, tratou conteúdo confidencial como anonimizável. Em tráfego real, a acurácia caiu para 68,0%. Na manhã seguinte ao aprendizado contínuo, voltou a 87,6%.

O conjunto sintético do evento foi gerado por um modelo de fronteira a partir de um prompt curto, sem revisão de ninguém. A equipe admite que faltou tempo para gerar dados mais robustos e revisar casos. A queda para 68,0% é o efeito desse descompasso entre o treino genérico e o uso real.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Aprendizado contínuo sem parar o serviço

Aprendizado contínuo é o sistema melhorar com o próprio uso. Aqui ele funciona em dois laços, um para o anonimizador e outro para o modelo de decisão. Cada laço tem quatro partes: um juiz, um aprendiz-sombra, um gatilho e um portão.

O juiz é o Nemotron, que revisa as chamadas registradas quando a máquina está ociosa. Para o anonimizador, ele dá um veredito por item extraído: correto, excesso, ou valor certo com rótulo errado, e lista o que faltou, com consenso de várias passadas. Para o modelo de decisão, ele escolhe a opção que considera correta. O juiz divide o servidor com os usuários, então precisa poder ser interrompido. Quando um pedido de usuário chega à rota local, o trabalhador fecha a conexão do juiz, o vLLM aborta a geração, e a saída parcial é guardada para ser retomada depois. O usuário não espera pelo juiz.

Cada modelo em produção tem uma sombra ao lado, um adaptador LoRA que começa como cópia do campeão. A avaliação é prequencial: cada chamada julgada primeiro pontua a sombra e só depois vira exemplo de treino. A sombra dá um passo de gradiente por chamada, com reprodução de exemplos anteriores.

A sombra vira candidata quando a média móvel do seu ganho sobre o campeão tem intervalo de confiança acima de zero. A candidata é testada num conjunto ouro auditado, com 150 documentos para o anonimizador e 45 itens para o modelo de decisão, usando bootstrap pareado. Ela só é promovida se a melhora for estatisticamente significativa. A troca acontece na memória, sem reinício e sem fundir pesos. Se a sombra piora, volta a ser uma cópia do campeão. Como os veredictos do Nemotron podem estar errados, a promoção depende do conjunto auditado. O juiz só gera sinal de treino.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Uma máquina de mesa com sete processos de IA

![Os processos de IA que dividem a memória de 128 GB da máquina de mesa.](figuras/10-uma-maquina-de-mesa-com-sete-processos-d.png)

_Os processos de IA que dividem a memória de 128 GB da máquina de mesa._

Os 128 GB de memória, compartilhados entre CPU e GPU, abrigaram ao mesmo tempo o OCR, o anonimizador, o modelo de decisão, um modelo local de 30 bilhões de parâmetros e os dois laços de aprendizado. O Nemotron 3.5 30B-A3B roda inteiro em NVFP4, com cerca de 24 GB. Os três servidores vLLM reservam 45% da memória no total, o que deixou espaço para as sombras treinarem enquanto o gateway atendia pedidos.

A regra de escalonamento é a de tempo real primeiro. Pedidos de usuário nunca esperam; treino e julgamento ocupam as lacunas. Quando um usuário chega, o juiz libera seu espaço e retoma depois. Na rodada ponta a ponta, com aprendizado contínuo ligado, foram medidos 1.728 pedidos.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Os números

- 69%: organizações que suspeitavam ou tinham evidência de uso de IA pública proibida, na pesquisa da Gartner com 302 líderes de cibersegurança (março a maio de 2025). Mede suspeita e evidência, não o tamanho do uso.
- Mais de 40% até 2030: projeção da Gartner de empresas que devem enfrentar incidentes de segurança ou de conformidade por uso não autorizado. É uma previsão, não uma medição.
- 0,925 contra 0,833: nota do DharmaOCR (versão do artigo) e do Claude Opus 4.6 em benchmark publicado de documentos brasileiros. Vale para aquele benchmark e para aquela versão.
- 248.320, 145.863 e 83.831 tokens: vocabulário do Qwen original, depois da remoção de escritas e depois das macros. O último é cerca de um terço do original.
- 28 para 17 tokens: tamanho da citação « nos termos do art. 42, parágrafo único, da Lei nº 8.078/1990 » depois da fusão em macros.
- 96,2%: recall de entidades no pipeline completo, em cinco conjuntos. Não diz quantos documentos inteiros ficaram sem vazamento.
- 15%: documentos com vazamento no conjunto de segredos, onde cada documento tem de 10 a 20 entidades.
- 98,5%, 68,0% e 87,6%: acurácia do modelo de decisão no teste sintético, no tráfego real e na manhã seguinte ao aprendizado contínuo.
- Cerca de 60 ms: tempo de cada decisão do modelo, sem geração de texto.
- 2,8 GB e 10,95 GB: tamanho do anonimizador em NVFP4 e pico de memória no treino do anonimizador.
- 1,8 vez e 1% ou menos: corte de memória do NVFP4 frente ao FP8 e perda de precisão no DeepSeek-R1, segundo a NVIDIA.
- 7 erros de sensibilidade no teste sintético, todos no sentido de deixar algo sair.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## O que muda para você

Se a sua empresa usa IA externa, a decisão não é usar ou não usar. A pergunta passa a ser o que pode sair, em que página, e quem decide isso. Um filtro de dado pessoal responde só a uma parte dessa pergunta.

Exemplo: uma empresa recebe uma proposta de licitação em PDF com preços e prazos. Os números são a tarefa, então a página não é anonimizável e o pedido inteiro fica no computador local. Agora imagine um comprovante de PIX com nomes, CPFs e contas. Esses dados podem ser trocados por marcadores, e a análise continua fazendo sentido. Nos dois casos, a regra é a mesma, mas o resultado muda.

Ao avaliar uma solução parecida, pergunte três coisas: qual é o recall no conjunto de documentos com segredos, e não só a média; qual foi a acurácia em tráfego real, e não só em dados sintéticos; e o que acontece quando um componente cai. No sistema descrito, a resposta para a última é que nada sai.

## O que conferir

- O recall de 96,2% não garante documentos sem vazamento. Em documentos com 10 a 20 entidades, uma perdida basta para vazar, e 15% dos documentos do conjunto de segredos vazaram.
- Credenciais, como senhas e chaves de API, são o caso mais difícil para o anonimizador. A equipe deixou esse ponto para depois do hackathon.
- A nota de 98,5% veio de dados sintéticos do mesmo gerador do treino. Em tráfego real, a acurácia do modelo de decisão foi de 68,0%, e voltou a 87,6% após o aprendizado contínuo.
- Os dados sintéticos do evento foram gerados sem revisão de ninguém, por falta de tempo.
- Os 7 erros de sensibilidade vão todos no sentido de deixar algo sair. Num perímetro, esse é o tipo de erro que mais importa.
- O 0,925 é da versão do artigo, e a versão do evento é outra. A nota não se transfere automaticamente.
- Os números de 1,8 vez de memória e 1% de perda são da NVIDIA e se referem ao DeepSeek-R1, não a este sistema.
- O juiz Nemotron pode errar. Por isso, nenhuma sombra é promovida sem passar no conjunto ouro auditado de 150 documentos ou 45 itens.
- A latência do OCR e do Nemotron não foi publicada. Ambas sobem muito quando a GPU é compartilhada com o aprendizado contínuo.
- Fato e projeção são coisas diferentes. O número de mais de 40% até 2030 é uma previsão da Gartner.
- A própria equipe planeja tornar o limite mais conservador, para que o pedido fique local na dúvida.

## Glossário

- Anonimização: troca de um dado sensível por um marcador, como [CPF_1].
- CPF: número de pessoa física, o identificador fiscal de cada pessoa no Brasil.
- Dado pessoal (PII): informação que identifica uma pessoa, como nome, CPF ou número de conta.
- LGPD: lei brasileira de proteção de dados pessoais.
- ANPD: autoridade nacional de proteção de dados, que orienta a aplicação da LGPD.
- Conformidade: seguir as regras da empresa e da lei sobre o uso de dados e de sistemas.
- OCR: leitura que transforma imagens e PDFs em texto.
- Token: pedaço de palavra que o modelo lê e escreve. O vocabulário é a lista de todos os pedaços que ele conhece.
- Macro: expressão que se repete muito num idioma e passa a ser tratada como um único token.
- Quantização: redução da precisão dos números do modelo para ele ocupar menos memória.
- NVFP4: formato de 4 bits da NVIDIA, com operações feitas em hardware.
- LoRA: ajuste leve que altera só pequenas camadas extras de um modelo.
- Fine-tune: ajuste de um modelo já treinado com dados específicos de uma tarefa.
- Recall: fração das entidades sensíveis que o sistema encontra.
- Gateway: serviço intermediário que recebe os pedidos e os encaminha ao modelo certo.
- Fail closed: quando um componente falha, nada sai; o sistema bloqueia em vez de liberar.
- Aprendizado contínuo: o sistema melhora com o próprio uso, sem parar o serviço.

## Para onde ir depois

- Próximo passo do time: retreinar o modelo de decisão com dados reais, incluindo conteúdo confidencial que não tem identificador pessoal, e testar modelos um pouco maiores.
- Próximo passo do time: reduzir os vazamentos do anonimizador, começando por segredos e credenciais.
- Próximo passo do time: aplicar o OCR com a predição de múltiplos tokens, que a equipe já usa em produção.
- Próximo passo do time: tornar mais conservador o limite de não anonimizável, para que o pedido fique na máquina quando houver dúvida.
- Próximo passo do time: proteger chamadas de ferramentas e servidores MCP de ponta a ponta, e apontar outros harnesses, como o Codex, para o mesmo gateway.
- Para praticar: pegue um documento da sua rotina e classifique cada página nos três níveis, anotando o que tornaria cada uma sensível.

## Além do vídeo

- O gateway é um serviço FastAPI que fala o formato Messages da Anthropic, e já tem um stub de tradução para o formato OpenAI, caminho para harnesses como o Codex.
- O cofre de marcadores é uma instância Redis persistida na máquina. Restaurar os valores numa resposta leva de 1 a 2 ms.
- As conversas são incrementais: o cliente reenvia o histórico a cada mensagem, o gateway não repete o OCR e só anonimiza o conteúdo novo.
- O treino do OCR usou a predição de múltiplos tokens, que a equipe diz ter cortado a latência em 48% em testes internos em fatias de meia H100.
- O conjunto sintético do evento tinha 3.000 documentos com instruções, em dois blocos, um para cada chamada do modelo de decisão.
