# Agnes 3.1 Pro: o arquivo certo depende da memória do PC

_2027-01-01 · noticia_

Esta apostila ensina a rodar a versão comunitária do Agnes 3.1 Pro no seu computador com o llama.cpp. Você vai entender por que parte do modelo fica no SSD, como escolher entre os arquivos 46G e 67G pela memória da máquina e o que os testes mostraram para cada um. Depois da leitura, você instala o llama.cpp na versão indicada, copia o comando da sua máquina e abre a conversa no navegador. O texto também mostra onde cada arquivo fica atrás e quais limites valem antes de confiar nas respostas.

## O fato

O Agnes 3.1 Pro é um modelo da Agnes AI voltado a programação, trabalho de escritório e uso de ferramentas. Ele lê texto e imagens e pensa antes de responder, com a opção de desligar esse modo para respostas rápidas. Tem 198 bilhões de parâmetros, que são os números internos onde o modelo guarda o que aprendeu.

Esta apostila trata de uma versão comunitária, publicada no Hugging Face em formato GGUF. A Agnes AI não a fez nem a revisou. Segundo a página do arquivo, ela roda no llama.cpp comum, sem adaptação.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Por que isso importa

Um modelo de 198 bilhões de parâmetros, nos arquivos originais de 396 GB, pesa demais para a memória de um computador pessoal. Para rodar nele, a versão comunitária comprime o modelo. Essa compressão se chama quantização: cada número passa a ser guardado com menos bits, e o arquivo encolhe.

A compressão tem um custo. Quanto mais o arquivo encolhe, mais as respostas podem se afastar das do modelo original. Por isso os testes medem o drift, que é a distância das respostas em relação à versão de 8 bits, e por isso um arquivo maior pode responder melhor que um menor. Ler os números com essa lógica evita a conclusão errada de que o menor sempre perde em tudo ou de que o maior sempre vale mais.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Como o modelo se divide entre SSD e memória

Cerca de 51 bilhões dos parâmetros ficam numa tabela de consulta no SSD, o disco do computador. Essa tabela ocupa 28,8 GB no disco e vem num download de 29 GB, igual nos dois arquivos. O restante dos parâmetros precisa caber na memória.

O llama.cpp, programa que roda o modelo, lê a tabela do SSD só quando precisa dela. Por isso a memória que você reserva para o modelo é a parte que sobra depois do que fica no disco, e não o tamanho total do arquivo.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Qual arquivo escolher

A escolha começa pela memória da máquina. O arquivo 46G é o indicado para um Mac com 64 GB; para uma placa de 24 GB com 64 GB de memória RAM, use o 67G. Com 96 GB ou mais, o indicado é o 67G, que tem menos drift e segue instruções melhor.

Os dois arquivos se diferenciam por tamanho e por qualidade. O 46G ocupa menos espaço e cabe em máquinas com 64 GB. O 67G ocupa mais, mas se sai melhor nas instruções precisas. Os downloads são de 77 GB para o 46G e de 98 GB para o 67G.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Os números de memória

![Memória total na placa de teste, com 64K de contexto e imagens: 51,0 GB e 72,0 GB.](figuras/05-os-numeros-de-memoria.png)

_Memória total na placa de teste, com 64K de contexto e imagens: 51,0 GB e 72,0 GB._

- Pesos: 46,5 GB no 46G e 67,4 GB no 67G. É o tamanho do modelo em si.
- Imagens: Cerca de 1,3 GB nos dois arquivos. Esse custo só existe quando você envia imagens; sem elas, o comando aceita a opção --no-mmproj, que poupa memória.
- Memória de trabalho: Cerca de 0,9 GB nos dois arquivos.
- Contexto de 64K: 2,1 GB nos dois. Contexto é a quantidade de texto, em tokens, que o modelo mantém na conversa ao mesmo tempo. Quanto maior o contexto, mais memória a conversa pede.
- Total medido na placa de teste, com contexto de 64K e imagens: 51,0 GB no 46G e 72,0 GB no 67G. Esse total foi medido numa placa de 96 GB, a RTX PRO 6000. As outras máquinas da tabela são cálculos.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## O que é o drift e quanto ele caiu

Drift mede o quanto as respostas de um arquivo se afastam da versão de 8 bits, que serve de referência. A medida usada é a KL divergence. Quanto menor o drift, mais parecida com a referência é a resposta, o que não garante que ela esteja certa.

O arquivo 46G tem 62% menos drift que um arquivo do mesmo tamanho feito com o quantizador padrão do llama.cpp. O arquivo padrão tem 46,6 GB, e o 46G tem 46,5 GB. Com a mesma receita, só o codificador próprio dos autores dá 60% menos drift. A medição usou 50 respostas de chat, documentos e código, somando 78.000 tokens pontuados, e comparou os arquivos com a versão de 8 bits, e não com os pesos completos.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Os resultados nos testes

![Resultados dos testes do 46G e do 67G em chamadas de ferramenta, matemática e instruções.](figuras/07-os-resultados-nos-testes.png)

_Resultados dos testes do 46G e do 67G em chamadas de ferramenta, matemática e instruções._

- Chamadas de ferramenta (BFCL): 365 de 400 no 46G e 363 de 400 no 67G. Esse teste mede se o modelo chama funções no formato pedido.
- Matemática (GSM8K): 198 de 200 no 46G e 197 de 200 no 67G, com o modo de pensar ligado. O teste traz problemas de matemática de nível escolar.
- Seguir instruções precisas (IFEval), sem o modo de pensar: 163 de 200 no 46G e 176 de 200 no 67G. Essa é a área em que o 46G fica 6 pontos abaixo da versão de 8 bits.
- Fatos escondidos em textos de 32K e 50K tokens: 16 de 16 nos dois arquivos.
- Imagens lidas corretamente: 5 de 5 nos dois arquivos.
- Velocidade de escrita numa RTX PRO 6000: 111 tokens/s no 46G e 113 tokens/s no 67G. Token é a unidade de texto que o modelo produz. O teste usou um prompt de 4.000 tokens e uma resposta de 256 tokens, com o llama.cpp b13186, com tudo na placa.
- Respostas sem fim, que não pararam até o limite de tamanho: 4 de 800 no 46G e 1 de 800 no 67G.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Limites que valem antes de confiar

O 46G segue instruções precisas com menos confiança que o 67G quando o modo de pensar está desligado. Essa é a diferença que mais pesa para quem precisa de respostas que obedeçam a um formato exato.

Os quatro casos de resposta sem fim do 46G apareceram no teste de instruções, com o modo de pensar desligado. Com o modo de pensar ligado, nenhum caso apareceu em 600 respostas.

Os testes de chamada de ferramenta foram feitos de forma isolada, uma chamada por vez, e não em execuções longas de agente. O arquivo também não tem modelo de rascunho para acelerar a saída.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Instalar o llama.cpp

O llama.cpp é o programa que roda o modelo no seu computador. Ele está no repositório oficial do projeto, em github.com/ggml-org/llama.cpp. Para o modelo, a versão precisa ser a b13186 ou mais nova. Apps construídos sobre o llama.cpp também precisam de versão recente.

No macOS ou no Linux, instale com a linha abaixo. No Windows, use a linha irm https://llama.app/install.ps1 | iex no PowerShell. Você também pode baixar binários prontos na página de releases do repositório, onde fica a release b13186.

```
curl -LsSf https://llama.app/install.sh | sh
```

Fonte: <https://github.com/ggml-org/llama.cpp>

## Comando para Mac com 64 GB

Em um Mac com 64 GB, use o arquivo 46G com contexto de 64K. Antes de rodar, feche os outros apps grandes, porque essa máquina fica com pouco espaço de sobra.

```
llama-server -hf Me-Daniel/Agnes-3.1-Pro-GGUF:46G -c 65536 --jinja
```

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Comando para Mac com 96 GB

Em um Mac com 96 GB, use o arquivo 67G com contexto de 64K. Para outras máquinas, veja a seção seguinte, que traz os comandos com contexto de 128K.

```
llama-server -hf Me-Daniel/Agnes-3.1-Pro-GGUF:67G -c 65536 --jinja
```

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Outras máquinas

- Placa de 24 GB com 64 GB de RAM, contexto de 64K: llama-server -hf Me-Daniel/Agnes-3.1-Pro-GGUF:67G -c 65536 --jinja
- Placa de 24 GB com 64 GB de RAM, contexto de 64K: llama-server -hf Me-Daniel/Agnes-3.1-Pro-GGUF:67G -c 65536 --jinja
- Mac ou DGX Spark com 128 GB, ou placa de 96 GB, contexto de 128K: llama-server -hf Me-Daniel/Agnes-3.1-Pro-GGUF:67G -c 131072 --jinja

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Ajustes opcionais

- Respostas rápidas, sem o modo de pensar: acrescente ao comando --chat-template-kwargs '{"enable_thinking": false}'.
- Pensamento mais curto: Acrescente --chat-template-kwargs '{"reasoning_effort": "low"}'. Os níveis são low, medium e xhigh, e o padrão é xhigh.
- Sem imagens, com menos memória: acrescente --no-mmproj.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Exemplo: um Mac de 64 GB

Imagine que você tem um Mac com 64 GB e quer conversar com o modelo pelo navegador. Você baixa o arquivo 46G, fecha os outros apps grandes e roda o comando de 64 GB. Quando o servidor estiver pronto, abre a conversa no navegador.

Se quiser respostas mais rápidas, sem o modo de pensar, acrescenta o ajuste correspondente. Se uma resposta não parar, lembre que os casos sem fim do 46G apareceram com o modo de pensar desligado, no teste de instruções.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## O que fazer hoje

![Os quatro passos de O que fazer hoje, do llama.cpp ao navegador.](figuras/15-o-que-fazer-hoje.png)

_Os quatro passos de O que fazer hoje, do llama.cpp ao navegador._

1. Instale o llama.cpp na versão b13186 ou mais nova. Resultado esperado: o llama.cpp instalado nessa versão ou em uma mais recente.
2. Escolha o arquivo pela memória: 46G para Mac com 64 GB; 67G para 96 GB ou mais, ou para placa de 24 GB com 64 GB de RAM. Resultado esperado: você sabe qual dos dois baixar.
3. Rode no terminal o comando da sua máquina. Resultado esperado: o download termina e o servidor fica pronto.
4. Abra http://localhost:9931 no navegador. Resultado esperado: a conversa abre e você pode conversar com o modelo.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## O que conferir

- Mac com 64 GB: Feche os outros apps grandes antes de rodar. Com macOS mais antigo que o 26, a memória da GPU fica em cerca de 51,5 GB e sobra meio GB. Nesse caso, use -c 32768 ou --no-mmproj.
- A medição de memória foi feita numa placa de 96 GB. As outras linhas da tabela são cálculos, e não testes nessas máquinas.
- A comparação de drift usa a versão de 8 bits como referência. Ela não compara com os pesos completos, e o drift menor não diz que a resposta esteja certa.
- Os testes de ferramenta foram isolados. Antes de usar o modelo em tarefas longas, faça o seu próprio teste com a sua tarefa.
- O codificador do arquivo 46G foi escrito pelos autores do arquivo para um tipo de quantização do llama.cpp. Não é o codificador padrão da ferramenta.
- Licença: Qwen Community License 1.0, como a do modelo original. Ela permite uso livre, com termos extras para grandes empresas e para quem oferece o modelo como serviço.
- Versão do llama.cpp: B13186 ou mais nova. Apps construídos sobre o llama.cpp também precisam de versão recente.

Fonte: <https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF>

## Glossário

- GGUF: Formato de arquivo que o llama.cpp abre para rodar o modelo no computador.
- Parâmetro: Número interno em que o modelo guarda o que aprendeu.
- Quantização: Compressão do modelo, com menos bits por número, para o arquivo e a memória ficarem menores.
- Drift: Quanto as respostas se afastam da versão de 8 bits, usada como referência.
- KL divergence: Medida estatística de distância entre duas distribuições de probabilidade, usada para medir o drift.
- Tabela de consulta: Parte dos parâmetros guardada no SSD e lida só quando o llama.cpp precisa.
- SSD: Disco de armazenamento do computador.
- Contexto: Quantidade de texto, em tokens, que o modelo mantém na conversa ao mesmo tempo.
- Token: Unidade de texto que o modelo lê e escreve. A velocidade é medida em tokens por segundo.
- Modo de pensar: Etapa em que o modelo raciocina antes de responder. Pode ser desligado para respostas rápidas.
- Chamada de ferramenta: Pedido que o modelo faz para usar uma função externa, no formato definido.
- Llama-server: programa do llama.cpp que sobe um servidor local para conversar pelo navegador.
- BFCL, GSM8K e IFEval: nomes dos testes citados. O primeiro mede chamadas de função, o segundo, problemas de matemática, e o terceiro, seguir instruções precisas.

## Para onde ir depois

- Abra a página do modelo no Hugging Face para ver a lista de arquivos e a tabela completa: https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF
- Leia o repositório do llama.cpp para as formas de instalação e o guia de compilação: https://github.com/ggml-org/llama.cpp
- Veja a release b13186 para a versão exigida pelo modelo: https://github.com/ggml-org/llama.cpp/releases/tag/b13186
- Pratique com o arquivo da sua memória em três usos para os quais o modelo foi indicado: programação, escritório e chamadas de ferramenta.

## Além do vídeo

- Receita do 46G: As matrizes de gate e up dos especialistas ficam em cerca de 2,5 bits (IQ2_S), e nas camadas 20 a 31 em cerca de 1,6 bits (IQ1_S). As três primeiras e as duas últimas camadas mantêm as matrizes down em 4,5 bits (IQ4_NL). Nas camadas 20 a 31, alguns pesos foram arredondados juntos, para que os erros se anulem em parte.
- Receita do 67G: Matrizes gate e up em cerca de 3 bits (IQ3_XXS, com a primeira e a última camada em IQ4_XS) e matrizes down em 4,5 bits (IQ4_NL).
- Desde 1º de janeiro de 2027, algumas camadas do meio do 67G foram arredondadas de outro jeito, com 3% menos drift que a primeira versão, no mesmo tamanho.
- Em 21 casos de teste, o llama.cpp gerou o mesmo texto e os mesmos tokens que o transformers a partir do chat template.
- A versão de 8 bits é grande demais para uma placa e lenta. Ela respondeu metade das tarefas, e a comparação mostra só essa metade.
- Antes da publicação, cada arquivo precisou passar por limites fixos: 50 chamadas de ferramenta, 100 outras tarefas de matemática, 60 respostas escritas, textos longos e imagens. Nas 800 tarefas juntas, o 46G precisou ficar a até 5 pontos do 67G, e o novo 67G, a até 2,5 pontos do antigo.
- Mac de 64 GB com macOS 26: a GPU recebe cerca de 55,7 GB.
- Mac de 96 GB: A GPU recebe cerca de 77 GB por padrão. Com 256K de contexto e o 67G, seriam cerca de 78 GB, o que é demais para essa máquina.
