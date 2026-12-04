# Alibaba Cloud publica LLM e LMM para você testar no Qwen Chat

_2026-12-04 · noticia_

A Qwen é a família de modelos de IA da Alibaba Cloud, e a própria organização diz que publica modelos de linguagem (LLM) e multimodais (LMM) de forma contínua. Esta apostila explica a diferença entre esses dois tipos, por que a escolha entre eles muda o resultado e como testar os modelos mais recentes no Qwen Chat. Ao final, você sabe escolher o tipo de modelo pela entrada que tem, fazer um teste com uma tarefa real do seu trabalho e registrar o resultado para repetir a comparação quando sair uma versão nova.

## O fato

A Qwen é a família de modelos de linguagem construída pela Alibaba Cloud. Na página da organização Qwen no Hugging Face, a equipe afirma que publica de forma contínua modelos de linguagem grandes (LLM), modelos multimodais grandes (LMM) e outros projetos ligados à inteligência artificial geral.

A mesma página convida a testar os modelos mais recentes no Qwen Chat, em chat.qwen.ai. Ou seja, a própria Qwen indica um lugar oficial para experimentar os modelos sem configurar nada no seu computador.

Fonte: <https://huggingface.co/Qwen>

## Por que isso importa

Um modelo de IA recebe uma entrada e devolve uma saída. A qualidade dessa saída depende do modelo escolhido e da tarefa feita. Por isso, quem constrói produto com IA vive escolhendo modelo: cada lançamento muda a conta de custo e a qualidade do resultado.

Quando uma família publica modelos sem parar, a escolha nunca termina. A pergunta de quem decide a arquitetura deixa de ser só « qual é o melhor modelo » e vira « vale trocar agora ou esperar o próximo? ». Para responder com segurança, é preciso comparar dois candidatos com a mesma tarefa, e não confiar na lista de lançamentos.

Fonte: <https://huggingface.co/Qwen>

## Modelo de linguagem e modelo multimodal

O modelo de linguagem, chamado LLM, recebe texto e devolve texto. Ele serve para resumir textos, responder perguntas e escrever código. Quando a sua entrada é texto, ele é o tipo que você procura.

O modelo multimodal, chamado LMM, também olha imagens. Ele é útil quando a tarefa mistura um print de tela com uma pergunta, por exemplo, quando você quer saber o que está errado em uma tela. Na prática, a escolha começa pelo tipo de entrada que você tem.

O Hugging Face mostra em cada página de modelo uma etiqueta de tipo. Na organização Qwen, o Qwen3.8-2.4T-A95B aparece com a etiqueta text-generation, que indica geração de texto. O Qwen3.8-27B aparece com a etiqueta image-text-to-text, que indica um modelo que recebe imagem e texto e devolve texto. A etiqueta mostra o tipo de entrada e saída, não diz se a resposta é boa para a sua tarefa.

Fonte: <https://huggingface.co/Qwen>

## Onde testar: o Qwen Chat

O Qwen Chat é o endereço indicado pela própria Qwen para testar os modelos mais recentes da família. Ele fica em chat.qwen.ai e funciona no navegador, como um chat comum: você escreve a tarefa e lê a resposta.

O teste mais útil usa uma tarefa real do seu trabalho, e não uma pergunta genérica. Assim você vê o que o modelo entrega no seu contexto. Testar no chat é a parte fácil. A parte difícil é decidir se a resposta serve ao seu produto, e isso exige olhar com critério para o resultado.

Fonte: <https://huggingface.co/Qwen>

## Para quem constrói produto

Se você desenvolve produto com IA, a família oferece um cardápio maior de modelos. Você pode testar um modelo de linguagem e um multimodal para a mesma necessidade e ver qual resposta serve melhor.

Essa comparação reduz a chance de escolher às cegas. Como a publicação é contínua, vale repeti-la a cada lançamento, porque a resposta boa de hoje pode não ser a melhor de amanhã.

Fonte: <https://huggingface.co/Qwen>

## O que muda para você

Imagine que você mantém um atendimento que recebe perguntas em texto e, às vezes, prints de tela com mensagens de erro. Para as perguntas só em texto, você testa um modelo de linguagem. Para as que trazem print, testa um modelo multimodal.

Use as mesmas perguntas nos dois testes e compare as respostas lado a lado no seu caderno de notas. Quando a diferença aparecer no seu caso, você tem uma base para decidir. Se a diferença não aparecer, você economiza a troca de modelo.

Fonte: <https://huggingface.co/Qwen>

## O que fazer hoje

![Quatro passos para testar a mesma tarefa em dois modelos e registrar o resultado.](figuras/07-o-que-fazer-hoje.png)

_Quatro passos para testar a mesma tarefa em dois modelos e registrar o resultado._

1. Abra chat.qwen.ai no navegador. Resultado esperado: a página do Qwen Chat carrega e você consegue escrever uma mensagem.
2. Escolha uma tarefa real do seu trabalho, como resumir um texto que você já precisa resumir. Resultado esperado: você tem uma tarefa conhecida, para a qual já sabe o que é uma boa resposta.
3. Faça a mesma tarefa com um modelo de linguagem e com um modelo multimodal. Resultado esperado: você tem duas respostas à mesma pergunta para comparar.
4. Anote o nome do modelo usado e a tarefa feita. Resultado esperado: você tem o registro que permite repetir o teste quando sair uma versão nova.

Fonte: <https://huggingface.co/Qwen>

## O que conferir

- A publicação é contínua, então o modelo que você testou pode ser atualizado ou substituído. Por isso, registre o nome do modelo e a data do teste.
- Um teste com uma tarefa não vale para todas as tarefas. Antes de trocar um modelo em produção, repita o teste com outros exemplos do seu caso.
- A etiqueta de tipo, como text-generation ou image-text-to-text, indica o que o modelo recebe e devolve. Ela não diz se a resposta é boa para o seu uso.
- Separe o que é fato do que é hipótese. Que um modelo é melhor para a sua tarefa é hipótese até você testar e anotar o resultado.
- Respostas de modelo precisam de revisão humana, sobretudo quando afetam decisões ou clientes. Quem usa a resposta deve conferir antes de agir.

Fonte: <https://huggingface.co/Qwen>

## Glossário

- LLM (modelo de linguagem grande): modelo de IA que trabalha com texto, recebe texto e devolve texto.
- LMM (modelo multimodal grande): modelo que, além de texto, também recebe imagens.
- Multimodal: que trabalha com mais de um tipo de entrada, como texto e imagem.
- Prompt: o texto com a tarefa que você envia ao modelo.
- Hugging Face: plataforma onde a Qwen publica as páginas dos seus modelos e coleções.
- Qwen Chat: interface de conversa no navegador, em chat.qwen.ai, indicada pela Qwen para testar os modelos mais recentes.
- text-generation: etiqueta que indica um modelo que gera texto a partir de texto.
- image-text-to-text: etiqueta que indica um modelo que recebe imagem e texto e devolve texto.
- AGI (inteligência artificial geral): termo que a organização usa ao falar de seus projetos mais amplos.

## Para onde ir depois

![Confira a etiqueta, repita o teste na versão nova e compare com o registro.](figuras/10-para-onde-ir-depois.png)

_Confira a etiqueta, repita o teste na versão nova e compare com o registro._

- Visite a organização Qwen no Hugging Face, em huggingface.co/Qwen, e veja as coleções de modelos por versão.
- Abra a página de um modelo e confira a etiqueta de tipo antes de decidir testá-lo.
- Repita o seu teste com a mesma tarefa quando sair uma versão nova e compare com o registro que você fez.

Fonte: <https://huggingface.co/Qwen>

## Além do vídeo

- Coleções da organização Qwen no Hugging Face com os nomes Qwen3.5, Qwen3.6, Qwen3.8 e Qwen4, cada uma com seus modelos.
- Modelos de reconhecimento de fala, Qwen3-ASR, e de síntese de voz, Qwen3-TTS, listados na página da organização.
- Coleções Qwen-AgentWorld, Qwen-Image-Bench e WebWorld, com modelos, bases de dados e artigos próprios.
- Qwen-Scope, coleção com o espaço QwenScope, descrito como uma forma de explorar e direcionar recursos de modelos Qwen3 com textos.
- Qwen3-Coder-Next, modelo com esse nome listado entre as coleções da organização.
- Atividade recente na página da organização, com o título « Bringing Qwen 4 to Your Laptop with LiteRT-LM », para Mac, Linux e Windows, citando o Qwen4-35B-A3B.
- Artigos listados na página, como DMTP: A Better First Token for Block Drafting via MTP e SpecOPD: Branch-Parallel On-Policy Distillation for Speculative Decoding.
