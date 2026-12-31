# Claude para Android: consulta no código não é envio

_2026-12-30 · noticia_

Esta apostila explica a admissão da Anthropic sobre testes de inspeção nos aplicativos Claude para Android e iOS e reúne, no mesmo contexto, o caso do módulo Umber Finch no Claude Desktop. Você vai aprender a separar três coisas que costumam se misturar nesse tipo de notícia: o que estava escrito no código, o que a empresa confirmou e o que uma análise conseguiu provar sobre o envio de dados. A leitura também deixa claro o que já foi interrompido, o que já foi removido e o que continua aguardando atualização nos celulares. Ao terminar, você saberá registrar essa distinção em uma nota com duas colunas e usar esse método para avaliar outros aplicativos de IA sem transformar possibilidade em fato.

## O fato

Na terça-feira, 29 de dezembro, a Anthropic incluiu os aplicativos Claude para Android e iOS no comunicado sobre testes de inspeção. A empresa admitiu que os apps de celular também tinham mecanismos semelhantes ao módulo de coleta descoberto no Claude Desktop e afirmou que interrompeu a coleta e está apagando as informações obtidas.

A retirada do código nos celulares acontecerá em atualizações futuras, sem previsão anunciada. A declaração da empresa foi: "Atualizações futuras para os aplicativos para iOS e Android removerão o código". Interrupção da coleta, apagamento das informações e remoção do código são etapas diferentes: segundo a Anthropic, a primeira está encerrada, a segunda está em andamento e a terceira ainda depende de novas versões dos apps.

A admissão veio depois da descoberta do Umber Finch, módulo oculto encontrado na versão do Claude Desktop para Windows. Os desenvolvedores que identificaram esse módulo também tinham detectado mecanismos de inspeção no aplicativo para Android, e publicaram essa análise no GitHub.

Fonte: <https://tecnoblog.net/noticias/anthropic-admite-que-claude-tambem-coletava-dados-de-celulares/>

## Por que isso importa

Uma análise de código responde principalmente ao que um programa tem capacidade de fazer. Se existem instruções para consultar identificadores do aparelho ou verificar uma VPN, essa capacidade estava ali, independentemente de alguém ter demonstrado o recebimento desses dados. A transmissão ao servidor exige uma evidência própria, como o monitoramento do tráfego de rede.

Essa distinção evita dois exageros na leitura do caso. A primeira distorce a presença de código como prova de que cada campo foi enviado; a segunda usa a ausência dessa prova para dizer que a consulta não existia. No Android, a evidência disponível sustenta a capacidade de consulta e não determina quais informações chegaram aos servidores da Anthropic.

Também convém manter separados o computador e os celulares. No computador, a Anthropic confirmou categorias de informação coletadas, o período do teste e a proporção de contas atingida dentro de planos específicos. Nos celulares, a empresa admitiu testes semelhantes e informou a interrupção da coleta, mas não detalhou quais dados foram coletados, quantos usuários foram afetados ou por quanto tempo os testes ficaram ativos.

Fonte: <https://tecnoblog.net/noticias/anthropic-admite-que-claude-tambem-coletava-dados-de-celulares/>

## O que a análise encontrou no Claude para Android

A análise de desenvolvedores publicada no GitHub mostrou que o Claude para Android tinha código capaz de consultar informações de hardware e identificadores do aparelho. Em termos simples, hardware é o conjunto físico do dispositivo, enquanto identificadores são valores usados para distinguir ou reconhecer um aparelho.

O mesmo código podia verificar o uso de VPN e proxy, que alteram o caminho ou o encaminhamento da conexão, e checar se o dispositivo passou por root. Root é o acesso privilegiado ao sistema operacional, capaz de ultrapassar limitações comuns do usuário. São consultas sobre configuração e estado do aparelho; a presença dessas rotinas não informa, por si só, o conteúdo efetivamente transmitido.

A análise não monitorou o tráfego de dados do aplicativo. Por isso, seus autores não conseguiram determinar quais dessas informações realmente chegaram aos servidores da Anthropic. Essa limitação pertence ao alcance do teste feito pelos desenvolvedores e deve acompanhar qualquer afirmação sobre o Android.

Fonte: <https://tecnoblog.net/noticias/anthropic-admite-que-claude-tambem-coletava-dados-de-celulares/>

## O que ficou sem resposta sobre os celulares

Para Android e iOS, faltam elementos que permitem dimensionar o episódio. A Anthropic não informou quais informações foram coletadas nos smartphones, quantos usuários foram afetados nem a duração do teste. Sem esses dados, não é possível calcular uma população atingida ou descrever o conteúdo das coletas com o mesmo nível de detalhe do computador.

Também não há data anunciada para a chegada das atualizações que removerão o código dos aplicativos móveis. Até essas versões serem disponibilizadas, a retirada continua sendo um compromisso para atualizações futuras, enquanto a empresa declara que a coleta já foi interrompida.

Para iOS, além da inclusão no comunicado e da previsão de remoção do código, não há na matéria uma lista de capacidades equivalente à análise do Android. O recorte correto é registrar que a Anthropic admitiu testes nos dois sistemas, sem transferir automaticamente para o iPhone cada verificação encontrada no aplicativo do Android.

Fonte: <https://tecnoblog.net/noticias/anthropic-admite-que-claude-tambem-coletava-dados-de-celulares/>

## Umber Finch e o teste no Claude Desktop

![O Umber Finch era capaz de fazer 153 consultas ao sistema.](figuras/05-umber-finch-e-o-teste-no-claude-desktop.png)

_O Umber Finch era capaz de fazer 153 consultas ao sistema._

O Umber Finch foi descrito como um módulo oculto presente no Claude Desktop e encontrado na versão para Windows. Ele era capaz de fazer 153 consultas ao sistema e gerar um relatório com 136 campos de informação. A formulação "era capaz" preserva uma distinção importante: descreve a capacidade do módulo, não um relato de que todas as consultas foram executadas em cada máquina.

Segundo a Anthropic, o teste ocorreu entre 15 e 27 de dezembro. Ele atingiu menos de 10% das contas dos planos Free, Pro, Max e Ultra que utilizavam o Claude Desktop. A referência é às contas daqueles planos que usavam esse aplicativo, e o percentual não deve ser lido como 10% de todos os usuários do Claude nem como 10% das contas corporativas.

Os planos Team e Enterprise, de uso corporativo, ficaram fora do teste, segundo a empresa. O módulo já foi retirado da versão estável 20.3155.2 do Claude Desktop. Essa condição de retirada vale para o módulo no computador e não substitui a previsão de atualizações futuras para Android e iOS.

Fonte: <https://tecnoblog.net/noticias/anthropic-admite-que-claude-tambem-coletava-dados-de-celulares/>

## Dados confirmados no computador e justificativa da Anthropic

Para o Claude Desktop, a Anthropic confirmou coleta de indícios de acesso remoto ao computador, números de série e identificadores de hardware, modelo do processador, da placa de vídeo e do disco, status do antivírus e da criptografia do disco, uso de VPNs e proxies, além de idioma, país e fuso horário. Esta lista é mais detalhada e tem natureza diferente da lista de capacidades do Android: aqui está o que a empresa confirmou como informação coletada no computador.

A justificativa apresentada pela Anthropic foi identificar operações de criação de contas falsas em larga escala e revenda de acesso ao Claude, inclusive para pessoas banidas da plataforma. Nessa descrição, sinais sobre o equipamento e a conexão serviriam para reconhecer padrões associados a essas operações.

A própria empresa reconheceu que a implementação ultrapassava o necessário. Segundo a declaração reproduzida na matéria, "o código era mais amplo do que o teste exigia e poderia ter permitido o acesso a dados que não coletamos". A frase contém duas ideias distintas: amplitude excessiva do código e possibilidade de acesso, sem que a empresa declare ter coletado esses dados adicionais.

Fonte: <https://tecnoblog.net/noticias/anthropic-admite-que-claude-tambem-coletava-dados-de-celulares/>

## Os números

Os números do caso medem recortes diferentes. Reuni-los sem explicar a unidade e o grupo de referência pode fazer a capacidade de um módulo parecer volume comprovado de coleta, ou tornar um percentual de contas mais abrangente do que realmente é.

- 153 consultas ao sistema: capacidade atribuída ao Umber Finch na versão do Claude Desktop para Windows, não quantidade comprovada de consultas executadas em cada computador.
- 136 campos de informação: tamanho do relatório que o módulo era capaz de gerar, expresso em campos, e não em megabytes ou em número de arquivos.
- 15 a 27 de dezembro: intervalo informado pela Anthropic para o teste no Claude Desktop. Ele não se aplica automaticamente à duração dos testes em Android e iOS, que a empresa não informou.
- Menos de 10%: Parcela das contas dos planos Free, Pro, Max e Ultra que utilizavam o Claude Desktop e foram atingidas pelo teste. Team e Enterprise ficaram fora.
- 29 de dezembro: data em que a Anthropic incluiu Android e iOS no comunicado sobre os testes de inspeção.
- 20.3155.2: versão estável do Claude Desktop da qual o módulo já foi retirado. Nos celulares, não há previsão anunciada para as atualizações que removerão o código.

Fonte: <https://tecnoblog.net/noticias/anthropic-admite-que-claude-tambem-coletava-dados-de-celulares/>

## O que muda para você ao avaliar um aplicativo de IA

![Capacidade do código e coleta confirmada ficam em colunas separadas.](figuras/08-o-que-muda-para-voce-ao-avaliar-um-aplic.png)

_Capacidade do código e coleta confirmada ficam em colunas separadas._

A mudança prática está no tipo de afirmação que você registra sobre um aplicativo. Em vez de juntar tudo em uma frase do tipo "o app coleta tudo isso", você descreve o que o código consulta, o que a empresa confirma e qual evidência sustenta cada item. Uma nota com duas colunas resolve a parte central dessa organização.

Imagine que uma equipe está avaliando o Claude para Android usando apenas esses fatos. Na coluna de capacidade, ela registra consultas a hardware e identificadores, verificação de VPN e proxy e verificação de root. Na coluna de envio confirmado, deixa anotado que o tráfego não foi monitorado e que não foi determinado o que chegou aos servidores da Anthropic. Na mesma nota, pode registrar separadamente a declaração da empresa de que interrompeu a coleta.

Para o Claude Desktop, o registro teria evidências diferentes. A coluna de envio ou coleta confirmada recebe as categorias confirmadas pela Anthropic e o período de 15 a 27 de dezembro, com a observação sobre os planos atingidos. A frase sobre os 153 recursos de consulta e os 136 campos permanece associada à capacidade do módulo. Assim, o exemplo mantém cada informação na coluna correspondente e explicita o que continua aberto.

## O que fazer hoje

1. Crie uma nota de avaliação com uma coluna chamada "capacidade do código" e outra chamada "envio ou coleta confirmada". O resultado esperado é ter dois lugares separados para capacidade e comprovação.
2. Na primeira coluna, para o Claude para Android, anote hardware, identificadores do aparelho, uso de VPN e proxy e verificação de root. A nota deve deixar claro que esses itens vieram de código capaz de realizar consultas.
3. Na segunda coluna do Android, registre que a análise não monitorou o tráfego e não determinou quais informações chegaram aos servidores da Anthropic. Esse item espera mantém visível a ausência de comprovação sobre transmissão.
4. Acrescente à nota a posição declarada pela Anthropic: coleta interrompida, apagamento das informações obtidas em andamento e remoção do código prevista em atualizações futuras para iOS e Android. A data da remoção deve aparecer como não anunciada, sem previsão inventada.
5. Em uma seção separada para o Claude Desktop, registre o Umber Finch, o recorte Windows, as categorias confirmadas pela empresa e a retirada da versão estável 20.3155.2. O resultado esperado é impedir que as conclusões do computador sejam aplicadas automaticamente aos celulares.
6. Quando surgir uma análise nova, preencha apenas a coluna que a evidência sustenta. Se ela examinar código sem medir tráfego, mantenha a segunda coluna aberta; se demonstrar transmissão, anote também a fonte e o recorte da evidência.

## O que conferir

- Não trate capacidade de consultar como prova de envio. No Android, a análise encontrou o código, mas não monitorou o tráfego de dados.
- Não estenda ao iOS a lista de capacidades observada no Android. A Anthropic admitiu testes semelhantes nos dois apps, mas o detalhamento técnico disponível é do aplicativo para o sistema do Google.
- Não transforme "menos de 10%" em percentual de toda a base do Claude. O denominador informado é o das contas dos planos Free, Pro, Max e Ultra que utilizavam o Claude Desktop.
- Não use a retirada do Umber Finch da versão estável 20.3155.2 como prova de que o código já saiu dos aplicativos móveis. Para Android e iOS, a remoção depende de atualizações futuras.
- Distinga apagamento declarado de código removido. A Anthropic diz estar apagando as informações obtidas, enquanto o código continua com retirada prevista para versões futuras nos celulares.
- Mantenha "era capaz de fazer 153 consultas" como descrição de capacidade. Trocar por "fez 153 consultas" alteraria o que está confirmado.
- Trate fatos ausentes como revisão aberta, sem preencher as lacunas por suposição. Em celulares, continuam sem informação da empresa o conteúdo exato coletado, a quantidade de usuários afetados e a duração dos testes.
- Confira a versão e a plataforma antes de aplicar uma conclusão. Claude Desktop para Windows, Claude para Android e Claude para iOS aparecem no caso com evidências e estágios de remoção diferentes.

Fonte: <https://tecnoblog.net/noticias/anthropic-admite-que-claude-tambem-coletava-dados-de-celulares/>

## Glossário

- Hardware: Parte física de um dispositivo, como processador, placa de vídeo e disco.
- Identificador do aparelho: Informação usada para reconhecer ou distinguir um dispositivo.
- VPN: Serviço que altera o caminho da conexão e pode mudar informações associadas à rede usada.
- Proxy: Intermediário entre o dispositivo e os servidores acessados, capaz de mudar o caminho da conexão.
- Root: Acesso privilegiado ao sistema operacional, com permissões acima das do uso comum.
- Tráfego de dados: Informações que circulam pela rede quando um aplicativo se comunica com servidores ou outros destinos.
- Módulo: Parte de um programa que executa uma função ou um conjunto específico de funções.
- Umber Finch: Nome do módulo encontrado no Claude Desktop, cuja versão para Windows podia realizar as consultas e gerar o relatório descritos na análise.
- Versão estável: Edição de um aplicativo destinada ao uso regular, diferente de uma versão de testes.
- Claude Desktop: Aplicativo do Claude para computador.
- Team e Enterprise: Planos corporativos do Claude que a Anthropic informou ter ficado fora do teste no Claude Desktop.

## Para onde ir depois

O próximo passo prático é usar a nota de duas colunas na próxima discussão sobre privacidade em aplicativos de IA. Comece por um caso concreto, escreva somente o que cada evidência sustenta e deixe explícito o que depende de monitoramento de rede ou de uma declaração da empresa.

Para acompanhar o caso dos celulares, o ponto de atenção é a chegada das atualizações que removerão o código de Android e iOS. A retirada do módulo na versão 20.3155.2 do Claude Desktop está concluída segundo a empresa, mas não encerra essa parte do assunto nos aplicativos móveis.

O Claude pode ser obtido para computador e celular na página oficial de download, https://claude.com/download. A página também informa que os aplicativos estão disponíveis para Free, Pro, Max, Ultra, Team e Enterprise, embora alguns recursos sejam exclusivos de planos pagos. Essa disponibilidade por plano não deve ser confundida com o escopo do teste, que excluiu Team e Enterprise no Claude Desktop.

Fonte: <https://claude.com/download>

## Além do vídeo

- A declaração da Anthropic de que "o código era mais amplo do que o teste exigia e poderia ter permitido o acesso a dados que não coletamos" explicita a diferença entre amplitude do código e dados efetivamente coletados.
- A página oficial de download informa que os aplicativos do Claude estão disponíveis para todos os tipos de plano, Free, Pro, Max, Ultra, Team e Enterprise, com alguns recursos restritos a planos pagos.
