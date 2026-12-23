# Pare de dar a lista inteira de ferramentas pro agente

_2026-12-23 · noticia_

A OpenAI lançou o mcpfs, um projeto que monta servidores MCP como pastas do Linux: ferramentas viram comandos executáveis, recursos viram arquivos e skills viram diretórios, para que o agente descubra só o que precisa, na hora de usar. Esta apostila explica por que a lista completa de ferramentas no contexto é um problema, como a montagem funciona por dentro e o que muda no nome dos arquivos e nas chamadas. Você vai saber compilar o projeto, montar um servidor remoto e um servidor local, consultar o manual de uma ferramenta, passar argumentos com opções nomeadas ou JSON e desmontar a pasta com segurança. Também entra a montagem avançada: vários servidores no mesmo ponto de montagem e o serviço da pasta para dentro de uma máquina virtual Linux via virtio-fs. Por fim, ficam os limites que a própria OpenAI coloca no projeto, os tetos de catálogo que derrubam a montagem e o que conferir antes de confiar no resultado.

## O fato

A OpenAI lançou o mcpfs, um projeto que expõe um ou mais servidores MCP como um sistema de arquivos somente leitura. A montagem roda localmente com FUSE no Linux ou é servida a uma máquina virtual Linux pelo vhost-user virtio-fs. Dentro da pasta, as ferramentas viram comandos executáveis, os recursos viram arquivos para ler e as skills viram diretórios.

O repositório openai/mcpfs descreve o projeto como demonstração de desenvolvedor, não pronto para produção, e recomenda usá-lo apenas com servidores MCP em que você confia. O exemplo público da documentação do projeto monta o servidor de documentação da OpenAI, em https://developers.openai.com/mcp, no diretório /tmp/openai-docs.

MCP é o formato que liga o agente às ferramentas externas: um protocolo pelo qual um servidor anuncia suas ferramentas, seus recursos e suas skills. O mcpfs não altera esse protocolo. Ele coloca uma camada de filesystem por cima, usando a lógica de pastas que qualquer pessoa que já abriu um terminal conhece.

O efeito prático é uma inversão: Em vez de o agente receber a lista inteira de capacidades antes de começar a trabalhar, ele entra na pasta, vê o que existe e usa o que a tarefa pede.

Fonte: <https://github.com/openai/mcpfs>

## Por que isso importa: a lista inteira dentro do contexto

O agente recebia a definição completa de cada ferramenta, de todos os servidores conectados, antes de dar o primeiro passo. Cada definição carrega o nome, a descrição e o esquema dos parâmetros, porque é isso que permite ao modelo decidir quando chamar aquela ferramenta e com que argumentos. Multiplique isso por dezenas ou centenas de ferramentas de vários servidores e você tem uma parte relevante da janela de contexto ocupada antes de qualquer raciocínio útil.

A janela de contexto é a memória de trabalho do agente, e ela é limitada. O que entra nela empurra o que é importante: histórico da conversa, trechos de código, resultados de chamadas anteriores. A ferramenta que a tarefa nunca ia usar continua lá, consumindo espaço. Em tarefas longas, esse acúmulo vira custo e confusão, custo porque mais tokens entram em cada chamada do modelo, confusão porque um menu gigante de opções aumenta a chance de o agente escolher a ferramenta errada.

O mcpfs ataca exatamente esse desenho. A descoberta de capacidades sai do momento do carregamento e passa para o momento do uso. O agente faz um ls para ver o que existe, um cat para ler a documentação da ferramenta que interessa e executa só ela. O resto do catálogo continua no servidor, sem ocupar contexto.

Fonte: <https://github.com/openai/mcpfs>

## A ideia: servidor MCP vira pasta

A ideia é simples de enunciar: Você monta um servidor MCP como se fosse uma pasta no computador. Em vez de um framework novo de integração entre agente e ferramenta, entra a abstração que todo computador já usa há décadas, com hierarquia de diretórios, arquivo, permissão de execução e saída padrão.

Isso produz quatro consequências que o projeto destaca. A primeira é menos sobrecarga de contexto, porque a descoberta passa a ser sob demanda. A segunda é composabilidade nativa com as ferramentas de linha de comando que você já tem: a saída de uma ferramenta pode virar entrada da outra com pipe, sem camada nova de integração no meio. A terceira é integração mais simples em ambientes isolados, porque um agente que já roda num sandbox já sabe navegar num sistema de arquivos. A quarta é que o protocolo MCP por baixo continua o mesmo, sem mudança nenhuma no servidor.

Vale registrar o que a pasta não é: Não é um servidor novo nem um formato novo de descrição de ferramenta. É uma projeção somente leitura do catálogo do servidor sobre caminhos de arquivo. Quem escreve a integração com o agente deixa de traduzir JSON de listagem de ferramentas em chamada de API e passa a apontar o agente para um diretório.

O movimento mais amplo é este: Décadas de abstração de arquivo viraram peça de agente de IA, com a base aberta para quem quiser experimentar.

Fonte: <https://github.com/openai/mcpfs>

## O que a pasta contém, e o que acontece quando você abre um arquivo

Um servidor que anuncia o recurso foo://a/b/c, uma skill chamada demo e uma ferramenta do_stuff aparece na montagem assim:

Os recursos usam bytes em cache na abertura, quando há cache disponível. Uma resposta de texto vira UTF-8, um blob vira os bytes decodificados e uma resposta com várias partes vira um array JSON que preserva os blocos de conteúdo individuais. Um descritor de arquivo aberto mantém uma cóvel consistente ao longo de buscas e leituras parciais, o que significa que reler o mesmo arquivo aberto não gera outra ida ao servidor.

As skills seguem a extensão MCP Skills. O driver percorre manifestos paginados, verifica os digestos SHA-256 e os tamanhos anunciados na abertura e enumera skills dinâmicas por resources/directory/read quando o servidor oferece isso. Skills listadas com esquema skill:// também aparecem sob skills/. Todo arquivo de skill é dado comum, não executável.

As ferramentas são scripts Bash executáveis. Abrir uma como texto mostra o nome, a descrição e os schemas em comentários acima da lógica executável, e passar --help imprime essa mesma informação. A chamada escreve o resultado na saída padrão, e um erro de ferramenta, erro de protocolo ou entrada inválida resulta em código de saída diferente de zero, o que é o comportamento que um script de shell já sabe testar.

A descoberta roda uma vez por servidor e segue a paginação. Cada um dos diretórios resources/, skills/ e tools/ só aparece quando tem pelo menos uma entrada. Para atualizar os nomes, é preciso remontar: a pasta não refresca o catálogo sozinha. Prompts, sampling, elicitação interativa e fluxos interativos de OAuth não têm mapeamento para o sistema de arquivos.

```
search
resources/foo/a/b/c
resources/skill/demo/SKILL.md
skills/demo/SKILL.md
skills/demo/references/guide.txt
tools/do_stuff
```

Fonte: <https://github.com/openai/mcpfs>

## Como um URI vira nome de arquivo

A correspondência entre o identificador do servidor e o caminho local é deliberadamente mecânica, e entender a regra evita surpresas ao procurar um arquivo. Nome preserva o esquema, a autoridade e o caminho separado por barras do URI. O que não couber nessa forma recebe tratamento explícito:

Um detalhe útil para quem vai automatizar a busca: o URI original e o nome da ferramenta ficam disponíveis como xattrs, atributos estendidos do arquivo. Então, se um caminho codificado ficou ilegível, dá para recuperar a origem a partir do próprio arquivo, sem reconstruir a regra na cabeça.

- Bytes inseguros, um sinal de porcentagem ou de til literal e segmentos de ponto usam codificação percentual em maiúsculas.
- Componentes vazios viram ~empty.
- URIs não hierárquicos viram ~opaque.
- A query string e o fragmento ficam no componente final, depois de ~suffix.
- Se um recurso também é pai de outro (foo://a/b e foo://a/b/c existem), os bytes do próprio foo://a/b ficam em resources/foo/a/b/~value.
- Componentes e caminhos excessivamente longos recebem nomes SHA-256.

Fonte: <https://github.com/openai/mcpfs>

## Montando um servidor no Linux, passo a passo

O caminho mais direto é o da montagem FUSE local, feita a partir da raiz do repositório, no Linux. A build é em Rust e Cargo e gera três binários: target/release/mcpfs-fusefs, para montagens locais; target/release/mcpfs-virtiofs, para o backend de máquina virtual; e target/release/mcpfs, o auxiliar que roda dentro da convidada. O backend de TLS precisa de um compilador C, de pkg-config e dos cabeçalhos de desenvolvimento do OpenSSL.

A montagem roda em primeiro plano: O terminal onde você rodou o comando fica ocupado enquanto a pasta estiver de pé, e a desmontagem é um comando à parte, feito de outro terminal.

1. Na raiz do repositório, no Linux, rode a compilação do workspace com as versões travadas do arquivo de trava. Resultado esperado: os binários aparecem em target/release/, incluindo mcpfs-fusefs.
2. Crie o diretório de destino da montagem. Resultado esperado: a pasta existe e está vazia, pronta para receber o catálogo.
3. Monte o servidor MCP apontando a URL para o diretório de destino. Resultado esperado: o terminal passa a exibir o processo de montagem em primeiro plano e o diretório começa a mostrar tools/, resources/ e skills/.
4. De outro terminal, liste o diretório de ferramentas. Resultado esperado: os nomes das ferramentas montadas aparecem como arquivos executáveis.
5. Quando terminar, desmonte a pasta. Resultado esperado: o comando de montagem encerra e o diretório volta a ficar vazio.

```
cargo build --workspace --locked --release
mkdir -p /tmp/openai-docs
target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs
ls /tmp/openai-docs/tools
fusermount3 -u -- /tmp/openai-docs
```

Fonte: <https://github.com/openai/mcpfs>

## Lendo o manual e executando uma ferramenta

Dentro da pasta, o agente faz o que qualquer pessoa faz num terminal: lista as ferramentas, lê o manual da que interessa e executa só ela. A sequência abaixo vem do exemplo do repositório com o servidor público de documentação da OpenAI. Ela lista as ferramentas, pede a ajuda de list_api_endpoints, executa essa ferramenta sem argumentos, chama a ferramenta de busca com opções nomeadas e saída legível, e desmonta a pasta.

Leia os dois primeiros comandos como o ciclo de descoberta que substitui a lista prévia de ferramentas: ls mostra o menu reduzido ao que realmente existe na pasta e --help entrega nome, descrição e schemas apenas da ferramenta escolhida, no momento em que ela vai ser usada. Um agente pode fazer isso com as mesmas ferramentas que já usa para arquivos.

O terceiro comando mostra a forma de always-on do mcpfs: passar opções nomeadas, com --query e --limit=1, e pedir JSON indentado com --pretty. Os argumentos aceitos por cada ferramenta vêm do schema que o servidor anunciou, então --help é o passo que diz o que existe antes de tentar adivinhar.

```
ls /tmp/openai-docs/tools
/tmp/openai-docs/tools/list_api_endpoints --help
/tmp/openai-docs/tools/list_api_endpoints
/tmp/openai-docs/tools/search_openai_docs --pretty --query 'Responses API streaming' --limit=1
fusermount3 -u -- /tmp/openai-docs
```

Fonte: <https://github.com/openai/mcpfs>

## Servidor local, recurso específico e token de acesso

O comando de montagem aceita três formas de entrada além da URL remota simples. A linha abaixo reproduz os argumentos aceitos depois de mount, exatamente como a documentação do projeto os lista: a primeira é o servidor remoto por Streamable HTTP, incluindo SSE por requisição; a segunda é o servidor local por stdio, incluindo pontes autenticadas; a terceira é um recurso concreto vindo de um template ou de um URI não listado.

O servidor local troca a URL pelo prefixo stdio, e o programa vem depois do separador --. O stdio inicia o argv informado diretamente, sem shell no meio. Já o --resource repete o nome para trazer instâncias concretas de templates ou URIs que o servidor não lista na descoberta.

Para autenticação, o cenário de servidor único usa a variável MCPFS_BEARER_TOKEN no ambiente do processo que monta. O cliente de autenticação do servidor é quem adquire ou renova o token, e é preciso remontar depois de substituí-lo. A recomendação explícita do projeto é usar endpoint https:// sempre que você fornecer um bearer token, seja por MCPFS_BEARER_TOKEN, seja pela opção --bearer-token-env de um servidor nomeado: com http://, o mcpfs envia o token em texto claro.

Imagine que você tem uma MCP server local que exige login: nesse caso o servidor remoto não entra na jogada, o stdio inicia o programa que faz a ponte e a troca de credencial continua sendo responsabilidade do cliente de autenticação do servidor, com remontagem depois da renovação.

```
https://host.example/mcp /tmp/mcp
stdio:// /tmp/mcp -- program arg1 arg2
https://host.example/mcp /tmp/mcp --resource 'records://team/42'
```

Fonte: <https://github.com/openai/mcpfs>

## Vários servidores na mesma montagem

Uma montagem pode reunir vários servidores. O comando abaixo cria a pasta e declara dois servidores nomeados: docs, por HTTP, e local, por stdio com o programa passado em --command. Repita --server NAME URI para adicionar servidores, e coloque as opções --resource URI e --bearer-token-env VAR antes de --command. No stdio, o --command recebe o programa e seus argumentos até o próximo --server. Numa montagem nomeada, os tokens HTTP vêm da opção --bearer-token-env de cada servidor.

O resultado é uma pasta com dois tipos de visão. Cada servidor expõe seu próprio namespace, por exemplo docs/tools/, e a montagem também provides diretórios mesclados tools/, resources/ e skills/ onde há entradas. Nomes únicos mantêm o caminho normal, o que significa que um servidor sozinho se comporta como se fosse o único.

Quando dois servidores têm a mesma entrada, a colisão é resolvida por prefixo, e é isso que você precisa saber para escrever scripts que não quebrem ao adicionar um servidor:

Um último caso de colisão: Um servidor chamado search, tools, resources ou skills recebe o prefixo ~server- no seu diretório de topo, para não brigar com os nomes que a própria montagem usa.

Atenção ao ponto de segurança que a mesclagem cria: ferramentas de servidores diferentes ficam lado a lado no mesmo tools/ mesclado. Se você confia em um servidor e não confia no outro, a montagem única expõe os dois ao agente como se fossem um menu só.

- Nomes únicos mantêm seus caminhos, sem prefixo.
- Se dois servidores têm uma ferramenta chamada search, o diretório mesclado expõe tools/docs:search e tools/local:search.
- Recursos colidem no mesmo caminho relativo.
- Colisão de diretório de skill recebe o prefixo no diretório, de forma que cada skill mantém o seu próprio SKILL.md e os arquivos de apoio.
- Um servidor nomeado search, tools, resources ou skills ganha o prefixo ~server- no diretório de topo.

```
mkdir -p /tmp/mcp
target/release/mcpfs-fusefs mount /tmp/mcp \
  --server docs https://developers.openai.com/mcp \
  --server local stdio:// --command /path/to/mcp-server
```

Fonte: <https://github.com/openai/mcpfs>

## Buscando no catálogo sem consultar o servidor

No pé da montagem existe um arquivo executável chamado search. Ele faz correspondência de subcadeia literal, sem distinção de maiúsculas, contra nomes e descrições anunciadas, e imprime um caminho relativo à raiz da montagem por resultado. As três linhas abaixo cobrem os modos: busca livre, busca restrita a ferramentas e busca restrita a recursos e skills.

As flags de escopo podem ser combinadas e o padrão percorre os três namespaces. Numa montagem com vários servidores, a busca imprime caminhos das visões mescladas. Skills resolvem para os seus arquivos SKILL.md.

O ponto que faz diferença de custo: A search lê o instantâneo local do catálogo, então ela roda sem fazer nenhuma requisição MCP. Isso transforma a descoberta em operação barata, que não consome tokens nem depende da latência do servidor. Resultado vazio tem sucesso sem saída, o que é o comportamento certo para um script: sem correspondências, nada é impresso e o comando não falha.

Fonte: <https://github.com/openai/mcpfs>

## Passando argumentos para uma ferramenta

Cada ferramenta montada aceita a mesma entrada de três formas, e o repositório mostra as três enviando o mesmo objeto à ferramenta de busca da documentação da OpenAI: opções nomeadas, JSON pela entrada padrão e JSON como argumento posicional. Ter as três formas na mesma interface é o que permite encadear ferramentas em terminal sem escrever adaptador.

Funciona tanto --name VALUE quanto --name=VALUE. Campos de texto preservam o conteúdo, incluindo zeros à esquerda. Números, booleanos, nulos, arrays e objetos são passados como valores JSON: --items '[1,2]' passa um array. Para um valor que começa com dois traços, use --name=--literal. Num campo sem tipo declarado, JSON válido vira valor JSON e qualquer outro texto vira string. Para campos cujo tipo depende de pattern de schema, de referência ou de ramo condicional, passe um objeto JSON quando a ajuda não oferecer opção nomeada.

Sem argumentos, a ferramenta lê um objeto JSON da entrada padrão. Num terminal, ela pede que você digite o JSON e pressione Ctrl-D. Para um schema de objeto simples sem parâmetros declarados, como o do list_api_endpoints, rodar a ferramenta no terminal ou com stdin vazio envia {}. JSON vindo por pipe continua passando. Um - explícito sempre exige JSON na entrada padrão.

Há um limite que muda a forma como você escreve o script: a ajuda embutida de cada ferramenta é limitada a 64 KiB. Se a ajuda detalhada exceder esse teto, o --help mostra apenas uma mensagem curta de uso. As opções nomeadas têm limite próprio, e se a tabela delas ficar grande demais, o caminho é passar um objeto JSON como argumento ou pela entrada padrão.

- Comece por --help: Ele diz se a ferramenta tem opções nomeadas ou se você precisa ir de JSON.
- Use a forma posicional ou por stdin quando o schema tiver campos condicionais, referências ou padrões que a ajuda não resolveu em opções.
- Prefira --name=--literal para valores que começam com dois traços, senão a ferramenta lê o valor como se fosse outra opção.

```
tool=/tmp/openai-docs/tools/search_openai_docs
"$tool" --query 'Responses API streaming' --limit=1
printf '%s\n' '{"query":"Responses API streaming","limit":1}' | "$tool"
"$tool" '{"query":"Responses API streaming","limit":1}'
```

Fonte: <https://github.com/openai/mcpfs>

## Lendo a saída e tratando o erro

A chamada bem-sucedida imprime structuredContent quando ele está presente, inclusive quando o valor é um null explícito. Na ausência dele, imprime o array content. Quando esse array contém um único bloco de texto sem anotação, o script imprime o corpo do texto diretamente, sem wrapper. Isso importa na prática: nem sempre a saída é JSON, então um script que assume JSON e faz parse pode quebrar numa resposta que é texto puro.

Erros de ferramenta e erros de RPC imprimem seus diagnósticos em JSON, e o processo sai com código diferente de zero. Numa automação, teste o código de saída antes de olhar o conteúdo.

O formato do JSON é controlável: A saída padrão é uma linha compacta, --pretty indentada e --pretty=false compacta de novo. Os dois modos JSON preservam quebras de linha dentro das strings como escapes JSON e terminam o documento com uma nova linha. Texto puro mantém os finais de linha originais.

- JSON compacto por padrão é o que você quer num pipe; --pretty é o que você quer quando está explorando no terminal.
- Um único bloco de texto sem anotação sai como texto puro, sem chaves de JSON, então o parser precisa lidar com os dois casos.
- Código de saída diferente de zero cobre erro de ferramenta, erro de protocolo e entrada inválida; é o sinal barato para interromper um encadeamento.

Fonte: <https://github.com/openai/mcpfs>

## Servindo a pasta para uma VM Linux

O segundo modo de entrega serve a pasta a uma máquina virtual Linux pelo vhost-user virtio-fs, em vez de montar no host. A instalação exige o binário mcpfs e o Bash dentro da convidada, porque as ferramentas montadas e os scripts de busca são executáveis de shell. No host, roda-se o backend virtio-fs informando o caminho desse binário da convidada e um socket num diretório de execução privado.

O exemplo do repositório monta o servidor de documentação da OpenAI e expõe o resultado num socket dentro de XDG_RUNTIME_DIR. O backend aceita os mesmos argumentos de servidor único e de servidores nomeados da CLI do FUSE, trocando o ponto de montagem pelo caminho do socket. O UID e o GID da convidada têm como padrão os IDs efetivos do daemon.

Dois avisos vêm junto com esse modo. Cada daemon atende uma conexão de VMM, com uma fila de alta prioridade e uma fila única de requisições, então é preciso iniciar um daemon novo para cada conexão. E um processo capaz de executar as ferramentas montadas age com as credenciais MCP do backend: quem tem shell na convidada pode chamar ferramentas como se fosse você.

```
socket="$XDG_RUNTIME_DIR/mcpfs.sock"
target/release/mcpfs-virtiofs \
  --guest-helper /usr/local/bin/mcpfs --uid 1000 --gid 1000 \
  https://developers.openai.com/mcp "$socket"
```

Fonte: <https://github.com/openai/mcpfs>

## Ligando o socket ao hipervisor

O socket criado no host é passado ao dispositivo vhost-user virtio-fs do VMM. No exemplo do QEMU, as opções abaixo declaram um backend de memória compartilhada em memfd de 2 GiB, apontam a máquina para esse backend, criam o chardev de socket e anexam o dispositivo vhost-user-fs-pci com a tag mcpfs. UID, GID da convidada e tamanho de memória devem ser ajustados à sua VM.

Essas opções só funcionam numa VM configurada com memória compartilhada, que é o que permite ao backend virtio-fs passar páginas entre host e convidada. A validação de convidada descrita pelo projeto usou o QEMU com memória compartilhada e socket gerenciado externamente.

A tag definida aqui é o nome pelo qual a convidada vai identificar o sistema de arquivos na montagem, então ela precisa ser a mesma string usada no comando de mount de dentro da VM.

```
-object memory-backend-memfd,id=mem,size=2G,share=on
-machine memory-backend=mem
-chardev socket,id=mcpfs,path=/path/to/mcpfs.sock
-device vhost-user-fs-pci,chardev=mcpfs,tag=mcpfs
```

Fonte: <https://www.qemu.org/docs/master/system/devices/virtio/vhost-user.html>

## Montando e usando dentro da convidada

Do lado de dentro da VM, a pasta aparece como um sistema de arquivos virtiofs comum, e a montagem é feita explicitamente como somente leitura sobre a tag configurada no hipervisor.

Existe um comportamento específico desse caminho que vale conhecer antes de escrever um programa de leitura: para um recurso cujo tamanho só é conhecido na abertura, programas da convidada que usam sendfile podem ver o tamanho zero inicial até o kernel atualizar os atributos do arquivo. Uma leitura direta busca os bytes na hora, sem depender desse atributo.

1. Dentro da convidada, monte a tag mcpfs no ponto de destino, com a opção de somente leitura. Resultado esperado: o diretório mostra tools/, resources/, skills/ e o arquivo search.
2. Confirme que o binário auxiliar e o Bash estão instalados na convidada antes de tentar rodar uma ferramenta. Resultado esperado: executar um script dentro de tools/ produz saída em vez de erro de interpretador ou de binário ausente.
3. Ajuste UID e GID passados ao daemon do host se os processos da convidada precisarão de outra identidade. Resultado esperado: os arquivos aparecem com dono e permissões que permitem a leitura e a execução por quem deve usá-los.

```
mount -t virtiofs -o ro mcpfs /mnt/mcp
```

Fonte: <https://github.com/openai/mcpfs>

## Os números

Os limites abaixo não são configuração opcional: estourar qualquer um dos dois primeiros faz a montagem falhar, e os demais definem o tamanho do que você consegue descobrir por comando direto.

- 262.144 é o teto de nós projetados que a descoberta reserva para uma montagem, somando todos os servidores dela. Cada caminho reserva espaço para os diretórios pai e para as visões mescladas, então prefixos compartilhados podem fazer a estimativa ficar maior que a contagem final de inodes. Se o catálogo passar do limite, a montagem falha durante a descoberta. Não é limite de arquivos por servidor nem quota de dados baixados.
- 64 MiB é o orçamento de catálogo compartilhado por todos os servidores da mesma montagem. A descoberta estima o tamanho das entradas decodificadas e dos cursores de paginação e conta entradas de sistema de arquivos, scripts de ferramenta gerados e o índice de busca contra o mesmo orçamento. Se o catálogo exceder, a montagem nem inicia. A memória total do processo pode ser maior enquanto há respostas em trânsito ou dados temporários sendo construídos.
- 64 KiB é o limite da ajuda embutida de cada ferramenta. Acima disso, o --help degrada para uma mensagem curta de uso, e as opções nomeadas têm limite próprio e separado: se a tabela delas for grande demais, a alternativa documentada é passar um objeto JSON.
- 3 é o número de binários gerados por cargo build --workspace --locked --release: mcpfs-fusefs para montagens locais, mcpfs-virtiofs para o backend de VM e mcpfs como auxiliar da convidada.
- 5 é o número de crates do projeto: mcpfs, mcpfs-fusefs, mcpfs-virtiofs, mcpfs-vfs e mcpfs-ioctl.
- 3 namespaces compõem a pasta, tools, resources e skills, e cada um só aparece quando tem pelo menos uma entrada. Isso significa que uma montagem pode ter só tools/ se o servidor não anunciar recursos nem skills.
- 2 GiB é a memória da VM no exemplo de configuração do QEMU, usada pelo backend de memória compartilhada; o próprio projeto pede ajustar esse valor à sua máquina. Não é um requisito mínimo declarado.
- 1 é o número de conexões de VMM atendidas por daemon no modo virtio-fs, com uma fila de alta prioridade e uma fila única de requisições; para uma conexão nova, inicia-se um daemon novo.
- 1 vez por servidor roda a descoberta. Ela não se repete sozinha: para atualizar nomes, a saída documentada é remontar.

Fonte: <https://github.com/openai/mcpfs>

## O que muda para você

Imagine que você mantém um agente com acesso à documentação de uma API e a um servidor interno de registros. No desenho clássico, as duas listagens de ferramentas entram no contexto em cada conversa, e o agente leva os schemas junto em todos os passos, mesmo quando a tarefa é só responder uma pergunta de documentação.

Com a montagem, os dois servidores entram na mesma pasta, cada um no seu namespace e com uma visão mesclada de tools/. O primeiro gesto do agente deixa de ser ler um menu e passa a ser /tmp/mcp/search 'streaming', que responde com caminhos locais, sem requisição MCP. Ele abre o SKILL.md ou o arquivo de recurso que a busca apontou, lê a ajuda da ferramenta escolhida e chama só ela.

O ganho concreto aparece no encadeamento: Com a saída no stdout e a entrada aceita por stdin ou como argumento posicional, o resultado de uma ferramenta alimenta a seguinte usando os mecanismos de shell que você já tem. Não aparece aí uma economia medida em números desta explicação, e é preciso dizer o que não se pode concluir: a documentação do projeto não publica medida detokens economizados, latência ou custo por tarefa. O que ela afirma é o mecanismo, descoberta sob demanda, e a consequência esperada dele.

Para quem trabalha em ambiente isolado, a mudança é de peça, não de protocolo: o agente continua falando MCP com o servidor, mas você passa a integrá-lo com ferramentas de linha de comando que já existem no sandbox, e pode servir a pasta pela borda da VM em vez de instalar um cliente MCP dentro dela.

Fonte: <https://github.com/openai/mcpfs>

## O que fazer hoje

O teste mínimo cabe numa tarde e não precisa tocar em produção. A ordem abaixo segue a do exemplo do repositório, com o servidor público de documentação como alvo, porque ele elimina a variável de credencial.

1. Escolha um servidor MCP em que você já confia, de preferência um servidor de documentação público. Resultado esperado: você consegue apontar a causa de qualquer lentidão da montagem para um único servidor.
2. Num Linux, confirme o acesso a /dev/fuse e a presença do auxiliar fusermount3 do FUSE 3, e instale compilador C, pkg-config e os cabeçalhos de desenvolvimento do OpenSSL. Resultado esperado: a compilação termina sem erro de dependência e os três binários aparecem em target/release/.
3. Monte o servidor num diretório vazio, a partir da raiz do repositório. Resultado esperado: o terminal fica ocupado pela montagem e o diretório passa a mostrar tools/, resources/ e skills/.
4. Liste as ferramentas e leia a ajuda de uma delas. Resultado esperado: você vê nome, descrição e schemas da ferramenta escolhida, sem carregar as definições das outras.
5. Execute a ferramenta de busca com opções nomeadas e --pretty e, em seguida, com um objeto JSON pela entrada padrão. Resultado esperado: as duas chamadas retornam o mesmo conteúdo, mudando só a forma de passar o argumento.
6. Consulte o catálogo com search antes de listar a pasta inteira. Resultado esperado: caminhos relativos impressos um por linha, sem requisição ao servidor.
7. Desmonte a pasta pelo comando à parte e confirme que o diretório voltou a ficar vazio. Resultado esperado: nenhum processo de montagem permanece ativo.
8. Repita o teste apontando um servidor local por stdio e depois os dois na mesma montagem, observando como a colisão de nomes aparece no tools/ mesclado. Resultado esperado: você enxerga os prefixos de namespace nos nomes em conflito.

```
cargo build --workspace --locked --release
mkdir -p /tmp/openai-docs
target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs
ls /tmp/openai-docs/tools
fusermount3 -u -- /tmp/openai-docs
```

Fonte: <https://github.com/openai/mcpfs>

## O que conferir

O rótulo mais importante é o da própria OpenAI: o mcpfs é uma demonstração de desenvolvedor e não está pronto para produção. Use como terreno de teste e protótipo, não como peça central de sistema.

A montagem é somente leitura e só funciona em Linux, pelo FUSE local ou pelo virtio-fs de uma máquina virtual Linux. Não existe versão para Mac ou Windows. Isso decide onde você consegue experimentar, e vale checar o ambiente antes de desenhar a integração.

Montar um servidor já processa o catálogo dele na hora, antes de você abrir qualquer arquivo ou rodar qualquer ferramenta. Um servidor lento ou com defeito atrasa a inicialização de todos os servidores da mesma montagem. Logo, só faz sentido apontar para servidores em que você confia, e convém separar servidores de terceiros duvidosos em montagem própria.

Confira os tetos de catálogo antes de escalar o número de servidores: com 262.144 nós projetados e 64 MiB de orçamento compartilhado, adicionar um servidor grande pode derrubar a montagem inteira, e a falha acontece na descoberta, não no uso.

Credenciais pedem atenção em dois pontos. Usar http:// com bearer token envia o token em texto claro, e a recomendação do projeto é https:// sempre que houver token. No modo virtio-fs, um processo que consegue executar as ferramentas montadas age com as credenciais MCP do backend.

A descoberta é um instantâneo: Nomes não se atualizam sozimentos, e remontar é o que refresca a pasta. Recursos de templates ou URIs não listados só aparecem se você repetir --resource.

Nem tudo do MCP cabe numa pasta: Prompts, sampling, elicitação interativa e fluxos interativos de OAuth não têm mapeamento de sistema de arquivos. Se o seu caso depende deles, o mcpfs não resolve essa parte.

É fato o que está documentado no repositório sobre limites e comportamento. É hipótese qualquer ganho de custo ou de latência em ambiente real: o projeto não publica medição de tokens economizados nem comparativo de desempenho. Antes de apostar nisso, meça na sua carga.

Fonte: <https://github.com/openai/mcpfs>

## Glossário

- MCP: O formato que liga o agente de IA às ferramentas externas; um servidor anuncia ferramentas, recursos e skills por esse protocolo.
- Agente: Um programa que usa um modelo de linguagem para decidir passos e chamar ferramentas.
- Janela de contexto: A memória de trabalho do modelo, limitada em tamanho, onde entram instruções, histórico e definições de ferramentas.
- Ferramenta (tool): Uma ação que o servidor MCP oferece, com nome, descrição e esquema de parâmetros; no mcpfs, vira script Bash executável.
- Recurso: Dado que o servidor MCP disponibiliza para leitura, identificado por URI; no mcpfs, vira arquivo.
- Skill: Pacote de instrução e arquivos de apoio da extensão MCP Skills; no mcpfs, vira diretório com SKILL.md.
- Catálogo: A lista completa de ferramentas, recursos e skills de um servidor, processada na montagem.
- Descoberta: A fase que percorre o catálogo do servidor, seguindo a paginação, para montar a árvore de arquivos.
- FUSE: Mecanismo do Linux que permite montar um sistema de arquivos implementado em espaço de usuário.
- Virtio-fs: protocolo para compartilhar um sistema de arquivos do host com uma máquina virtual; vhost-user é a variante em que o backend roda num processo separado, comunicado por socket.
- Stdio: modo em que o servidor MCP roda como processo local, conversando pela entrada e saída padrão; no mcpfs, entra com o prefixo stdio://.
- Streamable HTTP: Transporte HTTP para MCP, incluindo SSE por requisição, usado para servidores remotos.
- SSE: Server-Sent Events, mecanismo de eventos enviados pelo servidor numa conexão HTTP.
- Bearer token: Token de acesso enviado em cabeçalho de autenticação; no mcpfs, vem de MCPFS_BEARER_TOKEN ou de --bearer-token-env.
- SHA-256: Função de resumo criptográfico usada para verificar digestos de arquivos de skill e gerar nomes de caminhos muito longos.
- Xattr: atributo estendido de um arquivo, usado para guardar o URI original e o nome da ferramenta.
- Stdout / stdin: saída padrão e entrada padrão de um processo, o par que permite encadear comandos com pipe.
- Cargo: Gerenciador de pacotes e ferramenta de compilação do Rust.
- VMM: Monitor de máquina virtual, como o QEMU, que conecta o socket ao dispositivo virtio-fs da convidada.
- Inode: a estrutura do sistema de arquivos que representa um arquivo ou diretório; os números de limite do mcpfs contam nós projetados desse tipo.

Fonte: <https://github.com/openai/mcpfs>

## Para onde ir depois

- Rode o exemplo de servidor único do repositório com ./examples/fuse-single/run.sh. Ele monta o fixture Python incluído no projeto, lê um recurso e uma skill, invoca uma ferramenta e desmonta ao sair, mostrando o ciclo completo num ambiente controlado.
- Percorra os exemplos por adaptador, fuse-single e fuse-multi para FUSE, qemu-single e qemu-multi para QEMU virtio-fs, e compare como a sintaxe muda entre servidor único e servidores nomeados.
- Leia a página do servidor MCP de documentação da OpenAI, em https://developers.openai.com/learn/docs-mcp, que é o alvo usado nos exemplos de montagem.
- Consulte a documentação de backends vhost-user do QEMU para entender as opções de memória compartilhada e do dispositivo vhost-user-fs-pci usadas no modo VM.
- Estude a extensão MCP Skills, que define o formato dos pacotes que aparecem sob skills/ na montagem.
- Para praticar: Monte um servidor em que você já confia, escreva um script de shell que encadeie duas ferramentas pela saída padrão e pela entrada padrão, e então remova o script e refaça a mesma coisa só com o que o agente descobriu sozinho dentro da pasta.

Fonte: <https://github.com/openai/mcpfs>

## Além do vídeo

- A divisão interna em crates: Mcpfs fornece os comandos comuns de ferramenta e de busca e o auxiliar da convidada; mcpfs-fusefs adapta o VFS a uma montagem FUSE local; mcpfs-virtiofs adapta o VFS às requisições de sistema de arquivos da convidada nas filas vhost-user; mcpfs-vfs é dono das sessões MCP, do namespace, dos caches de recurso e skill, dos descritores abertos e da seleção do resultado da ferramenta; mcpfs-ioctl mapeia o VFS para a ABI Linux de invocação de ferramenta usada pelos dois adaptadores.
- As skills listadas com skill:// também ficam visíveis sob skills/, e uma skill declarada por extensão com outro esquema de URI vive em skills/~scheme/<scheme>/…
- A enumeração de skills dinâmicas usa resources/directory/read quando disponível, seguindo manifestos paginados.
- Um descritor de arquivo aberto mantém uma cópia consistente ao longo de buscas e leituras parciais; até o arquivo ser aberto, o tamanho vem da listagem, ou é zero se o servidor não informou.
- Uma resposta de várias partes vira um array JSON que preserva os blocos de conteúdo individuais, enquanto texto vira UTF-8 e blob vira os bytes decodificados.
- O transporte remoto cobre Streamable HTTP, incluindo SSE por requisição, e o modo stdio inclui pontes autenticadas.
- A validação no convidado do modo virtio-fs foi feita com QEMU, memória compartilhada e socket gerenciado externamente; cada daemon atende uma conexão com uma fila de alta prioridade e uma fila única de requisições.
- O repositório publica uma tabela de exemplos por adaptador: fuse-single, fuse-multi, qemu-single e qemu-multi.
