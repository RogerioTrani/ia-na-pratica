# Sua fatura de IA pode cair 71% no fim do mês

_2026-12-19 · noticia_

Um case publicado pela PyTorch Foundation mostra a Amazon Advertising reduzindo em 71% o custo de inference e ganhando escala com PyTorch, TorchServe e AWS Inferentia. Esta apostila pega esse número pelo avesso: explica o que é inference, por que ele mora numa camada da stack que quase ninguém escolhe, e quais peças existem nessa camada. Você vai entender o caminho do modelo treinado até a resposta ao usuário, ler a página oficial de instalação sem se perder entre Stable, Preview e plataformas de acelerador, e montar a régua de comparação que o case usa: preço por mil pedidos em cada hardware de inference disponível. No fim, dá para abrir a sua fatura, listar as opções que cada provedor oferece além do padrão e refazer o cálculo com os seus números, que é o único que vira valor fixo no fim do mês.

## Como usar esta lista

Esta lista reúne as peças que ficam entre o modelo treinado e a fatura do fim do mês. O fio que une tudo é um número publicado pela PyTorch Foundation na sua página de case studies: a Amazon Advertising reduziu o custo de inference em 71% e ganhou escala usando PyTorch, TorchServe e AWS Inferentia. Cada item abaixo é uma escolha real nessa faixa da arquitetura, e a maioria das equipes faz essa escolha por padrão, sem comparar as alternativas.

Inference é o custo de responder, não o custo de treinar. Toda vez que um usuário faz uma pergunta e o modelo devolve uma resposta, você paga por isso, e essa conta roda todos os dias, mesmo num mês em que ninguém treina nada. É por isso que um número como 71% chama atenção: ele incide sobre uma despesa recorrente, e não sobre um projeto pontual de pesquisa.

Os itens não são equivalentes entre si. Três deles são software (TorchScript, TorchServe e o backend de transporte distribuído do PyTorch 2.16), dois são hardware e ambiente de nuvem (AWS Inferentia e a lista de parceiros de nuvem), um é método de medição (o mapeamento de kernels ao nome da camada) e os últimos são caminhos de ecossistema: instalar, publicar projeto, participar da fundação e aparecer na conferência. Leia os primeiros para entender o mecanismo e os últimos para agir.

Serve para quem opera modelos em produção, para quem vai renovar contrato de nuvem e para quem já mexe em perfil de desempenho e esbarra em rastro cheio de kernel sem dono. Se você só treina modelos em ambiente de pesquisa e ainda não atende usuários, os primeiros itens são contexto e os de instalação já são utilizáveis.

- Entender o que cada peça faz no caminho entre o modelo e o usuário.
- Saber onde o 71% do case vale e onde ele não vale.
- Montar a régua de preço por mil pedidos com o seu provedor.
- Instalar o PyTorch estável na versão certa de Python e de acelerador.

Fonte: <https://pytorch.org>

## Por onde começar

Nenhum passo aqui exige a infraestrutura da Amazon. O case é o ponto de partida da conversa, não o pré-requisito dela: o método de chegar nesse número cabe em qualquer fatura, e as três perguntas que o time da Amazon teve de responder são as mesmas que o seu provedor recebe hoje.

1. Separe, na sua fatura do último mês, quanto você paga para responder pedidos ao modelo do que paga para treinar. Resultado esperado: uma linha de custo de serving isolada, que é o número que vai descer ou subir depois.
2. Escolha a tarefa que roda todo dia no seu produto, aquela com volume mais constante. Resultado esperado: uma única tarefa de referência, com volume diário estável, em vez de um的平均 de cargas heterogêneas.
3. Peça a cada provedor que atende você a lista de hardware de inference disponível além do acelerador padrão que já está no contrato. Resultado esperado: nomes concretos de chip e instância, não a categoria genérica de GPU.
4. Para cada opção da lista, peça o preço de cada mil pedidos da sua tarefa de referência. Resultado esperado: todas as opções medidas na mesma régua, com o seu volume, o que torna o percentual comparável.
5. Refaça o cálculo da sua tarefa com os números que voltaram e compare com a linha de base separada no primeiro passo. Resultado esperado: o percentual de economia virar um valor fixo esperado no fim do mês, em vez de uma promessa.
6. Antes de qualquer teste local, confirme a versão do Python do ambiente. Resultado esperado: certeza de que o ambiente atende ao piso declarado na página oficial, Python 3.10 ou mais novo.
7. Suba o PyTorch estável com o comando oficial da sua plataforma, que está na seção de instalação desta apostila, e carregue o modelo de referência. Resultado esperado: o modelo respondendo no ambiente novo, pronto para receber a sua medição.

Fonte: <https://pytorch.org>

## O caso da Amazon Advertising: menos 71% no custo de inference

![O número do case: 71% de redução no custo de inference na Amazon Advertising.](figuras/03-o-caso-da-amazon-advertising-menos-71-no.png)

_O número do case: 71% de redução no custo de inference na Amazon Advertising._

A PyTorch Foundation mantém uma lista de empresas e universidades que usam PyTorch, e nessa lista está o case da Amazon Advertising, descrito na página oficial como uma redução de 71% no custo de inference com ganho de escala, usando PyTorch, TorchServe e AWS Inferentia. É um anúncio publicado pela própria fundação, com link para leitura do case, e é o único número desta apostila que veio de um ambiente de produção real de terceiros.

O recorte é o que dá valor ao número. Ele fala de custo de servir, não de qualidade de resposta: não há nenhuma afirmação de que o modelo passou a responder melhor. A queda vem de trocar o chão onde o modelo roda e a peça que atende o usuário, não de trocar o modelo. Por isso a comparação correta é fatura com fatura, tarefa com tarefa, e não resposta com resposta.

O outro detalhe está no verbo que acompanha o número: reduzir custo e escalar. O case descreve um time que precisava crescer junto, e não só gastar menos. Isso importa na leitura, porque hardware de inference costuma entregar economia justamente quando a carga é grande e constante, e é fraco quando o volume é esporádico.

Para o leitor, o que importa na prática é o lugar de onde esse 71% saiu: uma camada que quase ninguém escolhe conscientemente. A maioria das equipes aceita o acelerador que vem no contrato e o servidor de inferência que já está rodando, e nunca pediu o preço por mil pedidos em cada alternativa disponível.

- Peças citadas nominalmente no case: PyTorch, TorchServe e AWS Inferentia.
- Onde ler: Seção de case studies do site oficial da PyTorch Foundation.
- Como reproduzir o raciocínio, não o resultado: aplique a régua de mil pedidos à sua tarefa mais constante, com os seus números.

Fonte: <https://pytorch.org>

## TorchServe

![O TorchServe fica depois do treinamento e antes da interface: recebe, chama o modelo, devo](figuras/04-torchserve.png)

_O TorchServe fica depois do treinamento e antes da interface: recebe, chama o modelo, devo_

O TorchServe é o pedaço da stack que pega um modelo já treinado e devolve resposta para o usuário final. Ele fica depois do treinamento e antes da interface: recebe a requisição, chama o modelo, devolve o resultado. Na página oficial, ele aparece como a peça que acelera o caminho para produção.

Ele importa aqui porque é uma das três peças nomeadas no case da Amazon Advertising. Quando uma equipe corta custo de inference, quase sempre está mexendo nesse camada de atendimento: quantos pedidos cabem em cada máquina, como as respostas são agrupadas, quanto o modelo fica ocioso. Duas configurações diferentes de servidor sobre o mesmo modelo podem gerar faturas muito diferentes, e nenhuma das duas está no preço da máquina.

Um exemplo para fixar: Imagine que um produto responde a perguntas sobre catálogo. O modelo é o mesmo nas duas hipóteses, mas num caso o servidor atende uma requisição por vez e, no outro, agrupa requisições antes de chamar o modelo. A conta de inference muda, e o peso dessa mudança só aparece quando você mede por mil pedidos em vez de medir por hora de máquina.

É também a peça mais fácil de escolher conscientemente, porque não exige trocar nuvem nem chip: é decisão de software e configuração. Ainda assim, o case combina as três escolhas ao mesmo tempo, o que significa que o 71% não é atribuído ao TorchServe isoladamente.

- Papel: Servir modelos treinados para o usuário final.
- Onde está no case: Citado junto de PyTorch e AWS Inferentia.
- Primeiro contato: Identificar, na sua arquitetura atual, qual componente hoje atende o modelo e responde ao usuário.

Fonte: <https://pytorch.org>

## TorchScript e a travessia do modo eager para o grafo

O modo eager é o jeito como o PyTorch roda no dia a dia de quem pesquisa: o código executa linha por linha, na ordem em que foi escrito, o que torna o ciclo de teste e depuração direto. É ótimo para descobrir se o modelo funciona e é caro para repetir a mesma resposta milhões de vezes, porque cada chamada refaz inteira a sequência de cálculos do modelo.

O TorchScript é a ponte para o outro lado. A descrição oficial fala em transitar sem atrito entre modo eager e modo grafo com o TorchScript, e é isso que ele faz: fecha a sequência de cálculos do modelo em um grafo, uma representação que deixa de ser redesenhada a cada resposta. Com o grafo montado, o servidor tem uma coisa fixa para otimizar, agendar e executar repetidamente.

Isso importa para custo porque operação em produção paga por repetição. Um grafo conhecido permite decisões que o código linha a linha não permite, e é nesse trecho que a conta de atendimento começa a descer. No case da Amazon Advertising, a queda de 71% vem do trecho em que o TorchServe assume o atendimento no hardware de inference da AWS, depois do trabalho de fechar o modelo.

A armadilha comum é tratar eager e grafo como dois mundos separados e adiar a transição para um projeto futuro. A proposta do ecossistema é justamente o contrário: desenvolver no modo eager e transicionar com o TorchScript dentro do mesmo fluxo, sem reescrever o modelo.

- Modo eager: Execução linha a linha, boa para testar e depurar.
- TorchScript: Fecha a sequência de cálculos em grafo e para de redesenhar a cada resposta.
- Ordem prática: Desenvolver e validar no eager, fechar o grafo, entregar ao servidor de atendimento.
- Cuidado: Não espere a economia do grafo sozinha; o case combina software de serviço e hardware.

Fonte: <https://pytorch.org>

## AWS Inferentia

Inferentia é o hardware de inference da AWS, e é o componente nomeado no case como parte da redução de 71%. Trata-se de um chip pensado para atender modelo, não para treiná-lo: a economia declarada depende de mover a carga de atendimento para um silicon que o provedor oferece como alternativa ao acelerador padrão.

A lição que atravessa qualquer nuvem está aí: você não escolhe só o preço da máquina, escolhe qual chip de inference está do outro lado. Dois contratos com o mesmo valor por hora podem ter silicons diferentes para a mesma tarefa, e a diferença aparece na fatura quando o volume é constante. O hardware de inference que faz a economia acontecer é justamente aquele que o provedor oferece fora do padrão que te vendem por padrão.

Um exemplo para tornar a pergunta concreta: imagine que seu produto roda hoje no acelerador que veio habilitado na conta. Antes de qualquer migração, a pergunta ao provedor é quais outras opções de hardware de inference existem para a mesma tarefa e quanto custa cada mil pedidos nelas. Só depois faz sentido falar em迁移.

O limite precisa ficar junto do número. A economia do case mora dentro da AWS, no hardware que a própria AWS oferece. Ela aparece se a sua carga já roda lá ou se você migra para lá. E não foi testada por quem escreve esta apostila: no seu produto, o caminho é uma hipótese até você medir.

- O que é: Hardware de inference da AWS, citado nominalmente no case.
- Condição de validade: Carga dentro da AWS, ou migração para lá.
- Pergunta para o seu provedor: Quais opções de hardware de inference existem além do padrão do contrato?
- Métrica para exigir: Preço de cada mil pedidos, por opção de hardware, na sua tarefa de referência.

Fonte: <https://pytorch.org>

## PyTorch 2.16 e o backend Mooncake no transporte distribuído

No dia 17 de dezembro de 2026, a PyTorch Foundation anunciou o release 2.16. Entre as mudanças listadas no anúncio está o suporte ao Mooncake em torch.distributed._transport, um backend novo de transporte distribuído. É obra de infraestrutura: o transporte distribuído é a peça que conecta várias máquinas trabalhando juntas numa mesma tarefa de treinamento.

Para quem treina em um único servidor, isso não muda nada hoje. Para quem treina em vários, muda a divisão do tempo: o treino distribuído passa boa parte do relógio trocando dados entre máquinas, e cada ganho nessa troca vira tempo que sobra para o modelo. A escalabilidade do treinamento distribuído é justamente o que o backend torch.distributed do PyTorch se propõe a entregar, em pesquisa e em produção.

O ponto de método aqui é acompanhar release notes como quem acompanha contrato. Um lançamento novo no ecossistema não significa que você deve atualizar no mesmo dia; significa que existe uma lista do que mudou, datada, e que essa lista responde perguntas antes de você abrir um chamado.

Como começar: Leia o anúncio do 2.16 no blog oficial e verifique se a sua carga tem múltiplos servidores trocando dados. Se não tem, o item fica arquivado como opção futura, e não como tarefa.

- Data do anúncio: 17 de dezembro de 2026.
- Item citado: Suporte ao Mooncake em torch.distributed._transport.
- Para quem interessa: Times que treinam em mais de um servidor.
- Onde conferir: Blog e release notes da PyTorch Foundation.

```
Mooncake support in torch.distributed._transport
```

Fonte: <https://pytorch.org>

## Performant Profiling: cada kernel com o nome completo da camada

Em 16 de dezembro de 2026 saiu um texto técnico no blog oficial com um diagnóstico conhecido de quem afina desempenho: você abre o rastro do profiler num servidor de inference e vê centenas de kernels, cada um um pedaço de cálculo executado na aceleradora, sem nenhuma dica de qual camada do PyTorch gerou aquilo. O texto apresenta a solução que amarra cada kernel ao nome completo da camada de origem, e cita explicitamente quem trabalha com SGLang, TensorRT-LLM e vLLM.

Por que isso afeta dinheiro: Otimizar sem esse mapa é escolher no escuro. Você vê que um kernel demora, mas não sabe se ele pertence a uma camada de atenção, a uma normalização ou a uma projeção, e portanto não sabe o que mudar no modelo ou na configuração. O mapa devolve a decisão ao autor do modelo, que é quem pode mexer ali.

Um exemplo para fixar: Imagine que dois terços do tempo registrado no seu rastro estão num punhado de kernels sem nome. Com o mapeamento aplicado, esses kernels passam a carregar o nome da camada, e aparece se o tempo está concentrado numa camada que roda dez vezes por pedido ou numa que roda uma vez e é cara. São diagnósticos diferentes, com correções diferentes.

Na prática, isso é pré-requisito de qualquer negociação de custo bem feita. Antes de pedir preço por mil pedidos ao provedor, você precisa saber qual parte da sua tarefa é o grosso do tempo, porque é ela que vai responder ao hardware novo.

- Data da publicação: 16 de dezembro de 2026.
- Ambientes citados no texto: SGLang, TensorRT-LLM e vLLM.
- O que muda: O rastro passa a dizer de qual camada veio cada kernel.
- Como usar: Rodar o perfil da sua tarefa de referência e só então priorizar o que otimizar.

Fonte: <https://pytorch.org>

## Nuvens com PyTorch já armado

A página oficial abre com duas portas: Instalar o PyTorch localmente ou subir instantaneamente numa das plataformas de nuvem suportadas. Existe uma lista de parceiros que oferecem PyTorch pronto, e o anúncio oficial descreve o PyTorch como bem suportado nas principais plataformas de nuvem, com desenvolvimento sem atrito e escala fácil.

Os nomes e as peças mudam de nuvem para nuvem, e essa é a informação útil. Na AWS aparecem PyTorch on AWS, Amazon SageMaker, AWS Deep Learning Containers e AWS Deep Learning AMIs; no Google Cloud, a Cloud Deep Learning VM Image e os Deep Learning Containers; no Microsoft Azure, PyTorch on Azure, Azure Machine Learning e Azure Functions. Lightning Studios e Alibaba Cloud também estão na lista, o Alibaba com o PAI, o processador PyTorch do PAI e um exemplo de job de transfer learning em um único nó.

Isso muda a sua conversa de contrato porque encurta a distância entre decidir e medir. Cada nuvem traz imagem e contêiner prontos, o que significa que você pode subir a mesma tarefa numa opção padrão e numa opção de hardware de inference sem montar ambiente do zero, e comparar as duas na régua de mil pedidos.

Um exemplo: Se seu produto roda hoje em contêiner, a comparação mais honesta é subir a mesma imagem no Deep Learning Container do provedor, sem reescrever nada, e medir ali. Se a imagem não subir, o problema é da sua stack e não do hardware, e você descobre isso antes de assinar qualquer coisa.

- AWS: PyTorch on AWS, Amazon SageMaker, AWS Deep Learning Containers, AWS Deep Learning AMIs.
- Google Cloud: Cloud Deep Learning VM Image e Deep Learning Containers.
- Microsoft Azure: PyTorch on Azure, Azure Machine Learning, Azure Functions.
- Também na lista: Lightning Studios e Alibaba Cloud PAI.
- Ação antes de renovar contrato: Conferir o que aparece habilitado no seu acordo, não o que aparece na página de marketing.

Fonte: <https://pytorch.org>

## Instalação: o piso de Python e o comando oficial

O pré-requisito vem antes de qualquer teste: a página oficial informa que a versão estável mais recente do PyTorch exige Python 3.10 ou posterior. Trata-se de um piso obrigatório: abaixo dele, a instalação não é suportada e o erro aparece em partes do ecossistema que você não espera.

O comando muda conforme o sistema operacional, o gerenciador de pacotes, a linguagem e a plataforma de computação escolhidos no seletor da página. O seletor oferece Linux, Mac e Windows; pacotes Pip, LibTorch e Source; Python e C++/Java; e plataformas CUDA 11.8, CUDA 12.6, CUDA 12.8, ROCm 6.3 e CPU. O bloco abaixo é exatamente o que a página traz para GPU com CUDA 11.8, copiado sem alteração.

Duas coisas costumam quebrar instalação e estão na página: pré-requisitos de pacotes, como numpy, que dependem do seu gerenciador, e o fato de o LibTorch existir apenas para C++. Também é possível instalar versões anteriores do PyTorch, o que salva quem precisa casar versão com uma imagem de contêiner congelada.

Se o seu hardware não aparece no seletor, a própria página aponta uma página de plataformas adicionais do PyTorch antes de você tentar forçar um comando que não é para a sua placa. Confira sempre: versão do Python, sistema, versão do driver da aceleradora e a plataforma escolhida no seletor, nessa ordem.

- Confirme Python 3.10 ou mais novo no ambiente onde vai instalar.
- Ajuste o trecho final do comando à sua plataforma, usando o seletor da página oficial.
- Verifique pré-requisitos como numpy antes de rodar o instalador.
- Rode o comando em ambiente de teste primeiro, não na máquina que atende produção.

```
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

Fonte: <https://pytorch.org>

## Stable e Preview: qual build vai para produção

A página deixa escolher entre dois builds. O Stable representa a versão mais atualmente testada e suportada do PyTorch, e a própria página diz que ela deve ser adequada para a maioria dos usuários. O Preview traz as builds mais recentes, não totalmente testadas e suportadas, geradas toda noite, e exige atenção aos pré-requisitos do seu gerenciador de pacotes.

A diferença entre os dois é risco operacional, não prestígio. Um build nightly é gerado automaticamente a cada ciclo e não passou pelo conjunto completo de testes; ele serve para verificar se uma correção chegou, para testar uma funcionalidade nova antes de sair o estável, e para reproduzir um bug com o código mais fresco disponível.

Num produto que atende gente de verdade, o estável é a escolha. O preview fica para quem pode quebrar coisa e tem como voltar: um ambiente de teste separado, com a versão anterior congelada e o procedimento de retorno já escrito antes de instalar.

Um exemplo de uso legítimo do preview: Imagine que você precisa de um comportamento anunciado no release 2.16 e o seu build estável ainda não o traz. Instalar o preview num ambiente isolado, para confirmar que o comportamento existe, é uma boa razão; instalar o preview no servidor que responde ao usuário é outra história.

- Stable: Mais testado e suportado, deve ser adequado para a maioria dos usuários.
- Preview: Builds geradas toda noite, não totalmente testadas e suportadas.
- Regra prática: Produção usa Stable; Nightly vai para ambiente isolado.
- Antes de instalar Preview, confirme pré-requisitos como numpy e tenha como voltar à versão anterior.

Fonte: <https://pytorch.org>

## Os números desta apostila e o que cada um quer dizer

Número sem unidade e sem comparação vira slogan. Cada valor abaixo vem com o que ele mede, contra o que foi medido e o que não se pode concluir dele, que é o jeito honesto de transportar o 71% do case para a sua planilha sem prometer o que ele não promete.

- 71%: queda no custo de inference da Amazon Advertising, comparada ao custo anterior do mesmo serviço, com PyTorch, TorchServe e AWS Inferentia. Não diz nada sobre qualidade de resposta nem sobre uma carga fora desse ambiente.
- Cada mil pedidos: Unidade de comparação que se exige do provedor. Coloca duas opções de hardware na mesma régua quando a tarefa tem volume constante; não substitui medida na sua carga real.
- Python 3.10: Versão mínima exigida pela versão estável mais recente do PyTorch, declarada na página oficial. É piso, não recomendação de versão.
- CUDA 11.8, CUDA 12.6, CUDA 12.8 e ROCm 6.3: plataformas de computação oferecidas no seletor de instalação, além de CPU. O comando publicado para GPU com CUDA 11.8 é o que está na seção de instalação desta apostila.
- Linux, Mac e Windows: Sistemas operacionais listados no seletor. Pip é o pacote para Python; o LibTorch existe apenas para C++.
- 2.16: número do release do PyTorch anunciado em 17 de dezembro de 2026, que traz o suporte ao Mooncake em torch.distributed._transport.
- 16 de dezembro de 2026: data da publicação sobre mapeamento de kernels de CUDA Graph ao nome completo da camada do PyTorch.
- 8 e 9 de abril de 2027: datas da PyTorch Conference Europe, em Amsterdã, na Holanda.

Fonte: <https://pytorch.org>

## Projetos hospedados pela PyTorch Foundation

A PyTorch Foundation é a casa comunitária do framework PyTorch e do seu ecossistema, funcionando como uma fundação guarda-chuva dentro da Linux Foundation. Guarda-chuva quer dizer isso: vários projetos separados compartilham governança, marca e infraestrutura de mantença, e a fundação mantém uma lista do que está hospedado.

A lista de projetos hospedados inclui PyTorch, Executorch, vLLM, DeepSpeed, Ray, Helion e Safetensors. Alguns aparecem direto no assunto desta apostila: vLLM é um servidor de inference, e é um dos ambientes citados no texto de profiling de 16 de dezembro de 2026; Executorch e Safetensors tratam de levar modelo para o dispositivo e de guardar pesos num formato portátil; DeepSpeed e Ray pertencem ao lado de escala distribuída.

Também existem bibliotecas em destaque no ecossistema, cada uma com um recorte claro: o Captum é uma biblioteca aberta e extensível para interpretabilidade de modelos construída sobre PyTorch; o PyTorch Geometric trata de dados irregulares como grafos, nuvens de pontos e variedades; o skorch é uma camada de alto nível sobre PyTorch com compatibilidade total com scikit-learn. São ferramentas de quem desenvolve e explica modelo, não de quem serve.

A utilidade prática de olhar a lista é saber onde pedir ajuda. Quando um problema é de servidor de inference, a conversa correta acontece num projeto da lista, não no repositório do framework. E quando você tem uma biblioteca interna, a lista é o mapa do espaço já ocupado.

- Projetos hospedados listados no site: PyTorch, Executorch, vLLM, DeepSpeed, Ray, Helion, Safetensors.
- Bibliotecas em destaque: Captum, PyTorch Geometric e skorch.
- Onde o assunto desta apostila mora: Servidores de inference como o vLLM e o atendimento com TorchServe.
- Primeiro passo: Identificar qual projeto da lista já cobre a dor que você está tentando resolver.

Fonte: <https://pytorch.org>

## Processo de intake e associação à PyTorch Foundation

Para quem constrói ferramenta, existe porta de entrada. O repositório da fundação no GitHub, em github.com/pytorch-fdn, define o processo de intake, que é o caminho que um projeto de código aberto percorre até ser hospedado oficialmente pela PyTorch Foundation. O arquivo existe para que a conversa não dependa de indicação pessoal: há critérios, etapas e responsáveis descritos.

Um projeto hospedado ganha credibilidade de fundação e dividem-se a mantença e a governança com outras pessoas, o que muda a vida de quem mantém uma biblioteca interna de IA e depende de uma única pessoa para ela não parar. Em troca, o projeto passa a seguir o processo, a documentação e as expectativas da comunidade que o recebe.

Para empresas, a fundação oferece um caminho de associação. Quem entra como membro tem acesso a recursos para atuar como guardião de bases de código estáveis, seguras e duradouras, e pode colaborar em treinamento, eventos locais e regionais, ferramentas abertas de desenvolvimento, pesquisa acadêmica e guias para novos usuários e contribuidores.

Um exemplo para situar: Imagine que seu time construiu uma biblioteca interna de avaliação de latência que resolve um problema comum. Antes de abrir o código num repositório órfão, ler o processo de intake responde três perguntas: o que a fundação espera do projeto, quem revisa e quanto tempo leva. Isso é decisão de arquitetura organizacional, e o caminho está publicado.

- Onde está definido o intake: Github.com/pytorch-fdn.
- O que o processo regula: Hospedagem oficial de projetos sob a PyTorch Foundation.
- A PyTorch Foundation funciona como fundação guarda-chuva dentro da Linux Foundation.
- Para empresas: Associação dá acesso a treinamento, eventos, ferramentas de desenvolvimento, pesquisa e guias de onboarding.

Fonte: <https://github.com/pytorch-fdn>

## PyTorch Conference Europe 2027

A PyTorch Conference Europe acontece nos dias 8 e 9 de abril de 2027, em Amsterdã, na Holanda, e a fundação está aceitando propostas de palestra. É o tipo de agenda que só interessa por um motivo específico: número de produção que reduz fatura vira referência de mercado quando alguém o apresenta em público, e o palco existe antes dessa referência se cristalizar.

Se a sua equipe refizer a conta da forma descrita nesta apostila, tiver o preço por mil pedidos em cada opção de hardware e medir o resultado na tarefa mais constante do produto, você tem exatamente o conteúdo que uma proposta de palestra precisa: um número, a situação em que ele vale e o método para chegar a ele. O que não sustenta submissão é número sem recorte.

Mesmo sem submeter, a agenda tem valor de planejamento: dá para trabalhar a migração de hardware de inference com prazo e com um destino onde mostrar o resultado. Equipes que operam isso em silêncio perdem a chance de definir o padrão antes das concorrentes.

Como começar: Anote as datas no calendário do time de plataforma e defina agora qual métrica você vai ter em mãos em abril de 2027. A proposta nasce da medição, e não do contrário.

- Datas: 8 e 9 de abril de 2027.
- Local: Amsterdã, Holanda.
- Aberto a propostas de palestra no momento da publicação.
- Pré-requisito prático de conteúdo: Um número medido na sua carga, com o recorte em que ele vale.

Fonte: <https://pytorch.org>

## Cuidados

O 71% é fato publicado pela PyTorch Foundation sobre a conta da Amazon Advertising; o que ele significa para o seu produto é hipótese até você medir. Essa distinção é a linha que separa usar o case como método de usá-lo como promessa.

Regra de ouro antes de confiar em qualquer número de custo: confira se a economia declarada depende de hardware que o seu provedor oferece fora do padrão que já te vendem, e se a sua carga já roda lá ou se você migra. Migração tem custo próprio, e ele não está no percentual.

O que é atribuído a quê: O case cita PyTorch, TorchServe e AWS Inferentia juntos, então a queda não pertence a nenhuma dessas peças isoladamente. Não passe um resultado de uma variante para outra, nem de um servidor de inference para outro.

- Custo de inference é diferente de custo de treinamento: separam-se na fatura e não se comparam entre si.
- Preço por hora de máquina não é preço por mil pedidos. Exija a régua do seu volume, senão a comparação é entre números de unidades diferentes.
- O recorte do case é custo de servir, não qualidade da resposta. Antes de trocar hardware, confirme que a resposta continua boa para o seu caso.
- O comando publicado é para GPU com CUDA 11.8. Usar esse index-url em CPU ou ROCm instala a combinação errada; refaça a escolha no seletor da página.
- Python 3.10 ou posterior é requisito da versão estável mais recente, não sugestão. Verifique antes de rodar.
- O build Preview é gerado toda noite e não é totalmente testado. Ele não vai para o ambiente que atende usuário.
- Confirme pré-requisitos de pacotes, como numpy, e lembre que o LibTorch só existe para C++.
- Se o seu hardware não aparece no seletor, consulte a página de plataformas adicionais do PyTorch em vez de forçar um comando.
- Peça a tabela de preço por mil pedidos por escrito, com a data e a configuração, porque a oferta de hardware de inference muda de contrato para contrato.
- Em texto de performance, separe o que veio do anúncio do que é interpretação sua: quem vai assinar a decisão precisa saber de onde veio cada número.
- Onde entra revisão humana: Qualquer mudança de hardware ou de versão em produção deve ser validada por alguém que conhece a tarefa de referência antes de virar padrão do time.

Fonte: <https://pytorch.org>

## Glossário

- Inference: Rodar o modelo treinado para responder a um pedido de usuário, em oposição a treiná-lo.
- Custo de inference: O que você paga pelo atendimento do modelo, a conta que roda todo dia mesmo sem treinamento.
- Modo eager: Jeito padrão do PyTorch, que executa o código linha por linha.
- Grafo: O roteiro de cálculo do modelo fechado numa estrutura pronta, que deixa de ser remontada a cada resposta.
- TorchScript: A peça que transita entre o modo eager e o modo grafo.
- TorchServe: O servidor que pega o modelo treinado e devolve resposta ao usuário.
- AWS Inferentia: Hardware de inference da AWS, pensado para atender modelo em vez de treiná-lo.
- Kernel: Um pedaço de cálculo executado na aceleradora.
- Rastro (trace): O registro de execução que o profiler produz, com os kernels e o tempo de cada um.
- Profiler: A ferramenta que coleta o rastro para mostrar onde o tempo é gasto.
- CUDA: Plataforma de computação da NVIDIA oferecida no seletor de instalação em 11.8, 12.6 e 12.8.
- ROCm: Plataforma de computação alternativa listada no seletor de instalação, na versão 6.3.
- Backend de transporte: A peça que move dados entre várias máquinas trabalhando juntas.
- Build nightly (Preview): Versão gerada automaticamente toda noite, sem teste completo.
- Contêiner e imagem: Pacote com ambiente pronto, oferecido pelos parceiros de nuvem para subir sem montar tudo.
- AMI: Imagem pronta de máquina na AWS, citada entre os recursos de Deep Learning AMIs.
- Umbrella foundation (fundação guarda-chuva): fundação que hospeda vários projetos sob uma governança única; a PyTorch Foundation fica dentro da Linux Foundation.
- Intake: Processo pelo qual um projeto de código aberto passa até ser hospedado oficialmente pela fundação.

Fonte: <https://pytorch.org>

## Para onde ir depois

A ordem abaixo acompanha o caminho que o próprio case percorre: entender a despesa, medir as alternativas, preparar o ambiente, e só então mexer em produção.

- Leia o case da Amazon Advertising na seção de case studies do site oficial, para ver o formato de anúncio que sustenta um número como esse.
- Abra o anúncio do release 2.16, de 17 de dezembro de 2026, e as release notes, e marque o que toca a sua carga, começando pelo suporte ao Mooncake em torch.distributed._transport.
- Leia o texto de 16 de dezembro de 2026 sobre mapeamento de kernels ao nome completo da camada antes do seu próximo round de ajuste de desempenho.
- Monte o comando de instalação no seletor da página oficial para o seu sistema e a sua plataforma de computação, e teste em ambiente isolado.
- Peça a cada provedor que atende você a lista de hardware de inference fora do padrão do contrato e o preço de cada mil pedidos na sua tarefa de referência.
- Consulte os projetos hospedados pela fundação, como vLLM, DeepSpeed, Ray, Executorch, Helion e Safetensors, para saber onde cada problema de produção é discutido.
- Se você mantém biblioteca interna, leia o processo de intake em github.com/pytorch-fdn antes de abrir o código num repositório órfão.
- Use os recursos de aprendizado do site, como Tutorials, Learn the Basics, PyTorch Recipes, Docs e Resources, para fechar lacuna de conceito.
- Agende no calendário do time a PyTorch Conference Europe, nos dias 8 e 9 de abril de 2027, em Amsterdã, e avalie submeter uma proposta com o número que você medir.
- Refaça este ciclo a cada renovação de contrato: a oferta de hardware de inference e o preço por mil pedidos mudam, e a régua que você montou hoje vale para a próxima conversa.

Fonte: <https://pytorch.org>

## Além do vídeo

- Salesforce aparece na lista de quem usa PyTorch, com trabalho em estado da arte de NLP e aprendizado multi-tarefa.
- Stanford University aparece na mesma lista, pelo uso da flexibilidade do PyTorch para pesquisar novas abordagens algorítmicas com eficiência.
- A PyTorch Foundation mantém um programa de Embaixadores, com um balanço de comunidade publicado em 16 de dezembro de 2026, e um prêmio a contribuidores (Contributor Award).
- Existe PyTorch Certification na área de aprendizado do site, para quem quer formalizar o domínio do framework.
- A fundação lista um Cloud Credit Program entre as opções disponíveis para quem participa.
- Working Groups e Meeting Calendar compõem a área de comunidade, onde grupos de trabalho se reúnem por tema.
- A página mantém canais de comunidade em Slack e Discord, além de fóruns e developer resources.
- O ecossistema é descrito como um conjunto rico de ferramentas e bibliotecas que cobre visão computacional, NLP e outras áreas.
