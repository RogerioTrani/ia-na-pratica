# Seu post de IA perde para um pedido de amém

_2026-12-19 · noticia_

A OpenAI lançou o GPT-6.3 Astra, o modelo anunciado em "Introducing GPT-6.3 Astra", disponível em ChatGPT e Codex para os planos Plus, Pro, Business, Edu e Enterprise, e descrito pela própria empresa como substancialmente melhor em criar e editar vídeos e animações. Ao lado do anúncio, circula uma legenda sem sentido — um gato sem curtidas, um pelicano de 47 filhotes e um pedido de amém — que não veio da divulgação: é o resultado de um teste feito no ChatGPT com o prompt "Make the most AI-slop video you possibly can". Nesta apostila você entende o que o Astra faz de fato, como o vídeo de 30 segundos do teste foi montado sem gerador de vídeo, e por que a anatomia desse texto prende a atenção. No fim, você sabe separar o que é afirmação do anúncio, o que é observação de teste e o que é puro enredo, e consegue aplicar a lição de retenção ao contrário na sua próxima entrega.

## O fato

A OpenAI anunciou o GPT-6.3 Astra em uma página chamada "Introducing GPT-6.3 Astra". Na descrição da API, o modelo aparece pelo nome gpt-6.3-astra. A empresa informa que a distribuição começa naquele dia no ChatGPT e no Codex, para todos os usuários dos planos Plus, Pro, Business, Edu e Enterprise: "rolling out starting today in ChatGPT and Codex for all Plus, Pro, Business, Edu, and Enterprise users".

No dia 13 de dezembro de 2026, um texto sem sentido começo a circular como amostra do que esse modelo escreve. A legenda traz um gato que chora no aniversário porque ninguém curtiu suas fotos, lágrimas que inundam Dubai, ricos que fogem em bananas, um pelicano pai solo de 47 filhotes que pedala 6.000 milhas para deixar uma curtida e, no meio do caos, a ordem "TYPE "AMEN"" / "TO SAVE GARY". Nada fecha com nada — e é justamente isso que fez o textorender atenção.

Esse texto não é uma peça da divulgação da OpenAI. Ele saiu de um teste feito no app do ChatGPT com o GPT-6.3 Astra Ultra, a partir de um pedido direto: fazer o vídeo mais "AI slop" possível. Ou seja, o descalabro foi solicitado de propósito e o modelo entregou o que foi pedido.

Fonte: <https://openai.com/index/introducing-gpt-6.3-astra/>

## O que a OpenAI diz que o Astra faz

O anúncio descreve o modelo como "substantially better at creating and editing videos and animations" — substancialmente melhor em criar e editar vídeos e animações. Vale ler a frase com atenção: o que a OpenAI afirma é capacidade de criar e editar, não a existência de um gerador de vídeo embutido. É uma diferença pequena na escrita e enorme na prática.

Sobre modelagem tridimensional, o anúncio cita o entendimento de modelos 3D, com o exemplo "converting 3D models into 2D technical drawings": converter modelos 3D em desenhos técnicos 2D. Essa é a operação nomeada pela empresa. Já a fala sobre talento para animação e modelagem em 2D e 3D vem do relato do teste, não da página oficial — são dois níveis de afirmação diferentes, e misturá-los é o erro mais fácil de cometer ao repassar a notícia.

Fonte: <https://openai.com/index/introducing-gpt-6.3-astra/>

## Por que isso importa

A primeira consequência é de fluxo de trabalho. Se um modelo escreve o código que anima um vídeo e gera as imagens que entram nele, a produção de um clipe curto para rede social deixa de passar obrigatoriamente por uma ferramenta de vídeo. O entregável vira código: algo que dá para ler, inspecionar e rodar, em vez de um arquivo fechado que só serve ou não serve.

A segunda consequência é de mercado. A fórmula que segura a atenção — frase que abre uma pergunta, ordem curta, salto de cena sem aviso — agora cabe em um prompt. Quando qualquer pessoa consegue gerar esse tipo de texto em minutos, prender atenção deixa de ser diferencial: deixa de ser habilidade rara e vira insumo barato. O que sobra de diferencial é o que o texto entrega depois de prender.

A terceira consequência é de custo reputacional. Um post que segura o olho até a última linha sem entregar nada funciona no curto prazo e cobra o preço na credibilidade de quem publica. Curtida vira hábito, e hábito não vira cliente.

Fonte: <https://openai.com/index/introducing-gpt-6.3-astra/>

## De onde veio a legenda do gato

A legenda viral tem origem rastreada: ela é de um vídeo de teste feito no ChatGPT com o GPT-6.3 Astra Ultra. O pedido que gerou o texto foi "Make the most AI-slop video you possibly can" — faça o vídeo mais AI slop que você possivelmente puder. Não houve acidente de escrita, houve instrução.

Isso muda a leitura do caso. Se o texto fosse um deslize do modelo, ele mostraria uma falha. Sendo resposta a um pedido de lixo, ele mostra algo mais interessante: um modelo obedece ao pedido com precisão, inclusive quando o pedido é produzir volume de emoção sem compromisso com o sentido. A qualidade do resultado segue a qualidade da instrução.

Fonte: <https://simonwillison.net/2026/Dec/13/astra-is-a-beast/>

## O prompt que produziu o texto

Este é o pedido usado no teste. Ele está em inglês no original e é copiado exatamente como foi escrito. Repare que ele não descreve nenhum detalhe de enredo, personagem ou formato: pede apenas o extremo de um tipo de conteúdo. Todo o resto — o gato, o pelicano, o amém, as 6 imagens, o motor de animação — foi escolha do modelo dentro dessa instrução aberta.

```
Make the most AI-slop video you possibly can
```

Fonte: <https://simonwillison.net/2026/Dec/13/astra-is-a-beast/>

## A anatomia do texto que prende

O texto do teste funciona por três mecanismos que se repetem. O primeiro é a lacuna aberta: cada linha abre um assunto e a seguinte joga outro na mesa, sem amarrar nada. O gato chora porque ninguém curtiu; a frase seguinte já trata das lágrimas inundando Dubai; a seguinte, dos ricos fugindo em bananas. Nenhuma promessa feita dentro do texto se cumpre dentro do texto.

O segundo mecanismo é a ordem curta ligada a algo em perigo: "TYPE "AMEN"" / "TO SAVE GARY". Frase breve, um bicho em risco, um comando. A leitura exige fecho e o dedo obedece antes de a cabeça perguntar por quê — a ação vem antes da reflexão, e é por isso que funciona tão bem em formato de comentário.

O terceiro mecanismo é o salto de cena sem recibo. A legenda pula vinte anos sem avisar: o gato que chorou vira CEO e, cada vez que você rola a tela, ele demite um golfinho. O cenário muda antes de o anterior ser explicado, então quem lê nunca recebe o fecho de uma ideia antes de começar outra. Você não fica pelo texto; fica pelo atraso da resposta.

O detalhe honesto é que nada disso é erro de escrita. É enredo cortado de propósito, e é por isso que a mesma estrutura pode ser copiada — e, neste caso, foi pedida.

Fonte: <https://simonwillison.net/2026/Dec/13/astra-is-a-beast/>

## Como o vídeo de 30 segundos foi feito sem gerador de vídeo

![O vídeo de 30 segundos é construído por código: 6 imagens e um motor de animação em C++.](figuras/07-como-o-video-de-30-segundos-foi-feito-se.png)

_O vídeo de 30 segundos é construído por código: 6 imagens e um motor de animação em C++._

A parte mais instrutiva do teste é o caminho técnico. O Astra não tem um gerador de vídeo próprio. Então, para produzir o clipe, ele escreveu um motor de animação em C++ e gerou 6 imagens, e foi essa combinação que resultou em 30 segundos de vídeo. Em outras palavras: o vídeo não foi renderizado por uma ferramenta de vídeo, foi construído por código.

Para quem trabalha com conteúdo, isso é um modelo mental útil. Quando não existe o atalho esperado, o modelo pode sair pelo lado da engenharia: gera os elementos visuais e escreve o programa que os move. O resultado é mais lento e mais frágil que um gerador dedicado, mas também mais controlável, porque o código fica à vista e pode ser ajustado em vez de ser rejeitado.

A OpenAI aposentou o Sora neste ano, o que explica por que a produção de vídeo nesse teste passou pelo caminho do código. Sem gerador embutido na equação, sobrou animar por program.

Fonte: <https://simonwillison.net/2026/Dec/13/astra-is-a-beast/>

## Os números

Cada número abaixo significa uma coisa diferente, e misturá-los é a forma mais rápida de distorcer o caso. Uns descrevem o produto, outros descrevem o enredo do texto gerado.

- 6 imagens geradas: a quantidade de imagens que o Astra produziu para o vídeo de teste. Mostra que o clipe foi montado a partir de elementos visuais separados, não de uma geração de vídeo contínua. Não diz nada sobre qualidade média das imagens.
- 30 segundos: a duração do vídeo de teste. É o tamanho da entrega obtida com 6 imagens mais o motor de animação em C++; não é um limite do modelo.
- gpt-6.3-astra: o nome do modelo na descrição da API. É o identificador a ser usado ao chamar o modelo, não uma versão de interface.
- Plus, Pro, Business, Edu e Enterprise: os planos com acesso à distribuição no ChatGPT e no Codex informada pela OpenAI. Fora desses planos, a disponibilidade não está descrita.
- cerca de 48 horas: o tempo de disponibilidade pública já acumulado pelo modelo na data do relato do teste, 13 de dezembro de 2026. É um tempo decorrido, não uma data de lançamento.
- zero curtidas no aniversário do gato: enredo da legenda gerada. Não é métrica de produto.
- 47 filhotes e 6.000 milhas: números do enredo do pelicano. Ilustram o excesso de detalhe arbitrário que dá cor ao texto; não são medições de nada.
- 20 anos: o salto temporal sem aviso que marca a troca de cenário na legenda. É um recurso de retenção, não um dado.

Fonte: <https://openai.com/index/introducing-gpt-6.3-astra/>

## O que muda para você

Duas coisas mudam, e puxam em direções opostas. A produção fica mais barata e mais técnica: um clipe curto pode sair de imagens geradas mais código escrito pelo próprio modelo, sem passar por ferramenta de vídeo. Ao mesmo tempo, a atenção fica mais barata: a estrutura que prende agora é um pedido de uma linha, e todo mundo pode fazê-la.

Exemplo: imagine que você precisa de um vídeo de meia minuto para acompanhar um post. O caminho mostrado no teste é pedir as imagens e escrever o programa que as anima, em vez de abrir um gerador de vídeo. O ganho é que o código é inspecionável — dá para mudar um detalhe e rodar de novo — e o custo é que você assume a parte de engenharia que antes estava embutida na ferramenta.

O outro lado do exemplo: se você usar a mesma estrutura de legenda para segurar alguém até o fim sem entregar nada, o post pode render e ainda assim queimar confiança. A técnica funciona; o que ela esconde é o problema.

Fonte: <https://simonwillison.net/2026/Dec/13/astra-is-a-beast/>

## O que fazer hoje

A lição do caso é usada ao contrário: se lacuna aberta prende, lacuna honesta converte. Os passos abaixo não dependem de modelo novo nem de custo — valem para a próxima entrega, com a ferramenta que você já usa.

1. Abra a pergunta no primeiro segundo da sua entrega. Em vez de começar pelo contexto, comece pelo que ainda não tem resposta; o resultado esperado é que quem lê tenha um motivo concreto para continuar.
2. Mostre o processo sem maquiagem: o antes, o depois e o ponto que você ainda não resolveu. O resultado esperado é um texto em que cada promessa feita ali se cumpre dentro do próprio texto — exatamente o que a legenda do teste não faz.
3. Escreva a ordem ou o convite no ponto de tensão, não no fim, e mantenha a frase curta. O resultado esperado é que a pessoa tenha uma ação óbvia antes de precisar raciocinar.
4. Pague a dívida no fim da entrega: feche a pergunta que você abriu no começo. O resultado esperado é que quem leu até o fim sinta que recebeu o que prometeu, e não apenas que foi preso.
5. Antes de publicar conteúdo gerado em volume por IA, confira se o texto fecha. O resultado esperado é pegar o tipo de desmonte que aparece quando se pede volume sem critério — linha trocada, frase sem dono — antes que o público pegue.

## O que conferir

Antes de repassar o caso, separe as três camadas que ele mistura: o que a OpenAI afirma no anúncio, o que o teste observou e o que é puro enredo do texto gerado.

- A legenda do gato não é peça da divulgação da OpenAI. Ela veio de um teste feito no ChatGPT com o GPT-6.3 Astra Ultra. Ao citar o texto como demonstração, diga de onde ele saiu.
- O Astra não tem um gerador de vídeo embutido. O anúncio o descreve como substancialmente melhor em criar e editar vídeos e animações, e no teste o vídeo saiu de 6 imagens mais um motor de animação em C++ escrito pelo próprio modelo. Não espere um botão de vídeo.
- Sobre 3D, o anúncio cita o entendimento de modelos 3D, com o exemplo "converting 3D models into 2D technical drawings". A frase sobre talento para animação e modelagem em 2D e 3D vem do relato do teste, não da página oficial — atribua cada uma ao seu lugar.
- A disponibilidade é por plano: ChatGPT e Codex para usuários Plus, Pro, Business, Edu e Enterprise. Confira em qual plano você está antes de contar com o acesso.
- A data de lançamento não é um dado publicado no anúncio. O que o relato do teste traz, em 13 de dezembro de 2026, é que o modelo já estava disponível publicamente há cerca de 48 horas — um tempo decorrido, não uma data.
- Recursos de uma variante não pertencem à linha inteira: o teste citou o GPT-6.3 Astra Ultra. Não passe o que uma variante fez para o modelo como um todo.
- 47 filhotes, 6.000 milhas, vinte anos e zero curtidas são enredo da legenda. Eles descrevem uma história gerada por pedido de conteúdo AI slop, e não medem nada do produto.
- Um post que prende sem entregar cobra o preço na credibilidade de quem publica. Curtida vira hábito, e hábito não vira cliente — esse é o ponto que a técnica não resolve sozinha.

Fonte: <https://openai.com/index/introducing-gpt-6.3-astra/>

## Glossário

- GPT-6.3 Astra: modelo da OpenAI anunciado na página "Introducing GPT-6.3 Astra"; na descrição da API aparece como gpt-6.3-astra.
- GPT-6.3 Astra Ultra: a variante do modelo usada no teste que gerou a legenda viral; características dela não se aplicam automaticamente à linha toda.
- AI slop: expressão para conteúdo produzido por IA em volume, feito para render e sem compromisso com coerência ou sentido.
- ChatGPT: o aplicativo da OpenAI onde o modelo está disponível, conforme o anúncio.
- Codex: o produto da OpenAI que também recebe a distribuição do modelo, ao lado do ChatGPT.
- API: a interface técnica pela qual um programa chama um modelo; é por ela que se usa o nome gpt-6.3-astra.
- Motor de animação em C++: o programa escrito pelo próprio modelo no teste, responsável por mover as imagens geradas e produzir os 30 segundos de vídeo.
- C++: linguagem de programação usada no motor de animação do teste, do tipo voltado a desempenho.
- Sora: gerador de vídeo da OpenAI, aposentado pela empresa neste ano; sua ausência é o motivo de o vídeo do teste ter saído por código.
- Lacuna aberta: técnica de retenção em que a informação fica em aberto de propósito, forçando quem lê a continuar até o fecho.
- Enredo cortado: estrutura em que cada frase abre um assunto e a seguinte troca de assunto sem amarrar nada.
- Modelo 3D: representação tridimensional de um objeto; o anúncio cita converter modelos 3D em desenhos técnicos 2D.

## Para onde ir depois

- Leia o anúncio oficial "Introducing GPT-6.3 Astra" e compare cada frase dele com o que você pretende afirmar: https://openai.com/index/introducing-gpt-6-3-astra/
- Leia o relato do teste com o prompt e as legendas geradas, para ver a diferença entre o que o anúncio diz e o que o teste observou: https://simonwillison.net/2026/Dec/13/astra-is-a-beast/
- Pratique a próxima entrega com a estrutura invertida: pergunta aberta no primeiro segundo, antes e depois no meio, resposta no fim.
- Escreva seu pedido para o modelo com critério explícito. O teste mostrou que pedir volume entrega volume; descrever o que você quer entrega algo mais perto do que você precisa.

## Além do vídeo

- A legenda gerada no teste termina com o trecho "This is a record of the new joining," — uma frase que não se liga a nada do resto, dentro de um texto cuja montagem já era proposital.
- A distribuição do modelo começa no mesmo dia do anúncio, no ChatGPT e no Codex, para todos os usuários Plus, Pro, Business, Edu e Enterprise, e não para uma leva restrita de teste.
