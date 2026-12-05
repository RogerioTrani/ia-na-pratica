# Acabou o problema de adivinhar a origem de um texto no Vibe

_2026-12-04 · noticia_

Esta apostila explica a marcação de conteúdo gerado por IA que a Mistral anunciou em 2 de dezembro de 2026. Você vai entender as duas camadas usadas, a marca d'água embutida no conteúdo e o metadado C2PA com assinatura digital, e por que elas se complementam. Também vai saber onde a marcação já vem ligada, como ativá-la na API e no Studio e como verificar um arquivo na ferramenta oficial. Por fim, vê os limites da detecção, que é estatística e pode errar.

## O fato

Em 2 de dezembro de 2026, a Mistral anunciou a disponibilidade de marcação e detecção de saídas geradas por IA em seus produtos e na camada de inferência. A marcação combina duas técnicas independentes: marca d'água e metadados.

No Vibe, a marcação fica sempre ativa para os modelos Mistral e de terceiros hospedados lá, com exceção dos modelos de OCR e dos modelos de transcrição de fala. Na API e no Studio, a marcação é opcional e vem desligada por padrão. A Mistral também disponibilizou ferramentas de detecção: uma API e uma página pública de verificação.

Fonte: <https://mistral.ai/news/content-authenticity>

## Por que isso importa

Saber o que foi gerado por IA e o que não foi é importante para empresas, instituições e pessoas. Procedência é a origem e o histórico de um conteúdo. Sem uma marca no próprio arquivo, a pergunta sobre quem produziu um texto ou uma imagem fica sem resposta confiável, e a análise vira palpite.

A proposta da Mistral é colocar essa informação dentro do conteúdo. A empresa diz que quase todo grande provedor de IA generativa anunciou esforços parecidos para garantir a procedência e rotular as saídas. Segundo o anúncio, a marcação ajuda a identificar conteúdo gerado pela Mistral, em linha com regulações como a EU AI Act, da União Europeia, que busca preservar a integridade do conteúdo criado por humanos.

Fonte: <https://mistral.ai/news/content-authenticity>

## Marca d'água: o sinal dentro do conteúdo

![O sinal é inserido nos tokens gerados e a detecção analisa a escolha de cada token.](figuras/03-marca-d-agua-o-sinal-dentro-do-conteudo.png)

_O sinal é inserido nos tokens gerados e a detecção analisa a escolha de cada token._

Uma marca d'água, nesse caso, é um sinal imperceptível para a leitura humana e detectável por máquina, embutido no próprio conteúdo gerado. Ela não é um carimbo visível colado por cima. A Mistral explica que o sinal estatístico é inserido nos tokens que o modelo gera, sem afetar a qualidade da saída. Token é o pedaço de texto que o modelo produz de cada vez, como uma palavra ou parte dela.

Na detecção, o sistema analisa a escolha de cada token e calcula quanto sinal de marca d'água ela contém. Por isso o resultado é estatístico. A detecção é mais confiável em sequências longas de texto, em que o modelo teve mais liberdade para escolher as palavras. Um trecho curto dá menos material para a análise.

Exemplo: imagine um texto longo gerado pela API com a marcação ligada. Cada escolha de token leva um pouco do sinal, e a ferramenta de detecção analisa essas escolhas em conjunto. Um texto de uma frase oferece menos escolhas para analisar, por isso o resultado tende a ser menos firme.

Fonte: <https://mistral.ai/news/content-authenticity>

## Metadados C2PA: a assinatura no arquivo

A segunda camada é o metadado. Para arquivos que aceitam esse tipo de informação, a Mistral assina digitalmente o arquivo com metadados que seguem o padrão C2PA. C2PA é a sigla de Coalition for Content Provenance and Authenticity, e o padrão é uma especificação técnica aberta para registrar a origem e a autenticidade de um conteúdo.

O metadado tem uma assinatura digital e um carimbo de tempo, chamado de timestamp. A assinatura é uma garantia criptográfica de quem assinou o arquivo. O carimbo registra o momento em que a assinatura foi feita. Ferramentas de terceiros também conseguem ler essas credenciais de conteúdo e outros metadados que ajudam a estabelecer a procedência.

Nem todo tipo de arquivo recebe esse metadado. A marcação só se aplica aos formatos que suportam essa informação, e a lista completa está na documentação técnica da Mistral.

Fonte: <https://mistral.ai/news/content-authenticity>

## Como as duas camadas trabalham juntas

![A marcação combina duas técnicas independentes: marca d'água e metadado C2PA.](figuras/05-como-as-duas-camadas-trabalham-juntas.png)

_A marcação combina duas técnicas independentes: marca d'água e metadado C2PA._

A Mistral aplica as duas camadas sempre que isso é tecnicamente possível. As técnicas são independentes: se uma delas não for possível ou falhar para uma saída, a outra ainda pode marcar a saída. Na prática, uma camada cobre a falha da outra, e a marcação não depende de uma única técnica.

Algumas categorias de saída não recebem marcação, por motivos legais ou técnicos. Por isso, a presença de marca não é garantida em todo resultado, e a ausência de marca também não prova nada por si só.

Fonte: <https://mistral.ai/news/content-authenticity>

## Onde a marcação já vem ligada: Vibe

No Vibe, a marcação vem ligada desde o início e não exige nenhuma configuração. Ela vale para os modelos Mistral e de terceiros hospedados no Vibe. Ficam de fora os modelos de OCR e os modelos de transcrição de fala.

Quem gera saídas no Vibe recebe a origem marcada sem fazer nada. Essa é a diferença principal em relação à API e ao Studio, em que a marcação precisa ser ativada.

Fonte: <https://mistral.ai/news/content-authenticity>

## API e Studio: marcação opcional

Na API e no Studio, a marcação é opt-in: vem desligada por padrão e só funciona quando você a ativa. Opt-in quer dizer que a escolha é de quem usa o recurso.

Na API, a marcação é controlada por um parâmetro de requisição, que funciona como qualquer outro parâmetro. Ele é definido em cada chamada onde você quer a marcação aplicada. Chamadas sem o parâmetro seguem sem marcação. Isso permite decidir caso a caso.

No Studio, a marcação liga e desliga por um toggle. Usuários Enterprise podem ativar o recurso para a organização inteira, o que ajuda times que querem padronizar o comportamento sem configurar cada conta separadamente.

Fonte: <https://mistral.ai/news/content-authenticity>

## Implantação própria e Private Cloud

Para clientes SaaS, a marcação e a detecção funcionam sem nenhuma configuração. No Mistral Private Cloud, a implantação está em andamento, e quem usa esse modo deve falar com a equipe de conta da Mistral para saber os detalhes.

Quem hospeda os modelos na própria infraestrutura, o que a Mistral chama de self-hosted, pode usar as ferramentas de marcação e detecção. Alguns passos continuam sob responsabilidade de quem implanta, por motivos de segurança: preencher os valores secretos da marca d'água, assinar o conteúdo gerado com certificado próprio e guardar as chaves da marca d'água e o certificado raiz. Esse último ponto é o que permite reconhecer marcas feitas no passado.

Fonte: <https://mistral.ai/news/content-authenticity>

## Os números

![A ferramenta de verificação aceita arquivos de até 18 MB.](figuras/09-os-numeros.png)

_A ferramenta de verificação aceita arquivos de até 18 MB._

- 2 de dezembro de 2026: data do anúncio da marcação e da detecção pela Mistral.
- 2 camadas: marca d'água e metadado C2PA. Elas são independentes e usadas juntas sempre que possível.
- 18 MB: tamanho máximo de arquivo aceito pela ferramenta de verificação. Arquivos maiores ficam fora desse limite.
- PDF, PNG, JPEG, SVG, GIF, WebP, MP3 e WAV: formatos aceitos pela ferramenta de verificação.
- Padrão de ativação: ligada por padrão no Vibe e desligada por padrão na API e no Studio.

Fonte: <https://mistral.ai/verify>

## O que muda para você

Se você gera conteúdo no Vibe, a origem já vem marcada e você não precisa lembrar de nada. Se você usa a API ou o Studio, a marcação só existe onde você a ativou. Isso muda a forma de pensar a procedência: ela passa a ser uma decisão de implantação, não um detalhe que aparece por acaso.

Exemplo: imagine um time que usa a API com a marcação ativada para gerar textos de atendimento. Se alguém questionar a origem de um texto, o time pode submeter o caso à ferramenta de detecção da Mistral. O resultado é um indício, não uma certeza, porque a detecção é estatística. Se houver dúvida séria, o time precisa olhar o resultado junto com o contexto, e não só com a marca.

Fonte: <https://mistral.ai/news/content-authenticity>

## O que fazer hoje

1. No Vibe, não há o que configurar: a marcação já está ativa. Resultado esperado: as saídas geradas no Vibe já saem com a marcação.
2. Na API, inclua o parâmetro de requisição de marcação apenas nas chamadas em que quer a marcação aplicada. O nome exato do parâmetro está na documentação técnica da Mistral. Resultado esperado: essas chamadas saem marcadas, e as demais seguem sem marcação.
3. No Studio, ative o toggle de marcação para a organização. O recurso de ativação para a organização inteira está disponível no plano Enterprise. Resultado esperado: a marcação fica ligada para a organização.
4. Para verificar um arquivo, acesse mistral.ai/verify e envie o arquivo em um dos formatos aceitos, de até 18 MB. Resultado esperado: a ferramenta informa se o arquivo traz sinais de procedência da Mistral, como credenciais de conteúdo C2PA e marcas d'água invisíveis. Os arquivos são processados só para análise e não são guardados.

Fonte: <https://mistral.ai/verify>

## O que conferir

- A detecção é estatística. Pode haver falso negativo, que é texto marcado que não é detectado, e falso positivo, que é texto sem marca apontado como marcado.
- Um documento com só parte gerada por IA pode ser marcado por inteiro, porque a detecção não separa o trecho marcado do restante.
- A detecção de marca d'água é mais confiável em textos longos, em que o modelo teve mais liberdade para gerar. Textos curtos exigem mais cautela na leitura do resultado.
- Nem toda saída é marcada. Algumas categorias ficam de fora por motivos legais ou técnicos.
- O metadado C2PA só existe em arquivos de formatos que suportam esse tipo de informação.
- Na API e no Studio, sem ativar a marcação, a saída não sai marcada. Confira a configuração antes de depender dela.
- Em implantação própria, guardar as chaves da marca d'água e o certificado raiz é o que permite reconhecer marcas antigas. Essa parte é de responsabilidade de quem implanta.
- Na verificação de marcas em imagem, a detecção é feita pela BlackForestLabs.

Fonte: <https://mistral.ai/news/content-authenticity>

## Glossário

- Marca d'água: sinal imperceptível para a leitura humana e detectável por máquina, embutido no conteúdo gerado.
- Token: pedaço de texto, como uma palavra ou parte dela, que o modelo gera de cada vez.
- Metadado: informação anexada ao arquivo, além do conteúdo que se vê.
- C2PA: padrão técnico aberto para registrar a origem e a autenticidade de um conteúdo.
- Assinatura digital: garantia criptográfica de quem assinou o arquivo.
- Carimbo de tempo (timestamp): registro do momento em que o arquivo foi assinado.
- Procedência: origem e histórico de um conteúdo.
- Opt-in: recurso que só funciona depois que você ativa.
- Falso positivo: detecção que aponta marca em conteúdo que não a tem.
- Falso negativo: conteúdo com marca que a detecção não identifica.
- Self-hosted: modelo hospedado na própria infraestrutura de quem usa.
- EU AI Act: regulamento da União Europeia sobre sistemas de inteligência artificial.

## Para onde ir depois

- Leia o post oficial da Mistral sobre marcação e detecção em https://mistral.ai/news/content-authenticity para ver o anúncio completo.
- Consulte a documentação oficial da Mistral para Vibe e Studio em https://docs.mistral.ai/ e encontre o nome do parâmetro de marcação da API e a lista de formatos com metadado.
- Teste a verificação com um arquivo seu em https://mistral.ai/verify e compare o resultado com o que você esperava.
- Pratique gerando um texto no Vibe e outro pela API com e sem o parâmetro de marcação, e confira como cada um aparece na ferramenta de detecção.

## Além do vídeo

- A lista de formatos de arquivo que recebem metadado C2PA está na documentação técnica da Mistral.
- Na implantação própria, a configuração inclui valores secretos da marca d'água, assinatura com certificado próprio e guarda das chaves e do certificado raiz.
- No Mistral Private Cloud, a implantação da marcação está em andamento, e os detalhes são tratados com a equipe de conta da Mistral.
- A ferramenta de verificação não guarda os arquivos enviados; eles são processados apenas para análise.
- A marcação de imagens é verificada com apoio da BlackForestLabs.
- Antes deste anúncio, a Mistral publicou uma solução de marca d'água de código aberto, feita com parceiros da comunidade e desenhada para ter latência mínima.
