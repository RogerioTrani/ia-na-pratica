# AWS libera 5 modelos abertos de decisão que vencem rivais no Bedrock

_2026-11-29 · noticia_

A AWS lançou o Strands Decider v2, uma família de cinco modelos abertos de decisão construídos sobre o Gemma 4, sob licença Apache 2.0. Em vez de gerar texto, eles recebem uma situação e uma pergunta e devolvem a probabilidade de cada resposta possível. Esta apostila explica o que são modelos de decisão, o que a AWS mediu nos benchmarks, onde os modelos ganham e onde perdem, e como instalar e rodar o pacote com os três comandos oficiais. Ao terminar, você saberá avaliar se um modelo de decisão aberto serve para o seu fluxo de agente e conseguirá testá-lo no terminal e em um servidor local.

## O fato

Em 23 de novembro de 2026, a AWS lançou o Strands Decider v2, uma família de cinco modelos abertos de decisão para agentes de IA. O lançamento veio sete semanas depois do primeiro Strands Decider, publicado pelo Strands Labs, o braço experimental do Strands Agents SDK, o kit de código aberto da AWS para agentes. Aquele primeiro modelo tinha 2 bilhões de parâmetros e era baseado no Qwen3.5, da Alibaba.

A versão 2 usa o Gemma 4, do Google, como base e já nasce em vários tamanhos: E2B, E4B, 12B, 26B-A4B (um modelo do tipo mistura de especialistas) e 31B (denso, com 31 bilhões de parâmetros). Todos estão sob a licença Apache 2.0. Os pesos ficam na organização StrandsAgents no Hugging Face e o código para rodar e servir os modelos está no repositório strands-labs/strands-decider, no GitHub.

Um detalhe de acesso: os pesos são abertos, mas os modelos ainda não estão disponíveis no Amazon Bedrock, o serviço de inferência da AWS. Para usá-los hoje, é preciso rodar os pesos por conta própria.

Fonte: <https://thenewstack.io/>

## Por que isso importa

Muitos agentes de IA têm em algum ponto uma etapa de decisão: classificar um chamado de suporte, escolher a ferramenta certa, decidir se uma tarefa é fácil ou difícil e para qual modelo enviá-la. Até aqui, essa etapa costumava ser feita chamando um modelo de linguagem hospedado, que gera texto e cobra por isso.

Um modelo de decisão faz outra coisa. Ele não gera texto. Recebe um estado (por exemplo, um chamado de suporte ou o registro de passos de um agente), uma pergunta e um conjunto fixo de respostas possíveis, e devolve uma probabilidade para cada resposta. Como a saída é um conjunto fechado de opções com probabilidades, ela é fácil de encaixar em fluxos de trabalho previsíveis.

Com pesos abertos, você escolhe onde o modelo roda. Marc Brooker, vice-presidente e engenheiro emérito da AWS que iniciou o projeto, descreve o uso que mais o anima: fluxos majoritariamente determinísticos com uma etapa de modelo decisor, ou fluxos majoritariamente agênticos que usam modelos decisores nas rotas fáceis para reduzir custo e latência.

Fonte: <https://thenewstack.io/>

## Os cinco modelos e a base Gemma 4

A família cobre tamanhos de 2 bilhões de parâmetros até 31 bilhões. O 26B-A4B é um modelo de mistura de especialistas, e o 31B é denso. Quem tem pouca capacidade de hardware pode começar pelos menores; quem precisa de mais precisão pode subir de tamanho. Segundo Brooker, os benchmarks servem sobretudo para ajudar o cliente a decidir se um modelo de 4B já é bom o bastante para a sua carga de trabalho.

O código de cada modelo segue o padrão de nome visto nos comandos oficiais, como StrandsAgents/strands-decider-E2B-gemma4-v2-2611, que é a variante E2B.

- E2B: o menor da família, com 2 bilhões de parâmetros.
- E4B: a faixa de 4 bilhões de parâmetros.
- 12B: tamanho intermediário.
- 26B-A4B: mistura de especialistas.
- 31B: modelo denso de 31 bilhões de parâmetros, o maior da família.

Fonte: <https://huggingface.co/StrandsAgents>

## Atenção bidirecional: a mudança de arquitetura

![Atenção causal enxerga só tokens anteriores; a bidirecional enxerga o estado inteiro.](figuras/04-atencao-bidirecional-a-mudanca-de-arquit.png)

_Atenção causal enxerga só tokens anteriores; a bidirecional enxerga o estado inteiro._

A maioria dos modelos de linguagem usa atenção causal: cada token enxerga só os tokens anteriores. Isso é necessário para gerar texto. Como um modelo de decisão nunca gera texto, a equipe do Strands deixou cada token do estado enxergar o estado inteiro, nas duas direções.

A consequência prática é que perguntas diferentes podem reaproveitar o estado já codificado. Segundo a reportagem, fazer 20 perguntas sobre o mesmo registro de um agente custa pouco mais do que fazer uma só.

Brooker diz que a equipe testou as duas abordagens em um conjunto variado de dados e uma superou a outra, mas que não tem certeza do motivo: tem teorias, nada confirmado. Ele acha que a arquitetura mais tradicional do Gemma pode ter contribuído para os resultados.

Fonte: <https://thenewstack.io/>

## Os números

![Média em seis benchmarks públicos: 31B com 82,1 contra 79,4 do Gemini Decision 1.](figuras/05-os-numeros.png)

_Média em seis benchmarks públicos: 31B com 82,1 contra 79,4 do Gemini Decision 1._

Todos os números abaixo são medições divulgadas pela AWS, em benchmarks escolhidos pela própria empresa. Servem como ponto de partida para os seus testes, não como garantia de desempenho no seu caso.

- 82,1: média do modelo 31B em seis benchmarks públicos de texto, à frente de todos os rivais testados pela AWS, incluindo o Gemini Decision 1, com 79,4. Ele fica atrás de concorrentes em três dos seis benchmarks.
- 93,1 contra 92,2: nota do 31B v2 no JevBench contra a do Gemini Decision 1. É o melhor resultado nesse teste. O 31B perde para o Perplexity Decider v1.3 no PubMedQA e no When2Call, e para o d3-ultra do vLLM Semantic Router no teste baseado em legendas de cartuns da New Yorker.
- 79,9: média do 26B-A4B, logo acima do Gemini Decision 1.
- 74,4: média do E4B no v2, contra 62,7 no v1.
- 90,1 no Mind2Web Multimodal e 70,2 no Video-MME: notas do 31B em tarefas de imagem e vídeo, ligeiramente atrás do modelo da Perplexity nas duas. A AWS não reportou esses testes para o v1.
- 0,027: erro de calibração do 31B v2, contra 0,062 do v1. Calibração mede o quanto a confiança do modelo bate com a frequência com que ele acerta; quanto menor, melhor. Só o Gemini Decision 1 faz melhor, com 0,025. Jev 1.14 e Microsoft-Decision-1 ficam em 0,062 e 0,066.

Fonte: <https://thenewstack.io/>

## O caso interno da Amazon

![Rotular chamados com o E4B do v1 em vez do Sonnet 4.6 reduziu tempo e custo.](figuras/06-o-caso-interno-da-amazon.png)

_Rotular chamados com o E4B do v1 em vez do Sonnet 4.6 reduziu tempo e custo._

Dentro da Amazon, engenheiros de um sistema interno de chamados trocaram o Claude Sonnet 4.6 pelo E4B do v1 para rotular chamados. O tempo médio por chamada caiu de 4.215 milissegundos para 897 milissegundos. A AWS estima que o custo caiu de cerca de US$ 22.200 para cerca de US$ 500 por milhão de chamados, a preços de tabela.

Cuidado ao interpretar: a equipe não publicou números de precisão desse caso, então a comparação mostra velocidade e custo, não qualidade. A AWS também diz que o v2 reduziu custos ao rotear requisições entre o Claude Haiku 5.5 e o Sonnet 5.5, o que desloca gastos de modelos da Anthropic que a AWS vende pelo Bedrock.

Fonte: <https://thenewstack.io/>

## O que muda para você

Se você monta agentes, ganha uma alternativa aberta para a etapa de decidir. Em vez de pagar por inferência em uma API fechada a cada passo, pode rodar os pesos onde preferir, o que dá mais controle sobre custo e previsibilidade. Como os pesos são abertos, também é possível inspecioná-los, comparar lado a lado com o que existe no mercado e ajustá-los.

Exemplo: imagine um fluxo que recebe chamados de suporte e precisa classificar cada um em uma de poucas categorias antes de encaminhar. Um modelo decisor devolve a probabilidade de cada categoria, e o seu fluxo pode agir de forma determinística sobre essa saída, chamando um modelo maior só nos casos de baixa confiança. A calibração, medida nos benchmarks acima, é o que torna essa confiança utilizável.

Para tarefas em que o agente precisa decidir em tempo real dentro de um pipeline, rodar o modelo localmente evita uma chamada externa a cada passo.

## O que fazer hoje

1. Instale o pacote com o comando abaixo. Resultado esperado: o comando strands-decider fica disponível no terminal.
2. Peça uma decisão no terminal com o comando ask, informando o modelo, o texto do estado e a pergunta. Resultado esperado: o modelo devolve a probabilidade de cada resposta possível.
3. Suba um servidor local com o comando serve, na porta 8000. Resultado esperado: o modelo fica disponível em um servidor local para o seu fluxo consultar.

```
pip install strands-decider
strands-decider ask StrandsAgents/strands-decider-E2B-gemma4-v2-2611 --state "texto" --noul "pergunta"
strands-decider serve StrandsAgents/strands-decider-E2B-gemma4-v2-2611 --port 8000
```

Fonte: <https://github.com/strands-labs/strands-decider>

## O que conferir

- Os benchmarks são da própria AWS. O 31B lidera a média, mas perde em três dos seis testes de texto e, nos de imagem e vídeo, fica ligeiramente atrás do modelo da Perplexity.
- O Gemini Decision 1 ainda tem o menor erro de calibração (0,025, contra 0,027 do 31B v2). Se a confiança da probabilidade é crítica para você, compare.
- O caso interno da Amazon mostra tempo e custo, sem números de precisão publicados.
- Os modelos não estão no Bedrock por enquanto: rodá-los exige que você cuide dos pesos e da infraestrutura.
- Brooker comenta que os benchmarks estão ficando um pouco saturados. Teste com os seus próprios dados antes de decidir o tamanho do modelo.
- Verifique a licença Apache 2.0 no repositório e nos modelos do Hugging Face antes de usar em produção.

Fonte: <https://github.com/strands-labs/strands-decider>

## Glossário

- Modelo de decisão: modelo que não gera texto; recebe um estado, uma pergunta e respostas possíveis e devolve uma probabilidade para cada uma.
- Estado: a situação a ser avaliada, como um chamado de suporte ou o registro de passos de um agente.
- Pesos abertos: os parâmetros treinados do modelo ficam publicados para você baixar e rodar onde quiser.
- Calibração: o quanto a confiança do modelo corresponde à frequência real de acertos. Erro de calibração menor é melhor.
- Atenção causal: modo em que cada token enxerga só os anteriores, usado para gerar texto.
- Atenção bidirecional: modo em que cada token enxerga o estado inteiro, nos dois sentidos.
- Mistura de especialistas (MoE): arquitetura em que só parte dos parâmetros é usada a cada resposta, como no 26B-A4B.
- Amazon Bedrock: serviço de inferência da AWS onde o Strands Decider ainda não está disponível.
- Apache 2.0: licença de código aberto sob a qual os cinco modelos são distribuídos.

## Para onde ir depois

- Leia a documentação oficial em strandsagents.com/docs/labs/strands-decider/overview/ e o repositório github.com/strands-labs/strands-decider.
- Veja a lista de modelos em huggingface.co/StrandsAgents e o pacote em pypi.org/project/strands-decider/.
- Pratique: rode o comando ask com o modelo E2B em um texto seu e depois compare com um modelo maior da família.
- Acompanhe a conferência re:Invent da AWS, que acontece uma semana após o lançamento e deve trazer mais informações sobre o Bedrock.

Fonte: <https://strandsagents.com/docs/labs/strands-decider/overview/>

## Além do vídeo

- A versão 1 do Strands Decider tinha 2 bilhões de parâmetros e era baseada no Qwen3.5, da Alibaba, lançada sete semanas antes.
- A atenção bidirecional permite fazer 20 perguntas sobre o mesmo estado por pouco mais que o custo de uma.
- O caso interno da Amazon: 4.215 ms para 897 ms por chamada e cerca de US$ 22.200 para cerca de US$ 500 por milhão de chamados, sem números de precisão.
- Calibração: 0,027 do 31B v2, 0,062 do v1, 0,025 do Gemini Decision 1.
- Resultados multimodais do 31B: 90,1 no Mind2Web Multimodal e 70,2 no Video-MME.
- O E4B subiu de 62,7 (v1) para 74,4 (v2) na média de benchmarks.
- Brooker diz que o v1 liderou os benchmarks por cerca de oito horas e que os benchmarks estão ficando um pouco saturados.
