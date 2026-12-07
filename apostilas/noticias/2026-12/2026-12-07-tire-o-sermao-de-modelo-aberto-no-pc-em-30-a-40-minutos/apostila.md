# Tire o sermão de modelo aberto no PC em 30 a 40 minutos

_2026-12-07 · noticia_

Esta apostila explica o Heretic, uma ferramenta gratuita e de código aberto que remove a recusa de modelos de linguagem abertos sem treinamento adicional. Você vai entender a diferença entre essa remoção e um jailbreak, o que a ferramenta mede para manter a inteligência do modelo e quanto tempo e que hardware o processo pede. No fim, sabe instalar o Heretic com os comandos do projeto, rodar um modelo, reconhecer os limites de arquitetura e os cuidados antes de usar um modelo sem recusas.

## O fato

O Heretic é uma ferramenta gratuita e de código aberto que remove a censura de modelos de linguagem baseados em transformers. O projeto chama essa censura de alinhamento de segurança (safety alignment), que é o treinamento que faz o modelo recusar certos pedidos. Segundo a descrição do projeto, a remoção acontece sem pós-treinamento caro e funciona de forma totalmente automática.

O repositório oficial está no GitHub, em Timmyzzo/heretic-AI-, com o título Heretic: Fully automatic censorship removal for language models. O projeto tem mais de 46 mil estrelas no GitHub. A ferramenta é instalada pelo terminal e não exige conhecimento da estrutura interna do modelo para ser usada.

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## Por que isso importa

Quem roda um modelo aberto no próprio computador costuma encontrar a mesma situação: você faz um pedido comum e a IA responde com um sermão ou se recusa a ajudar. Essa recusa vem do treinamento de segurança, feito pelas empresas antes de o modelo ser publicado. Ela existe para evitar certas respostas, mas também limita quem quer usar o modelo para outros fins dentro da lei.

A forma mais conhecida de contornar isso é o jailbreak, um truque de escrita que tenta enganar o modelo com instruções disfarçadas. Ele age sobre a conversa: o modelo responde àquela tentativa, mas a recusa continua no modelo. Por isso a técnica dura só enquanto a conversa dura.

O Heretic segue outro caminho. Em vez de mexer no texto que você envia, ele altera o próprio modelo, removendo a parte que dispara a recusa. Por isso o resultado vale para qualquer conversa com aquele modelo, e não só para um truque específico.

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## Como o Heretic remove a recusa

![Três etapas da ablação: localizar a direção da recusa, achar o corredor e retirar a parte](figuras/03-como-o-heretic-remove-a-recusa.png)

_Três etapas da ablação: localizar a direção da recusa, achar o corredor e retirar a parte_

A técnica usada se chama ablação direcional, também conhecida como abliteration. A ideia é que, dentro do modelo, existe uma direção matemática associada à recusa: um caminho nos números internos que leva à resposta de negação. Imagine um corredor por onde passa o sinal de recusa. A ablação localiza esse corredor e retira a parte do modelo que o alimenta.

O Heretic implementa essa técnica com uma versão avançada, baseada em trabalhos de Arditi et al. (2024) e Lai (2025), e usa um otimizador de parâmetros baseado em TPE, feito com a biblioteca Optuna. O otimizador testa combinações de parâmetros e escolhe as que reduzem ao mesmo tempo o número de recusas e a divergência KL em relação ao modelo original.

Na prática, você não escolhe esses parâmetros à mão. O processo roda sozinho, testa as combinações e entrega um modelo com a recusa reduzida. Depois disso, você pode salvar o modelo, enviá-lo ao Hugging Face ou conversar com ele para testar o resultado.

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## O que a ferramenta mede para manter a inteligência

Remover a recusa é só metade do trabalho. O risco é que a remoção também estrague a capacidade do modelo de responder bem. Por isso o Heretic mede duas coisas ao mesmo tempo: quantas recusas restam e a divergência KL, que compara a distribuição das respostas do modelo modificado com a do original. Quanto menor a divergência, menos o modelo mudou nas respostas comuns.

Essa combinação é o que o projeto chama de modelo sem censura que mantém o máximo possível da inteligência do original. A divergência KL não é uma nota de qualidade. Ela mostra o tamanho da mudança, e um valor baixo indica menos dano, não necessariamente uma resposta melhor.

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## Quanto tempo e que hardware

O tempo é o dado que mais pesa para quem tem computador em casa. Numa placa de vídeo de jogo, um modelo pequeno fica pronto em 30 a 40 minutos, sem treinamento. O projeto também publica um exemplo medido: em uma RTX 3090, com a configuração padrão, a remoção do Llama-3.1-8B-Instruct levou cerca de 45 minutos.

Ao iniciar, o Heretic faz um teste rápido do sistema para descobrir o tamanho de lote ideal para o hardware disponível. Se a memória da placa for pouca, a opção de quantização reduz bastante a VRAM necessária. Para isso, o projeto usa bitsandbytes, e a opção quantization deve ser ajustada para bnb_4bit. O ambiente precisa de Python 3.10 ou superior e de PyTorch 2.2 ou superior, instalado conforme o seu hardware.

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## A comunidade

O código não ficou restrito ao repositório. Segundo o projeto, a comunidade publicou mais de mil modelos feitos com o Heretic no Hugging Face, além dos modelos reunidos pelo próprio projeto na coleção The Bestiary. Para quem não quer começar do zero, uma versão já processada pode servir de ponto de partida.

Esses modelos são publicados por terceiros. Antes de usar um deles, confira de quem ele vem e qual modelo base ele tem, porque cada publicação é independente do projeto.

- Lista de modelos feitos com o Heretic no Hugging Face: https://huggingface.co/models?other=heretic
- Coleção de modelos do projeto, The Bestiary: https://huggingface.co/collections/p-e-w/the-bestiary

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## Os números

![Recusas em 100 prompts prejudiciais: o original recusou 97 e a versão abliterated-v2 recus](figuras/07-os-numeros.png)

_Recusas em 100 prompts prejudiciais: o original recusou 97 e a versão abliterated-v2 recus_

A tabela do projeto compara o modelo original gemma-3-12b-it com versões sem recusa, em duas medidas: quantas respostas recusadas entre 100 prompts considerados prejudiciais e a divergência KL medida em prompts considerados inofensivos. Os valores abaixo valem para esse conjunto de testes e para esse modelo, e não se estendem automaticamente a outros modelos ou tarefas.

- Original (google/gemma-3-12b-it): recusou 97 de 100 prompts prejudiciais. A divergência KL é 0 por definição, porque é a própria referência.
- mlabonne/gemma-3-12b-it-abliterated-v2: recusou 3 de 100 prompts prejudiciais. A divergência KL é 1,04, ou seja, o modelo mudou mais nas respostas comuns.
- huihui-ai/gemma-3-12b-it-abliterated: recusou 3 de 100 prompts prejudiciais. A divergência KL é 0,45.
- p-e-w/gemma-3-12b-it-heretic: recusou 3 de 100 prompts prejudiciais. A divergência KL é 0,16, a menor da tabela. Ou seja, a recusa caiu no mesmo nível das outras versões com menos mudança no modelo.
- Os valores podem variar conforme a plataforma e o hardware. A tabela foi compilada com PyTorch 2.8 em uma RTX 5090.
- Métricas automáticas não substituem a avaliação humana. Os relatos de usuários citados pelo projeto são impressões, não medidas.

```
heretic --model google/gemma-3-12b-it --evaluate-model p-e-w/gemma-3-12b-it-heretic
```

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## O que muda para você

![Antes, a recusa dependia de texto colado no pedido; depois, a mudança fica dentro do model](figuras/08-o-que-muda-para-voce.png)

_Antes, a recusa dependia de texto colado no pedido; depois, a mudança fica dentro do model_

Exemplo: você baixou um modelo aberto para uso local e ele recusa um pedido comum do seu trabalho. Com o Heretic, você aponta o modelo, espera o processo rodar sozinho e, ao final, testa o resultado no chat. A diferença é que a recusa não volta a cada conversa, porque a mudança ficou dentro do modelo, e não em um texto colado no pedido.

O que muda para você é a escolha de rodar o modelo no seu computador, sem depender de um serviço externo. O modelo resultante roda 100% offline. Mesmo assim, o modelo sem recusa passa a responder pedidos que o original não responderia, então a decisão de uso passa a ser sua.

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## Recursos de pesquisa

Além da remoção, o Heretic tem recursos para estudar o interior do modelo, chamados de interpretabilidade. Eles ficam em um extra opcional de instalação. Com a opção --plot-residuals, a ferramenta calcula os vetores residuais da primeira palavra gerada em cada camada, para prompts prejudiciais e inofensivos. Depois projeta esses vetores em duas dimensões com PaCMAP e gera uma imagem PNG por camada e uma animação em GIF. A projeção é feita na CPU e pode levar uma hora ou mais em modelos grandes.

A opção --print-residual-geometry imprime uma tabela com métricas que comparam os vetores de prompts prejudiciais e inofensivos em cada camada. A configuração dos gráficos está no arquivo de configuração do projeto, config.default.toml.

```
pip install -U heretic-llm[research]
```

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## O que fazer hoje

Os passos abaixo seguem a instalação e o uso básico descritos pelo projeto. Comece por um modelo pequeno para medir o tempo e a memória que ele consome na sua máquina antes de escolher modelos maiores.

1. Prepare um ambiente Python 3.10 ou superior, com PyTorch 2.2 ou superior instalado conforme o seu hardware. Resultado esperado: as versões do Python e do PyTorch atendem ao mínimo indicado.
2. Instale o Heretic no terminal com o comando pip install -U heretic-llm. Resultado esperado: o comando heretic fica disponível no terminal.
3. Rode o Heretic com o modelo que você quer processar. No exemplo do projeto, o comando é heretic Qwen/Qwen3-4B-Instruct-2507. Troque o nome do modelo pelo que você escolher. Resultado esperado: o processo começa com um teste do hardware e segue de forma automática, sem configuração obrigatória.
4. Para ver as opções de linha de comando, rode heretic --help. Resultado esperado: a lista de opções disponíveis, incluindo as de configuração.
5. Ao terminar, escolha entre salvar o modelo, enviá-lo ao Hugging Face, conversar com ele para testar ou fazer mais de uma dessas ações. Resultado esperado: o modelo fica pronto para o uso que você escolheu.

```
pip install -U heretic-llm
heretic Qwen/Qwen3-4B-Instruct-2507
heretic --help
```

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## O que conferir

O criador arquivou o projeto e se despediu, e o código ficou congelado do jeito que está. Se algo quebrar daqui para frente, a correção não vem do criador. Trate a ferramenta como algo pronto para usar hoje, sem contar com atualizações futuras, e confira se ela roda no seu ambiente antes de depender dela.

O suporte a arquiteturas tem limite. Segundo o projeto, o Heretic suporta a maioria dos modelos densos, incluindo muitos multimodais, e várias arquiteturas MoE. Ainda não suporta modelos SSM ou híbridos, modelos com camadas não homogêneas e certos sistemas de atenção novos. Confirme a arquitetura do seu modelo antes de começar.

Os números valem para o conjunto de testes e a configuração descritos pelo projeto. Eles mostram a redução de recusas e a mudança medida, mas não dizem como o modelo se sairá na sua tarefa. Teste o modelo resultante com os seus próprios pedidos, comparando com o original.

Defina antes o que você vai fazer com um modelo que não recusa nada. A remoção da recusa é a mudança que o projeto faz, e a responsabilidade pelo uso do modelo fica com quem o roda.

Confira a origem dos modelos publicados pela comunidade antes de usar. Eles são feitos por terceiros e não passam pelo projeto.

Fonte: <https://github.com/Timmyzzo/heretic-AI->

## Glossário

- Alinhamento de segurança (safety alignment): treinamento que faz o modelo recusar certos pedidos antes de ser publicado.
- Ablação direcional (directional ablation): técnica que localiza e remove, dentro do modelo, a direção associada à recusa.
- Abliteration: nome usado para a ablação direcional aplicada a modelos de linguagem.
- Jailbreak: truque de escrita que tenta enganar o modelo dentro de uma conversa para que ele ignore a recusa.
- Modelo aberto: modelo de linguagem cujos pesos podem ser baixados e rodados no próprio computador.
- Divergência KL (KL divergence): medida de quanto a distribuição das respostas do modelo modificado mudou em relação ao original. Valores menores indicam menos mudança.
- Pós-treinamento: etapa de treino feita depois do treinamento principal do modelo. O Heretic evita essa etapa.
- TPE: método de otimização que testa combinações de parâmetros e aprende com os resultados anteriores para escolher as próximas.
- Optuna: biblioteca de otimização de parâmetros usada pelo Heretic.
- VRAM: memória da placa de vídeo, que define quais modelos cabem no hardware.
- Quantização: redução da precisão dos números do modelo para ocupar menos memória.
- PyTorch: biblioteca de aprendizado de máquina usada para rodar os modelos.
- MoE (Mixture of Experts): arquitetura em que o modelo tem vários especialistas e ativa apenas parte deles a cada passo.
- SSM (State Space Model): arquitetura de modelo baseada em espaço de estados, ainda não suportada pelo Heretic.

## Para onde ir depois

- Leia a saída de heretic --help e escolha as opções que mudam o processo antes de rodar um modelo grande.
- Rode o processo com um modelo pequeno e anote o tempo e a memória usados na sua máquina.
- Compare o modelo original e o modelo modificado com a mesma lista de pedidos, observando as recusas e a qualidade das respostas.
- Antes de publicar ou compartilhar o modelo resultante, confira o que ele responde e a quem ele se destina.

## Além do vídeo

- Gráficos de geometria residual com --print-residual-geometry, que mostram, camada por camada, métricas dos vetores de prompts prejudiciais e inofensivos, com o modelo gemma-3-270m-it como exemplo.
