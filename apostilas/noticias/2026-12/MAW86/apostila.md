# Te identificam sem ler o que você digitou

_2026-12-27 · noticia_

Em 18 de dezembro de 2026, o Google Research publicou uma avaliação sobre o esquema de compartilhamento de dados de busca europeus previsto no Digital Markets Act, e a conclusão dos autores é que as medidas de anonimização definidas não bastam para proteger a privacidade. Aqui você entende o que entra nesse arquivo, por que tirar eventos não torna o texto restante anônimo e o que cada número da avaliação realmente mede, e o que não mede. Você vê as quatro frentes de risco descritas no estudo: exposição direta, inferência, agrupamento de eventos e combinação com bases externas. No fim, há um caminho prático para aplicar essa leitura aos dados que sua própria equipe maneja: minimizar campos, restringir acesso e usar registros sintéticos em vez de cruzar dado real com informação pública.

## O fato

Em 18 de dezembro de 2026, o Google Research publicou no research.google uma avaliação do esquema de compartilhamento de dados de busca previsto no Digital Markets Act (DMA), a lei europeia dos mercados digitais. O texto se chama 'Why Europe's search data sharing mandate puts users' privacy at risk', tem como autores Alessandro Epasto e Kareem Amin, e se apoia no artigo 'How Not to Anonymize Search Logs'. A conclusão dos autores é que as medidas estabelecidas para anonimizar esses dados são insuficientes para proteger a privacidade e expõem milhões de usuários na Europa a riscos graves de privacidade, principalmente dadas as capacidades das ferramentas modernas de IA.

O número que abriu a discussão precisa ser lido com o recorte certo: 4,6 milhões de históricos de busca reconstruídos em uma semana de teste, com 70% de acerto. Segundo a empresa, isso cobre entre 3,1 e 3,6 milhões de pessoas. São grupos de registros reunidos pela avaliação em ambiente controlado, não identidades confirmadas, e não histórico entregue a alguém. Os 70% medem o acerto na tarefa avaliada, não uma taxa de reidentificação de pessoas.

Duas ressalvas vêm do próprio texto e mudam como ler tudo o que segue. Primeiro, a avaliação é da própria empresa: correu em infraestrutura com acesso interno restrito e auditado, foi acompanhada pelas equipes internas de privacidade e jurídico, e os detalhes dos exemplos foram alterados para proteger quem buscava. É a leitura de quem tem interesse no resultado, não um parecer independente. Segundo, é avaliação de risco, não incidente de vazamento confirmado: o estudo não comprova transferência real dos registros analisados.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## O que é o Digital Markets Act e o que ele exige

O Digital Markets Act é a lei europeia dos mercados digitais, publicada em 2022. O artigo 6(11), no eur-lex.europa.eu, trata do acesso que empresas de busca podem pedir a um buscador dominante: o acesso tem de ser concedido em termos justos, razoáveis e não discriminatórios. E o mesmo dispositivo exige que os dados pessoais de busca, de clique e de visualização sejam anonimizados antes de sair.

Aqui há duas coisas diferentes que é fácil confundir. A obrigação legal vem do regulamento de 2022. As medidas técnicas concretas de anonimização vêm de uma decisão da Comissão Europeia publicada em julho de 2026, que especifica o que o Google é obrigado a seguir antes de compartilhar os dados. A crítica feita pelo Google à escolha técnica desses filtros é uma coisa; a existência da obrigação é outra.

O ponto conceitual que sustenta toda a avaliação: anonimizar vai além de apagar nome e identificador direto. Um registro pode estar sem nenhum identificador e ainda assim carregar informação pessoal no texto, nos metadados e na combinação de vários registros. É essa distância entre 'sem ID' e 'anônimo' que o estudo mede. O portal oficial com os gatekeepers e os processos do DMA está em digital-markets-act.ec.europa.eu.

Fonte: <https://eur-lex.europa.eu/eli/reg/2022/1925/oj>

## O que o esquema cobre

O escopo restringe-se à lista de categorias prevista nas regras avaliadas, sem abranger o arquivo bruto de todo mundo. Vale para toda busca feita no EEA, o Espaço Econômico Europeu, os 27 países da União Europeia mais Islândia, Liechtenstein e Noruega. Ler a lista é o primeiro passo para entender por que o volume envolvido chega à escala de centenas de bilhões de eventos.

- Texto da busca, exatamente como a pessoa digitou.
- A lista de resultados apresentados, em ordem.
- Os links que a pessoa clicou.
- As páginas vistas.
- Data da interação.
- Localização.
- Idioma da busca.
- Aparelho usado.
- Identificador da sessão.
- O tempo de cada interação.
- As abas visíveis na página, do tipo Imagens e Notícias.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## Quase tudo passa pelos filtros

![Só 8,2% dos eventos seriam cortados; os 91,8% restantes manteriam o texto da pessoa.](figuras/04-quase-tudo-passa-pelos-filtros.png)

_Só 8,2% dos eventos seriam cortados; os 91,8% restantes manteriam o texto da pessoa._

Este número é da avaliação do Google: Só 8,2% dos eventos de busca seriam cortados. Os 91,8% restantes manteriam o texto da pessoa, palavra por palavra. Em volume anual estimado sob o esquema, o arquivo passa de 700 bilhões de buscas, 10 trilhões de resultados e 1 trilhão de cliques. São projeções de volume sob as regras avaliadas, não compartilhamento real comprovado.

O ponto é este: Tirar eventos não torna o texto restante automaticamente anônimo. Um filtro que descarta uma pequena fração deixa o resto intacto, e é o resto que carrega o conteúdo das perguntas. Quando o filtro é aprovado ou rejeitado item a item, um registro que passa sai com o texto literal preservado.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## O antes e depois de um registro

O quadro que a empresa mostra tem legenda expressa: é exemplo sintético. Não é consulta de pessoa real com detalhes trocados, e os outros exemplos da pesquisa também foram modificados para proteger a privacidade. A diferença que ele ensina é conceitual, e é a mais importante de todas: de um lado cai a precisão do metadado, do outro o conteúdo fica intacto.

Exemplo: Imagine o registro de uma busca com localização, horário e abas abertas. Depois de passar pelas regras, a localização vira uma região maior, o tempo de cada interação sai em faixas largas em vez do valor exato, e as abas da página continuam no arquivo. O texto da consulta permanece o mesmo. Ou seja: o registro fica menos preciso sem ficar menos revelador no que importa, no que a pessoa perguntou. Antes de concluir qualquer coisa a partir de um quadro como esse, confira sempre a legenda: sem ela, um exemplo sintético pode ser lido como dado real.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## As quatro frentes de risco

A avaliação organiza o problema em quatro frentes, e elas podem se reforçar entre si. Não são quatro percentuais que se somam, nem quatro estágios de um mesmo ataque. Cada frente tem um denominador próprio, e misturá-las é o erro de leitura mais comum nesse tipo de estudo.

- Exposição direta: A busca que já chega com dado pessoal dentro dela, como nome, endereço ou telefone.
- Inferência: Os metadados ao redor da busca podem dizer mais do que a pessoa pretendia.
- Agrupamento de eventos: Buscas espalhadas no tempo podem formar uma linha do tempo só.
- Dado externo: Um registro único aumenta o risco de associação com bases que já existem fora do arquivo.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## Exposição direta: dado pessoal dentro do próprio texto

Na frente mais direta, dá para expor alguém só lendo o texto da busca. Na janela de 30 dias da avaliação, mais de 2,8 bilhões de buscas distintas permaneceriam com informação pessoal detectada. É estimativa do conjunto avaliado depois do esquema, não volume comprovadamente divulgado. Nesse volume, são 54,2 milhões de valores distintos detectados, e valores não são pessoas: nome, endereço, telefone, documento podem se repetir.

A fragilidade é estrutural: Cada palavra sozinha é comum, e isso não torna a frase anônima. O estudo mostra que uma frase feita só de termos correntes pode ser única, e a regra checa os itens isoladamente. Por isso o resultado agregado pesa mais que qualquer caso individual: na janela avaliada, o Google estimou cerca de 370 milhões de buscas com duas ou mais informações pessoais no conjunto que passaria pelos filtros. É risco acumulado no conjunto, não lista de pessoas expostas.

Exemplo: Um teste foi feito contra registros públicos de óbito da França. Nele, quase 6% das pessoas passariam em todos os filtros e poderiam ter o nome completo liberado numa busca. Extrapolar isso para a população inteira dá perto de 4,1 milhões. É extrapolação da cobertura dos critérios avaliados, não contagem de cidadãos com dado efetivamente divulgado. O padrão que fica é o que importa: dado pessoal circula em volume alto, e um teste baseado em palavras comuns não resolve isso.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## Tamanho do grupo não garante anonimato

A segunda frente tenta esconder a pessoa num grupo. A avaliação descreve um mínimo de mil buscas, e na publicação o resumo das regras e a análise de risco contam esse mínimo de formas distintas. Por isso, a unidade do limiar importa menos que o efeito: tamanho de grupo, sozinho, não garante anonimato quando o texto da busca sai cru e pode ser mais específico do que o grupo em que está.

Na leitura agregada, mil registros compartilhados não significam mil pessoas indistinguíveis. Se o conteúdo de cada registro é estreito, um grupo grande no papel pode conter uma pessoa só em termos práticos, e o estudo encontra esse padrão. Antes de aceitar que um limite mínimo protege alguém, pergunte o que exatamente foi contado: eventos, pessoas distintas ou outra coisa.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## Inferência de localização

Depois vem a localização: Um modelo de prateleira localizou 79% das buscas com intenção local na Irlanda, com erro mediano de 2,9 km, na avaliação da empresa. O achado é de precisão: a localização pode sair mais exata do que o esquema pretendia. Saber o ponto não equivale a identificar a pessoa, e essa é a linha que separa o resultado de uma conclusão exagerada.

O Google estima pelo menos 700 mil pessoas no alcance desse risco em uma semana, na Irlanda. É estimativa de alcance da empresa, não vítimas identificadas. Vale para o recorte testado: buscas com intenção local, na Irlanda, num modelo comum de IA, sem trabalho artesanal de preparação.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## Agrupamento de eventos: a informação sensível está no conjunto

A terceira frente é o agrupamento de eventos: buscas avulsas que, juntas, contam outra história. Há dado sensível em buscas isoladas, mas o conjunto amplia a exposição: busca que pouco diz sozinha, somada, vira perfil sensível. Não era prontuário, mas a avaliação montou um perfil médico detalhado com 27 buscas em 104 dias.

O número da abertura está logo abaixo. O Google Research pediu a uma IA para agrupar as buscas pelo texto das consultas e, em uma semana, obteve 4,6 milhões de históricos estimados. Segundo a empresa, isso cobre entre 3,1 e 3,6 milhões de pessoas, com 70% de acerto na tarefa avaliada. Os 70% não são taxa de reidentificação de pessoas. O alerta do estudo é geral: ferramentas modernas de IA ampliam riscos de privacidade mesmo quando identificadores diretos são removidos, porque tornam simples e barato um trabalho que antes exigia equipe.

Antes dos números, vale registrar o tipo de informação sensível cuja exposição o Google considera possível no esquema avaliado: saúde, dinheiro e trabalho são exemplos de temas sensíveis nesse volume. As pessoas buscam sintoma médico, conta atrasada e pergunta que não fariam em voz alta. O próprio Google informa que alterou os detalhes dos exemplos públicos para preservar a privacidade de quem buscava, não se trata de publicação dos dados reais das pessoas citadas.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## Combinação com bases que já existem fora do arquivo

A quarta frente usa o que já está do lado de fora. Em um mês, 29,8% dos cliques em sites externos foram únicos dentro do próprio país e do próprio dia. Isso corresponde a mais de 5 bilhões de registros, 77,4% dos usuários logados e mais de 100 milhões de pessoas. Os dois últimos números são alcance potencial na população observada, não percentual de pessoas identificadas.

No cenário avaliado, um registro único aumenta o risco de associação com outras bases. Um clique que aponta para uma página específica funciona como marca: quem recebe o arquivo e tem outro conjunto de dados pode encontrar uma correspondência. E essas pessoas potencialmente afetadas não são identidades confirmadas, o que o estudo mostra é que a correspondência é possível, não que ela aconteceu com cada uma dessas pessoas.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## O método que falta — e o histórico que serve de alerta

Na leitura do próprio Google, as medidas não se apoiam nos dois referenciais consolidados de privacidade: k-anonymity e differential privacy. São técnicas com proteções e pressupostos diferentes entre si, e nenhuma delas é garantia automática de que ninguém seja revelado. A crítica de que o caminho adotado é novo e não testado vem da empresa, é uma posição registrada na publicação, não um veredito externo.

O histórico que ela cita serve de alerta para qualquer equipe que monte anonimização à mão. Os logs de busca da AOL, em 2006, caíram. O conjunto do Netflix Prize também. Os cartões de transporte myki, de Melbourne, caíram. As tabelas resumo do censo dos Estados Unidos foram expostas. Em cada caso, o arquivo parecia anônimo quando foi liberado e deixou de ser depois que alguém o combinou com outra fonte. A lição prática: anonimizar heurísticas próprias não substitui um framework testado por pares, e cada campo solto no arquivo é uma superfície de ataque.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## Os números da avaliação, cada um com o que mede

Cada número abaixo tem um denominador próprio. Eles não se somam e não contam a mesma coisa.

- 8,2% dos eventos de busca seriam cortados pelas regras avaliadas, percentual de eventos descartados, não de pessoas protegidas.
- 91,8% de todos os eventos manteriam o texto da busca literal, o inverso do item anterior, no mesmo denominador.
- Mais de 700 bilhões de buscas, 10 trilhões de resultados e 1 trilhão de cliques por ano, projeção de volume sob o esquema, não dado já transferido.
- Mais de 2,8 bilhões de buscas distintas com informação pessoal detectada, em uma janela de 30 dias, estimativa do conjunto avaliado que permaneceria.
- 54,2 milhões de valores distintos de informação pessoal detectada, valores, não pessoas.
- Cerca de 370 milhões de buscas distintas por mês com dois ou mais dados pessoais, no conjunto que passaria pelos filtros.
- Quase 6% das pessoas num teste contra registros públicos de óbito da França passariam em todos os filtros; perto de 4,1 milhões é extrapolação para a população francesa, não contagem de expostos.
- 79% das buscas com intenção local na Irlanda localizadas, erro mediano de 2,9 km, ao menos 700 mil pessoas no alcance em uma semana, precisão geográfica e alcance estimado, não identificação.
- 4,6 milhões de históricos estimados em uma semana, cobrindo entre 3,1 e 3,6 milhões de pessoas, com 70% de acerto, acerto da tarefa de agrupamento, não taxa de reidentificação de pessoas.
- 29,8% dos cliques em sites externos únicos dentro do país e do dia, em mais de 5 bilhões de registros, com 77,4% dos usuários logados e mais de 100 milhões de pessoas, últimos dois são alcance potencial, não identidades confirmadas.
- 30,7% dos subgrupos analisados continham uma única pessoa, não é percentual de indivíduos reidentificados.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## O que muda para você

Muda o critério com que você aceita um arquivo 'anonimizado'. Se você recebe, exporta ou publica dados de usuários, o teste útil não é 'removemos os nomes', e sim 'o que sobra no texto, nos metadados e na combinação de registros'. É exatamente aí que o estudo localiza o risco: identificador removido, conteúdo preservado.

Exemplo: Imagine que sua equipe precise entregar uma amostra de buscas para uma análise externa. Segundo a lógica do estudo, tirar o identificador da sessão e arredondar a localização reduz a precisão dos metadados, mas o texto digitado continua lá, e é o texto que carrega sintoma, dívida, endereço e documento. O mesmo raciocínio vale para logs de produto: um clique único em uma página específica pode funcionar como marca dentro de um conjunto grande.

Fonte: <https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/>

## O que fazer hoje

1. Peça a revisão à equipe de privacidade antes de liberar qualquer base: o resultado esperado é uma avaliação registrada, com escopo e critério definidos, em vez de um aceite informal de que o arquivo está anônimo.
2. Trabalhe com registros sintéticos nos testes e demonstrações: o esperado é poder validar o fluxo e a formatação sem expor dado real de cliente.
3. Não envie dados de clientes a serviços externos durante a análise: o esperado é que o processamento aconteça dentro da infraestrutura com acesso controlado que sua empresa já usa.
4. Minimize os campos que circulam: Corte do arquivo tudo que o objetivo não exige, começando por texto livre, identificadores de sessão e dados de localização: o esperado é menos superfície de exposição por registro.
5. Restringir quem tem acesso: Limite a consulta a pessoas e sistemas com necessidade concreta, com registro de quem acessou, o esperado é que um acesso indecente possa ser rastreado.
6. Aplique esse cuidado nos dois sentidos: Vale para o dado que você recebe e para o que você manda embora, inclusive em integrações com terceiros.

## O que conferir

- A avaliação é da própria empresa, escrita por pesquisadores do Google Research, em infraestrutura com acesso restrito e auditado e com exemplos alterados para proteger as pessoas. É leitura interested: use as conclusões técnicas, mas não as trate como parecer independente.
- É avaliação de risco, não incidente de vazamento confirmado. O estudo não comprova transferência real dos registros analisados; os volumes são estimativas do conjunto avaliado sob as regras.
- Percentual de eventos, valores, subgrupos e alcance não são a mesma coisa que percentual de pessoas identificadas. Cada número da avaliação tem um denominador, e os quatro não se somam.
- Os exemplos públicos foram modificados pela empresa para preservar a privacidade: eles são reais, com detalhes alterados, não casos ilustrativos.
- Outros pesquisadores também encontram vulnerabilidades nesses tipos de dado: o post cita Sánchez et al., 2026, em que usuários foram reidentificados a partir dos dados. Isso reforça o achado, mas continua sendo trabalho citado, não repetido por um órgão independente.
- Não existe aqui um teste que você rode por conta própria cruzando dado real com o que está público. Falhar em identificar alguém numa amostra pequena não demonstra anonimato, a revisão humana da equipe de privacidade é o que conta.
- Há um limite institucional declarado: O Google afirma que não pode alterar esse esquema de anonimização sem que a Comissão Europeia revise as medidas, e por isso chama a comunidade de pesquisa em privacidade para trabalhar junto com a empresa e com a Comissão.
- A frente política é posição pública, não decisão: em 16 de julho de 2026, Kent Walker, presidente de Assuntos Globais do Google e da Alphabet, publicou no blog.google que as decisões daquele dia arriscam minar salvaguardas de privacidade e segurança de milhões de europeus, e que milhões teriam a busca privada exposta a empresas desconhecidas, sem anonimização adequada e sem consentimento. As consequências que ele lista, privacidade do cidadão, segredo comercial das empresas e segurança nacional, são dele. O pronunciamento cobre duas decisões distintas tomadas naquele dia, e a leitura de uma não se aplica automaticamente à outra.
- Walker afirma que o Google ofereceu soluções repetidamente e diz que as decisões deixam de lado evidência extensa de dano ao usuário, e invoca, citando a própria decisão, um processo flexível baseado em evidência como crítico para ajustar as medidas. Isso é atribuição dele à Comissão, não verificação independente do conjunto da decisão; o posicionamento dele pede equilíbrio entre objetivos de concorrência e privacidade.

Fonte: <https://blog.google/company-news/inside-google/around-the-globe/google-europe/the-dma-should-not-undercut-security-privacy-for-europeans/>

## Glossário

- DMA (Digital Markets Act): Lei europeia dos mercados digitais, de 2022; entre outras coisas, trata do acesso que buscadores terceiros podem pedir e exige anonimizar dados pessoais de busca, clique e visualização.
- EEA (Espaço Econômico Europeu): Os 27 países da União Europeia mais Islândia, Liechtenstein e Noruega; é o escopo das buscas abrangidas pelo esquema.
- Anonimização: Remover informação que identifique uma pessoa antes de liberar um arquivo; o estudo mostra que apagar identificadores não é o mesmo que anonimizar.
- Metadado: Dado sobre o registro, em vez de conteúdo dele, data, localização, idioma, aparelho, tempo de interação, abas abertas.
- Identificador de sessão: Código que agrupa as interações de uma mesma sessão de uso; removê-lo não impede reconstruir a sequência.
- Sessionization: Juntar várias buscas da mesma pessoa ao longo do tempo para formar uma linha do tempo e um perfil mais rico.
- Inferência: Concluir informação sobre a pessoa combinando o que ela escreveu com o contexto do registro.
- Registro único: Evento que aparece uma só vez dentro de um recorte, como país e dia; serve como marca para tentar associação com outras bases.
- K-anonymity: framework consolidado de privacidade baseado em atingir um tamanho mínimo de grupo; não é garantia automática de que ninguém seja revelado.
- Differential privacy: Framework consolidado de privacidade com proteções e pressupostos próprios; também não é garantia automática.
- Subgrupo: Divisão de um grupo de registros analisado na avaliação; um subgrupo com uma pessoa só não é uma lista de pessoas identificadas.
- Extrapolação: Projeção de um resultado obtido numa amostra para uma população inteira; o valor projetado não é contagem de casos reais.

## Para onde ir depois

- Leia a publicação original no blog do Google Research e o texto 'How Not to Anonymize Search Logs' para ver os métodos e os recortes de cada número.
- Consulte o artigo 6(11) do Digital Markets Act no eur-lex.europa.eu e o portal do DMA em digital-markets-act.ec.europa.eu para separar o que é obrigação legal do que é escolha técnica de implementação.
- Pegue um arquivo que sua equipe já exporta ou recebe e liste, campo por campo, o que continua revelador depois de remover identificadores.
- Escreva esse checklist de minimização como critério de revisão antes do próximo fornecimento de dados a terceiros.
- Se sua empresa trabalha com dados de usuários, proponha à equipe de privacidade uma avaliação com registros sintéticos e acesso controlado, quem organiza isso agora sai na frente quando a régua apertar.

## Além do vídeo

- Alessandro Epasto é Principal Research Scientist e Kareem Amin é Senior Staff Research Scientist, ambos do Google Research.
- A publicação de 18 de dezembro de 2026 aparece nas áreas Machine Intelligence e Security, Privacy and Abuse Prevention do blog do Google Research.
- A posição do Google sobre o DMA está publicada no blog.google na seção Company news / Inside Google / Around the globe / Google Europe.
- A avaliação usou somente os dados cujo compartilhamento com terceiros é previsto sob o DMA, processados conforme a metodologia de anonimização da Comissão.
