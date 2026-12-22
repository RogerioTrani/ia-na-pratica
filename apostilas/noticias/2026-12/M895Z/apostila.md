# Fale e o e-mail se escreve, menos no terminal e na senha

_2026-12-21 · noticia_

A Anthropic lançou o Quick Write, ainda em beta, no aplicativo de desktop do Claude: você segura uma tecla, fala, e o texto aparece no campo onde o cursor está, sem copiar e colar. Nesta apostila você vê o que a função faz e por que ela importa, como ligá-la no Mac, Windows e Linux, quais campos ficam de fora e por quê, e o que é gravado ou registrado quando você dita. Também entram a ampliação de idiomas no iOS e no Android, a tradução ao vivo em conversas presenciais, o pedido de arquivos por voz e o movimento rival da OpenAI. No fim, há um passo a passo para um primeiro teste seguro, uma lista do que conferir antes de confiar e um glossário dos termos.

## O fato

Em 17 de dezembro de 2026, a Anthropic apresentou o Quick Write, um recurso em beta para o aplicativo de desktop do Claude que transforma voz em texto dentro de quase qualquer programa ou página web aberta no computador. O detalhe que muda o fluxo está em onde o texto cai: direto no campo de texto em que o cursor estiver, seja um e-mail, um documento ou um aplicativo de mensagens. Não é preciso gerar o texto na janela do chat e depois transferi-lo à mão.

A liberação chegou ao Mac, ao Windows e ao Linux, incluindo quem usa o plano gratuito do Claude. Ou seja, a novidade não é restrita a assinantes pagantes do plano Pro em diante: quem usa a conta Free também pode ligar a função, enquanto as assinaturas Team e Enterprise seguem de fora por enquanto.

O recurso está em beta, o que quer dizer que o pacote pode mudar e que a promessa oficial é de suporte a 'quase qualquer' aplicativo ou site, com uma lista de exceções de segurança. Antes de decidir se vai usar no trabalho, vale ler o anúncio oficial e a documentação de uso, que descrevem os requisitos, os atalhos e os campos que ficam bloqueados.

Fonte: <https://claude.com/resources/articles/talk-instead-of-type>

## Por que isso importa

Para entender o peso da novidade, é preciso olhar para o gargalo do dia a dia com IA. Antes, o fluxo tinha duas etapas: você escrevia o pedido na janela do Claude, esperava a resposta e depois copiava o texto para o programa onde ele realmente seria usado, o e-mail, o documento, a mensagem. Essa segunda etapa, feita no teclado, costuma ser mais lenta do que a própria escrita do pedido e é onde o texto se perde ou se muda no caminho.

O Quick Write remove essa etapa. A função trabalha no nível do cursor: enquanto a tecla está acionada, o que você fala é transcrito e despejado no campo de texto ativo. O programa de destino pode ser o navegador, um editor de documento ou um aplicativo de mensagens, sem integração especial de cada um. É por isso que a proposta da Anthropic é romper os limites da própria interface: o texto da IA deixa de ficar preso à janela do chat.

O conceito de ditar não é inédito, e é honesto dizer isso. O que mudou foi a precisão: os avanços em inteligência artificial transformaram um recurso antes impreciso em uma ferramenta prática de trabalho. As duas apostas recentes do setor, a da Anthropic e a da OpenAI, apontam para o mesmo alvo: usar a conversação natural como alternativa ao teclado físico e, no longo prazo, até às próprias telas.

Fonte: <https://claude.com/resources/articles/talk-instead-of-type>

## Antes de começar: o que a máquina e o plano precisam

Antes de procurar a opção nas configurações, confira se o ambiente atende aos requisitos. A função depende de conexão com a internet e de permissão de microfone, e não roda de forma inteiramente no seu computador. Em máquinas gerenciadas por uma empresa, o administrador pode precisar habilitar a função antes que ela apareça para você.

A seguir, a lista do que a documentação exige e o que cada item significa na prática.

- Claude Desktop versão 19.28495.0 ou posterior: é a versão mínima do aplicativo de desktop que traz o Quick Write.
- MacOS 14 ou mais novo: abaixo dessa versão do sistema, a função não é suportada no Mac.
- Windows: Suportado, sem exigência de servidor gráfico adicional.
- Linux com X11: No Linux, é preciso usar X11; o Wayland não é suportado. Se o seu Linux roda Wayland por padrão, o ditado não vai funcionar nesse ambiente.
- Internet: A função precisa de conexão, porque o áudio é processado fora da máquina.
- Permissão de microfone: Sem ela, não há o que transcrever. No macOS, o sistema também pede acesso à acessibilidade.
- Planos: Free, Pro, Max e Ultra estão no beta do Quick Write. Team e Enterprise ainda não têm acesso.
- Aviso sobre dados: A tela de ativação mostra um aviso sobre o que é registrado. Vale ler antes de ligar.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## Como ativar o ditado em qualquer lugar

A ativação é feita uma única vez. Depois disso, o uso se resume a posicionar o cursor e segurar a tecla. Os caminhos abaixo estão em inglês, como aparecem na interface do aplicativo.

1. Abra as configurações do aplicativo de desktop do Claude e vá em Settings > Desktop app > Quick write > Dictate anywhere. No layout antigo das configurações, o caminho é Settings > System, na seção This computer. Resultado esperado: a opção de ditar em qualquer lugar aparece na tela e pode ser ligada.
2. Antes de ligar a função, leia o aviso sobre dados exibido na tela. Resultado esperado: você sabe, antes do primeiro uso, o que é registrado em texto quando você dita.
3. No macOS, conceda o acesso ao microfone e à acessibilidade que o sistema pede. Resultado esperado: o aplicativo consegue captar a sua fala; se você negar, o ditado não captura áudio.
4. Em um computador gerenciado por uma organização, verifique com o administrador se a função está habilitada. Resultado esperado: a opção existe e responde quando você tenta ativá-la.
5. Com a função ligada, posicione o cursor na caixa de texto de destino e segure Command direito no Mac ou Ctrl direito no Windows e Linux enquanto fala. Solte a tecla ao terminar. Resultado esperado: o texto transcrito aparece dentro do campo de texto do outro programa.
6. Se o atalho padrão não confortável para você, reconfigure as teclas nas configurações da função. Resultado esperado: o ditado passa a responder à combinação que você definiu.
7. Guarde este limite de tempo: O ditado se encerra sozinho depois de dois minutos. Resultado esperado: você sabe que uma fala muito longa precisa ser retomada.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## Ditar: a fala vira texto e a limpeza vem ligada

No modo de ditado, o Claude transcreve a sua fala e pode limpar o texto automaticamente. Isso importa porque toda ditadura acumula sujeira: a transcrição registra tanto o que você disse errado quanto a correção que você fez em seguida, e alguém precisaria limpar isso depois. A limpeza automática vem ligada por padrão e pode ser desativada na opção Clean up dictation, nas configurações.

Exemplo: Você dita que uma reunião pode ser na segunda-feira e emenda logo em seguida dizendo que é na terça. Com a limpeza ligada, o resultado pode guardar só a terça, e não as duas datas. Atenção ao recorte: isso é um exemplo de comportamento, não uma garantia. Como o próprio fabricante recomenda conferir o resultado, leia o texto que caiu no campo antes de enviar, principalmente em mensagem com prazo, valor ou nome de pessoa.

Se você prefere ver tudo o que disse, inclusive as correções, e decidir o que cortar, desative a limpeza automática. É uma escolha de controle: limpeza ligada poula reler parágrafo inteiro, limpeza desligada evita que a função decida por você o que estava certo.

Fonte: <https://claude.com/changelog/dictate-with-quick-write>

## Write for me: pedir o texto pronto por voz

Se você não quer ditar palavra por palavra, há um segundo caminho. O Write for me faz a redação inteira a partir da sua intenção: você fala um resumo do que pretende comunicar, e a IA escreve o texto antes de jogá-lo no campo. A diferença em relação ao ditado é simples de lembrar: no ditado, as palavras são suas; no Write for me, as palavras são da IA e a sua fala é o briefing.

Os atalhos são estes. No macOS, Command direito + Option direito. No Windows e Linux, Ctrl direito + Shift direito. Existe ainda a opção de pedir por escrito, com Option direito no Mac ou Alt direito no Windows e Linux, útil em ambiente aberto, em reunião compartilhada ou quando falar não é possível.

Textos curtos podem entrar direto no campo; outros resultados aparecem como prévia ou em cartão antes de serem inseridos. Em qualquer um dos casos, a revisão e o envio continuam sob o seu controle: quem confere o conteúdo e quem aperta enviar é você, não a função.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## Editar o que já foi escrito, por voz

A função também serve depois que o texto existe. Você seleciona o trecho antes de acionar o atalho e pede verbalmente o que quer: que o Claude resuma aquela parte, que mude o tom, que deixe a mensagem mais seca ou mais cordial. O pedido por voz vale para ajuste de estilo, corte de tamanho e reescrita de um parágrafo.

Há duas armadilhas aqui. A primeira é a ordem: a seleção do trecho precisa vir antes do atalho, não depois. A segunda é a formatação: a substituição sai em texto simples, o que significa que links, negrito e outras formatações podem se perder no trecho substituído. Em um e-mail puro, isso raramente incomoda; em um texto com hiperlinks e títulos formatados, vale refazer a formatação depois.

No Google Docs, a documentação orienta colar no campo de entrada o texto que você quer alterar, em vez de depender da leitura da janela. É o caminho indicado quando o alvo da edição é um trecho de um documento.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## Onde o Quick Write não entra

O 'quase qualquer' do anúncio é literal: Quase, não todo. As exclusões existem por segurança e por natureza do campo. Conhecer a lista evita frustração e evita que você tente usar a função num lugar onde ela não vai responder.

A liberação não é universal entre os planos: Free, Pro, Max e Ultra estão no beta. As assinaturas Team e Enterprise seguem de fora por enquanto, o que importa para quem trabalha em conta corporativa.

Imagine que você tenta ditar um comando numa janela de terminal: nada entra, porque terminais de comando estão fora da lista. O mesmo vale para um campo de senha ou seguro. Nesses dois casos, a restrição é de segurança e não um bug do beta.

- Terminais de comando: Ficam fora da lista por motivos de segurança.
- Campos de senha ou seguros: Também ficam fora. A restrição é de campos seguros, não se pode afirmar que todo login está bloqueado.
- Gerenciadores de senhas: Excluídos pela documentação de uso.
- Aplicativos que você colocou na lista de bloqueio pessoal: o ditado não entra neles.
- Campos que não sejam de texto: A função escreve em campo de texto, então outros tipos de controle ficam de fora.
- Em editores de código, o texto de várias linhas recebe a opção de copiar, em vez de ser inserido diretamente.
- Planos: Free, Pro, Max e Ultra no beta; Team e Enterprise ainda sem acesso.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## Privacidade e autorização: o que é enviado e o que fica guardado

A Anthropic afirma que o Quick Write não tira screenshots e que não guarda o áudio. As duas afirmações são verdadeiras e, ainda assim, não significam processamento local: a função precisa de conexão, e o áudio é enviado para ser processado. Enquanto a tecla está acionada, o áudio transmitido pode incluir quem está por perto, um detalhe prático para quem trabalha em ambiente aberto ou em casa com outras pessoas.

O que fica registrado é texto. Os pedidos e os ditados que passaram pela limpeza são guardados, com o texto original e a resposta, até você excluir o histórico da função. Mesmo depois da exclusão, o pedido completo pode ficar retido por prazo limitado, e por mais tempo nos casos sinalizados pela segurança. A empresa reforça que esses dados não alimentam o treino dos modelos, com a exceção da revisão de segurança.

O ponto mais sensível é a leitura de janela. Se o Claude precisa entender o conteúdo de uma janela sem que nada esteja selecionado antes, ele pede autorização expressa naquele momento. A opção permanente cobre todas as janelas daquele programa ou todas as páginas daquele site, e dá para escolher Never ou revogar depois nas configurações. Cada liberação permanente é uma porta que fica aberta: prefira aprovar caso a caso, evite acesso permanente quando houver dados de terceiros e confira o texto que está sendo enviado.

Imagine que você usa o ditado num navegador logado numa conta de trabalho que mostra dados de clientes. Nesse cenário, negar o acesso permanente e selecionar o trecho antes de pedir a edição reduz o que sai da sua máquina.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## Os números

![23 para 60 idiomas no ditado (iOS e Android) e 15 para 50 línguas no modo de voz.](figuras/10-os-numeros.png)

_23 para 60 idiomas no ditado (iOS e Android) e 15 para 50 línguas no modo de voz._

Os números do anúncio falam de idiomas, de versões e de prazos. Cada um precisa vir com o seu recorte, porque misturarescopos é o erro mais fácil aqui: um valor anunciado para o celular não vale automaticamente para o desktop.

- De 23 para 60 idiomas no ditado: É a ampliação anunciada em 17 de dezembro de 2026. Segundo o changelog, essa ampliação do ditado se refere ao iOS e ao Android, não transfira o número 60 para o ditado do Quick Write no desktop.
- De 15 para 50 línguas no modo de voz: É o avanço do modo de conversa por voz, e esse abrange iOS, Android, desktop e web.
- Idiomas além do inglês: Estão em beta, o que os separa dos idiomas em liberação plena.
- 50 idiomas na tradução ao vivo: a Live Translation cobre os idiomas do modo de voz.
- 2 minutos: é o tempo após o qual o ditado do Quick Write se encerra sozinho.
- 19.28495.0: é a versão mínima do Claude Desktop para ter o Quick Write.
- MacOS 14: é a versão mínima do sistema no Mac.
- 11 de dezembro de 2026: data do anúncio do pedido de documentos, apresentações e planilhas pelo modo de voz.
- 14 de dezembro de 2026: data em que a OpenAI apresentou o Skydive para macOS, com chegada do Windows prevista para alguns dias depois.

Fonte: <https://claude.com/resources/articles/talk-instead-of-type>

## Tradução ao vivo: dois idiomas, um telefone

A função mais inesperada do pacote é a interpretação ao vivo. Duas pessoas que falam idiomas diferentes compartilham o mesmo telefone, numa conversa presencial, e a IA traduz em voz alta o que a outra pessoa diz. O recurso se chama Live Translation, está em beta no iPhone e no Android, é liberado para os planos Pro, Max e Ultra e cobre os cinquenta idiomas do modo de voz.

O recorte importa: Foi anunciada para conversas presenciais com um telefone compartilhado, e não para chamadas remotas. Ela é uma função do lado do celular, ligada ao modo de voz, e não o Quick Write.

Exemplo: Imagine uma conversa presencial entre duas pessoas, uma falando português e outra falando inglês, com um único celular no meio da mesa. Cada um fala no seu idioma e ouve a tradução em voz alta. Nesse uso, avise quem está do outro lado que o Claude está traduzindo e confirme as informações importantes, número, prazo, valor e combinado, porque tradução automática pode errar o que é decisivo.

Como está em beta e cobre cinquenta idiomas de uma vez, trate a função como apoio à conversa, não como substituto de um interprete em situação que envolva compromisso formal.

Fonte: <https://claude.com/changelog/claude-translates-face-to-face-conversations>

## Pedir um arquivo falando, no modo de voz

Outra novidade do mesmo anúncio é a montagem de arquivos por voz. Assinantes dos planos Pro, Max, Ultra e Team podem pedir um documento, uma apresentação ou uma planilha falando, e seguir a conversa com o Claude enquanto o arquivo se estrutura. Foi anunciado em 11 de dezembro de 2026, em beta, e funciona no iOS, no Android, no desktop, na web e no CarPlay.

Três detalhes separam essa função do Quick Write eevitam confusão. Primeiro, ela é do chat em modo de voz, não do ditado em outros aplicativos. Segundo, as tarefas contam para o seu limite de uso. Terceiro, o arquivo pronto fica no próprio chat: você descreve o que precisa, sai da conversa e volta depois para revisar.

O uso faz sentido quando o pedido é longo e você não quer digitar instruções: descreva o documento, a apresentação ou a planilha por voz e volte mais tarde para conferir o resultado, em vez de esperar a estruturação na tela.

Fonte: <https://claude.com/changelog/request-work-in-voice-mode>

## A corrida pelo fim do teclado

O movimento da Anthropic não é isolado. Poucos dias antes, em 14 de dezembro de 2026, a OpenAI apresentou o Skydive para macOS, com chegada do Windows prevista para alguns dias depois. Ele aceita voz ou texto e recebe vídeo ao vivo do desktop para executar tarefas inteiras na máquina.

A diferença de peso entre as duas apostas está no que cada uma captura e no que devolve. O Quick Write recebe a sua fala e devolve texto no campo de texto onde o cursor está, a execução continua com você. O Skydive recebe vídeo ao vivo da tela e vai até a execução da tarefa na máquina.

Sobre privacidade, as duas empresas fazem promessa parecida e com a mesma ressalva. A OpenAI diz que não retém áudio, imagens ou vídeo do Skydive; se houver alerta de segurança, registros em texto podem ficar retidos, o mesmo formato de exceção que aparece no Quick Write. As duas apostas empurram o mesmo alvo: o teclado.

Fonte: <https://openai.com/index/meet-skydive/>

## O que muda para você

Na prática, o ganho é de fluxo. Você para de alternar entre a janela da IA e a janela onde o texto precisa viver. Se você escreve muitos e-mails, mensagens internas e respostas parecidas ao longo do dia, o ditado encurta o caminho entre a intenção e o texto pronto. Se você prefere descrever o recado em vez de redigi-lo, o Write for me assume a escrita.

Exemplo: Imagine a manhã de quem responde mensagens o dia inteiro. Você posiciona o cursor na caixa de resposta de um e-mail interno, segura a tecla e fala o recado em uma frase; em outro, pede um rascunho pelo Write for me e só ajusta o tom depois de selecionar o trecho. Em um terceiro, cola o texto no campo de entrada do Google Docs e pede por voz que resuma um parágrafo.

Muda também quem pode experimentar: Quem está no plano Free tem acesso ao beta no desktop. E o que não muda: a revisão continua humana, o envio continua manual, e os pedidos tratados contam para o seu limite de uso. Se você está em conta Team ou Enterprise, a função ainda não está disponível.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## O que fazer hoje

O teste mais seguro começa com texto de baixo risco e termina com leitura completa por você. Siga os passos na ordem.

1. Confira os requisitos: Versão do Claude Desktop 19.28495.0 ou posterior, macOS 14 ou mais novo, Windows, ou Linux com X11, além de internet e plano Free, Pro, Max ou Ultra. Resultado esperado: você sabe antes de procurar a opção se o seu ambiente suporta o recurso.
2. Abra Settings > Desktop app > Quick write > Dictate anywhere e leia o aviso sobre dados antes de ligar. Resultado esperado: a função ativada e você ciente do que é registrado em texto.
3. No macOS, conceda acesso ao microfone e à acessibilidade. Resultado esperado: o aplicativo captura o áudio quando a tecla é segurada.
4. Escolha um texto fictício ou não sensível e teste o ditado: posicione o cursor na caixa e segure Command direito (Mac) ou Ctrl direito (Windows e Linux) enquanto fala, soltando ao terminar. Resultado esperado: o texto transcrito aparece no campo, sem precisar de copiar e colar.
5. Teste a limpeza automática: Ditando uma correção no meio da frase, veja o que sobra no campo final. Resultado esperado: você entende como a função trata erro e correção e decide se mantém Clean up dictation ligada.
6. Peça um rascunho pelo Write for me (Command direito + Option direito no Mac, Ctrl direito + Shift direito no Windows e Linux) e observe onde o resultado aparece. Resultado esperado: você distingue o texto que entra direto no campo da prévia ou do cartão.
7. Leia tudo o que foi gerado e envie manualmente. Resultado esperado: nenhuma mensagem sai sem a sua conferência, que é o que o recurso exige de você.
8. Se algo precisa ser ajustado depois de escrito, selecione o trecho antes do atalho e peça a mudança, sabendo que a substituição sai em texto simples. Resultado esperado: o texto melhora e você recupera links e formatações que possam ter se perdido.
9. Gerencie as autorizações: Aprove a leitura de janela caso a caso e revogue acessos permanentes nas configurações quando não fizer mais sentido. Resultado esperado: nenhuma janela ou site mantém acesso aberto sem você saber.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## O que conferir

O recurso está em beta, pode errar e os pedidos tratados contam para o seu limite de uso. Isso define o tom de tudo abaixo: o que é afirmação da empresa, o que é limite declarado e o que é recomendação de uso.

- Fato declarado pela Anthropic: O Quick Write não tira screenshots e a empresa diz não guardar áudio. Isso não é processamento local, a função precisa de internet.
- Atenção: Enquanto a tecla está acionada, o áudio enviado pode incluir pessoas próximas. Fato e consequência prática, na mesma tela.
- O que fica guardado: Pedidos e ditados que passaram pela limpeza, com texto original e resposta, até você excluir o histórico da função. Depois da exclusão, o pedido completo pode ficar retido por prazo limitado, e por mais tempo nos casos sinalizados pela segurança.
- Exceção ao não treino: A empresa afirma não usar esses dados para treinar modelos, salvo revisão de segurança.
- Fato da documentação: Terminais de comando, campos de senha ou seguros, gerenciadores de senhas, aplicativos da lista de bloqueio pessoal e campos que não sejam de texto ficam de fora.
- Fato da documentação: Em editores de código, o texto de várias linhas recebe a opção de copiar, em vez de ser inserido.
- Limites de plano: Free, Pro, Max e Ultra no beta; Team e Enterprise ainda sem acesso. Em máquina gerenciada, o administrador pode precisar habilitar a função.
- O ditado se encerra sozinho após dois minutos: fala longa precisa ser retomada.
- A limpeza automática pode guardar só a versão corrigida e descartar o que você retirou. É comportamento esperado, não garantia, confira o resultado antes de enviar.
- A substituição em edição por voz sai em texto simples e pode perder links, negrito e outras formatações.
- Não transfira o número de 60 idiomas: A ampliação do ditado anunciada é no iOS e no Android. Idiomas além do inglês estão em beta.
- Acesso permanente a janelas ou sites é amplo: cobre todas as janelas do programa ou todas as páginas do site, e pode ser revogado nas configurações. Evite quando houver dados de terceiros.
- Na tradução ao vivo, avise o interlocutor de que o Claude está traduzindo e confirme informações importantes; o recurso é para conversa presencial com telefone compartilhado.
- Pedidos de documento, apresentação e planilha no modo de voz contam para o seu limite de uso, e o arquivo fica no próprio chat.

Fonte: <https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop>

## Glossário

- Quick Write: Recurso em beta do aplicativo de desktop do Claude que transforma voz em texto no campo onde o cursor está.
- Ditado (dictation): Modo em que o que você fala é transcrito e inserido no campo de texto ativo.
- Write for me: Modo em que você fala a intenção e a IA escreve o texto inteiro antes de inseri-lo.
- Clean up dictation: Opção das configurações que controla a limpeza automática do ditado, ligada por padrão.
- Beta: Estágio de lançamento em que o recurso pode mudar e apresentar falhas antes da liberação plena.
- X11: Sistema de janelas do Linux que o Quick Write suporta; o Wayland não é suportado.
- Wayland: Alternativa mais recente de servidor de janelas no Linux, ainda sem suporte da função.
- Acessibilidade: Permissão do macOS que permite ao aplicativo agir sobre a interface do sistema.
- Texto simples: Texto sem formatação, sem links, negrito ou títulos; é o formato da substituição feita por voz.
- Modo de voz: Modo de conversa por voz do Claude, disponível no iOS, Android, desktop e web.
- Live Translation: Função em beta no iPhone e no Android que traduz em voz alta conversas presenciais com um telefone compartilhado.
- Lista de bloqueio pessoal: Lista de aplicativos que você marca para ficar fora do alcance da função.
- Limite de uso: Quantidade de trabalho que sua conta pode tratar; os pedidos por voz contam para esse limite.
- Screenshot: Captura de tela; a Anthropic afirma que o Quick Write não tira capturas.
- Processamento local: Quando um recurso roda inteiramente na sua máquina, sem enviar dados para fora. O Quick Write não é processamento local, porque precisa de internet.
- Histórico da função: Registro dos pedidos e ditados limpos, que pode ser excluído pelo usuário.

## Para onde ir depois

- Faça o primeiro teste com um texto fictício ou não sensível, leia tudo e envie manualmente: é o jeito de validar o recurso sem risco de mandar algo errado.
- Se o ditado funcionar no seu dia, use o Write for me nos recados curtos e guarde o ditado palavra por palavra para o que exige a sua frase exata.
- Leia a documentação de uso do Quick Write no Claude Desktop para conferir atalhos, campos bloqueados e como revogar autorizações de leitura de janela.
- Se você trabalha em conta de equipe, verifique com o administrador a habilitação da função em máquinas gerenciadas, já que Team e Enterprise ainda não têm acesso ao beta.
- No celular, teste as funções do modo de voz conforme o seu plano: os 50 idiomas do modo de conversa, a Live Translation em conversa presencial (Pro, Max e Ultra) e o pedido de documento, apresentação ou planilha por voz (Pro, Max, Ultra e Team).
- Antes de usar a função em um campo rico em formatação, teste num trecho sem links e sem negrito para ver como a substituição em texto simples se comporta.

## Além do vídeo

- O conceito de ditar não é inédito: O que mudou foi a precisão, e os avanços em inteligência artificial transformaram um recurso antes impreciso em uma ferramenta verdadeiramente prática de trabalho.
- A aposta de fundo das duas empresas é consolidar a conversação natural como alternativa ao teclado físico e, no longo prazo, até às próprias telas.
- O ecossistema de software se adapta a passos largos à chegada desses recursos, e o hardware começa a acompanhar a transição por meio de óculos inteligentes e novos dispositivos vestíveis.
- O Quick Write parte de uma proposta explícita: romper os limites da própria interface da IA, dispensando o copiar e colar entre a janela do chat e o programa de destino.
