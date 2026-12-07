# De 11 para quase 80 tokens por segundo, na mesma RTX 3070

_2026-12-07 · reportagem_

Esta apostila apresenta as alternativas ao LM Studio para rodar modelos de IA no próprio computador: Jan, KoboldCpp, llama.cpp e Unsloth Desktop. Você vai entender o motor que quase todos compartilham, o que cada app acrescenta em volta dele e por que a mesma placa de vídeo pode responder em velocidades muito diferentes. O foco é o KoboldCpp, que teve o maior ganho de velocidade no teste descrito. Ao terminar, você sabe escolher o app pelo que precisa fazer, baixar o KoboldCpp só pela fonte certa e comparar a velocidade na sua máquina.

## O contexto

![Os apps são a casca em volta de um mesmo motor, o llama.cpp.](figuras/01-o-contexto.png)

_Os apps são a casca em volta de um mesmo motor, o llama.cpp._

Rodar um modelo de IA no próprio computador significa usá-lo offline, sem depender de um serviço externo para gerar cada resposta. Quem faz esse trabalho é um programa que carrega o modelo na memória e o usa para escrever o texto. Os apps desta apostila são, em grande parte, a casca em volta de um mesmo motor.

Vários runners populares são construídos sobre o mesmo motor de código aberto, o llama.cpp. Seria de esperar que todos se comportassem de forma parecida, mas não é o que acontece. O que cada app constrói em volta do motor varia bastante: a tela, o gerenciamento de modelos, a forma de se conectar a outros programas e até a velocidade percebida.

Por isso, a velocidade depende de dois fatores que você controla: a placa de vídeo e a forma como o programa distribui o modelo entre a placa e a memória do sistema. A seção sobre o KoboldCpp mostra esse efeito com um teste.

## LM Studio: o ponto de partida

O LM Studio continua sendo uma das escolhas mais comuns para quem começa com IA local. Ele tem uma interface amigável, suporte amplo a formatos de modelo e recursos como predefinições (presets), que permitem ajustar o programa ao seu jeito de trabalhar.

Ele serve de referência para o resto deste texto. Quando um app é comparado ao LM Studio, a pergunta é o que ele faz melhor e o que deixa de fazer. Para quem prefere facilidade a configurações complexas, o LM Studio segue como ponto de partida, e é nele que os números de velocidade desta apostila são comparados.

## KoboldCpp: um arquivo que reúne um kit de IA

O KoboldCpp foi desenvolvido por LostRuins e também é construído sobre o llama.cpp. O programa inteiro é um único executável, sem instalador. Você dá dois cliques no arquivo, escolhe o modelo em um pequeno launcher e o chat próprio, o Kobold Lite, abre no navegador. Visualmente a tela parece mais complexa que a do Jan e a do LM Studio, mas a montagem é bem mais rápida.

Além de conversar, o KoboldCpp gera imagens e converte fala em texto. A avaliação do texto aponta como mais útil outra função: o programa pode funcionar como servidor no formato da OpenAI, do Ollama e do A1111 ao mesmo tempo. Assim, aplicativos feitos para qualquer um desses formatos se conectam a ele sem precisar de outro programa no meio.

## Por que o KoboldCpp parece mais rápido

![Gemma 4 E4B na RTX 3070: LM Studio perto de 11 tokens/s; KoboldCpp perto de 80 tokens/s.](figuras/04-por-que-o-koboldcpp-parece-mais-rapido.png)

_Gemma 4 E4B na RTX 3070: LM Studio perto de 11 tokens/s; KoboldCpp perto de 80 tokens/s._

No teste, o Gemma 4 E4B rodou em uma RTX 3070, com contexto de 12K e respostas longas. O LM Studio ficou em torno de 11 tokens por segundo, e o KoboldCpp chegou perto de 80 com o mesmo modelo. Token é um pedaço de texto que o modelo escreve, então quanto mais tokens por segundo, mais rápido a resposta aparece na tela. Contexto é a quantidade de texto que o modelo considera de uma vez na conversa. Uma diferença dessa ordem chama atenção, mas vale ler o resultado com cuidado, porque ele vem de um recorte específico.

Os dois apps rodam sobre o llama.cpp, então a diferença não vem de um motor mais rápido. O que parece pesar é o launcher do KoboldCpp, que calcula quanto do modelo cabe na placa de vídeo antes de carregá-lo. A hipótese levantada é que o LM Studio tenha espalhado parte do modelo pela memória RAM do sistema, que é mais lenta que a memória da placa. Se for isso, a velocidade depende de quanto do modelo fica na GPU, e não de um programa ser melhor que o outro.

Imagine dois apps usando o mesmo motor e o mesmo modelo. Um deles mantém o modelo inteiro na placa e responde mais depressa; o outro deixa uma parte na memória do sistema e fica mais lento. A diferença aparece na tela como velocidade, mesmo sem nenhuma mudança no motor.

## Kobold Lite: use o modo Instruct para conversa comum

O Kobold Lite, o chat embutido no KoboldCpp, parece antigo perto do LM Studio. Três dos quatro modos de chat dele foram feitos para contar histórias e interpretar personagens.

Para conversa comum, no estilo de assistente, troque para o modo Instruct e ignore os demais. Com essa troca, o chat deixa de ser um gerador de histórias e passa a funcionar como uma conversa de perguntas e respostas. Quem não faz essa troca pode achar que o programa serve só para ficção.

## Jan: o LM Studio de código aberto

O Jan é um app gratuito e de código aberto, desenvolvido pela Menlo Research. Ele roda modelos offline no Windows, macOS e Linux. Quem já usou o LM Studio se sente em casa, porque os modelos também são baixados de dentro do próprio app. A diferença está no restante do conjunto e na janela de chat, que se parece mais com a do ChatGPT.

O recurso mais notável é o MCP. Ele é o padrão que permite a um modelo sair da conversa e usar algo externo, como o navegador. O Jan já vem com um servidor Browser MCP configurado. Para ativá-lo, basta instalar a extensão do Chrome e ligar o servidor nas configurações. No LM Studio, o Brave Search MCP exige uma edição de JSON e uma chave de API.

O Jan também ganhou ramificação de mensagens. Ao editar uma mensagem ou pedir uma nova resposta, cada tentativa vira uma versão própria, sem apagar a original, e você alterna entre elas. Em julho, o app passou a ter busca na web embutida, que traz resultados de pesquisa para o chat sem precisar da extensão. A diferença para o Browser MCP é que este permite agir em páginas da web, enquanto a busca embutida apenas traz resultados.

Quanto à velocidade, o Jan fica no mesmo patamar do LM Studio, porque os dois usam o llama.cpp. Não há motivo para trocar só por isso. Ele faz mais sentido para quem gosta do jeito do LM Studio, mas prefere código aberto e uma experiência de navegador mais suave com o modelo local.

## llama.cpp: ir direto à fonte

O llama.cpp é o motor de código aberto sobre o qual quase todos esses apps são construídos, incluindo o LM Studio. Ele vem com o llama-server, que roda o modelo e abre uma página de chat no navegador. Tem fama de ser a escolha de desenvolvedores, o que costuma afastar quem busca simplicidade.

A versão para Windows vem pronta, então não há nada para compilar. Depois de descompactar o download, a instalação se resume a um comando no PowerShell, e o processo foi bem mais rápido do que se espera de um motor desse tipo. O uso no dia a dia exige mais: você precisa iniciar o programa pelo PowerShell toda vez. Também não há um navegador de modelos, então encontrar o arquivo GGUF certo fica por sua conta.

O llama.cpp costuma receber suporte a modelos novos antes do LM Studio. No LM Studio, o suporte depende da versão do motor que o app traz, então um modelo novo pode não funcionar até que o motor e o app sejam atualizados. Num caso relatado, a entrada de áudio do Gemma 4 funcionou no llama.cpp antes de o LM Studio ter suporte para ela. Quem quer testar modelos assim que são lançados encontra no llama.cpp o caminho mais curto.

A página de chat também tem um detalhe útil. Modelos que raciocinam mostram esse raciocínio em um bloco separado, que pode ser recolhido. Isso evita a mistura entre o raciocínio e a resposta, um problema relatado com alguns modelos no LM Studio, em que fica difícil saber onde um termina e o outro começa.

## Unsloth: do chat ao treino

O Unsloth começou como uma biblioteca de código aberto criada pelos irmãos Daniel e Michael Han para ajustar modelos (fine-tuning) mais rápido e com menos VRAM. A equipe também publica muitos dos arquivos GGUF no Hugging Face, os que têm UD no nome.

Em agosto, o time lançou o Unsloth Desktop, um app gratuito e de código aberto para rodar modelos, ainda em beta. Ele detecta modelos que você já baixou pelo LM Studio ou pelo Hugging Face, e também tem uma model hub que busca modelos diretamente no Hugging Face. As configurações de inferência de cada modelo são ajustadas automaticamente, o que poupa o trabalho de testar combinações de parâmetros.

Entre os recursos, o Model Arena envia um mesmo prompt para dois modelos e mostra as respostas lado a lado, para comparação. O diferencial do Unsloth é o treinamento: é possível ajustar um modelo no mesmo app em que se conversa, sem escrever código. O Data Recipes transforma PDFs, CSVs ou documentos do Word em um conjunto de dados para treino.

Segundo o próprio Unsloth, o treino fica cerca de 2x mais rápido, com 70% menos VRAM. São afirmações da empresa. O treino exige a versão safetensors do modelo, porque o GGUF serve apenas para executar. Para quem quer ir além do chat básico, o Unsloth é a opção mais indicada, e ele também lida bem com chat sobre documentos e pesquisa.

## Como funciona na prática

Exemplo: você usa o LM Studio com o Gemma 4 E4B em uma RTX 3070 e pede respostas longas. Se a resposta aparece devagar, uma explicação possível é que parte do modelo esteja fora da placa. Ao testar o KoboldCpp com o mesmo modelo, no mesmo computador, a comparação mostra se a diferença se repete na sua máquina.

Imagine agora que o modelo escolhido seja grande demais para a placa. Nesse caso, trocar de app não muda a conta: a velocidade depende de o modelo caber na GPU. Por isso, a escolha do modelo pesa tanto quanto a escolha do programa.

## Quem ganha e quem perde

Ganha quem quer velocidade e tem uma placa de vídeo capaz de carregar o modelo inteiro. O KoboldCpp também ganha quem usa apps que esperam os formatos da OpenAI, do Ollama ou do A1111, já que ele pode atender a todos ao mesmo tempo.

Ganha quem gosta do LM Studio, mas quer código aberto e um chat mais parecido com o do ChatGPT: é o caso do Jan. Ganha quem quer testar modelos novos assim que saem, porque o llama.cpp costuma chegar antes. E ganha quem quer treinar modelos ou transformar documentos em dados para treino: o Unsloth cobre esse caso.

Perde quem quer simplicidade total. O llama.cpp exige iniciar pelo PowerShell e buscar os modelos por conta própria. Quem espera uma tela moderna no Kobold Lite tende a estranhar o visual, porque o chat é antigo e a maioria dos modos é voltada a histórias.

Perde também quem baixa de um site com nome parecido. O koboldcpp.com é um site de phishing, sem nenhuma ligação com o projeto.

## O que ainda não se sabe

- A explicação para a diferença de velocidade no KoboldCpp é uma hipótese: o LM Studio teria espalhado parte do modelo pela memória RAM do sistema. O que se observa com segurança é a diferença medida, não a causa.
- O teste foi feito com uma RTX 3070, o Gemma 4 E4B, contexto de 12K e respostas longas. O resultado vale para esse recorte. Outra placa, outro modelo ou outro tamanho de contexto podem dar números diferentes.
- Os números de treino do Unsloth (2x mais rápido e 70% menos VRAM) são afirmações do próprio Unsloth. O Unsloth Desktop está em beta, então pode mudar antes da versão final.
- No LM Studio, um modelo novo depende da atualização do motor que o app traz. Antes de confiar em um modelo recém-lançado, confira se ele funciona no app que você usa.
- O Browser MCP do Jan depende da extensão do Chrome e de o servidor estar ligado nas configurações. A busca web embutida não depende da extensão, mas só traz resultados, sem agir em páginas.

## O que você pode fazer

![Quatro passos para abrir o KoboldCpp: baixar, dar dois cliques, escolher o modelo e abrir](figuras/12-o-que-voce-pode-fazer.png)

_Quatro passos para abrir o KoboldCpp: baixar, dar dois cliques, escolher o modelo e abrir_

1. Escolha um modelo que caiba na sua placa de vídeo. Resultado esperado: a velocidade passa a depender do modelo ficar na GPU, e não de parte dele ir para a memória do sistema.
2. Baixe o KoboldCpp somente pela página do projeto no GitHub do desenvolvedor LostRuins. Resultado esperado: você obtém o arquivo original, sem risco de cair em uma cópia falsa.
3. Dê dois cliques no executável do KoboldCpp. Resultado esperado: abre um launcher pequeno, pedindo que você escolha o modelo.
4. No launcher, escolha o modelo. Resultado esperado: o chat Kobold Lite abre no seu navegador.
5. No Kobold Lite, troque para o modo Instruct. Resultado esperado: o chat passa a responder como assistente de conversa, e não como gerador de histórias.
6. Faça o mesmo pedido de resposta longa no LM Studio e no KoboldCpp, com o mesmo modelo. Resultado esperado: você compara, na sua máquina, quanto tempo cada app leva para mostrar a resposta.

## Glossário

- Token: pedaço de texto que o modelo escreve. Quanto mais tokens por segundo, mais rápido a resposta aparece.
- llama.cpp: motor de código aberto que roda modelos de IA e está por trás de vários apps.
- GGUF: formato de arquivo de modelo usado pelo llama.cpp. Serve para executar o modelo, não para treiná-lo.
- Safetensors: formato de arquivo de modelo que o treino exige, segundo o Unsloth.
- VRAM: memória da placa de vídeo, onde o modelo roda mais rápido.
- GPU: processador da placa de vídeo, usado para acelerar o modelo.
- RAM: memória do sistema, mais lenta que a memória da placa de vídeo para esse trabalho.
- Contexto: quantidade de texto que o modelo considera de uma vez durante a conversa.
- Modo Instruct: modo do Kobold Lite pensado para conversas no estilo de assistente.
- MCP: padrão que permite ao modelo usar ferramentas externas, como o navegador.
- Fine-tuning: ajuste de um modelo com dados próprios, para ele aprender um comportamento novo.
- Executável: arquivo que roda o programa com um duplo clique, sem precisar de instalador.
- Servidor compatível: programa que responde no mesmo formato de outra interface, como a da OpenAI.
- Hugging Face: site que reúne modelos e arquivos de IA para download.
- Phishing: site falso que imita um original para enganar quem baixa.

## Para onde ir depois

- Teste o KoboldCpp com um modelo que caiba na sua placa e compare o resultado com o LM Studio, usando o mesmo modelo e o mesmo pedido.
- Use o modo Instruct no Kobold Lite para conversas comuns e veja a diferença em relação ao modo de histórias.
- Se quiser ir além do chat, experimente o Model Arena do Unsloth Desktop para comparar dois modelos lado a lado.
- Se gosta do LM Studio e quer código aberto, experimente o Jan e ative o Browser MCP para ver como o modelo usa o navegador.
