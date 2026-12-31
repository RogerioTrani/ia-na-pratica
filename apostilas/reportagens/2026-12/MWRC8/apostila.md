# Uma linha extra no Claude virou a cena 3D num jogo

_2026-12-30 · reportagem_

Duas cenas 3D geradas no Claude com o mesmo tema de vila nevada, uma claramente mais caprichada que a outra: a comparação divulgada pelo perfil @Voxyz_ai (coletada em 26/12/2026) atribui a diferença a um bloco acrescentado ao pedido, hábito de um pesquisador da Anthropic de nome não confirmado. A apostila separa o que é relato do que é sugestão de design: os Artifacts criam artefatos interativos que rodam no navegador, inclusive jogos, e o bloco citado no post pede explicitamente mais qualidade visual, sem custo de tokens divulgado. Depois de ler, você sabe escrever um pedido de protótipo com objetivo, controles, progresso e destino, entende o que precisa conferir sobre os planos no uso e no compartilhamento, e roda um checklist de mecânica antes de mostrar qualquer demo a alguém.

## O contexto

A comparação mostra duas cenas 3D geradas no Claude com o mesmo tema, uma vila alpina nevada à noite, um carro pequeno carregado de presentes na estrada, um chalé de madeira escura à esquerda com janelas iluminadas e casas pequenas ao fundo. O acabamento da segunda é visivelmente mais caprichado, com iluminação mais realista, mais elementos na cena e mais coerência entre eles. O perfil @Voxyz_ai divulgou essa comparação (coletada em 26/12/2026) e atribui a diferença a um bloco colado abaixo do pedido principal, hábito de um pesquisador da Anthropic de nome não confirmado.

O terreno onde isso acontece é oficial. Os Artifacts do Claude criam artefatos interativos que rodam no navegador, páginas, ferramentas, visualizações e também jogos —, hospedados dentro do próprio aplicativo e compartilháveis por link.

Para quem trabalha com produto, o interesse prático é outro: uma cena 3D interativa concentra em uma tela o que normalmente fica espalhado em documentos. Em vez de páginas de descrição, você tem um artefato que a pessoa pode abrir no navegador. Esse formato brilha quando é preciso explicar uma ideia para sócios, clientes ou equipe, porque o primeiro debate acontece sobre algo concreto, e não sobre slides.

Existe uma fronteira que vale marcar logo no início, porque ela define o resto da leitura: reforço de visual não é garantia de mecânica, e interface clicável não é experiência jogável. A comparação é um relato com duas capturas de tela, sem testes de jogabilidade detalhados, e a lição que se aproveita dela é de interface, como mostrar objetivo e progresso, somada ao pedido explícito de acabamento visual sugerido no post.

Fonte: <https://claude.com/features/artifacts>

## O que foi divulgado e até onde vai o relato

A publicação é de um perfil, não de uma apuração jornalística. Ela apresenta duas capturas de tela de jogos 3D no Claude e sugere que a diferença de qualidade vem de um complemento de prompt repetido pelo pesquisador em vários pedidos de cena 3D. O texto disponível da instrução termina no meio da frase: "I want this to be at the level of quality where someone who does this for a", e o post completo não está integralmente acessível.

Isso significa duas coisas para você. Primeiro: não há como reproduzir o bloco exato do post, e não há informação sobre teste controlado, modelo ou semente usados na comparação. Segundo: a ideia central continua útil, porque ela independe da frase original. O que faz a cena parecer pronta é o pedido explicitar experiência, objetivo, progresso, destino, reinício, em vez de descrever só cenário.

O caminho honesto, portanto, é construir o seu próprio pedido e tratar a diferença da comparação como hipótese plausível sobre por que o modelo capricha mais quando cobram qualidade. O relato traz apenas o bloco de prompt citado por @Voxyz_ai, sem guia oficial por trás, e a sugestão é de visual: não comprova mecânica de jogo.

## Artifacts: o terreno oficial

Artifact é o nome que o Claude dá para o artefato interativo que ele cria em uma conversa: um item que roda no navegador, ao lado do chat, sem exigir que você baixe ou instale nada. Podem ser páginas, documentos, ferramentas, visualizações de dados e jogos.

Isso muda a forma de prototipar porque o ciclo fica curto. Você descreve a ideia, o Claude gera o artefato, você abre, clica, joga, aponta o que está errado e pede a correção, tudo no mesmo lugar. Não há build, deploy nem servidor intermediário para sustentar a demonstração, o que derruba o custo de tentar uma versão descartável.

O ponto de atenção é que artefato gerado não é produto testado. O código aparece, roda e parece pronto, mas continua sendo uma primeira versão escrita por um modelo. Antes de mostrar a alguém, leia o que ele escreveu e execute o artefato no seu ambiente, não confie na captura de tela nem na gravação de demonstração como prova de funcionamento.

Fonte: <https://claude.com/resources/articles/claude-powered-artifacts>

## 3D Builds é outra coisa

![Os dois recursos do Claude têm destinos diferentes: cena 3D no navegador ou peça física pa](figuras/04-3d-builds-e-outra-coisa.png)

_Os dois recursos do Claude têm destinos diferentes: cena 3D no navegador ou peça física pa_

Vale marcar o escopo para não gerar expectativa errada: a cena 3D de um jogo, gerada como Artifact, é interativa e roda no navegador; não é um modelo de peça física para fabricar.

Na prática: se o seu objetivo é explicar uma ideia em uma tela navegável, o caminho é o pedido de Artifact interativo, colando o bloco de qualidade abaixo do pedido de jogo, como sugere o post. E, no caso dos jogos, nem todo resultado sai rodando bem, o artefato pode carregar, apresentar erros e ter controles que não respondem, motivo pelo qual o checklist de teste existe.

Fonte: <https://claude.com/changelog/design-3d-parts-in-claude>

## Por que o visual sai simples quando você não pede

Um pesquisador não nomeado da Anthropic acrescenta um bloco de qualidade a muitos de seus próprios pedidos 3D; a sugestão do post é colá-lo abaixo do seu pedido de jogo. O texto coletado do bloco termina no meio da frase, então não dá para reproduzi-lo por inteiro.

A sugestão do post é colar um bloco de qualidade abaixo do pedido, mas o texto coletado termina no meio da frase: "I want this to be at the level of quality where someone who does this for a". Não há testes divulgados junto, e o efeito mostrado é visual, não uma garantia de resultado.

Esse reforço pode ter preço em uso e tempo de resposta, e medir esse preço é a informação mais útil para decidir quando usá-lo; os números não foram divulgados. Traduzindo em consequência prática, você pode gastar mais uso e esperar mais para obter uma cena melhor. Em protótipo de conversa, quase sempre vale; em iteração rápida de lógica, peça mecânica primeiro, acabamento depois.

```
Make visuals look better.
```

Fonte: <https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6>

## Planos, preços e o que muda no compartilhamento

Não presuma que os Artifacts aparecem em todos os tipos de plano do Claude: confirme na página oficial quais planos incluem o recurso e o que muda entre eles em limites de uso, regras de compartilhamento e acesso a recursos beta. Prometer acesso idêntico em todos os planos é a leitura mais arriscada, porque você promete acesso a um cliente e pode descobrir depois que o link não abre.

Limites e preços devem ser lidos na página oficial, cada número com a unidade e a comparação, porque eles não significam a mesma coisa: uma proporção em relação a outro plano não é uma quantidade absoluta de mensagens.

- Free: confira na página oficial o preço, os limites de uso e as regras de compartilhamento antes de contar com o plano para prototipar sem pagar ou distribuir demos a clientes.
- Confira os limites de cada plano na página oficial.
- Max: confira na página oficial o preço, o multiplicador de uso em relação ao Pro e os recursos incluídos. Avalie o plano quando o volume de iteração, muitas versões de cena, esbarra no teto do plano atual.
- Compare os planos na página oficial antes de escolher o seu.
- Team e Enterprise: antes de enviar um link para fora, confirme com a organização como funciona o controle de compartilhamento externo; não presuma que o destinatário terá acesso.
- Velocidade até o limite: ao planejar o uso, considere o modelo escolhido, o tamanho das conversas e o tamanho dos arquivos, e confira os limites na página oficial antes de encadear muitos pedidos de revisão numa cena 3D.
- Preços e condições podem mudar e podem não incluir impostos aplicáveis; use a página oficial como referência no dia em que for decidir a contratação.

Fonte: <https://claude.com/>

## Interface que resolve: objetivo, contador e destino

A diferença entre as duas cenas é atribuída ao bloco de prompt, não a um contador de progresso. Ainda assim, num protótipo de entregas, um contador de progresso responde à pergunta que o jogador sempre tem: quantas missões faltam. É uma sugestão de design, não uma mecânica comprovada na cena divulgada, e o teste que a valida é seu: verifique se o contador realmente muda quando a entrega é válida.

A segunda peça é o destino com distância na tela. Um alvo com nome, a distância até ele e a atualização conforme o jogador se move transformam paisagem em direção. A cena deixa de ser cenário bonito e passa a orientar uma ação, que é exatamente o que faltava em muitas demos: o usuário saber o que fazer agora.

A terceira é onde escrever tudo isso. No pedido, o objetivo e o progresso pertencem à descrição da missão, não só do cenário. Se você pede "uma vila alpina nevada com chalés e neve caindo", recebe uma vila. Se você pede "uma missão de entregas com objetivo na tela, contador atualizado a cada entrega válida e um destino com nome e distância que acompanha o movimento", recebe algo com o que jogar. A linha extra funciona menos como truque de renderização e mais como uma cobrança explícita de experiência.

## Como funciona na prática

Imagine que você precisa apresentar a experiência de um app de entregas locais. Hoje isso vive em dez slides: a jornada, o estado de progresso, a tela de sucesso. Você pede ao Claude uma cena 3D de protótipo e descreve a missão antes do cenário: o motorista precisa entregar os presentes de uma rota natalina, o objetivo aparece escrito na tela, um contador no canto mostra quantas entregas ainda faltam e o destino tem nome e distância atualizada conforme o carro avança.

Na cena mais simples, falta acabamento: a iluminação é chapada, os materiais parecem de bloco, o cenário é pobre. Aí entra a decisão: você adiciona o pedido de melhoria de visual, trocando iteração por beleza.

Depois do visual resolvido, vem o que a comparação não mostra e a apostila exige: o teste. Você faz uma entrega válida e confere se o contador muda. Anda pela estrada e confere se a distância acompanha. Tenta atravessar um chalé e vê se a colisão segura. Termina a última entrega e verifica se existe um fim declarado e um botão de reinício. Só depois de rodar isso é que a cena deixa de ser imagem e vira o objeto do seu próximo debate com o time.

## Prompt pronto para o seu protótipo

O bloco abaixo é o exemplo autoral do canal para pedir a experiência, e não a reprodução da linha citada no post. Ele cobre as quatro peças que costumam faltar em demo bonita: objetivo, controles, progresso atrelado a ação válida e estados de vitória e reinício, com a instrução final de revisar o acabamento e testar as interações.

Use-o dentro do seu pedido concreto, depois de descrever o cenário. Se quiser mais acabamento visual, some um pedido explícito de revisão do acabamento, consciente de que ele mexe na aparência, não na lógica.

## Teste a mecânica antes de mostrar

![Checklist do roteiro de ação: gerar, executar, revisar, verificar e compartilhar.](figuras/10-teste-a-mecanica-antes-de-mostrar.png)

_Checklist do roteiro de ação: gerar, executar, revisar, verificar e compartilhar._

Uma demonstração visual não substitui o teste executado. Dois sinais de interface, um contador parado na tela e uma legenda de destino fixa, não provam o protótipo inteiro. Rode o artefato no seu ambiente, com os itens abaixo, e trate cada resposta como requisito para a próxima etapa.

O checklist vem do roteiro de ação que a própria documentação apoia: gerar, executar, revisar o código, verificar os estados da interação e só então compartilhar com pessoas autorizadas.

1. Abra o artefato no navegador e jogue uma entrega válida. Resultado esperado: o contador muda de valor imediatamente, e só muda em ação válida, se ele avança em clique aleatório, a lógica está errada.
2. Ande pela cena e observe a distância do destino. Resultado esperado: o número diminui conforme você se aproxima e para de fazer sentido se o destino não foi alcançado; se a distância fica travada, ela é texto decorativo, não estado de jogo.
3. Teste todos os controles declarados no pedido. Resultado esperado: cada tecla ou gesto responde, sem comando morto e sem input que empilha aceleração.
4. Tente atravessar objetos, parede, chalé, boneco de neve. Resultado esperado: a colisão bloqueia o movimento; atravessar geometria é o sinal mais comum de física não implementada.
5. Conclua todas as entregas. Resultado esperado: existe um estado de vitória declaro na tela, com a missão encerrada, e não um contador que chega ao fim e segue mudo.
6. Observe o contador da missão na tela.
7. Abra o console do navegador e percorra a cena inteira.
8. Observe o desempenho em movimento contínuo.

Fonte: <https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them>

## Cuidados com artefatos de terceiros

Trate artefatos de terceiros como conteúdo não verificado: um artefato público criado por outra pessoa executa o código de quem o criou. Quando você abre o link de um Artifact de terceiro, não está apenas olhando uma página, está rodando um programa escrito por outra pessoa no seu navegador.

Há também um vetor menos óbvio em ambiente corporativo: não presuma privacidade no que você digita dentro de um artefato público de terceiros. Um campo de texto ali dentro não é um chat privado seu com o Claude.

Regra prática: não insira dados sensíveis em artefatos que você não controla e não use artefatos não confiáveis. Ao compartilhar o seu, confirme antes as regras de compartilhamento do seu plano e, em organização, o controle de compartilhamento externo.

Sobre o que é fato nesta história: o modelo mantém o visual simples sem pedido extra, e a linha extra do pesquisador é o que leva de uma cena à outra.

Fonte: <https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them>

## Linha do tempo

![Registro do relato: duas cenas 3D no Claude e o complemento de um pesquisador.](figuras/12-linha-do-tempo.png)

_Registro do relato: duas cenas 3D no Claude e o complemento de um pesquisador._

- (https://arstechnica.com/ai/2025/06/anthropic-summons-the-spirit-of-flash-games-for-the-ai-age/)
- Na sequência, o post mostra duas cenas 3D no Claude, e o bloco de qualidade acrescentado ao pedido é o que leva de uma à outra.
- A recomendação é pedir acabamento explicitamente: um pesquisador da Anthropic acrescenta uma linha de qualidade aos próprios prompts 3D, e é assim que se passa de uma cena à outra.
- 26/12/2026 (data de coleta), o perfil @Voxyz_ai divulga a comparação de duas cenas 3D no Claude com o mesmo tema e atribui a diferença a um complemento no pedido usado por um pesquisador da Anthropic de nome não confirmado. É relato, sem teste de jogabilidade relatado.

Fonte: <https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6>

## Quem ganha e quem perde

Ganha quem precisa comunicar uma experiência antes de construí-la: produto, design, pré-venda, alinhamento com sócio ou cliente. Uma tela com objetivo visível, progresso no canto e destino com a distância encerra em um artefato o que normalmente exige um documento, um mock e uma reunião de explicação. O primeiro debate acontece sobre algo concreto, e não sobre slides.

Ganha também quem trabalha em iteração curta e tem plano com folga de uso: pedir a cena, testar o checklist, apontar o que quebrou e pedir de novo custa minutos, não dias. Quem tem ambiente suportado para rodar o artefato e lê o código gerado leva vantagem adicional, porque encontra o defeito antes do cliente.

Perde quem trata a comparação como garantia de resultado: a linha extra não está integralmente acessível, não foi testada sob condições controladas e não é o que você vai colar. Perde também quem pede só reforço de visual esperando mecânica pronta, recebe uma paisagem bonita e um contador que não muda.

Perde ainda, do lado do custo, quem precisa de muitas iterações rápidas: sem medir o impacto do pedido de acabamento no uso e no tempo de resposta, você pode perder o ganho ao refazer a cena dez vezes. E quem depende de compartilhar a demo deve confirmar antes as regras do seu plano ou da sua organização, para não descobrir tarde demais que o destinatário não tem acesso.

## O que ainda não se sabe

- Causalidade: Não há teste controlado que compare as duas cenas no mesmo modelo, ambiente e semente. Atribuir a diferença de acabamento a uma linha específica é interpretação do relato, não resultado medido.
- A instrução completa: O texto divulgado chega truncado, então não existe versão autorizada para copiar. Qualquer transcrição da frase inteira é reconstrução.
- As imagens originais: As inscrições lidas nas capturas não foram conferidas na captura original, por isso não sustentam afirmação de que o contador mudou durante o jogo nem de que a distância acompanhou o movimento.
- Jogabilidade: O post não traz teste de jogabilidade. Nenhuma das duas cenas foi avaliada por controle, colisão, conclusão de missão, reinício, erros ou desempenho.
- Reprodutibilidade: Não há registro de quantas tentativas foram necessárias, qual modelo exato gerou cada cena, nem se o mesmo pedido produz o mesmo resultado em outra conversa.
- Disponibilidade futura: limites de uso e regras de compartilhamento dos planos podem mudar; confira a página oficial no dia da decisão.
- Escopo do relato: a comparação divulgada por @Voxyz_ai é visual, entre duas cenas 3D do mesmo tema, e não mede efeito em mecânica de jogo.

## O que você pode fazer hoje

O roteiro de execução é curto e fecha em uma sessão de trabalho. Ele parte do pressuposto de que você tem uma conta em qualquer plano com Artifacts e um navegador para abrir o resultado.

1. Escolha uma etapa do seu produto que hoje vive em slides, onboarding, fluxo de compra, uma rota de entrega. Resultado esperado: uma frase que diga o que a pessoa deve conseguir fazer nela.
2. Abra o Claude e escreva o pedido começando pela experiência, não pelo cenário: objetivo na tela, controles claros, progresso atualizado após ações válidas, estados de vitória e reinício. Use o prompt do canal abaixo como base. Resultado esperado: um Artifact de cena 3D com as quatro peças presentes, não só um ambiente navegável.
3. Se quiser mais acabamento, acrescente um pedido explícito de qualidade visual, como o bloco citado no post. Resultado esperado: visual mais caprichado, à semelhança da segunda cena da comparação; meça o impacto no uso e no tempo de resposta.
4. Rode o artefato no seu ambiente e leia o código que ele escreveu. Resultado esperado: você identifica onde o estado da missão é guardado e onde o contador é atualizado, se esses dois pontos não existem no código, a mecânica não foi feita.
5. Execute o checklist completo: Contador em ação válida, distância acompanhando o passo, controles respondendo, colisões segurando, vitória declarada, reinício funcionando, console limpo e desempenho aceitável. Resultado esperado: uma lista de defeitos objetivos para o próximo pedido de correção.
6. Peça a correção item por item, no mesmo artefato. Resultado esperado: cada defeito listado vira uma alteração verificável, em vez de uma refação que quebra o que já funcionava.
7. Só então compartilhe, com pessoas autorizadas, depois de confirmar as regras de compartilhamento do seu plano e, em organização, o controle de compartilhamento externo. Resultado esperado: o destinatário abre e joga, sem descobrir que não tem acesso.
8. Faça as pessoas jogarem e anote onde ficam perdidas. Resultado esperado: uma lista de pontos de confusão que vira pauta do debate, agora sobre uma experiência concreta, e não sobre slides.

Fonte: <https://claude.com/features/artifacts>

## Glossário

- Artifact: O artefato interativo que o Claude cria e hospeda no aplicativo, aberto no navegador ao lado da conversa, página, ferramenta, cena 3D ou jogo. Fica privado até você compartilhar.
- Cena 3D: Ambiente com volume, câmera e iluminação gerado como artefato, que o jogador percorre com controles de teclado ou mouse.
- Prompt: O texto que você envia ao modelo para obter um resultado. Aqui, o pedido que descreve cenário, missão e regras da cena.
- Tokens de saída: A quantidade de conteúdo que o modelo gera em uma resposta, unidade que compõe o consumo do plano. Mais acabamento visual significa mais tokens de saída.
- Reforço de visual: Instrução extra que pede acabamento gráfico melhor. Age sobre aparência, não sobre a lógica do jogo.
- Mecânica: O conjunto de regras que faz o protótipo funcionar, pontuação, progresso, colisões, condição de vitória e reinício.
- Ação válida: Um movimento do jogador que o jogo reconhece como cumprimento de uma regra (uma entrega feita, por exemplo), e que deve atualizar o progresso.
- Baixa poligonagem: Estilo 3D construído com poucas faces, formas simples e pouco detalhe, comum em protótipos rápidos.
- Beta: Recurso liberado antes da versão final, com disponibilidade e limites sujeitos a mudança.
- Compartilhamento por link: Tornar o artefato acessível a quem recebe o endereço; em Team e Enterprise depende do controle de compartilhamento externo da organização.
- Conteúdo não verificado: Artefato publicado por terceiro que executa o código de quem o criou, sem revisão pela Anthropic.
- Interface clicável vs. Experiência jogável: interface clicável reage ao toque; experiência jogável tem objetivo, estado, progresso e fim. A primeira não prova a segunda.

## Para onde ir depois

- Leia a página de Artifacts para ver o que o recurso cria, edita e compartilha, e quais são as regras de privacidade e link por plano: https://claude.com/features/artifacts
- Passe pela central de ajuda de Artifacts, que trata de disponibilidade por plano e do aviso sobre artefatos públicos de terceiros: https://support.claude.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them
- Abra a seção "Ask for more polished visual work" no guia de prompts do Claude Opus 5.6 e copie a recomendação exata antes do seu próximo pedido de cena: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
- Leia o post de @Voxyz_ai com a comparação das duas cenas 3D e a sugestão de colar um complemento de qualidade em pedidos de jogo no Claude; só o começo do texto foi coletado.
- Se o seu objetivo é uma cena 3D interativa, o caminho sugerido no post é pedir o jogo ao Claude e colar o bloco de qualidade abaixo do pedido; o texto completo do bloco não foi coletado.
- Para calibrar preço e limites no dia da decisão, consulte o site oficial: https://claude.com/
- Pratique em duas rodadas, como exercício seu: na primeira, gere a cena sem o bloco de qualidade e salve o resultado; na segunda, acrescente o bloco e compare acabamento, uso e tempo de resposta. Anote a diferença, é ela que vira critério no seu próximo projeto.
- Monte seu próprio checklist de testes.

## Além do vídeo

- A frase de abertura do post, em inglês: "Next time you ask Claude for a game, paste this under your request. An Anthropic researcher adds it"; o restante do post não foi entregue pelo X, por isso não virou instrução copiável.
- O inventário visual da primeira cena inclui: estilo de baixa poligonagem, carro de formas quadradas em vermelho e rosa, caixas de presente embrulhadas no bagageiro, fileira de luzes coloridas no beiral do chalé de madeira escura à esquerda, árvore de Natal com estrela, boneco de neve com cartola e cachecol, igreja com torre de relógio sem números legíveis, estrada cinza-azulada, casas e pinheiros nas encostas, poste de luz, neve caindo e os textos "3 of 7 delivered", "Chalet Murmel, 60 m" e "Haus Alpenblick. The lights are on."
- O inventário visual da segunda cena inclui: carro vermelho de estilo antigo, neve sobre a tampa traseira, três presentes no bagageiro, placa "NO 2412", chalés com varanda e base de pedra, guirlandas de luzes cruzando a rua, igreja clara com torre alta iluminada, árvore de Natal, boneco de neve pequeno, montes altos de neve nas laterais, montanhas ao fundo e lua no céu.
- Nenhuma das duas imagens traz tabela ou gráfico; a comparação é visual.
- A observação de que a coleta registrou o autor @Voxyz_ai, a data de coleta 26/12/2026, o começo do post e uma imagem; o X não entregou o restante da publicação.
- A disponibilidade dos aplicativos do Claude por tipo de plano não foi confirmada; confira a página oficial antes de assumir quais recursos o seu plano inclui.
