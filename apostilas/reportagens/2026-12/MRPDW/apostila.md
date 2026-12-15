# Seu MoE roda um prompt por vez? Agrupe o lote

_2026-12-15 · reportagem_

Esta apostila ensina como um modelo Mixture-of-Experts (MoE) usa só uma parte dos seus especialistas a cada token, e por que agrupar pedidos aumenta a quantidade de tokens processados por segundo. Você vai instalar a ferramenta MoE Lightup, rodar o OLMoE-1B-7B-0125 na sua máquina e gravar os seus próprios prompts. Também vai aprender a ler o mapa de ativação, a não confundir o número de um especialista entre camadas e a conferir o recorte de cada número. Ao final, você monta um lote de prompts, grava e compara os resultados no painel.

## O que você terá no fim

Esta apostila ensina a acompanhar, passo a passo, como um modelo de mistura de especialistas (MoE) usa só uma parte de si a cada pedido. No fim, você terá a ferramenta MoE Lightup rodando no seu computador, com o modelo OLMoE-1B-7B-0125 gravando os seus próprios prompts.

Você também vai saber ler a animação: quantos especialistas acendem, como o roteador muda de camada para camada e o que a barra no painel mostra de fato. Por fim, vai entender por que juntar pedidos em lote aumenta a vazão, e quais limites esse ganho tem.

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Como isso funciona: a mistura de especialistas

![Barras mostrando 8 especialistas ativos e 56 inativos de 64 em cada camada MoE para um tok](figuras/02-como-isso-funciona-a-mistura-de-especial.png)

_Barras mostrando 8 especialistas ativos e 56 inativos de 64 em cada camada MoE para um tok_

Um modelo de linguagem comum usa todos os seus blocos de cálculo para processar cada pedaço de texto. Um modelo Mixture-of-Experts, ou MoE, que em português quer dizer mistura de especialistas, divide esses blocos em especialistas. Cada camada MoE do OLMoE tem 64 especialistas, e o modelo tem 16 camadas desse tipo.

Para cada token, que é um pedaço do texto, um roteador escolhe 8 dos 64 especialistas da camada. Os outros 56 ficam inativos naquele passo. O modelo inteiro fica na memória, mas só uma parte trabalha de cada vez.

A escolha não acontece uma vez só. Ela se repete em cada uma das 16 camadas. Por isso, um único token faz 128 visitas a especialistas (16 camadas vezes 8 escolhas), e o conjunto escolhido muda ao longo do caminho. Em média, só 1 dos 8 especialistas de uma camada se repete na camada seguinte.

Na prática, o modelo mistura as opiniões de oito especialistas por camada em vez de consultar um só. Nas medições do repositório, o especialista mais bem ranqueado de cada camada leva, em mediana, 8,6% do peso do roteador.

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Por que a inferência em lote importa

Quando alguém manda prompts um de cada vez, cada pedido precisa carregar os pesos dos especialistas. Pesos são os números que guardam o que o modelo aprendeu. Carregar os pesos de um especialista custa o mesmo para 1 token ou para 50 tokens.

Com um pedido solto, esse custo serve para pouco trabalho. A placa de vídeo paga o carregamento e processa pouca coisa por vez. Um lote é o grupo de pedidos processados juntos. Cada linha do lote vira uma sequência própria, e o custo de carregar os especialistas é dividido entre todas elas.

Exemplo: imagine que cinco pedidos chegam juntos. Como cada um pode escolher especialistas diferentes, mais especialistas ficam acesos no passo. Mesmo assim, o carregamento é repartido entre mais tokens, e o trabalho feito por segundo tende a subir.

## Os números do teste de lote

![Comparação do lote de 5 com o lote de 20: a vazão sobe de 212 para 583 tokens por segundo.](figuras/04-os-numeros-do-teste-de-lote.png)

_Comparação do lote de 5 com o lote de 20: a vazão sobe de 212 para 583 tokens por segundo._

O experimento com o OLMoE comparou um lote de 5 sequências com um lote de 20. Leia os quatro números juntos, porque cada um responde a uma pergunta diferente.

- Lote: de 5 para 20 sequências. É o número de pedidos processados juntos, e o lote ficou quatro vezes maior.
- Vazão: de 212 para 583 tokens por segundo. Vazão é a quantidade de tokens processados em um segundo.
- Tempo por passo: de 23,59 ms para 34,28 ms, cerca de 45% a mais. Ms são milissegundos, o tempo de cada passo de geração do texto.
- Ganho de vazão: 2,75 vezes maior (583 dividido por 212), mesmo com o tempo por passo mais alto. O lote cresceu quatro vezes, o tempo por passo cresceu 45%, e a vazão final subiu 2,75 vezes.

## Antes de começar

Você precisa de um computador com um terminal. A ferramenta detecta sozinha o dispositivo: primeiro CUDA, da GPU NVIDIA, depois Apple Silicon (MPS) e, por fim, CPU.

Não é obrigatória uma GPU. Sem ela, a CPU funciona, mas é lenta, porque um modelo de 7B parâmetros precisa carregar todos os especialistas ativos a cada token. Se a gravação ficar demorada, reduza o número de passos de decodificação na interface, e o painel continua utilizável.

O modelo só é carregado na primeira gravação, e não na inicialização. Nada do que você grava sai da sua máquina.

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Clonar o repositório

Baixe o código do projeto para uma pasta no seu computador. Esse comando cria a pasta moe-lightup no lugar onde você está no terminal. Dentro dela estão o arquivo serve.py, que sobe o painel, e o arquivo requirements.txt, com as dependências.

```
git clone https://github.com/phenx-inc/moe-lightup
```

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Instalar as dependências

Entre na pasta moe-lightup e instale as bibliotecas listadas no arquivo requirements.txt. Quando a instalação terminar sem erro, o ambiente está pronto para subir o painel.

```
pip install -r requirements.txt
```

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Subir o painel

Com as dependências instaladas, rode o servidor local. Ele fica ativo no terminal enquanto você usa o painel. Abra http://localhost:8000 no navegador. O painel aparece com o exemplo já gravado, e o endereço serve para todo o uso local.

Na tela, o painel 00 vira uma caixa de prompt. Quando você grava um prompt, os painéis 01 a 03 são recarregados com o seu próprio rastro.

```
python serve.py
```

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Subir o painel com uv

Se você usa o gerenciador uv, o painel sobe com este comando, que faz o mesmo papel do comando anterior, dentro da pasta moe-lightup.

```
uv run --no-project python serve.py
```

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Passo a passo

![Cinco etapas da instalação até a gravação de um prompt no painel.](figuras/10-passo-a-passo.png)

_Cinco etapas da instalação até a gravação de um prompt no painel._

1. Clone o repositório e entre na pasta moe-lightup. Onde: no terminal, na pasta em que você quer guardar o projeto. Resultado esperado: a pasta moe-lightup existe e contém o arquivo serve.py.
2. Instale as dependências com pip, dentro da pasta. Resultado esperado: a instalação termina sem erro.
3. Suba o servidor com python serve.py. Resultado esperado: o servidor fica ativo no terminal e o endereço http://localhost:8000 responde.
4. Abra http://localhost:8000 no navegador. Resultado esperado: o painel aparece com o exemplo gravado.
5. Digite um prompt no painel 00 e grave. Resultado esperado: o modelo carrega nessa primeira gravação, e os painéis 01 a 03 são atualizados com o seu rastro.
6. Abra o painel 01 e acompanhe a animação das 16 camadas. Resultado esperado: as células acendem camada por camada, mostrando quais especialistas foram executados em cada passo.
7. Use o filtro de tipo de texto, como código ou prosa. Resultado esperado: o mapa mostra quais especialistas aquele tipo de texto usa.

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Gravar vários pedidos de uma vez

Pela linha de comando, o mesmo motor grava sem abrir o navegador. O arquivo mine.txt deve ter um prompt por linha, e cada linha vira uma sequência do lote. A opção --sweep grava de novo com quatro vezes o tamanho do lote, para o painel 03 ter com o que comparar. Sem ela, o painel 03 pede uma nova gravação com sweep.

Dê assuntos diferentes a cada linha. Prosa, código e matemática deixam o roteamento visivelmente diferente. Prompts quase iguais geram fluxos quase iguais e deixam o mapa artificialmente concentrado.

```
python -m record.cli --prompts mine.txt --sweep
```

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Forçar o uso de Apple Silicon

A ferramenta detecta o dispositivo sozinha. Use esta opção se quiser forçar o uso de Apple Silicon no lugar da detecção automática. Ela sobe o mesmo painel no seu computador.

```
python serve.py --device mps
```

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Exemplo completo

Exemplo: você quer ver se o roteamento muda entre assuntos. Em mine.txt, escreva quatro linhas: uma de código, uma de prosa explicativa, uma de matemática e uma de JSON. Grave com o comando de gravação por linha de comando e abra o painel 01.

Filtre primeiro por código e depois por prosa. Compare as células acesas nos dois filtros: elas devem mudar de um para o outro. Depois, abra o painel 03 e compare o lote gravado com --sweep com o lote normal.

Lembre que a barra mostra o peso que o roteador dá a cada especialista. Ela não prova o que o especialista aprendeu.

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Teste de pronto

- [ ] O endereço http://localhost:8000 abre o painel no navegador.
- [ ] Depois de gravar um prompt, os painéis 01 a 03 mudam em relação ao exemplo já gravado.
- [ ] No mapa de ativação, há 16 linhas, uma por camada, e 64 colunas, com IDs de 0 a 63.
- [ ] Ao filtrar por código, o mapa muda em relação ao mapa sem filtro.
- [ ] Com o lote gravado com --sweep, o painel 03 mostra a comparação entre os dois lotes.
- [ ] Você consegue explicar por que o especialista 31 da camada 0 não é o mesmo que o 31 da camada 1.

## Números do repositório

As medições publicadas no repositório foram feitas em uma RTX 4090, com o OLMoE. Cada número abaixo vale só para o recorte indicado.

- Com 8 sequências simultâneas: 30,3 ms por passo de decodificação e 264 tokens por segundo. Com 32 sequências: 38,1 ms por passo e 839 tokens por segundo.
- Entre as duas medições, a vazão ficou 3,2 vezes maior, com 1,26 vez o tempo por passo.
- Slots de especialistas acesos por passo, contando pares de camada e especialista (1024 no total): 628 (61%) com 8 sequências e 952 (93%) com 32.
- Especialistas tocados por camada: 39,2 de 64 com 8 sequências e 59,5 de 64 com 32.
- Um único token visita 128 especialistas e alcança 56 dos 64 especialistas distintos do modelo, com mínimo de 51 e máximo de 62 na gravação.
- Caminho eager, que mede cada especialista separadamente: 157,7 ms por passo, contra 30,3 ms no caminho padrão, para o mesmo roteamento.
- Custo da instrumentação no caminho padrão: 30,3 ms para 31,7 ms, que o repositório classifica como desprezível.

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Erros comuns e cuidados

- O número do especialista vale só dentro da própria camada. O especialista 31 da camada 0 e o 31 da camada 1 são blocos diferentes.
- A barra mostra o peso que o roteador dá a cada especialista. Ela não é prova do que o especialista aprendeu.
- Prompts quase idênticos geram fluxos quase idênticos e deixam o mapa concentrado de forma artificial. Use assuntos diferentes em cada linha.
- O caminho eager é cerca de 5 vezes mais lento de ponta a ponta. A ideia de que cada especialista tocado tem um custo fixo vale para ele e não se transfere sozinha para o caminho padrão, chamado grouped_mm.
- Sem GPU, a gravação é lenta. Reduza o número de passos de decodificação para manter o painel útil.
- Em Apple Silicon e CPU, os tempos vêm de temporizadores do host, mais grosseiros do que os eventos CUDA. Os metadados do traço identificam essa diferença.
- Os números desta apostila valem para o recorte de cada teste. O repositório descreve um modelo de 7B no total, com cerca de 1B ativos, em uma GPU de consumo. Não generalize para servidores de grande escala com muitos nós.
- Antes de confiar em um número, confira o recorte: em qual teste, comparado a quê e para qual tamanho de lote.

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Glossário

- MoE (Mixture-of-Experts): arquitetura em que cada camada tem vários especialistas e só alguns são usados a cada token.
- Especialista (expert): bloco de cálculo dentro de uma camada MoE.
- Roteador: parte do modelo que escolhe quais especialistas usar para cada token em cada camada.
- Token: pedaço do texto que o modelo processa.
- Lote (batch): grupo de pedidos processados juntos.
- Sequência: o texto de um pedido dentro do lote.
- Vazão (throughput): quantidade de tokens processados por segundo.
- Passo de decodificação: cada passo de geração do texto. O tempo de cada passo é medido em ms.
- ms (milissegundo): milésimo de segundo.
- Pesos: números que guardam o que o modelo aprendeu.
- Peso do roteador (gate weight): quanto o roteador dá a cada especialista escolhido.
- Traço (trace): registro das escolhas de especialistas e dos tempos de uma gravação.
- Eager: caminho de execução que roda um especialista de cada vez em Python. É lento, mas permite medir cada especialista.
- CUDA: plataforma da NVIDIA para usar a GPU. A ferramenta a detecta primeiro.
- Apple Silicon (MPS): chips da Apple, usados pela ferramenta quando detectados.

## Para onde ir depois

- Grave prompts de assuntos bem diferentes e compare os mapas filtrados. Lembre que o número do especialista vale só dentro da camada.
- Grave lotes de tamanhos diferentes com a opção de sweep e anote o tempo por passo e os tokens por segundo de cada um.
- Leia o repositório para entender a diferença entre o caminho padrão e o caminho eager antes de tirar conclusões sobre custo por especialista.

Fonte: <https://github.com/phenx-inc/moe-lightup>

## Além do vídeo

- Ativação de slots no teste de lote de 5 e 20 sequências: 36% e 67%, em texto de apoio.
- Ativação no Windows: o ambiente virtual é ativado com um comando específico do sistema.
- Média de 0,80 de 8 IDs mantidos entre camadas adjacentes, em uma captura de exemplo.
- Ferramentas de inspeção citadas como alternativas: TransformerLens e NNsight.
- Caderno de notas com histórico de experimentos e correções, sem uso na apostila.
