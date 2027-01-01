# Bloodshot: a caneca da sua mesa pode virar vinheta 3D

_2027-01-01 · noticia_

Esta apostila explica o Bloodshot, um estúdio de vídeo feito em código, lançado pela Anomaly, empresa por trás do OpenCode. Você vai entender como uma cena descrita em código vira 3D, efeitos, edição e som num projeto só, e qual papel o agente de IA cumpre nesse processo. Também vai aprender a conferir uma imagem parada antes de pedir o movimento, a rodar o exemplo Celadon e a reconhecer os limites da versão 0.1.0. Depois desta leitura, você consegue instalar o Bloodshot no Mac com chip Apple e pedir ao agente um teste que confirme se tudo roda.

## O fato

A Anomaly, empresa por trás do OpenCode, publicou o Bloodshot na versão 0.1.0 em 25 de dezembro. O Bloodshot é um estúdio de filmes escrito em código: você descreve a cena num projeto e o programa monta a modelagem 3D, os efeitos, a edição e o som. O código-fonte fica no GitHub e o projeto usa a licença MIT.

Na descrição do repositório, o Bloodshot aparece como um estúdio de filmes em código, escrito na linguagem Blood. A mudança está na forma de trabalhar: a cena é um texto que o programa lê e transforma em imagem e som.

Fonte: <https://github.com/anomalyco/bloodshot>

## Por que isso importa

Quando o filme é código, cada mudança fica num arquivo de texto. Isso permite voltar a uma versão, comparar duas versões e pedir ao agente uma alteração específica, sem refazer a cena inteira.

O projeto também renderiza cada quadro de forma independente e com saída determinística. Determinístico quer dizer que a mesma entrada sempre gera o mesmo resultado. Na prática, o mesmo quadro sai com os mesmos pixels e o mesmo som, o que ajuda a verificar uma cena antes de fechar o vídeo.

Fonte: <https://github.com/anomalyco/bloodshot>

## Um estúdio com modelagem, imagem, som e edição num projeto

![Num só projeto: modelagem, traçado de caminhos, simulação, gráficos 2D, edição e som.](figuras/03-um-estudio-com-modelagem-imagem-som-e-ed.png)

_Num só projeto: modelagem, traçado de caminhos, simulação, gráficos 2D, edição e som._

O Bloodshot reúne modelagem 3D, traçado de caminhos (path tracing), simulação, gráficos de movimento 2D, composição, edição e mixagem de som num só código. Path tracing é a técnica que calcula o caminho da luz pela cena para gerar a imagem, e é ela que dá aparência de luz real às superfícies.

Cada filme compila para um binário nativo de cerca de 5 MB. Binário nativo é um programa já pronto para rodar no sistema, sem interpretador. No macOS, ele usa apenas recursos do próprio sistema. No Linux e no Windows, depende também de bibliotecas de terceiros, como FFmpeg e wgpu-native.

Fonte: <https://github.com/anomalyco/bloodshot>

## A linguagem Blood

Blood é uma linguagem de programação de uso geral, ou seja, serve para criar vários tipos de programa. Ela compila para código nativo e para WebAssembly, o formato que roda em navegadores.

O Bloodshot foi escrito em Blood e mira a versão 0.0.30 da linguagem. A própria Blood está em fase pré-alfa, com mudanças grandes previstas e sem compatibilidade garantida antes da versão 1.0. Por isso, o Bloodshot depende de uma versão específica da linguagem para funcionar.

Fonte: <https://github.com/anomalyco/blood>

## Quem escreve o código: um agente de IA

![Você pede em português, o agente escreve em Blood, roda, testa e corrige a cena.](figuras/05-quem-escreve-o-codigo-um-agente-de-ia.png)

_Você pede em português, o agente escreve em Blood, roda, testa e corrige a cena._

Um agente de IA é um programa que recebe pedidos em linguagem comum e executa tarefas no seu computador, como criar arquivos e rodar programas. Você pede em português o que a cena deve ter, e o agente escreve o código em Blood. Você não precisa saber programar nessa linguagem.

Depois de escrever, o agente roda o projeto, testa o resultado e corrige o que der errado. O Codex, o OpenCode e o Claude Code servem para isso, desde que a ferramenta consiga criar arquivos e rodar programas. O OpenCode se apresenta como um agente de programação de código aberto.

Fonte: <https://github.com/anomalyco/opencode/>

## Teste com a caneca da sua mesa

Uma foto de um objeto real serve de referência para a cena. Você coloca a foto na pasta do projeto e pede primeiro uma imagem parada, sem movimento. Só depois de aprovar essa imagem você pede a animação.

- [ ] A cor da imagem parada se parece com a cor do objeto real colocado ao lado da tela.
- [ ] Confira de onde vem a luz na imagem e compare com a luz do ambiente.
- [ ] A imagem parada está correta antes de qualquer movimento ser pedido ao agente.

## Celadon: o exemplo oficial

O exemplo oficial do projeto é o Celadon, um estudo 3D de uma xícara de cerâmica feito com 193 linhas de código e traçado de caminhos. Ele gera um filme de 2 segundos em 1080p60. Resolução 1080p é a qualidade da imagem, e 60 é o número de quadros por segundo.

Dentro da pasta do repositório, o comando abaixo faz a renderização completa desse filme.

```
./scripts/bloodshot render celadon
```

Fonte: <https://github.com/anomalyco/bloodshot>

## Compilar o Celadon

Antes de mudar qualquer parâmetro, compile o Celadon. O comando gera o programa que aceita os ajustes descritos na seção seguinte.

```
./scripts/bloodshot build celadon
```

Fonte: <https://github.com/anomalyco/bloodshot>

## Trocar um número sem recompilar

O parâmetro é passado com --set direto na linha de comando. O comando abaixo gera um quadro parado, salvo em target/cup.png, e aplica os valores 0,4 em glaze e 4,8 em key_width. Não há compilação nova, porque a mudança acontece na execução.

Esse ajuste serve para testar uma escolha de luz ou de material antes de renderizar o filme inteiro.

```
./target/celadon --still target/cup.png --at f57 --set glaze=0.4 --set key_width=4.8
```

Fonte: <https://github.com/anomalyco/bloodshot>

## Instalar com Homebrew

O Bloodshot tem versões de linha de comando para macOS com Apple Silicon e para Linux x86_64. No Mac com chip Apple, o Homebrew instala o programa com um único comando. Depois, a atualização usa o comando de upgrade do mesmo gerenciador.

```
brew install anomalyco/tap/bloodshot
```

Fonte: <https://github.com/anomalyco/bloodshot>

## Preparar a pasta do projeto

Depois de instalar, clone o repositório e rode o setup dentro da pasta criada. O setup prepara a pasta para os comandos ./scripts/bloodshot.

```
git clone https://github.com/anomalyco/bloodshot
./scripts/bloodshot setup
```

Fonte: <https://github.com/anomalyco/bloodshot>

## Os números

![O exemplo Celadon cabe em 193 linhas de código.](figuras/12-os-numeros.png)

_O exemplo Celadon cabe em 193 linhas de código._

- 0.1.0: versão atual do Bloodshot. Indica fase inicial, em que o projeto pode mudar bastante antes da versão 1.0 e sem compatibilidade garantida.
- 0.0.30: versão da linguagem Blood para a qual o Bloodshot foi escrito.
- 2 segundos em 1080p60: duração e qualidade do filme de exemplo Celadon. Não indica quanto tempo leva a renderização, que depende da máquina.
- Cerca de 5 MB: Tamanho do binário de cada filme. Não mede o tamanho dos arquivos de mídia usados no projeto.
- 193 linhas: tamanho do código do Celadon. Mostra que um filme de exemplo cabe em um arquivo curto de código.
- 6 minutos para renderizar 3 segundos: tempo medido num Mac M4 com 16 GB de memória, ao refazer um trecho de cena. Não serve como medida geral, porque muda com a cena e com a máquina.

## O que muda para você

Exemplo: Você tem uma vinheta de produto com a sua caneca. Depois de aprovar a imagem parada, pede ao agente uma mudança só na luz. Como a mudança está num número, só a parte do vídeo ligada a essa luz muda.

Isso vale para ajustes pontuais. Se a mudança atinge um trecho longo, o render desse trecho pode levar minutos, e vale conferir a imagem parada antes de refazer a cena inteira.

## O que fazer hoje

1. Peça ao seu agente para instalar o Bloodshot pela documentação oficial no GitHub. Resultado esperado: o agente informa que a instalação terminou e o programa roda no terminal.
2. No Mac com chip Apple, instale pelo Homebrew com o comando da seção de instalação. Resultado esperado: o programa bloodshot fica disponível no terminal.
3. Prepare a pasta do projeto com o clone e o setup. Resultado esperado: a pasta do repositório fica pronta para os comandos ./scripts/bloodshot.
4. Peça uma imagem de teste parada, porque um quadro já basta para conferir a instalação. Resultado esperado: um quadro é gerado e você consegue abri-lo.
5. Compare a imagem com o objeto real colocado ao lado da tela. Resultado esperado: cor e luz batem; se não baterem, peça ajuste antes de pedir o movimento.
6. Se o programa não rodar, peça ao agente que explique o que falta e pare por aí. Resultado esperado: você recebe a lista do que falta, sem alterações no projeto.

## O que conferir

O Bloodshot está na versão 0.1.0, ainda muito nova. Ele pode mudar bastante e não há garantia de compatibilidade com projetos antigos. Por isso, não o use em trabalho que precisa ir para produção nem em projeto que você vai ajustar depois.

- Guarde uma cópia da pasta inteira antes de atualizar o programa ou mudar o projeto.
- Anote os passos que você usou, para refazê-los se uma atualização quebrar o projeto.
- Confirme o sistema: Mac com chip Apple ou Linux de 64 bits (x86_64). No Windows, a instalação é só por compilação do código, sem instalador pronto.
- Confirme que o agente consegue criar arquivos e rodar programas no seu computador, porque sem isso ele não testa o projeto.
- Compare cor e luz com o objeto real antes de pedir o movimento.
- Lembre que corrigir um trecho pode exigir um novo render desse trecho, que pode levar minutos.

Fonte: <https://github.com/anomalyco/bloodshot>

## Glossário

- Agente de IA: Programa que recebe pedidos em linguagem comum e executa tarefas no computador, como criar arquivos e rodar programas.
- Blood: Linguagem de programação de uso geral, usada para escrever o Bloodshot.
- Binário nativo: Programa já compilado para rodar direto no sistema, sem interpretador.
- Compilar: Transformar código escrito por pessoas em programa que o computador executa.
- Determinístico: Que dá sempre o mesmo resultado para a mesma entrada.
- Homebrew: Gerenciador de programas que instala ferramentas pelo terminal no macOS e no Linux.
- Path tracing: Técnica de renderização que calcula o caminho da luz para gerar a imagem.
- Pré-alfa: Fase inicial de um software, com mudanças frequentes e sem garantia de compatibilidade.
- Quadro: Uma imagem do vídeo. Em 60 quadros por segundo, cada segundo tem 60 imagens.
- Render: Processo que gera a imagem ou o vídeo final a partir da cena descrita em código.
- Terminal: Janela em que se digitam comandos para o computador.

## Para onde ir depois

- Leia o guia para escrever o primeiro filme no repositório do Bloodshot, no arquivo skills/bloodshot/references/first-film.md.
- Leia a documentação de instalação no repositório, no arquivo docs/setup.md, antes de instalar no Windows por compilação.
- Repita o teste da imagem parada com outro objeto da sua mesa e compare a luz.
- Guarde a pasta do projeto e os passos usados antes de qualquer atualização.
- Depois do Celadon, troque outro parâmetro com --set e compare os quadros gerados.

Fonte: <https://github.com/anomalyco/bloodshot>

## Além do vídeo

- Outros filmes feitos com o Bloodshot: uma cena de carro em 3D, um anúncio de 40 segundos e um teaser de uma plataforma de sites.
- Paródias de Dexter e Matrix, com tempos de produção de cerca de 25 e 21 minutos somando os pedidos ao agente.
- Blood Sim, projeto citado como escrito em Blood para criação de conteúdo.
- Bloodsynth, estúdio de som escrito em Blood para Mac, em fase pré-alfa.
- Copper Relay, exemplo de 2,5 segundos com 2D e áudio, indicado como ponto de partida no repositório.
- Formatos de exportação do projeto: H.264, HEVC, ProRes e EXR.
- Verificação incremental da linguagem Blood, em que a checagem reaproveita resultados anteriores.
