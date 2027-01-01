# Qwen-Audio-4 Live segura sua fala e a tarefa fica atrás

_2027-01-01 · noticia_

A Alibaba lançou o Qwen-Audio-4, uma família de três modelos de voz acessados por API: o Live, para conversa ao vivo; o ASR, para transcrever áudio; e o TTS, para gerar fala a partir de texto. Esta apostila explica como o Live ouve e fala ao mesmo tempo e como uma tarefa pode seguir em segundo plano sem interromper a conversa. Você também vai entender os números publicados de preço e de desempenho e o que cada um deles significa. Depois da leitura, você consegue montar um teste pequeno com o Live, separar a parte que responde na frente da que roda atrás e estimar o custo com as duas partes da conta. Os limites, como o teto de cinco minutos por arquivo no ASR e a clonagem de voz que vale só para inglês, também ficam claros.

## O fato

A Alibaba lançou o Qwen-Audio-4, uma família de três modelos de voz. Cada modelo cuida de uma parte do trabalho com áudio: o Live mantém uma conversa ao vivo, o ASR transcreve fala em texto e o TTS gera fala a partir de texto.

Os três são modelos hospedados. Eles rodam na infraestrutura da empresa, e você os usa por API paga. Os pesos não foram publicados, então ninguém baixa o modelo para rodar na própria máquina, e o acesso disponível hoje é só pela API.

Fonte: <https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/>

## Por que isso importa

Conversa por voz depende de tempo. Numa ligação comum, as duas pessoas podem falar ao mesmo tempo e interromper uma à outra. Um sistema que espera o usuário terminar a frase para só depois responder soa lento e truncado. Os modelos que ouvem e falam ao mesmo tempo, chamados de full-duplex, existem para resolver esse problema.

Há também o problema do trabalho pesado. A resposta de voz precisa sair rápido, mas uma consulta mais longa demora. Separar a voz da frente do trabalho de fundo permite que a conversa continue enquanto a tarefa roda.

Para quem desenvolve, o modelo hospedado muda quem controla a infraestrutura. Você paga por uso e depende do serviço da empresa para rodar o modelo.

## O Live: conversa ao vivo

O Live escuta e fala ao mesmo tempo, e qualquer um dos dois lados pode interromper. Para decidir o momento de responder, ele usa o contexto, o tom de voz e as pausas. Essas pistas ajudam o modelo a não tratar todo silêncio como fim de fala.

A entrada aceita texto e áudio. Vídeo não entra. Se o seu produto depende de imagem da câmera, o Live não recebe esse tipo de entrada, e o desenho do fluxo precisa considerar isso desde o início.

Fonte: <https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/>

## Tarefa em segundo plano

![A conversa segue na frente enquanto o segundo modelo roda a tarefa em segundo plano.](figuras/04-tarefa-em-segundo-plano.png)

_A conversa segue na frente enquanto o segundo modelo roda a tarefa em segundo plano._

Um modelo de fala fica na frente e mantém a conversa. Quando a tarefa pesa, ela vai para um segundo modelo, que trabalha em segundo plano. Enquanto isso, a conversa não para: o usuário pode acrescentar detalhes à tarefa ou cancelá-la no meio da fala.

Quem desenvolve escolhe entre três modos de delegação para o segundo modelo. Ao montar o fluxo, vale definir de antemão qual parte responde na frente e qual parte roda atrás. Essa separação é o que deixa a conversa seguir enquanto a consulta demora.

Fonte: <https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/>

## Teste de turnos: o que a Alibaba afirma

Segundo a Alibaba, o Live ficou em primeiro em cinco de seis métricas de conversa simultânea, à frente do GPT Live 1.2 e do Seed Duplex. Essas métricas medem como a conversa com os dois lados falando ao mesmo tempo se comporta.

O resultado é da própria empresa. Até aqui, as pontuações não foram publicadas, então o número é autorreportado e a comparação depende da palavra da Alibaba.

Para ler esse dado com cuidado, separe duas coisas: o que a empresa afirma e o que foi medido e publicado por terceiros. Sem pontuação publicada, o número funciona como indicação de desempenho, e não como medida conferida.

Fonte: <https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/>

## Preço da conversa ao vivo

A conversa ao vivo custa 3,9 centavos de dólar por minuto ativo.

A OpenAI lista 5 centavos para o GPT Live 1.2, e o Google lista 9 centavos para o Gemini Live Duplex 1. Cada valor é a tabela publicada por cada empresa e serve como referência rápida. O custo real de um projeto depende de quanto tempo a conversa fica ativa e de quanto tempo fica em espera.

Os modelos de bastidores cobram à parte. Por isso, a conta de um fluxo com tarefa de fundo soma o Live e o modelo que executa a tarefa.

Fonte: <https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/>

## Reconhecimento de fala: o ASR

O ASR transforma áudio em texto e cobre 153 idiomas. Ele também identifica quem falou cada trecho, o que ajuda em gravações com mais de uma pessoa, como reuniões e atendimentos.

Para acertar nomes e termos técnicos, o ASR pode usar imagens, palavras-chave e texto anterior como contexto. Pense num nome de produto pouco comum: sem pistas, a transcrição tende a errar a grafia, e as palavras-chave ajudam a fixar a forma certa.

A Alibaba informa 42,2% menos erros em 16 idiomas principais. A comparação é com o modelo anterior da própria Alibaba, não com concorrentes, então o número mostra evolução interna e não posição de mercado.

Fonte: <https://help.aliyun.com/en/model-studio/non-realtime-speech-recognition-user-guide>

## Limite de cinco minutos por arquivo

Cada arquivo enviado ao ASR pode ter no máximo cinco minutos. Esse teto é o ponto que mais costuma surpreender quem planeja transcrever gravações longas.

Para gravações maiores, a Alibaba indica outro modelo, de processamento assíncrono. Antes de desenhar o fluxo, confirme qual modelo cobre o tamanho do seu áudio, para não descobrir o limite só em produção.

Fonte: <https://help.aliyun.com/en/model-studio/non-realtime-speech-recognition-user-guide>

## Geração de fala: o TTS

O TTS faz o caminho inverso do ASR: recebe texto e devolve fala. Ele gera fala em 138 idiomas e 24 dialetos.

Voz e estilo são controlados separadamente. Na prática, você mantém a mesma voz e muda a forma como uma fala é entregue. Essa separação ajuda a manter uma identidade sonora constante em vários trechos de um mesmo produto.

Fonte: <https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/>

## Clonagem de voz

No quadro de clonagem de voz da Artificial Analysis, o Qwen-Audio-4-TTS aparece em primeiro, com 1.274 pontos de Elo. O segundo colocado tem 1.245. O quadro cobre só inglês, então o resultado não vale para outros idiomas.

Elo é uma nota que nasce de comparações entre pares de ouvintes: em cada par, alguém escolhe o áudio que prefere.

Fonte: <https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice>

## Os números

- 3,9 centavos de dólar por minuto ativo: preço do Live. Não inclui os modelos de bastidores, que cobram à parte.
- Em espera, a tarifa do Live cai pela metade. Esse valor mede o tempo em que a conexão fica parada, e não a conversa em andamento.
- 5 centavos (GPT Live 1.2) e 9 centavos (Gemini Live Duplex 1): valores de tabela publicados por cada empresa, usados como referência de preço e não como medida de desempenho.
- 5 de 6 métricas: o Live ficou em primeiro em cinco delas, segundo a Alibaba. É resultado autorreportado, sem pontuação publicada.
- 153 idiomas: cobertura do ASR, que também identifica quem falou cada trecho.
- 138 idiomas e 24 dialetos: cobertura do TTS.
- 42,2% menos erros: comparação do ASR com o modelo anterior da própria Alibaba, em 16 idiomas principais. Não compara com concorrentes.
- 5 minutos: limite de cada arquivo no ASR. Para gravações maiores, a Alibaba indica outro modelo.
- 4 pontos no quadro Provider Voice: quase empate, e não uma vantagem clara.

## O que muda para você

Exemplo: Imagine um atendimento por voz em que o Live conduz a conversa e uma consulta mais longa roda no segundo modelo. O cliente muda o pedido no meio da fala, e você acrescenta o detalhe à tarefa sem encerrar a ligação.

Nesse desenho, a conta tem duas partes: o minuto ativo do Live e o custo do modelo de bastidores, que é cobrado à parte. O preço por minuto cobre só a primeira parte.

Quem usa só o ASR ou só o TTS lida com outros limites, como o teto de cinco minutos por arquivo no ASR e a cobertura por idioma de cada modelo.

## O que fazer hoje

1. Desenhe o fluxo separando duas partes: o que a voz responde na frente e o que vai para o modelo de fundo. Resultado esperado: você consegue apontar, em uma frase, quem executa cada tarefa.
2. Comece com um fluxo pequeno, com poucas etapas. Resultado esperado: o teste cabe numa sessão e mostra se a conversa segue enquanto a tarefa roda.
3. Faça chamadas de teste com os seus próprios casos antes de comprometer o projeto. Resultado esperado: você tem números do seu caso, e não só os publicados pela empresa.
4. Monte a estimativa de custo com o minuto ativo, a tarifa em espera e o custo dos modelos de bastidores. Resultado esperado: a estimativa inclui as três partes, e não só o preço do Live.

## O que conferir

- O teste de turnos é autorreportado pela Alibaba, e as pontuações não foram publicadas.
- Os 42,2% de redução de erros comparam o ASR com o modelo anterior da Alibaba, não com concorrentes.
- O quadro de clonagem cobre só inglês. Para outros idiomas, o resultado não vale.
- No quadro Provider Voice, a vantagem é de quatro pontos, um quase empate.
- O Live cobra por minuto ativo, e a tarifa em espera é outra. Os modelos de bastidores cobram à parte.
- O ASR aceita até cinco minutos por arquivo.
- A latência ainda não tem número publicado.
- O tamanho do modelo ainda não tem número publicado.
- Os pesos abertos ainda não foram publicados, então o acesso é só pela API hospedada.

## Glossário

- Full-duplex: Modo de conversa em que os dois lados falam e ouvem ao mesmo tempo, como numa ligação telefônica.
- ASR: Reconhecimento automático de fala, que transforma áudio em texto.
- TTS: Síntese de fala, que transforma texto em áudio falado.
- API hospedada: Serviço que roda na infraestrutura do fornecedor e que você chama por código.
- Pesos abertos: Arquivos do modelo que qualquer pessoa pode baixar e executar na própria máquina.
- Elo: Nota de preferência calculada a partir de comparações em pares feitas por ouvintes.
- Latência: Tempo entre a entrada do usuário e a resposta do sistema.
- Identificação de falantes: Marcação de quem disse cada trecho de uma gravação.
- Clonagem de voz: Geração de fala que imita uma voz de referência.
- Modelo de bastidores: Modelo que executa a tarefa pesada enquanto a conversa segue na frente.

## Para onde ir depois

- Documentação do reconhecimento de fala não em tempo real, na Alibaba Cloud Model Studio: https://help.aliyun.com/en/model-studio/non-realtime-speech-recognition-user-guide
- Documentação do ASR na QwenCloud: https://docs.qwencloud.com/developer-guides/speech/asr
- Quadro de clonagem de voz da Artificial Analysis: https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice
- Próximo passo: Faça uma chamada de teste com o Live usando um caso seu, anote o tempo de conversa e o tempo em espera, e calcule o custo real do seu fluxo.
