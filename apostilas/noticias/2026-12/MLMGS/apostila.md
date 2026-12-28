# Firefox 150 corrige 271 vulnerabilidades com ajuda do Claude Mythos

_2026-12-28 · noticia_

A Mozilla publicou no blog do Firefox como chegou às 271 correções de vulnerabilidades que entraram no Firefox 150: uma versão antecipada do Claude Mythos Preview, da Anthropic, leu o código do navegador e apontou falhas que a equipe ainda não tinha visto. Esta apostila desmonta o anúncio peça por peça, o que era o jogo de segurança antes, como funciona a defesa em camadas, o que o fuzzing não alcança e por que a leitura de código por máquina muda a conta de quem mantém software. Você vai entender o que cada número significa e até onde ele vai, e vai sair sabendo escolher um material parado ou um módulo sem revisão inteira, pedir a um modelo de IA que procure problema nele em vez de resumir, e transformar a resposta em fila de decisões suas. Serve para quem cuida de produto digital, mantém código ou precisa decidir sobre risco sem ser especialista em segurança.

## Como usar esta lista

O anúncio da Mozilla sobre o Firefox 150 parece um número só: 271 vulnerabilidades corrigidas com ajuda de um modelo de IA. Por trás desse número existe uma cadeia de raciocínio sobre como a segurança de software funcionava até aqui e o que muda quando encontrar falha deixa de ser caro. Esta lista percorre a cadeia, um item por vez. Cada item tem um nome que vem direto do anúncio e dos slides do caso, explica o que é, por que existe e o que fazer com aquilo.

O fio comum a todos os itens é um deslocamento de custo. Durante décadas, o trabalho lento e caro era encontrar a falha: o atacante precisava de uma só, e o defensor tinha de cobrir tudo com gente escassa e ferramenta limitada. A leitura de código por modelos de IA ataca exatamente esse ponto. A Mozilla descreve o efeito disso no Firefox e afirma que, pela primeira vez, quem defende tem chance de ganhar.

Esta lista é para quem cuida de produto digital, mantém código, responde por risco ou precisa decidir sobre segurança sem ser pesquisador da área. Não exige ter visto o vídeo nem conhecimento prévio de navegador: os termos técnicos aparecem definidos no glossário, no fim. Leia "Por onde começar" se quiser pôr a mão na massa agora; leia na ordem se quiser entender o caso inteiro antes de agir.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Por onde começar

O gesto que a Mozilla descreve no Firefox cabe em qualquer mesa de trabalho: trocar o pedido que se faz a um modelo de IA, de resumir para procurar problema. Os passos abaixo são a versão individual do que a equipe de segurança do Firefox fez em escala.

1. Pegue o documento grande que está parado há meses na sua mesa, contrato, manual, proposta ou planilha, e abra em uma janela só. Resultado esperado: você tem um objeto único e real para trabalhar, em vez de uma intenção adiada.
2. Se você mexe com código, escolha um módulo que ninguém revisou inteiro, e não o sistema todo. Resultado esperado: um recorte delimitado, do tamanho de uma sessão de trabalho, que você consegue conferir depois item por item.
3. Peça a um modelo de IA que procure problema naquele material, em vez de resumir o conteúdo. Resultado esperado: a resposta vem como lista de pontos que exigem decisão sua, ambiguidades, casos não cobertos, hipóteses que ninguém confirmou.
4. Percorra a lista decidindo um por um, começando pelo que tem consequência maior para você. Resultado esperado: uma fila com critério seu, construída a partir do que a máquina trouxe, e não a partir do resumo do texto.
5. Anote o que o modelo apontou e você descartou, com o motivo. Resultado esperado: você passa a ter registro da sua decisão, que é justamente o que falta quando alguém perguntar meses depois por que aquilo foi deixado de lado.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## O que a Mozilla anunciou

No post "How AI helped Firefox fix 271 vulnerabilities", do blog do Firefox, a Mozilla conta que a versão 150 do navegador inclui correções para 271 vulnerabilidades identificadas durante uma avaliação inicial feita com uma versão antecipada do Claude Mythos Preview. A avaliação faz parte do trabalho da empresa contra falhas de dia zero, em colaboração com a Anthropic, a empresa que treina o modelo.

A colaboração não começou ali. A Mozilla escreveu antes sobre a varredura do Firefox com o Opus 4.6, outro modelo da Anthropic, que levou a correções para 22 bugs sensíveis a segurança no Firefox 148. Desde fevereiro, segundo a própria empresa, a equipe do Firefox trabalha de forma contínua com modelos de fronteira, os modelos de IA mais capazes disponíveis, para achar e corrigir vulnerabilidades latentes no navegador.

O ponto que o anúncio deixa claro é o escopo. As 271 correções saíram de uma avaliação inicial, com uma versão antecipada do modelo, e a Mozilla afirma que o trabalho não terminou. O anúncio também não detalha se o processo foi igual nas duas varreduras, então a diferença não pode ser atribuída só ao modelo. Quem usa esse número para comparar com o próprio trabalho precisa lembrar das duas condições, versão antecipada e avaliação que segue em andamento.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Do Opus 4.6 ao Mythos Preview

![Varreduras do Firefox: 22 correções com o Opus 4.6 e 271 com o Mythos Preview.](figuras/04-do-opus-4-6-ao-mythos-preview.png)

_Varreduras do Firefox: 22 correções com o Opus 4.6 e 271 com o Mythos Preview._

A comparação mais informativa do anúncio é interna: o mesmo navegador, em colaboração com a Anthropic, com modelos diferentes. Na primeira passada, com o Opus 4.6, saíram 22 correções de bugs sensíveis a segurança, incluídas no Firefox 148. Na segunda, aplicada sobre o Firefox com uma versão antecipada do Claude Mythos Preview, o resultado virou 271 correções, incluídas no Firefox 150.

Isso importa porque enfraquece a explicação mais confortável, "eles têm um processo de segurança melhor que o seu". O que mudou de forma certa foi o modelo; o anúncio não detalha o processo de cada varredura, então a diferença não se atribui só a ele. Para quem acompanha modelos de fronteira, o caso Firefox é um exemplo raro de duas medidas no mesmo navegador, em vez de um número solto.

A varredura foi feita pela Mozilla junto com a Anthropic, a empresa por trás dos dois modelos. Essa parceria explica o acesso antecipado a uma versão ainda não geral do Mythos Preview. Também é o motivo pelo qual se deve tratar o resultado como relato de quem participou do trabalho, e não como medição independente de mercado.

- Opus 4.6: 22 correções de bugs sensíveis a segurança, destino Firefox 148.
- Versão antecipada do Claude Mythos Preview: 271 correções de vulnerabilidades, destino Firefox 150.
- Em comum: o Firefox e a colaboração com a Anthropic. Mudou o modelo; o resto o anúncio não detalha.
- Como acompanhar de perto: A sequência de versões do Firefox é onde as correções aparecem, então a nota de segurança da versão é o registro objetivo do que entrou.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Os números do anúncio

Um número de segurança só diz alguma coisa com três etiquetas grudadas nele: o que foi contado, em qual versão e em que condição. Abaixo, cada cifra do anúncio da Mozilla com as etiquetas e o limite do que se pode concluir dela.

- 271: quantidade de vulnerabilidades cujas correções entraram no Firefox 150, identificadas na avaliação inicial com uma versão antecipada do Claude Mythos Preview. A cifra conta achados que viraram correção; ela não informa gravidade, nem componente afetado, nem quantos já eram conhecidos antes.
- 22: correções de bugs sensíveis a segurança resultantes de uma varredura anterior, feita com o Opus 4.6, incluídas no Firefox 148. É o marco de comparação interna: o mesmo navegador, com outro modelo, nesse resultado.
- Firefox 148 e Firefox 150: As duas versões que a Mozilla cita como destino das correções, respectivamente da primeira e da segunda varredura. O número vem da avaliação inicial com o Mythos Preview; a versão indica só onde as correções saíram.
- Fevereiro: Mês em que, segundo a Mozilla, a equipe do Firefox começou o trabalho contínuo com modelos de fronteira para achar e corrigir vulnerabilidades latentes. Marca a duração do esforço, não um resultado.
- 2025: o ano de referência que a Mozilla usa para dizer que, num alvo já endurecido como o Firefox, uma única falha dessas seria alerta máximo. A cifra histórica existe para contrapor o antes e o depois do custo de descoberta.
- Opus 4.6 e Claude Mythos Preview: Os dois modelos da Anthropic nomeados no anúncio. O segundo aparece explicitamente como versão antecipada, o que significa que o resultado descrito não representa o modelo como ele chega ao público geral.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## O jogo era do atacante

A Mozilla descreve o setor de segurança como décadas de empate. Fornecedores de software exposto à internet, caso do Firefox, levam segurança muito a sério e têm gente pensando nisso todo dia, e mesmo assim a indústria sempre aceitou em silêncio que levar exploits a zero era meta irrealista. O objetivo realista era outro: tornar o exploit caro o bastante para que só atores com orçamento na prática ilimitado conseguissem bancar.

A lógica econômica vem junto. Um exploit caro de produzir não serve para uso casual: queimar um ativo assim desincentiva quem tem orçamento grande a gastar com alvos pequenos. A defesa, nessa configuração, funciona menos como muralha e mais como elevação de preço. O ataque continua possível; ele só deixa de ser barato.

O motivo de fundo é a assimetria. A Mozilla chama o estado atual de dominância ofensiva: a superfície de ataque não é infinita, mas é grande o suficiente para ser difícil de defender por completo com as ferramentas disponíveis. Isso dá vantagem estrutural a quem ataca, porque o atacante precisa achar uma fresta na armadura. Quem defende tem de lidar com todas as portas ao mesmo tempo, e essa é outra conta.

Para quem mantém produto digital, a leitura prática é esta: enquanto a escassez estava na descoberta, dá para dormir razoavelmente tranquilo sabendo que o esforço inimigo era caro. O que o caso Firefox descreve é o momento em que a escassez deixa de estar ali.

- Meta antiga declarada no anúncio: Não zerar falhas, e sim encarecê-las a ponto de restringi-las a atores com orçamento ilimitado.
- Assimetria: Um ponto de entrada basta para o ataque; a defesa precisa cobrir toda a superfície exposta.
- Efeito esperado de encarecer: Desincentivo ao uso casual de exploits caros.
- O que o anúncio declara estar mudando: O custo de descobrir falha, não o número de portas a fechar.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Um site, uma caixa isolada

Como nenhuma camada é à prova de balas, a resposta da indústria foi empilhar proteções uma sobre a outra, o que a Mozilla chama de defesa em camadas. No Firefox, o exemplo mais visível é o isolamento: cada site que você abre roda num processo separado, uma caixa isolada do resto do navegador, com direitos menores que os do programa inteiro. Se um golpe funcionar dentro daquela caixa, ele não alcança a sua máquina.

O ataque responde somando falhas. A Mozilla descreve o padrão: quem ataca combina uma vulnerabilidade no código de renderização, a parte que desenha a página, com outra na própria caixa de isolamento, para escapar dela e cair num contexto com mais privilégios. Uma falha sozinha fica presa; duas encadeadas viram escape de sandbox. Por isso a defesa em camadas reduz probabilidade e aumenta custo, mas não corta o problema.

A engenharia de linguagem entra como outra camada. A Mozilla diz que liderou a indústria em construir e adotar o Rust, linguagem que barra classes de vulnerabilidades muito comuns, as que vêm de memória mal gerenciada, como escrever fora do espaço reservado ou usar dado já liberado. A empresa também é explícita sobre o limite: o Rust mitiga certas classes, não todas, e não dá para parar tudo e reescrever décadas de C++, a linguagem que ainda sustenta boa parte do código do navegador.

O quadro completo é a razão de ser do empate descrito no item anterior. Camadas boas, linguagem segura em partes novas, décadas de código antigo em partes críticas, e um atacante que só precisa de um encadeamento. A proteção estrutural funciona; ela simplesmente não elimina a superfície.

- Caixa de isolamento por site: Cada site roda num processo separado, com privilégios menores que os do navegador inteiro.
- Encadeamento descrito no anúncio: Falha no código de renderização mais falha na caixa resulta em fuga para contexto privilegiado.
- Rust como camada: Barra classes comuns de falha de memória, segundo a Mozilla, sem cobrir todas as classes.
- C++ como herança: Décadas de código antigo continuam no navegador, e reescrever tudo não é opção viável para a empresa.
- Nenhuma camada é infalível: A defesa em camadas empilha probabilidades, não garante bloqueio.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## O fuzzing tem teto

Além da engenharia vem o teste automático. A Mozilla mantém um time interno de red team, cuja função é atacar o próprio Firefox para descobrir onde ele fura, com a missão de ficar na fronteira das técnicas de análise automatizada. Até recentemente, essas técnicas eram sobretudo de análise dinâmica, e o exemplo central é o fuzzing: bombardear o programa com entradas geradas aleatoriamente, muitas vezes inválidas ou malformadas, até ele tropeçar. O tombo mostra onde doeu, e o ponto do tombo vira pista de vulnerabilidade.

O fuzzing é muito produtivo na prática, e tem um teto estrutural. Algumas partes do código são mais difíceis de atingir que outras, porque exigem combinações específicas de entrada, estado interno ou sequência de eventos —, então a cobertura fica desigual. O programa pode ser atacado por milhões de variantes e nunca executar determinado trecho, e um defeito ali dentro permanece invisível exatamente pelo mesmo motivo que o teste não o alcança.

Até poucos meses antes do anúncio, quem fechava esse buraco era o pesquisador de segurança de elite, fazendo o que a máquina não fazia: lendo o código-fonte e raciocinando sobre ele. Segundo a Mozilla, os modelos de IA agora se destacam nisso. Um humano que entende o desenho de um módulo consegue imaginar a combinação de entrada que o gerador aleatório dificilmente vai sortear. É eficaz, e o anúncio não esconde o preço: consome tempo e depende de um grupo pequeno de pessoas muito boas, que é o recurso mais escasso da área.

Guarde essa definição de recurso escasso, porque o próximo item é sobre ela. Toda a arquitetura de segurança moderna, camadas, fuzzing, red team, pressupõe que leitura humana de código é lenta e cara. Quando esse pressuposto cai, cai junto a assimetria que sustentava a vantagem do atacante.

- Fuzzing é análise dinâmica: O programa roda e recebe entradas variadas, em vez de ser lido.
- Cobertura desigual é o limite conhecido: Código difícil de atingir continua sem teste, não por falha de execução e sim por falta de alcance.
- O que o fuzzing não substitui: Raciocínio sobre o que o código pretende fazer e onde a pretensão quebra.
- Pesquisa humana de código: Eficaz, lenta e concentrada em pouquíssima gente.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Ler código ficou barato

A virada descrita no anúncio está numa frase: poucos meses antes do texto, publicado no lançamento do Firefox 150, os computadores eram completamente incapazes de fazer esse trabalho de raciocínio sobre código-fonte, e agora se saem muito bem nele. A Mozilla diz ter muitos anos de experiência dissecando o trabalho dos melhores pesquisadores de segurança do mundo, e afirma que o Mythos Preview é igualmente capaz. A empresa acrescenta que, até agora, não encontrou categoria nem complexidade de vulnerabilidade que humanos consigam achar e que o modelo não consiga.

Isso é diferente de automatizar teste. Um fuzz não precisa entender nada do programa; ele executa e observa. Um modelo que lê o código entra no território que era humano: seguir a intenção de uma função, imaginar um caminho de execução improvável, desconfiar de uma suposição que o autor do código fez e nunca escreveu. O gargalo que a indústria tratava como natural, falta de gente boa e de tempo, é o ponto que deixa de existir.

É preciso ler com atenção o que é afirmação da Mozilla e o que é fato medido por terceiros. "Igualmente capaz" e "nenhuma categoria que o humano ache e o modelo perca" são avaliações da própria empresa, feitas num trabalho conduzido junto com a Anthropic. São uma posição forte e bem documentada no anúncio, não um resultado auditado de fora. Para o seu uso, a consequência prática vale independentemente disso: o custo de pedir uma leitura de código a um modelo já é baixo o bastante para virar rotina.

Por isso o item faz sentido fora da segurança. Se ler código grande e procurar problema nele deixou de ser trabalho caro, o mesmo movimento vale para documentos longos, manuais contratuais, propostas e planilhas acumuladas. A máquina devolve uma lista do que exige julgamento humano, que é sempre a parte que faltava e nunca a que sobrava.

- Antes: O gargalo era humano, tempo de leitura e escassez de pesquisador capaz.
- Agora, segundo a Mozilla: Leitura de código com raciocínio é tarefa que máquina executa bem.
- Afirmação da empresa: O Mythos Preview é tão capaz quanto os melhores pesquisadores whose work a equipe estuda há anos.
- Afirmação da empresa: Nenhuma categoria ou complexidade de vulnerabilidade encontrada por humanos e perdida pelo modelo, até o momento do anúncio.
- Cuidado de origem: As duas afirmações vêm de quem fez o trabalho, com a empresa que treina o modelo ao lado.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Brecha deixou de ser rara

O efeito administrativo é mais imediato que o efeito técnico. A Mozilla escreve que, num alvo já endurecido como o Firefox, uma única falha dessas teria sido alerta máximo em 2025, e que tantas de uma vez fazem qualquer equipe parar para perguntar se dá conta. A empresa descreve uma sensação de vertigem quando os achados começaram a tomar forma, e diz que muitas outras equipes de segurança estão sentindo o mesmo agora que essas capacidades chegam a mais defensores.

A resposta que a Mozilla conta ter dado é organizacional: repriorizar praticamente tudo para levar foco implacável e exclusivo ao fechamento da fila de correções. A empresa afirma que é possível tirar isso a limpo e que existe luz no fim do túnel, com elogio explícito à forma como o time enfrentou o desafio e a convicção de que outros times também vão conseguir. O trabalho não terminou, mas, no relato da empresa, foi virada a esquina.

Para quem mantém software, a mudança concreta está na planilha de backlog. Quando descobrir falha era caro, a fila de pendências de segurança crescia devagar e dava para tratá-la como rotina. Quando a descoberta fica barata, a fila cresce na velocidade da sua disposição de olhar, e a decisão deixa de ser "vamos procurar falhas?" para virar "o que a gente deixa de fazer para consertar o que encontramos?". É uma escolha de produto, não de segurança, e por isso precisa de alguém que responda por ela.

- Referência histórica do anúncio: Em 2025, uma única falha desse porte num alvo endurecido seria alerta máximo.
- Reação descrita: Repriorização quase total do trabalho da equipe para fechar a fila de correções.
- Posição da Mozilla: Defensores finalmente têm chance de vencer, de forma decisiva.
- Ressalva do próprio anúncio: O trabalho não está terminado e as 271 saíram de uma avaliação inicial.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## O que muda para quem mantém software

Imagine que você mantém um sistema interno usado todo dia pela sua empresa, com módulos que ninguém revisou por inteiro desde que foram escritos. No modelo antigo, a chance de aparecer uma falha nesses módulos dependia de alguém caro ter tempo para ler aquilo, e o seu risco real era proporcional a essa indisponibilidade. No modelo que a Mozilla descreve, a leitura acontece quando você quiser, e o resultado é uma lista de suspeitos que exige julgamento humano para ser priorizada. O trabalho seu deixou de ser procurar e passou a ser decidir.

No anúncio, a sequência de causa e efeito está explícita. Existe hoje uma distância entre falhas descobríveis por máquina e falhas descobríveis por humano, e essa distância favorece o atacante, que pode concentrar muitos meses de esforço humano caro para achar um único bug. Fechar essa distância corrói a vantagem de longo prazo de quem ataca, porque torna toda descoberta barata. O ponto decisivo: a máquina não inventou um tipo novo de buraco, ela leu o que já estava lá.

A virada de meta vem desse raciocínio. A Mozilla conta que antes achava irrealista zerar os exploits e buscava torná-los caros; agora diz que os defeitos são finitos e dá para encontrar todos. Em termos práticos para quem cuida de produto digital: se o seu concorrente e o seu atacante têm acesso à mesma capacidade de leitura, a sua única defesa durável é fechar o que já é conhecido mais rápido do que o mercado de exploits consegue monetizar.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## O código tem de ser legível

O anúncio traz uma nota de rodapé que é o alerta mais útil para quem constrói produto com IA. Existe o risco de repositórios de código começarem a ultrapassar a compreensão humana como consequência de mais IA no processo de desenvolvimento, escalando a complexidade dos defeitos junto, ou talvez mais rápido que, a capacidade de descobri-los. A Mozilla escreve que a compreensibilidade por humanos é propriedade essencial a manter, especialmente em software crítico, como navegadores e sistemas operacionais.

O mecanismo é simples de entender. A descoberta automática de falhas só adianta enquanto existe alguém capaz de julgar o achado: confirmar que é problema real, decidir a correção e verificar que a correção não criou outra porta. Se o código cresce além do que uma pessoa consegue acompanhar, cada achado vira caixa-preta e a fila de correções deixa de ser administrável. Você não perde para a IA que acha o bug; você perde porque não tem mais quem decida sobre ele.

Isso vale especialmente quando a escrita de código passa a vir de máquina em volume alto. Quanto mais código nasce de geração automática, maior o risco de o projeto inteiro passar do que um humano consegue entender, e é justamente nesse tipo de código que a legibilidade precisa ser cobrada, com nomes que explicam, módulos pequenos e comentários onde a intenção não é óbvia. Em navegador e sistema operacional a exigência é máxima, porque a consequência de um erro não cabe num único produto.

O recado para o seu trabalho: Tratar legibilidade como requisito, não como estilo. Um módulo ilegível não é só chato de manter, é um lugar onde a descoberta automatizada perde eficácia, porque a correção não tem quem revise.

- Requisito declarado no anúncio: Manter o código compreensível para humanos, sobretudo em software crítico.
- Risco descrito: Complexidade dos defeitos crescendo mais rápido que a capacidade de descoberta.
- Onde conferir antes de confiar: Se alguém da sua equipe consegue explicar o que um módulo faz sem abrir todos os arquivos.
- Custo escondido da geração automática em volume: fila de correções sem revisor humano disponível.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Falha indecifrável não apareceu

A pergunta que todo mundo faz diante desse resultado é a mesma: e se um modelo de IA achar um tipo de falha que nenhum ser humano consegue compreender? Nesse caso, a defesa perde o sentido, porque não existe correção que alguém possa escrever. A Mozilla diz explicitamente que não acredita nisso, e reforça com um dado do próprio trabalho: até o momento do anúncio, a empresa não viu nenhum bug que não pudesse ter sido encontrado por um pesquisador humano de elite.

O argumento é de arquitetura, não de otimismo. Software como o Firefox é projetado de forma modular justamente para que humanos consigam raciocinar sobre a sua correção. A Mozilla escreve que o sistema é complexo, mas não arbitrariamente complexo. Complexidade alta não significa espaço infinito de possibilidades: significa muitas partes bem definidas, com regras de combinação. Os defeitos, dentro desse desenho, são em número finito, e a empresa afirma estar entrando num mundo em que dá para encontrá-los todos.

Há uma hipótese concorrente no texto, e vale nomear como tal: comentadores preveem que modelos futuros vão desenterrar formas novas de vulnerabilidade, fora da compreensão atual. A Mozilla discorda. Não existe medição que resolva a discordância agora; o que existe é a experiência descrita no anúncio, com dois modelos e duas varreduras, sem nenhum achado que escape do entendimento humano. Quem planeja produto deve tratar a hipótese como risco a monitorar e a posição da Mozilla como aposta fundamentada de um participante do mercado.

O efeito prático para o leitor é de tranquilidade com prazo. Por enquanto, a IA que acha falhas acha falhas que uma pessoa também poderia achar, o que significa que uma pessoa pode corrigi-las. A janela em que a descoberta automatizada é vantagem pura para quem defende existe agora, e depende de você usar leitura de máquina antes que a arquitetura dos seus sistemas escape do que alguém consegue revisar.

- Fato declarado no anúncio: Nenhum bug encontrado que um pesquisador humano de elite não pudesse ter achado.
- Posição da Mozilla: Não espera falhas que defyam a compreensão humana, porque o projeto modular limita a complexidade.
- Hipótese citada e contestada: Modelos futuros achariam formas novas de vulnerabilidade, incompreensíveis hoje.
- Como distinguir na sua leitura: O que a Mozilla mediu no próprio trabalho é relato; a previsão sobre modelos futuros é opinião.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Cuidados

Antes de levar qualquer número desta apostila para uma reunião, vale separar o que é resultado medido, o que é afirmação da empresa e o que é projeção sobre o futuro. O caso Firefox é bem documentado pela Mozilla, e é também um trabalho feito em parceria com a dona do modelo.

- As 271 correções vêm de uma avaliação inicial, conduzida com uma versão antecipada do Claude Mythos Preview, e a própria Mozilla afirma que o trabalho não terminou. Não são um resultado estável nem um patamar de produção.
- "O modelo é tão capaz quanto os melhores pesquisadores" e "até agora, não encontramos categoria de vulnerabilidade achável por humanos que o modelo não ache" são avaliações da Mozilla, obtidas num trabalho feito junto com a Anthropic, que treina o modelo. Trate como posicionamento de participantes, não como medição independente.
- A comparação entre 22 e 271 é interna à Mozilla: mesmo time e mesmo alvo, com modelos diferentes; o anúncio não informa se o tipo de varredura foi equivalente. Esperar a mesma razão de crescimento no seu código exige conhecer o seu ponto de partida, cobertura de teste existente, linguagem e maturidade da revisão.
- Rust é camada, não solução: A Mozilla diz que a linguagem mitiga classes muito comuns de vulnerabilidade, não todas, e que continua havendo décadas de C++ no navegador que não dá para reescrever de uma vez.
- Defesa em camadas não é infalível: nenhuma camada é à prova de balas, e o padrão de ataque descrito no anúncio é justamente encadear falha de renderização com falha de sandbox.
- O Firefox 150 é o endereço objetivo das 271 correções: a Mozilla informa que elas estão incluídas nessa versão. Quem usa o navegador precisa estar na versão para ter as correções.
- Legibilidade é pré-requisito de segurança, não estética: com mais IA escrevendo código, cresce o risco de o projeto ultrapassar a compreensão humana, o que a Mozilla chama de propriedade essencial a manter em software crítico.
- Revisão humana continua no circuito: A lista de achados de um modelo é insumo de decisão. Quem decide o que é crítico, o que é falso positivo e o que fica na fila segue sendo pessoa com contexto do produto.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Glossário

- Vulnerabilidade: Ponto do software em que uma falha de projeto ou de implementação pode ser aproveitada para causar comportamento que o autor não quis.
- Bug sensível a segurança: Defeito comum que tem consequência de segurança, ou seja, abre caminho para alguém fazer o programa fazer algo além do que deveria.
- Zero-day: Falha que ninguém sabia corrigir, "dia zero" é o dia em que ela aparece, porque não houve tempo entre a descoberta e o uso.
- Modelo de fronteira: O modelo de IA mais capaz disponível no momento, no estado da arte. No caso do Firefox, são os modelos da Anthropic citados no anúncio.
- Claude Mythos Preview e Opus 4.6: Os dois modelos da Anthropic nomeados por Mozilla no trabalho de varredura do Firefox. O primeiro aparece no anúncio como versão antecipada.
- Explorar (exploit): O trecho de código ou a sequência de comandos que aproveita uma vulnerabilidade para produzir o efeito indevido.
- Superfície de ataque: O conjunto de tudo que uma pessoa de fora consegue alcançar e testar no software, portas de entrada, formatos aceitos, interfaces expostas.
- Defesa em camadas (defense-in-depth): Estratégia de empilhar proteções independentes, de modo que o atacante precise passar por todas, já que nenhuma é infalível sozinha.
- Sandbox (caixa de isolamento): Ambiente restrito onde um trecho do programa roda com menos direitos que o resto. No Firefox, cada site roda num processo isolado.
- Código de renderização: A parte do navegador que transforma página, estilos e imagens no que aparece na tela. É onde um conteúdo malicioso encontra o computador.
- Escape de sandbox: Encadear uma falha dentro da caixa isolada com outra que permita sair dela para um contexto de privilégios maiores.
- Fuzzing: Técnica de teste que bombardeia o programa com entradas geradas ao acaso, muitas vezes inválidas, esperando que uma delas provoque uma queda reveladora.
- Análise dinâmica: Inspeção do comportamento do programa enquanto ele roda, em oposição à leitura do código-fonte. O fuzzing é um exemplo.
- Cobertura: A fração do código que um teste consegue de fato executar. Cobertura desigual significa que existem trechos nunca testados.
- Red team: Time interno contratado para atacar o próprio produto, na cabeça de quem quer invadi-lo, a fim de achar os furos antes.
- Rust: Linguagem de programação que impede, por construção, erros de memória muito comuns. A Mozilla liderou sua adoção na indústria.
- C++: Linguagem de ampla utilização que sustenta boa parte dos softwares grandes, inclusive trechos históricos do navegador, e permite erros de memória que o Rust barra.
- Compreensibilidade humana: Propriedade de um código que uma pessoa consegue entender por inteiro, ler a intenção e julgar a consequência de uma mudança.
- Latente: Falha que já existe no código, mas ainda não foi descoberta nem usada por ninguém.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Para onde ir depois

O anúncio da Mozilla é o ponto de partida para tudo que esta lista descreve, e é a origem de cada número citado aqui. Depois dele, o caminho é de prática: uma rodada no seu material, uma rodada no seu código, e uma decisão registrada sobre o que a máquina devolveu.

- Leia o anúncio no blog do Firefox, "How AI helped Firefox fix 271 vulnerabilities": https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities
- Confira a nota de segurança da versão que você usa do Firefox, para ver as correções que já chegaram até você.
- Faça hoje a primeira rodada: Pegue o documento grande parado na sua mesa e peça a um modelo de IA que procure problema nele, em vez de resumir.
- Faça a rodada de código: Escolha um módulo que ninguém revisou por inteiro e peça a mesma coisa, lista de problemas, não resumo.
- Compare os dois resultados com o que o fuzzing e os testes atuais da sua equipe alcançam, para enxergar onde está a sua cobertura desigual.
- Estude o funcionamento do isolamento do navegador que você usa no trabalho do dia, entendendo o que a caixa separa e o que ela não separa.
- Antes de escalar IA na escrita de código, defina o critério de legibilidade que a sua equipe aceita, porque ele é o que mantém a fila de correções administrável.
- Nos próximos meses, siga acompanhando o que a Mozilla e a Anthropic publicam sobre a continuidade desse trabalho, já que as 271 correções saíram de uma avaliação inicial.

Fonte: <https://firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities>

## Além do vídeo

- A Mozilla descreve a lógica de desincentivo no anúncio: o custo de queimar um exploit caro afasta atores de orçamento grande do uso casual da falha, não só do uso intenso.
- No anúncio, a superfície de ataque aparece definida com precisão: não é infinita, mas é grande o bastante para ser difícil de defender por completo com as ferramentas de que se dispunha.
- A equipe de segurança é apresentada no texto como time de gente que acorda todo dia pensando em como manter usuários seguros, o retrato organizacional que a Mozilla usa antes de explicar a virada.
- O anúncio registra que a Mozilla tem experiência de muitos anos dissecando o trabalho dos melhores pesquisadores de segurança do mundo, o que é o parâmetro usado para dizer que o Mythos Preview é igualmente capaz.
- A expressão "não é arbitrariamente complexo" está no corpo do post, seguida de uma nota de rodapé em que a Mozilla desenvolve o alerta sobre repositórios ultrapassando a compreensão humana.
- Outros artigos de privacidade e segurança aparecem na mesma página do blog: "Defending the patch gap against automated attackers", "Keeping the web open and private in the bot era", "Strengthen your online security for free with Firefox" e "Firefox's free built-in VPN uncaps data limit through January 2027".
- A Mozilla usa a palavra vertigem para a reação inicial ao ver os achados tomando forma e diz que muitas equipes já sentem o mesmo conforme a capacidade chega a mais defensores.
