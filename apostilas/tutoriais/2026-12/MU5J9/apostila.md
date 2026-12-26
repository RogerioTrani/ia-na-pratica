# Open WebUI responde no seu PC com a internet desligada

_2026-12-26 · tutorial_

Esta apostila monta, passo a passo, um chat de IA que roda na sua máquina: o Open WebUI como interface no navegador e um servidor de modelos atendendo ao lado dela. Depois de ler, você sabe escolher entre as rotas de subida (pacote do Python, uvx em ambiente isolado, Docker ou aplicativo de mesa), decidir a etiqueta da imagem, provar o modelo local no terminal antes de mexer na interface, apontar para um Ollama de outra máquina, conectar uma API externa, liberar a placa de vídeo, escolher a pasta dos dados e ligar agentes e base de conhecimento. O teste final corta a internet externa e confirma a resposta na porta 8080, ou na 3000 pelo container, com modelo e serviços locais já baixados e preparados. Cada passo traz a ação, o resultado esperado e o comando pronto para copiar. Você também aprende onde estão as armadilhas: porta ocupada, etiqueta móvel, imagem que depende de serviço externo e variável que fecha uma saída mas não fecha todas.

## O que você terá no fim

No fim do percurso você tem um chat de IA aberto no navegador do seu computador, em http://localhost:8080, com a resposta vindo de um modelo instalado na sua máquina. Quem atende na porta 8080 é o Open WebUI, a interface. Quem gera o texto é o servidor de modelos, no caso o Ollama. Se você subir pelo container, a mesma interface aparece em http://localhost:3000.

Você vai saber instalar por quatro rotas alternativas entre si, escolher a etiqueta da imagem do container com consciência do peso e das dependências que ela traz, provar que o modelo responde antes de culpar a interface, apontar para um Ollama em outra máquina, conectar uma API compatível com OpenAI, liberar a placa de vídeo para o container, escolher a pasta onde conversas e ajustes ficam, ligar agentes e espelhar pastas na base de conhecimento. E vai conseguir refazer o teste que dá sentido à configuração: internet externa desligada, pergunta nova digitada, resposta saindo do disco.

A continuidade sem internet é uma condição, não uma promessa automática: ela vale com o modelo de chat e os serviços locais já baixados e preparados, e não cobre API externa, agente, busca web e autenticação que dependem de rede. A versão estável registrada para esta montagem é a v0.14.3, publicada em 18/12/2026, porque as etiquetas móveis de imagem acompanham o código da branch e mudam depois do lançamento.

Fonte: <https://github.com/open-webui/open-webui>

## Como isso funciona: a interface, o servidor de modelos e as portas

![Interface, rota e servidor de modelos: a plataforma recebe modelos e não é o modelo em si.](figuras/02-como-isso-funciona-a-interface-o-servido.png)

_Interface, rota e servidor de modelos: a plataforma recebe modelos e não é o modelo em si._

O repositório do Open WebUI se descreve como uma plataforma self-hosted, extensível e construída para rodar inteiramente offline. A plataforma é a camada que recebe modelos, e não o modelo em si. As portas de entrada documentadas são o Ollama rodando na sua máquina, APIs compatíveis com OpenAI (locais ou de nuvem) e agentes conectados pelo Agent Client Protocol, o ACP. Entender essa separação é o que evita a maioria dos erros: quando a tela fica muda, o problema pode estar na interface, no servidor de modelos ou na rota entre os dois.

Cada peça tem seu endereço. A interface atende na porta 8080. A linha de Docker publicada no repositório expõe a porta 3000 da máquina ligada à 8080 de dentro do container, então o navegador usa 3000 e o programa continua escutando 8080 dentro do container. O Ollama, por padrão, escuta apenas o endereço local, na porta 11434. Quem hospeda controla a infraestrutura, mas o endpoint do modelo pode ser remoto: interface local não garante, sozinha, resposta local.

Esse é o tamanho do projeto na consulta de 25/12/2026: 162,1 mil estrelas e 22.466 commits no histórico. O que esse número significa é volume de manutenção e comunidade acompanhando o código. O que ele não diz é nada sobre qualidade de resposta, consumo de disco ou se a sua máquina dá conta do modelo que você escolheu, isso só aparece no teste da sua configuração.

Para isolar de vez o ponto de falha, o repositório do Ollama documenta a API REST local: a mesma pergunta que entra no chat pode ser enviada direto ao servidor de modelos, sem interface nenhuma. É assim que você prova que o modelo está vivo antes de tocar em qualquer ajuste do Open WebUI. Copie a chamada abaixo e rode no terminal da máquina onde o Ollama está instalado.

```
curl http://localhost:11434/api/chat -d '{
  "model": "gemma4",
  "messages": [{
    "role": "user",
    "content": "Why is the sky blue?"
  }],
  "stream": false
}'
```

Fonte: <https://github.com/ollama/ollama>

## Antes de começar: o que cada rota exige

As rotas são caminhos alternativos que levam ao mesmo resultado. Pacote do Python, uvx em ambiente isolado, container com Docker e aplicativo de mesa resolvem a mesma coisa, e você escolhe um. Cada rota cobra uma dependência diferente, e a escolha muda inclusive o que precisa existir na máquina antes do primeiro acesso.

A rota sem terminal é o aplicativo de mesa: ele instala e inicia uma cópia local do Open WebUI e abre o chat dentro da própria janela, sem aba de navegador. Isso não elimina a configuração do provedor de modelos nem a escolha do modelo, e a instalação e as atualizações pedem internet. Os requisitos oficiais são 5 GB ou mais de disco, macOS 12 ou mais novo, Windows 10 ou mais novo e Linux com glibc 2.28 em diante, na arquitetura compatível. Nesse valor de disco não entra o espaço dos modelos.

Em todas as rotas a internet é necessária antes: é ela que baixa aplicativo, imagem, pacotes, modelos e serviços. Reserve armazenamento e memória para o modelo escolhido. Se o servidor de modelos ainda não existe na máquina, o repositório oficial traz a linha de instalação para macOS e Linux; no Windows o mesmo repositório publica a linha equivalente do PowerShell e o instalador manual.

- Ambiente virtual com Python 3.12 no caminho do pip: o projeto aceita a faixa de 3.11 a 3.12 e o guia recomenda o 3.12. Resultado esperado: interpretador e gerenciador de pacotes mostram o mesmo caminho quando consultados no terminal.
- Ffmpeg do sistema instalado se a rota for o pip: os recursos de áudio nessa rota pedem essa dependência fora do pacote, enquanto a imagem Docker padrão já traz.
- Uv presente na máquina para a rota do uvx. Sem ele a linha não começa, e o caminho do pip resolve a instalação.
- Docker em funcionamento para a rota de container. A imagem que já vem com o Ollama dentro dispensa a instalação externa do servidor de modelos, mas os pesos do modelo continuam exigindo download seu.
- Ollama com pelo menos um modelo local já baixado: só existe conversa depois de conectar um provedor de modelos, local ou remoto.

```
curl -fsSL https://ollama.com/install.sh | sh
```

Fonte: <https://github.com/ollama/ollama>

## Passo a passo: a trilha mínima, na ordem

A trilha mínima é o caminho que sustenta a promessa: instalar, provar o modelo local, apontar a pasta dos dados e cortar a rede externa. Todo o resto, Ollama em outra máquina, chave de API, placa de vídeo, agentes e espelhamento de pastas, é extensão de arquitetura, e cada uma delas pode ser feita depois, quando a base estiver respondendo.

1. Escolha uma rota e instale: Pacote do Python, uvx em ambiente isolado, container com Docker ou aplicativo de mesa. Resultado esperado: a instalação termina sem erro e o pacote, a imagem ou o aplicativo fica disponível na máquina.
2. Suba o servidor e abra o endereço local da interface. Resultado esperado: a primeira tela pede a criação da conta local de administrador.
3. Crie a conta de administrador e deixe o estado padrão. Resultado esperado: a conta funciona; confira se novos cadastros estão desativados e quem acessa a interface.
4. Prove o modelo local no terminal, chamando-o pelo nome. Resultado esperado: a resposta chega na própria janela do terminal, separando falta de modelo de configuração errada na interface.
5. Defina a pasta dos dados fora do ambiente Python e fora do cache do pacote. Resultado esperado: conversas, usuários e ajustes continuam no mesmo endereço depois de atualizar ou recriar o container.
6. Prepare os serviços locais que você pretende usar e ligue o modo offline antes de qualquer corte. Resultado esperado: nenhum download é necessário durante o uso.
7. Desligue só a internet externa e faça uma pergunta nova. Resultado esperado: a resposta chega, vinda do que já está no disco.

Fonte: <https://docs.openwebui.com/getting-started/quick-start/>

## Rota do Python: instalar o pacote e subir o servidor

O caminho que o guia documenta começa pelo gerenciador de pacotes do Python. É a rota mais direta quando você já trabalha com ambientes virtuais e quer o servidor rodando como processo seu, visível no terminal. O pacote aceita Python 3.11 e 3.12, e o guia recomenda o 3.12.

O ponto que derruba muita gente é ambiente errado: interpretador de um lado, gerenciador de pacotes de outro, e o pacote se instala num lugar que o comando de subida não enxerga. Por isso a verificação vem antes da instalação, não depois do erro. Defina também a pasta dos dados fora desse ambiente, porque recriar o ambiente virtual não deve custar o seu histórico.

1. Ative um ambiente virtual com Python 3.12 e consulte, no mesmo terminal, a versão do interpretador e a do gerenciador de pacotes. Resultado esperado: as duas respostas apontam para o mesmo ambiente virtual.
2. Instale o pacote e espere as linhas de download terminarem. Resultado esperado: o terminal lista os pacotes baixados e devolve a linha de comando sem erro.
3. Suba o servidor e deixe esse terminal aberto: é ele o processo que responde. Resultado esperado: a tela inicial abre no navegador pedindo a criação da conta local de administrador.
4. Se a porta 8080 já estiver ocupada, suba o servidor em outra porta, informada na linha de subida, sem encerrar processos de outros programas. Resultado esperado: a interface abre na porta nova e o processo anterior segue intacto.
5. Para falar apenas com este computador, use a escuta restrita ao endereço local, documentada na configuração. Resultado esperado: nenhuma outra máquina da rede consegue abrir o chat.

```
pip install open-webui
open-webui serve
```

Fonte: <https://docs.openwebui.com/getting-started/quick-start/>

## Rota do uvx: ambiente isolado com o pacote publicado

O uvx resolve o pacote e suas dependências em ambiente isolado, usando o cache do uv. Isso significa instalar num espaço separado do seu Python principal, o que protege o resto da máquina. E é o pacote publicado, não o código mais recente da branch, diferença que importa quando você quer reproduzir um resultado.

A linha faz duas coisas de uma vez: Define a pasta dos dados e escolhe o Python 3.12. O guia cobre macOS, Linux e Windows PowerShell. A etiqueta móvel muda a cada lançamento, então rodar a mesma linha de novo traz a versão mais nova do pacote publicado. Se a intenção é repetir exatamente o que foi montado, fixe a versão e confira as notas antes.

O detalhe que custa conversas: Se a pasta dos dados estiver dentro do cache, limpar o cache leva os dados junto. Por isso a variável de pasta vem definida fora dele.

1. Confira se o uv está instalado na máquina. Resultado esperado: o uv responde no terminal; sem ele, a linha nem começa e o caminho do pip resolve.
2. Rode a linha completa, com a pasta de dados e o Python 3.12 declarados. Resultado esperado: o uv monta o ambiente isolado e o navegador abre o mesmo chat da rota do pacote.
3. Confirme que a pasta dos dados está fora do cache do uv. Resultado esperado: as conversas sobrevivem a uma limpeza de cache.
4. Para reprodução, troque a etiqueta móvel pela versão publicada que você testou. Resultado esperado: o mesmo lançamento sobe em qualquer dia.

```
DATA_DIR=~/.open-webui uvx --python 3.12 open-webui@latest serve
```

Fonte: <https://docs.openwebui.com/getting-started/quick-start/>

## Rota do Docker: container com volume e reinício automático

Quem prefere isolamento usa container, e o repositório entrega a linha pronta. Ela faz quatro coisas: publica a porta 3000 da máquina ligada à 8080 de dentro do container, cria a resolução de nome do host Docker, declara o volume onde os dados ficam e manda o container subir sozinho quando o Docker reiniciar, política que vale enquanto o Docker está funcionando.

O identificador que volta no terminal prova apenas que o Docker aceitou a criação do container. Ele não diz que a aplicação terminou a inicialização. Acompanhe estado e logs até a mensagem de startup e só então abra a porta 3000. A confusão clássica é o número: o navegador usa 3000 porque a linha publica 3000 para a 8080 interna.

Para responder só a este computador, publique o endereço local antes do par de portas, mantenha a autenticação ativada e defina uma chave secreta forte para o serviço. Não deixe a interface exposta à internet. Para orquestração maior, o projeto documenta Docker Compose e Kubernetes nos guias de instalação.

1. Rode a linha completa do Docker. Resultado esperado: o terminal devolve o identificador do container.
2. Consulte estado e logs do container até ver a mensagem de startup. Resultado esperado: a aplicação aparece inicializada, e não apenas criada.
3. Abra http://localhost:3000 no navegador. Resultado esperado: a tela de criação da conta de administrador aparece.
4. Confira que o volume nomeado foi montado antes de usar o serviço em produção. Resultado esperado: as conversas continuam depois de remover e recriar o container com o mesmo volume.

```
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

Fonte: <https://docs.openwebui.com/getting-started/quick-start/>

## As etiquetas da imagem: o que vai dentro do container

A última parte do nome da imagem define o conteúdo do container, e é ali que muda o peso e o que funciona sem ajuda externa. A etiqueta :dev traz a compilação de desenvolvimento mais recente, então subir hoje pode não dar o mesmo container depois. Para reproduzir uma montagem, fixe a etiqueta de uma release publicada, leia as notas da versão e mantenha volume e backup ao trocar de imagem.

A escolha errada custa tempo depois, mas não da forma que parece: uma imagem leve não é pior, ela só delega serviços. O que precisa ficar claro é o que ela delega e se existe alguém na sua rede para atender essa delegação.

- :main, imagem padrão, com as dependências locais de IA: extração de documento, voz e incorporações. É a linha publicada no repositório.
- :slim, imagem leve, que usa serviços externos ao container para incorporações, extração de documento e voz. Esses serviços podem estar na sua própria rede local; não significam nuvem por definição. Sem eles, a busca em documentos não responde.
- :cuda, Open WebUI com aceleração CUDA, para placa de vídeo da Nvidia.
- :ollama, Open WebUI já com o Ollama dentro. Traz o runtime, não os modelos: os pesos continuam sendo baixados por você.
- :dev, build mais novo da linha de desenvolvimento. É pré-lançamento, não equivale à versão estável.
- Para estabilidade e reprodução, fixe uma tag de release publicada, como a v0.14.3, de 18/12/2026, em vez de depender de main, latest ou dev.

```
ghcr.io/open-webui/open-webui:main
```

Fonte: <https://github.com/open-webui/open-webui>

## Prove o servidor de modelos antes de abrir o chat

A interface não responde sozinha: Atrás dela existe um servidor de modelos, e é ele que gera o texto. Testar o modelo no terminal antes de mexer na interface é o passo que transforma "o chat não funciona" em informação acionável: se o modelo responde ali, o problema está na conexão entre as duas peças; se não responde, falta modelo ou falta serviço.

Por padrão, o Ollama escuta apenas o endereço local, na porta 11434. O comando abaixo chama o modelo pelo nome, é o mesmo modelo do exemplo de chat publicado no repositório, e a resposta chega na própria janela do terminal. A lista de modelos do servidor confirma o que já está baixado de fato.

Modelo de nuvem não fica disponível depois do corte de internet, então a escolha para a trilha offline é o modelo local. O FAQ oficial documenta a variável que desliga os recursos de nuvem no servidor, com reinício do serviço depois de aplicá-la. O repositório cita o projeto llama.cpp, fundado por Georgi Gerganov, entre os backends suportados.

1. Confira a lista de modelos do servidor. Resultado esperado: o modelo que você vai usar aparece como baixado.
2. Rode o modelo pelo nome no terminal e leia a resposta ali mesmo. Resultado esperado: o texto volta na janela do terminal, prova de que o servidor está no ar.
3. Se o comando pedir download antes de responder, o modelo não está na máquina. Resultado esperado: após baixar, a mesma chamada responde direto, sem pedir download.
4. Aplique a variável que desliga os recursos de nuvem e reinicie o serviço se o objetivo é fluxo local. Resultado esperado: o servidor passa a trabalhar só com o que está no disco.

```
ollama run gemma4
```

Fonte: <https://github.com/ollama/ollama>

## Aponte a interface para um Ollama de outra máquina

A interface não precisa dividir a mesma máquina com o servidor de modelos. Separar as duas peças é uma decisão de arquitetura: o desktop fraco ganha acesso a uma máquina com mais memória e placa de vídeo, e a rede local continua de pé quando a internet cai. A opção abaixo vai na linha do Docker, declarada antes do nome da imagem, e leva o endereço real de rede do outro computador, na porta 11434.

O nome de host que aparece na linha de Docker aponta para a máquina que roda o Docker, não para um desktop remoto. Endereço de rede é outra coisa, e confundir os dois é o motivo pelo qual a lista de modelos volta vazia. Como o Ollama só aceita conexões locais por padrão, é preciso ajustar a escuta dele e restringir o acesso à rede autorizada, sem expor a porta 11434 à internet.

Teste o alcance a partir do servidor ou do container onde o Open WebUI roda, e não só do navegador do usuário: quem faz a chamada é a aplicação, não a aba aberta na sua frente. Uma lista vazia pode vir de modelos ausentes, endereço ou rota errados, firewall ou conexão desabilitada, não apenas de endereço errado.

Imagine que o Ollama roda num computador da sua rede com uma placa maior e o Open WebUI no notebook. Ajustada a escuta e o endereço, você conversa do notebook sem copiar pesos para ele. O custo é a dependência: se a rede local cair, a conversa cai junto, mesmo sem internet externa.

1. Descubra o endereço de rede real da máquina que roda o Ollama e use-o no lugar do nome de host da linha de exemplo. Resultado esperado: a string aponta para um endereço que o servidor do Open WebUI alcança.
2. Ajuste a escuta do Ollama para aceitar conexões fora do loopback e restrinja o acesso à rede autorizada. Resultado esperado: a porta responde na rede interna e continua fechada para a internet.
3. Teste o alcance a partir do servidor ou container do Open WebUI. Resultado esperado: a chamada chega ao servidor de modelos.
4. Abra a conversa e confira a lista de modelos. Resultado esperado: os modelos da outra máquina aparecem disponíveis, sem cópia para o notebook.

```
-e OLLAMA_BASE_URL=http://your-ollama-server:11434
```

Fonte: <https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-ollama>

## Conecte uma API externa pela chave

A mesma tela aceita modelos de fora, e é isso que faz da interface uma central de conversa: modelos locais e modelos de nuvem aparecem no mesmo lugar. A chave entra como variável de ambiente, declarada antes do nome da imagem, como mostra a tabela de opções do repositório.

Num provedor compatível com OpenAI que não seja a própria OpenAI, a chave sozinha não basta: a URL correta do endpoint e os requisitos daquele provedor também são obrigatórios. O caminho de administrador é Settings > Connections, novo provedor compatível com OpenAI para chat, endereço e chave, Verify Connection e Save. Fique atento a uma prioridade que pega quem vem da linha de comando: um ajuste salvo na interface pode prevalecer sobre a variável de ambiente.

Guarde a chave em local protegido, fora da imagem construída e de qualquer comando público: a imagem viaja, e a chave gravada nela viaja junto. Se a conexão recusar, nem sempre a culpa é da variável, credencial, URL, rede, limites de uso e créditos esgotados produzem o mesmo sintoma.

Imagine que você tem crédito em um provedor compatível. Nessa rota, o texto que você escreve sai da máquina em direção ao endpoint, e o serviço pode cobrar por uso. Por isso essa conexão fica fora da trilha sem internet: ela é complementar, não parte do teste local.

1. Declare a chave como variável de ambiente antes do nome da imagem. Resultado esperado: o container sobe com a credencial disponível.
2. Para provedor compatível que não é a OpenAI, informe também a URL do endpoint. Resultado esperado: a verificação da conexão passa.
3. No menu de administrador, cadastre o provedor em Connections, use Verify Connection e salve. Resultado esperado: os modelos daquele endpoint entram na lista da conversa.
4. Confira qual provedor está marcado na conversa antes de confiar no resultado. Resultado esperado: você sabe se a resposta veio da sua máquina ou do endpoint externo.

```
-e OPENAI_API_KEY=your_secret_key
```

Fonte: <https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-openai-compatible>

## Modo offline: o que a variável fecha e o que preparar antes do corte

Rodar inteiramente offline é o objetivo que o repositório descreve para a plataforma, e o guia de manutenção documenta a variável de modo offline que fecha essa porta. Ela assume o valor true, bloqueia downloads e a checagem de atualização e já configura a variável do Hugging Face. A linha de opção do repositório abaixo é justamente a que desliga o download de modelos do Hugging Face durante o uso, uma das saídas que o modo offline cuida de uma vez.

A variável sozinha não isola tudo. APIs externas, autenticação por OAuth, busca web e ferramentas continuam capazes de acessar a rede se estiverem habilitados. Tratar a variável como interruptor geral de privacidade é o erro mais caro de todos: o comportamento muda peça por peça, conforme o que você conectou.

A condição é direta: Modelo que nunca foi baixado não aparece depois do corte. Por isso a preparação vem antes, e não depois da queda de rede.

Depois de preparar, desconecte a internet de verdade ou aplique uma política de rede que preserve a comunicação entre as peças locais. Não existe isolamento completo garantido apenas por variável de ambiente.

- Modelo de chat já baixado no servidor de modelos local.
- Modelo de incorporações (embeddings) disponível, se você usa base de conhecimento.
- Serviço de extração de documento pronto, sobretudo se a imagem for a :slim.
- Reranker e recursos de voz, se você os usa, já baixados e testados.
- Cache de documentos e de conversas preservado no volume ou na pasta de dados definida.
- Chave secreta do serviço configurada e autenticação mantida, com a escuta restrita a quem deve acessar.

```
-e HF_HUB_OFFLINE=1
```

Fonte: <https://docs.openwebui.com/tutorials/maintenance/offline-mode>

## Libere a placa de vídeo para o container

Modelo local rende mais com placa de vídeo, e a imagem :cuda entrega isso em hardware da Nvidia. A opção abaixo vai na linha de comando, antes do nome da imagem, e vale tanto para a :cuda quanto para a :ollama. Ela depende do Nvidia Container Toolkit, instalado e configurado no host que tem o driver da placa e o runtime Docker.

Sem o toolkit, o container não enxerga a GPU e devolve erro já na subida. O diagnóstico, porém, não para aí: hardware presente não garante que o modelo de conversa está acelerado. Com um Ollama em outra máquina, o cálculo acontece onde o Ollama roda, e a imagem :cuda acelera as funções locais compatíveis da interface, não a inferência alheia.

Antes de atribuir qualquer falha ao toolkit, confira o conjunto: modelo de placa, driver, runtime do Docker, etiqueta da imagem e qual recurso você está usando naquele momento. Acelerar voz ou incorporações é resultado diferente de acelerar o modelo de chat.

1. Instale e configure o Nvidia Container Toolkit no host, com driver da placa e runtime Docker funcionando. Resultado esperado: o Docker consegue enxergar a GPU.
2. Acrescente a opção antes do nome da imagem :cuda ou :ollama. Resultado esperado: o container sobe sem erro de GPU.
3. Abra o log do container e confirme que a placa aparece reconhecida. Resultado esperado: nenhuma mensagem de falha de dispositivo no startup.
4. Faça uma pergunta e acompanhe o comportamento da placa no monitor do sistema. Resultado esperado: você identifica o que de fato rodou acelerado na sua configuração.

```
--gpus all
```

Fonte: <https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html>

## Escolha a pasta onde os dados ficam

A decisão que sustenta tudo depois é o endereço onde a interface guarda o que sabe sobre você: conversas, usuários e ajustes. A variável abaixo define esse caminho na rota do Python e do uv, e no container o mesmo efeito vem do volume declarado na linha de subida, apontando para /app/backend/data dentro dele.

Essa pasta guarda os dados da interface, e não necessariamente o resto. Os arquivos de modelos do Ollama, um banco de dados externo e as credenciais de agentes ficam em outros lugares. Achar que um backup da pasta cobre toda a instalação é assumir proteção que não existe.

Backup vem antes de atualizar, não depois do susto: migração de banco pode impedir o retorno à versão anterior sem restaurar os dados. Recriar um container com volume novo não recupera aquilo que não foi preservado. E sem volume declarado, remover o container apaga a história, a volta é recriar com o volume nomeado.

Por padrão, as rotas de Python podem guardar dados dentro do próprio ambiente ou do cache. Por isso a pasta definida precisa ficar fora deles: é o que permite atualizar ou recriar o ambiente sem perder conversa nenhuma.

1. Defina a pasta de dados em um endereço seu, fora do ambiente Python e fora do cache do pacote. Resultado esperado: conversas, usuários e ajustes aparecem gravados ali, e não junto do código do programa.
2. Na rota de container, confirme que o volume nomeado está montado. Resultado esperado: após remover e recriar o container com o mesmo volume, o histórico continua.
3. Faça backup dos dados antes de trocar de versão ou de imagem. Resultado esperado: você consegue restaurar o estado anterior com os dados preservados.
4. Inventarie separadamente modelos do Ollama, banco externo e credenciais de agentes. Resultado esperado: o backup cobre as peças que realmente sustentam o serviço.

```
DATA_DIR=~/.open-webui
```

Fonte: <https://docs.openwebui.com/reference/env-configuration/#data_dir>

## Agentes pelo ACP e base de conhecimento com oikb

Chat que devolve só texto para no primeiro degrau. O Agent Client Protocol, o ACP, é o protocolo que conecta agentes externos à mesma tela onde você já conversa; ele é o protocolo, não o executor, e não é o único caminho possível. A documentação lista 13 integrações de linha de comando, sendo três com adaptadores próprios e as demais falando ACP v1. A camada de ação é o Open Terminal, instalado na máquina autorizada e autenticada no provedor do agente.

No menu de integrações, o administrador cadastra a máquina com URL alcançável e autenticação Bearer, ativa o registro e então escolhe máquina e diretório dentro de um chat salvo. Comece por um teste de leitura de arquivo, em pasta autorizada e com permissão mínima. Duas coisas para não esquecer: as CLIs podem usar serviços externos, e as ações do agente persistem no workspace dele, não necessariamente no volume do Open WebUI.

Conhecimento próprio dentro da conversa é o que transforma o chat local em ferramenta de trabalho. O oikb é um cliente separado, que pede o Open WebUI na versão 0.9.6 ou mais nova, a URL da instalação, uma chave de API e o identificador de uma base criada por você. Ele espelha pastas, repositórios, buckets e wikis nas bases de conhecimento, com sincronização incremental.

O primeiro comando é sempre a simulação: Ela prevê as mudanças sem tocar na base. A sincronização também pode remover arquivos obsoletos da base, então a lista de previstas é o que você valida antes de gravar de verdade. E o espelhamento incremental não garante economia de espaço nem confidencialidade, porque extração, incorporações e modelo podem estar servidos por um serviço externo.

1. Instale o Open Terminal na máquina autorizada e autentique o agente no provedor dele. Resultado esperado: a máquina tem agente disponível para ser cadastrada.
2. No menu de integrações, cadastre a máquina com URL alcançável e autenticação Bearer e ative o registro. Resultado esperado: a máquina aparece na lista de escolha; sem URL alcançável ou com autenticação inválida, ela não aparece.
3. Abra um chat salvo, escolha máquina e diretório e peça a leitura de um arquivo fictício em pasta autorizada. Resultado esperado: o agente age no diretório certo, com permissão mínima.
4. No oikb, entre em um diretório de exemplo autorizado e rode a prévia abaixo. Resultado esperado: a simulação mostra o que seria criado e removido na base, sem alterar nada.
5. Só depois de conferir a lista de previstas, repita a sincronização sem a simulação. Resultado esperado: a base espelha o diretório, inclusive com as remoções que você aprovou.

```
oikb sync ./docs --kb-id SEU_ID --dry-run
```

Fonte: <https://docs.openwebui.com/ecosystem/knowledge-base-sync>

## Teste de pronto: corte a internet e faça uma pergunta

Imagine que você montou tudo pela rota do Docker, com a imagem :main, um modelo local já baixado e a pasta dos dados no volume nomeado. A interface abre em http://localhost:3000, o servidor de modelos atende na porta 11434 da máquina e nenhum provedor externo foi cadastrado. É esse conjunto, e não a variável de modo offline sozinha, que sustenta o resultado do teste.

O teste abaixo confirma a descrição do repositório de que a plataforma foi feita para rodar inteiramente offline, mas ele vale para o fluxo e a configuração que você testou. Um sucesso não prova os demais recursos da interface, nem segurança ou privacidade em geral. Se você montou base de documentos, escolha uma pergunta que só a recuperação local consegue responder, é ela que mostra extração e incorporações funcionando sem rede.

- [ ] O chat responde com a internet ainda ligada, usando o modelo local já baixado, e o login é desta máquina. Se falha aqui, o problema não é o corte.
- [ ] O endereço usado é o da instalação: Http://localhost:8080 na rota do Python e do uv, http://localhost:3000 no container.
- [ ] Só a internet externa foi desligada, preservando a rede entre as peças locais, inclusive quando o Ollama está em outra máquina da sua rede.
- [ ] Uma pergunta nova digitada recebe resposta completa, sem erro de provedor e sem aviso de download.
- [ ] A base de documentos local responde a uma pergunta que só a recuperação local consegue responder, se você montou essa base.
- [ ] O provedor marcado na conversa é o modelo local, não um endpoint externo.
- [ ] Os controles de rede da sua máquina não mostram tráfego de saída durante a conversa.
- [ ] A resposta vale como resultado daquele fluxo e daquela configuração, e cada função opcional da interface continua exigindo conferência própria.

Fonte: <https://docs.openwebui.com/tutorials/maintenance/offline-mode>

## Erros comuns e cuidados

Quase todo problema nesta montagem aparece em um de quatro lugares: porta, etiqueta, provedor e pasta de dados. Antes de reinstalar, identifique em qual deles você está, o teste do modelo no terminal serve exatamente para separar a interface do servidor de modelos.

O segundo grupo de cuidados é de expectativa. O modo offline fecha download e checagem de atualização; não fecha API externa, OAuth, busca web nem ferramentas habilitadas. A interface local aceita endpoint remoto, então "rodo localmente" não é o mesmo que "nada sai da máquina". Verifique quais serviços recebem os seus dados e faça o teste com informações fictícias ou autorizadas.

- Porta 8080 ocupada: O servidor não sobe. Suba em outra porta, indicada na linha de subida, sem encerrar processos de outros programas.
- O navegador abre em porta diferente da esperada: na rota do Docker o par publicado é 3000 para 8080, e o endereço de acesso é a 3000.
- O identificador devolvido pelo Docker não significa aplicação pronta: confira estado e logs até a mensagem de startup.
- Imagem :slim sem serviço externo deixa a busca em documentos sem resposta: ela delega incorporações, extração e voz.
- Etiquetas main e latest são móveis e :dev é pré-lançamento: fixe uma tag de release para reproduzir o que foi montado, leia as notas e mantenha backup ao trocar de imagem.
- Lista de modelos vazia vem de modelos ausentes, endereço ou rota errados, firewall ou conexão desabilitada, não só de URL incorreta.
- Host.docker.internal aponta para o host do Docker, não para outro computador: use o endereço de rede real e ajuste a escuta do Ollama, restringindo o acesso à rede autorizada.
- Sem o Nvidia Container Toolkit no host, o Docker devolve erro de GPU na subida; e GPU presente não garante modelo de chat acelerado.
- Modelo nunca baixado não aparece depois do corte: baixe antes de desligar a rede.
- Ajuste salvo na interface pode prevalecer sobre a variável de ambiente; recusa de conexão pode ter causa em credencial, URL, rede, limites ou créditos.
- Chave de API não se grava dentro da imagem nem em comando público: a imagem viaja e a chave viaja junto.
- Container sem volume perde o histórico ao ser removido; pasta de dados dentro do cache perde os dados na limpeza dele.
- Atualizar não é garantia contra perda: Migração de banco pode impedir o retorno à versão anterior sem restaurar backup.
- Novos cadastros ficam desativados automaticamente depois da conta de administrador, e só existe conversa depois de conectar um provedor de modelos.
- O aplicativo de mesa precisa de internet para instalar e atualizar, não elimina a configuração de provedor e os 5 GB de disco não incluem os modelos.
- A licença do projeto exige a preservação da marca Open WebUI, e contribuições anteriores seguem sob suas licenças originais.
- Relatos de vulnerabilidade são aceitos apenas pelos avisos de segurança do repositório.
- Estrelas e commits medem atividade do projeto, não qualidade de resposta nem compatibilidade com o seu hardware.

Fonte: <https://docs.openwebui.com/troubleshooting/>

## Glossário

- Self-hosted: Software que roda em máquina e infraestrutura sob seu controle, em vez de depender do serviço de um fornecedor.
- Interface: A camada visível, que recebe a pergunta e mostra a resposta. Não é ela que gera o texto.
- Servidor de modelos: O programa que carrega o modelo e produz a resposta, no caso o Ollama.
- Pesos do modelo: Os arquivos que contêm o modelo treinado. São baixados por você e ocupam disco.
- Incorporações (embeddings): Representações numéricas do texto, usadas para buscar trechos parecidos na base de conhecimento.
- Extração de documento: Leitura do conteúdo de arquivos para que ele entre na conversa.
- Reranker: Peça que reordena os trechos recuperados para melhorar a resposta escolhida.
- Endpoint: O endereço de onde uma resposta vem. Pode ser a sua máquina ou um serviço remoto.
- Porta: Número que identifica o serviço na máquina. Aqui aparecem 8080, 3000 e 11434.
- Endereço local (loopback): O próprio computador, alcançado como localhost; o tráfego não sai da máquina.
- Imagem: O pacote que vira container, com programa e dependências já empacotados.
- Etiqueta (tag): A parte final do nome da imagem, que diz qual variante foi baixada.
- Container: Execução isolada de uma imagem, com portas, volume e política de reinício próprios.
- Volume: Espaço de armazenamento ligado ao container, que sobrevive à remoção dele.
- Ambiente virtual: Espaço separado de Python, com pacotes que não interferem no resto da máquina.
- Pip: gerenciador de pacotes do Python.
- Uv: ferramenta que resolve e executa pacotes Python; o uvx roda um pacote em ambiente isolado.
- Variável de ambiente: Valor passado ao programa na hora da subida, como chave, pasta de dados ou modo offline.
- API compatível com OpenAI: Provedor que fala a mesma linguagem da OpenAI e entra na mesma tela.
- ACP (Agent Client Protocol): Protocolo que conecta agentes externos à tela de conversa.
- Autenticação Bearer: Credencial enviada com a requisição para liberar o acesso a um serviço.
- Dry-run: Execução de simulação, que mostra o que mudaria sem aplicar nada.
- Modo offline: Configuração que bloqueia downloads e checagem de atualização durante o uso.
- Glibc: biblioteca base do sistema no Linux, usada como referência de compatibilidade pelo aplicativo de mesa.
- Ffmpeg: ferramenta de sistema para tratamento de áudio, exigida na rota do pip para os recursos de voz.

## Plano de 7 dias

A sequência abaixo apenas reparte a trilha mínima e as extensões já descritas. Cada dia termina com uma verificação, para você saber se pode avançar.

- Dia 1: Escolha a rota entre pip, uvx, Docker e aplicativo de mesa e confira as dependências dela, Python 3.12 no ambiente, uv instalado, Docker funcionando ou os requisitos do app. Resultado: você sabe onde vai instalar.
- Dia 2: Instale e suba o servidor, crie a conta local de administrador e confirme que novos cadastros ficaram desativados. Resultado: a interface abre no navegador.
- Dia 3: Prove o servidor de modelos no terminal com o modelo local já baixado e confira a lista de modelos. Resultado: a resposta chega na janela do terminal, fora do chat.
- Dia 4: Defina a pasta dos dados fora do ambiente e do cache, valide o volume no container e faça o primeiro backup. Resultado: recriar o ambiente ou o container não apaga o histórico.
- Dia 5: Prepare modelo de chat, incorporações, extração de documento e, se você usa, reranker, voz e caches; depois ligue o modo offline. Resultado: nada precisa ser baixado durante o uso.
- Dia 6: Desligue só a internet externa, faça uma pergunta nova na porta 8080 ou na 3000 e confira provedor e ausência de tráfego. Resultado: você tem o teste registrado para a sua configuração.
- Dia 7: Avalie uma extensão por vez, placa de vídeo, Ollama em outra máquina, API externa, agentes pelo ACP e espelhamento com oikb, e compare qualidade, tempo, hardware e espaço ocupado com a conversa de nuvem que você já usa.

## Para onde ir depois

Depois que o teste sem internet estiver registrado na sua configuração, o trabalho vira comparação: use o chat local em tarefas reais com dados fictícios ou autorizados e meça qualidade, tempo de resposta, consumo de hardware e espaço ocupado contra a conversa de nuvem que você usa hoje. A leitura de quais serviços recebem seus dados faz parte desse teste, porque depende do provedor, das ferramentas e dos agentes que você habilitou.

- Refaça a instalação fixando a release publicada v0.14.3 em vez das etiquetas móveis, para ter uma base reproduzível.
- Passe em revista a referência de configuração por variáveis de ambiente, em especial a pasta de dados e o modo offline.
- Siga o guia de atualização, backup e restauração antes de subir qualquer versão nova.
- Para o modelo de conversa, consulte a biblioteca do Ollama e o FAQ oficial, onde estão os ajustes de escuta e dos recursos de nuvem.
- Explore as outras interfaces listadas pelo repositório do Ollama: o LibreChat, descrito como clone aprimorado do ChatGPT com suporte a múltiplos provedores, e o Lobe Chat, framework de chat moderno com ecossistema de plugins.
- Se o seu problema é busca com IA ou workspace com IA, a mesma lista apresenta o Perplexica como alternativa ao Perplexity e o AppFlowy como alternativa self-hostable ao Notion; no terreno de código, o Void aparece como editor de código com IA e alternativa ao Cursor, e o twinny como alternativa ao Copilot.
- Para rotear muitos provedores por uma única API, a lista cita o LiteLLM, descrito como API unificada para 100+ provedores de LLM; para conectar o Ollama a dados, o MindsDB aparece como integração com 200+ plataformas de dados.
- Para agentes, leia a documentação do Agent Client Protocol e o repositório do Open Terminal antes de dar permissão de escrita a um diretório.
- Para conhecimento próprio, estude o repositório do oikb e a seção de sincronização de base de conhecimento, começando sempre pela simulação.
- Se quiser a tela sem navegador, baixe o aplicativo de mesa no repositório oficial e confira a arquitetura compatível com o seu sistema.
- Para orquestração em vários equipamentos, veja os guias de Docker Compose e Kubernetes na documentação de instalação.

Fonte: <https://docs.openwebui.com/>

## Além do vídeo

- O repositório do Open WebUI registrava 23,5 mil forks e 686 observadores na mesma consulta de 25/12/2026.
- O README do Open WebUI tem versões traduzidas, entre elas Português (Brasil), Árabe, Chinês simplificado, Japonês, Coreano, Russo e Bengali.
- O repositório publica arquivos de compose para GPU, AMD GPU, API, dados, OTEL e Playwright, além do docker-compose.yaml.
- A licença do Open WebUI exige a preservação da marca e mantém contribuições anteriores sob suas licenças originais, com histórico num arquivo próprio.
- Relatos de vulnerabilidade são aceitos apenas por avisos de segurança do GitHub.
- O ecossistema listado no README inclui o Open WebUI Computer: arquivos, editor, terminal, git e agentes opcionais de IA no navegador, rodando na máquina real.
- O Open Terminal tem versão Terminals para enterprise, com orquestração por workspace de usuário.
- Na configuração de agentes, a variável OPEN_TERMINAL_ACP_AGENTS registra um agente ACP adicional no servidor do Open Terminal, com reinício do serviço depois.
- O cliente oikb é instalado separadamente por pip.
- O cabeçalho do repositório do Ollama lista Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen e Gemma entre os modelos citados.
- O Ollama tem bibliotecas oficiais para Python e JavaScript e distribuição também por Pacman, Homebrew, Nix, Helm Chart, Gentoo, Flox e canal Guix.
- O repositório do Ollama descreve o OpenClaw como assistente pessoal em WhatsApp, Telegram, Slack e Discord, e traz integrações de código como Claude Code, Codex, Copilot CLI, DeepSeek Harness, Droid e OpenCode.
