# Filtro de CPF deixa passar ata de R$ 195 milhões sem dado pessoal

_2026-12-13 · reportagem_

Esta apostila explica como uma empresa pode usar assistentes de IA sem deixar dados sensíveis saírem a cada pedido. Ela mostra por que um filtro que apaga CPF e nomes não basta, como o sistema classifica cada página de um documento em três níveis e como o texto só segue para a nuvem com marcadores no lugar dos valores reais. Também apresenta os três modelos locais da Dharma-AI, os números medidos e os limites ainda abertos. Ao terminar, você saberá avaliar se um documento pode sair da empresa, quais páginas exigem cuidado e onde testar o leitor público de documentos da equipe.

## O contexto

Muitas empresas, sobretudo as de setores regulados, já usam assistentes de IA no dia a dia, mesmo quando a política interna proíbe. Uma pesquisa da Gartner com 302 líderes de cibersegurança, feita de março a maio de 2025, mostrou que 69% das organizações suspeitam ou têm evidências de funcionários usando ferramentas públicas de IA generativa que a empresa proíbe. A mesma Gartner prevê que, até 2030, mais de 40% das empresas enfrentarão incidentes de segurança ou conformidade causados por esse uso não autorizado.

Proibir as ferramentas não impediu o uso. Sem uma fronteira definida, informações sensíveis já saem da empresa sem controle e sem registro. A pergunta que a empresa precisa responder é outra: o que pode atravessar a fronteira quando alguém usa uma IA externa, e quem decide isso.

A proposta da Dharma-AI, startup brasileira de pesquisa em IA, foi testada durante um hackathon da Lenovo e da NVIDIA, em 28 e 29 de novembro, em Indaiatuba. A equipe usou uma ThinkStation PGX, computador de mesa da Lenovo com o chip NVIDIA GB10 Grace Blackwell e 128 GB de memória unificada, e montou um perímetro que roda inteiro dentro da empresa.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Por que um filtro de dados pessoais não basta

A resposta mais comum é um filtro que remove dados pessoais antes de o pedido sair. A equipe testou essa ideia com documentos de demonstração e ela falhou em três pontos.

O primeiro é a propriedade intelectual. Fórmulas de produto, código-fonte, planos de produto e dados de pesquisa e desenvolvimento não trazem nenhum identificador pessoal. Um exemplo do próprio teste é a ata de uma reunião de conselho com teto de aquisição de R$ 195 milhões, reajuste de preço de 12,4% e corte de 140 posições. Ela não tem nenhuma entidade de dado pessoal, e um filtro perfeito a deixaria passar inteira.

O segundo é o segredo. Senhas de banco de dados, chaves de API, chaves AWS e tokens JWT que aparecem em um log não identificam ninguém, mas não podem sair. Eles exigem uma regra própria.

O terceiro é a tarefa que depende do dado real. Conferir se um CPF é válido exige o número verdadeiro, porque o marcador [CPF_1] não tem os dígitos verificadores. Por isso a decisão sobre o que sai precisa considerar o que o conteúdo é e o que a tarefa exige, e não apenas a presença de dados pessoais. O CPF, lembrando, é o número de cadastro de pessoa física no Brasil, o identificador pessoal mais comum nos documentos que os clientes da equipe lidam.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## A política: três níveis de sensibilidade

Todo pedido, vindo de qualquer pessoa da empresa, é classificado na PGX em um de três níveis de confidencialidade, avaliado página por página. Os níveis são N, não sensível; A, anonimizável; e X, não anonimizável.

A diferença entre A e X está em saber se a tarefa continua fazendo sentido sem o dado sensível. Um comprovante de PIX, sistema brasileiro de pagamento instantâneo, é sensível por causa de nomes, CPFs e números de conta, mas a tarefa de entender o comprovante sobrevive sem eles. Já uma proposta de licitação perde o sentido sem os próprios números, que são a própria tarefa.

A política também define o comportamento em falha. Se o anonimizador ou o cofre de marcadores estiver fora do ar, nada sai. Se o modelo local estiver fora do ar, o usuário recebe um erro, e nunca um desvio silencioso para a nuvem.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Como o fluxo funciona na máquina

![Fluxo do pedido: leitura local, classificação por página, anonimização e envio do texto ao](figuras/04-como-o-fluxo-funciona-na-maquina.png)

_Fluxo do pedido: leitura local, classificação por página, anonimização e envio do texto ao_

Tudo roda em uma única ThinkStation PGX dentro da empresa. Os modelos externos ficam fora dela e só veem marcadores. O pedido chega pelo Claude, a ferramenta que o funcionário já usa, com instrução e anexo, que pode ser PDF, foto, Word, CSV ou Excel. O leitor local DharmaOCR V2 lê os anexos de PDF e imagem na própria PGX.

Em seguida, a primeira decisão classifica a sensibilidade de cada página. Se qualquer página for X, o pedido inteiro fica local. Se houver conteúdo A, os valores sensíveis são trocados por marcadores pelo anonimizador, e a lista que liga cada marcador ao valor real fica no cofre, que nunca sai da máquina. Conteúdo N não passa por essa etapa.

Depois vem a segunda decisão, que avalia a complexidade do pedido como fácil, média ou complexa. No modo Auto, o pedido fácil fica no Nemotron, dentro da PGX, a média vai para o Claude Sonnet e a complexa para o Claude Opus. A complexidade só é avaliada em pedidos que podem sair, e sobre o texto já anonimizado. A resposta volta, e a PGX troca os marcadores pelos valores reais em 1 a 2 ms. Toda decisão vai para um registro, usado para auditoria e para o treino seguinte.

Esse desenho também é uma decisão de custo. Trabalho fácil nunca paga uma chamada de API, o médio paga o Sonnet, e só o complexo paga o Opus.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## DharmaOCR V2: leitura de documentos em português

O DharmaOCR V2 é o leitor de documentos da Dharma-AI. Ele transforma PDF e foto em texto e roda na própria máquina. A primeira etapa do fluxo depende dele, porque toda a triagem parte do texto que ele lê.

O vocabulário foi refeito para o português dos documentos brasileiros. Modelos gerais dividem o vocabulário entre dezenas de idiomas. A equipe reconstruiu o tokenizador em duas etapas. Primeiro, removeu os sistemas de escrita que não aparecem no português e manteve 72.000 subpalavras entre as mais úteis do corpus, que tinha 297 milhões de caracteres, metade texto jurídico e metade português geral do Brasil. Depois, juntou expressões que o português repete, como uma citação legal que caiu de 28 para 17 tokens. Tokens são os pedaços em que o modelo quebra cada frase. O vocabulário final tem 83.831 tokens, cerca de um terço do original, que tinha 248.320. Menos tokens por página significam menos trabalho por página.

O modelo roda em NVFP4, formato de números de 4 bits que o hardware executa diretamente. A própria NVIDIA informa que ele corta a memória do modelo em cerca de 1,8 vez em relação ao FP8, que usa 8 bits, com perda de precisão de 1% ou menos no DeepSeek-R1, segundo a empresa. Numa máquina em que todos os processos dividem 128 GB, essa economia decide quantos modelos cabem ao mesmo tempo.

O DharmaOCR V2 não tem download público, porque é um modelo interno da empresa. A família tem um irmão público, o Dharma-OCR-LITE, com 3 bilhões de parâmetros, disponível em huggingface.co/Dharma-AI/Dharma-OCR-LITE.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## O anonimizador: 19 tipos de dado sensível

O anonimizador troca os valores sensíveis por marcadores. Ele é um ajuste feito pela Dharma-AI sobre o Qwen3.5-2B, modelo base público da Qwen, com 2 bilhões de parâmetros, que são os números ajustados durante o treino. O ajuste é do tipo LoRA, que altera o modelo base com um pequeno conjunto de pesos, no caso com rank 16. Não há peso público publicado para esse ajuste, então o que está disponível para uso é o modelo base, em huggingface.co/Qwen.

Os 19 tipos de dado seguem a LGPD, a lei brasileira de proteção de dados, e a orientação da ANPD, a autoridade nacional de proteção de dados. Entre eles estão pessoa, CPF, conta bancária, chave PIX, endereço, dado de saúde e segredos. Um exemplo com dado sintético mostra o comportamento: a frase «Pague a Marina Tavares, CPF 946.580.982-96» vira «Pague a [PESSOA_hash], CPF [CPF_hash]». Repare que o modelo só devolve cada valor sensível e seu rótulo. Quem monta os marcadores é o código, e não o modelo. Assim, o modelo não precisa manter a contagem nem a consistência ao longo de um documento longo.

O treino ocorreu na PGX durante o evento: 7.695 documentos, duas épocas, 68 minutos, com pico de memória de 10,95 GB. Os dados combinam conjuntos abertos com documentos gerados pela própria equipe.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## O decisor: probabilidades, não texto

O decisor é um ajuste fino do d1-600M, com 600 milhões de parâmetros. Ele não gera texto. Lê a instrução e o conteúdo e devolve uma probabilidade para cada opção. Como não gera tokens de saída, uma decisão leva cerca de 60 ms. Ele não escreve a resposta: primeiro classifica cada página e depois avalia a complexidade do pedido, e é essa classificação que escolhe a rota.

Cada pedido faz dois tipos de chamada local. A de sensibilidade roda por página, sobre a instrução e o conteúdo da página, e responde N, A ou X. A de complexidade roda por pedido, sobre a instrução e o texto já anonimizado, e responde fácil, média ou complexa.

O modelo foi treinado com 2.403 documentos sintéticos, em 3 épocas e 726 passos, com taxa de aprendizado de 2e-5 no tronco e 1e-4 na cabeça de classificação. O treino levou 51,4 minutos na PGX. O decisor é um modelo interno, sem repositório público para baixar.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Como funciona na prática

Exemplo: um funcionário de compras envia ao assistente um contrato em PDF e pede um resumo das cláusulas de pagamento. A PGX lê o PDF com o DharmaOCR V2 e classifica as páginas. Se o contrato tiver um anexo com dados de conta bancária de fornecedores, essas páginas são A: o anonimizador troca conta, CPF e nome por marcadores, e o pedido segue com o texto anonimizado. Se alguma página for uma tabela de preços com os valores que são o próprio objeto da análise, ela é X e o pedido inteiro fica na máquina.

Exemplo: um comprovante de PIX com nomes e contas é A, porque a tarefa de identificar o tipo de pagamento continua fazendo sentido sem esses dados. Uma proposta de licitação cujo sentido está nos números é X. A mesma pessoa, usando a mesma ferramenta, pode ter pedidos em níveis diferentes, e o nível é decidido por pedido e por página.

Em seguida, a complexidade define o modelo que responde. Um resumo simples pode ficar no Nemotron, dentro da PGX, sem custo de API. Uma análise comparativa longa pode ir para o Claude Sonnet ou para o Claude Opus, conforme a avaliação do decisor. O funcionário continua no mesmo lugar, porque o gateway responde como se fosse o endereço da API.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## O gateway: o mesmo hábito, outra rota

O gateway é um serviço em FastAPI, escrito em Python, que roda na PGX. Ele fala o formato de mensagens da Anthropic, então o cliente do assistente aponta para ele como se fosse o endpoint do modelo. Por isso, nada muda para quem usa a ferramenta.

Como cada conversa é reenviada inteira a cada mensagem, o gateway não repete a leitura OCR. Ele anonimiza apenas o conteúdo novo. O cofre de marcadores é um Redis persistido na PGX, que guarda o mapa entre marcadores e valores reais.

O gateway já tem um esboço de tradução para o formato da OpenAI, caminho para outros clientes, como o Codex, usarem o mesmo perímetro.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Os números

![Recall de 96,2%: percentual de dados sensíveis que o anonimizador encontra, medido na máqu](figuras/10-os-numeros.png)

_Recall de 96,2%: percentual de dados sensíveis que o anonimizador encontra, medido na máqu_

Os números abaixo foram medidos na própria máquina ou no benchmark publicado pela equipe. Cada um vale só no recorte em que foi medido.

- DharmaOCR Full (7B), 0,925 contra 0,833 do Claude Opus 4.6: pontuação no benchmark publicado pela equipe, com documentos brasileiros. A pontuação de 0,925 é do DharmaOCR na versão 7B. Ela mede a qualidade da leitura, não a triagem inteira.
- Dharma-OCR-LITE, 0,911: pontuação do modelo público de 3 bilhões de parâmetros no mesmo benchmark. Não é o número do DharmaOCR V2.
- Recall de 96,2%: percentual de dados sensíveis que o anonimizador encontra, medido no pipeline completo. Parece alto, mas o recall mede a média, e não o pior caso.
- 15% de documentos com vazamento no conjunto de segredos: documentos longos, com 10 a 20 entidades cada. Perder uma só entidade já basta para vazar o arquivo.
- 2,8 GB: tamanho da versão do anonimizador em NVFP4, que perde cerca de um ponto de recall. A equipe manteve a versão sem compressão, porque, com 128 GB disponíveis, um dado escapado pesa mais que a memória economizada.
- 1,8 vez: redução de memória do NVFP4 em relação ao FP8, segundo a NVIDIA.
- 60 ms: tempo de uma decisão do decisor, sem gerar tokens.
- 1 a 2 ms: tempo para trocar os marcadores pelos valores reais na resposta.
- 98,5% de acerto e 98,3% de F1 macro: resultado do decisor no conjunto de teste sintético, em 298 documentos, 481 páginas e 137 pedidos. A precisão em conteúdo sensível foi de 100%, sem alarmes falsos. Os 7 erros foram todos no sentido de deixar algo sair.
- 68,0% em tráfego real: acerto do decisor com as requisições reais do dia. A diferença em relação ao teste sintético é o ponto que a equipe mais destaca.
- 87,6% na manhã seguinte: acerto do decisor depois de uma noite de aprendizado contínuo, sem rótulos humanos e sem parar o serviço.
- 1.728 requisições: volume do teste de ponta a ponta com o aprendizado contínuo ligado, medido na máquina.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## O aprendizado contínuo dentro do perímetro

A equipe montou dois laços de aprendizado, um para o anonimizador e outro para o decisor. Cada laço tem quatro partes: um juiz, um aprendiz sombra, um gatilho e um portão. O juiz é o Nemotron, que revisa as chamadas registradas quando a máquina está ociosa. Para o anonimizador, ele dá um veredito por item extraído e lista o que faltou. Para o decisor, escolhe a opção que considera correta.

O juiz divide o servidor vLLM com usuários reais, então precisa poder ser interrompido. Quando uma requisição de usuário chega à rota local, o trabalho do juiz é cancelado e a geração parcial é guardada, e depois ele retoma do ponto em que parou. O usuário não espera atrás do juiz.

Ao lado de cada modelo de produção fica uma sombra, um ajuste LoRA que começa como cópia do modelo atual. Cada nova chamada julgada primeiro pontua a sombra e só depois vira exemplo de treino. Um candidato só é promovido se a melhora for estatisticamente significativa em um conjunto-ouro auditado, de 150 documentos para o anonimizador e 45 itens para o decisor. A promoção troca o ajuste na memória, sem reinício. Se a sombra piorar, volta a ser uma cópia do modelo atual.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Linha do tempo

![Ordem dos marcos: pesquisa da Gartner, hackathon em Indaiatuba e avaliação do pipeline com](figuras/12-linha-do-tempo.png)

_Ordem dos marcos: pesquisa da Gartner, hackathon em Indaiatuba e avaliação do pipeline com_

Os marcos abaixo mostram a ordem em que as etapas aconteceram.

- Março a maio de 2025: pesquisa da Gartner com 302 líderes de cibersegurança, que aponta o uso proibido de IA pública por funcionários.
- 28 e 29 de novembro: hackathon da Lenovo e da NVIDIA, em Indaiatuba. A equipe treinou dois modelos, quantizou dois, serviu quatro ao mesmo tempo e manteve dois aprendendo durante a noite.
- 28 de novembro: avaliação do pipeline completo, como é servido, com amostras fixas de cinco conjuntos.
- Durante o evento: treino do anonimizador, com 7.695 documentos, em 68 minutos, e do decisor, com 2.403 documentos, em 51,4 minutos.
- Na sequência: o decisor sai de 68,0% em tráfego real para 87,6% na manhã seguinte, depois de uma noite de aprendizado contínuo.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Quem ganha e quem perde

Ganham empresas de setores regulados, que querem usar IA sem deixar informação da companhia sair a cada pedido. Ganham também os funcionários, que mantêm a ferramenta que já usam, sem trocar de hábito. Os modelos externos recebem apenas texto já anonimizado, com marcadores no lugar dos valores sensíveis.

Perde a ideia de que basta apagar nomes e CPFs antes de enviar, porque ela deixa passar propriedade intelectual, segredos e tarefas que dependem do dado real. Perde também quem manda o documento inteiro para a nuvem sem triagem, já que o controle sobre onde o dado fica e quem o lê deixa de existir depois que ele chega à API de terceiros.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## O que ainda não se sabe

O anonimizador ainda vaza. Nos documentos com segredos, 15% tiveram vazamento. Credenciais são o caso mais difícil para esse modelo, e a equipe deixou o problema para depois do hackathon. Antes de confiar no perímetro para documentos com senhas ou chaves, trate esse conjunto como o ponto fraco.

O resultado de laboratório não se repete sozinho no tráfego real. O decisor fez 98,5% no teste sintético e 68,0% em tráfego real. A equipe atribui a queda a um dataset sintético genérico, gerado às pressas e sem revisão humana. Mesmo com técnicas mais robustas, um modelo em produção encontra uma distribuição que se afasta dos dados sintéticos e até dos reais antigos.

O decisor de 600 milhões de parâmetros perdeu algumas nuances de sensibilidade e complexidade, segundo a própria equipe, que planeja testar modelos um pouco maiores. Por fim, os números de latência do OCR e do Nemotron não foram publicados, porque sobem muito quando a GPU é dividida com o aprendizado contínuo.

Vale separar o que é fato do que é hipótese. Os números medidos são fatos do teste descrito. O que a equipe promete para as próximas versões, como reduzir o vazamento de segredos e tornar o decisor mais conservador na dúvida, são planos, e não resultados.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## O que você pode fazer

1. Leia o artigo técnico da Dharma-AI em huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx. Resultado esperado: você entende a arquitetura em três modelos, a política de três níveis e o fluxo de decisão.
2. Abra a página da organização em huggingface.co/Dharma-AI. Resultado esperado: você vê a lista de modelos e a demo DharmaOCR Lite Demo, que extrai texto e tabelas de imagens de documentos, em huggingface.co/spaces/Dharma-AI/DharmaOCR-Lite-Demo.
3. Abra a página do modelo público em huggingface.co/Dharma-AI/Dharma-OCR-LITE. Resultado esperado: você vê que o modelo tem 3 bilhões de parâmetros e pontuação de 0,911 no benchmark da equipe, e entende que essa pontuação é do modelo público, e não do DharmaOCR V2.
4. Antes de enviar um documento para uma IA externa, separe-o página por página e classifique cada uma como não sensível, anonimizável ou não anonimizável. Resultado esperado: você sabe quais páginas podem sair com marcadores no lugar dos dados sensíveis e quais devem ficar dentro da empresa.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Glossário

- ThinkStation PGX: computador de mesa da Lenovo, com o chip NVIDIA GB10 Grace Blackwell e 128 GB de memória compartilhada entre processador e placa de vídeo.
- API: interface pela qual um programa envia pedidos a um serviço, como um modelo de IA hospedado na nuvem.
- Marcador: texto como [CPF_1] que substitui um dado sensível no lugar do valor real.
- Cofre: lugar que guarda a lista que liga cada marcador ao valor real. Neste desenho, fica sempre dentro da máquina da empresa.
- LGPD: Lei Geral de Proteção de Dados, a lei brasileira sobre dados pessoais.
- ANPD: Autoridade Nacional de Proteção de Dados, órgão que orienta a aplicação da LGPD.
- CPF: Cadastro de Pessoas Físicas, número de identificação de cada pessoa no Brasil.
- PIX: sistema brasileiro de pagamento instantâneo.
- Token: pedaço de texto em que o modelo quebra cada frase para processá-la.
- Quantização: guardar os números de um modelo em menos bits, para ocupar menos memória.
- NVFP4: formato de números de 4 bits que a GPU executa diretamente. FP8 é o formato de 8 bits usado como comparação.
- Recall: percentual de dados sensíveis que o modelo encontra entre todos os que existem.
- LoRA: ajuste leve que altera um modelo base sem reescrever todos os seus pesos.
- DPO: treino por preferência, que ensina o modelo a escolher entre duas respostas a melhor.
- Benchmark: conjunto de testes padronizado para comparar modelos.
- Gateway: serviço que recebe pedidos no formato da API e decide para qual modelo eles seguem.

## Para onde ir depois

- Próximo passo: teste o DharmaOCR Lite Demo com um documento seu, sem dados sensíveis, e observe como o texto e as tabelas são extraídos.
- Pratique a classificação por página: pegue três documentos seus e diga, para cada página, se ela é N, A ou X, e por quê.
- Acompanhe as próximas versões de anonimização de segredos e credenciais, que são o ponto mais fraco apontado pela equipe.

Fonte: <https://huggingface.co/blog/Dharma-AI/lenovo-nvidia-hackathon-thinkstation-pgx>

## Além do vídeo

- Arquitetura de multi-token prediction, que a equipe diz já usar em produção e que cortou a latência em 48% em testes internos em fatias de meia H100.
- Detalhes do laço de aprendizado contínuo do anonimizador, como o GRPO com recompensa verificável.
- Configuração de serviço em Docker da PGX, com os três servidores vLLM reservando 45% da memória entre eles.
- O cofre de marcadores e o registro de decisões para auditoria, como parte do desenho de segurança.
- Os princípios de sistema de falha fechada: nada sai quando o anonimizador ou o cofre estão indisponíveis.
- O uso de GPUs ociosas e a separação entre inferência em tempo real e treino em segundo plano, com a relação com a Maquinaria e os artigos da Dharma-AI sobre utilização de GPU.
- A comparação de vocabulário e de custo de inferência em aplicações reais, com redução de 77% citada em artigo relacionado.
- O benchmark completo do DharmaOCR, com as pontuações de outros modelos abertos e comerciais.
- Os modelos de degeneração de texto e a taxa de degeneração do Dharma-OCR-LITE frente a outros modelos.
- A lista de planos para o próximo ciclo: modelo decisor maior, OCR com multi-token prediction e fluxo mais enxuto, que pula páginas restantes após uma página X.
