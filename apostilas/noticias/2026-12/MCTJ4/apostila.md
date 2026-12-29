# Sua imagem boa não faz o cliente sentir nada

_2026-12-28 · noticia_

A Meta anunciou em 16 de dezembro de 2026 o Muse Image 2 e o Muse Video 2, e o que muda o jogo é editar mídia, com material de referência entrando junto no pedido. Esta apostila separa o que já está disponível do que ainda é previsão, explica como a API de vídeo funciona de verdade (4 a 30 segundos por requisição, MP4 a 24 quadros por segundo, 720p) e por que o encadeamento de clipes não produce um arquivo único maior. Você vai aprender a ler os números da Meta com o recorte de cada um, distinguir o que é da primeira geração de julho do que é da geração de dezembro, usar custo por segundo e por imagem para planejar rodadas de revisão e entender o que o Content Seal prova e o que ele não prova. No fim, você sai sabendo montar um roteiro de clipes, pedir ajustes ancorados num quadro-chave e conferir segurança, retenção e procedência antes de entregar trabalho de cliente.

## O fato

Em 16 de dezembro de 2026, a Meta anunciou o Muse Image 2 e o Muse Video 2, os modelos de imagem e vídeo que dão continuidade ao Muse Image e ao preview do Muse Video apresentados em julho. A mudança que importa não está só em criar mídia do zero: os dois modelos também editam mídia, e no vídeo você pede o clipe podendo anexar uma imagem ou um vídeo como referência. A documentação da API de vídeo aceita também áudio como referência.

O anúncio vem em três listas que não devem ser lidas como se tudo estivesse pronto no mesmo dia. Há o que já está disponível nos apps e superfícies de criação, há o que está previsto na frente de anúncios e há o que aparece no anúncio para quem constrói sobre a plataforma, caso da Meta Model API e do Muse Code. Isso é lista de recursos, não promessa de liberação em qualquer país.

Há também um dado de custo que reorganiza a conta de quem produz: a publicação técnica de dezembro informa US$ 0,08 por segundo de vídeo, entre entrada e saída, e US$ 0,01 por imagem gerada. A parte difícil do trabalho saiu da execução e foi para a decisão sobre o que pedir e o que aceitar. Na leitura deste canal, quem entrega arte só apertando botão perde espaço.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Por que isso importa

Quando gerar uma imagem custa centavos e leva segundos, o gargalo deixa de ser a produção e passa a ser o critério. Um clipe de 30 segundos pode ser tecnicamente perfeito e não fazer o cliente sentir nada. A peça que funciona começa com uma decisão que é humana: o que aquela imagem ou aquele clipe precisa provocar em quem vê. Sem essa frase, o modelo entrega qualidade média com confiança de especialista.

O segundo motivo é estrutural: Vídeo bom é vídeo com continuidade. A API gera um clipe por vez, e a Meta trata consistência de personagem como objetivo, não como garantia de identidade idêntica em cada clipe. A história longa exige um trabalho de montagem: planejar cortes, escolher o que serve de âncora visual e conferir clipe por clipe, e não depende de uma única chamada. Quem entende isso antes de abrir a ferramenta economiza rodadas inteiras.

O terceiro motivo é o próprio desenho desses modelos. Já no anúncio de julho a Meta descrevia o Muse Image como um modelo que não mapeia o pedido direto no arquivo final: ele raciocina, chama ferramentas e revisa o próprio resultado. Um modelo assim responde melhor a instruções de objetivo e de restrição do que a listas de adjetivos, e aceita iteração. Mudar o jeito de pedir muda o resultado tanto quanto trocar de modelo.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## De julho a dezembro: o que pertence a cada geração

![Os marcos de julho citados na seção, separados da geração anunciada em dezembro.](figuras/03-de-julho-a-dezembro-o-que-pertence-a-cad.png)

_Os marcos de julho citados na seção, separados da geração anunciada em dezembro._

Grande parte da confusão em notícia de IA vem de misturar números de versões diferentes. Aqui isso é decisivo, porque os rankings e a curva de computação publicados pela Meta são da primeira geração, de julho, e os preços e o comportamento da API de vídeo são da geração anunciada em dezembro. Cada vez que você citar um número desses, cite também a geração e a data.

- 5 de julho de 2026: data dos rankings do Arena publicados pela Meta, medida por Elo de preferência humana.
- 7 de julho de 2026: a Meta lança o Muse Image e mostra um preview inicial do Muse Video. O Muse Image entrou no app Meta AI e no meta.ai, no Instagram Stories dos Estados Unidos e no WhatsApp de países limitados, com chegada ao Facebook prevista. O Muse Video ainda não tinha chegado: a previsão era para criadores e para o Meta AI.
- 16 de dezembro de 2026: anúncio do Muse Image 2 e do Muse Video 2, com edição nos dois modelos, material de referência no pedido de vídeo, o Content Seal cobrindo imagem e vídeo, e as superfícies Meta Model API e Muse Code citadas nominalmente no anúncio.

Fonte: <https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/>

## Onde usar e onde está previsto

O anúncio de dezembro espalha os recursos por várias superfícies, e cada uma recebe uma coisa diferente. Cada app traz listas distintas, com verbos distintos. Confundir isso gera a expectativa errada no lugar errado, algo comum quando alguém tenta fazer no Edits o que aparece nos Stories do Instagram.

Para leitura profissional, o mais importante é separar disponibilidade de previsão. Na frente de anúncios, imagem no Advantage+ creative e vídeo no Ads Creative Studio aparecem como integração anunciada, e a Meta usa futuro para descrever essa parte. Isso não é liberação imediata. Da mesma forma, a lista de recursos não é promessa de disponibilidade em qualquer país.

- Já disponível: Geração e edição de imagem no Muse e no Meta AI.
- Já disponível: Uma foto vira vídeo estilizado nos Stories do Instagram, com novos efeitos de vídeo.
- Já disponível: No Edits entram só novos efeitos, não a função de transformar foto em vídeo estilizado.
- Já disponível: Gerar e editar imagem no chat da Meta AI no WhatsApp, no Messenger e no Instagram Direct.
- Previsto na frente de anúncios: Imagem no Advantage+ creative e vídeo no Ads Creative Studio, integração anunciada e não liberação imediata.
- No anúncio, para quem constrói sobre a plataforma: Meta Model API e Muse Code, com os dois modelos citados nominalmente.
- Fora do anúncio de dezembro: A página inicial do Meta AI afirma que os modelos mais recentes de vídeo e imagem estão disponíveis agora no Muse, na Meta Model API e nos demais apps da empresa.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Muse Video 2 na API: duração, formato e nome do modelo

A documentação descreve o modelo muse-video-2.0, e cada requisição gera um clipe de 4 a 30 segundos, com padrão de 10. A saída é MP4 a 24 quadros por segundo, em 720p, com som sincronizado. Esses números são limites por requisição, e não o tamanho máximo de uma narrativa.

O ponto que mais pega em produção é a resolução: 720p não é 4K. Para quem faz filme ou anúncio com exigência de entrega em resolução maior, isso é restrição de projeto, e não detalhe de rodagem. Planeje o enquadramento e o destino da peça sabendo que a saída nativa é HD, e que qualquer ganho de resolução vem de tratamento posterior, fora do que a documentação descreve.

O padrão de 10 segundos por chamada é outro dado útil para o orçamento: a cobrança de vídeo é por segundo, então a duração escolhida na requisição é uma variável de custo, não apenas criativa. Se você quer mais tempo de tela, aumenta a duração, encadeia clipes ou faz as duas coisas, e a conta acompanha.

```
muse-video-2.0
```

Fonte: <https://dev.meta.ai/docs/muse-video>

## Passar de 30 segundos: continuações e extensão de clipe

Para ultrapassar os 30 segundos, o caminho documentado é encadear continuações pelo parâmetro previous_video. Cada continuação nasce do quadro final do clipe anterior e vira outro clipe, não um arquivo maior. A junção das partes é trabalho seu, feito à parte, em outra ferramenta.

Aqui mora a armadilha mais cara do fluxo: Continuidade não é identidade. A própria Meta avisa que voz, identidade visual e música podem variar entre clipes. Encadear resolve a transição de movimento no ponto de emenda; não resolve a garantia de que a mesma pessoa tem a mesma cara e a mesma voz do começo ao fim da peça. Por isso a consistência de personagem é um objetivo, não garantia de identidade idêntica em cada clipe.

Existe também a extensão de clipe, descrita no anúncio de dezembro, que mantém movimento, luz e áudio. Ela é diferente do encadeamento listado na documentação: na extensão, a referência é o clipe que já existe e o que se preserva são movimento, luz e áudio; no encadeamento via previous_video, a nova parte nasce do último quadro e gera um clipe separado. Trinta segundos é o limite do clipe, não o tamanho de uma história.

```
previous_video
```

Fonte: <https://dev.meta.ai/docs/muse-video>

## Referência: imagem, vídeo e áudio entram no pedido

No vídeo, o anúncio de dezembro permite anexar uma imagem ou um vídeo como referência junto com o pedido do clipe. Na API, a documentação descreve também áudio como referência. Isso muda a natureza do prompt: ele deixa de ser só descrição em texto e passa a carregar material que ancora estilo, personagem e, no caso do áudio, elementos sonoros.

Referência serve para reduzir variação, não para certificar resultado. Ela aumenta a chance de o clipe puxar o rosto, a roupa e o ambiente que você quer, mas não transforma consistência de personagem em promessa: a Meta apresenta isso como objetivo, com variação admitida entre clipes. O fluxo de trabalho correto é tratar cada clipe como candidato, conferir contra a referência e descartar o que divergiu.

Um cuidado extra quando o material de referência vem de fora: o material de referência e o vídeo gerado passam pelas regras de segurança da API. Num trabalho para cliente, isso significa que o direito de usar a imagem ou o áudio enviado continua sendo verificação sua, antes do pedido, e não uma consequência de o modelo ter aceitado o arquivo.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## Editar é o centro do anúncio

A frase que define dezembro é simples: Os dois modelos também editam. No Muse, o anúncio descreve a possibilidade de escolher um quadro-chave e dizer o que muda naquele momento, com o Muse ajudando a manter os detalhes a cada revisão. Isso é uma mudança de método: em vez de reconceber a cena inteira para corrigir um detalhe, você ancora o pedido num ponto específico do tempo do vídeo e pede só a alteração.

Esse modo de trabalho existe porque a edição iterativa já vinha sendo construída. No anúncio de julho, a Meta descrevia o Muse Image original como capaz de editar com precisão, mudando exatamente o que foi pedido, e de manter coerência ao longo das rodadas de edição, sustentando refinamento iterativo e exploração aberta até um resultado-alvo. É a mesma lógica: o valor está na série de ajustes pequenos e rastreáveis, não no pedido único e perfeito.

No mesmo anúncio de julho, a composição com várias referências aparecia como recurso distinto: juntar elementos de várias imagens de entrada, incluindo pessoas, objetos, roupas, estilos e ambientes, com texto e imagens intercalados na mesma mensagem. Isso continua sendo o caminho para montar cena com elementos que não existem juntos em lugar nenhum, e vale lembrar que ele foi descrito para o Muse Image, da primeira geração.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## O ranking de julho da primeira geração

O Arena é o ambiente em que pessoas votam em qual resultado ficou melhor, comparando modelos lado a lado, e a régua usada ali é o Elo de preferência humana: a nota sobe quando o resultado vence votos e desce quando perde. A Meta publicou, no blog de 7 de julho de 2026, um gráfico com o Muse Image original em 2º lugar. Em cada uma das três categorias (texto para imagem, edição de uma imagem e edição de várias imagens), o Muse Image original ficou em 2º lugar.

A ressalva de data é parte do dado, não rodapé. Os rankings têm data de 5 de julho de 2026 e o blog saiu em 7 de julho, então o que está ali é o retrato da geração de julho, não a posição do Muse Image 2 hoje. O gráfico é da própria Meta, o que não invalida nada, mas significa que você está lendo a comparação escolhida e publicada pela empresa, numa fotografia com prazo de validade.

Na parte de vídeo, a mesma lógica se aplica com força redobrada: o 3º lugar no Arena em texto para vídeo veio do anúncio de julho e, naquela época, era do preview do primeiro Muse Video, não do Muse Video 2. Na mesma ocasião, a Meta descrevia o Muse Video como um preview inicial e admitia lacunas em sincronizar áudio com vídeo e em movimento rápido que obedeça à física. Nada no material de dezembro reapresenta esses números como resultado do Muse Video 2, e a leitura honesta é tratar 2º e 3º lugar como histórico da geração anterior.

Fonte: <https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/>

## Os números

Cada número abaixo vem com a unidade, a comparação e o limite do que ele permite concluir. O erro mais comum em notícia de IA é transformar dado de teste em promessa de produto.

- 16 de dezembro de 2026: data do anúncio do Muse Image 2 e do Muse Video 2. Não informa disponibilidade em cada país.
- US$ 0,08 por segundo de vídeo, entrada e saída, e US$ 0,01 por imagem, na publicação técnica de dezembro: é preço de geração. Não confunda com a curva de computação de julho, que mede quanto cálculo vai para cada parte do trabalho, e não o valor cobrado.
- 4 a 30 segundos por requisição, com padrão de 10: é o limite do clipe único na API do muse-video-2.0. Não é limite de história nem tamanho de arquivo final.
- MP4, 24 quadros por segundo, 720p: Formato e resolução de saída. Não é 4K, o que importa para peça com exigência de resolução maior.
- 2º lugar em cada uma das três categorias do Arena, rankings de 5 de julho de 2026: é posição de preferência humana por categoria, na primeira geração, em gráfico publicado pela Meta. Não é nota agregada nem posição do Muse Image 2.
- 3º lugar no Arena em texto para vídeo: é do preview do primeiro Muse Video, em julho, não do Muse Video 2.
- 30 dias: janela em que os arquivos gerados ficam disponíveis para download depois que o trabalho termina. A retenção zero de dados não cobre esses arquivos.
- Win rates de melhora com busca e com autorrevisão: a fonte de julho apresenta os gráficos como ablation interno, sem listar os valores numéricos no texto da página.

Fonte: <https://research.meta.ai/blog/muse-video2-and-image2>

## Mais computação na inferência: a curva quase log-linear

Este achado é do Muse Image original, de julho, e a natureza dele precisa ficar clara desde o começo: é experimento interno da Meta, apresentado como ablation, medido por Elo em avaliação da própria empresa. Dito isso, é o conceito mais útil da notícia para quem produz, porque explica por que um pedido melhor custa mais barato do que um pedido mais longo.

A Meta descreve o aumento de computação durante a inferência, o chamado test-time compute. Isso inclui raciocínio, chamadas de ferramentas e etapas de autorrevisão, e não apenas pensar mais antes de desenhar. Quanto mais cálculo o modelo gasta, melhor a nota, e a curva sobe de forma quase log-linear: cada salto grande de melhora exige um salto cada vez maior de computação.

O eixo da curva é o orçamento combinado: Tokens de texto para pensar e tokens visuais para desenhar. Qualidade é função do total de computação nas duas frentes, e a fonte afirma que usar o orçamento de tokens com critério importa tanto quanto escalar o test-time compute. A medição é de quanto cálculo vai para cada parte, e não do preço cobrado de você, que é uma conta separada, de US$ 0,08 por segundo de vídeo e US$ 0,01 por imagem.

A parte mais acionável vem da comparação com Best-of-N, a prática de gerar várias imagens e ficar com a melhor. Na avaliação da Meta, o Best-of-N melhora a qualidade no começo e satura rápido, enquanto gastar o mesmo compute em raciocínio deliberado escala consideravelmente melhor. Traduzido para o dia a dia: antes de pedir dez versões, um pedido com mais instruções de objetivo e restrição tende a render mais por real gasto.

Fonte: <https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/>

## Como o modelo vira agente: busca, código e autorrevisão

No anúncio de julho, a Meta descreve o Muse Image operando como agente em vez de mapear prompt direto em imagem: ele invoca ferramentas de busca e de código para melhorar a precisão, refina as próprias gerações e progride com mais computação na inferência. A busca ancora a imagem em informação factual, em tempo real e em referências visuais, o que a fonte apresenta como melhora de acurácia factual em prompts que dependem de conhecimento, sobretudo os que envolvem acontecimentos atuais e fatos do mundo real.

A ferramenta de código é mais concreta do que parece: durante o treinamento por reforço, o modelo aprendeu a escrever e executar código que produz gráficos e QR codes corretos, e a condicionar a imagem na figura já renderizada para acertar precisão. Isso explica por que um modelo de mídia de última geração acerta detalhes que um modelo puramente visual costuma deformar, como texto técnico, diagramas e códigos que precisam ser legíveis.

A autorrevisão é o ponto conceitualmente mais interessante, porque não foi programada. A equipe descreve que o comportamento emergiu no treinamento por reforço, simplesmente porque revisar e gerar imagem melhor rendia mais recompensa. Ele aparece em formas diferentes: um ajuste local quando um detalhe está errado, uma nova geração do zero quando partes maiores falham, ou uma mudança de tática, como recorrer a ferramenta para conseguir precisão factual.

Essas peças se combinam: raciocínio e ferramentas funcionam melhor juntos, porque a ferramenta alcança o que o modelo não sabe, enquanto o raciocínio decide quando buscar, quando calcular e quando refazer.

Fonte: <https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/>

## Content Seal: a marca invisível em imagem e vídeo

No anúncio de dezembro, imagem e vídeo gerados no Muse ou no Meta AI recebem o Content Seal, uma marcação invisível usada para rotular mídia de IA nos apps da Meta. A função dele é ajudar a identificar mídia gerada pela Meta, o que é diferente de provar qualquer coisa sobre a peça.

A resistência a corte, compressão, redimensionamento e captura de tela é alegação da Meta, e foi apresentada para imagens feitas no app Meta AI e no meta.ai. Vale acompanhar a trajetória: em julho, o selo cobria imagem, a extensão para vídeo era só plano e a ferramenta de detecção estava em preview. Em dezembro ele cobre os dois, mas a Meta não repete a medida de resistência. Logo, o que está estabelecido é a presença da marca em imagem e vídeo; durabilidade sob edição agressiva continua sendo afirmação da empresa, para imagem.

O limite de uso profissional é o que mais gera erro em atendimento a cliente: o selo ajuda a identificar mídia gerada pela Meta, mas não é registro completo de origem, autoria nem licença de uso. Ele não diz se o material de referência era seu, não transfere direito de exploração e não substitui a verificação de quem pode usar a peça. A página oficial de verificação é meta.com/actions/ai-content-check.

Fonte: <https://meta.com/actions/ai-content-check>

## O que muda para você

Imagine que você precisa de uma peça curta para apresentar um produto, com o mesmo apresentador do começo ao fim. Dá para montar isso como sequência de clipes: um pedido inicial dentro da faixa de 4 a 30 segundos, com uma imagem de referência do apresentador, e continuações via previous_video, cada uma nascendo do quadro final da anterior. A história inteira não cabe numa chamada; ela cabe no seu plano de montagem.

Agora o resultado esperado, com as ressalvas no lugar certo. A emenda de movimento fica favorecida porque a continuação parte do último quadro, e o anúncio descreve a extensão de clipe mantendo movimento, luz e áudio. Mas voz, identidade visual e música podem variar entre clipes, então cada trecho novo precisa ser conferido contra a referência, e a consistência do apresentador é objetivo, não garantia. Se o rosto mudou, o que resolve é novo pedido ancorado na referência, não mais esperança na emenda.

O custo entra nessa conta como variável de planejamento. Como a cobrança é US$ 0,08 por segundo de vídeo, entrada e saída, e US$ 0,01 por imagem, o número de variações que você gera multiplica o gasto: mais duração por requisição e mais rodadas significam mais reais. A decisão que a curva de test-time compute sugere é a mesma para o bolso: antes de gerar dez versões e escolher, vale investir um pedido com objetivo, restrição e referência claros.

O que muda de fato é o seu papel. A execução ficou barata e rápida; o que sustenta o trabalho é saber o que a peça precisa fazer o cliente sentir, escolher a referência certa e recusar o que está fora. Na leitura deste canal, quem conhece o cliente do negócio passa na frente de quem só aperta botão.

Fonte: <https://research.meta.ai/blog/muse-video2-and-image2>

## O que fazer hoje

1. Antes de abrir a ferramenta, escreva uma frase: o que a peça precisa fazer o cliente sentir. Resultado esperado: você passa a ter um critério único para aceitar ou recusar cada geração.
2. Escolha a superfície de acordo com o que já está disponível: geração e edição de imagem no Muse e no Meta AI, foto em vídeo estilizado nos Stories do Instagram, novos efeitos no Edits, imagem no chat da Meta AI no WhatsApp, no Messenger e no Instagram Direct. Resultado esperado: você para de procurar no Edits a função que aparece nos Stories.
3. Se o trabalho envolve mídia paga, registre por escrito o que ainda é previsão: imagem no Advantage+ creative e vídeo no Ads Creative Studio são integração anunciada. Resultado esperado: seu plano de mídia não depende de liberação imediata nem de disponibilidade em todos os países.
4. Para vídeo em escala, planeje em clipes: Uma requisição para até 30 segundos com o modelo muse-video-2.0, duração definida por requisição, e reserve previous_video para as continuações, juntando os arquivos depois. Resultado esperado: você sabe onde termina o clipe e começa a montagem.
5. Reúna o material de referência antes de pedir: imagem ou vídeo no pedido, e áudio quando trabalhar pela API. Resultado esperado: personagem e estilo têm âncora, e você tem com o que comparar cada clipe gerado.
6. Confira as regras de segurança da API para o material de referência e para o vídeo gerado, e confirme se o arquivo do cliente pode entrar ali. Resultado esperado: nada segue para geração sem a liberação devida.
7. No Muse, revise de forma ancorada: Escolha um quadro-chave e diga o que muda naquele momento. Resultado esperado: o ajuste incide sobre um ponto do vídeo, e o restante dos detalhes tende a se manter.
8. Baixe os arquivos dentro da janela de 30 dias após o fim do trabalho. Resultado esperado: a entrega não depende de um link que expira, já que a retenção zero de dados não cobre esses arquivos.
9. Publique ou entregue com a verificação de procedência na mão, consultando meta.com/actions/ai-content-check. Resultado esperado: você sabe o que o Content Seal confirma e o que ele não prova.

Fonte: <https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/>

## O que conferir antes de confiar

A regra de ouro é pedir o recorte de todo número: em qual teste, comparado a quê, de qual geração e com que data. Metade do ruído em notícia de IA vem de número correto aplicado na versão errada.

- Posições do Arena são instantâneo datado e por categoria: rankings de 5 de julho de 2026, Elo de preferência humano, do Muse Image original e do preview do primeiro Muse Video. Não descrevem o Muse Image 2 nem o Muse Video 2.
- A curva de test-time compute, o ganho com busca e o ganho com autorrevisão são ablation interno, comparação feita pela própria Meta, sem valores numéricos de win rate listados no texto da página de julho.
- A descrição de que os modelos estão disponíveis agora no Muse, na Meta Model API e em outros apps vem da página do Meta AI; a lista de superfícies não equivale a liberação em todos os países.
- 720p não é 4K, e 30 segundos é limite por requisição: ambos restringem formato de entrega e exigem montagem para peças mais longas.
- Voz, identidade visual e música podem variar entre clipes encadeados: consistência de personagem é objetivo, não garantia de identidade idêntica.
- Resistência do Content Seal a corte, compressão, redimensionamento e captura de tela é alegação da Meta para imagem, e em dezembro a empresa não repete a medida.
- Content Seal não é registro completo de origem, autoria nem licença de uso; também não substitui aprovação de cliente.
- As lacunas de sincronização de áudio e vídeo e de movimento rápido fisicamente correto foram apontadas pela Meta no preview de julho e não reaparecem como medição do Muse Video 2.
- Revisão humana continua sendo etapa obrigada: o preço baixo torna barato errar em volume, e o modelo aceita referência sem validar seu direito de usá-la.
- O que é leitura deste canal e não fato da Meta: a ideia de que quem entrega arte só apertando botão perde espaço. O que é fato: os recursos, preços, datas e limites citados acima, cada um na fonte indicada.

Fonte: <https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/>

## Glossário

- Arena: Ambiente de comparação em que pessoas votam em qual resultado ficou melhor, lado a lado, entre modelos.
- Elo de preferência humana: Nota que sobe e desce conforme o resultado vence ou perde votos. Mede preferência relativa, não qualidade absoluta nem permanente.
- Test-time compute: Computação usada no momento da resposta, em vez de apenas no treinamento. Inclui raciocínio, chamadas de ferramentas e etapas de autorrevisão.
- Tokens de texto e tokens visuais: Unidades de cálculo gastas para pensar e para desenhar. Na curva da Meta, o eixo é o orçamento combinado das duas.
- Ablation interno: Teste em que a própria empresa compara o modelo com e sem um componente. É avaliação interna, não medição independente.
- Best-of-N: Gerar várias versões e ficar com a melhor. Na avaliação da Meta, melhora cedo e satura rápido.
- Modelo agêntico: Modelo que planeja a tarefa, chama ferramentas e revisa o próprio resultado em vez de converter o pedido direto no arquivo final.
- Autorrevisão emergente: Comportamento de revisar o próprio resultado que apareceu no treinamento por reforço, sem ter sido programado pela equipe.
- Treinamento por reforço: Método em que o comportamento que produz resultado melhor recebe mais recompensa e passa a se repetir.
- Quadro-chave: Ponto específico do vídeo escolhido para receber um ajuste, recurso descrito no Muse no anúncio de dezembro.
- Previous_video: parâmetro da API que faz a continuação nascer do quadro final do clipe anterior.
- FPS: Quadros por segundo, o número de imagens por segundo do vídeo. A API do muse-video-2.0 entrega 24.
- 720p: resolução de saída descrita na documentação, abaixo de resoluções maiores como 4K.
- Content Seal: Marcação invisível de procedência que a Meta aplica em mídia gerada por seus modelos nas superfícies da empresa.
- Meta Model API e Muse Code: Superfícies citadas nominalmente no anúncio de dezembro, junto com os dois modelos.

## Para onde ir depois

Depois de ler, o caminho é abrir as fontes primárias e depois praticar num caso pequeno, com um objetivo declarado e uma referência só. A habilidade que estes modelos recompensam é a de formular intenção com precisão e verificar resultado com rigor, e isso se treina em peças curtas.

- Leia o anúncio oficial do Muse Image 2 e do Muse Video 2, de 16 de dezembro de 2026: https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/
- Leia o blog de lançamento de julho, com os gráficos do Arena e a curva de test-time compute: https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/
- Leia a documentação da API de vídeo, com duração, formato e parâmetros: https://dev.meta.ai/docs/muse-video
- Leia a publicação técnica de dezembro, onde estão os preços por segundo e por imagem: https://research.meta.ai/blog/muse-video2-and-image2
- Consulte a página de verificação de conteúdo da Meta: https://meta.com/actions/ai-content-check
- Veja as superfícies onde os modelos aparecem: https://ai.meta.com/
- Pratique: Escreva uma frase de efeito para uma peça sua e gere uma imagem no Muse ou no Meta AI comparando-a com a referência que você usaria num pedido de vídeo.
- Pratique: Monte uma sequência de dois clipes encadeados, baixe dentro da janela de 30 dias e anote, clipe por clipe, o que mudou em voz, identidade visual e música.
- Pratique: Refaça um pedido que sairia em Best-of-N como um único pedido com objetivo, restrição e referência, e compare o custo em segundo e em imagem.

## Além do vídeo

- Muse Image foi descrito pela Meta como seu modelo de geração de imagem mais avançado até julho, comparação com os modelos anteriores da própria empresa, e não com concorrentes.
- Muse Video foi construído sobre a mesma base de pré-treinamento do Muse Image.
- No anúncio de julho, a Meta descrevia o Muse Video como competitivo em aderência ao prompt, fidelidade visual e consistência temporal, sem apresentar numerais para essas três qualidades.
- As melhoras com busca e com autorrevisão aparecem como win rate em gráfico de ablation interno, e a página não lista os valores numéricos no texto.
- No Muse Spark e no Muse Image, a combinação de código e geração de mídia aparecia aplicada a GIFs animados, sites com imagens embutidas e jogos visuais interativos.
- O blog de 7 de julho lista entre os recursos relacionados marketing assets para pequenos negócios e presets personalizados direto na galeria do Instagram.
- A página do Meta AI descreve, entre as capacidades dos modelos mais recentes, transformar renders 3D em filmes e estender cenas.
- No anúncio de julho, a Meta afirmava que usar o orçamento de tokens com critério importa tanto quanto escalar o test-time compute.
- No blog de lançamento, as três categorias de imagem do Arena aparecem em três gráficos separados, cada um datado de 5 de julho de 2026.
- O comportamento de autorrevisão podia assumir três formas descritas pela Meta: ajuste local, nova geração do zero ou mudança de tática para uso de ferramenta.
