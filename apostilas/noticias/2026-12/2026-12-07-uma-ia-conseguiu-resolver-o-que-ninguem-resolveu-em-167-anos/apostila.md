# Uma IA conseguiu resolver o que ninguém resolveu em 167 anos,

_2026-12-07 · noticia_

Esta apostila explica a prova de 17 milhões de linhas que, segundo o anúncio, fechou um enigma de 167 anos com a ajuda do Claude, da Anthropic. Você vai entender por que os números primos importam, o que é a aposta de Riemann de 1859 e por que mais de mil teoremas dependiam dela. Também vai ver por que a prova não é lida por humanos e como o computador a confere. No fim, você sabe rodar a verificação indicada e reconhecer o que já está confirmado e o que ainda exige cuidado.

## O fato

No dia 20 de novembro, Levent Alpöge, da Anthropic, anunciou uma prova feita com o Claude. A prova trata da aposta de Riemann, feita em 1859, que ficou sem resposta por 167 anos.

A prova tem 17 milhões de linhas. Um computador conferiu cada uma delas e o resultado é que a prova está certa. Nenhum ser humano lê o caminho inteiro, e nem quem fez a prova entende tudo ainda.

Fonte: <https://math.mit.edu/~drew/grh/>

## Por que isso importa

A matemática é uma construção feita de passos que se apoiam uns nos outros. Quando um resultado é provado, ele vira base para o próximo. Por isso uma pergunta antiga e aberta pode segurar muitos trabalhos ao mesmo tempo.

O caso dos números primos é o exemplo mais direto disso. Eles são a base de tudo o que é número, e também são a base da segurança de senhas e de sistemas de pagamento como o Pix. Ao mesmo tempo, ninguém consegue prever onde aparece o próximo primo. Entender esse padrão escondido é o que deixa a prova tão importante.

## Os números primos

Um número primo é aquele que só se divide por 1 e por ele mesmo. Os primeiros são 2, 3, 5, 7 e 11. O número 4 não é primo, porque é 2 vezes 2. O número 6 também não é, porque é 2 vezes 3.

Todo número natural é formado por primos multiplicados entre si. Por isso se diz que os primos são os tijolos da matemática. Eles são como peças de construção: conhecendo as peças, você conhece tudo o que pode ser montado com elas.

O problema é que as peças aparecem sem uma regra fácil de ver. Não existe uma fórmula simples que diga qual é o próximo primo. Esse comportamento irregular é justamente o que a matemática tenta entender.

## A pista de Riemann, de 1859

Em 1859, Riemann achou uma pista para o comportamento dos primos. Uma forma de pensar essa pista é comparar os primos a uma música. A música tem notas, e Riemann encontrou as notas dessa música.

A aposta dele é que todas essas notas estão afinadas e alinhadas numa mesma reta. Se essa afirmação for verdadeira, os primos têm uma ordem escondida, mesmo que pareçam aleatórios. Se ela for falsa, essa ordem não existe.

Por muito tempo ninguém conseguiu provar a aposta. Ela ficou conhecida como a hipótese de Riemann.

Fonte: <https://math.mit.edu/~drew/grh/>

## O que muda nos mais de mil teoremas

![Antes da prova, mais de mil teoremas dependiam da aposta de Riemann. Depois, valem sem a c](figuras/05-o-que-muda-nos-mais-de-mil-teoremas.png)

_Antes da prova, mais de mil teoremas dependiam da aposta de Riemann. Depois, valem sem a c_

Um teorema condicional é um resultado que só vale se outra afirmação for verdadeira. Ele diz: se a hipótese vale, então a conclusão vale. Antes da prova, mais de mil teoremas estavam nessa situação, porque dependiam da aposta de Riemann.

Com a prova anunciada, esses mil teoremas deixam de depender de uma aposta. Eles passam a valer de uma vez, sem a condição. Isso não quer dizer que todos os caminhos de cada teorema ficaram simples. Quer dizer que a base em que eles se apoiavam deixou de ser uma suposição.

Fonte: <https://math.mit.edu/~drew/grh/>

## Uma prova que nenhum humano lê

A prova tem 17 milhões de linhas. Um texto desse tamanho não cabe na leitura de uma pessoa. Por isso o que importa aqui não é só o resultado, mas o modo como ele foi conferido.

Nesse caso, a conferência foi feita pelo computador, linha por linha. Quem quiser confiar na prova não precisa ler tudo: precisa confiar no processo de verificação e na comunidade que o revisou. Isso muda o papel humano, que passa a ser avaliar a verificação, e não ler cada passo.

Fonte: <https://math.mit.edu/~drew/grh/>

## Como a conferência funciona

O comando abaixo compara a prova com a afirmação da hipótese de Riemann. Ele usa os arquivos da prova e do desafio exportados, e roda os verificadores independentes. Esses verificadores conferem se a solução cumpre exatamente o que a afirmação pede.

Se a verificação passar, o comando responde que a solução está ok. A confirmação não depende de confiar em quem anunciou a prova, porque qualquer pessoa pode rodar a mesma checagem no repositório oficial.

```
lake comparator --config comparator.json --challenge-from-export challenge.ndjson --solution-from-export solution.ndjson
```

Fonte: <https://github.com/lsernau/grh-lean>

## A resposta chegou antes do caminho

Até hoje, a matemática funcionava assim: a gente entendia o caminho primeiro e chegava na resposta depois. Com essa prova, a resposta chegou antes. O caminho completo ainda precisa ser refeito e entendido por humanos.

Por isso os matemáticos vão passar anos fazendo o caminho de volta. Cada parte da prova pode gerar novas ideias, novas provas menores e novas ferramentas para estudar os primos.

Fonte: <https://math.mit.edu/~drew/grh/>

## O que muda para você

Para quem não é matemático, o efeito mais direto é a confiança no que a IA entrega. Quando uma resposta chega pronta, a pergunta deixa de ser só se ela parece boa e passa a ser como ela foi verificada.

Exemplo: imagine que uma IA responde uma dúvida sobre um remédio e cita um resultado técnico. Antes de confiar, você pergunta quem conferiu esse resultado, com que método e se houve revisão independente. Na prova de Riemann, a resposta veio com uma verificação feita por computador e pela comunidade.

O anúncio também indica que o mesmo tipo de trabalho pode chegar à física, aos remédios e aos materiais. Essa é a parte que ainda precisa de testes e de revisão em cada área.

Fonte: <https://www.anthropic.com/>

## O que fazer hoje

![Três passos: abrir o repositório oficial, conferir os três arquivos na pasta e rodar o com](figuras/10-o-que-fazer-hoje.png)

_Três passos: abrir o repositório oficial, conferir os três arquivos na pasta e rodar o com_

1. 1. Abra o repositório oficial da prova reduzida em github.com/lsernau/grh-lean. Resultado esperado: você encontra os arquivos da prova e a documentação do projeto.
2. 2. Confira que os arquivos challenge.ndjson, solution.ndjson e comparator.json estão no mesmo diretório em que você vai rodar o comando. Resultado esperado: os três arquivos aparecem na pasta.
3. 3. Rode o comando abaixo no terminal, a partir dessa pasta. Resultado esperado: se a verificação passar, o comando responde que a solução está ok.

```
lake comparator --config comparator.json --challenge-from-export challenge.ndjson --solution-from-export solution.ndjson
```

Fonte: <https://github.com/lsernau/grh-lean>

## O que conferir

- Fato confirmado: a prova foi anunciada por Levent Alpöge, da Anthropic, em 20 de novembro, feita com o Claude. Ela trata da hipótese de Riemann, aposta de 1859.
- Fato confirmado: a prova tem 17 milhões de linhas e foi conferida linha por linha por um computador.
- Fato confirmado: a comunidade Lean confirmou a prova. Veja a declaração oficial no site da comunidade.
- Ponto que ainda exige cuidado: ninguém lê a prova inteira. A confiança vem do processo de verificação e não da leitura humana de cada linha.
- Ponto que ainda exige cuidado: a aplicação em física, remédios e materiais é uma pergunta aberta. Não trate como resultado ainda.

Fonte: <https://leanprover-community.github.io/blog/posts/riemann-hypothesis/>

## Glossário

- Número primo: número natural que só se divide por 1 e por ele mesmo, como 2, 3, 5, 7 e 11.
- Hipótese de Riemann: aposta de 1859 sobre a ordem escondida nos números primos, comparada aqui a notas alinhadas numa mesma reta.
- Teorema condicional: resultado que só vale se outra afirmação, a hipótese, for verdadeira.
- Verificador: programa que confere, passo a passo, se uma prova está correta.
- Lean: linguagem e ambiente em que provas matemáticas são escritas e conferidas pelo computador. O repositório oficial usa Lean.

## Para onde ir depois

- Leia a página de verificação da prova no MIT: https://math.mit.edu/~drew/grh/
- Leia a declaração oficial da comunidade Lean: https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
- Abra o repositório oficial da prova reduzida e rode a verificação: https://github.com/lsernau/grh-lean
- Pratique: escreva com as suas palavras o que a verificação confirma e o que ela não confirma.
