# LM Studio: você descobre se o modelo cabe antes do download

_2027-01-01 · reportagem_

A memória do computador decide qual modelo de IA aberto roda na sua máquina, e esta lista mostra como ler essa conta antes de baixar qualquer arquivo. Você vai saber medir RAM e VRAM, reconhecer a faixa de hardware que corresponde ao seu trabalho, baixar um arquivo Q4 compatível e abrir o primeiro modelo pelo terminal do Ollama ou pela janela do LM Studio. A leitura explica também o peso da janela de contexto em documento longo e a diferença entre o resultado local e os modelos pagos da OpenAI e da Anthropic. No fim da apostila você consegue dizer se a resposta lenta é o modelo dividindo camadas com a RAM do sistema ou se chegou a hora de trocar a placa.

## Como usar esta lista

![A ordem da decisão: memória, modelo que cabe na máquina, programa que instala tudo](figuras/01-como-usar-esta-lista.png)

_A ordem da decisão: memória, modelo que cabe na máquina, programa que instala tudo_

A lista abaixo segue a ordem em que a decisão acontece: primeiro a memória que existe na máquina, depois o modelo que cabe nela, por último o programa que instala tudo e abre a conversa. Os três pontos obedecem à mesma regra, vale para o terminal do Ollama e vale para a janela do LM Studio.

Serve para quem paga mensalidade de assistente e quer saber o que dá para tirar do plano, para quem precisa manter documento sensível fora de servidor de terceiros e para quem quer montar um piloto sem pedir verba nova. Também serve para quem abriu um modelo e viu a resposta chegar em câmera lenta: a explicação está na divisão de camadas entre a placa e a RAM.

Cada item diz o que a faixa de hardware entrega, quais modelos ela carrega e por onde começar. As quatro primeiras configurações valem para PCs com Windows ou Linux. O Mac com chip Apple tem conta própria, porque processador e placa dividem a mesma memória.

- CPU moderna, 16 GB de RAM e SSD com pelo menos 20 GB livres, sem placa dedicada: modelos de 1B a 4B, com respostas lentas.
- 16 GB de RAM e GPU com 8 GB de VRAM: modelos de 7B a 8B em Q4, inteiros na placa.
- 32 GB de RAM, SSD de 1 TB e GPU com 12 GB a 16 GB de VRAM: modelos de 12B a 14B em Q4 e janelas de contexto maiores.
- 64 GB de RAM e 24 GB de VRAM: modelos de 27B a 32B em quantização agressiva.
- Mac com Apple Silicon: 16 GB de memória unificada é o mínimo confortável, e 24 GB ou 32 GB abrem espaço para modelos maiores.

## Por onde começar

1. Anote quantos GB de RAM o sistema tem e quantos GB de VRAM a placa de vídeo tem. Resultado esperado: você consegue dizer em qual faixa da lista o seu PC está, antes de escolher qualquer arquivo.
2. Reserve ao menos 20 GB livres no SSD, espaço onde os modelos ficam guardados. Resultado esperado: sobra lugar para guardar mais de um modelo e trocar entre eles.
3. Instale um dos dois caminhos: lmstudio.ai para trabalhar em interface gráfica, ollama.com para trabalhar no terminal. Resultado esperado: no Windows, o instalador do Ollama conclui sem pedir permissão de administrador.
4. Baixe um arquivo Q4 pequeno. No LM Studio a área de descoberta avisa se o modelo cabe na memória antes do download; no terminal, o comando ollama run llama3.2:3b baixa o arquivo e abre a conversa. Resultado esperado: a primeira resposta chega sem nenhum dado sair do seu computador.
5. Mande uma tarefa que já está na sua fila: resuma um documento, traduza um texto que você precisa entregar nesta semana e revise um e-mail real. Resultado esperado: você sabe se a resposta serve antes de gastar em peça nova.
6. Encerre a sessão com /bye. Resultado esperado: a conversa fecha e o arquivo do modelo continua no SSD para a próxima rodada.

## O que é rodar IA local

Rodar IA local é baixar um modelo de linguagem aberto e executar tudo no próprio computador. O trabalho sai do processador, da RAM e, quando existe, da placa de vídeo. Feito o download, a conversa continua funcionando sem internet nenhuma, e os modelos abertos dispensam assinatura de ChatGPT ou de Claude.

O interesse nesse caminho tem duas origens: cortar a mensalidade e manter documento sensível fora de servidor de terceiros. A pesquisa TIC Domicílios 2025, do Cetic.br, estimou que 32% dos usuários de internet no Brasil já usam esse tipo de tecnologia, cerca de 50 milhões de pessoas com 10 anos ou mais. O número mede uso de IA por quem está conectado e não diz quantas dessas pessoas rodam o modelo na própria máquina.

A lista de uso é prática: chat, resumo de documento, tradução e código leve. Quem constrói produto com isso ganha rascunho, revisão e explicação de código no mesmo lugar. O resultado local não se equipara aos modelos pagos da OpenAI e da Anthropic, que rodam em data center com potência que nenhum desktop entrega.

A troca é mensalidade por controle da máquina. Processar no PC reduz a exposição do dado a servidores externos, o que não significa blindagem: segurança absoluta não vem junto com o download.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## A conta de memória: RAM, VRAM, quantização e janela de contexto

Para IA local, o limite está na memória, e não na velocidade do chip gráfico. Quatro conceitos explicam a conta inteira, e é a combinação deles que separa uma experiência útil de uma frustrante.

A RAM é a memória principal do computador: carrega o sistema, os programas e a parte do modelo que não coube na placa de vídeo. A VRAM é a memória própria da GPU. Quanto maior a VRAM, mais camadas do modelo ficam na placa e mais rápida sai a resposta.

Quantizar é comprimir o modelo: cada peso fica guardado com menos bits. As versões em 4 bits, chamadas de Q4, ocupam cerca de um quarto do tamanho original e têm perda pequena de qualidade em tarefas gerais. Por isso o primeiro download deve ser Q4: você baixa menos, carrega mais rápido e testa o PC antes de investir em arquivo grande.

A janela de contexto é o volume de texto que o modelo mantém durante a conversa. Documento longo consome memória além do arquivo que você baixou, e é assim que o computador abre o modelo e fica sem fôlego no meio do texto. Reserve folga de memória quando o trabalho envolver documento grande.

Quando o modelo não cabe inteiro na VRAM, o Ollama divide as camadas entre a GPU e a RAM. O modelo abre, e a geração de texto desacelera na medida em que mais camadas ficam no processador. Leia a lentidão como informação sobre onde o modelo está morando, não como veredito sobre a placa.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## CPU moderna, 16 GB de RAM e SSD com 20 GB livres, sem placa de vídeo dedicada

É a faixa de teste, e ela existe para responder a uma pergunta barata: o que o meu PC comum consegue carregar? Dá para começar sem GPU dedicada, desde que o processador seja moderno e o SSD tenha pelo menos 20 GB livres. Os modelos ficam guardados nesse espaço, então o disco é o que permite manter mais de um arquivo.

Nessa configuração os modelos abrem e a resposta chega mais lenta, porque parte do modelo desce para a RAM do sistema e o processador assume o serviço. A lentidão aqui é comportamento esperado da faixa, e não defeito do modelo nem do programa.

Escolha esta faixa quando você quer validar o fluxo inteiro, do download à tarefa real, antes de qualquer compra. É com esse PC comum que o teste começa.

- O que roda: Modelos de 1B a 4B, sigla para bilhões de parâmetros, com respostas lentas.
- Como começar: No terminal, o comando ollama run llama3.2:1b chama a versão mais leve e ollama run llama3.2:3b sobe o degrau seguinte; na interface gráfica, a área de descoberta avisa se o arquivo cabe antes do download.
- Limite da faixa: Com 8 GB de RAM, só os menores modelos abrem e o sistema fica sem margem.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## 16 GB de RAM e GPU com 8 GB de VRAM

![Com 8 GB de VRAM, o salto sai dos modelos de até 4B para os de 7B a 8B em Q4](figuras/06-16-gb-de-ram-e-gpu-com-8-gb-de-vram.png)

_Com 8 GB de VRAM, o salto sai dos modelos de até 4B para os de 7B a 8B em Q4_

Essa é a porta de entrada útil. Com 16 GB de RAM e uma placa de 8 GB de VRAM, os modelos de 7B a 8B em Q4 cabem inteiros na placa, e é nessa faixa que a resposta passa a servir para escrita e para dúvida técnica do dia a dia.

O salto concreto é sair dos modelos de até 4B e entrar no Llama 3.1 8B e no Qwen3 8B, que ficam carregados na placa em vez de dividir trabalho com a RAM do sistema. Com mais memória na placa, sobem mais camadas para ela e a resposta sai mais rápida.

A fluência em português muda de modelo para modelo, então a medição tem de ser na sua tarefa. Mande revisar um e-mail real e veja se atende antes de qualquer compra: o que pesa é a sua tarefa, não o tamanho do catálogo.

Montar esse piloto não exige verba nova para quem já tem a máquina. Para quem só resume, traduz e revisa, é a configuração que permite cortar a mensalidade sem perder o serviço.

- O que roda: Modelos de 7B a 8B em Q4, inteiros na VRAM.
- Começo recomendado: Um Q4 que o LM Studio marcar como compatível, depois de medir a máquina com o Llama 3.2 3B.
- Fica de fora: Documento longo, que pede janela de contexto maior e continua melhor no plano pago.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## 32 GB de RAM, SSD de 1 TB e GPU com 12 GB a 16 GB de VRAM

Para upgrade, o melhor equilíbrio começa aqui. A configuração junta 32 GB de RAM, SSD de 1 TB e uma placa com 12 GB a 16 GB de VRAM, e o ganho aparece em dois lugares ao mesmo tempo: entram modelos de 12B a 14B em Q4 e abre-se espaço para janelas de contexto maiores.

Janela de contexto maior é o que muda a rotina de quem trabalha com documento. O modelo passa a segurar mais texto da conversa e do arquivo sem cortar o conteúdo no meio, coisa que a faixa de 8 GB de VRAM não entrega com a mesma folga.

O SSD de 1 TB acompanha a lógica do disco: cada modelo é um arquivo, e quem testa faixas diferentes precisa de lugar para mantê-los instalados.

- O que roda: Modelos de 12B a 14B em Q4, com janela de contexto maior.
- Quando escolher: Quando o trabalho real já passou pela faixa de 8 GB de VRAM e a limitação apareceu no tamanho do documento ou no tempo de resposta.
- Como começar: Repita o teste de valor com o mesmo e-mail real e o mesmo documento, para comparar a resposta com a da faixa anterior.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## 64 GB de RAM e 24 GB de VRAM

É o topo da escala descrita para desktop: 64 GB de RAM e 24 GB de VRAM carregam modelos de 27B a 32B, em compressão agressiva. Nessa altura a máquina deixa de ser teste e passa a ser ferramenta de trabalho.

Compressão agressiva é a condição que faz um modelo desse tamanho caber na placa, o que reforça a regra do resto da lista: o número de parâmetros só significa alguma coisa junto da quantização e da janela de contexto usadas no teste.

Antes de mirar essa faixa, confirme que a tarefa travou em 12 GB a 16 GB de VRAM. O upgrade se justifica quando a lentidão trava o trabalho real, e não quando o catálogo parece pequeno.

- O que roda: Modelos de 27B a 32B em quantização agressiva.
- Quando escolher: Depois de medir o gargalo nas faixas anteriores com tarefa real.
- Custo: É a faixa mais cara da lista e depende de placa e fonte dimensionadas para ela.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## Mac com Apple Silicon: a conta é a memória unificada

Em Mac com chip Apple, o processador e a placa dividem a mesma memória unificada. A conta deixa de ser VRAM separada e passa a ser o total do aparelho, o que muda a leitura de todos os números acima.

Por isso 16 GB é o mínimo confortável nessas máquinas. Com 24 GB ou 32 GB há espaço para modelos maiores, porque a mesma memória atende sistema, placa e modelo ao mesmo tempo.

Nos computadores com placa integrada vale o contrário: a placa divide memória com o sistema e não substitui uma placa dedicada. A exceção é justamente o desenho dos chips da Apple.

- O que roda: O LM Studio funciona em Mac com Apple Silicon, e o Ollama funciona no macOS.
- Como começar: Instale o programa, confira o total de memória unificada do aparelho e trate esse número como a sua VRAM.
- Limite: Parte dessa memória já está comprometida com o sistema, então reserve folga para a janela de contexto.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## Qual placa de vídeo comprar: mais VRAM ganha do chip novo

![Mais VRAM rende mais para IA local: 8 GB, 12 GB e os 16 GB da GeForce RTX 5060 Ti](figuras/10-qual-placa-de-video-comprar-mais-vram-ga.png)

_Mais VRAM rende mais para IA local: 8 GB, 12 GB e os 16 GB da GeForce RTX 5060 Ti_

Entre duas placas, a de mais VRAM costuma render mais para IA local, mesmo sendo de geração anterior. Uma GPU nova de 8 GB pode ir melhor em jogo e carregar menos modelo que uma de 12 GB. A marca da placa pesa menos que a quantidade de VRAM.

A GeForce RTX 3060 de 12 GB virou referência de entrada por combinar essa memória com suporte a CUDA, a plataforma da NVIDIA, inclusive no mercado de usadas. Placas de 16 GB, caso da GeForce RTX 5060 Ti nessa versão, ampliam a folga para modelos de 14B.

A placa não precisa ser NVIDIA para o primeiro modelo local rodar. A maior parte dos programas de IA local é otimizada para CUDA, e isso simplifica a instalação. Quem tem AMD Radeon no Windows ou no Linux também roda, com o driver ROCm v7, e nesse caminho a configuração pede um pouco mais de paciência na conferência de driver.

Imagine que a sua escolha está entre uma RTX 3060 de 12 GB usada e uma placa de 8 GB recém-lançada, no mesmo orçamento. Para carregar modelo inteiro na placa, a decisão se resolve pelo número de 12 GB, desde que a RAM do sistema acompanhe.

- VRAM: 12 GB é o alvo mínimo para o upgrade fazer diferença, e 16 GB dão mais tempo de uso.
- RAM do sistema: Manter 8 GB de RAM anula parte do ganho da placa nova.
- Estado e procedência: Em placa usada, confira garantia e histórico de uso.
- Fonte e gabinete: Confira potência da fonte, conectores de energia e espaço físico dentro da máquina.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## Llama 3.2 3B

É o menor dos três primeiros caminhos do catálogo do Ollama: modelo da Meta, com cerca de 2 GB. Serve exatamente para o que o nome indica, medir a máquina sem esperar um download de horas.

Como ele abre até num PC sem placa dedicada, é o arquivo certo para a primeira rodada de testes: resumo curto, tradução rápida, uma dúvida técnica. A partir da resposta você estima o comportamento das faixas maiores no mesmo hardware.

- Fabricante e tamanho: Modelo da Meta, cerca de 2 GB no catálogo do Ollama.
- Quando escolher: Primeiro download em PC sem placa dedicada, ou teste de compatibilidade antes de subir para 7B.
- Como começar: Digite ollama run llama3.2:3b e pressione Enter; o programa baixa o arquivo e abre a conversa. Em PC mais modesto, use ollama run llama3.2:1b, e feche com /bye.

Fonte: <https://ollama.com>

## Qwen3 4B

Modelo da Alibaba com cerca de 2,5 GB, também listado no catálogo do Ollama como ponto de partida compacto. Fica na mesma faixa de tamanho dos testes iniciais e serve para comparar qualidade de resposta com a de outros modelos do mesmo porte.

A comparação entre modelos do mesmo tamanho é o que revela a diferença de fluência em português, que varia de modelo para modelo. Dois arquivos de cerca de 2,5 GB podem entregar textos bem diferentes na mesma tarefa.

Como sempre, o critério é a sua fila de trabalho: mande o mesmo pedido de resumo para cada um e confira qual resposta você aceitaria sem reescrever.

- Fabricante e tamanho: Modelo da Alibaba, cerca de 2,5 GB no catálogo do Ollama.
- Quando escolher: Segunda rodada de teste, para comparar qualidade com modelos de porte parecido.
- Como começar: Pesquise o nome do modelo na área de descoberta do LM Studio, que indica se ele cabe na sua memória antes do download.

Fonte: <https://ollama.com>

## Gemma 3 4B

Modelo do Google com cerca de 3,3 GB, o maior dos três primeiros caminhos, e o único deles que aceita texto e imagem. É a opção para quem precisa descrever um print, ler um gráfico ou trabalhar com material visual junto do texto.

O peso extra de cerca de 3,3 GB ainda cabe na faixa de teste, sem placa dedicada, com resposta mais lenta. A diferença de velocidade em relação ao arquivo de 2 GB é o preço do porte maior nesse hardware.

Serve também como referência de comparação: se a resposta visual interessa ao seu trabalho, este é o teste que responde com o seu próprio arquivo.

- Fabricante e tamanho: Modelo do Google, cerca de 3,3 GB no catálogo do Ollama.
- Recurso: Aceita texto e imagem.
- Quando escolher: Quando a tarefa envolve material visual além do texto.
- Como começar: Pesquise pelo nome na área de descoberta do LM Studio e confira o aviso de compatibilidade antes do download.

Fonte: <https://ollama.com>

## Ollama

O Ollama é o caminho de terminal. Funciona no Windows, no macOS e no Linux, chama o modelo pela linha de comando e não exige chave de API, aquele código de acesso que o serviço entrega. Ele resolve o download e a execução do modelo, e os arquivos ficam no SSD, o que torna o espaço livre o fator que permite guardar mais de um modelo.

O programa também é o exemplo citado da divisão de camadas: quando o modelo não cabe inteiro na VRAM, o Ollama reparte as camadas entre a placa e a RAM, e o texto desacelera. Aceita placas AMD Radeon no Windows e no Linux, com o driver ROCm v7.

Para IA local ele é o caminho mais direto de quem trabalha no terminal e o mais rápido para testar um modelo novo, porque o comando único baixa, carrega e abre a conversa na mesma janela.

- Instale o programa: Baixe o instalador no site oficial, ollama.com; no Windows ele não exige permissão de administrador, o que facilita a vida em máquina de trabalho.
- Libere espaço: Reserve ao menos 20 GB no SSD para os arquivos dos modelos.
- Abra o terminal: No Windows, use o PowerShell ou o Prompt de Comando.
- Rode o primeiro modelo: Digite ollama run llama3.2:3b e pressione Enter; o programa baixa o arquivo e abre a conversa na mesma janela.
- Em PC mais modesto, use ollama run llama3.2:1b, a versão de 1 bilhão, também listada no catálogo.
- Encerre a sessão: Digite /bye.

```
ollama run llama3.2:3b
ollama run llama3.2:1b
/bye
```

Fonte: <https://ollama.com/download/windows>

## LM Studio

![Na área de descoberta, o app diz se o modelo cabe na memória antes do download](figuras/15-lm-studio.png)

_Na área de descoberta, o app diz se o modelo cabe na memória antes do download_

O LM Studio faz o mesmo trabalho do terminal em janela de programa, com interface gráfica de verdade, chat pronto e API local embutida. Roda em Mac com Apple Silicon, no Windows e no Linux, e é a rota recomendada para quem não quer linha de comando no primeiro contato.

A área de descoberta resolve a dúvida que trava quase todo iniciante: você busca o modelo pelo nome e o app indica se ele cabe na memória do computador antes do download. A máquina informa o limite sem esperar uma transferência de horas.

Em processadores x64, o app exige suporte à instrução AVX2, um recurso de cálculo do próprio chip, então essa é a primeira checagem de compatibilidade antes de instalar. O site libera o LM Studio para Windows na versão 0.4.32, build 3, para arquitetura x86.

Depois que o modelo carrega, o chat abre na mesma interface e a API local fica disponível para o seu script consultar o modelo. O modelo fica na sua máquina, sem chave de acesso e sem mensalidade.

- Instale o LM Studio: Baixe a versão do seu sistema no site oficial, lmstudio.ai.
- Busque o modelo: Acesse a área de descoberta e pesquise pelo nome.
- Confira a compatibilidade: O app indica se o modelo cabe na memória do computador antes do download.
- Prefira versões Q4: Para o primeiro teste, escolha arquivos quantizados em 4 bits.
- Carregue e converse: Depois do download, selecione o modelo e inicie o chat.
- Consulte por script: A API local já vem embutida no app.

Fonte: <https://lmstudio.ai/download>

## Cuidados

Antes de confiar no resultado e antes de gastar, vale separar o que é fato medido da sua máquina do que é expectativa de catálogo. Os quatro pontos abaixo são os que mais aparecem como surpresa em teste de IA local.

- O resultado local não se equipara aos modelos pagos da OpenAI e da Anthropic, que rodam em data center com potência que nenhum desktop entrega.
- Processar no seu PC reduz a exposição do dado a servidores externos, mas isso não garante 100% de segurança em documento sensível.
- Use as versões oficiais dos programas e baixe modelos de catálogos reconhecidos, como os do Ollama e do LM Studio.
- Reserve memória para a janela de contexto: documento longo consome memória além do tamanho do arquivo baixado.
- Com 8 GB de RAM, só os menores modelos abrem e o sistema inteiro fica sem folga.
- No LM Studio em processador x64, o chip precisa ter suporte à instrução AVX2; sem isso a instalação não resolve o seu caso.
- No Ollama, placa AMD Radeon exige o driver ROCm v7 no Windows e no Linux, e a conferência de driver pede mais paciência.
- Ao comprar placa usada, confira garantia e histórico de uso, além de potência da fonte, conectores de energia e espaço físico no gabinete.
- Mantenha 8 GB de RAM com uma placa nova de 12 GB e parte do ganho da placa se perde.
- A fluência em português varia entre modelos: teste com um e-mail real da sua fila antes de qualquer upgrade.
- Resposta lenta é sinal de camadas na RAM do sistema, e não necessariamente de placa fraca. O upgrade se justifica quando a lentidão trava o trabalho real.

Fonte: <https://exame.com/tecnologia/examelab/como-rodar-ia-local-sem-pagar-chatgpt-ou-claude-o-que-seu-pc-precisa-ter/>

## Glossário

- API local: Interface embutida no LM Studio que permite a um script consultar o modelo rodando na mesma máquina.
- AVX2: Conjunto de instruções de cálculo do processador, exigido pelo LM Studio em máquinas x64.
- CUDA: Plataforma de computação da NVIDIA, otimizada pela maior parte dos programas de IA local.
- Camada: Fatia do modelo que o programa distribui entre a placa de vídeo e a RAM do sistema.
- Chave de API: Código de acesso que um serviço entrega para liberar chamadas ao modelo.
- GPU: Placa de vídeo, o chip gráfico que carrega a VRAM.
- Janela de contexto: Volume de texto que o modelo mantém durante a conversa.
- Parâmetro (B): Unidade de tamanho do modelo; 1B significa 1 bilhão de parâmetros, e a lista usa de 1B a 32B.
- Peso: Número ajustado no treinamento do modelo, que a quantização passa a guardar com menos bits.
- Q4: Versão do modelo comprimida em 4 bits, com cerca de um quarto do tamanho original e perda pequena de qualidade em tarefas gerais.
- Quantização: Compressão que representa os pesos do modelo com menos bits.
- RAM: Memória principal do computador, que carrega sistema, programas e a parte do modelo que não coube na placa.
- ROCm v7: Driver da AMD que habilita placas Radeon no Ollama para Windows e Linux.
- SSD: Armazenamento onde os arquivos dos modelos ficam guardados.
- TIC Domicílios 2025: Pesquisa do Cetic.br que estimou em 32% a fatia de usuários de internet no Brasil que já usa esse tipo de tecnologia.
- VRAM: Memória da placa de vídeo; quanto mais camadas do modelo couberem nela, menor costuma ser a necessidade de recorrer à RAM do sistema.

## Para onde ir depois

Amanhã dá para fechar a decisão com o que você já tem na mesa. O piloto cabe em 16 GB de RAM e uma placa de 8 GB de VRAM, sem pedir verba nova, e o teste de valor é o que transforma a dúvida em número.

- Comece pelo caminho sem terminal: instale o LM Studio e use a área de descoberta para baixar um Q4 marcado como compatível.
- Feche nesse modelo o resumo e a tradução que você precisa entregar nesta semana, e registre o tempo de resposta.
- Rode o mesmo e-mail real em dois modelos de porte parecido e compare a fluência em português.
- Corte a mensalidade de quem só resume, traduz e revisa, e deixe o plano pago para o documento longo, que pede janela maior.
- Se a resposta chegou lenta, abra o arquivo na faixa de 1B ou 3B antes de culpar a placa, e veja quantas camadas ficaram na RAM do sistema.
- Ao orçar upgrade, use 12 GB de VRAM como alvo mínimo, 16 GB para durar mais, e confira RAM do sistema, procedência da placa, fonte e gabinete antes de pagar.

Fonte: <https://lmstudio.ai>

## Além do vídeo

- Datas do guia de referência: publicado em 30 de dezembro de 2026, com versão original de outubro de 2026.
- Resposta das perguntas frequentes de que os requisitos variam conforme o tamanho do modelo e a janela de contexto.
- Observação de que a memória do SSD aparece pouco nas orientações de hardware e decide quantos modelos cabe guardar.
