# Fala enquanto você ainda termina a frase, em um só núcleo de CPU

_2026-12-18 · noticia_

O VoXtream3 é um gerador de voz por texto multilíngue que fala enquanto o texto ainda está chegando e roda em tempo real em um único núcleo de CPU, no modo INT8. Esta apostila explica o que é streaming de ponta a ponta, o que a latência de 20 ms mede de verdade e por que cada número do anúncio vem amarrado a um hardware específico. Você vai entender o teste FLEURS e o erro por caractere, ver como a conta de servidor muda entre uma RTX 3090 e um núcleo de CPU, e entender o controle dinâmico de ritmo e os 5 minutos de áudio contínuo na produção de locução. No fim, você sabe o que testar primeiro no seu caso, o que conferir antes de confiar nos números, onde estão a demonstração, o modelo, o código e o artigo técnico, e qual peça entra ao lado de uma conversa por voz para separar quem está falando.

## O fato

O KTH Royal Institute of Technology, o Instituto Real de Tecnologia da Suécia, apresentou o VoXtream3, um sistema de TTS multilíngue de streaming completo com controle dinâmico de duração, que roda em tempo real mesmo em um único núcleo de CPU. O trabalho foi feito com Gustav Eje Henter e Gabriel Skantze, no KTH.

Junto com o anúncio saíram quatro números que sustentam a conversa: 20 ms de latência do primeiro pacote de áudio, 11 vezes mais rápido que o tempo real em uma RTX 3090, tempo real em um único núcleo de CPU no modo INT8 e até 5 minutos de áudio contínuo em uma única geração. A cobertura declarada é de 80 idiomas, incluindo línguas de baixo recurso, com erro por caractere abaixo de 10% em 71 dos 72 idiomas do FLEURS que foram testados.

O pacote que está na mesa é de produto, não de demonstração de laboratório: demonstração de áudio, modelo, código e artigo técnico foram liberados para qualquer pessoa conferir. Isso importa porque voz sintética em tempo real é, historicamente, uma conta de GPU: a promessa aqui é derrubar essa exigência para quem não tem placa de vídeo dedicada.

Fonte: <https://lnkd.in/d-cKtmmp>

## Falar enquanto o texto chega: o que é streaming de ponta a ponta

A maioria das vozes sintéticas funciona em dois tempos: espera o texto inteiro entrar, gera o áudio inteiro e só então deixa você tocar o resultado. O VoXtream3 faz diferente: o texto entra e o áudio sai ao mesmo tempo, pedaço por pedaço. É o que o anúncio chama de full streaming, com o texto entrando e o áudio saindo na mesma hora.

Isso muda a arquitetura de qualquer conversa. Num fluxo tradicional, o tempo de resposta do sistema é a soma de três coisas: o tempo até a última palavra chegar, o tempo de gerar o áudio e o tempo de começar a tocar. No streaming, a geração começa antes do texto terminar, então os dois tempos se sobrepoem e a conversa deixa de ficar em silêncios.

Imagine que um robô de atendimento responde a uma pergunta que ainda está sendo dita. Com streaming completo, ele começa a responder enquanto a pessoa ainda fala, em vez de esperar a frase inteira cair para só então pensar na resposta. É essa sobreposição que faz a voz parecer um interlocutor e não uma fila de espera.

Sem essa parte, os números de latência e velocidade não significam nada. Uma voz que gera áudio 11 vezes mais rápido que o tempo real, mas que precisa do texto inteiro antes de começar, ainda entrega uma conversa travada. O streaming é o requisito; a latência é a consequência.

Fonte: <https://lnkd.in/d-cKtmmp>

## Latência do primeiro pacote: a medida que decide a conversa

![O primeiro pedacinho de áudio sai 20 ms depois de o texto começar a entrar no VoXtream3](figuras/03-latencia-do-primeiro-pacote-a-medida-que.png)

_O primeiro pedacinho de áudio sai 20 ms depois de o texto começar a entrar no VoXtream3_

Latência do primeiro pacote é o intervalo entre o momento em que o texto começa a entrar e o momento em que o primeiro pedacinho de áudio sai do modelo. No VoXtream3, o time mediu 20 ms nesse intervalo. Não é o tempo total de geração de uma frase: é o tempo até o som aparecer.

Essa métrica é a que separa resposta imediata de voz travada. Abaixo dela, a pessoa que fala do outro lado percebe a voz como reação; acima, percebe como espera. E é nessa faixa que dá para interromper a voz no meio da frase sem aquele silêncio que denuncia um robô, porque o sistema já está com áudio na mão enquanto o texto ainda está chegando.

Ao ler qualquer anúncio de voz em tempo real, confira sempre qual latência está sendo medida. Tempo até o primeiro pacote, tempo até o último byte e velocidade de geração em relação ao tempo real são três coisas diferentes, e misturá-las é o erro mais comum em apresentação de produto.

Fonte: <https://lnkd.in/d-cKtmmp>

## Os 80 idiomas e o teste FLEURS

O anúncio declara 80 idiomas suportados, incluindo os de baixo recurso, que são línguas com pouquíssimo áudio gravado disponível para treino. É o ponto onde quase todo modelo multilíngue tropeça: com pouco material de treino, a voz tende a errar mais ou a soar estrangeira.

O número que dá credibilidade à cobertura não é a lista de 80 idiomas, e sim o teste. O time escolheu 72 idiomas do FLEURS para passar pelo modelo e mediu o erro por caractere, o CER, em cada um. Em 71 dos 72 testados, o resultado ficou abaixo de 10%.

CER, ou erro por caractere, conta quantos caracteres precisam ser inseridos, deletados ou substituídos para que a transcrição do áudio bate com o texto de referência, dividido pelo total de caracteres. Ele é mais honesto que o erro por palavra em línguas com muitas flexões ou com palavras aglutinadas, porque uma palavra errada por uma letra não conta como palavra inteira errada.

Note o recorte: os 80 idiomas são a cobertura declarada; os 72 são o subconjunto testado no FLEURS, e 71 deles ficaram abaixo de 10% de CER. São afirmações diferentes, com alcances diferentes. Um idioma fora dos 72 testados está suportado, mas não tem esse resultado medido.

Fonte: <https://lnkd.in/d-cKtmmp>

## Onde cada número foi medido: RTX 3090, INT8 e um núcleo de CPU

![Velocidade medida: 11x o tempo real na RTX 3090 e tempo real em um núcleo de CPU INT8](figuras/05-onde-cada-numero-foi-medido-rtx-3090-int.png)

_Velocidade medida: 11x o tempo real na RTX 3090 e tempo real em um núcleo de CPU INT8_

Os números de velocidade não são intercambiáveis, e o motivo é o hardware. A marca de 11 vezes mais rápido que o tempo real foi medida em uma RTX 3090, placa de vídeo dedicada. A marca de tempo real em um único núcleo de CPU vale para o modo INT8, outra condição de execução. Trocar um número de lugar é transformar um anúncio honesto em promessa falsa.

Um sistema 11 vezes mais rápido que o tempo real tem folga: enquanto uma chamada consome 1 segundo de computação por segundo de áudio, sobram espaço para outras chamadas no mesmo servidor. É assim que uma única máquina dedicada segura várias ligações de voz ao mesmo tempo. O limite prático dessa conta é o hardware: uma RTX 3090 é equipamento caro, de datacenter.

O modo INT8 é o que muda a conta para quem não tem placa de vídeo. INT8 significa rodar o modelo com números de 8 bits, uma versão mais leve de execução, em que cada peso e cada cálculo ocupa menos memória e exige menos trabalho por operação. Nessa condição, a conversa acontece em tempo real em um único núcleo de CPU.

Na prática, um atendimento pequeno passa a caber num servidor barato, onde antes a conta não fechava. A leitura correta é: folga grande de servidor exige GPU; conversa em tempo real com um núcleo por chamada é o resultado do INT8. São dois cenários de implantação, não um só.

- 11 vezes mais rápido que o tempo real: medido em uma RTX 3090, GPU dedicada. Vale como folga de servidor nessa máquina; não se transfere para CPU.
- Tempo real em um único núcleo de CPU: vale para o modo INT8, com números de 8 bits. É tempo real, não a folga de 11 vezes.
- 20 ms de latência do primeiro pacote: é o tempo até o primeiro pedaço de áudio sair, nos testes do time.
- Até 5 minutos de áudio contínuo: é o limite de uma única geração, sem emendar fragmentos.

Fonte: <https://lnkd.in/duj2wMBT>

## Os números

- 80 idiomas suportados, incluindo línguas de baixo recurso: é o alcance declarado do modelo. Não autoriza concluir qualidade igual em todos eles.
- 71 de 72 idiomas do FLEURS com CER abaixo de 10%: é o resultado medido no subconjunto testado, em erro por caractere. Não é nota de naturalidade percebida, que é outra métrica.
- CER abaixo de 10%: o corte usado no teste. Significa que, no texto transcrito do áudio, menos de 10 em cada 100 caracteres precisariam de correção nos idiomas alcançados por esse resultado.
- 20 ms de latência do primeiro pacote de áudio: tempo até o primeiro som sair. Não é tempo de geração da frase inteira nem tempo de resposta de um pipeline completo, que inclui transcrição, modelo de linguagem e rede.
- 11 vezes mais rápido que o tempo real em uma RTX 3090: folga de processamento nessa GPU, que permite várias chamadas simultâneas em um servidor.
- Tempo real em um único núcleo de CPU no modo INT8: cada chamada cabe em um núcleo de uma máquina comum, sem placa de vídeo.
- Até 5 minutos de áudio contínuo em uma única geração: comporta um roteiro curto de vídeo ou um aviso longo de atendimento, sem cortar e emendar.
- Controle dinâmico de duração e fala 100% em streaming: recursos herdados das versões anteriores, que vêm no mesmo pacote.

Fonte: <https://lnkd.in/d-cKtmmp>

## Controle dinâmico de ritmo: a velocidade muda enquanto ele fala

Das versões anteriores veio o controle dinâmico de ritmo, que ajusta a velocidade da fala enquanto o áudio já está saindo. Não é uma configuração definida antes da geração: a decisão acontece no meio da frase, em tempo real.

Isso resolve um problema clássico da locução sintética: nem todo pedaço de texto merece a mesma velocidade. A voz acelera nas partes óbvias e desacelera num número de telefone, num código, num nome próprio. É o cuidado de um locutor humano, aplicado sem regravar nada depois.

Em um fluxo de atendimento, o efeito é direto: o cliente entende o número de protocolo sem pedir repetição, e a mensagem não fica arrastada no resto. Como o controle faz parte do próprio streaming, ele não exige gerar o áudio duas vezes.

Ao avaliar qualquer TTS com controle de ritmo, teste com o texto mais hostil que existe no seu produto: dígitos soltos, siglas, nomes de rua, nomes próprios de clientes. Texto corrido bem comportado não demonstra nada.

Fonte: <https://lnkd.in/d-cKtmmp>

## Cinco minutos de áudio de uma vez

O tempo de áudio em uma única geração chegou a 5 minutos contínuos, sem cortes. É espaço suficiente para um roteiro curto de vídeo, um aviso longo de atendimento ou uma explicação de produto inteira de uma vez.

A consequência prática é de fluxo de trabalho, não só de tempo. Quando a locução nasce inteira, você gera o áudio e depois ajusta apenas o trecho do texto que precisa mudar, em vez de regravar tudo. Isso sai mais limpo do que emendar vários fragmentos curtos, porque não há costura, diferença de respiração ou quebra de andamento entre as partes.

Fragmentar para contornar limite de duração cria dois problemas: as emendas audíveis e a perda de contexto do modelo entre um pedaço e outro, que é justamente onde prosódia e ritmo costumam se perder.

Para conteúdo gravado, o ganho é operacional: uma tomada longa por roteiro, revisão por trecho e reprocessamento cirúrgico. Para conversa ao vivo, o ganho é de segurança, porque nenhum atendimento real precisa de mais que alguns segundos por resposta.

Fonte: <https://lnkd.in/d-cKtmmp>

## O que a comunidade pediu e perguntou

As perguntas que apareceram em volta do anúncio mostram para onde a comunidade quer levar o projeto, e são um bom mapa do que ainda precisa ser decidido por quem constrói produto com essa voz.

Há pedido de ajuste fino, que é treinar a voz com os dados da própria empresa, começando pelo sueco, com a observação de que tentativas anteriores de melhorar o idioma não funcionaram perfeitamente. Há pedido de suporte ao tâmil e a pergunta sobre o quanto é possível controlar a duração de cada sílaba. E há a dúvida de hardware que interessa a muita gente: roda em Apple Silicon, o chip dos computadores da Apple, citando um Mac M4 Max.

Aparece também gente comemorando idiomas raros, como Tatar e Bashkir, com o relato de que soam bem a quem ouviu.

Importante separar as categorias: nada disso é promessa do time. Pedido de ajuste fino não é ferramenta anunciada, e pergunta sobre Apple Silicon não é confirmação de compatibilidade. São sinais de demanda, úteis para planejar, inúteis para decidir compra.

- Ajuste fino com dados da própria empresa, começando pelo sueco: pedido da comunidade, não recurso anunciado.
- Suporte ao tâmil: pedido da comunidade.
- Controle granular da duração por sílaba: pergunta da comunidade sobre o limite do controle de ritmo.
- Execução em Apple Silicon, no exemplo citado de um Mac M4 Max: dúvida de hardware levantada pelo público.
- Tatar e Bashkir entre os idiomas comemorados por quem testou a voz.

## Ouvir antes de pagar: demo, modelo, código e artigo

O trabalho não ficou só no anúncio. A equipe liberou demonstração de áudio, modelo, código e artigo técnico, o que permite conferir a voz com o seu ouvido antes de gastar com servidor. Para quem constrói produto, testar antes é a diferença entre decisão e aposta.

1. Abra a demonstração e escute em voz alta, no volume do seu aparelho e no idioma dos seus clientes: o resultado esperado é você conseguir entender uma frase longa sem reler o texto.
2. Consulte a página do modelo para ver as variantes e as condições em que cada número foi medido: o resultado esperado é encontrar o modo INT8 separado da medição feita na RTX 3090.
3. Abra o repositório de código e leia como a geração é chamada em streaming: o resultado esperado é identificar o ponto em que o texto entra em pedaços e o áudio sai em pedaços.
4. Leia o artigo técnico para conferir o teste FLEURS e a definição de CER usada: o resultado esperado é saber exatamente em quais 72 idiomas o erro ficou abaixo de 10%.

Fonte: <https://lnkd.in/d-yxFAvr>

## O que muda para você

Voz que começa a sair enquanto o texto ainda nasce derruba a desculpa de que robô não conversa com cliente. O argumento deixava de ser qualidade de voz e virava arquitetura: ou você aceitava o silêncio entre a pergunta e a resposta, ou pagava por GPU para encurtá-lo. Com 20 ms até o primeiro pacote e streaming de ponta a ponta, a primeira alternativa some do mapa, e a segunda passa a caber em hardware comum no modo INT8.

Para quem atende clientes, o ganho é medir permanência na linha e taxa de abandono em vez de tolerar a espera. Para quem produz conteúdo, o ganho é gerar cinco minutos de locução por vez e editar por trecho. Para quem opera assistente interno, o ganho é poder interromper a voz no meio sem que o silêncio entregue a máquina.

Exemplo: um menu de telefone que hoje espera o cliente terminar de falar, depois consulta a base, depois gera o áudio inteiro, e só então responde. Com streaming completo, a geração de fala começa antes de a resposta do modelo de linguagem terminar de sair, e o atendimento passa a sobrepor a fala do cliente com a sua própria, no mesmo instante em que a informação fica pronta. A mudança perceptível não é a qualidade da voz, é o desaparecimento da pausa.

O segundo exemplo é o de custo. Um atendimento pequeno que rodava em modo de lote, com espera visível, deixa de precisar de GPU dedicada para ter conversa em tempo real: um núcleo de CPU no INT8 faz o trabalho. Isso não significa que sua infraestrutura atual está obsoleta, significa que o piso de entrada caiu.

## O que fazer hoje

Escolha um único fluxo de voz que você já opera: menu de telefone, locução de vídeo ou assistente interno. Testar tudo ao mesmo tempo é o que impede qualquer time de concluir alguma coisa sobre voz.

1. Liste os fluxos de voz que já existem no seu produto e marque o que tem mais atrito medido, como abandono de ligação ou retrabalho de gravação. Resultado esperado: um fluxo escolhido, com um número atual para comparar depois.
2. Abra a demonstração e ouça no idioma dos seus clientes, usando um texto real do seu atendimento, com dígitos, siglas e nomes próprios. Resultado esperado: uma opinião sua sobre inteligibilidade, formada antes de qualquer servidor.
3. Escreva um roteiro curto, na língua dos seus clientes, para rodar em streaming, e leia o código-fonte para entender como o texto é alimentado em pedaços. Resultado esperado: um trecho de texto que você sabe que entraria no modelo em partes, não inteiro.
4. Meça dois tempos no seu fluxo atual: o intervalo entre o fim da fala do cliente e o início da sua resposta de voz, e quantos chamados de voz uma máquina sua segura hoje. Resultado esperado: uma linha de base numérica, sem a qual não há como provar melhoria.
5. Compare a linha de base com o cenário INT8 de um núcleo por chamada e com o cenário de várias chamadas em uma GPU dedicada. Resultado esperado: um número de chamadas por máquina nos dois cenários, para a decisão de custo deixar de ser estimativa.

Fonte: <https://lnkd.in/dYv5ceib>

## A peça que falta numa conversa: saber quem está falando, em tempo real

Voz sintética em streaming é metade de uma conversa. A outra metade é entender quem falou o quê, enquanto o áudio ainda está chegando, para decidir quando a máquina pode entrar sem atropelar a pessoa. Para esse trabalho existe o FASTDIAR, um diarizador de falantes em streaming da Microsoft, que faz agrupamento online com controle de confiança a um atraso fixo de 960 ms.

O projeto se descreve como o diarizador em streaming mais preciso em cenários de pouca sobreposição de fala, degrada menos que sistemas baseados em cache quando há mais de quatro falantes e não precisa de corpus de diarização no treinamento: o encoder é destilado de um modelo maior. Os checkpoints vêm em três tamanhos, 2,4 M, 4,6 M e 10,4 M de parâmetros, e o modelo grande é o padrão.

A instalação é por clonagem do repositório e instalação com dependências fixadas, exigindo Python 3.10 ou mais novo e FFmpeg no sistema para decodificar áudio. O encoder roda em GPU quando há uma disponível, em bfloat16; a detecção de atividade de voz e o agrupamento rodam sempre em CPU.

Depois de instalar, três comandos ficam disponíveis: um para diarizar arquivos ou pastas e escrever o resultado em RTTM, um para exportar embeddings por quadro e um para abrir uma demonstração ao vivo no navegador. É um caminho curto para colocar alguém falando numa reunião gravada e ver a separação por falante aparecer cerca de um segundo atrás do áudio, com o RTTM para download ao final.

1. Clone o repositório, entre na pasta e instale o pacote com as dependências fixadas. Resultado esperado: os comandos fastdiar-diarize, fastdiar-embed e fastdiar-demo passam a existir no terminal.
2. Garanta FFmpeg no sistema, por exemplo com apt install ffmpeg, e confirme Python 3.10 ou mais novo. Resultado esperado: o carregamento de áudio funciona sem erro de decodificador.
3. Diarize um arquivo de teste e abra o RTTM gerado ao lado do áudio. Resultado esperado: uma linha por virada de falante, no formato pyannote, com início e duração.
4. Para lotes, aponte o comando para uma pasta e escolha o modelo pelo tamanho. Resultado esperado: os arquivos de saída replicam a estrutura de subpastas da entrada.
5. Abra a demonstração e fale no microfone ou envie um arquivo. Resultado esperado: a forma de onda colorida por falante em http://127.0.0.1:7860.
6. Com driver NVIDIA antigo, instale as rodadas de CUDA 12.6 no lugar das de CUDA 13. Resultado esperado: o encoder sobe em GPU sem erro de driver.

```
git clone https://github.com/microsoft/fastdiar.git
cd fastdiar
pip install -e .
fastdiar-diarize audio.wav                  # -> audio.rttm
fastdiar-diarize data/ --ext .flac -o rttm/ -m small
fastdiar-embed audio.wav --shift-sec 0.32
fastdiar-demo                   # http://127.0.0.1:7860
pip install torch==2.13.0 torchaudio==2.11.0 torchcodec==0.15.0 \
    --index-url https://download.pytorch.org/whl/cu126
```

Fonte: <https://github.com/microsoft/fastdiar>

## A fila de trabalhos na mesma conversa

Voz multilíngue em streaming não é um esforço isolado. A lista recente da área de áudio e fala em servidor de pré-impressões mostra vários trabalhos atacando o mesmo problema por ângulos diferentes, e essa visão de conjunto ajuda a calibrar a expectativa sobre qualquer anúncio individual.

Um padrão aparece com clareza: modelos cada vez menores e mais poliglotas, com clonagem de voz e saída longa. É o caso do M5-TTS, descrito como um modelo de linguagem de TTS multilíngue e multi-dialeto em escala reduzida, com previsão de múltiplos tokens; do Antalia-2 Mini, um TTS turco de 7,6 milhões de parâmetros treinado inteiramente com fala sintética; e do Alania-2, também em turco, com clonagem de voz instantânea e por ajuste fino.

Outro padrão é o empurrão na direção do streaming e do áudio longo: o Ninada combina síntese em streaming com 24 kHz e roteamento por capacidade em doze escritas, com implementação aberta em navegador, NodeJS e Python; o Emilia2 é um conjunto de dados grande para geração de fala longa controlável; e o PFluxTTS, sistema híbrido de texto para fala, declara atacar três lacunas dos modelos de fluxo: o equilíbrio entre estabilidade e naturalidade, a clonagem de voz entre idiomas e a qualidade de áudio limitada por recursos de mel de baixa taxa.

Nada disso é comparação com o VoXtream3, e nenhum número de um trabalho vale para o outro. Serve para duas coisas: lembrar que escala pequena e cobertura ampla são metas concorrentes na área, e mostrar que a pergunta certa ao avaliar qualquer modelo novo é sempre a mesma, em que teste, contra o quê, em que hardware.

Fonte: <https://arxiv.org/list/cs.SD/2026?skip=3850>

## O que conferir

Número de voz sintética só vale com o rótulo de hardware e de teste colado nele. Antes de usar qualquer dado desta apostila numa decisão, confira o par completo: qual modo, qual máquina, qual conjunto de avaliação.

Há ainda uma diferença de natureza entre o que é medida e o que é percepção. CER baixo garante que a fala é inteligível e transcrevível, não que a voz soa natural ou combina com a sua marca. A única forma de decidir isso é ouvir.

- Pare número e hardware: 11 vezes mais rápido que o tempo real é a medição em RTX 3090; tempo real em um núcleo é o modo INT8. Trocar é inventar.
- Separe 80 de 72: 80 é a cobertura declarada, 72 é o subconjunto testado no FLEURS, 71 é o que ficou abaixo de 10% de CER. O oitogésimo idioma testado não tem esse resultado.
- CER não é naturalidade: erro por caractere mede transcrição, não preferência de ouvinte. Teste com os seus ouvidos e com o seu texto.
- Latência de modelo não é latência de sistema: os 20 ms medem o primeiro pacote de áudio. Some transcrição, modelo de linguagem, rede e player antes de prometer um tempo de resposta ao cliente.
- Links curtos redirecionam: confira o destino antes de publicar ou rodar qualquer coisa baixada de lá.
- Confira os termos do repositório e do modelo antes de levar para produção, inclusive o que você pode distribuir ou modificar.
- Pedidos da comunidade não são roadmap: ajuste fino em sueco, tâmil e Apple Silicon são perguntas de público até virarem anúncio.
- Tratamento de erro é seu: em produção, um fluxo de voz em streaming precisa de fallback quando o áudio para no meio de uma frase, quando o idioma cai mal ou quando o servidor devolve silêncio, com mensagem escrita pronta para o cliente.

## Glossário

- TTS: text-to-speech, síntese de fala, transformar texto em áudio.
- Streaming de ponta a ponta: o áudio começa a sair enquanto o texto ainda entra, sem esperar a frase inteira.
- Latência do primeiro pacote: tempo entre mandar o texto e receber o primeiro pedaço de áudio.
- CER: character error rate, erro por caractere; a fração de caracteres que precisa de correção para a transcrição bater com o texto de referência.
- FLEURS: conjunto padrão de avaliação de voz em muitos idiomas, usado para comparar modelos nas mesmas condições.
- Idioma de baixo recurso: língua com pouquíssimo áudio gravado disponível para treinar modelo.
- INT8: modo de execução em que o modelo trabalha com números de 8 bits, versão mais leve que exige menos memória e menos cálculo por operação.
- Tempo real: gerar um segundo de áudio em menos de um segundo de máquina, condição para conversa sem espera.
- Núcleo de CPU: uma das unidades de cálculo do processador; um núcleo é a menor fatia de máquina disponível.
- GPU: placa de vídeo usada como processador paralelo, comum em inferência de modelos grandes.
- Ajuste fino: continuar o treinamento de um modelo com dados próprios, como a voz ou o idioma de uma empresa.
- Locução: áudio de voz gravado ou gerado para narrar um vídeo ou um aviso.
- Diarização: separar um áudio por falante, identificando quem falou e em que intervalo.
- RTTM: formato de arquivo que registra início, duração e rótulo de cada fala em uma gravação.
- Detecção de atividade de voz: parte do sistema que decide se um trecho de áudio contém fala.

## Para onde ir depois

Depois de entender o que o VoXtream3 entrega e em que condição cada número vale, o caminho é fechar o ciclo: ouvir, ler a origem e montar o trecho de conversa que ainda falta.

- Ouça a demonstração de áudio e forme opinião sobre o idioma dos seus clientes antes de qualquer instalação.
- Leia o artigo técnico para ver a definição exata do teste FLEURS e o resultado por idioma, e não apenas o resumo.
- Abra o repositório de código e estude como o texto é alimentado em pedaços, que é a parte que muda o seu pipeline.
- Consulte a página do modelo para entender o que o modo INT8 traz em cada variante liberada.
- Instale o FASTDIAR e diarize uma gravação real de atendimento, para ter a lista de quem falou em cada segundo.
- Monte a medida do seu fluxo: tempo entre a fala do cliente e o início da resposta de voz, medido no seu ambiente.
- Compare idiomas: teste o mesmo texto em duas línguas e veja se a diferença de CER aparece na sua conversa, não só na tabela.

Fonte: <https://lnkd.in/d-cKtmmp>

## Além do vídeo

- Um comentário ao anúncio levanta a questão de design de tornar a fala uma opção sem fazer dela o único caminho de participação, respeitando silêncio e formas não verbais de comunicação.
- A pergunta sobre o controle de ritmo é específica: o quão granular é o ajuste de duração de cada sílaba.
- A dúvida de hardware cita uma máquina concreta, um Mac M4 Max, em vez de apenas a família Apple Silicon.
- Detalhes de execução do FASTDIAR não usados: o áudio é convertido para 16 kHz mono ao carregar, o encoder processa blocos e produz embeddings L2-normalizados em float16, uma linha de 192 valores por quadro de 80 ms.
- Os três checkpoints do FASTDIAR são publicados em uma release e baixados automaticamente para a cache do torch hub na primeira execução: 2,4 M, 4,6 M e 10,4 M de parâmetros.
- O FASTDIAR também roda sem instalar o pacote, pelos módulos python -m fastdiar.run_diarizer, python -m fastdiar.run_encoder e python -m fastdiar.app, e pode ser carregado via torch.hub.
- No diarizador, o passo de processamento só define a frequência do resultado, não o valor: 60 s em GPU e 320 ms em CPU por padrão.
- A demonstração ao vivo do FASTDIAR reproduz o arquivo em ritmo real, colore a forma de onda por falante e oferece o RTTM para download ao parar.
- A lista da área de áudio e fala em 2026 no servidor de pré-impressões soma 4.023 entradas, sinal do volume de trabalho na área.
- Outros títulos da mesma lista tocam voz e conversa: um corpus audiovisual de turn-taking com referência humana, um diagnóstico sem treinamento para ajuste fino de sondas de diarização falada e estudos de caso industriais de adaptação de TTS para interações fluidas.
