# Em 1614 Napier resolveu o bug dos 323 zeros do LLM

_2026-11-30 · filme_

Você vai entender por que multiplicar muitas probabilidades quebra o computador, como o logaritmo transforma multiplicação em soma e como a mesma ideia chegou à régua de cálculo e às GPUs. No fim, você sabe ativar o parâmetro logprobs na API da OpenAI e confirmar se as log-probabilidades aparecem na resposta.

## O contexto

Todo modelo de linguagem escreve uma resposta uma palavra de cada vez. Cada palavra nova recebe uma probabilidade, que mostra o quanto ela combina com o que veio antes. Para medir a chance de uma frase inteira, o modelo multiplica essas probabilidades uma pela outra.

Essa multiplicação esconde um problema de escala. Quando a frase é longa, o número resultante fica tão pequeno que o computador não consegue representá-lo. A solução usada pelos modelos é antiga e veio do trabalho de John Napier, no século XVII.

## O problema: a conta que não cabe no computador

Imagine uma frase de mil palavras em que cada palavra tem 10% de probabilidade. Para medir a chance da frase, o modelo multiplica mil vezes 10%. O resultado é um número com 999 zeros depois da vírgula.

A conta em si está certa. O problema é a forma de representar o número. Um número tão pequeno não cabe no formato que o computador usa para guardar valores fracionários, e por isso ele não é guardado como um número pequeno. Ele é tratado como zero.

## O limite de 323 zeros

![O computador só enxerga cerca de 323 zeros depois da vírgula.](figuras/03-o-limite-de-323-zeros.png)

_O computador só enxerga cerca de 323 zeros depois da vírgula._

O computador só enxerga até cerca de 323 zeros depois da vírgula. Passou desse limite, o hardware arredonda tudo para zero antes de a conta virar resposta. Para o modelo, isso significa perder a nota da frase inteira: uma frase possível passa a valer chance zero de existir.

Esse corte acontece sem aviso. O programa não dá erro. A resposta simplesmente sai com a matemática apagada, e a causa só aparece se alguém souber onde procurar.

## John Napier e a tabela de 1614

Em 1614, o escocês John Napier publicou 90 páginas cheias de números. Ele levou cerca de 20 anos para calcular cada um deles. O objetivo era um só: acabar com a multiplicação feita à mão. Multiplicar dois números de 7 dígitos exige 49 multiplicações menores. Um astrônomo que calculava a órbita de um planeta repetia isso milhares de vezes, e um único erro jogava semanas de trabalho fora.

A saída de Napier foi trocar a operação difícil pela fácil. Em vez de multiplicar, ele consulta uma tabela de logaritmos e soma. A tabela já traz a conta feita, então o trabalho pesado acontece uma vez só, na construção da tabela.

## A troca: multiplicar vira somar

![Somar os logaritmos, procurar o resultado na tabela e voltar até 16.](figuras/05-a-troca-multiplicar-vira-somar.png)

_Somar os logaritmos, procurar o resultado na tabela e voltar até 16._

Logaritmo é o expoente que liga um número a uma base. Com a base 10, o logaritmo de 2 é 0,301 e o de 8 é 0,903. A propriedade que importa é esta: somar os logaritmos equivale a multiplicar os números originais.

Para multiplicar dois por oito, some 0,301 com 0,903 e obtenha 1,204. Depois procure 1,204 na tabela, faça o caminho de volta e encontre 16. A conta virou uma consulta e uma soma, e a parte difícil já estava feita dentro da tabela.

## Como funciona na prática: o exemplo do dois por oito

Exemplo: dois por oito dá 16. Pelo caminho de Napier, você não multiplica 2 por 8. Você calcula 0,301 + 0,903 = 1,204, procura 1,204 na tabela e chega a 16.

A mesma lógica se aplica a números muito pequenos. Um produto de mil probabilidades de 10% é tão pequeno que não cabe no computador. Somar os logaritmos dessas probabilidades dá um número negativo, sem zeros perdidos.

## Briggs, Kepler e as tabelas que se espalharam

![Briggs publica logaritmos em 1624 e Kepler os usa nas tábuas rudolfinas em 1627.](figuras/07-briggs-kepler-e-as-tabelas-que-se-espalh.png)

_Briggs publica logaritmos em 1624 e Kepler os usa nas tábuas rudolfinas em 1627._

Napier calculava os valores um a um, e a tabela só ficou útil porque outra pessoa a levou adiante. Henry Briggs viajou de Londres a Edimburgo para conhecer Napier. Segundo o relato, os dois ficaram quase 15 minutos em silêncio, admirados. Briggs levou a ideia para a base 10, que facilita o uso no dia a dia.

Em 1624, Briggs publicou o logaritmo de cerca de 30 mil números com 14 casas decimais. Em 1627, Kepler usou logaritmos nas tábuas rudolfinas. Na gravura de abertura dessa obra, a musa da aritmética tem uma auréola de números: 69, 31, 4, 7 e 2, que é o logaritmo de dois.

## A régua de cálculo

Depois das tabelas veio a régua de cálculo. Ela tem duas escalas logarítmicas lado a lado. Ao deslizar uma sobre a outra, você soma distâncias, e como as distâncias são logaritmos, o resultado é uma multiplicação. A régua fazia em segundos o que antes exigia tabelas e papel.

A mesma ideia virou um instrumento de bolso. A régua chegou ao espaço: em 1970, a Apollo 13 levou uma Pickett N600ES para as contas de rotina. A fabricante Pickett & Eckel encerrou as atividades décadas atrás, mas o exemplar voado na missão pertence ao acervo permanente do National Air and Space Museum, do Smithsonian.

Fonte: <https://airandspace.si.edu/collection-objects/slide-rule-pickett-n600-es-apollo-13/nasm_A19840160000>

## Das réguas às GPUs: log-probabilidades

Hoje, dentro da GPU que roda um LLM, a mesma troca acontece. Em vez de multiplicar probabilidades minúsculas, o modelo soma os logaritmos delas, que são as chamadas log-probabilidades. Na escala logarítmica, aquele número com 999 zeros vira uma soma negativa simples, fácil de guardar na memória.

Essa escolha evita o arredondamento para zero e mantém a precisão. Com uma soma no lugar de um produto, o modelo consegue comparar as chances de cada próxima palavra sem perder a estabilidade numérica.

## Como ver as log-probabilidades na API da OpenAI

1. use a API da OpenAI no endpoint Chat Completions. Resultado esperado: sua chamada é enviada normalmente e a resposta chega como antes.
2. inclua o parâmetro logprobs com o valor true na chamada. Resultado esperado: o parâmetro é aceito e a requisição continua sendo processada.
3. leia a resposta. Resultado esperado: ela traz o logaritmo da probabilidade de cada token gerado, em tempo real, token a token.
4. compare com a explicação do vídeo. Resultado esperado: você reconhece as somas de logaritmos por trás de cada escolha do modelo.

```
logprobs: true
```

Fonte: <https://platform.openai.com/docs/api-reference/chat/create#chat_create-logprobs>

## Como saber que funcionou

- [ ] A chamada ao Chat Completions com logprobs: true retorna sem erro.
- [ ] A resposta traz o logaritmo da probabilidade de cada token gerado.
- [ ] Os valores são logaritmos, então aparecem como números negativos ou próximos de zero, e não como probabilidades diretas.

Fonte: <https://platform.openai.com/docs/api-reference/chat/create#chat_create-logprobs>

## O que conferir

O número de 999 zeros e o limite de 323 valem para a precisão padrão do computador. Outros formatos de número têm limites diferentes, e o resultado depende do hardware e do tipo de dado usado.

A frase atribuída a Laplace diz que os logaritmos dobraram a vida útil dos astrônomos. Ela é atribuída a Laplace, mas não é uma citação comprovada nos textos dele. Use como ilustração, não como prova.

Log-probabilidade mostra a chance que o modelo deu a cada token. Ela não garante que a resposta esteja certa. Revisão humana continua necessária para qualquer uso sério.

## Glossário

- Logaritmo: o expoente que liga um número a uma base. Com a base 10, log de 2 é 0,301.
- Log-probabilidade: o logaritmo da probabilidade de um token. Permite somar em vez de multiplicar.
- Token: pedaço de texto, como uma palavra ou parte dela, que o modelo gera de cada vez.
- Arredondamento para zero (underflow): quando um número é pequeno demais para o computador representar e vira zero.
- Régua de cálculo: instrumento com escalas logarítmicas que multiplica deslizando uma escala sobre a outra.

## Para onde ir depois

- Pratique: faça uma chamada ao Chat Completions com logprobs: true e observe os valores de cada token.
- Leia a documentação oficial do parâmetro logprobs para entender os campos da resposta.
- Refaça a conta do dois por oito com logaritmos de base 10 para fixar a troca de multiplicação por soma.
