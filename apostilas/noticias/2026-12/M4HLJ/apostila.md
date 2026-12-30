# A Mistral abriu o Voxtral 3.1 com uma ligação ruim

_2026-12-30 · noticia_

A Mistral abriu a família Voxtral 3.1 em 21 de dezembro de 2026: quatro modelos de áudio em prévia pública, na API e no AI Studio, cobrindo transcrição de arquivo, transcrição ao vivo e geração de fala. Esta apostila ensina a diferença entre os quatro, o que cada um faz, onde ele perde cobertura e quanto cobra, e mostra como escolher a rota certa para atender chamadas, processar gravações longas ou clonar uma voz a partir de 30 segundos. Você vai sair sabendo ler os preços por minuto e por caractere, identificar o gargalo do seu caso (arquivo gravado ou conversa em tempo real) e rodar o primeiro teste, com os IDs de modelo e o comando de clonagem prontos para copiar. Vai saber também onde os números da Mistral foram medidos e o que eles não provam antes de você fechar contrato.

## O fato

A Mistral publicou em 21 de dezembro de 2026, na sua nota de release, a família Voxtral 3.1: quatro modelos de áudio que entram em prévia pública, hospedados pela própria Mistral, disponíveis na API e no AI Studio. A liberação mexe nos dois lados do pipeline de voz ao mesmo tempo, a transcrição (speech-to-text) e a geração de fala (text-to-speech).

São quatro peças com papéis distintos: Duas transcrevem arquivo já gravado (Voxtral Mini Transcribe 3.1 e Voxtral Small Transcribe 3.1), uma acompanha conversa ao vivo (Voxtral Mini Transcribe Realtime 3.1) e uma gera voz (Voxtral Mini TTS 3.1).

A demonstração escolhida para abrir o lançamento é uma ligação de celular ruim. Na cena, a pessoa troca do inglês para o francês no meio da frase e o texto sai inteiro. É o retrato exato do problema que a versão 3.1 mira: áudio de péssima qualidade, mais de uma língua dentro da mesma fala e conta cobrada por minuto.

A geração anterior, a Voxtral 3, tinha entrado em prévia pública em 20 de outubro de 2026. O 3.1 é, portanto, uma atualização de meio de ciclo na mesma família, e não uma nova geração, o que importa para você é que boa parte dos números de desempenho publicados é da geração 3.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Por que isso importa

Montar um agente de voz que funcione é difícil porque quatro coisas precisam acontecer juntas e em tempo real: ouvir bem (entre idiomas, sotaques, vários falantes e interrupções), entender o que a pessoa quis dizer naquele contexto, responder com voz natural e executar ações em outros sistemas, em vários passos. A Mistral descreve o Voxtral 3 como uma família que cobre exatamente esse percurso, do ouvir ao agir.

O caso da ligação ruim não é detalhe de marketing. Atendimento ao cliente, service desk e assistente de veículo são justamente ambientes de microfone ruim, fala sobreposta e cliente que muda de idioma no meio da frase. Uma transcrição que erra um número de pedido ou o nome de um remédio transforma conveniência em prejuízo.

O segundo ponto é onde o áudio fica. A Mistral posiciona a família comodeploy sovrano: endpoint europeu, dos EUA ou infraestrutura do cliente, com controle sobre onde o áudio é processado, como os dados são tratados e se as conversas são retidas. Para setor regulado, isso decide se o projeto acontece ou morre no jurídico.

O terceiro ponto é a régua de preço. Transcrição é cobrada por minuto de áudio e a geração de fala, por caractere. Num volume alto de chamadas curtas, a diferença entre 0,0035 e 0,008 dólar por minuto é o que separa um piloto barato de uma fatura que não fecha.

Fonte: <https://mistral.ai/news/voxtral-3/>

## Os quatro modelos e seus IDs para copiar

O nome comercial e o ID do modelo são coisas diferentes: o ID é o que vai no campo model da sua requisição. A nota de release traz os quatro IDs da família 3.1, e é essa string que você cola no código. Copiar o nome comercial no lugar do ID é um dos erros mais comuns na primeira integração.

```
voxtral-mini-transcribe-3-1
voxtral-mini-transcribe-realtime-3-1
voxtral-small-transcribe-3-1
voxtral-mini-tts-3-1
```

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Voxtral Mini Transcribe 3.1: o arquivo gravado

O Mini Transcribe 3.1 é o modelo de lote: Recebe uma gravação já fechada, trabalha offline e devolve o texto com diarização, que é a separação do que cada pessoa falou, fala por falante. A cobertura chega a 54 idiomas e o preço é 0,0035 dólar por minuto de áudio. É a porta de entrada para gravuras de call center, reuniões e podcasts.

A novidade mais útil do 3.1 aqui é o forcing multi-idioma: o parâmetro languages aceita de 2 a 5 idiomas candidatos. Em vez de deixar o modelo adivinhar a língua de cada trecho, você entrega o conjunto onde ele pode escolher. A própria Mistral marca essa diferença nos testes, forced é idioma especificado, inferred é idioma detectado automaticamente. Numa ligação em que o cliente emenda inglês e francês, a trava de candidatos é o que impede o modelo de abrir para uma terceira língua e errar as duas. O cantonês (código yue) é entrada nova do 3.1 na lista dos 54.

Chegam também ao 3.1 os speaker_references offline, no Mini e no Small: você fornece referências de quem fala e o modelo amarra o texto ao falante, em vez de deduzir tudo do áudio. Os dois modelos de arquivo aceitam context biasing, que é injetar termos-chave e texto livre no pedido para melhorar a recuperação de vocabulário técnico sem fazer fine-tuning, a rota para jargão de jurídico, médico ou de produto interno.

Na família 3, o Mini foi descrito como a variante de 4B de parâmetros, feita para transcrição rápida e barata ao mesmo preço de 0,0035 dólar por minuto. O patamar de preço se mantém no 3.1.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Voxtral Mini Transcribe Realtime 3.1: a conversa ao vivo

O Realtime 3.1 é a orelha do agente. Ele recebe o áudio em streaming e devolve transcrição com latência abaixo de 500 ms, com detecção de fim de turno e flush sob demanda, em 46 idiomas e dialetos. O preço é 0,008 dólar por minuto, o dobro e pouco do Mini de arquivo.

A detecção de fim de turno é o detalhe que decide se a conversa parece natural. O modelo nasce com essa capacidade e combina informação acústica e semântica para prever o momento em que a pessoa realmente terminou de falar. O objetivo declarado é deixar o agente responder sem atraso reduzindo as false cut-off rates, ou seja, os casos em que ele corta o usuário antes da hora. Reduzir não é eliminar: interrupção errada continua sendo comportamento a medir no seu áudio real.

O flush sob demanda resolve outro problema: no streaming, sempre sobra um pedaço de fala na fila. A nota do 3.1 traz os eventos que fazem esse handshake, você envia input_audio.flush_now quando quer o resto despejado agora (o cliente parou de falar, apertou desligar ou a chamada caiu) e recebe transcription.flush_done quando a fila esvaziou. É o ponto correto para gravar a transcrição completa e atualizar o seu CRM.

A armadilha é a cobertura. O número de idiomas do realtime (46) não é o número do arquivo offline (54). Se o seu atendimento atende um idioma que está nos 54, isso não diz nada sobre ele estar nos 46 do streaming: cada modelo carrega a própria lista.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Voxtral Small Transcribe 3.1: o arquivo longo

O Small Transcribe 3.1 é o topo da linha de transcrição: modelo flagship offline, com a nota de release descrevendo estado da arte em 54 idiomas, por 0,004 dólar por minuto. A página do modelo lista os recursos como timestamps, transcrição, diarização, speaker references, multi-language forcing, context biasing e áudio longo, e o contexto de 64K.

Janela de contexto é o espaço que o modelo segura de uma vez. Com 64K, o Small trabalha sobre uma fatia muito maior do arquivo numa única passada, em vez de picotar o áudio e perder a referência cruzada entre o começo e o fim. É o recurso que importa quando a tarefa depende de algo dito vinte minutos antes: uma ata, um processo, uma call de suporte com vários assuntos.

Cada fala vem com marca de tempo e com quem falou, o que transforma a transcrição em algo navegável, você pula direto ao trecho, em vez de reler um bloco único de texto sem origem.

No áudio longo, a régua é de tamanho de arquivo, não de duração: até 2 GB pela API e 1 GB no AI Studio. Na prática, isso significa que o mesmo áudio pode caber na API e estourar no AI Studio, e que arquivo de 2 GB não é hora nenhuma de garantia, depende de codificação e taxa de amostragem. Antes de apostar num lote grande, confira o limite no caminho que você realmente vai usar.

A página do modelo traz o Small Transcribe 3.1 com selo Public Preview, licença Premier e botão Try in Playground. Na divulgação da geração 3, o Small aparece como o modelo que supera Whisper, Scribe v2 e Gemini 3.5 Transcribe em transcrição multilíngue e diarização, inclusive em inglês, francês e espanhol, comparação feita sobre os modelos da geração 3, o que você precisa ter em mente antes de levar esse resultado para o 3.1.

Fonte: <https://docs.mistral.ai/models/voxtral-small-transcribe-3-1>

## Voxtral Mini TTS 3.1: gerar fala com controle

Do outro lado do pipeline, o Mini TTS 3.1 gera voz em 39 idiomas e mais de 50 dialetos, com 43 vozes predefinidas, sete delas novas, e preço de 13 dólares por 1 milhão de caracteres. A página do modelo resume o pacote como texto-em-fala expressivo, com clonagem de voz instantânea e profissional, localização de voz, forcing de idioma, emoção, ritmo e tags de pausa, hints de fonema e streaming offline ou em tempo real.

Os controles novos do 3.1 são o que torna a fala utilizável em produção. O forcing explícito de idioma fecha a língua da leitura, em vez de deixar o modelo inferir. As tags de pausa marcam silêncio dentro da frase, com [pause] e [pause=long], o espaço onde o ouvinte processa um número ou um endereço. O parâmetro de expressividade vai de 1,0 a 4,0, régua para o quanto a voz sai da leitura neutra. E os phoneme_hints entram em sessões ao vivo: é a correção de pronúncia para nome próprio, o caso clássico de atendimento em que a leitura errada do nome do cliente destrói a confiança.

O voice_locale cuida de um problema específico da clonagem: ele localiza voz clonada profissionalmente, para que a mesma identidade soe certa em outro idioma ou dialeto. É o ponto em que a família 3.1 separa uma voz bonita de uma voz utilizável em operação.

Atenção ao medidor: O TTS não entra na régua por minuto. Ele cobra por caractere, o que inverte a lógica de orçamento, texto longo gera custo alto mesmo com áudio curto, e áudio longo gerado por texto enxuto sai barato. Compare preço de TTS sempre em caracteres de entrada, nunca em minutos.

Fonte: <https://docs.mistral.ai/models/voxtral-mini-tts-3-1>

## Como a linha chegou até aqui

O Voxtral mudou de natureza entre 2025 e o fim de 2026. Começou como pesos abertos para rodar localmente e virou uma pilha de áudio gerenciada pela Mistral, comSDK de agentes de voz e implantação soberana. Entender essa curva ajuda a ler o 3.1: o que se ganhou em qualidade e controle veio acompanhado de dependência do serviço da Mistral.

- 15 de julho de 2025: a Mistral lança o Voxtral com duas variantes, 24B e 3B, sob licença Apache 2.0, para download no Hugging Face além da API, com preço a partir de 0,001 dólar por minuto e contexto de 32k tokens para áudios de até 30 minutos em transcrição ou 40 minutos em compreensão.
- 20 de outubro de 2026: a família Voxtral 3 entra em prévia pública, transcrição em 50 idiomas (incluídas 24 línguas oficiais da UE), realtime em mais de 35 idiomas, TTS em 35+ idiomas e 50+ dialetos, Pro Voice a partir de 30 minutos de amostra e um SDK de agente de voz que reúne ouvir, raciocinar, chamar ferramentas e falar num único pipeline em streaming.
- 21 de dezembro de 2026: a nota de release abre o Voxtral 3.1 em prévia pública na API e no AI Studio, com 54 idiomas na transcrição offline, 46 no realtime, 39 no TTS, arquivo de áudio de até 2 GB pela API e limite de 30 segundos no clipe de referência da clonagem.

Fonte: <https://mistral.ai/news/voxtral/>

## Onde o áudio é processado

A nota do 3.1 descreve a liberação como Mistral-Hosted, na API e no AI Studio: o áudio roda na infraestrutura da Mistral, e o estado dos quatro modelos é Public Preview, disponível para testar, sem estar na lista de modelos GA. O Small Transcribe 3.1, por exemplo, aparece na página do modelo com esse selo, não como modelo geral.

No anúncio da família 3, a Mistral oferece endpoints europeu, dos EUA e global e a opção de implantação na infraestrutura do cliente. Para rodar a pilha inteira em servidor próprio ou nuvem privada, o caminho indicado é falar com o time da Mistral: não é um botão na API, é uma conversa. Se o seu requisito é on-premises puro, isso entra no cronograma como negociação, não como configuração.

O argumento de peso é controle, e ele vem em três perguntas que a arquitetura responde: onde o áudio é processado, como os dados são tratados e se as conversas são retidas. Para dado sensível, o passo antes do teste técnico é decidir a região e confirmar a política de retenção por escrito com a Mistral.

Fonte: <https://mistral.ai/news/voxtral-3/>

## Os números e o que cada um significa

![Preço por minuto de áudio dos três modelos de transcrição da família Voxtral 3.1](figuras/10-os-numeros-e-o-que-cada-um-significa.png)

_Preço por minuto de áudio dos três modelos de transcrição da família Voxtral 3.1_

Um número de modelo de voz só tem valor com a unidade e o recorte em cima dele. Abaixo, cada valor da liberação com o que ele mede, comparado a quê, e onde ele para de dizer alguma coisa.

- 0,0035 dólar por minuto de áudio é o Mini Transcribe 3.1, a transcrição offline de arquivo, o patamar mais baixo da linha e a base de comparação para volume.
- 0,004 dólar por minuto é o Small Transcribe 3.1, o flagship de arquivo: diferença de centésimos de centavo sobre o Mini pela maior precisão.
- No Realtime 3.1 o salto está entre processar arquivo e acompanhar conversa ao vivo, e é isso que pesa num time que atende muitas chamadas curtas.
- 13 dólares por 1 milhão de caracteres é o Mini TTS 3.1. Medida diferente: não confunda com preço por minuto, porque aqui quem manda é o tamanho do texto enviado.
- 54 idiomas é a cobertura da transcrição offline, nos modelos Mini e Small Transcribe 3.1.
- 46 idiomas e dialetos é a cobertura do Realtime 3.1, menos que os 54 do arquivo, e por isso não é intercambiável.
- 39 idiomas e mais de 50 dialetos é a cobertura do Mini TTS 3.1, com 43 vozes predefinidas, sete delas novas.
- 64K é a janela de contexto do Small Transcribe 3.1: o espaço que ele segura do arquivo de uma vez, não a duração máxima da gravação.
- 2 GB é o teto de áudio pela API e 1 GB é o teto no AI Studio, limite de tamanho de arquivo, que não se traduz diretamente em minutos.
- De 2 a 5 idiomas candidatos é a faixa aceita pelo forcing multi-idioma; fora desses limites o parâmetro não é a ferramenta certa.
- 1,0 a 4,0 é o intervalo do parâmetro de expressividade do TTS, e não uma escala comparável à de outro fornecedor.
- 30 segundos é o limite do clipe de referência na clonagem instantânea do 3.1; de 30 minutos a 3 horas é o que a documentação recomenda para a clonagem profissional. São rotas diferentes, não versões conflitantes do mesmo recurso.
- 21 de dezembro de 2026 é a data da nota de release do 3.1; 20 de outubro de 2026 é a entrada da família 3 em prévia pública.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Clonagem de voz: o trecho de 30 segundos e a rota profissional

A documentação descreve a clonagem como a geração de fala na voz de uma gravação que você fornece, sem treinamento. No 3.1, o clipe de referência tem limite de 30 segundos. O nome técnico é zero-shot: o sistema reproduz a voz a partir de um trecho curto, na hora. Dá para usar a gravação numa única requisição, sem salvar nada, ou criar uma voz no workspace e reutilizá-la pelo ID, os dois caminhos passam por POST /v1/audio/speech e POST /v1/audio/voices.

A rota profissional é outra. Para os casos em que a clonagem básica não basta, a documentação recomenda de 30 minutos a 3 horas de áudio limpo, de um só falante. Na família 3, o Pro Voice era justamente esse caminho: 30 minutos de amostra para reproduzir o caráter distintivo, a faixa emocional e o estilo de fala de uma pessoa, inclusive atravessando idiomas.

Os dois números coexistem porque medem rotas diferentes, e é aí que muita gente erra a expectativa do cliente: 30 segundos entregam uma identidade reconhecível e barata de obter; a fidelidade de timbre e emoção que um locutor exige vem da rota longa. Antes de prometer a voz de alguém num atendimento, defina qual das duas rotas você está contratando.

Uma voz salva no workspace carrega o campo retention_notice: o número de dias em que o áudio e os dados de uma voz excluída continuam guardados antes de serem apagados definitivamente. O padrão é 30 dias, com mínimo de 1 e máximo de 365, e se isso é definido ao criar ou atualizar a voz pela API. Vozes criadas pela interface do AI Studio ficam com 30 dias por padrão. Durante esse período, a voz excluída não pode ser usada nem recuperada, detalhe que importa para governança e para quem espera reversibilidade.

- Formato aceito no clipe de referência: Arquivo MP3 ou WAV.
- Duração: Até 30 segundos, teto do áudio de referência.
- Codificação: O áudio vai base64-encoded dentro do pedido; URL não é aceita.
- Conteúdo: Um só falante, em ambiente silencioso, sem ruído de fundo nem música, falando no estilo de entrega que você quer que o clone reproduza, o modelo herda o estilo da amostra, então uma gravação cansada vira uma voz cansada.
- Retention_notice das vozes salvas: padrão 30 dias, mínimo 1, máximo 365; durante a retenção, a voz excluída está indisponível.

Fonte: <https://docs.mistral.ai/studio/audio/text-to-speech/voice-cloning>

## Clonar uma voz para uma única requisição

O exemplo abaixo vem da página de clonagem de voz da documentação da Mistral e faz a clonagem de uso único: o áudio é enviado no próprio pedido e a voz não fica salva no workspace. Repare que o comando usa o ID voxtral-mini-tts-3-0, exatamente como está na documentação, e um arquivo chamado voice_sample.mp3 no diretório onde você roda, troque o nome do arquivo pelo seu, mantendo a estrutura.

1. Grave ou separe o clipe de referência em MP3 ou WAV, com até 30 segundos, de um só falante em ambiente silencioso. Resultado esperado: um arquivo pequeno o suficiente para caber no limite e sem música ou ruído por trás.
2. Exporte o pedido com jq, com o áudio codificado em base64. Resultado esperado: um JSON válido no stdin do curl, sem URL no lugar do áudio codificado.
3. Codifique o áudio em base64 e confira o arquivo gerado: se vier mudo ou o pedido vier com erro, o problema quase sempre está na codificação base64, não na voz.
4. Compare o resultado lido em voz alta com a amostra original, prestando atenção em timbre e no estilo de entrega. Resultado esperado: você decide, com critério, se o zero-shot de 30 segundos chega no nível que o seu caso exige ou se é hora da rota profissional.

```
jq -n --arg ref_audio "$(base64 < voice_sample.mp3 | tr -d '\n')" '{ model: "voxtral-mini-tts-3-0", input: "Your order shipped this morning and should arrive on Thursday.", ref_audio: $ref_audio, response_format: "wav" }' | curl -s https://api.mistral.ai/v1/audio/speech \
  -H "Authorization: Bearer $MISTRAL_API_KEY" \
  -H "Content-Type: application/json" \
  -d @- | jq -r '.audio_data' | base64 --decode > cloned_one_off.wav
```

Fonte: <https://docs.mistral.ai/studio/audio/text-to-speech/voice-cloning>

## O que muda para você

Imagine que o seu time atende chamadas de suporte por telefone, com cliente que começa em português, emenda um nome próprio em inglês e ainda fala por cima do atendente. O desenho que a família 3.1 permite tem três estações distintas, cada uma com um modelo e um medidor de custo diferente.

Imagine o mesmo áudio, uma ligação de teste com eco, entrando pelos dois modelos de arquivo, o Mini e o Small, com o mesmo contexto biasing carregado com os nomes internos do seu produto. A diferença entre as duas transcrições é a sua régua de qualidade: onde o Small acerta o que o Mini perdeu é exatamente o valor que justifica os 0,004 em vez dos 0,0035 dólar por minuto.

E imagine a mesma chamada acontecendo ao vivo, agora com o Realtime 3.1 segurando o streaming, decidindo sozinha quando o cliente terminou de falar e despejando a fila no final com o flush. Aqui a decisão não é só de precisão: é de arquitetura, porque nada de arquivo offline resolve uma conversa que já acabou quando você tem o texto.

- Volume de gravação para relatórios, ata e busca: Mini Transcribe 3.1, por custo e por rodar offline.
- Precisão máxima em arquivo, com timestamps e falantes: Small Transcribe 3.1, com a janela de 64K e o arquivo de até 2 GB pela API.
- Conversa que precisa de resposta na hora: Realtime 3.1, aceitando o preço por minuto mais alto e a cobertura de 46 idiomas e dialetos.
- Voz que responde, no seu idioma e com o nome do cliente pronunciado certo: Mini TTS 3.1, com forcing de idioma, phoneme_hints e tags de pausa.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## O que fazer hoje

1. Pegue a pior gravação parada no seu celular, uma mensagem de voz com eco ou ruído de rua, e transcreva no Voxtral Mini Transcribe 3.1, no AI Studio ou pela API. Resultado esperado: um texto que você consegue comparar com o que ouviu, e essa diferença é a sua régua, não a nota de release.
2. Rode o mesmo arquivo no Voxtral Small Transcribe 3.1 e coloque as duas transcrições lado a lado. Resultado esperado: você vê com clareza onde o flagship ganha do Mini no seu tipo de áudio, e isso decide se a diferença de preço por minuto se paga.
3. Faça uma segunda passada marcando de 2 a 5 idiomas candidatos no forcing, com as línguas reais do seu atendimento. Resultado esperado: na frase mista, o texto sai sem troca de idioma no meio da frase, que é o comportamento mostrado na demonstração do lançamento.
4. Suba um arquivo longo no Small Transcribe 3.1 pela API, respeitando o teto de 2 GB, e confira se as marcas de tempo e a separação por falante batem com o áudio. Resultado esperado: uma transcrição navegável, com quem falou e em que minuto.
5. Teste a clonagem com um clipe de 30 segundos de uma voz sua ou autorizada, usando o comando da documentação. Resultado esperado: um arquivo WAV na sua máquina falando a frase pedida com a identidade da amostra, e um julgamento honesto se isso basta para o seu caso.
6. Confira em qual região a pilha roda para o seu plano, Europa, EUA ou servidor do cliente, e anote o que precisa ser tratado com a Mistral para auto-hospedagem. Resultado esperado: você sabe se o seu cenário passa no jurídico antes de investir na integração.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Como ler os números de desempenho da Mistral

Os gráficos publicados no lançamento da família 3 são o documento público mais citado sobre Voxtral e o mais mal lido. A página é explícita sobre metodologia, e essa parte da página é tão importante quanto o resultado.

A leitura correta é: A Mistral afirma superioridade, em testes que ela mesma desenhou e rodou, sobre modelos específicos, em recortes de idioma e tarefa também específicos. Nada disso vira fato independente até você reproduzir no seu áudio.

- Os gráficos são da página do Voxtral 3 e avaliam os modelos listados como voxtral-small-transcribe-3-0, voxtral-mini-transcribe-3-0, voxtral-mini-transcribe-realtime-3-0 e voxtral-mini-tts-3-0, não os IDs 3.1.
- No teste de transcrição em tempo real, o Voxtral Mini Transcribe 3 é uma baseline offline, enquanto os demais modelos da comparação são realtime, as colunas não estão em igualdade de condições.
- Os gráficos de controle de pronúncia, multilíngue e expressividade em inglês aparecem marcados como Internal eval., avaliação interna.
- No Voice Code Bench, a qualidade é medida por um juiz, o modelo gemini-3.8-flash, e os preços vêm das páginas de preço dos fornecedores, o que deixa a comparação vulnerável a mudança de tabela.
- Concorrentes saem do gráfico por critério da Mistral: sistemas sem controle de pronúncia documentado e sistemas com menos de 11 idiomas são listados nos dados, mas não plotados. Eixo com menos pontos não significa eixo com menos concorrência.
- O teste de diarização usa versões de 30 minutos de AMI e AISHELL, escolha declarada para máxima compatibilidade com as baselines de API, o resultado vale naquele recorte.
- No anúncio da geração 3, o Realtime é apresentado com latência sub-500ms em mais de 35 idiomas, enquanto a nota do 3.1 traz 46 idiomas e dialetos. Número de cobertura muda entre página e versão: confirme sempre a lista do modelo que você vai chamar.

Fonte: <https://mistral.ai/news/voxtral-3/>

## O que conferir antes de fechar

Prévia pública tem peso contratual diferente de produto geral. Os quatro modelos do 3.1 estão nesse estado, hospedados pela Mistral, o que significa que comportamento, limites e preço ainda podem se mover embaixo de você.

- Nenhuma das quatro peças está marcada como GA; o Small Transcribe 3.1 aparece como Public Preview com licença Premier na página do modelo.
- Cobertura não é intercambiável entre modelos: 54 idiomas no arquivo offline, 46 no realtime, 39 no TTS. Teste o idioma específico no modelo específico.
- Cada modelo tem seu medidor de custo: Três por minuto de áudio e um por milhão de caracteres. Orçamento montado só em minutos subestima o TTS.
- O limite de áudio longo é de tamanho de arquivo, 2 GB na API, 1 GB no AI Studio, e não de duração; o mesmo conteúdo pode caber num caminho e estourar no outro.
- A auto-hospedagem depende de falar com a Mistral: não existe rota self-hosted pronta na API para quem precisa fechar requisito de infraestrutura própria hoje.
- A régua de 30 segundos é o teto do clipe instantâneo; a rota profissional pede de 30 minutos a 3 horas de áudio limpo de um só falante. Escolher a rota errada produz expectativa de fidelidade que o recurso não entrega.
- Voz excluída fica retida por até 30 dias por padrão (campo retention_notice, de 1 a 365) e fica inutilizável nesse período: quem depende da voz salva precisa de plano de substituição antes da exclusão.
- Deteção de fim de turno reduz o corte antecipado, não o elimina: qualquer fluxo em que interromper o cliente custa caro precisa de medição própria de falsos cortes.
- Existe divergência entre as páginas sobre a amostra de voz: a página da família 3 fala em clonagem a partir de 30+ minutos de áudio, e a nota do 3.1 fixa 30 segundos como teto do clipe de referência. São rotas diferentes, confirme qual você está contratando.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Glossário

- Diarização: Separar a transcrição por falante, identificando quem disse o quê e quando.
- Forcing de idioma: Restringir a escolha de língua a um conjunto declarado; no 3.1, de 2 a 5 idiomas candidatos.
- Context biasing: Fornecer termos-chave e texto livre ao modelo para melhorar o acerto de vocabulário técnico, sem fine-tuning.
- Janela de contexto: Quanto o modelo consegue segurar de conteúdo de uma vez; o Small Transcribe 3.1 chega a 64K.
- WER (Word Error Rate): Taxa de erro de palavra na transcrição; menor é melhor.
- CER (Character Error Rate): Taxa de erro por caractere, usada no lugar do WER para japonês, coreano, tailandês e chinês.
- Latência sub-500ms: Resposta do streaming com atraso abaixo de 500 milissegundos.
- Fim de turno: O ponto em que o modelo estima que a pessoa terminou de falar, para o agente responder sem cortar o cliente.
- Flush sob demanda: Pedido explícito para o modelo despejar o que ainda está na fila, com os eventos input_audio.flush_now e transcription.flush_done.
- Speaker references: Referências de voz dos falantes fornecidas ao modelo para amarrar o texto a quem falou.
- Timestamps: Marcas de tempo ligando cada fala a um instante do arquivo.
- Tags de pausa: Marcações [pause] e [pause=long] que inserem silêncio dentro da frase gerada.
- Phoneme hints: Dicas de pronúncia para que o TTS leia corretamente nome próprio e palavra incomum.
- Voice_locale: recurso que localiza uma voz clonada profissionalmente para outro idioma ou dialeto.
- Clonagem zero-shot: Reproduzir uma voz a partir de uma gravação curta, sem treinamento.
- Public Preview: Estado de liberação em prévia pública, disponível para uso, sem ser modelo GA.
- Premier: Licença com que os modelos do Voxtral 3.1 aparecem na documentação da Mistral.
- Retention_notice: número de dias em que áudio e dados de uma voz excluída ficam guardados antes da apagamento definitivo.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Para onde ir depois

A liberação vem com a documentação de áudio aberta em três frentes, visão geral do Audio, Speech to Text e Text to Speech, além das páginas individuais de cada modelo e dos playgrounds do Studio.

Depois de ler, o trabalho é prático e tem ordem: medir no seu áudio, escolher o modelo, medir de novo com o segundo candidato e só então calcular custo.

- Abra a nota de release do 3.1 e a página do modelo que corresponde ao seu caso, para conferir a lista de idiomas e os recursos daquele ID específico.
- Percorra a documentação de Audio, Speech to Text e Text to Speech para ver onde entram contexto biasing, diarização e turn-taking no seu fluxo.
- Use os playgrounds do Studio, transcrição de áudio, geração de fala e clonagem de voz, para uma validação manual antes de escrever qualquer linha de integração.
- Compare no seu próprio material: Um arquivo difícil no Mini e no Small, e a mesma frase no Realtime, anotando diferença de texto e de custo por minuto.
- Leia a página de clonagem de voz antes de definir a identidade vocal do atendimento, para escolher entre o clipe de 30 segundos e a rota profissional.
- Registre na sua planilha de teste os limites que valem por caminho, 2 GB na API contra 1 GB no AI Studio, e 54 contra 46 contra 39 idiomas, porque é aí que o projeto trava depois.

Fonte: <https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family>

## Além do vídeo

- A demonstração da página do lançamento tem chamada com ferramenta: o agente lê um encaminhamento médico em francês, faz get_referral(ref="4420 1187") e book_appointment(slot="Nov 3 17:45") para marcar a consulta.
- No gráfico de diarização, a métrica é cpWER (concatenated minimum permutation WER) sobre os benchmarks públicos AMI-IHM, AMI-SDM, Switchboard, Switchboard CallHome e AISHELL-4.
- O teste de keyphrase recall usa o benchmark Earnings 22, com contexto de keyterms e um número aleatório de distratores entre 0 e 100.
- O Artificial Analysis Benchmark WER Index é uma média ponderada sobre VoxPopuli, Earnings-22 e AgentTalk.
- O Voice Code Bench é feito pela BeSimple AI: 300 prompts em inglês, 2 vozes por sistema (feminina e masculina), juiz gemini-3.8-flash, preços das páginas dos fornecedores, gerado em 20 de outubro de 2026.
- O teste de controle de pronúncia usa 300 frases em inglês, cada uma com uma palavra rara ou inventada, sendo 150 fáceis e 150 difíceis.
- O teste multilíngue do TTS usa 377 prompts selecionados para liberação, em 11 idiomas, com 1 voz nativa por idioma e sistema, média não ponderada das notas do juiz em escala de 1 a 5.
- O SDK de agente de voz da família 3 é construído sobre o LiveKit, com suporte a Python, Node.js e um pacote TypeScript para navegador.
- A página da família 3 traz comparação lado a lado entre Voxtral 1 e Voxtral 3 em atendimento ao cliente, leitura de números e nomes próprios e adaptação emocional.
- Na página de 2025, a Mistral lista capacidades planejadas para os meses seguintes, como reconhecimento de áudio não verbal e marcação de áudio por idade e emoção.
