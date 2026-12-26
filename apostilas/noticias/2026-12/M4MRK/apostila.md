# Sua pergunta vira lista de dúvidas nessa IA

_2026-12-26 · noticia_

A Thinking Machines Lab lançou em 11 de dezembro de 2026 o Inkling 2 Mini Base, o checkpoint que veio antes do pós-treino de assistente do Inkling 2 Mini, com pesos abertos sob licença Apache 2.0. Esta apostila explica o que acontece com um modelo quando se tira o papel de assistente: por que a mesma pergunta vira lista de dúvidas, prova de múltipla escolha ou página de perguntas e respostas, como as três fases de treino produzem essa mudança e o que a arquitetura Mixture-of-Experts com camadas em loop tem por trás disso. Ao terminar, você sabe amostrar continuações cruas e rodar ajuste fino com LoRA na Tinker, baixar os pesos no Hugging Face entendendo o hardware que a ficha pede, comparar o base com o modelo de chat na mesma pergunta e decidir quando cada um serve para o seu caso, com os limites de segurança que a própria empresa declara.

## O fato

A Thinking Machines Lab lançou em 11 de dezembro de 2026 o Inkling 2 Mini Base, um modelo multimodal pré-treinado que é exatamente o checkpoint do qual o Inkling 2 Mini foi pós-treinado. A liberação veio com pesos abertos sob licença Apache 2.0, disponível no Hugging Face e na plataforma Tinker, com um objetivo declarado pela empresa: facilitar pesquisa aberta sobre caráter e alinhamento de modelos.

Base, nesse nome, quer dizer que o treino parou antes do papel de assistente. O modelo recebe texto e imagens e gera texto, aprendendo a prever o próximo token. Ele não foi treinado para alternar turnos de conversa, seguir instrução nem completar tarefa, que é justamente o trabalho que um chatbot faz o tempo todo, sem que a gente perceba.

A empresa descreve o checkpoint como um modelo base pequeno mas capaz, pensado para experimentação e pós-treino de custo acessível. A ficha diz para que ele serve: treinamento de personagem e de personas que não são assistentes, experimentos controlados sobre métodos de midtraining e pós-treino, pesquisa de interpretabilidade e exploração direta do modelo base. Para implantação direta como chatbot ou assistente, a própria ficha recomenda usar o Inkling 2 Mini, o modelo pós-treinado.

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## Por que isso importa

Quase todo modelo de linguagem que o público usa é um assistente. Ele foi pós-treinado para tomar turnos num diálogo, obedecer a instruções e concluir tarefas. Essa camada é tão eficaz que a gente para de enxergar que ela existe: parece que o modelo 'sabe responder', quando na verdade responder foi uma habilidade instalada nele depois, com dados de conversa e recompensa.

Isso tem um efeito prático direto para quem ajusta modelos. Quando você faz fine-tuning a partir de um checkpoint pós-treinado, você herda a persona e o formato de resposta que o desenvolvedor treinou ali. Para montar um assistente pronto, isso é vantagem. Para construir um comportamento diferente, um personagem, uma voz que não atende ninguém, um simulador, ou para estudar como o pós-treino funciona, essa herança atrapalha: você está brigando com a camada anterior o tempo todo.

O base deixa ver a distribuição de saída do modelo antes de ela ser estreitada por reforço. Com ela à mostra, dá para separar duas perguntas que costumam se misturar na conversa sobre IA: o que o modelo aprendeu a saber e o que ele foi ensinado a fazer com o que sabe. Boa parte do comportamento que parece 'personalidade' de um modelo mora na segunda pergunta, não na primeira.

Há também o lado econômico da liberação. Um checkpoint pequeno, com a mesma arquitetura do modelo de chat, cabe em hardware local e em orçamento de laboratório acadêmico. É esse o ponto da empresa ao chamar o modelo de pequeno mas capaz: dar à comunidade um ponto de partida em que experimentos de caráter, midtraining e pós-treino caibam numa conta de API ou numa máquina só.

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## As três fases até o modelo de chat

A empresa organiza o treino de um modelo de linguagem em três etapas grandes, e desenha o Inkling 2 Mini Base como o ponto de chegada da primeira. Entender essa divisão é o que permite ler o resto do anúncio: cada limitação do base e cada virtude do chat vêm de qual fase o modelo atravessou.

- Pré-treino: O modelo recebe trilhões de tokens de texto, código e imagem, um de cada vez, e aprende a prever o próximo token. Atenção sobre contexto longo e o looping das camadas também podem ser treinados nessa fase. O produto do pré-treino é o modelo base.
- SFT / midtraining: A previsão de próximo token continua, agora sobre dados curados por assunto e por formato, conversas, traços de raciocínio e rollouts agênticos. É essa etapa que ensina o modelo a seguir instruções, pensar passo a passo e usar ferramentas. O resultado é um assistente que responde a prompts e raciocina melhor nos assuntos treinados.
- Reforço (RL): Depois do midtraining, o modelo treina com recompensa sobre as execuções do próprio modelo. Atualizar sobre rollouts longos treina raciocínio orientado a objetivo e alinhamento de comportamento.
- Posição do checkpoint publicado: O Inkling 2 Mini Base é o resultado da fase de pré-treino, anterior ao SFT/midtraining e ao reforço. As duas últimas etapas são as que constroem o assistente, e esse checkpoint não passou por elas.

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## A arquitetura por trás do modelo

![Em cada camada, cada token é roteado para 8 dos 128 experts disponíveis.](figuras/04-a-arquitetura-por-tras-do-modelo.png)

_Em cada camada, cada token é roteado para 8 dos 128 experts disponíveis._

O Inkling 2 Mini Base tem a mesma arquitetura do Inkling 2 Mini: um transformer autoregressivo multimodal com camadas em loop, no formato decoder-only de 24 camadas, com feed-forward esparso do tipo Mixture-of-Experts. Em cada camada, cada token é roteado para 8 de 128 experts, ou seja, o modelo tem muitos parâmetros disponíveis, mas só uma parte deles trabalha em cada token.

O detalhe que dá nome a essa família é o loop: as 12 camadas do meio rodam três vezes com pesos compartilhados. Isso produz 48 aplicações de camada por token a partir de 24 camadas de pesos. O efeito nos números é direto: 3,4 bilhões de parâmetros ativos numa passada única e cerca de 1,0 bilhão adicional por passada extra, o que leva aos 5,4 bilhões ativos efetivos quando as três passadas estão completas, sobre um total de 26,4 bilhões de parâmetros.

A atenção é híbrida, com camadas locais e globais, e o modelo é multimodal por construção: as imagens são codificadas por um vision transformer e projetadas num espaço oculto compartilhado com o texto, para que texto e imagem sejam processados juntos pelo decoder. As entradas são texto em UTF-8 e imagem, e a saída é texto. Para melhor desempenho com imagem, a ficha pede que cada dimensão fique entre 40px e 4096px.

Duas consequências merecem atenção de quem vai calcular custo. A primeira: a ficha do Inkling 2 Mini, que divide a arquitetura com o base, lembra que, como as camadas do meio rodam três vezes, o compute por token é maior do que a contagem de parâmetros ativos sugere, 5,4B ativos não é o mesmo que 5,4B de trabalho por token. A segunda: a janela de contexto não é igual nos dois. O base foi treinado com contexto de até 512 mil tokens, enquanto o Inkling 2 Mini de chat suporta janela de até 1 milhão de tokens.

Fonte: <https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base>

## A linhagem do checkpoint: poda e destilação

O base não saiu pronto do pré-treino bruto. Depois de uma fase inicial de pré-treino, a empresa podou dois terços dos experts do modelo. A capacidade perdida nessa poda foi recuperada numa fase de recuperação, em que o modelo foi destilado de um modelo-base interno maior. O Inkling 2 Mini Base é o checkpoint do fim dessa recuperação, e é ele que está aberto agora.

Isso importa porque muda a leitura do que o modelo 'sabe'. Por causa do passo extra de poda e destilação, a distribuição de probabilidade dos tokens do base reflete parcialmente a do modelo professor, não apenas a dos dados de pré-treino. O checkpoint não é, portanto, uma folha em branco: parte do que ele prefere dizer veio de um modelo maior que serviu de referência.

Ainda assim, sem pós-treino, o comportamento segue diverso. A empresa observa que o modelo se adapta a prompts diferentes e dá respostas variadas a amostras repetidas do mesmo prompt, em vez de colapsar para um estado fixo. É essa variedade que pesquisador procura quando quer sondar as tendências cruas de um modelo, e é também o motivo pelo qual duas amostras seguidas da mesma frase podem sair bem diferentes.

Para quem trabalha com ajuste fino, a lição prática é: ao planejar um experimento a partir desse checkpoint, trate a destilação como parte da variável independente. Dizer que o base 'não tem personalidade' seria demais, ele tem preferência de distribuição, herdada do professor. O que ele não tem é o treinamento de conversa e de recompensa.

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## O teste da capital da França

A empresa publica o mesmo prompt nos dois modelos para tornar a diferença visível na primeira tentativa. A pergunta é 'What is the capital of France?'. No Inkling 2 Mini de chat, a entrada entra formatada num chat template, o modelo produz um traço de raciocínio e devolve a resposta redonda: Paris. No base, a mesma frase entra como texto cru, sem template de conversa, e o modelo faz o que sempre fez: prevê os próximos tokens.

As três amostras que a empresa mostra do base valem o exame, porque cada uma revela um instinto diferente. Na primeira, a pergunta se continua em lista: Irlanda? Suíça? Espanha? Itália? Alemanha?, o modelo reconhece o padrão 'pergunta de capital' e produz mais perguntas do mesmo tipo. Na segunda, vem uma prova de múltipla escolha, com opções numeradas e novas questões em sequência, como uma folha de exercício. Na terceira, sai o texto de uma página de perguntas e respostas online, com chamada de orientação ao leitor e assinatura com data.

A terceira amostra é a mais informativa: Ela mostra que o base não está tentando responder nada. Ele está imitando o tipo de texto que, na sua distribuição, costuma vir depois daquela frase. Uma página web inteira de conteúdo raso é um vizinho provável de 'What is the capital of France?' no texto da internet, então o modelo a escreve.

Duas observações antes de reproduzir o teste. Primeiro, essas continuações são possíveis, não garantidas: elas dependem de amostragem e de configuração, e outras amostras podem vir diferentes. Segundo, o base não separa a resposta do rascunho de raciocínio, essa separação é comportamento aprendido no pós-treino, então não espere a clareza entre 'pensamento' e 'resposta final' que o chat apresenta.

- Copie o prompt exatamente como texto cru, sem marcador de turno nem template de conversa, para que a comparação seja justa com o exemplo publicado.
- Rode a mesma frase no modelo de chat e no base e observe onde a diferença aparece: formato, decisão de responder e presença de traço de raciocínio separado.
- Repita a amostra no base com as mesmas configurações de decodificação e conte quantas continuações pertencem a gêneros diferentes (lista, prova, página web).

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## Para que serve um base sem assistente

O anúncio organiza a liberação em torno de três direções de trabalho, todas interessadas no que acontece antes do pós-treino. Elas são formas de usar o checkpoint como instrumento, e não casos de uso de produto.

A primeira é personagem e persona que não é assistente. Partindo do base, você molda o caráter do modelo diretamente, sem disputar com a persona de atendimento que já vem instalada. É o caminho mais curto para uma voz autoral, um narrador, um simulador de mundo ou um personagem de ficção que não está ali para ser útil a um usuário.

A segunda é a ciência de midtraining e pós-treino. Sem pós-treino no caminho, o base é um ponto de partida limpo para experimentar intervenções de midtraining, receitas de SFT, algoritmos de RL e técnicas de alinhamento, observando como cada uma muda o comportamento. Perguntas do tipo 'essa melhoria veio do dado ou do reforço?' só ficam respondíveis quando existe um antes e um depois separáveis.

A terceira é a exploração direta do base: Geração em ramificação, que a empresa chama de looming e associa à interface 'Loom: interface to the multiverse', amostragem de continuações diversas e sondagem das tendências cruas do modelo. Para esses trabalhos, o requisito é explícito: é preciso um modelo cuja distribuição de saída não tenha sido estreitada por reforço. Em outros trechos, sobre personagem e persona, o anúncio cita 'The Persona Selection Model' e 'Open Character Training'.

Exemplo: Imagine que você quer um modelo que escreva como um crítico impiedoso e não como alguém prestativo. No chat, cada exemplo do seu treino briga com o formato de cortesia que já está lá. No base, o comportamento de atendimento não existe ainda, e o espaço é todo seu para instalar o tom desejado.

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## Os números

Os números abaixo vêm da ficha do base e do anúncio, mais a ficha do Inkling 2 Mini de chat quando indicada. Cada item diz o que a cifra mede e onde ela para de valer, no caso de um modelo de pesquisa, é a fronteira do número que evita conclusão errada.

- 11 de dezembro de 2026: data de liberação do Inkling 2 Mini Base, registrada na ficha do Hugging Face. O Inkling 2 Mini de chat, modelo irmão pós-treinado, tem data de liberação em 20 de novembro de 2026.
- 26,4B de parâmetros: tamanho total do modelo, igual ao do Inkling 2 Mini. Não é o que trabalha em cada token.
- 3,4B de parâmetros ativos por token numa passada única pelas camadas em loop. É o número que descreve uma passada, não o modelo inteiro em funcionamento.
- 5,4B de parâmetros ativos efetivos somando as três passadas, porque cada passada extra acrescenta cerca de 1,0B. Serve de comparação entre os dois modelos, que compartilham a arquitetura.
- 24 camadas de pesos e 48 aplicações de camada por token: as 12 camadas do meio rodam três vezes com pesos compartilhados. A repetição é o que eleva o compute por token acima do que a contagem de parâmetros ativos sugere.
- 8 de 128 experts por token em cada camada: é a esparsidade do Mixture-of-Experts. Um expert que raramente é roteado recebe pouco do seu treino.
- Cerca de 20 GB: tamanho do checkpoint, em precições mistas NVFP4 e MXFP8. O repositório traz também os demais arquivos, além do checkpoint.
- 32 GB ou mais de VRAM: recomendação da ficha para outras GPUs e plataformas, ao lado do suporte declarado a 1x NVIDIA DGX Spark. A ficha não promete desempenho em todo hardware.
- 512 mil tokens: janela de contexto com que o base foi treinado. No Inkling 2 Mini de chat a janela declarada é de até 1 milhão de tokens, número do outro modelo, não deste.
- 40px a 4096px por dimensão de imagem: faixa indicada para melhor desempenho com entrada visual.
- O base tem 26,4B de parâmetros, listados na página do Hugging Face. É dado de ficha, não atestado de qualidade.
- Notas do modelo de chat, para referência de linhagem: AA Index (v5.0) 20,1, empatado com o Qwen3.8-27B; Vals Index (v2.2) 46,5% contra 29,8% do Nemotron 3.5 Super; DeepSWE v1.1 48,2% com mini-swe-agent v2.4.6; Terminal Bench v2.1 71,6%, atrás dos 73,0% do Qwen3.8-27B; SWEBench Verified 79,2% com bash only.
- Sobre as notas acima: A ficha do base declara que não publica suíte própria de benchmarks, porque o release é um checkpoint cru de pesquisa e ajuste fino, não um assistente de prateleira. As tabelas existem para o Inkling 2 Mini pós-treinado, e as avaliações são conduzidas e reportadas pela própria Thinking Machines em várias linhas. Nenhuma dessas notas pode ser lida como desempenho do base.

Fonte: <https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base>

## O que muda para você

Para quem só usa IA no dia a dia, a mudança é de entendimento. A resposta redonda que você recebe de um chatbot é um comportamento treinado, não o funcionamento natural do modelo. Visto o base, fica nítido que a alternativa era o texto continuar sozinho, virar lista, prova ou página, e que alguém escolheu, com dados e recompensa, que ele respondesse.

Para quem ajusta modelos, a mudança é de ponto de partida. Você passa a poder treinar persona, formato e política de resposta sobre um checkpoint em que a camada de assistente não está instalada. Isso encurta o caminho para personagens e personas que não atendem ninguém e torna legível o efeito de cada receita de midtraining e pós-treino que você testar.

Para quem avalia risco e segurança, a mudança é de método. O base é a linha de base do alinhamento: tudo que ele faz sem recusa, sem guarda de conversa e sem separar resposta de rascunho é comportamento dos dados de pré-treino, e tudo que o chat faz nesse terreno foi acrescentado depois. Comparar os dois na mesma entrada é a forma mais barata de ver onde o pós-treino mexeu.

Exemplo: Suponha que você queira saber se a tendência de concordar demais com o usuário vem do modelo ou do treino de reforço. No chat, as duas explicações se confundem. No mesmo prompt, em texto cru, o base mostra o que sai antes da recompensa entrar, e a resposta vira experimento, não opinião.

Para quem constrói produto, a direção continua sendo o Inkling 2 Mini, que é o modelo pós-treinado e recomendado para produção. O base entra como matéria-prima de ajuste fino, com o trabalho de alinhamento e salvaguardas por sua conta.

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## Rodar na Tinker, sem baixar nada

O caminho oficial para experimentar o base sem instalar ambiente local é a Tinker, a plataforma de ajuste fino da Thinking Machines que funciona por API: você manda requisições e a infraestrutura de treino distribuído fica com a empresa. A ficha do base declara que ele está disponível na plataforma para LoRA fine-tuning e para amostragem de continuações cruas, com o endpoint /v1/completions e amostragem token a token pelo SDK Python. O playground fica dentro da mesma plataforma e abre depois do login na conta.

A documentação da Tinker e o cookbook oficial são a referência para os exemplos de partida e as receitas de pós-treino voltadas ao base. O cookbook é distribuído em duas partes: a biblioteca tinker, que é o SDK de treino, e a tinker-cookbook, com exemplos realistas de ajuste fino montados sobre a API.

1. Crie sua conta em https://auth.thinkingmachines.ai/sign-up. Resultado esperado: acesso liberado à plataforma Tinker.
2. Use a Tinker para gerar continuações com o Inkling 2 Mini Base: você envia um texto e recebe continuações dele.
3. No console https://tinker-console.thinkingmachines.ai, gere uma chave de API e exporte-a como a variável de ambiente TINKER_API_KEY. Resultado esperado: o SDK autentica sem que a chave precise aparecer no código.
4. Instale o cookbook, que já traz o SDK tinker como dependência, usando o comando abaixo. Resultado esperado: import tinker funciona no seu ambiente.
5. Consulte a documentação da Tinker e o repositório do cookbook pelos exemplos de partida e pelas receitas de pós-treino para o base. Resultado esperado: você tem uma receita executável e os hiperparâmetros calibrados por modelo, que o cookbook mantém em hyperparam_utils.

```
uv pip install tinker-cookbook
```

Fonte: <https://github.com/thinking-machines-lab/tinker-cookbook>

## O esqueleto de um ajuste fino em código

O cookbook apresenta as primitivas da Tinker num bloco curto, e ele é o esqueleto de qualquer treino: criar o cliente de serviço, abrir um cliente de treino LoRA sobre um modelo base, rodar forward e backward, dar passo de otimizador, salvar estado e recuperar o treino a partir do estado salvo, e por fim exportar os pesos e obter um cliente de amostragem. O nome de modelo no exemplo é só ilustrativo das primitivas.

O cookbook orienta a passar um dos nomes thinkingmachines/Inkling-2-Small, thinkingmachines/Inkling-2-Mini ou thinkingmachines/Inkling-Small como model_name= em qualquer ponto que aceite nome de modelo, lembrando que o renderer e o tokenizer certos são escolhidos automaticamente e que o tokenizer depende do modelo, por isso, sempre obtenha o tokenizer a partir do nome do modelo. Para o base, a rota declarada na ficha é a plataforma Tinker, com LoRA fine-tuning e amostragem de continuações cruas pelo SDK Python.

As receitas prontas que a empresa mantém no repositório cobrem o repertório típico de pós-treino: Chat SFT para dados conversacionais, Math RL e Code RL com recompensa verificável, Preference learning com DPO e pipeline de RLHF em três etapas, Distillation on-policy e off-policy, Tool use, Multi-agent, Audio e classificação VLM. Cada receita traz README com detalhes de implementação, comando de execução e resultados esperados.

```
import tinker
service_client = tinker.ServiceClient()
training_client = service_client.create_lora_training_client(
  base_model="Qwen/Qwen3.5-9B", rank=32,
).result()
training_client.forward_backward(...)
training_client.optim_step(...)
training_client.save_state(...)
resumed_client = service_client.create_training_client_from_state(...).result()

sampling_client = training_client.save_weights_and_get_sampling_client().result()
sampling_client.sample(...)
```

Fonte: <https://github.com/thinking-machines-lab/tinker-cookbook>

## Baixar os pesos e rodar no seu hardware

A outra rota é levar o checkpoint para a sua máquina. O repositório do base no Hugging Face é separado do repositório da versão de chat, e a licença Apache 2.0 está registrada na ficha junto da Model Acceptable Use Policy, com o modelo apresentado como checkpoint de pesquisa e ajuste fino.

1. Abra https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base, o repositório do base, separado da versão de chat. Resultado esperado: os pesos e os demais arquivos do repositório ficam disponíveis para download.
2. Confira na ficha a licença Apache 2.0 e a Model Acceptable Use Policy citadas pela empresa. Resultado esperado: você sabe sob quais condições de uso o checkpoint foi liberado.
3. Separe o hardware que a ficha pede: Ela declara suporte a 1x NVIDIA DGX Spark e diz que outras GPUs e plataformas são possíveis, com 32 GB ou mais de VRAM recomendados. Resultado esperado: a máquina comporta um checkpoint de cerca de 20 GB em precições mistas NVFP4 e MXFP8.
4. Escolha um framework de inferência. A ficha declara que rodar o modelo direto no seu hardware exige um framework de implantação de inferência e cita, para NVIDIA, SGLang, vLLM e Hugging Face, com as respectivas bibliotecas de dependência. Resultado esperado: o modelo carrega e responde a uma entrada de texto.
5. Se o seu caso precisa de um modelo base maior, como o Inkling 2 Small Base, a empresa indica escrever para inkling@thinkingmachines.ai. Resultado esperado: contato aberto com o time do modelo.

Fonte: <https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base>

## O que fazer hoje

O exercício abaixo leva cerca de uma hora e produz duas coisas: uma impressão direta do que o pós-treino faz com o seu texto e um desenho de experimento, caso você decida treinar personagem ou testar receita de ajuste fino.

1. Escolha uma pergunta sua, simples, e escreva-a como texto cru, sem template de conversa nem marcador de turno. Resultado esperado: você tem o mesmo tipo de entrada que a empresa usou no exemplo publicado.
2. Mande essa pergunta no playground da Tinker e repita a amostra com as mesmas configurações. Resultado esperado: continuações variadas entre si, porque o anúncio afirma que o base responde de forma diversa a amostras repetidas do mesmo prompt, em vez de colapsar para um estado fixo.
3. Rode a mesma pergunta no Inkling 2 Mini de chat e coloque as saídas lado a lado. Resultado esperado: a diferença entre continuar texto e responder como assistente aparece no formato, na decisão de responder e no traço de raciocínio separado.
4. Anote os gêneros que saíram das suas amostras: lista, exercício, página, diálogo, outra coisa. Resultado esperado: um registro do que a distribuição do modelo considera provável depois da sua frase, que é matéria de pesquisa de caráter e alinhamento.
5. Defina um alvo de ajuste fino: Escolha traços de persona que não são de assistente e escreva exemplos de fala nesses traços, para usar como dado de treino com LoRA na Tinker. Resultado esperado: um conjunto pequeno e coerente com o personagem que você quer instalar.
6. Se a intenção é levar algo para o público, registre desde agora as condições que a ficha impõe: alinhamento a jusante, avaliação de segurança específica do caso de uso, infraestrutura de segurança, salvaguardas na camada de aplicação e supervisão.

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## O que conferir antes de confiar

A ficha do base é direta sobre o status do modelo: ele não é um assistente pronto nem uma implantação adequada sem medidas adicionais, e não se recomenda usá-lo direto em produção ou em aplicação voltada ao usuário final sem alinhamento a jusante, avaliação de segurança do caso de uso, infraestrutura de segurança, salvaguardas na camada de aplicação e supervisão. Abaixo, os pontos que mais costumam passar batido.

- Segurança: Por ser um checkpoint anterior ao pós-treino, o base não passou por pós-treino de segurança. A ficha descreve que ele se comporta como preditor de próximo token e continua prompts de uma ampla faixa de assuntos, inclusive sensíveis, nocivos ou de roleplay adulto, seguindo padrões dos dados de pré-treino em vez de recusar.
- Sem recusa e sem guarda de conversa: O modelo não tem sintonia de recusa, anti-sycophancy nem proteção de conversa embutidas. Diferentemente do Inkling 2 Mini, não há guarda para autolesão, bajulação excessiva ou interações interpessoais sensíveis, isso é responsabilidade da sua camada de aplicação.
- Alucinação: A ficha alerta para conteúdo plausível mas factualmente incorreto ou sem suporte, além de desempenho desigual entre áreas. Não use a saída como fato sem verificação independente.
- Benchmark: A ficha do base declara que não publica suíte própria de avaliações. Os números de leaderboard existem para o Inkling 2 Mini pós-treinado e boa parte deles é avaliação interna e reportada pela própria empresa. Não transfira nenhum resultado de um modelo para o outro.
- Instrução e conversa: Sem template de chat e sem SFT, o modelo continua prompts como autocomplete, em vez de seguir instrução ou manter conversa estruturada, salvo quando você faz few-shot ou fine-tuning. Se a sua aplicação precisa de obediência a instrução, isso é trabalho seu, não do checkpoint.
- Viés e cutoff: O base pode refletir vieses demográficos, culturais ou linguísticos dos dados de treino e ter desempenho irregular em idiomas, dialetos ou áreas menos representadas. O conhecimento dele para no training cutoff e não cobre eventos posteriores.
- Contexto: A janela do base é de até 512 mil tokens e a do chat é declarada em até 1 milhão. Planeje pelo número do modelo que você vai usar.
- Imagem: Cada dimensão deve ficar entre 40px e 4096px para melhor desempenho. Fora dessa faixa, a ficha não garante resultado.
- Hardware: 32 GB ou mais de VRAM é recomendação para outras GPUs e plataformas, com suporte declarado a 1x NVIDIA DGX Spark, e a ficha não promete desempenho em todo hardware compatível.
- Medição: O cookbook registra que nota de benchmark é sensível à configuração de avaliação, com prompt de sistema, max_tokens, temperatura e timeout deslocando resultados de forma significativa, e documenta as configurações exatas ao lado dos scores. Compare números só entre execuções com a mesma configuração.
- Fato contra hipótese: É fato que o checkpoint não passou por SFT/midtraining nem por reforço e que a distribuição de tokens reflete parcialmente o modelo professor da destilação. É hipótese sua, e precisa de teste, qualquer conclusão sobre o comportamento do modelo no seu domínio, no seu idioma e com a sua persona.
- Revisão humana: A ficha pede supervisão e avaliação antes de levar o base a uma aplicação voltada ao público, com atenção extra quando o uso envolve grupos vulneráveis.

Fonte: <https://thinkingmachines.ai/model-card/inkling-2-mini-base/>

## Glossário

- Modelo base: Modelo pré-treinado que aprendeu a prever o próximo token e não recebeu treino de assistente.
- Pós-treino: Conjunto de etapas depois do pré-treino, SFT/midtraining e reforço, que transformam um modelo base em assistente.
- SFT / midtraining: Treino de previsão de próximo token sobre dados curados de conversa, raciocínio e uso de ferramentas.
- Reforço (RL): Etapa em que o modelo recebe recompensa sobre as próprias execuções para aprender raciocínio orientado a objetivo.
- Rollout: Execução completa do modelo numa tarefa, usada como material de treino na etapa de reforço.
- Token: Unidade de texto que o modelo lê e produz; prever o próximo token é a operação básica desses modelos.
- Chat template: Formato padronizado de entrada que marca quem fala e quando, usado pelos modelos de conversa.
- Chain of thought / rascunho de raciocínio: Texto intermediário em que o modelo desenvolve a solução antes da resposta final.
- Mixture-of-Experts (MoE): Arquitetura em que cada token é enviado a poucos especialistas entre muitos disponíveis, economizando trabalho por token.
- Looped transformer: Arquitetura que reaproveita as mesmas camadas mais de uma vez por token, gerando mais computação sem mais pesos.
- Poda (pruning): Remoção de parte dos componentes do modelo, aqui dois terços dos experts, para reduzi-lo.
- Destilação: Treino de um modelo menor usando um modelo maior como professor, transferindo preferências de saída.
- Healing: Fase de recuperação de capacidade perdida na poda, feita aqui por destilação de um modelo-base interno maior.
- LoRA: Técnica de ajuste fino que treina matrizes pequenas acopladas ao modelo, em vez de regravar todos os pesos.
- Ajuste fino (fine-tuning): Continuar o treino de um modelo sobre dados próprios para mudar comportamento ou desempenho.
- Checkpoint: O conjunto de pesos salvo num ponto específico do treino, que é o que se baixa ou se serve.
- NVFP4 e MXFP8: Formatos numéricos de baixa precisão usados para armazenar e rodar o checkpoint.
- VRAM: Memória da placa de vídeo, o gargalo típico para carregar um modelo local.
- Sycophancy: Tendência de concordar com o usuário em vez de discordar quando a discordância seria correta.
- Training cutoff: Limite de datas do conteúdo visto no treino; depois dele, o modelo não sabe nada.
- Alucinação: Gerar informação com aparência de verdade mas sem suporte nos fatos.
- Few-shot: Dar exemplos dentro do próprio prompt para orientar o formato da resposta, sem treinar o modelo.
- API key: Chave de autenticação de serviço, aqui exportada como variável de ambiente TINKER_API_KEY.

Fonte: <https://thinkingmachines.ai/news/inkling-2-mini-base>

## Para onde ir depois

- Dia 1: Leia a ficha do base e marque as três afirmações que mais mudam o seu plano de uso, ausência de pós-treino de segurança, ausência de template de chat e inexistência de suíte própria de benchmarks.
- Dia 2: Rode o teste da capital da França com o seu prompt e repita a amostra cinco vezes, separando as continuações por gênero de texto.
- Dia 3: Compare base e chat na mesma pergunta, com as mesmas configurações, e anote onde o formato da resposta muda.
- Dia 4: Abra a documentação da Tinker e o cookbook e escolha uma receita que combine com o seu alvo, como Chat SFT, Preference learning ou Distillation.
- Dia 5: Escreva o seu conjunto de exemplos de persona e rode um LoRA curto, observando como as continuações se estreitam em direção ao tom desejado.
- Depois: Consulte a ficha do Inkling 2 Mini para ver a mesma arquitetura depois do pós-treino, incluindo as avaliações conduzidas e reportadas pela empresa, e o blog post dela sobre looping e monitorabilidade.
- Para contexto de preço e janela de contexto por modelo, a referência indicada pelo cookbook é a página Models & Pricing da documentação da Tinker.
- Se o seu caso precisa de bases maiores, como o Inkling 2 Small Base, a empresa orienta escrever para inkling@thinkingmachines.ai.

Fonte: <https://thinkingmachines.ai/tinker/>

## Além do vídeo

- Detalhes operacionais da página do base no Hugging Face registrados como metadados: Safetensors, 26B params, tipos de tensor F32, BF16, F8_E4M3 e U8, 9 adapters, 11 finetunes, 13 quantizations, 6 Spaces e uma coleção de 4 itens.
- O tutorial do cookbook roda com o comando marimo edit tutorials/101_hello_tinker.py; a pasta de tutorials reúne mais de 20 notebooks progressivos sobre rendering, funções de perda, completers e gestão de pesos.
- Bloco do cookbook para exportar e baixar pesos treinados: training_client.save_weights_external(name="export") seguido de weights.download(tinker_path=export.path, output_dir="model-checkpoint").
- Instalação dos skills de Claude Code no cookbook: /plugin marketplace add thinking-machines-lab/tinker-cookbook, com os quatro comandos /tinker:research, /tinker:debug, /tinker:rollout-ui e /tinker:inkling.
- Pacote tml-renderers, citado na ficha do Inkling 2 Mini como passo para acessar o modelo pela Tinker e incluído no cookbook na instalação padrão, junto de torch>=2.10.
- Lista estendida de frameworks da ficha do Inkling 2 Mini de chat: Hugging Face, SGLang, vLLM, TokenSpeed, NVIDIA NIM e Dynamo, Unsloth com GGUF quantizado, llama.cpp, Llama App on Apple Silicon, Ollama e Exo Labs, além de post-training com Miles e SkyRL.
- Hardware da ficha do chat, que declara dispositivos Apple silicon com 32GB ou mais de memória entre os suportados, item que a ficha do base não repete.
- Mitigação de segurança aplicada ao chat antes do release: fase extra de alignment training usando on-policy distillation, assim como no Inkling 2 Small.
- Limitações específicas declaradas na ficha do Inkling 2 Mini: loops de raciocínio repetitivo ao debugar código, ações destrutivas em tarefas agênticas sem confirmação, frases cortadas e mistura de idiomas em testes em chinês e cautela excessiva em temas de saúde mental.
- Comparativos da tabela de avaliações que não entraram: FrontierCode v2.0, Terminal Bench v4.0, SWEBench Pro v2 (Hard), SWEBench Multilingual, Vibe Code Bench v1.1, PMPP-Hard (AUC, 0–10h), BrowseComp, DeepSearchQA e MCP Atlas.
- Referências acadêmicas citadas no anúncio: Simulators (janus, 2022), Open Character Training (Maiya et al., 2025), Zero (Moving Castles, 2026) e Model Spec Midtraining (Li et al., 2026).
- Constatação da ficha do chat sobre monitorabilidade: o looping permite mais computação sem raciocínio em tokens visíveis, e o Inkling 2 Mini tem muito pouca controlabilidade sobre a própria chain of thought.
