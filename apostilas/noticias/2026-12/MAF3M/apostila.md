# Cohere Nano: 450 milhões de parâmetros rodam sem nuvem

_2026-12-09 · noticia_

Esta apostila explica o lançamento do Transcribe 2 e do Nano, dois modelos abertos de reconhecimento de voz da Cohere. Você vai entender o que são parâmetros, taxa de erro por palavra (WER) e modelos abertos, e por que rodar um modelo no próprio aparelho muda custo e privacidade. Também vai ver o que são timestamps por palavra, a detecção automática de idioma e os modos verbatim e clean. No fim, terá um roteiro para testar o Nano com o áudio real do seu app antes de decidir trocar de modelo.

## O fato

Em 7 de dezembro de 2026, a Cohere, empresa canadense de IA, lançou uma nova versão do seu modelo de transcrição, o Transcribe 2, com taxa de erro por palavra menor que a da versão anterior. No mesmo dia, a empresa lançou o Nano, uma versão compacta com 450 milhões de parâmetros, feita para rodar em dispositivos de consumo. Os dois modelos são de código aberto, ou seja, o código e os pesos podem ser baixados e usados por qualquer desenvolvedor.

A Cohere já tinha lançado seu primeiro modelo de transcrição em março, com suporte a 14 idiomas, e uma versão em árabe em julho. O Transcribe 2 mantém 2 bilhões de parâmetros, o mesmo tamanho do antecessor, e a empresa afirma que ele errou menos palavras nos seus testes.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## Por que isso importa

![Comparação entre usar serviço em nuvem pago e rodar um modelo aberto na própria infraestru](figuras/02-por-que-isso-importa.png)

_Comparação entre usar serviço em nuvem pago e rodar um modelo aberto na própria infraestru_

Reconhecimento de voz, ou transcrição automática, é a tecnologia que converte fala em texto. Ela está por trás de legendas, notas de reunião, ditado por voz e assistentes. Durante muito tempo, a qualidade melhor vinha de serviços em nuvem pagos, em que o áudio do usuário é enviado a um servidor de terceiros e cada chamada tem um custo.

Modelos abertos mudam essa conta. Quando o modelo é aberto, o desenvolvedor pode rodá-lo na própria infraestrutura ou no aparelho do usuário. Isso dá mais controle sobre custo, desempenho e sobre o caminho que o áudio percorre. O anúncio da Cohere se encaixa nesse movimento: um modelo pequeno o bastante para aparelhos comuns, e outro maior, com foco em qualidade.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## Nano: transcrição feita para dispositivos de consumo

O Nano tem 450 milhões de parâmetros. Parâmetros são os valores numéricos que o modelo ajusta durante o treino para aprender a relação entre som e texto. Quanto menos parâmetros, em geral, menos memória e processamento o modelo exige para rodar. Por isso o Nano pode funcionar em aparelhos comuns, sem depender de um servidor.

Rodar localmente tem duas consequências práticas. A primeira é de privacidade: o áudio do usuário não precisa sair do aparelho para ser transcrito. A segunda é de custo: como não há chamada a uma API paga, o gasto deixa de crescer a cada uso. Em troca, o modelo é menor, e o desenvolvedor precisa conferir se a qualidade atende ao seu caso.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## Transcribe 2: qualidade sem aumentar o modelo

O Transcribe 2 continua com 2 bilhões de parâmetros. Segundo a Cohere, o ganho veio de melhorias no modelo, e não de um aumento de tamanho. Isso importa porque um modelo maior com a mesma qualidade seria mais caro de rodar.

O indicador usado para comparar essa qualidade é a WER, a taxa de erro por palavra. Ela conta, sobre o total de palavras de um áudio, quantas foram substituídas, omitidas ou inseridas na transcrição. Quanto menor a WER, melhor. Ela é a métrica padrão para comparar sistemas de reconhecimento de voz, mas mede um conjunto de testes, e não necessariamente o seu áudio.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## Timestamps por palavra e detecção automática de idioma

![Antes o app precisava de uma escolha de idioma; agora a detecção automática dispensa essa](figuras/05-timestamps-por-palavra-e-deteccao-automa.png)

_Antes o app precisava de uma escolha de idioma; agora a detecção automática dispensa essa_

O Transcribe 2 passou a marcar o tempo de cada palavra, o que se chama timestamp por palavra. Com essa marca, o app sabe em que momento exato cada palavra foi falada. Isso serve para legendas sincronizadas com o áudio e para levar o usuário direto ao trecho de uma reunião gravada que ele quer ouvir de novo.

O modelo também passou a detectar o idioma sozinho. Antes, o app precisava de uma escolha do usuário ou de uma configuração fixa. Agora, a detecção automática dispensa essa etapa. Juntos, os dois recursos reduzem trabalho de integração, porque o desenvolvedor escreve menos lógica para contornar essas limitações.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## Modos verbatim e clean

O Transcribe 2 tem dois modos de saída. O verbatim transcreve exatamente o que foi falado, com hesitações e repetições. O clean limpa a fala, tirando esses ruídos da fala natural, e por isso é o modo indicado para ditado, em que o texto precisa sair pronto para uso.

A Cohere cita como exemplos de apps de ditado o Superwhisper, o Handy e o TypeWhisper, que permitem ao usuário escolher o próprio modelo. Nesses casos, o modo clean é o que interessa. Segundo a empresa, o treino também cobriu ruído de fundo, eco e fala distante, situações comuns no uso real, fora do estúdio.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## Concorrência: modelos abertos de voz competem de igual para igual

O mercado de transcrição aberta está crescendo. A Nvidia lançou em outubro o Nemotron Transcribe 3.5, com suporte a 40 idiomas. A Cohere afirma que o Transcribe 2 é o modelo aberto mais bem colocado no ranking OpenASR do Hugging Face, e que ele supera o Scribe v3, da ElevenLabs, que é um modelo fechado.

Esse cenário muda a escolha do desenvolvedor. Antes, a decisão era, em grande parte, pagar um serviço fechado ou aceitar uma qualidade menor. Agora, modelos abertos competitivos permitem decidir também onde o áudio é processado e como os dados são tratados. A comparação, porém, depende do teste: um ranking mede um conjunto de áudios, e o seu app pode ter ruídos e vozes diferentes.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## Os números

- 450 milhões de parâmetros (Nano): tamanho do modelo compacto, pensado para rodar em aparelhos comuns. Quanto menor, em geral, menos memória e processamento ele exige, mas a qualidade precisa ser conferida no seu caso.
- 2 bilhões de parâmetros (Transcribe 2): tamanho do modelo maior. É o mesmo tamanho da versão anterior, e a melhora declarada veio da qualidade, não do tamanho.
- 14 idiomas (primeiro modelo, em março): quantidade de idiomas da primeira versão de transcrição da Cohere. Não diz nada sobre o desempenho em cada idioma.
- 40 idiomas (Nemotron Transcribe 3.5, da Nvidia, em outubro): cobertura de idiomas do concorrente. Número de idiomas suportados não equivale a qualidade igual em todos eles.
- Taxa de erro por palavra (WER): quanto menor, melhor. Um número só é útil se você sabe o conjunto de áudios em que foi medido.
- Ranking OpenASR, do Hugging Face: a Cohere diz que o Transcribe 2 é o modelo aberto mais bem colocado. É uma afirmação da empresa, medida no ranking dela, e não uma comparação feita no seu app.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## O que muda para você

Se você desenvolve apps, a mudança é a possibilidade de escolher o modelo pelo que ele faz com os dados, e não só pelo preço da chamada. Um modelo que roda no aparelho deixa o áudio do usuário sob o controle do aparelho, o que simplifica a explicação de privacidade no seu produto.

Exemplo: imagine um app de notas de voz que você quer lançar sem montar servidor. Com um modelo pequeno rodando localmente, cada gravação é transcrita no próprio aparelho, e o app não precisa enviar o áudio para fora. Antes de adotar isso, porém, você testa a transcrição com gravações feitas no ambiente real de uso, com ruído e vozes diferentes, porque é nesse cenário que o modelo será avaliado pelos seus usuários.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## O que fazer hoje

![Quatro etapas para testar os modelos com as suas próprias gravações e medir o erro.](figuras/10-o-que-fazer-hoje.png)

_Quatro etapas para testar os modelos com as suas próprias gravações e medir o erro._

1. Defina o uso que você tem em mente: ditado, legenda, notas de reunião ou busca em gravações. Resultado esperado: você sabe se precisa de timestamps por palavra, de modo clean ou de detecção de idioma.
2. Resultado esperado: você tem um conjunto de teste que representa o seu app, e não apenas um ranking público.
3. Transcreva essas gravações com o Nano e com o Transcribe 2, no modo indicado para o seu uso. Resultado esperado: você tem duas transcrições lado a lado, para comparar.
4. Compare os erros de cada modelo, contando palavras trocadas, omitidas e inseridas, e calcule a WER do seu conjunto. Resultado esperado: você sabe qual modelo erra menos no seu áudio e se a diferença justifica o tamanho maior.
5. Decida com base no seu teste: se o Nano atende o seu caso, ele é a opção para rodar no aparelho; se não atende, avalie o Transcribe 2. Resultado esperado: uma escolha justificada por dados do seu próprio áudio.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## O que conferir

- O ranking e o desempenho declarado são afirmações da Cohere, medidas em testes da empresa e no ranking OpenASR. Confirme a qualidade com o seu próprio áudio antes de confiar nelas.
- A WER é uma média. Um modelo com WER baixa pode falhar em nomes próprios, siglas ou sotaques que pesam para o seu público.
- Rodar no aparelho não elimina a necessidade de testar em aparelhos mais fracos: o desempenho de memória e de processamento varia entre dispositivos.
- Modo clean e modo verbatim servem a objetivos diferentes. Se você precisa do texto exato da fala, o clean pode omitir hesitações que importam, como em transcrições jurídicas ou de entrevistas.
- Verifique a licença do modelo aberto antes de usá-lo em um produto comercial. Código aberto não quer dizer que todas as condições de uso sejam as mesmas.
- Suporte a idioma não é garantia de qualidade igual em todos. Teste os idiomas que o seu público usa.

Fonte: <https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>

## Glossário

- Reconhecimento de voz: tecnologia que converte fala em texto.
- Transcrição automática: texto gerado a partir de um áudio, sem digitação manual.
- Parâmetros: valores que um modelo ajusta durante o treino. Mais parâmetros costumam exigir mais memória e processamento.
- WER (taxa de erro por palavra): proporção de palavras erradas em uma transcrição, comparada ao texto correto. Quanto menor, melhor.
- Código aberto: software e modelos cujo código ou pesos podem ser baixados, usados e, dependendo da licença, modificados.
- Modelo fechado: modelo cujo código e pesos não são públicos, usado normalmente por meio de um serviço pago.
- Timestamp por palavra: marca de tempo que indica quando cada palavra foi falada no áudio.
- Detecção automática de idioma: capacidade do modelo de identificar a língua falada sem que o usuário a escolha.
- Modo verbatim: transcrição fiel ao que foi dito, com hesitações e repetições.
- Modo clean: transcrição com a fala limpa, sem hesitações, adequada para ditado.
- Execução local (on-device): o modelo roda no próprio aparelho, sem enviar o áudio a um servidor.
- API: interface pela qual um app envia dados a um serviço e recebe a resposta, geralmente com cobrança por uso.
- Ranking OpenASR (Hugging Face): classificação pública de modelos de reconhecimento de voz de código aberto, usada para comparar desempenho.

## Para onde ir depois

- Pratique com o seu próprio conjunto de gravações: a comparação com o seu áudio vale mais do que qualquer ranking público.
- Estude como calcular a WER de uma transcrição, para saber exatamente onde o modelo erra.
- Teste o modo clean em um caso de ditado real e compare com o verbatim.
- Acompanhe as novas versões de modelos abertos de voz e refaça o seu teste quando uma nova versão sair.

## Além do vídeo

- Primeiro modelo de transcrição da Cohere, lançado em março, com suporte a 14 idiomas.
- Versão da Cohere em árabe, lançada em julho.
- Google adicionou modelos Gemma para dispositivos ao seu app AI edge gallery, em novembro.
- Startups como a Underdog também lançaram modelos abertos de conversão de texto em voz.
- Nemotron Transcribe 3.5, da Nvidia, com suporte a 40 idiomas, lançado em outubro.
