# Sua rua no Minecraft com um bloco por metro, sem mods

_2026-12-05 · reportagem_

Esta apostila ensina a entrar no WorldCraft, o mapa da Terra em escala 1:1 dentro do Minecraft, e a andar pela sua própria rua. Você vai aprender a adicionar o servidor, usar o comando /go com um endereço, um nome de lugar ou coordenadas, e entender por que um bloco equivale a um metro. Também vai ver de onde vêm os dados, por que alguns lugares têm menos prédios e quais armadilhas evitar. Ao final, você consegue entrar sozinho, testar com um endereço que conhece e saber o quanto confiar no mapa.

## O que você terá no fim

Ao terminar esta apostila, você vai entrar no servidor WorldCraft pelo Minecraft normal, sem mods, e usar o /go para chegar a um endereço, a um ponto famoso ou a coordenadas. Também vai saber explicar por que a escala é 1:1 e por que alguns lugares aparecem mais vazios que outros.

## Como isso funciona

![Cada lugar é gerado na primeira visita, fica salvo e serve aos próximos jogadores.](figuras/02-como-isso-funciona.png)

_Cada lugar é gerado na primeira visita, fica salvo e serve aos próximos jogadores._

O WorldCraft é um mundo do Minecraft que reproduz a Terra em escala 1:1. Isso quer dizer que cada bloco do jogo corresponde a um metro real, e a sua rua aparece com o tamanho que tem fora da tela. Você não precisa instalar nada além do Minecraft: o mapa funciona no jogo normal, em Java ou em Bedrock.

A ideia central é que o mundo não existe pronto. Cada lugar é gerado na primeira vez que alguém o visita, a partir de dados abertos de ruas e de relevo, vindos do OpenStreetMap e de outras bases de mapas e de elevação. Depois de gerado, o trecho fica salvo, e todo jogador que chega encontra o mesmo prédio.

Por isso, o que você encontra num endereço pode ter sido visto antes por outra pessoa. O projeto já teve mais de 100 mil jogadores, e há gente explorando o mapa neste momento.

Fonte: <https://worldcraft.gg>

## A escala 1:1

Um bloco vale um metro. Assim, uma quadra inteira ocupa, dentro do jogo, o mesmo espaço que ocupa na cidade. Isso permite reconhecer a própria rua ao caminhar nela, algo que um mapa em miniatura não permite.

Existe um limite, e ele vem do planeta. A Terra é redonda e o mapa é plano, então achatar uma esfera estica um pouco as coisas quando se olha um continente inteiro. Onde você está, a escala continua certa, porque o esticamento não aparece na sua vizinhança.

Fonte: <https://worldcraft.gg>

## Onde os dados faltam

O mapa mostra o que os dados trazem. Onde a região tem poucas informações, aparecem menos prédios e ruas. Nenhum edifício é criado para preencher o vazio.

Esse é o sinal de um mapa honesto. Quem conhece a própria cidade percebe logo onde o mapa ficou raso, e isso já diz muito sobre a fonte de dados usada.

Fonte: <https://worldcraft.gg>

## Antes de começar

Você precisa apenas do Minecraft. Não é preciso instalar mods, porque o WorldCraft funciona com o jogo normal. O projeto aceita as edições Java, na versão Java 26.2, e Bedrock.

Java e Bedrock entram no mesmo mundo, então a escolha da edição não isola você dos outros jogadores. Na edição Bedrock, o endereço é worldcraft.gg com a porta 19132.

Fonte: <https://worldcraft.gg>

## Passo a passo

![Passo a passo para entrar no WorldCraft, do menu Multijogador até o comando /go.](figuras/06-passo-a-passo.png)

_Passo a passo para entrar no WorldCraft, do menu Multijogador até o comando /go._

1. Abra o Minecraft normal e vá em Multijogador. Resultado esperado: a lista de servidores aparece na tela.
2. Clique em Adicionar servidor e cole o endereço worldcraft.gg. Resultado esperado: o servidor WorldCraft aparece na lista.
3. Selecione o servidor e entre nele. Resultado esperado: você chega ao mundo e está dentro do jogo.
4. Dentro do jogo, digite /go seguido de um endereço, de um ponto famoso, de uma cidade ou de coordenadas. Resultado esperado: você é levado ao lugar pedido. Se ninguém tiver estado ali antes, o trecho é gerado enquanto você espera.

Fonte: <https://worldcraft.gg>

## O comando /go

![O /go aceita três tipos de destino: endereço, lugar conhecido ou coordenadas.](figuras/07-o-comando-go.png)

_O /go aceita três tipos de destino: endereço, lugar conhecido ou coordenadas._

O /go aceita três tipos de destino: um endereço, o nome de um lugar conhecido ou coordenadas. Coordenadas são dois números separados por vírgula, a latitude e a longitude, que juntos indicam um ponto exato na Terra.

O site oficial mostra exemplos prontos de cada tipo. Copie a linha como está, incluindo a vírgula e os espaços, porque o comando depende dessa forma.

```
/go 35.6586, 139.7454
/go Eiffel Tower, Paris
/go Sydney Opera House
```

Fonte: <https://worldcraft.gg>

## Exemplo completo

Imagine que você quer ver a sua rua. Entre no servidor, digite /go seguido do seu endereço completo e espere. Se ninguém tiver passado por ali, o trecho é montado na hora. Ao chegar, você verá os prédios que os dados trazem. Se a sua rua aparece com poucos prédios, eles não serão acrescentados pelo mapa.

Agora um caso com ponto famoso. Ao digitar o comando abaixo, você é levado à Torre Eiffel, em Paris, com o mesmo tamanho de bloco de qualquer outro lugar do mapa.

```
/go Eiffel Tower, Paris
```

Fonte: <https://worldcraft.gg>

## Teste de pronto

- [ ] Você entrou no servidor worldcraft.gg pelo Multijogador, sem instalar mods.
- [ ] Ao digitar /go seguido de um endereço, você chegou ao lugar pedido.
- [ ] Um lugar que você conhece aparece com o tamanho proporcional ao real, com um bloco equivalendo a um metro.
- [ ] Você consegue explicar por que um lugar com poucos prédios não é erro: o mapa só mostra o que os dados trazem.

## Erros comuns e cuidados

- Sem o servidor na lista, o /go não tem onde funcionar. Adicione o endereço worldcraft.gg antes de digitar o comando.
- Lugar com poucos prédios não significa defeito. Onde os dados são escassos, o mapa mostra menos construções e não cria nenhuma.
- Lugar nunca visitado demora mais, porque é gerado na primeira visita. Depois disso, ele fica salvo e a próxima chegada é igual para todos.
- Em áreas de continente inteiro, as proporções ficam um pouco esticadas pelo achatamento do planeta. Perto de onde você está, a escala continua certa.
- O acesso é gratuito. Os ranks da loja trazem vantagens, como mais viagens com /go e voar, e ajudam a pagar os servidores, mas não são necessários para usar o mapa.
- O que você encontra num endereço pode ter sido visto por outro jogador antes de você. Não espere um lugar vazio só porque ele é novo para você.

## Glossário

- Bloco: a menor peça de construção do Minecraft. No WorldCraft, cada bloco equivale a um metro.
- Bedrock: uma das edições do Minecraft. Entra no mesmo mundo que a edição Java.
- Java: uma das edições do Minecraft. Também é aceita pelo servidor do WorldCraft.
- Coordenadas: dois números que indicam um ponto exato na Terra, a latitude e a longitude.
- Dados abertos: informações de mapas, ruas e relevo que qualquer pessoa pode usar.
- Escala 1:1: relação em que cada unidade do mapa corresponde a uma unidade real. Aqui, um bloco é um metro.
- Mod: modificação que acrescenta recursos ao jogo. O WorldCraft não exige nenhuma.
- Multijogador: a área do Minecraft em que você entra em servidores.
- OpenStreetMap: base de mapas abertos, uma das fontes de dados usadas pelo projeto.
- Relevo: a altura e o formato do terreno, usados para montar colinas e vales.
- Servidor: computador que recebe os jogadores e mantém o mundo funcionando.

## Para onde ir depois

- Teste primeiro com um endereço que você conhece de cor. Quando a sua rua aparecer no tamanho certo, você sabe o quanto confiar no resto do mapa.
- Experimente coordenadas e nomes de lugares diferentes, e compare como o mapa mostra cada um.
- Visite um lugar com muitos prédios e outro com poucos, para perceber a diferença que os dados fazem no mapa.
- Use o site oficial, worldcraft.gg, para conferir os exemplos de /go.

Fonte: <https://worldcraft.gg>

## Além do vídeo

- Lista de pontos de referência com comando pronto no site oficial, como Tokyo Tower, Colosseum, Burj Khalifa e Alcatraz Island.
- Exemplos de /go por coordenadas para lugares como a Torre de Pisa e as Pirâmides de Gizé, copiados do site oficial.
- Exemplos de /go por nome de lugar para Sagrada Família, Notre-Dame de Paris e Florence Cathedral, também do site oficial.
