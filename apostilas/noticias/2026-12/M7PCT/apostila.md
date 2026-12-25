# Pare de refazer um clipe por vez no Flow

_2026-12-25 · noticia_

Em 19 de maio de 2026 o Google atualizou o Flow e o Flow Music com o Gemini Omni, um agente que planeja e executa tarefas de edição nos ativos do projeto e um novo modelo de vídeo, o Omni Flash. Esta apostila explica o que cada peça faz, quem tem acesso a cada uma e onde estão os limites de assinatura, plataforma e região. Você vai entender a diferença entre o agente e o modelo, saber o que é edição em lote e como testá-la num projeto pequeno, e consegue editar faixa por faixa no Flow Music. No fim há um passo a passo para começar hoje, os cuidados antes de confiar no resultado e um glossário dos termos que aparecem no anúncio.

## O fato

Em 19 de maio de 2026 o Google publicou uma atualização do Google Flow e do Google Flow Music. A mudança central é o Gemini Omni, um modelo que o Google descreve como uma experiência agêntica inédita dentro do Flow, acompanhado de um agente que trabalha junto com você do primeiro brainstorm ao refinamento do que já existe.

Junto com o modelo, entraram três coisas que mudam o jeito de trabalhar: um agente que planeja e executa tarefas de edição nos ativos do projeto, ferramentas personalizadas criadas em linguagem natural e apps para celular. O Google apresentou tudo numa publicação da coleção I/O 2026.

Antes dessa atualização, o ciclo era linear: você gerava um clipe, conferia, corrigia, gerava de novo. O recorte novo é justamente esse, o ajuste passa a valer para o projeto, não para um arquivo isolado. É o que o Google chama de edição em lote: as mudanças que você pede se propagam por todas as partes do projeto.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Por que isso importa

Para entender o peso da mudança, vale definir o termo. 'Agêntico' quer dizer que a inteligência artificial não fica esperando instrução por instrução: ela recebe um objetivo, quebra em passos e executa uma sequência de tarefas. No Flow, isso significa que existe alguém dentro da conversa que acompanha o projeto inteiro, e não só a última frase que você digitou.

A diferença prática aparece quando você tem muitos arquivos. Em um projeto de vídeo com dez clipes, uma correção de cor ou de estilo pedida arquivo por arquivo depende de você repetir a instrução dez vezes e conferir dez saídas. Com o agente, você descreve o ajuste uma vez e ele se propaga pelos ativos do projeto. O trabalho de supervisão troca de lugar: em vez de refazer pedaço por pedaço, você dirige a sequência.

Isso não elimina a revisão humana, elimina a repetição. E é por isso que o teste que esta apostila propõe no fim é pequeno: dois ativos, o mesmo ajuste, duas saídas comparadas. É o menor experimento que mostra se o comportamento em lote se sustenta no seu material.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## O agente do Google Flow

O Google chama esse agente de parceiro criativo. Ele planeja e resolve tarefas complexas a partir do que você entrega, sempre sob o seu comando, e é feito com os modelos Gemini. Na descrição do Google, ele une a experiência do mundo real com um conhecimento profundo dos seus projetos, para ajudar tanto no começo, quando as ideias ainda são informais, quanto na etapa de criação e edição.

Os exemplos que o próprio Google dá mostram o alcance. No início de um projeto, o agente pode servir de apoio para pensar diálogos entre os personagens de uma cena ou fazer recomendações de roteiro. Nos estágios mais avançados, ele gera várias variações ao mesmo tempo para te dar mais opções, faz edições em massa para que os ajustes se propaguem por todo o projeto e organiza os elementos que você já criou em grupos, chegando a renomeá-los.

Esse último ponto é menor do que parece e resolve um problema chato de projeto grande: quando há muitos arquivos soltos, achar a cena certa vira busca manual. Se o agente agrupa e renomeia os elementos por você, a conversa passa a ser sobre a cena, não sobre o nome do arquivo.

O recorte de acesso é importante e costuma confundir: os recursos do Google Flow, incluindo o agente e o Gemini Omni, variam conforme o plano de IA do Google, a plataforma e a região. Agente e modelo podem ter recortes diferentes.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Gemini Omni e Omni Flash: o modelo por baixo

O Gemini Omni é o modelo que levou a atualização ao Flow. Segundo o Google, ele combina a inteligência do Gemini com os modelos de mídia generativa da empresa, e o resultado é descrito como um salto em três pontos: entendimento do mundo muito maior, mais funções de multimodalidade e edições mais precisas. Multimodalidade, aqui, é a capacidade de trabalhar com mais de um tipo de entrada e saída, texto, imagem, vídeo, em vez de ficar preso a um só.

Dentro do Gemini Omni está o Omni Flash, o modelo de vídeo. O Google descreve que, com ele, você transforma comandos em qualquer formato, começando pelos vídeos, e que no Flow o Omni Flash permite combinar inspiração do mundo real com conteúdo gerado e ir aprimorando as criações ao longo das conversas com o modelo. Ou seja: você pede, olha o resultado, conversa de novo e ele refina a partir do que já saiu.

A comparação que o Google faz é direta: 'pense no Omni como o Nano Banana dos vídeos'. Repare em quem a comparação se aplica, é o Omni, não o agente que organiza o projeto, que é outro recurso. A ideia é situar o Omni pelo papel que o Nano Banana cumpre na imagem: um modelo que você corrige conversando, em vez de descrevendo tudo de novo a cada tentativa.

O Omni Flash no Flow pode variar conforme plano de IA do Google, plataforma e região. Se você quer testar edições mais precisas e a consistência nova, confirme esse acesso antes.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Consistência de personagens

O problema mais citado em vídeo gerado por IA é a quebra de continuidade: o rosto muda de um plano para outro, a roupa troca, a voz do personagem não é a mesma. É o que impede de montar uma sequência inteira e é motivo para refazer clipes que já estavam bons.

O Google relata que, no Omni Flash, a consistência dos personagens é bem maior: as características gerais e a voz são preservadas em todas as cenas. Se isso se mantém no seu caso, o efeito prático é grande, você para de tratar cada clipe como uma peça isolada que pode sair de qualquer jeito e passa a poder dirigir uma sequência em que o mesmo personagem aparece do primeiro ao último plano.

Trata-se de um relato do Google sobre o comportamento do modelo, não de uma garantia medida em teste próprio. O caminho seguro, por isso, é revisar a continuidade plano a plano antes de fechar a sequência inteira: confira rosto, voz, figurino e cenário em cada corte, e só então trate a cena como pronta.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Edição em lote, variações e grupos

A edição em lote é a função que mais muda o fluxo de trabalho. Em vez de pedir o mesmo ajuste para um clipe de cada vez, você faz o pedido uma vez e ele se propaga por todas as partes do projeto. Na prática, isso serve para aquele tipo de correção que você quer uniforme: um tratamento de cor, um estilo visual, uma mudança de enquadramento que precisa valer para a cena toda.

A geração de várias variações ao mesmo tempo complementa isso. Pedir três ou quatro versões de uma mesma cena de uma só vez troca a tentativa e erro por comparação: você olha as opções lado a lado e escolhe, em vez de gerar, avaliar, gerar de novo, avaliar de novo.

Os grupos e a renomeação fecham o pacote. Depois que os elementos existem, o agente consegue organizá-los em grupos e até dar novos nomes a cada item. Isso é o que mantém o projeto legível quando ele cresce: a conversa continua com a cena e o personagem, não com um código de arquivo.

Como começar a testar: No Flow, escolha dois ativos do mesmo projeto e peça o mesmo ajuste para os dois. Compare as duas saídas. Se o ajuste chegou igual nos dois, você tem base para pedir o mesmo em lote. Se chegou diferente, você sabe, antes de ampliar, que precisa conferir caso a caso.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Flow Music: edição trecho por trecho

O Flow Music é a ferramenta de música do Google, dedicada a artistas, produtores e compositores. Ela chegou no começo de 2026 com o Lyria 3 Pro, apresentado pelo Google como o seu mais recente modelo musical, e foi a ferramenta que ganhou as novidades de edição desta atualização.

A edição agora vale trecho por trecho. Ao selecionar um trecho da música, dá para editar ou traduzir a letra, alterar o estilo da batida e fazer outras mudanças, sem mexer no restante da faixa. Também é possível extrair um sample e estendê-lo para dar outro rumo à criação. O ganho é trabalhar no pedaço que incomoda sem ter de reconstruir a música inteira.

Existe também a função de covers: Você muda totalmente o estilo da sua faixa mantendo a melodia e a estrutura originais. O Google sugere um teste simples para sentir isso, pegar uma playlist preferida e criar uma versão 'lo-fi para estudar'.

E o Omni entrou no áudio. Converse com o agente do Omni para dirigir videoclipes no Flow Music, com orientações de estilo, foco e cena, para que tudo combine com a narrativa e a cadência da música; o clipe pode ser compartilhado depois. Essa função de videoclipe está disponível para assinantes dos planos Google AI Plus, Pro e Ultra.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Apps: criar fora do computador

Flow e Flow Music aparecem como apps no anúncio de 19/05/2026.

O Google Flow pede idade mínima de 18 anos para usar. É uma condição de acesso: menor de 18 anos não consegue usar.

Um ponto que evita frustração: As versões para a web continuam com todos os recursos. Os apps dão flexibilidade para criar em qualquer lugar, e o Google avisa que os recursos variam conforme a assinatura, a plataforma, web ou celular, e a região. Ou seja, o que você vê no computador e o que aparece no celular podem não ser a mesma coisa.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Ferramentas sob medida dentro do Flow

Além do modelo e do agente, o Google abriu uma terceira frente: as Google Flow Tools. Com linguagem natural, você descreve o que precisa e cria ferramentas e fluxos personalizados dentro do Flow, sem precisar de experiência com programação. O Google cita exemplos de demanda comum: um editor de imagens específico, um redimensionador de vídeo ou shaders personalizados.

O Google chama esse tipo de recurso de vibe coding, você conversa até a ferramenta ficar como você quer, em vez de escrever código. E há um lado social: se você criar algo que acha que outros usuários gostariam de ter, pode compartilhar a ferramenta, e eles podem remixá-la nas suas próprias versões.

Um exemplo prático dessa camada: O Google cita a pixelBento, criada por um dos parceiros de acesso antecipado, para aplicar efeitos de pós-processamento como estética lo-fi e aparências de vídeo com falhas (glitch). É o tipo de coisa que antes exigia um plugin ou um passo em outro programa.

O acesso aqui tem duas camadas. Todas as ferramentas existentes estão disponíveis para usuários do Flow no mundo todo; já criar e remixar ferramentas exige assinatura de um plano com IA do Google. Se a sua ideia é só usar o que já existe, você não precisa de assinatura para isso.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## O Flow, de onde ele veio

O Flow não nasceu nessa atualização. Ele foi anunciado em 20 de maio de 2025 como a ferramenta de produção de filmes com IA do Google, criada para os modelos mais avançados da empresa: Veo, Imagen e Gemini. O Google o apresenta como a evolução do VideoFX, um experimento do Google Labs lançado no ano anterior.

Cada modelo tem um papel. O Veo é o modelo de vídeo generativo, descrito pelo Google como capaz de gerar resultados cinematográficos com física e realismo destacados. Os modelos do Gemini tornam os comandos mais intuitivos, para que você descreva o que imagina em linguagem cotidiana. O Imagen entra na criação de elementos, com conversão de texto em imagem, você pode trazer seus próprios recursos para criar personagens ou produzir os seus elementos.

Daí vem a parte de consistência que sustenta um projeto de longa duração: depois de criar um tema ou uma cena, dá para integrar esses elementos em diferentes clipes e cenas mantendo a consistência, e também usar a imagem de uma cena para começar uma nova filmagem. É o mesmo princípio da novidade de 2026 aplicado a um problema antigo.

O lançamento de 2025 veio acompanhado de cineastas parceiros. Entre os trabalhos citados está o curta Kitsune, de Henry Daubrez, lançado com o Veo 2 no início de 2025. O próprio Google registra que os curtas dos cineastas parceiros saíram com o Flow junto de outras ferramentas e técnicas, e admite que ainda está descobrindo todo o potencial da IA nas produções cinematográficas.

Fonte: <https://blog.google/intl/pt-br/produtos/conheca-o-flow-criacao-cinematografica-com-ia-usando-o-veo-3/>

## Os números

![Era a escala de disponibilidade do Google Flow informada pelo Google em maio de 2026.](figuras/11-os-numeros.png)

_Era a escala de disponibilidade do Google Flow informada pelo Google em maio de 2026._

- 19 de maio de 2026: data da atualização do Flow e do Flow Music com o Gemini Omni, publicada pelo Google na coleção I/O 2026.
- 20 de maio de 2025: data do anúncio original do Flow, quando ele foi apresentado como a ferramenta de produção de filmes com IA do Google.
- Mais de 140 países: Era a escala de disponibilidade do Google Flow informada pelo Google em maio de 2026.
- Milhões de usuários: Número de pessoas que usaram o Google Flow e o Flow Music no último ano, conforme o Google, indica ferramenta em uso real, não experimento isolado.
- 100 gerações por mês: o volume que o Google AI Pro oferecia com os principais recursos do Flow no anúncio de 2025. É a régua daquele lançamento, com data na frente, e não o limite atual.
- 18 anos: idade mínima para usar os apps do Flow e do Flow Music.
- Nenhuma métrica de benchmark: O anúncio de 20 de maio de 2025 não apresentou nota numérica de desempenho do Flow; a descrição aposta em física e realismo melhores, sem número que permita comparação.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Planos e acesso: o que cada um libera

A regra geral do Google é que os recursos variam conforme a assinatura, a plataforma e a região. Dentro desse aviso, o recorte por função é este: o agente do Flow e o Omni Flash podem ter disponibilidade diferente, e não se sabe quais planos incluem o Omni Flash.

Nas ferramentas, a divisão é entre usar e criar: todas as ferramentas existentes estão disponíveis para todos os usuários do mundo, e criar e remixar ferramentas exige assinatura dos planos com IA do Google. No Flow Music, a produção de videoclipe com o Omni está restrita aos assinantes dos planos Google AI Plus, Pro e Ultra.

Na origem, em 2025, o Google AI Pro oferecia os principais recursos do Flow com 100 gerações por mês, e o Google AI Ultra trazia limites de uso mais altos e acesso antecipado ao Veo 3 com geração de áudio nativa, os sons ambientais e os diálogos dos personagens saíam junto com a imagem. Vale registrar o recorte: o Veo 3 com áudio nativo era acesso antecipado, não disponibilidade geral.

Na ajuda atual do Google, o uso é descrito em créditos, com os recursos básicos separados dos limites ampliados dos planos pagos. Isso significa que comparar o número de gerações de 2025 com o que você tem hoje não é comparação direta: a forma de contar o uso mudou. Antes de montar seu fluxo, confira se o recurso que você quer está no seu plano.

Fonte: <https://support.google.com/flow/answer/16353333>

## O que muda para você

Imagine que você tem um projeto com dois clipes que precisam do mesmo tratamento de cor. No jeito antigo, você corrige o primeiro, confere, corrige o segundo, confere, e cada um pode sair de um jeito, o projeto anda na velocidade das suas conferências.

No jeito novo, você reúne os dois ativos do projeto, pede o mesmo ajuste de cor para os dois numa mensagem só e compara as duas saídas. Se o ajuste chegou consistente nos dois, você já tem base para pedir o mesmo em lote e dirigir a sequência em vez de refazer pedaço por pedaço. Se chegou diferente, você descobriu isso no teste pequeno, antes de gastar tempo numa sequência inteira.

O mesmo raciocínio vale para o estilo: Aplicar a mesma mudança de estilo em dois ativos e comparar é o teste mínimo que mostra como a edição em lote se comporta no seu material, e não no material de demonstração.

Fonte: <https://flow.google.com>

## O que fazer hoje

1. Abrir o Flow em flow.google.com e conferir em qual plano você está. Resultado esperado: você sabe o que o seu plano libera no Flow, já que os recursos variam conforme assinatura, plataforma e região.
2. Escolher dois ativos do mesmo projeto, dois clipes, por exemplo, e pedir ao agente o mesmo ajuste para os dois, numa mensagem só. Resultado esperado: duas saídas para comparar, uma para cada ativo.
3. Comparar as duas saídas lado a lado, olhando se o ajuste chegou igual nos dois. Resultado esperado: uma resposta clara para a pergunta 'posso pedir em lote ou preciso conferir um a um'.
4. Se o ajuste foi consistente, repetir o pedido em lote para o resto do projeto. Resultado esperado: o ajuste propagado pelas partes do projeto sem você repetir a instrução arquivo por arquivo.
5. Antes de fechar qualquer sequência, revisar a continuidade plano a plano, rosto, voz, figurino e cenário. Resultado esperado: você confirma a consistência no seu material em vez de presumir que ela veio.
6. No Flow Music, selecionar um trecho da faixa e pedir a mudança que incomoda, letra, estilo da batida, sample extraído e estendido. Resultado esperado: o trecho novo, com o restante da faixa follows o resto do que você já tinha.
7. Se quiser criar no celular e tiver 18 anos ou mais, instalar o app do Flow ou o do Flow Music. Resultado esperado: criar fora do computador, lembrando que os recursos variam conforme assinatura, plataforma (web ou mobile) e região, sem garantia de paridade.

Fonte: <https://flow.google.com>

## O que conferir

- Acesso liberado aqui não é tudo liberado ali: os recursos do Flow, incluindo o agente e o Gemini Omni, variam por assinatura, plataforma e região. Antes de montar um fluxo em cima do modelo, confirme o que está disponível no seu plano.
- Os recursos variam por assinatura, plataforma e região. Um mesmo recurso pode existir na web e não aparecer no app, ou existir em um país e não em outro.
- Criar e remixar ferramentas no Flow exige plano com IA do Google; usar as ferramentas que já existem está liberado para todo mundo. Não confunda as duas coisas na hora de planejar.
- A função de videoclipe com o Omni no Flow Music é dos assinantes Google AI Plus, Pro e Ultra, não vale para qualquer conta.
- Os apps são para maiores de 18 anos. É regra de acesso: abaixo dos 18, não entra.
- A consistência de personagens melhorou segundo o Google, mas é um relato sobre o modelo, não um resultado medido no seu projeto. Revise a continuidade plano a plano antes de fechar uma sequência.
- O número de 100 gerações por mês é do Google AI Pro no anúncio de 2025. Não use esse número como régua do plano de hoje: a ajuda atual do Google descreve o uso em créditos, com recursos básicos separados dos limites ampliados dos planos pagos.
- O lançamento do Flow, em 20 de maio de 2025, veio sem métricas de benchmark. As descrições falam em física e realismo melhores, mas não há nota numérica para comparar com outras ferramentas.
- Os curtas de cineastas parceiros foram feitos com o Flow junto de outras ferramentas e técnicas. Não atribua o resultado de um curta só à ferramenta.
- Não há prazo confirmado para os apps chegarem a outras plataformas.

Fonte: <https://blog.google/intl/pt-br/flow-updates/>

## Glossário

- Agente: Inteligência artificial que recebe um objetivo, planeja os passos e executa tarefas por conta própria, sob a sua direção, em vez de responder a uma instrução de cada vez.
- Ativos: Os arquivos que você cria e usa num projeto, clipes, imagens, elementos, faixas.
- Edição em lote: Pedir um ajuste uma vez e ter ele aplicado a vários ativos do projeto, em vez de repetir a instrução arquivo por arquivo.
- Gemini Omni: Modelo da família Gemini que entrou no Flow nesta atualização, combinando a inteligência do Gemini com os modelos de mídia generativa do Google.
- Omni Flash: une inteligência Gemini e mídia generativa; no Flow, varia conforme plano, plataforma e região.
- Multimodalidade: Capacidade de um modelo trabalhar com mais de um tipo de conteúdo, texto, imagem, vídeo, na mesma experiência.
- Consistência de personagens: Manutenção das características e da voz de um personagem entre cenas diferentes.
- Nano Banana: Modelo de imagem do Google usado pelo próprio Google como comparação para o Omni, a ideia é que o Omni faria no vídeo o papel que ele cumpre na imagem.
- Lyria 3 Pro: Modelo musical do Google com o qual o Flow Music foi lançado no começo de 2026.
- Planos com IA do Google: as assinaturas que dão acesso aos recursos do Flow; o que cada uma libera pode variar conforme plano, plataforma e região.
- Créditos: A forma como a ajuda atual do Google descreve o uso do Flow, separando os recursos básicos dos limites ampliados dos planos pagos.
- Vibe coding: Criar algo descrevendo o que você quer em linguagem natural, em conversas com a ferramenta, sem escrever código.
- Beta: Versão de um produto ainda em testes, que pode mudar e ter menos recursos que a versão final.

## Para onde ir depois

O próximo passo é um projeto pequeno, não um projeto grande. Escolha dois ativos que já existem, faça o teste de duas saídas e só depois amplie para a sequência inteira. Quem começa pelo projeto grande gasta o tempo da descoberta em retrabalho.

Depois do teste em lote, pratique as outras três funções que a atualização trouxe, uma por vez: gerar várias variações de uma cena e comparar; pedir ao agente para organizar os elementos em grupos e renomeá-los; e, no Flow Music, editar um trecho da faixa sem tocar no resto.

O ponto de partida é o Flow em flow.google.com, com a central de ajuda do Google Flow para conferir o que o seu plano libera. As duas leituras que sustentam tudo isto são o anúncio da atualização de 19 de maio de 2026 e o anúncio original do Flow, de 20 de maio de 2025.

O que treinar nesta semana: Uma correção aplicada em lote com conferência plano a plano, uma faixa editada trecho por trecho no Flow Music e uma checagem do seu plano antes de depender de um recurso específico.

Fonte: <https://flow.google.com>

## Além do vídeo

- Flow TV: Vitrine de clipes, canais e conteúdos gerados com o Veo, em que dá para ver os comandos e as técnicas usados nos clipes que você gosta.
- Controles de câmera, criação de cenários e gerenciamento de recursos: os recursos de storytelling listados no anúncio de 2025 do Flow.
- O teste sugerido pelo Google para a função de covers do Flow Music: pegar uma playlist preferida e criar uma versão 'lo-fi para estudar'.
- Ferramentas criadas pelo Google em parceria com Kat Zhang e metapuppet, além da pixelBento, citadas entre as ferramentas sob medida do Flow.
- O uso da imagem de uma cena para começar uma nova filmagem, e a integração dos mesmos elementos em clipes e cenas diferentes mantendo a consistência.
- A disponibilidade inicial de 2025: O Flow começou como recurso para assinantes dos planos Google AI Pro e Google AI Ultra nos EUA, com mais países prometidos para breve.
