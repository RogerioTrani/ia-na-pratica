# Busque dentro de foto, áudio e vídeo sem pagar API

_2026-12-12 · tutorial_

Esta apostila ensina a rodar o EmbeddingGemma 2 no Google Colab, com GPU T4 e pesos abertos, sem chave de API. Você vai testar a matemática de vetores com texto e imagem, montar uma busca de imagens com FAISS e cruzar áudio, imagem e vídeo no mesmo espaço de 768 dimensões. Ao final, você sabe conferir se a busca funcionou, entende por que o prompt de tarefa e a GPU importam e sabe reduzir o vetor para 128 dimensões ou carregar só a parte de texto do modelo.

## O que você terá no fim

No fim desta apostila você terá um notebook rodando no Google Colab com o EmbeddingGemma 2, modelo de embeddings multimodal da Google DeepMind. Ele converte texto, imagem, áudio e vídeo em vetores de 768 dimensões, todos no mesmo espaço, o que permite comparar formatos diferentes.

Você vai fazer buscas que cruzam formatos: uma frase encontrando um som, uma imagem encontrando outra imagem, um clipe de voz encontrando um vídeo. Também vai montar uma busca de imagens com FAISS e entender duas alavancas de custo, que são reduzir a dimensão do vetor e carregar só a parte de texto do modelo.

O modelo tem pesos abertos e licença Apache 2.0. Os pesos são baixados uma vez por sessão e o cálculo acontece no runtime do Colab, sem chave de API e sem custo por consulta.

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Como isso funciona

![Texto, imagem, áudio e vídeo chegam ao mesmo espaço vetorial e podem ser comparados entre](figuras/02-como-isso-funciona.png)

_Texto, imagem, áudio e vídeo chegam ao mesmo espaço vetorial e podem ser comparados entre_

Um embedding é um vetor de números que representa o conteúdo de um texto, de uma imagem, de um áudio ou de um vídeo. Cada vetor é um ponto em um espaço com 768 dimensões, ou seja, 768 coordenadas. Quando dois conteúdos têm sentido parecido, seus pontos ficam próximos nesse espaço.

Para comparar dois pontos, o cálculo usado é a similaridade de cosseno. Ela dá uma nota de proximidade entre os dois vetores: quanto mais alinhados estão, maior a nota. Com um único espaço, a mesma régua serve para comparar texto com texto, texto com imagem, imagem com áudio e vídeo com áudio. Por isso você não precisa de uma ponte diferente para cada par de formatos.

O modelo também recebe um prompt de tarefa, uma instrução curta que vem antes do conteúdo, como em task: search result | query: seguido da consulta. A mesma frase, com outra instrução, gera outro vetor e, portanto, outra posição no espaço. Se você indexa e consulta de formas diferentes, a nota da busca muda e pode piorar sem motivo aparente. Por isso o notebook deixa o prompt explícito em cada célula.

## Antes de começar

Você precisa de uma conta Google logada, de um navegador com internet e de espaço para o download do modelo. O Colab baixa os pesos do Hugging Face, então a conexão precisa estar ativa na primeira execução.

Não é preciso instalar nada na sua máquina nem criar chave de API. O ambiente, as dependências e o notebook já vêm prontos no link oficial do guia, que você abre direto no navegador.

```
https://colab.research.google.com/drive/1U-qs9RqjAHjPM0xuQsRCTlAcHLbmCpMe?usp=sharing
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Passo a passo

![Quatro passos iniciais: abrir o notebook, escolher a GPU T4, rodar o setup e baixar o mode](figuras/04-passo-a-passo.png)

_Quatro passos iniciais: abrir o notebook, escolher a GPU T4, rodar o setup e baixar o mode_

1. abra o notebook do guia no Google Colab pelo link oficial do repositório (github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide). Resultado esperado: o notebook abre com todas as células visíveis e ainda sem execução.
2. no menu, escolha Runtime → Change runtime type → T4 GPU. Resultado esperado: a barra do runtime mostra a GPU selecionada e as células têm placa disponível.
3. rode a célula de setup, sem digitar nada. Resultado esperado: a saída termina limpa e as células seguintes conseguem importar as bibliotecas.
4. rode a célula que baixa o modelo. Resultado esperado: o progresso do download completa e o modelo aparece carregado na saída.
5. rode a célula de aritmética de texto. Resultado esperado: a célula calcula a nota de similaridade entre o vetor resultante e o vetor de queen.
6. rode a célula com o prompt de tarefa e compare as saídas das duas versões. Resultado esperado: a célula mostra a instrução aplicada antes do texto seguir para o modelo.
7. rode a seção que cruza cada foto com as legendas possíveis. Resultado esperado: as notas por par aparecem, com a legenda correta no topo.
8. rode a aritmética de imagens. Resultado esperado: o vizinho mais próximo depois da subtração é outra imagem, não a original.
9. rode a seção que monta a busca de imagens com FAISS sobre o Tiny ImageNet e faça uma consulta com uma foto sua. Resultado esperado: a consulta devolve as imagens mais parecidas do catálogo. Se a consulta voltar vazia, rode antes a célula que monta o índice.
10. rode a célula que agrega texto e imagem de um mesmo post em um vetor único e faça uma consulta com uma frase. Resultado esperado: os posts aparecem separados por sentido, como modelo de IA, signo e missão da NASA.
11. rode a consulta escrita em texto que devolve áudio. Resultado esperado: os trechos de áudio aparecem ordenados pela nota de similaridade.
12. use uma imagem como consulta de áudio. Resultado esperado: o som mais próximo da imagem volta no topo, com a nota de proximidade.
13. use um clipe de voz como consulta de vídeo. Resultado esperado: o vídeo correspondente aparece primeiro, junto dos quadros que entraram na conta.
14. rode a célula de dimensionalidade com 128 dimensões. Resultado esperado: a mesma consulta volta com vetores menores e ranking comparável.
15. rode a célula de carregamento só de texto. Resultado esperado: a saída do carregamento reporta menos parâmetros que o modelo completo.

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Instalar as dependências

A primeira célula do notebook instala tudo o que ele precisa: a biblioteca que carrega o modelo, a de inferência na placa, o índice de busca rápida, a decodificação de áudio e a de vídeo. Você não precisa digitar nada.

A ordem importa. Se uma célula adiante reclamar de biblioteca faltando, a etapa de instalação foi pulada. Rode a célula de setup de novo, do começo, e confirme que a saída termina limpa antes de seguir.

```
!pip install -q -U sentence-transformers transformers torch faiss-cpu librosa av scikit-learn datasets matplotlib Pillow
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Vetores de texto

O primeiro experimento é a clássica conta com palavras: rei menos homem mais mulher. O código calcula o vetor de cada palavra, faz a soma e a subtração no espaço e compara o resultado com o vetor de queen pela similaridade de cosseno.

O ponto a entender é que o modelo não guarda palavras como texto, guarda posições. Se a operação cai perto de queen, o espaço organizou os conceitos de forma coerente. A nota de similaridade na saída da célula mostra essa proximidade.

```
from sentence_transformers import SentenceTransformer, util
model = SentenceTransformer("google/embeddinggemma-2")
emb_king = model.encode("king")
emb_man = model.encode("man")
emb_woman = model.encode("woman")
emb_queen = model.encode("queen")
result = emb_king - emb_man + emb_woman
score = util.cos_sim(result, emb_queen)
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Prompt de tarefa

Nesta célula, a consulta e o documento recebem prompts diferentes: encode_query para a consulta e encode_document para o documento. O prompt de tarefa aparece explicitamente antes do conteúdo, e não escondido dentro de uma função pronta.

Rode a célula e compare a nota com a versão sem o prompt. Se a busca piorar ao misturar as instruções, a diferença aparece aqui antes de chegar aos outros formatos.

```
query_emb = model.encode_query("task: search result | query: What is multimodal embedding?")
doc_emb = model.encode_document("title: EmbeddingGemma 2 | text: EmbeddingGemma 2 maps text, image, audio, and video into a 768-dimensional space.")
similarity = util.cos_sim(query_emb, doc_emb)
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Imagem com texto

Nesta seção, cada foto é convertida no mesmo espaço em que o texto já estava. A imagem não passa por legenda antes de virar número: ela entra direto no espaço de 768 dimensões.

Por isso é possível achar uma foto escrevendo uma frase, sem legenda humana no arquivo. A saída mostra a nota de cada par imagem e legenda, e a legenda correta deve aparecer no topo.

```
from PIL import Image
img = Image.open("images/sample.jpg")
img_emb = model.encode(img)
text_embs = model.encode(["a photo of a cat", "a photo of a dog"])
scores = util.cos_sim(img_emb, text_embs)
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Aritmética de imagens

A mesma conta de vetores funciona com imagens: rei menos coroa mais homem, com cada imagem convertida em vetor. Funciona pelo mesmo motivo do texto: cada direção do espaço pode carregar um pedaço de significado.

Quando a subtração funciona, o vizinho mais próximo do resultado é a imagem esperada e não a original. Isso mostra que a operação mexeu na posição do vetor, e não apenas na legenda. Na prática, você ajusta o resultado de uma busca somando e retirando conceitos, sem treinar nada.

```
img_king = model.encode(Image.open("images/king.png"))
img_crown = model.encode(Image.open("images/crown.png"))
img_man = model.encode(Image.open("images/man.png"))
result_img = img_king - img_crown + img_man
score = util.cos_sim(result_img, img_man)
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Busca de imagens e posts combinados

A busca de imagens usa o FAISS, biblioteca de busca por vizinho mais próximo. O catálogo de exemplo é o Tiny ImageNet, um conjunto de fotos organizado por classe. Os vetores são preparados de uma vez, e cada consulta é respondida sem percorrer o catálogo item por item.

O custo de montar o índice é pago uma vez. Depois, cada consulta é barata, e esse é o desenho de um serviço real. Ao enviar uma foto sua, a busca deve devolver imagens da mesma classe se o índice estiver funcionando.

Em posts de rede social, texto e imagem costumam aparecer juntos. O notebook agrega os dois em um embedding único, com as mesmas 768 dimensões do texto puro. O exemplo usa cinco posts que citam Gemini em contextos diferentes, como modelo de IA, signo e missão da NASA. Uma consulta com frase deve separar esses sentidos no ranking, sem treinar um classificador.

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Áudio com texto e imagem

Antes de qualquer comparação com áudio, o notebook decodifica o arquivo e reamostra a gravação para 16 kHz, com sr=16000 na chamada. Sem essa padronização, a forma de onda chega diferente do que o modelo espera e o vetor sai deslocado.

A consulta escrita em texto procura o som mais próximo da frase. O mesmo espaço permite inverter a direção: uma imagem como consulta devolve o som que caiu mais perto dela. Isso prova que a busca não é um filtro por tipo de arquivo, e sim uma comparação de grandezas no mesmo espaço. Leia a nota de similaridade, não só a ordem da lista: um valor alto confirma que os vetores se aproximaram.

```
import librosa
audio, sr = librosa.load("audios/sound.wav", sr=16000)
text_emb = model.encode_query("task: search result | query: sound of waves crashing")
audio_emb = model.encode({"audio": audio, "sampling_rate": sr})
score = util.cos_sim(text_emb, audio_emb)
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Vídeo a partir de áudio

Nesta seção, um clipe de voz é usado como consulta e o índice devolve o vídeo correspondente. As três direções de busca aparecem: texto achando vídeo, áudio achando vídeo e vídeo achando vídeo.

Por baixo, o notebook decodifica o vídeo em quadros, porque o modelo não recebe o vídeo cru. Cada quadro é embutido e os quadros são agregados em um vetor só, do mesmo tamanho dos vetores dos outros formatos. A busca por áudio compara então a posição do som com a posição visual desse conjunto de quadros.

A célula de quadros mostra exatamente o que entrou na conta. Isso ajuda a depurar um resultado estranho, porque revela o que o modelo de fato usou.

```
audio_q, sr = librosa.load("audios/query.wav", sr=16000)
audio_q_emb = model.encode({"audio": audio_q, "sampling_rate": sr})
video_emb = model.encode("videos/clip.mp4")
score = util.cos_sim(audio_q_emb, video_emb)
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Reduzir dimensões com MRL

![Com truncate_dim=128, o vetor de 768 dimensões passa a ter 128 dimensões.](figuras/13-reduzir-dimensoes-com-mrl.png)

_Com truncate_dim=128, o vetor de 768 dimensões passa a ter 128 dimensões._

MRL é a sigla de Matryoshka Representation Learning, técnica que treina o vetor para que os primeiros pedaços carreguem a informação mais importante. Com o parâmetro truncate_dim=128, o vetor de 768 dimensões é reduzido para 128.

O efeito direto é no armazenamento. Em um índice com milhões de itens, vetores menores ocupam bem menos disco e memória. A contrapartida é a perda de refinamento: um vetor menor separa os conteúdos com menos precisão. Por isso, compare o ranking nas duas larguras e veja quantas posições mudam no topo antes de decidir.

```
model_128 = SentenceTransformer("google/embeddinggemma-2", truncate_dim=128)
emb_128 = model_128.encode("Texto com vetor reduzido de 768 para 128 dimensões")
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Carregar só a parte de texto

Se o projeto lida só com texto, o carregamento seletivo traz apenas a parte de texto do modelo, com 270 milhões de parâmetros, contra os 740 milhões do pacote completo. Isso mostra que os trechos que leem imagem e áudio são partes separadas da rede.

Com menos parâmetros carregados sobra mais memória, o que ajuda em uma máquina modesta. Confira na saída da célula quantos parâmetros foram reportados: esse número mostra que o carregamento veio parcial.

```
text_only_model = SentenceTransformer("google/embeddinggemma-2", model_kwargs={"text_only": True})
text_emb = text_only_model.encode("Carregando apenas o backbone de texto de 270M parâmetros")
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Exemplo completo

Exemplo: você tem um acervo com fotos, áudios e vídeos, e quer achar o trecho certo sem lembrar o nome do arquivo. Primeiro, você indexa os vídeos com o modelo. Depois, grava um clipe de voz com a fala que procura e usa esse áudio como consulta.

O índice devolve o vídeo correspondente no topo, junto com os quadros que entraram na conta. Se o resultado parecer estranho, a célula de quadros mostra o que o modelo olhou. Para reduzir o custo de armazenamento desse acervo, você pode testar a dimensão de 128 e comparar o ranking antes de adotá-la.

## Teste de pronto

- [ ] O vídeo correspondente volta no topo quando a consulta é um clipe de voz.
- [ ] Uma frase de texto encontra um som, e a saída mostra a nota de similaridade de cosseno de cada par.
- [ ] Uma imagem encontra outra imagem, e a nota aparece na saída.
- [ ] A margem entre o primeiro e o segundo resultado é visível. Margem apertada indica que o acervo ainda não separa bem aqueles conteúdos.
- [ ] Os três cruzamentos passam: texto com som, imagem com som e áudio com vídeo.

```
# Consulta cruzada validando similaridade cosseno no mesmo espaço de 768 dimensões
q_emb = model.encode_query("task: search result | query: consulta multimodal")
target_emb = model.encode("videos/clip.mp4")
print(util.cos_sim(q_emb, target_emb))
```

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Erros comuns e cuidados

- Escolha a GPU antes de rodar as células. Se a sessão já tinha células rodando, a sessão antiga continua sem placa: troque o runtime e execute tudo de novo.
- Se alguma célula reclamar de biblioteca faltando, rode a célula de setup de novo, do começo, porque a ordem garante que cada bloco ache o anterior.
- Na primeira execução, a barra de download pode parecer parada por alguns minutos. É o download dos pesos do Hugging Face, então espere antes de rodar as células seguintes.
- Resultado embaralhado costuma indicar runtime sem placa ou consulta sem o prompt de tarefa. São os dois pontos de base para conferir primeiro.
- Quem indexa e consulta no mesmo script costuma errar no prompt de tarefa e vê a busca piorar sem entender o motivo. Use o mesmo formato nas duas pontas.
- Vetor de 128 dimensões perde refinamento. Compare o ranking nas duas larguras antes de decidir.
- Se depois do carregamento só de texto você precisar de imagem ou áudio, recarregue o modelo inteiro.
- Não conclua pela primeira posição. Olhe a nota e a margem em relação ao segundo colocado.
- O modelo tem pesos abertos e licença Apache 2.0, e o arquivo fica no seu runtime. Não há chave de API nem custo por consulta, mas a sessão do Colab é temporária.

## Glossário

- Embedding: vetor de números que representa o conteúdo de um texto, imagem, áudio ou vídeo.
- Vetor: lista ordenada de números. Aqui, cada vetor tem 768 posições.
- Dimensão: cada posição de um vetor. O modelo usa 768 dimensões.
- Espaço vetorial: o conjunto de todos os vetores, em que a proximidade indica proximidade de sentido.
- Similaridade de cosseno: nota de proximidade entre dois vetores. Quanto mais alinhados, maior a nota.
- Parâmetros: os valores ajustáveis que o modelo aprendeu. O modelo completo tem 740 milhões.
- Pesos: os valores aprendidos pelo modelo, baixados do Hugging Face na primeira execução.
- Runtime: a máquina virtual do Colab que executa as células. A GPU fica nela.
- GPU T4: placa de vídeo que acelera o cálculo com matrizes.
- Prompt de tarefa: instrução curta antes do conteúdo, como task: search result | query:.
- MRL: Matryoshka Representation Learning, treino que deixa os primeiros pedaços do vetor com a informação mais importante.
- FAISS: biblioteca de busca por vizinho mais próximo.
- Reamostragem: troca da taxa de amostragem do áudio. Aqui, para 16 kHz.
- Multimodal: que trabalha com mais de um tipo de dado, como texto, imagem, áudio e vídeo.

## Plano de 7 dias

- Dia 1: passos 1 a 3. Abra o notebook, escolha a GPU T4 e rode a célula de setup.
- Dia 2: passos 4 e 5. Baixe os pesos e rode a aritmética de texto.
- Dia 3: passos 6 e 7. Teste o prompt de tarefa e cruze imagem com texto.
- Dia 4: passos 8, 9 e 10. Faça a aritmética de imagens, a busca com FAISS e o post combinado.
- Dia 5: passos 11 e 12. Busque áudio a partir de texto e som a partir de imagem.
- Dia 6: passos 13, 14 e 15. Busque vídeo a partir de áudio, reduza o vetor para 128 dimensões e carregue só a parte de texto.
- Dia 7: teste de pronto. Rode a consulta cruzada final e confira as margens entre os resultados.

## Para onde ir depois

- Rode o teste de pronto com um arquivo seu, e confira se ele volta perto das imagens ou dos sons da mesma categoria.
- Compare as saídas das consultas com e sem o prompt de tarefa, lado a lado, e anote onde a nota muda.
- Teste a dimensão de 128 no seu próprio acervo e leia quantas posições mudam no topo do ranking.
- Monte um índice com seus próprios vídeos e use clipes de voz como consulta para ver os quadros que o modelo usa.

Fonte: <https://github.com/fabriciocarraro/EmbeddingGemma-2-Complete-Guide>

## Além do vídeo

- Agrupamento de texto com TensorBoard, citado no repositório como parte do guia, com visualização pelo Projector.
- Guia irmão do Gemini Embedding 2, para o modelo fechado, em https://github.com/fabriciocarraro/Gemini-Embedding-2-Complete-Guide.
- Dependências pandas e numpy, listadas no repositório para manipulação de dados.
