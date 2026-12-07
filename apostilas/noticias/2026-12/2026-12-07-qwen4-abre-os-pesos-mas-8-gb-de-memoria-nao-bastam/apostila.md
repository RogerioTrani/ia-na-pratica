# Qwen4 abre os pesos, mas 8 GB de memória não bastam

_2026-12-07 · noticia_

Este material explica o que o Qwen4-35B-A3B exige para rodar, a partir do lançamento de 4 de dezembro de 2026, com pesos abertos sob licença Apache 2.0. Você vai entender a diferença entre o tamanho total do modelo e o que entra em ação a cada token. Também vai ver por que a memória decide se o arquivo carrega na sua máquina. Ao final, você saberá comparar a memória do seu computador com o tamanho dos arquivos citados e decidir se vale testar localmente ou em um servidor alugado.

## O fato

Em 4 de dezembro de 2026, a Alibaba publicou o Qwen4-35B-A3B, o primeiro modelo da linha Qwen 4 com pesos abertos. Pesos são os arquivos que fazem o modelo funcionar. Quando eles são abertos, qualquer pessoa pode baixá-los e rodar o modelo, sem depender de um serviço online.

O modelo aceita texto, imagem e vídeo na entrada. Ele também tem versões no formato GGUF nas variantes Q4_K_M, Q6_K e Q8_0, que são as mais comuns para rodar modelos em computadores pessoais.

Fonte: <https://huggingface.co/blog/qwen4>

## Por que isso importa

Um modelo de IA com pesos abertos muda a forma de testar. Sem pesos abertos, você usa o modelo pelo site ou pela API de quem o publicou. Com pesos abertos, você pode baixar o arquivo e rodar na sua própria máquina ou em um servidor que você controla.

Mas abrir os pesos não garante que o modelo rode no seu computador. O que decide isso é a memória disponível. O modelo precisa carregar o arquivo inteiro na memória para funcionar, e um arquivo grande exige memória grande. Por isso, a pergunta prática é sempre quanto o arquivo ocupa e quanto a sua máquina tem livre.

## Licença Apache 2.0

O Qwen4-35B-A3B foi publicado sob a licença Apache 2.0. Essa é uma licença permissiva: ela permite que o arquivo seja baixado e usado por qualquer pessoa, sem precisar pedir permissão à Alibaba.

Na prática, isso significa que quem quer testar o modelo não fica preso a um serviço online. Você escolhe onde rodar, seja na sua máquina, seja em um servidor alugado. A licença define o uso permitido, e vale a pena lê-la antes de usar o modelo em um projeto.

## Entrada de texto, imagem e vídeo

O Qwen4-35B-A3B aceita três tipos de entrada: texto, imagem e vídeo. Isso quer dizer que você pode enviar ao modelo uma pergunta escrita, uma foto ou um trecho de vídeo, desde que a ferramenta que você usa para rodá-lo suporte esses formatos.

Modelos que aceitam mais de um tipo de entrada costumam ser mais pesados. A entrada de imagem e vídeo aumenta o que o modelo precisa processar, então o consumo de memória não depende só do tamanho do arquivo baixado.

Fonte: <https://huggingface.co/blog/qwen4>

## Parâmetros e o que entra em ação a cada token

Parâmetros são os valores internos que o modelo aprende durante o treino. Quanto mais parâmetros, mais capacidade de guardar padrões o modelo tem, e maior costuma ser o arquivo. Token é cada pedaço de texto que o modelo processa, que pode ser uma palavra inteira, parte de uma palavra ou um sinal de pontuação.

O Qwen4-35B-A3B tem cerca de 35 bilhões de parâmetros principais. A cada token, porém, entram em ação cerca de 3,8 bilhões deles. Essa diferença reduz o cálculo feito por token, mas não reduz o arquivo: o modelo inteiro ainda precisa estar carregado para ser usado.

Além dos parâmetros principais, o blog cita cerca de 20,5 bilhões de parâmetros de embedding. Embedding é a parte que transforma os tokens em números que o modelo consegue processar. Somando tudo, o total fica perto de 56 bilhões.

Fonte: <https://huggingface.co/blog/qwen4>

## Os números

![Os 35 bilhões de parâmetros principais contra os 3,8 bilhões ativos a cada token.](figuras/06-os-numeros.png)

_Os 35 bilhões de parâmetros principais contra os 3,8 bilhões ativos a cada token._

Os números abaixo aparecem em fontes diferentes, e cada um vale só para o que mede. Leia cada um com a sua unidade e a sua origem.

- 35 bilhões de parâmetros principais: quantidade de valores internos do modelo, segundo o blog oficial da Hugging Face. Não é o número usado a cada token.
- 3,8 bilhões de parâmetros ativos por token: quantos entram em ação a cada pedaço de texto processado. Mostra o cálculo por token, não o tamanho do arquivo.
- 20,5 bilhões de parâmetros de embedding: parte ligada à transformação dos tokens em números. Entra na soma do total, segundo o blog oficial.
- 56 bilhões no total: soma dos parâmetros principais com os de embedding. É o tamanho do modelo, não a memória que você usa a cada token.
- 80 GB: memória da H100, placa de datacenter citada nos exemplos do blog oficial. Mostra o tipo de máquina usada pelos exemplos oficiais.
- 141 GB: memória da H200, outra placa de datacenter citada nos exemplos do blog oficial.
- Cerca de 36 GB: tamanho do arquivo de 4 bits, segundo repositórios da comunidade. Não é número da Alibaba nem do blog oficial.
- Cerca de 19 GB: tamanho do arquivo de 1 bit, publicado por um repositório da comunidade. Esse repositório marcou os próprios arquivos como reprovados nos testes dele.
- 8 GB: memória da máquina comum usada como referência. Com essa memória, nenhum dos dois arquivos citados cabe.

Fonte: <https://huggingface.co/blog/qwen4>

## Por que a memória decide

![Memória das placas H100 (80 GB) e H200 (141 GB), usadas como exemplo no blog oficial.](figuras/07-por-que-a-memoria-decide.png)

_Memória das placas H100 (80 GB) e H200 (141 GB), usadas como exemplo no blog oficial._

Quando um modelo roda, ele precisa ter os seus pesos na memória para acessá-los rapidamente. Se o arquivo é maior que a memória disponível, o carregamento não acontece, e o modelo não roda. Por isso, comparar o tamanho do arquivo com a memória é o primeiro teste.

O blog oficial mostra exemplos rodando em placas de datacenter, como a H100 de 80 GB e a H200 de 141 GB. Essas placas são pensadas para servidores, e não para computadores comuns. Ele não informa a memória mínima para rodar o modelo em uma máquina pessoal.

Repositórios da comunidade indicam que o arquivo de 4 bits fica perto de 36 GB. Em uma máquina de 8 GB, esse arquivo não cabe. O arquivo de 1 bit, de cerca de 19 GB, também não cabe, e ainda assim ficaria longe de funcionar bem em 8 GB.

Fonte: <https://huggingface.co/blog/qwen4>

## Versões GGUF e compressão em bits

GGUF é um formato de arquivo usado para rodar modelos em computadores pessoais. O Qwen4-35B-A3B tem versões nesse formato chamadas Q4_K_M, Q6_K e Q8_0. Os números nesses nomes indicam o nível de compressão aplicado aos pesos.

Compressão em bits, também chamada de quantização, reduz quantos bits cada número do modelo ocupa. Com menos bits, o arquivo fica menor e exige menos memória. O custo costuma ser perda de qualidade nas respostas, e quanto mais forte a compressão, maior tende a ser essa perda.

Por isso, o arquivo de 1 bit, o menor citado, é o mais leve, mas também é o de maior risco. O repositório que o publicou marcou esses próprios arquivos como reprovados nos testes dele.

Fonte: <https://huggingface.co/blog/qwen4>

## O que muda para você

![Memória de 8 GB comparada aos arquivos de 36 GB e 19 GB: nenhum deles cabe.](figuras/09-o-que-muda-para-voce.png)

_Memória de 8 GB comparada aos arquivos de 36 GB e 19 GB: nenhum deles cabe._

Exemplo: imagine que você tem um computador com 8 GB de memória e quer testar o Qwen4-35B-A3B. O arquivo de 4 bits tem cerca de 36 GB, e o de 1 bit tem cerca de 19 GB. Nos dois casos, o arquivo é maior que a memória da máquina, então ele não carrega.

Nesse cenário, a decisão é simples. Você não precisa baixar dezenas de gigabytes para descobrir que o modelo não roda. Antes do download, compare a memória com o tamanho do arquivo. Se a diferença for grande, o teste precisa ir para um equipamento com mais memória, como um servidor alugado.

## O que fazer hoje

1. Veja quanta memória livre a sua máquina tem agora. Resultado esperado: um número em GB que você vai comparar com o tamanho do arquivo.
2. Compare esse número com o arquivo que pretende baixar: cerca de 36 GB na versão de 4 bits ou cerca de 19 GB na versão de 1 bit. Resultado esperado: se o arquivo for maior que a memória, ele não carrega na máquina.
3. Se a memória não couber o arquivo, não baixe o modelo para testar localmente. Resultado esperado: você evita baixar um arquivo que não vai carregar.
4. Se quiser testar agora, alugue um servidor com placa mais potente, na faixa das placas de datacenter citadas no blog, como a H100 de 80 GB. Resultado esperado: o arquivo de cerca de 36 GB cabe na memória da placa e o teste acontece fora da sua máquina.

## O que conferir

Antes de confiar nos números e nos arquivos, separe o que é fato do que é estimativa. O anúncio oficial traz os parâmetros e os exemplos de execução. Os tamanhos de 36 GB e 19 GB vêm de repositórios da comunidade, e não da Alibaba nem do blog oficial.

- O blog oficial não informa a memória mínima para rodar o modelo em uma máquina pessoal. Os tamanhos de arquivo citados são estimativas da comunidade.
- O arquivo de 1 bit foi marcado como reprovado nos testes pelo próprio repositório que o publicou. Compressão forte costuma reduzir a qualidade das respostas.
- Os 3,8 bilhões de parâmetros ativos por token reduzem o cálculo por token. Eles não reduzem o arquivo que precisa caber na memória.
- O total de cerca de 56 bilhões inclui os parâmetros de embedding. Não é o número de parâmetros usados a cada token.
- O repositório GGUF citado é da comunidade e não é oficial. Antes de baixar, confirme na página oficial do modelo que o endereço corresponde ao lançamento da Alibaba.
- A licença Apache 2.0 é permissiva, mas leia o texto da licença antes de usar o modelo em um projeto.

## Glossário

- Pesos: os valores aprendidos pelo modelo, guardados em arquivos que permitem rodá-lo.
- Pesos abertos: pesos publicados para que qualquer pessoa possa baixar e usar.
- Parâmetros: valores internos que o modelo ajusta durante o treino.
- Token: pedaço de texto processado pelo modelo, como uma palavra ou parte dela.
- Embedding: transformação dos tokens em números que o modelo consegue processar.
- Licença Apache 2.0: licença permissiva que permite baixar e usar o arquivo sem pedir permissão ao autor.
- GGUF: formato de arquivo usado para rodar modelos em computadores pessoais.
- Quantização: compressão que reduz quantos bits cada número do modelo ocupa, diminuindo o arquivo e podendo reduzir a qualidade.
- H100 e H200: placas de datacenter, feitas para servidores, citadas nos exemplos oficiais.

## Para onde ir depois

- Leia o blog oficial da Hugging Face sobre o Qwen4 para ver os detalhes do lançamento e os exemplos de execução.
- Abra a página oficial do modelo Qwen4-35B-A3B e confira a licença antes de baixar qualquer arquivo.
- Pratique a comparação: meça a memória livre da sua máquina e anote o tamanho de cada arquivo citado. Repita a conta sempre que um modelo novo for lançado.
- Quando for testar, comece pelo arquivo menor que cabe na sua memória, e não pelo maior que promete mais qualidade.
