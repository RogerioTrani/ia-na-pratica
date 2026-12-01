# Granite Docling V2 500M: 18,49 páginas por segundo em uma GPU

_2026-12-01 · noticia_

A IBM lançou o Granite Docling V2, com dois modelos compactos e abertos que convertem uma página inteira em documento estruturado em um único passo. Esta apostila explica o que são o 2B e o 500M, por que a estrutura do documento importa e como o DocLang a preserva. Ao final, você saberá escolher entre os dois modelos conforme seu volume e precisão, instalar as ferramentas oficiais para rodá-los e conferir os números antes de confiar neles.

## O fato

A equipe Docling da IBM lançou o Granite Docling V2, uma família de dois modelos compactos e abertos. Eles convertem qualquer página em um documento completo e estruturado, em uma única etapa, com cada elemento no seu lugar. Os modelos são o Granite Docling V2 2B e o Granite Docling V2 500M. O anúncio foi publicado em 30 de novembro de 2026 no blog da IBM Granite no Hugging Face.

O 2B é o modelo de maior precisão da família. Ele tem a melhor precisão entre os dez benchmarks avaliados e o melhor layout de página. O 500M fica logo atrás em precisão e processa 18,49 páginas por segundo em uma única GPU. Segundo o anúncio, ele foi feito para converter grandes coleções de documentos. O Granite Docling V2 é o passo seguinte ao SmolDocling e ao Granite Docling 258M, e o 500M também é mais rápido que o 258M.

Fonte: <https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models>

## Por que isso importa

Um documento é mais que texto. Tabelas, fórmulas, código, listas, imagens e a ordem de leitura carregam significado. A maioria das ferramentas de conversão perde parte disso no caminho. Quando uma tabela vira um bloco de texto corrido, o leitor perde as colunas, e uma fórmula quebrada deixa de ser fórmula. Esse achatamento é o problema que a conversão estruturada tenta resolver.

O ganho aparece quando o documento convertido vai alimentar outros sistemas. Busca, RAG (sistemas que consultam documentos para responder perguntas) e agentes de IA dependem de saber o que é título, o que é tabela e onde cada coisa está. Se a estrutura se perde na conversão, a busca encontra palavras, mas não entende a organização do conteúdo. Por isso a qualidade da conversão afeta o resultado final de quem usa o documento depois.

Fonte: <https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models>

## Granite Docling V2 2B: a maior precisão da família

O 2B é o modelo indicado quando a precisão é a prioridade. Ele lê páginas densas, letras pequenas, tabelas complexas e fórmulas. Também cobre uma faixa ampla de documentos, de artigos científicos e relatórios financeiros a formulários, jornais e slides.

Por dentro, o 2B foi construído a partir do Granite 4.0 1B, com poda e destilação para decodificar mais rápido. Poda remove partes do modelo que pesam pouco no resultado. Destilação treina o modelo menor para imitar o comportamento de um modelo maior. Esses dois passos tentam manter a qualidade enquanto o modelo fica mais leve.

Fonte: <https://arxiv.org/abs/2611.37727>

## Granite Docling V2 500M: velocidade em grandes coleções

O 500M foi pensado para processar muitas páginas rápido. O anúncio informa 18,49 páginas por segundo em uma única GPU. Ele fica perto do 2B em precisão e ganha bastante em velocidade. Para quem converte grandes acervos, esse é o ponto que mais pesa na escolha.

Por dentro, o 500M é construído a partir do Granite 4.0 350M. Ele usa um roteador de densidade aprendido, que decide quanto esforço dar a cada página. O relatório técnico explica que esse roteador aloca tokens visuais extras apenas para páginas densas.

Fonte: <https://arxiv.org/abs/2611.37727>

## Onde o 500M gasta atenção

![O roteador dá mais atenção só às páginas densas ou com letras pequenas.](figuras/05-onde-o-500m-gasta-atencao.png)

_O roteador dá mais atenção só às páginas densas ou com letras pequenas._

O truque do 500M está em onde ele gasta atenção. Páginas densas e letra pequena recebem um olhar extra. As páginas simples seguem rápido, sem exame demorado. O modelo de 500M usa um roteador de densidade aprendido para dedicar mais atenção apenas às páginas densas ou com letras pequenas, mantendo a velocidade alta nas páginas simples.

Esse desenho evita um dilema. Se o modelo olhasse todas as páginas com a mesma profundidade, seria lento. Se olhasse todas com pouca profundidade, erraria nos casos difíceis. Ao decidir caso a caso, ele mantém a velocidade alta na média sem abrir mão dos casos difíceis.

Fonte: <https://arxiv.org/abs/2611.37727>

## DocLang: o formato que guarda a estrutura

![DocLang guarda o tipo de cada elemento: título, parágrafo, tabela, fórmula e imagem.](figuras/06-doclang-o-formato-que-guarda-a-estrutura.png)

_DocLang guarda o tipo de cada elemento: título, parágrafo, tabela, fórmula e imagem._

DocLang é o formato aberto que sustenta essa conversão. Um grupo fundado por IBM, NVIDIA, Red Hat, ABBYY e HumanSignal o desenvolve sob a LF AI & Data. Cada título, parágrafo, tabela, fórmula e imagem mantém seu tipo, sua posição na página e sua posição na ordem de leitura. Assim, nada é achatado em texto puro.

A saída pode ser convertida em Markdown, HTML ou JSON com o Docling. Isso serve para busca, RAG e agentes. Se você precisa de só uma parte da página, pode pedir só as tabelas, só as fórmulas ou só o texto.

Fonte: <https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models>

## Rodar com Hugging Face Transformers

A biblioteca Transformers roda os dois modelos. Ela é a referência para definir modelos de aprendizado de máquina e serve tanto para inferência quanto para treino. Se você já usa Python com modelos do Hugging Face, este é o caminho mais direto. A instalação é a linha abaixo.

```
pip install transformers
```

Fonte: <https://huggingface.co/docs/transformers/index>

## Servir com vLLM

O vLLM é um motor de inferência e serving para LLMs. O blog indica que ele serve os modelos Granite Docling V2 com alta velocidade. Use-o quando a conversão precisar atender várias requisições. A instalação recomendada pelo projeto usa o uv.

```
uv pip install vllm
```

Fonte: <https://github.com/vllm-project/vllm>

## Rodar no Apple silicon com MLX-VLM

O MLX-VLM é um pacote para inferência e ajuste fino de modelos de visão e linguagem em Macs com Apple silicon, usando MLX. O blog aponta o MLX-VLM como uma das formas de rodar os modelos Granite Docling V2 nesse hardware. A instalação é feita com pip.

```
pip install -U mlx-vlm
```

Fonte: <https://github.com/Blaizzy/mlx-vlm>

## Converter documentos com Docling

O Docling faz a conversão de ponta a ponta. Ele recebe a página, aciona o modelo e entrega a saída estruturada em Markdown, HTML ou JSON. O 500M foi desenhado para coleções grandes, e o ganho prático aparece quando o volume sobe. A instalação do pacote é feita com pip.

```
pip install docling
```

Fonte: <https://docling.ai>

## Os números

![O 2B tem 2.000 milhões de parâmetros; o 500M, 500 milhões.](figuras/11-os-numeros.png)

_O 2B tem 2.000 milhões de parâmetros; o 500M, 500 milhões._

- 18,49 páginas por segundo: velocidade do 500M em uma única GPU. Serve para comparar volume de processamento, mas vale só para esse hardware.
- Dez benchmarks: número de testes de conversão de documentos usados para comparar os modelos. O 2B lidera em precisão nesse conjunto.
- 2.000 milhões de parâmetros no 2B e 500 milhões no 500M, conforme os dados do gráfico. Parâmetros são os pesos aprendidos pelo modelo. Mais parâmetros costumam pedir mais memória e processamento, o que ajuda a explicar a diferença de velocidade.
- Apache 2.0: licença aberta sob a qual os dois modelos foram publicados. Ela define o que você pode fazer com o modelo.

Fonte: <https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models>

## O que muda para você

Exemplo: imagine uma pasta com milhares de relatórios financeiros cheios de tabelas, além de páginas simples de texto. Com a conversão estruturada, as tabelas continuam tabelas na saída, e você pode pedir só as tabelas para alimentar uma planilha ou uma busca. Com o 500M, as páginas simples passam rápido, e as densas recebem mais atenção. Se a precisão nas tabelas for o mais importante, o 2B é a opção natural.

Na prática, a mudança está na escolha. Se o seu gargalo é volume, o 500M tende a encurtar o processamento de forma direta. Se o seu gargalo é fidelidade em documentos difíceis, o 2B é o mais preciso dos dois.

Fonte: <https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models>

## O que fazer hoje

1. Instale a biblioteca Transformers com o comando pip install transformers no seu ambiente Python. Resultado esperado: o pacote transformers fica disponível para importar.
2. Abra os repositórios oficiais dos modelos no Hugging Face: ibm-granite/granite-docling-v2-500m e ibm-granite/granite-docling-v2-2b. Resultado esperado: você chega à página oficial de cada modelo.
3. Escolha o modelo pelo seu caso. Use o 500M para coleções grandes e o 2B quando a precisão for a prioridade. Resultado esperado: você sabe qual dos dois testar primeiro.
4. Converta um lote pequeno de páginas reais do seu acervo e meça quantas páginas saem por segundo. Resultado esperado: você tem um número seu para comparar com o do anúncio, no seu hardware.

Fonte: <https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models>

## O que conferir

Os resultados dos benchmarks não são comparáveis aos publicados nos benchmarks originais. A equipe revisou o gabarito dos benchmarks públicos, por isso as notas mudam de escala. Compare os dois modelos entre si, dentro do mesmo conjunto de testes.

O 2B é o mais preciso, e o 500M fica perto dele. Não leia isso como se os dois fossem iguais. A diferença de precisão existe, e o ganho do 500M está na velocidade.

A velocidade de 18,49 páginas por segundo vale para uma única GPU. Não aplique esse número a outro hardware sem medir no seu.

Os dois modelos são abertos sob a licença Apache 2.0. Leia a licença antes de usar os modelos em um produto.

As variantes Flash, 2B Flash e 500M Flash, têm a mesma precisão e são mais rápidas. Elas aparecem no Docling for IBM watsonx e no Docling for IBM watsonx Software, e não são apresentadas como abertas.

Fonte: <https://arxiv.org/abs/2611.37727>

## Glossário

- DocLang: formato aberto que guarda o tipo, a posição e a ordem de leitura de cada elemento de um documento.
- Modelo de visão e linguagem (VLM): modelo que recebe imagem e texto e gera texto como saída, como a página convertida em Markdown.
- GPU: placa de processamento gráfico, muito usada para acelerar modelos de IA.
- Benchmark: conjunto padronizado de testes usado para comparar modelos.
- Parâmetro: peso aprendido pelo modelo durante o treino. Mais parâmetros costumam exigir mais memória e processamento.
- OCR: reconhecimento óptico de caracteres, a leitura de texto a partir de uma imagem.
- RAG: técnica em que um sistema busca trechos de documentos antes de gerar a resposta.
- Markdown: formato de texto simples com marcações para títulos, listas e tabelas.
- Apache 2.0: licença de software aberto que define o uso, a cópia e a modificação do código.

## Para onde ir depois

O próximo passo é testar os dois modelos no seu próprio acervo, com as páginas que você de fato converte. Use o 500M para medir volume e o 2B para medir precisão nas páginas mais difíceis, como tabelas e fórmulas.

Para aprofundar, leia o relatório técnico Granite Docling V2 (arXiv:2611.37727), que descreve como os modelos foram construídos, incluindo o treino em quatro etapas e o roteador de densidade. A página Granite Docling V2 Playground permite testar os modelos. O Docling Benchmark Explorer mostra como eles se comparam. A documentação do Docling está em docling.ai.

Fonte: <https://arxiv.org/abs/2611.37727>

## Além do vídeo

- Variantes Flash: 2B Flash e 500M Flash entregam a mesma precisão com mais velocidade, no Docling for IBM watsonx e no Docling for IBM watsonx Software.
- Treino em quatro etapas: alinhamento visão-linguagem por legendagem, pré-treino de documentos, ajuste fino supervisionado e aprendizado por reforço com recompensas verificáveis.
- Aprendizado por reforço do Granite Docling V2: atribuição de crédito em nível de elemento, rollouts condicionados a prefixo e um portão de validade.
- Formatos de saída: a mesma conversão sai em Markdown, HTML ou JSON, e é possível pedir só tabelas, só fórmulas ou só texto.
- Serving de alto desempenho: o vLLM atende os modelos com alta velocidade, e o MLX-VLM roda no Apple silicon.
- Avaliação nativa em DocLang: a equipe anota os benchmarks no próprio DocLang, para pontuar cada sistema pela estrutura completa da página e não por texto achatado.
- Recursos de exploração: a página Granite Docling V2 Playground e o Docling Benchmark Explorer.
