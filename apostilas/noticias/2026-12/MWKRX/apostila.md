# Seu agente carrega ferramentas que nunca vai usar

_2026-12-12 · noticia_

A OpenAI publicou o mcpfs, um projeto de código aberto que monta um servidor MCP como uma pasta comum do sistema de arquivos. Em vez de carregar de antemão a definição de todas as ferramentas, o agente explora a pasta sob demanda, com comandos como ls e cat. Esta apostila explica o conceito, mostra como montar e testar o projeto no Linux e aponta os cuidados. O projeto é uma demo para desenvolvedores, não está pronto para produção e só deve receber servidores em que você confia.

## O fato

A OpenAI publicou o mcpfs, um projeto de código aberto disponível no GitHub, no repositório openai/mcpfs. Ele se chama MCP Filesystem Tools e faz uma troca de lógica: em vez de expor ao agente a lista completa de ferramentas logo no começo, ele transforma o servidor MCP em um diretório que o agente pode percorrer.

A ideia é tratar as ferramentas como arquivos. Quem monta agentes passa a ter uma forma nova de conectar servidores MCP, sem mudar o protocolo em si.

Fonte: <https://github.com/openai/mcpfs>

## Por que isso importa

MCP é o protocolo que liga modelos de IA a ferramentas e fontes externas. Um servidor MCP expõe ferramentas que o agente pode chamar, recursos que ele pode ler e, em alguns casos, skills, que são pacotes de instruções e arquivos de apoio.

O contexto é o texto que o modelo lê em uma conversa. Tudo o que entra nele ocupa espaço, e as definições das ferramentas entram antes mesmo da primeira pergunta. Com vários servidores conectados, esse espaço cresce, mesmo quando o agente vai usar apenas uma ferramenta. Esse é o problema que o mcpfs tenta atacar.

Fonte: <https://github.com/openai/mcpfs>

## Como o servidor vira pasta

![O agente lista o que existe, lê o manual da ferramenta e depois a executa.](figuras/03-como-o-servidor-vira-pasta.png)

_O agente lista o que existe, lê o manual da ferramenta e depois a executa._

O mcpfs monta o servidor MCP como um diretório comum. Para o agente, cada ferramenta vira um comando executável, cada recurso vira um arquivo e cada skill vira uma pasta. Ele não recebe o catálogo inteiro de antemão. Ele lista o que existe, abre o que precisa e executa o que decide usar, do mesmo jeito que faria em qualquer projeto no terminal.

Na prática, isso significa que a descoberta acontece por navegação. Quem conhece o terminal já conhece esse fluxo: listar, ler o manual e rodar. O projeto aposta nessa interface porque ela é familiar para os agentes e para as pessoas.

Fonte: <https://github.com/openai/mcpfs>

## Como a pasta se organiza

Os nomes na pasta seguem a URI original do recurso e o nome da ferramenta. Um servidor que anuncia foo://a/b/c, uma skill chamada demo e uma ferramenta chamada do_stuff aparece assim. A pasta search é o ponto de busca no catálogo. Resources, skills e tools são os três diretórios principais, e cada um só aparece quando tem algo dentro.

Essa organização é o que permite usar ls, cat e os demais comandos do dia a dia sobre o servidor. Uma skill é uma pasta com SKILL.md e os arquivos de apoio dela.

```
search
resources/foo/a/b/c
resources/skill/demo/SKILL.md
skills/demo/SKILL.md
skills/demo/references/guide.txt
tools/do_stuff
```

Fonte: <https://github.com/openai/mcpfs>

## Menos contexto logo no início

![Antes, todas as definições entravam no contexto; depois, só o que o agente usa.](figuras/05-menos-contexto-logo-no-inicio.png)

_Antes, todas as definições entravam no contexto; depois, só o que o agente usa._

O primeiro ganho é a descoberta sob demanda. O agente carrega o que decide usar, e não todas as definições de uma vez. Quem tem muitas ferramentas conectadas sente essa diferença no espaço que sobra para a conversa.

O tamanho exato da economia depende de quantas ferramentas o seu servidor expõe e de quantas o agente realmente usa. A tese do projeto é essa: a descoberta acontece quando é necessária.

Fonte: <https://github.com/openai/mcpfs>

## Ferramentas de linha de comando entram no fluxo

O segundo ganho é a composição. Como a ferramenta é um comando executável, a saída de um comando pode alimentar outro com pipes do Unix. Ferramentas de linha de comando que você já usa entram no fluxo sem uma camada nova de integração.

Pipe é o recurso do shell que encaminha a saída de um comando para a entrada de outro. Com o mcpfs, uma ferramenta do servidor pode participar desse encadeamento como qualquer outro programa.

Fonte: <https://github.com/openai/mcpfs>

## Ambientes isolados

O terceiro ganho aparece em ambientes isolados, como máquinas virtuais. O mcpfs pode servir o diretório para um convidado Linux por virtio-fs, um mecanismo que compartilha arquivos entre o host e a máquina virtual por um socket. Dentro do convidado, o compartilhamento é montado como somente leitura.

O protocolo MCP continua o mesmo. O que muda é a forma de entregar o servidor ao agente. Cada daemon atende uma conexão do hipervisor, então para uma nova conexão é preciso iniciar outro daemon.

```
mount -t virtiofs -o ro mcpfs /mnt/mcp
```

Fonte: <https://github.com/openai/mcpfs>

## Antes de começar

O projeto foi descrito para Linux. Para compilar, você precisa de Rust e Cargo, de um compilador C, de pkg-config e dos cabeçalhos de desenvolvimento do OpenSSL, porque o backend TLS depende deles. A compilação gera três binários: mcpfs-fusefs para montagens locais, mcpfs-virtiofs para o backend de máquina virtual e mcpfs como auxiliar do convidado.

Para montar localmente com FUSE, o usuário precisa de acesso a /dev/fuse e do auxiliar fusermount3, da versão FUSE 3. Os scripts das ferramentas usam Bash. Rode os comandos a partir da raiz do repositório.

```
cargo build --workspace --locked --release
```

Fonte: <https://github.com/openai/mcpfs>

## Os números

![Teto de 262144 nós projetados; acima disso a montagem falha na descoberta.](figuras/09-os-numeros.png)

_Teto de 262144 nós projetados; acima disso a montagem falha na descoberta._

O projeto define alguns limites. Eles mostram até onde a pasta pode crescer e quando a montagem falha.

- 262.144 nós projetados: é o teto de entradas que a descoberta reserva, somando todos os servidores de uma mesma montagem. Se o catálogo passar desse limite, a montagem falha durante a descoberta. Como cada caminho reserva espaço para suas pastas-pai, a estimativa pode ser maior que o número final de entradas.
- 64 MiB de orçamento de catálogo: é o limite compartilhado por todos os servidores de uma montagem, contando entradas, scripts gerados e o índice de busca. Se o catálogo passar desse valor, a montagem não inicia. Esse número não é o consumo total de memória do processo, que pode ser maior enquanto as respostas chegam.
- 64 KiB de ajuda por ferramenta: é o tamanho máximo da ajuda detalhada que o --help mostra. Acima disso, aparece uma mensagem curta de uso.

Fonte: <https://github.com/openai/mcpfs>

## O que muda para você

Exemplo: imagine que você monta um agente que consulta a documentação de uma API. Em vez de receber de antemão todas as ferramentas do servidor de documentação, o agente lista a pasta tools, lê o --help da ferramenta de busca e só então a executa. A busca pode ser encadeada com outros comandos do terminal, como qualquer programa.

Para você, a mudança é de desenho. O servidor deixa de ser uma lista que entra inteira no contexto e passa a ser um lugar que o agente percorre. Isso exige que o agente saiba usar o terminal, o que os agentes atuais já fazem com as ferramentas que recebem.

Fonte: <https://github.com/openai/mcpfs>

## O que fazer hoje

Os passos abaixo usam o servidor público de documentação da OpenAI, montado em /tmp/openai-docs. A montagem roda em primeiro plano, então use dois terminais: um para o mount e outro para explorar.

1. no primeiro terminal, crie o ponto de montagem e monte o servidor com o comando de mount. Resultado esperado: o terminal fica ocupado, e a pasta /tmp/openai-docs passa a mostrar o conteúdo do servidor.
2. no segundo terminal, liste as ferramentas com ls /tmp/openai-docs/tools. Resultado esperado: aparecem os comandos, entre eles list_api_endpoints e search_openai_docs.
3. peça a ajuda da ferramenta com --help. Resultado esperado: o texto com nome, descrição e parâmetros da ferramenta.
4. rode a ferramenta list_api_endpoints. Resultado esperado: a chamada imprime o resultado no terminal.
5. rode a busca com --pretty, --query e --limit. Resultado esperado: a resposta em JSON indentado, com no máximo um resultado.
6. desmonte com fusermount3 -u -- /tmp/openai-docs. Resultado esperado: a pasta deixa de mostrar o servidor e o primeiro terminal volta a responder.

```
mkdir -p /tmp/openai-docs
target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs
ls /tmp/openai-docs/tools
/tmp/openai-docs/tools/list_api_endpoints --help
/tmp/openai-docs/tools/list_api_endpoints
/tmp/openai-docs/tools/search_openai_docs --pretty --query 'Responses API streaming' --limit=1
fusermount3 -u -- /tmp/openai-docs
```

Fonte: <https://github.com/openai/mcpfs>

## O que conferir

O projeto é uma demo para desenvolvedores e não está pronto para produção. Teste antes de colocar qualquer parte dele em uso real.

- Use só servidores MCP em que você confia. Montar um servidor processa o catálogo dele imediatamente, antes de você abrir um arquivo ou rodar uma ferramenta.
- Um servidor lento ou com defeito atrasa a montagem de todos os servidores do mesmo mount. Ao combinar servidores, considere essa dependência.
- Quando usar um token de acesso, prefira um endereço https://. Com http://, o token é enviado em texto claro.
- Uma ferramenta executada pode agir com as credenciais MCP do backend. Quem tem permissão para executar as ferramentas montadas age com essas credenciais.
- Em alguns programas que usam sendfile, um recurso aberto pela primeira vez pode aparecer com tamanho zero até o kernel atualizar os atributos. Uma leitura direta, como dd if=/mnt/mcp/resources/example, traz os bytes na hora.
- Menos contexto é o efeito esperado da descoberta sob demanda. Quanto você economiza depende de quantas ferramentas o seu servidor expõe e de quantas o agente usa de fato.

Fonte: <https://github.com/openai/mcpfs>

## Glossário

- MCP: protocolo que liga modelos de IA a ferramentas e fontes externas.
- Contexto: o texto que o modelo lê em uma conversa. Tudo o que entra nele ocupa espaço.
- FUSE: sistema que permite montar algo, como um servidor, como uma pasta comum no Linux.
- Pipe: recurso do shell que envia a saída de um comando para a entrada de outro.
- Skill: pacote de instruções e arquivos de apoio que o agente pode ler, organizado como pasta com um arquivo SKILL.md.
- virtio-fs: mecanismo que compartilha arquivos entre o host e uma máquina virtual.
- Daemon: programa que roda em segundo plano e atende pedidos continuamente.

## Para onde ir depois

Para testar sem montar nada à mão, rode o exemplo de um servidor com FUSE a partir da raiz do repositório com ./examples/fuse-single/run.sh. Ele monta o servidor de exemplo, lê um recurso e uma skill, executa uma ferramenta e desmonta ao sair.

Depois, leia o README de fuse-multi para ver como combinar mais de um servidor na mesma montagem, com os nomes merged. Use essa etapa só com servidores em que você confia.

Fonte: <https://github.com/openai/mcpfs>

## Além do vídeo

- Montagem de vários servidores na mesma pasta, com a opção --server e os nomes unificados em tools, resources e skills
- Prefixo ~server- para servidores com nomes reservados como search, tools, resources e skills
- Token de acesso com MCPFS_BEARER_TOKEN e a opção --bearer-token-env em servidores nomeados
- Montagem de servidor por stdio com --command
- Mapeamento de nomes com ~empty, ~opaque, ~suffix, ~value e codificação percentual
- Verificação de skills por SHA-256 e extensão MCP Skills
- Atributos xattr com a URI original e o nome da ferramenta
- Opções de saída JSON com --pretty e entrada por stdin
- Configuração do QEMU com memória compartilhada e o dispositivo vhost-user-fs-pci
- Exemplo multi-servidor com QEMU no exemplo qemu-multi
