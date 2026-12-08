# Qwen4 roda numa placa de 24 GB de VRAM e sem assinatura mensal

_2026-12-07 · noticia_

Este material mostra como o Qwen4-35B-A3B, um modelo de pesos abertos da Alibaba, pode rodar no seu próprio computador com uma placa de vídeo de 24 GB de VRAM, sem assinatura mensal. Você vai entender como um modelo de especialistas guarda e usa seus parâmetros, o que a licença Apache 2.0 permite e o que significa um contexto de 1 milhão de tokens. Também vai ver os números dos testes independentes, cada um com o seu recorte, e os limites de memória e de desempenho. Ao final, você sabe o que testar na sua máquina e o que conferir antes de trocar a assinatura por um modelo local.

## O fato

A Alibaba lançou o Qwen4-35B-A3B, um modelo de pesos abertos (open-weight) que pode ser baixado e executado localmente, sem depender de um serviço na nuvem. A matéria da Wccftech sobre o modelo reúne testes independentes feitos pela Frandroid, publicada em 5 de dezembro de 2026.

Nos testes da Frandroid, o Qwen4-35B-A3B fez 82,9 pontos em 100 na pontuação geral, contra 71 do Qwen3.6, a versão anterior da mesma família. O modelo tem licença Apache 2.0, que é permissiva. Mesmo com o avanço, os modelos GPT-6.2 e Claude Opus 5.5, citados na matéria, continuam na frente nos testes de nuvem.

Fonte: <https://wccftech.com/alibabas-free-qwen4-ai-closes-in-on-leading-local-llms-with-just-24-gb-of-vram-but-gpt-6-2-and-claude-opus-5-5-remain-ahead/>

## Por que isso importa

Quem usa IA para programar ou trabalhar com texto costuma depender de um serviço na nuvem. Esse serviço cobra assinatura e exige conexão com o servidor de outra empresa. Um modelo local roda no seu computador, então ele tira do caminho essas duas dependências: a mensalidade recorrente e a conexão obrigatória. A matéria destaca justamente esse ponto ao falar do Qwen4: ele pode lidar com cargas pesadas sem assinatura recorrente e sem conexão obrigatória com a nuvem.

A diferença entre modelos locais e modelos da nuvem vem diminuindo. Isso não quer dizer que eles se igualaram. O ganho aparece em quem precisa de privacidade, de custo previsível ou de um assistente que funcione sem internet, desde que a máquina aguente o modelo.

Fonte: <https://wccftech.com/alibabas-free-qwen4-ai-closes-in-on-leading-local-llms-with-just-24-gb-of-vram-but-gpt-6-2-and-claude-opus-5-5-remain-ahead/>

## Como um modelo de 35 bilhões roda com cerca de 3 bilhões ativos

Parâmetros são os números internos onde um modelo guarda o que aprendeu no treinamento. Quanto mais parâmetros, maior o modelo, em geral. O Qwen4-35B-A3B usa uma arquitetura chamada Mixture-of-Experts (MoE), ou mistura de especialistas. Nela, o modelo é dividido em partes especializadas, e apenas algumas delas são acionadas para cada pedaço de texto que ele processa.

O nome do modelo resume o desenho. São 35 bilhões de parâmetros centrais, mas só cerca de 3 bilhões são ativados por token. Com os componentes extras de embedding e de Multi-Token Prediction, o total chega a aproximadamente 57 bilhões de parâmetros. Isso significa que o modelo faz menos trabalho por passo do que o seu tamanho total sugere.

Essa economia vale para o trabalho por passo, não para o armazenamento. Todos os parâmetros precisam estar disponíveis, por isso os pesos não comprimidos passam de 110 GB. É por isso que a quantização, que será explicada adiante, é necessária para rodar o modelo em hardware de consumo.

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## Licença Apache 2.0: o que ela permite

O Qwen4-35B-A3B é distribuído sob a licença Apache 2.0, descrita na matéria como permissiva. Em termos gerais, uma licença permissiva deixa usar, modificar e redistribuir o modelo, com regras definidas no próprio texto da licença, como a manutenção dos avisos de autoria.

Para o leitor, o ponto prático é este: a licença define o que você pode fazer com o modelo, inclusive em projetos. Antes de usar o modelo em um produto ou em um trabalho para cliente, leia o texto completo da Apache 2.0 e a página do modelo no repositório oficial.

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## Rodar com 24 GB de VRAM: o que a placa precisa

VRAM é a memória da placa de vídeo. Ela guarda o modelo enquanto ele responde. Para o Qwen4-35B-A3B, a matéria indica placas com 24 GB de VRAM, como a NVIDIA GeForce RTX 3090, a RTX 4090 e a AMD Radeon RX 7900 XTX, como ponto de partida viável com as configurações adequadas.

Para caber nessa memória, o modelo usa quantização, que reduz a precisão dos números internos para ocupar menos espaço. A matéria menciona as variantes quantizadas no formato GGUF, publicadas pela Unsloth, que podem ser executadas por motores de inferência compatíveis, como o llama.cpp.

Há um limite. Com contexto longo, a placa de 24 GB pode não ser suficiente, e o modelo pode precisar de memória adicional ou de descarregamento de dados para o SSD. A matéria cita essa possibilidade, com o embedding offloading baseado em SSD, que ajuda a rodar o modelo em hardware de consumo.

Fonte: <https://wccftech.com/alibabas-free-qwen4-ai-closes-in-on-leading-local-llms-with-just-24-gb-of-vram-but-gpt-6-2-and-claude-opus-5-5-remain-ahead/>

## Contexto de 1 milhão de tokens

Um token é um pedaço de texto, que pode ser uma palavra inteira, parte dela ou um sinal de pontuação. Contexto é a quantidade de texto que o modelo consegue considerar de uma vez, na mesma resposta. O Qwen4-35B-A3B tem uma janela de contexto nativa de 1 milhão de tokens, o que permite trabalhar com documentos muito grandes sem cortá-los em partes.

Na prática, a janela grande muda o tipo de tarefa que você consegue delegar. Um relatório extenso, um conjunto de contratos ou uma base de código pode ser analisado de uma vez, em vez de ser fatiado. O custo está na memória, como já visto: quanto maior o contexto usado, maior a exigência da máquina.

Fonte: <https://huggingface.co/Qwen/Qwen4-35B-A3B>

## Texto, imagem e vídeo no mesmo modelo

O Qwen4-35B-A3B é um modelo multimodal. Isso quer dizer que ele pode processar texto, imagens e vídeo, e não apenas texto. Para o usuário, o modelo pode receber uma captura de tela, um gráfico ou um trecho de vídeo junto com a pergunta.

A matéria cita a capacidade multimodal como parte do salto de geração em relação ao Qwen3.6. Ao testar, verifique se o tipo de arquivo que você usa é aceito pela ferramenta que roda o modelo, porque a capacidade do modelo e o suporte do programa nem sempre coincidem.

Fonte: <https://wccftech.com/alibabas-free-qwen4-ai-closes-in-on-leading-local-llms-with-just-24-gb-of-vram-but-gpt-6-2-and-claude-opus-5-5-remain-ahead/>

## Velocidade com Multi-Token Prediction

Multi-Token Prediction (MTP) é um componente do modelo que prevê mais de um token por vez. Ao ativá-lo, a geração de texto ganha velocidade. Nos testes da Frandroid, a taxa de geração subiu de 57,8 para 67,3 tokens por segundo, um ganho de 16,4%, e o consumo de energia por token gerado caiu cerca de 31%.

Com MTP de dois tokens, a matéria registra ganho de até 35% na geração em cargas de contexto longo, também com redução de cerca de 31% no consumo de energia por token. Os dois números valem para os cenários descritos: o primeiro é a comparação com e sem MTP, e o segundo é o ganho máximo em contexto longo. Não some um ao outro.

Fonte: <https://wccftech.com/alibabas-free-qwen4-ai-closes-in-on-leading-local-llms-with-just-24-gb-of-vram-but-gpt-6-2-and-claude-opus-5-5-remain-ahead/>

## Onde o modelo ainda perde

Nos testes citados pela matéria, GPT-6.2 Sol, GPT-6.2 Astra e Claude Opus 5.5 ficaram perto de 99,8 pontos em 100 na comparação de modelos de nuvem. Em quatro benchmarks compartilhados, o Qwen4 fez 83,2. A diferença é real, e ela define quais tarefas valem a pena deixar com o modelo local.

Há também um ponto fraco específico: o raciocínio matemático. A matéria diz que essa área ainda precisa de melhorias. Se o seu trabalho depende de cálculos ou de demonstrações, confira os resultados antes de confiar neles.

Fonte: <https://wccftech.com/alibabas-free-qwen4-ai-closes-in-on-leading-local-llms-with-just-24-gb-of-vram-but-gpt-6-2-and-claude-opus-5-5-remain-ahead/>

## Os números

- 82,9 de 100: pontuação geral do Qwen4-35B-A3B em teste independente da Frandroid. Ela é uma nota de avaliação geral, não uma medida de desempenho na sua tarefa. O teste rodou em sistema MSI com NVIDIA RTX Spark e 128 GB de memória unificada.
- 71 de 100: pontuação do Qwen3.6, na mesma prova. Compare as duas notas apenas dentro desse teste.
- Cerca de 1,2 ponto: distância do Qwen4-35B-A3B para o Qwen3.8 Flash Next 180B, modelo maior citado na matéria. O Qwen4 consome cerca de 62% menos memória de GPU que esse modelo, segundo os testes da Frandroid.
- 35 bilhões de parâmetros centrais, cerca de 3 bilhões ativos por token e cerca de 57 bilhões no total. O número ativo mostra o trabalho por passo; o total mostra o que precisa estar armazenado.
- Mais de 110 GB: tamanho dos pesos não comprimidos. É o motivo da quantização.
- 1 milhão de tokens: janela de contexto nativa. Não significa que a sua máquina aguenta esse tamanho na prática.
- 110.000 tokens analisados em cerca de 60 segundos: resultado de análise de documento longo nos testes da Frandroid. O tempo depende do hardware e da configuração usada.
- 1.921 tokens por segundo na ingestão de um documento de 110.000 tokens, mais que o dobro da velocidade do Qwen3.8 Flash Next 180B segundo a matéria. Ingestão é a leitura do texto, não a geração da resposta.
- 57,8 para 67,3 tokens por segundo com MTP: ganho de 16,4% na geração de texto nos testes da Frandroid.
- Cerca de 31%: redução do consumo de energia por token gerado, com e sem MTP.
- Até 35%: ganho máximo de geração com MTP de dois tokens em cargas de contexto longo.
- 99,8 de 100: nota de GPT-6.2 Sol, GPT-6.2 Astra e Claude Opus 5.5 na comparação de modelos de nuvem. Não é a mesma prova dos 83,2 do Qwen4.

Fonte: <https://wccftech.com/alibabas-free-qwen4-ai-closes-in-on-leading-local-llms-with-just-24-gb-of-vram-but-gpt-6-2-and-claude-opus-5-5-remain-ahead/>

## O que muda para você

Exemplo: imagine que você precisa analisar um documento longo, de tamanho próximo ao usado no teste da Frandroid, com 110.000 tokens. Se você tem uma placa de 24 GB e a tarefa cabe na configuração que você consegue rodar, o modelo roda na sua máquina, sem enviar o documento para a nuvem e sem pagar uma mensalidade por esse uso.

Agora imagine a mesma tarefa com um documento ainda maior, ou com vários documentos de uma vez. Aí a placa pode não bastar, e a solução passa por mais memória ou por descarregamento para o SSD, com perda de velocidade que você precisa medir na sua máquina. A troca faz mais sentido quando a sua rotina cabe no que o modelo local aguenta.

## O que fazer hoje

1. Confira a sua placa de vídeo. Veja se ela tem 24 GB de VRAM, como as citadas na matéria: RTX 3090, RTX 4090 ou RX 7900 XTX. Resultado esperado: você sabe se está no ponto de partida descrito.
2. Abra o repositório oficial em https://huggingface.co/Qwen/Qwen4-35B-A3B e leia a descrição e a licença. Resultado esperado: você confirma a licença Apache 2.0, os 35 bilhões de parâmetros centrais e o contexto de 1 milhão de tokens.
3. Baixe uma variante quantizada GGUF publicada pela Unsloth, como indica a matéria. Resultado esperado: o arquivo do modelo fica guardado no seu computador, pronto para ser carregado.
4. Rode o modelo com um motor compatível, como o llama.cpp, usando configurações adequadas para a sua placa. Resultado esperado: o modelo carrega e responde a uma pergunta simples no seu computador.
5. Teste uma tarefa sua, de contexto curto, e depois uma de contexto longo. Resultado esperado: você vê se a velocidade e a memória aguentam o seu uso real.

Fonte: <https://wccftech.com/alibabas-free-qwen4-ai-closes-in-on-leading-local-llms-with-just-24-gb-of-vram-but-gpt-6-2-and-claude-opus-5-5-remain-ahead/>

## O que conferir

- O teste de 82,9 pontos foi feito em sistema com 128 GB de memória unificada, não em uma placa de 24 GB. Não transfira esse resultado para a sua máquina sem testar.
- Os números de velocidade e de memória vêm de testes específicos. O desempenho muda conforme o hardware, a configuração e o tamanho do contexto.
- Contexto longo pode exigir memória extra ou descarregamento para o SSD. Antes de confiar em um documento grande, teste com um arquivo parecido.
- A licença Apache 2.0 define o que você pode fazer com o modelo. Leia o texto completo antes de usar o modelo em produto ou em trabalho de cliente.
- Os modelos da nuvem citados ainda têm nota maior nos testes. Para tarefas em que o erro custa caro, mantenha a verificação humana.
- Raciocínio matemático ainda é ponto fraco. Confira qualquer cálculo que o modelo entregar.
- Nota de benchmark não é a sua tarefa. Use uma tarefa real sua para decidir.

## Glossário

- Parâmetro: número interno onde o modelo guarda o que aprendeu no treinamento.
- Token: pedaço de texto, que pode ser uma palavra, parte de uma palavra ou um sinal de pontuação.
- Contexto: quantidade de texto que o modelo considera de uma vez na mesma resposta.
- Mixture-of-Experts (MoE): arquitetura em que o modelo é dividido em partes especializadas e só algumas são acionadas a cada pedaço de texto.
- VRAM: memória da placa de vídeo, onde o modelo fica enquanto responde.
- Quantização: redução da precisão dos números do modelo para ele ocupar menos memória.
- GGUF: formato de arquivo usado para distribuir modelos quantizados que rodam em motores como o llama.cpp.
- llama.cpp: motor de inferência que executa modelos no seu computador.
- Inferência: o ato de o modelo gerar uma resposta a partir da sua pergunta.
- Multi-Token Prediction (MTP): componente que prevê mais de um token por vez, para gerar texto mais rápido.
- Descarregamento para SSD (offloading): uso do disco do computador para guardar parte dos dados que não cabem na memória da placa.
- Modelo de pesos abertos (open-weight): modelo cujos pesos podem ser baixados e executados localmente, conforme a licença.
- Apache 2.0: licença de software permissiva, que define o que pode ser feito com o modelo.
- Benchmark: prova padronizada usada para comparar modelos.
- Memória unificada: memória compartilhada entre processador e placa de vídeo, como no sistema usado no teste da Frandroid.

## Para onde ir depois

Leia a página oficial do modelo em https://huggingface.co/Qwen/Qwen4-35B-A3B para conferir a descrição e a licença. Depois, veja o blog de lançamento em https://huggingface.co/blog/qwen4 para o contexto oficial.

Escolha uma tarefa sua e rode no Qwen4-35B-A3B, com contexto curto e com contexto longo. Anote a velocidade, o uso de memória e a qualidade da resposta. Depois compare esse resultado com a assinatura que você paga hoje, com o custo e com a necessidade de conexão.

## Além do vídeo

- Comparação com o Inkling 2 Mini, que a matéria cita como modelo próximo ao Qwen4 nos testes.
- Detalhe dos dois modelos Qwen3.8 Flash Next 180B e os números de cada prova usada pela Frandroid.
- Desempenho de GPT-6.2 Sol e GPT-6.2 Astra em separado, com as provas de cada um.
- Qualificação de que a matéria pode ter limitações de medição, descritas apenas pelo próprio texto original.
- Ganho de MTP com dois tokens comparado ao MTP padrão, quando a matéria fala do recorte de contexto longo.
