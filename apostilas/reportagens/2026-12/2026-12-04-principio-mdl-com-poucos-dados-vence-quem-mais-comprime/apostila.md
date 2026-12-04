# Princípio MDL: com poucos dados, vence quem mais comprime

_2026-12-04 · reportagem_

Esta apostila explica o princípio MDL (Minimum Description Length), um critério para escolher entre explicações quando há poucos dados: a melhor é a que permite a maior compressão dos dados observados. Ela apresenta o livro de Peter Grünwald, publicado pela MIT Press em junho de 2007, com 570 páginas, e mostra como ele se organiza, da base em codificação universal até a formalização e a comparação com outros critérios de seleção de modelos. Ao final da leitura, você saberá o que é MDL, por que a compressão serve de critério, o que cada parte do livro cobre e quais são os próximos passos para estudá-lo.

## O contexto

![O número de páginas do livro The Minimum Description Length Principle, publicado em 2007.](figuras/01-o-contexto.png)

_O número de páginas do livro The Minimum Description Length Principle, publicado em 2007._

Quem escolhe um modelo para analisar dados conhece um impasse: com pouco dado, mais de uma explicação pode se ajustar aos dados quase igualmente bem. A estatística e o aprendizado de máquina enfrentam esse aperto há tempo, e a pergunta sobre qual explicação escolher não tem resposta óbvia.

Em junho de 2007, a MIT Press publicou The Minimum Description Length Principle, de Peter Grünwald, com prefácio de Jorma Rissanen. O volume tem 570 páginas e se apresenta como uma introdução e um guia de referência completo ao princípio MDL, descrito como um método de inferência indutiva.

A proposta central é um critério de escolha que parte de uma ideia simples: dado um conjunto limitado de dados observados, a melhor explicação é a que permite a maior compressão desses dados.

Fonte: <https://www.grunwald.nl>

## O princípio MDL

MDL é a sigla em inglês para Minimum Description Length, que pode ser traduzido como comprimento mínimo de descrição. Em vez de perguntar apenas qual modelo se ajusta melhor aos dados, o princípio pergunta quanto custa descrever esses dados usando cada modelo.

Pense em descrever uma sequência de medições. Se um modelo permite descrevê-la com poucas palavras, ele capturou alguma regularidade da sequência. Se a descrição precisa repetir quase tudo, o modelo não encontrou padrão algum. A compressão mede essa economia: quanto menor a descrição, mais regularidade o modelo explicou.

Daí vem a regra que dá nome ao princípio. Entre duas explicações que fecham com os dados, escolha a que encurta a descrição. O modelo também entra na conta, então um modelo mais complexo precisa compensar, com economia real na descrição dos dados, a complexidade extra que traz.

Fonte: <https://www.grunwald.nl>

## Por que a compressão serve de critério

O princípio é uma forma de inferência indutiva: ele parte de dados observados para escolher uma regra geral que os explique e que possa valer para casos novos.

Para que a ideia não fique no slogan, a teoria precisa de uma base formal. Essa base é a codificação universal, uma noção da teoria da informação sobre a qual o MDL é construído. O livro a trata na Parte II, e é nela que a compressão ganha regra verificável, e não apenas apelo intuitivo.

Na prática, a pergunta muda. Em vez de perguntar qual modelo explica melhor os dados, pergunte qual descrição dos dados fica mais curta quando o modelo entra na conta. Para quem trabalha com dado limitado, essa troca de pergunta é o ponto central do princípio.

Fonte: <https://www.grunwald.nl>

## A estrutura do livro

O livro tem quatro partes. A Parte I é introdutória: apresenta o MDL e revisa os conceitos de estatística e de teoria da informação necessários para entendê-lo. Inclui também a versão mais simples do princípio, o código de duas partes, chamado de Crude Two-Part Code MDL.

A Parte II trata da codificação universal, com capítulos sobre modelos contáveis, modelos paramétricos vistos por três ângulos (normalized maximum likelihood, Bayes e prequential plug-in), código de duas partes, regressão linear e modelos além dos paramétricos. A Parte III dá o tratamento formal do MDL como teoria de inferência indutiva, com seleção de modelo, predição e estimação, e consistência e convergência. A Parte IV traz um panorama da teoria estatística das famílias exponenciais, com ênfase nas suas propriedades da teoria da informação.

A leitura sobe da base até a formalização. Sem passar pela codificação universal, a parte formal perde o apoio que a sustenta. Quem quer apenas a intuição começa pela Parte I e pelo capítulo de contexto.

Fonte: <https://www.grunwald.nl>

## O MDL frente a outros paradigmas

O capítulo 17, MDL in Context, compara o princípio com outros paradigmas e métodos estatísticos. Entre eles estão a inferência bayesiana, a abordagem frequentista, a teoria do aprendizado, o PAC-Bayes, os critérios de seleção de modelos AIC, BIC e validação cruzada, a predição universal, a máxima entropia e o MML.

Os critérios de seleção são o ponto de contato mais direto para quem escolhe modelo. AIC, BIC e validação cruzada são formas de decidir entre modelos concorrentes. O capítulo expõe as diferenças entre esses paradigmas e mostra em que situações cada critério pesa mais.

Para quem escolhe modelo com dado escasso, o contraste ajuda a situar o MDL entre as alternativas. Ler a comparação antes dos capítulos técnicos dá o mapa do terreno antes da formalização.

Fonte: <https://www.grunwald.nl>

## Para quem é o livro

O livro foi escrito para pesquisadores que lidam com inferência indutiva em áreas como estatística, aprendizado de máquina, mineração de dados, biologia, econometria e psicologia experimental. Filósofos interessados nos fundamentos da estatística também são público indicado.

Quem opera modelos com dado limitado encontra nele a base teórica das escolhas que faz no dia a dia. O livro funciona como referência: ele apresenta o critério e a formalização, e a aplicação a um caso concreto depende de quem lê.

O volume também traz resultados novos, que não tinham sido publicados antes em outro lugar.

Fonte: <https://www.grunwald.nl>

## Como funciona na prática

![O critério MDL compara o custo de descrever os dados com cada modelo, contando a descrição](figuras/07-como-funciona-na-pratica.png)

_O critério MDL compara o custo de descrever os dados com cada modelo, contando a descrição_

Exemplo: imagine dois modelos que explicam, com o mesmo grau de ajuste, uma mesma série de medições. O primeiro usa uma regra simples. O segundo acrescenta muitos ajustes específicos para cada ponto. O critério MDL pergunta quanto custa descrever os dados com cada um, contando a própria descrição do modelo. Se o modelo mais complexo não encurtar a descrição o suficiente para compensar seus ajustes extras, o mais simples vence.

Esse é o raciocínio do princípio aplicado a um caso. Ele não diz qual modelo é o verdadeiro. Diz qual descrição é mais curta, considerando os dados que você tem.

Fonte: <https://www.grunwald.nl>

## Linha do tempo

![Dois marcos de 2007: a publicação do livro em junho e a última atualização da página do au](figuras/08-linha-do-tempo.png)

_Dois marcos de 2007: a publicação do livro em junho e a última atualização da página do au_

- Junho de 2007: publicação do livro pela MIT Press, com 570 páginas.
- Agosto de 2007: data da última atualização da página do autor, onde o livro é divulgado.

Fonte: <https://www.grunwald.nl>

## O que ainda não se sabe

O livro é uma referência teórica. Ele apresenta o critério e a formalização, mas aplicar o MDL a um caso concreto exige passar pelo conteúdo técnico das partes II e III, que esta apostila apenas resume em linhas gerais.

- O critério escolhe a descrição mais curta dos dados observados. Ele não garante que essa escolha acerte casos fora dos dados que você tem.
- A comparação com AIC, BIC, validação cruzada e Bayes resume o escopo de cada abordagem. Cada uma tem seus pressupostos, e o capítulo 17 é o lugar para vê-los com detalhe.
- Os resultados inéditos do livro estão no próprio volume. Esta apostila não os reproduz nem os resume.

Fonte: <https://www.grunwald.nl>

## O que você pode fazer

1. abra a página do autor em https://www.grunwald.nl e localize a seção do livro. Resultado esperado: você vê o sumário completo e a lista dos capítulos das quatro partes.
2. abra o capítulo 1, Learning, Regularity and Compression, na versão de amostra. Resultado esperado: você lê a introdução ao princípio e entende o papel da compressão antes das partes formais.
3. abra o capítulo 17, MDL in Context, na versão de amostra. Resultado esperado: você vê a comparação entre o MDL e os outros paradigmas e métodos listados.
4. confira a seção de errata do livro na mesma página. Resultado esperado: você identifica as correções publicadas antes de citar um trecho.

Fonte: <https://www.grunwald.nl>

## Glossário

- MDL (Minimum Description Length): princípio que escolhe a explicação que permite a maior compressão dos dados observados.
- Compressão: descrever os dados com menos informação; quanto mais curta a descrição, mais regularidade o modelo capturou.
- Inferência indutiva: tirar uma regra geral a partir de dados observados, para aplicá-la a casos novos.
- Codificação universal: noção da teoria da informação sobre codificar dados sem depender de uma fonte conhecida de antemão; é a base do MDL no livro.
- Teoria da informação: área que estuda como medir, codificar e transmitir informação.
- AIC e BIC: critérios de seleção de modelos que penalizam os modelos mais complexos.
- Validação cruzada: técnica que testa um modelo em partes dos dados que não foram usadas para ajustá-lo.
- Máxima entropia: princípio que escolhe a distribuição mais espalhada compatível com o que já se conhece.
- Famílias exponenciais: classe de distribuições de probabilidade estudada na Parte IV do livro.
- Paradigma estatístico: maneira de fundamentar a inferência, como a abordagem bayesiana ou a frequentista.

Fonte: <https://www.grunwald.nl>

## Para onde ir depois

- Leia o capítulo 1 e depois o capítulo 17 nas versões de amostra, nessa ordem.
- Siga a parte formal pela Parte II, de codificação universal, antes de avançar para a Parte III.
- Na prática, ao avaliar um modelo, compare a descrição dos dados que cada modelo permite, e não só o ajuste aos dados.

Fonte: <https://www.grunwald.nl>

## Além do vídeo

- Prefácio de Jorma Rissanen, que acompanha o livro.
- Prefácio com visão geral do volume e a lista dos resultados novos.
- Capítulos 14 a 16 da Parte III: seleção de modelo, predição e estimação, e consistência e convergência, em detalhe.
- Capítulo 19, sobre as propriedades da teoria da informação das famílias exponenciais.
- ISBN 978-0-262-07281-6, além da bibliografia e do índice do volume.
