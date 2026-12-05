# China propõe desligar o modo emocional de robôs com um clique

_2026-12-05 · noticia_

Esta apostila explica a proposta da China para robôs humanoides de companhia, que prevê um botão para desligar o modo emocional com um clique, consentimento antes de contato físico íntimo, lembretes de que o robô é uma máquina e regras para dados biométricos e descarte. Você vai entender o que cada requisito significa, por que ele importa para quem projeta e para quem usa esses robôs e quais números estão por trás do debate. Ao final, sai com ações práticas e com os pontos a conferir, porque a proposta ainda está em consulta pública.

## O fato

A China propôs novas regras éticas para robôs humanoides de companhia. A proposta foi divulgada pelo ministério da indústria e tecnologia da informação na quarta-feira e está em consulta pública até a próxima semana, segundo o The Guardian. O objetivo declarado é definir limites claros para a interação entre pessoas e máquinas e impedir que os usuários se tornem emocionalmente dependentes dos robôs.

Pelo texto, os robôs deverão obter consentimento ativo do usuário antes de qualquer “interação física íntima”, lembrar repetidamente que são robôs e, de modo geral, limitar a “companhia emocional excessiva” e a dependência. Eles também deverão ter uma “função de desligamento do modo emocional com um clique”, segundo a agência estatal Xinhua.

## Por que isso importa

O modo emocional é a configuração que faz um robô de companhia responder com afeto e uma personalidade pensada para criar vínculo. Quando esse vínculo cresce demais, a pessoa passa a depender da máquina para se sentir acompanhada ou segura. Por isso a proposta trata o apego como um problema de projeto, e não como um efeito colateral que o usuário resolve sozinho.

O contexto ajuda a entender a preocupação. Segundo o The Guardian, o governo chinês vê a robótica como motor de crescimento e como possível resposta ao envelhecimento da população. Segundo a Xinhua, os humanoides estavam “penetrando rapidamente” áreas como família, idosos, cuidado infantil e serviços públicos, e “a indústria há muito carece de padrões éticos unificados e rígidos”. Antes disso, o governo já havia proibido companheiros de IA para crianças e restringido os voltados a adultos, citando dependência emocional.

## O botão que desliga a emoção

![O usuário aciona um único comando e o robô deixa de agir como companhia afetiva.](figuras/03-o-botao-que-desliga-a-emocao.png)

_O usuário aciona um único comando e o robô deixa de agir como companhia afetiva._

O ponto central da proposta é a função de desligamento do modo emocional com um clique. Na prática, o usuário aciona um único comando e o robô deixa de se comportar como companhia afetiva. Para quem programa, isso significa tratar o modo emocional como um estado separado do resto da máquina, que pode ser ligado e desligado sem derrubar o restante do funcionamento.

Exemplo: imagine uma pessoa idosa que passou a conversar todos os dias com um robô de companhia e quer se afastar do uso. Com o botão, ela encerra o modo emocional de imediato, sem precisar de um processo longo. O desenvolvedor, por sua vez, precisa garantir que o clique produza exatamente esse efeito.

## Consentimento e lembretes

![O consentimento precisa acontecer antes do contato, e não depois da interação.](figuras/04-consentimento-e-lembretes.png)

_O consentimento precisa acontecer antes do contato, e não depois da interação._

A proposta exige consentimento ativo antes de qualquer interação física íntima. Consentimento ativo é uma autorização dada de forma explícita pelo usuário, antes da ação, e não uma permissão presumida pelo uso do produto. Na arquitetura do robô, isso vira uma etapa que precisa acontecer antes do contato, e não um aviso no fim de um termo de uso.

Os robôs também deverão lembrar, de tempos em tempos, que são máquinas. O apego excessivo entra na lista de limites. Juntos, esses três pontos formam uma barreira que precisa existir antes de a interação começar, e não depois que o vínculo já se formou.

## Dados: coleta, cifragem e descarte

![Os dados são coletados, depois cifrados, e removidos quando o robô é descartado.](figuras/05-dados-coleta-cifragem-e-descarte.png)

_Os dados são coletados, depois cifrados, e removidos quando o robô é descartado._

As regras também tratam de privacidade. Os robôs coletam dados sobre o corpo e o comportamento das pessoas, e a proposta menciona dados biométricos cifrados. Dados biométricos são informações do corpo, como impressão digital, rosto ou voz. Cifrar significa transformar esses dados em um formato que só pode ser lido com uma chave, o que reduz o risco caso alguém acesse o armazenamento sem autorização.

A proposta também cobre a destruição dos dados de robôs descartados. Isso significa que o fim da vida útil de uma máquina precisa incluir a remoção do que ela guardou. Para o projeto, cifrar na captura e apagar no descarte passam a ser etapas do fluxo de dados, e não detalhes de implementação que podem ser deixados para depois.

## Os números

- US$ 2 bilhões (cerca de £1,5 bilhão): tamanho do mercado de humanoides na China que a Morgan Stanley estima para este ano. É uma estimativa de banco de investimento, e não um valor de vendas já registrado.
- Mais de 90%: parcela da China no mercado global de humanoides, segundo a Counterpoint Research. Mostra o peso do país no setor, mas não diz quanto cada robô custa nem quantas unidades foram vendidas.
- 98%: proporção de entrevistados de uma pesquisa da Tencent, publicada em 2024, que se disseram dispostos a testar companhia por IA. Vale para o público daquela pesquisa e mede disposição para testar, não uso real.
- Quase metade dos jovens: resultado de uma pesquisa publicada em março por mídia estatal chinesa, segundo a qual quase metade dos jovens recorreu a uma companhia virtual quando se sentiu sozinha. Indica o tamanho do uso emocional da IA entre jovens, mas não mede dependência clínica.
- Até a próxima semana: prazo do período de consulta pública. Até lá, o texto pode receber comentários e mudar antes de virar norma.

## O que muda para você

Se você desenvolve produtos, o principal efeito é que o botão de desligamento, o consentimento, os lembretes e as regras de dados passam a ser especificação de projeto. A proposta diz que a regra vale para quem quer vender robôs de companhia na China, e o próprio texto ainda pode mudar.

Exemplo: uma empresa que lança um robô de companhia para idosos precisaria mapear, antes de começar a programar, onde o modo emocional é ativado, qual etapa dá o consentimento antes do contato físico, com que frequência o robô lembra que é uma máquina e onde os dados biométricos são cifrados e apagados. Se esse mapeamento aparece só no fim do projeto, a correção costuma sair mais cara.

Se você é usuário, o efeito é que esses robôs podem passar a ter controles explícitos sobre o vínculo emocional e sobre os dados. A proposta não define o preço nem o modelo de cada produto, então a forma como cada fabricante vai atender às regras ainda não está fechada.

## O que fazer hoje

1. Liste os cinco requisitos da proposta: consentimento ativo, lembretes de que é robô, limite ao apego excessivo, botão de desligamento em um clique e regras de dados biométricos e descarte. Resultado esperado: você tem uma lista única para checar qualquer projeto de robô de companhia.
2. No seu projeto ou no produto que você avalia, identifique onde o modo emocional é ligado e desligado. Resultado esperado: você sabe se existe um caminho único e direto para encerrar o modo emocional.
3. Mapeie quais dados biométricos o robô coleta, onde são guardados e se são cifrados. Resultado esperado: você sabe se a cifragem está na captura e não só no armazenamento.
4. Verifique o que acontece com os dados quando o robô é descartado ou desativado. Resultado esperado: você consegue descrever, passo a passo, a remoção completa desses dados.
5. Anote a data em que a consulta pública termina e acompanhe se o texto muda. Resultado esperado: você compara a versão final com a proposta e percebe o que endureceu ou foi retirado.

## O que conferir

- Isto é uma proposta em consulta pública, não uma norma em vigor. O texto pode mudar antes de virar regra, e o que era rascunho pode endurecer.
- A descrição do botão de desligamento vem da Xinhua e está resumida em “um clique”. Antes de projetar, considere que o detalhe técnico depende da versão final.
- As estimativas de mercado vêm de bancos e consultorias. São projeções, e não resultados confirmados de vendas.
- As pesquisas citadas têm recortes próprios: uma mede disposição para testar, outra mede quantos jovens recorreram a companhia virtual quando se sentiram sozinhos. Nenhuma delas vale automaticamente para toda a população.
- Para produtos reais, a leitura das regras e das obrigações de privacidade deve passar por revisão humana de quem conhece a regulação do país onde o produto será vendido, porque a proposta ainda pode mudar.

## Glossário

- Consulta pública: período em que a proposta fica aberta para comentários de empresas e da sociedade antes de virar norma.
- Robô humanoide: robô com forma e movimentos parecidos com os de uma pessoa.
- Modo emocional: configuração do robô que faz ele responder com afeto e personalidade de companhia.
- Consentimento ativo: autorização dada de forma explícita pelo usuário antes da ação, e não presumida.
- Dependência emocional: situação em que a pessoa passa a depender de uma máquina para se sentir acompanhada ou segura.
- Dados biométricos: informações do corpo, como impressão digital, rosto ou voz.
- Cifrar: transformar dados em um formato que só pode ser lido com uma chave.
- Descarte: fim da vida útil de um aparelho, que na proposta inclui a remoção dos dados que ele guardou.

## Para onde ir depois

- Acompanhe o fim da consulta pública e compare a versão final com a proposta descrita nesta apostila.
- Escolha um produto de companhia que você conhece e verifique, com a lista dos cinco requisitos, quais deles ele já atende e quais não atende.
- Refaça a lista quando a norma for publicada, marcando o que mudou em relação à proposta.

## Além do vídeo

- O governo chinês apresenta a robótica como possível solução para uma crise demográfica, com robôs substituindo a força de trabalho em queda e cuidando de idosos.
- Um protótipo de soldado humanoide em camuflagem foi mostrado em vídeo promocional antes de uma grande feira aérea.
- Robôs chineses se apresentaram com demonstrações de artes marciais e dança, chegando à final do America's Got Talent em setembro.
- Segundo analistas citados, um robô de uso geral, capaz de reagir sozinho à imprevisibilidade do mundo real, ainda está distante.
- Em vídeo da mídia estatal, um robô militar colocava um explosivo simulado e coordenava robôs quadrúpedes, com funções como engenharia de combate e defesa química. Um especialista disse que ele ainda precisa de controle humano para desviar de obstáculos.
- Robôs humanoides aparecem com frequência em grandes cidades chinesas, em geral para exposições ou atendimento básico ao cliente.
