# A IA achou uma falha. Cadê a prova?

_2026-12-15 · reportagem_

Esta apostila explica o ARTEX, um teste de invasão automatizado com IA que você roda no seu próprio servidor e que prende cada achado à requisição e à resposta HTTP que o comprovam. Você vai entender por que um relatório sem prova exige confiança cega no modelo, como o proxy de gravação na porta 8788 registra o tráfego real e como o sistema confere as citações antes de marcar um achado como verificado. Também vai ver os freios de autonomia, como escopo, aprovação e orçamento de tokens, e o que muda quando o Docker roda no Windows ou no macOS. Ao final, você sabe subir o ambiente com Docker, pegar o token de configuração e checar os pontos que merecem atenção antes de confiar em um relatório.

## O contexto

Teste de invasão é um ataque feito de propósito contra um sistema, para achar falhas antes que um invasor de verdade as encontre. Quem faz esse trabalho precisa de autorização do dono do sistema e de um relatório que diga o que foi encontrado e como reproduzir. Agora, parte desse trabalho passa a ser feita por modelos de linguagem, e isso traz uma pergunta nova: como saber se o que a IA afirmou é verdade?

O ARTEX é um sistema de teste de invasão autônomo com IA. Ele é self-hosted, ou seja, roda na sua infraestrutura, e aceita modelos de diferentes provedores. Ele não é um chat ligado a um scanner: um planejador quebra o objetivo em intenções, e os workers executam essas intenções com ferramentas reais contra o alvo.

O ponto central é o relatório. Se a IA diz que existe uma falha, quem lê precisa acreditar na palavra dela. O projeto adota uma regra para evitar isso: nenhum achado vira verificado sem a prova que o sustenta.

Fonte: <https://github.com/BaaRai/ARTEX>

## Achado sem prova não conta

No ARTEX, um achado só passa a verificado quando existe uma resposta HTTP ligada a ele e trechos literais da evidência. Isso quer dizer que não basta a IA afirmar que há uma falha. Ela precisa mostrar o que o servidor devolveu, palavra por palavra.

Essa regra muda a forma como você lê o relatório. Cada achado aponta para a requisição exata que o sustenta. Imagine que a IA diga que um parâmetro de busca é vulnerável: você consegue abrir o envio feito e a resposta que o servidor devolveu, e verificar se o trecho citado está lá. Um achado sem essa ligação não ganha o status de verificado.

Os achados também carregam um nível de prova (POE), um status de verificação e uma nota. O status de verificado depende da prova vinculada e das citações literais, e não de uma conclusão do modelo.

Fonte: <https://github.com/BaaRai/ARTEX>

## Planejador, workers e os dois grafos

![O planejador despacha intenções; o worker executa, grava e para, até o prove_goal.](figuras/03-planejador-workers-e-os-dois-grafos.png)

_O planejador despacha intenções; o worker executa, grava e para, até o prove_goal._

O planejador lê o estado do teste e decide quais intenções despachar. Ele só abre uma nova direção quando existe algo ainda não coberto. Cada worker pega uma intenção, executa com ferramentas reais, grava o que encontrou de volta e para. O ciclo se repete a cada mudança no grafo, até que o objetivo seja comprovado e a tarefa seja fechada com prove_goal.

O ARTEX separa duas coisas. O grafo de ativos, compartilhado entre tarefas, registra o que existe: domínios, subdomínios, serviços e endpoints. O grafo de exploração, de cada tarefa, registra o que foi tentado, o que produziu e por quê. Âncoras ligam intenções, fatos e achados aos ativos que eles tocaram.

Na prática, isso forma uma trilha de auditoria. Você consegue ver quais intenções testaram um determinado ativo e quais achados saíram dessa exploração.

Fonte: <https://github.com/BaaRai/ARTEX>

## Proxy de gravação na porta 8788

![O proxy na porta 8788 fica entre a ferramenta e o alvo e grava o tráfego.](figuras/04-proxy-de-gravacao-na-porta-8788.png)

_O proxy na porta 8788 fica entre a ferramenta e o alvo e grava o tráfego._

O proxy de gravação é um intermediário que fica entre a ferramenta e o alvo, e escuta na porta 8788. Cada chamada de Bash ou HTTP feita pelas ferramentas passa por ele e fica registrada com o que foi enviado e com o que voltou.

Pense nessa porta como uma catraca: o tráfego passa por ali antes de chegar ao alvo, e é nesse ponto que a gravação acontece. O proxy usa um certificado próprio, gerado pelo projeto, e por isso consegue registrar também conexões HTTPS. Com isso, o relatório traz o tráfego real, e não o que o modelo imagina ter acontecido.

No modo sandbox, o tráfego HTTP(S) dos workers também é gravado. O proxy de egress da tarefa confere cada requisição contra o escopo da tarefa e só então a entrega ao proxy de gravação.

Fonte: <https://github.com/BaaRai/ARTEX>

## Conferência das citações antes do status

![A resposta é descompactada antes de a citação ser comparada com o texto.](figuras/05-conferencia-das-citacoes-antes-do-status.png)

_A resposta é descompactada antes de a citação ser comparada com o texto._

Antes de marcar um achado como verificado, o ARTEX confere as citações contra a resposta gravada. A comparação é feita sobre o texto da resposta, e não sobre os bytes comprimidos.

Nem toda resposta chega em texto puro. Muitas vêm comprimidas em gzip ou deflate. Se a checagem comparasse a citação com o conteúdo comprimido, uma citação verdadeira poderia parecer falsa. Por isso o processo descompacta a resposta primeiro e só depois compara.

Para quem lê o relatório, a consequência é direta. Um achado verificado passou por essa conferência. Um achado sem status verificado não passou, mesmo que o texto da IA pareça convincente.

Fonte: <https://github.com/BaaRai/ARTEX>

## Freios: aprovação, escopo e orçamento

Um agente que testa sozinho precisa de freio. O primeiro é a aprovação humana: o ARTEX pode exigir confirmação antes de cada chamada de ferramenta. Regras por comando decidem o que passa sem perguntar, e podem ser por texto, por expressão regular ou por prefixo de argv. Uma regra como ["git","push"] só casa com um comando simples cujo prefixo seja exatamente esse. Cada aprovação registra quem decidiu: uma pessoa, uma regra, o modelo, o sistema ou o turbo.

O escopo define o que pode ser testado. Ativos fora do escopo declarado não são explorados, e as linhas de escopo formam a base da cobertura. Também existe o gate de alvo, que pode recusar alvos declarados que não foram aprovados. Ele vem ligado em tarefas que têm empresa ou regras de ativo vinculadas.

Os orçamentos cortam o consumo. ARTEX_TASK_BUDGET_TOKENS e ARTEX_TASK_BUDGET_TURNS limitam a tarefa inteira, planejador e workers juntos. ARTEX_INTENT_BUDGET_TOKENS e ARTEX_INTENT_BUDGET_TURNS limitam cada execução de worker. Sem valor, ou com zero, o limite fica desligado. Perto do limite, a tarefa entra em encerramento forçado, em que o planejador escreve o resumo e os workers só gravam o que já têm.

Fonte: <https://github.com/BaaRai/ARTEX>

## Modo turbo

O modo turbo aceita sozinho as solicitações de aprovação de alvo e de interceptação da tarefa, sem esperar um operador. Ele vem desligado por padrão e é uma chave por tarefa, definida na criação ou na visão geral da tarefa. Cada decisão automática fica registrada como decidida pelo turbo.

O turbo não substitui os outros controles. O gate de alvo continua ligado, e um alvo ou uma chamada que uma regra de bloqueio recusa continua recusado. Aprovações de comandos que uma regra de negação casa, ou pode casar, ainda esperam um operador. O mesmo vale para mudanças persistentes, como ferramentas customizadas, servidores MCP e skills.

Desligar o turbo interrompe novas decisões automáticas. As decisões já tomadas e os pins que elas criaram continuam válidos até serem revogados.

Fonte: <https://github.com/BaaRai/ARTEX>

## Clonar e configurar o ambiente

O caminho mais direto é o Docker. Primeiro, você clona o repositório oficial, entra na pasta do projeto e copia o arquivo de exemplo de configuração para .env.

No .env, defina POSTGRES_PASSWORD, a senha do banco, e ARTEX_RUNNER_TOKEN, o token que o runner usa para se comunicar com o restante do sistema. Se quiser usar um provedor de modelo já nessa etapa, preencha ANTHROPIC_API_KEY ou OPENAI_API_KEY. A chave também pode ser configurada depois, na interface.

```
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
cp .env.example .env
```

Fonte: <https://github.com/BaaRai/ARTEX>

## Imagens que a tarefa usa

O build vem antes de tudo. O primeiro comando gera a aplicação e o runner. O segundo gera o trabalhador e o proxy de saída. Essas duas imagens são serviços só de build: o runner as cria a cada tarefa, a partir do socket do Docker.

Um docker compose up -d --build comum não gera essas duas imagens. Por isso, em uma instalação nova, a primeira tarefa falha com a mensagem No such image: artex-egress-proxy:local, mesmo com o painel no ar. Rode os dois comandos antes de subir os serviços.

```
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
```

Fonte: <https://github.com/BaaRai/ARTEX>

## Subir os serviços

Com o .env preenchido e as imagens geradas, este comando sobe o banco PostgreSQL, o painel e o runner. Ele roda em segundo plano, por isso o terminal fica livre logo em seguida.

Quando o servidor inicia, ele imprime um token de uso único. Esse token libera a primeira tela de configuração, onde você cria o acesso inicial. A tela fica em http://localhost:8787, no caminho /setup.

```
docker compose up -d
```

Fonte: <https://github.com/BaaRai/ARTEX>

## Pegar o token de configuração

O token de uso único aparece no log do contêiner artex. Este comando filtra a linha que contém o token, sem mostrar o resto do log.

Copie o valor que aparece na linha e cole na tela /setup. Como o token é de uso único, guarde bem o acesso inicial que você criar nessa tela.

```
docker compose logs artex | grep "Setup token"
```

Fonte: <https://github.com/BaaRai/ARTEX>

## Docker Desktop no Windows e no macOS

Quem roda no Windows ou no macOS precisa de um passo a mais. O Docker Desktop monta as pastas do computador de um jeito que não permite o isolamento do agente. Sem o ajuste, o contêiner artex reinicia em loop, porque o teste de isolamento na inicialização falha e o servidor não sobe.

Por isso, em vez do comando normal, use o arquivo docker-compose.desktop.yml por cima do principal. Ele troca as três pastas montadas do computador (data, keys e skills) por volumes gerenciados pelo próprio Docker, que ficam dentro da máquina virtual. Assim, o isolamento continua ligado e o sistema sobe.

Não use a opção -dev-insecure-no-isolation para contornar esse erro. Ela desliga o isolamento, que é justamente a proteção que esse ajuste mantém.

```
docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d
```

Fonte: <https://github.com/BaaRai/ARTEX>

## Migrar dados de uma instalação com pastas do host

Se a instalação anterior usa pastas do host e o banco PostgreSQL já guarda segredos cifrados, semeie os volumes de chaves e de dados antes do primeiro up. Sem isso, o ARTEX recusa iniciar contra um banco com segredos cifrados e um volume de chaves vazio. Outra saída é definir ARTEX_SECRET_KEY.

Os comandos abaixo criam o contêiner sem iniciá-lo e copiam as pastas keys e data para os volumes. Depois disso, siga com o comando de subida do Docker Desktop.

```
docker compose -f docker-compose.yml -f docker-compose.desktop.yml create artex
docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./keys/. artex:/app/keys
docker compose -f docker-compose.yml -f docker-compose.desktop.yml cp ./data/. artex:/app/data
```

Fonte: <https://github.com/BaaRai/ARTEX>

## Projeto aberto sob AGPL-3.0

O ARTEX é uma continuação comunitária do Autumn-27/ARTEX, sob a licença AGPL-3.0. Isso significa que dá para ler, rodar e modificar o código.

A AGPL-3.0 também exige reciprocidade. Quem modifica o projeto e o oferece a usuários pela rede precisa disponibilizar o código-fonte completo correspondente. Obras derivadas também precisam ser abertas sob a mesma licença.

Self-hosted quer dizer que a instalação fica com você. Mesmo assim, os dados de teste seguem para o modelo que você configurar. Por isso, a escolha do provedor pesa na decisão. Uma alternativa é um modelo local com Ollama, configurado como provedor sem chave, com o endereço padrão http://127.0.0.1:11434/v1.

Fonte: <https://github.com/BaaRai/ARTEX>

## Como funciona na prática

Exemplo: imagine um teste autorizado contra um formulário de login. O planejador despacha uma intenção para esse endpoint. O worker envia as requisições por ferramentas reais, e o proxy de gravação na porta 8788 registra o envio e a resposta. Se a resposta vier comprimida em gzip, o ARTEX descompacta antes de procurar o trecho que o achado cita.

Quando o trecho aparece na resposta gravada, o achado tem prova vinculada e citação literal, e pode ser marcado como verificado. Se o trecho não aparece, o achado não ganha esse status, independentemente do texto que a IA escreveu.

Fonte: <https://github.com/BaaRai/ARTEX>

## O que fazer hoje

1. Clone o repositório oficial e copie o arquivo .env.example para .env, dentro da pasta ARTEX. Resultado esperado: o arquivo .env existe na raiz do projeto.
2. No .env, preencha POSTGRES_PASSWORD e ARTEX_RUNNER_TOKEN. Resultado esperado: as duas variáveis têm valor e o arquivo está salvo.
3. Gere as imagens de build com os dois comandos da seção de imagens de build. Resultado esperado: as imagens do painel, do runner, do trabalhador e do proxy de saída são geradas sem erro.
4. Suba os serviços com o comando da seção de subida. No Windows ou no macOS, use o comando com o arquivo desktop. Resultado esperado: o banco, o painel e o runner iniciam, e o contêiner artex não reinicia em loop.
5. Leia o token com o comando da seção de token de configuração. Resultado esperado: aparece uma linha com o token de uso único.
6. Abra http://localhost:8787 e cole o token na tela /setup para criar o acesso inicial. Resultado esperado: a tela aceita o token e segue para a criação do acesso.

Fonte: <https://github.com/BaaRai/ARTEX>

## O que conferir

- Erro No such image: artex-egress-proxy:local na primeira tarefa: as imagens de build não foram geradas. Rode os dois comandos de build e tente de novo.
- Contêiner artex reiniciando em loop no Windows ou no macOS: use o arquivo docker-compose.desktop.yml por cima do principal. Não desligue o isolamento para contornar o erro.
- Por padrão, a interface escuta só em 127.0.0.1. Para acessar de outra máquina, ARTEX_BIND_ADDR=0.0.0.0 no .env expõe o painel na rede. O token de configuração protege a primeira configuração, mas o painel fica acessível a quem alcançar a porta.
- No .env, coloque entre aspas um valor que contenha #, e escreva $$ para um $ literal. As variáveis ARTEX_PG_* recebem a senha sem codificação, por isso aspas no shell.
- Backup: o dump do banco sozinho não restaura segredos cifrados. Guarde a pasta keys junto com o dump, pois ela tem o arquivo secret.key, gerado na primeira inicialização.
- Os dados de teste seguem para o modelo que você configurar. Escolha o provedor com isso em mente.
- Com o turbo ligado, as aprovações de alvo e de interceptação são aceitas sozinhas. Deixe-o desligado se você quer revisar cada chamada.
- Use o ARTEX só contra sistemas que você possui ou que está autorizado a testar, dentro do escopo combinado.

Fonte: <https://github.com/BaaRai/ARTEX>

## Glossário

- Teste de invasão: ataque autorizado e planejado contra um sistema, para achar falhas antes de um invasor real.
- Self-hosted: software instalado e operado na sua própria infraestrutura.
- Planejador: componente que lê o estado do teste e decide quais intenções despachar.
- Worker: componente que pega uma intenção, executa com ferramentas reais e grava o resultado de volta.
- Intenção: direção de teste dada a um worker, com os ativos que ela toca.
- Proxy MITM: intermediário entre a ferramenta e o alvo, que lê o tráfego, inclusive HTTPS.
- CA (autoridade certificadora): certificado usado pelo proxy para registrar conexões HTTPS.
- Requisição e resposta HTTP: o envio feito ao servidor e o que ele devolveu. São a prova de cada achado.
- Gzip e deflate: formas de compactar respostas HTTP. Precisam ser descompactadas antes da comparação de texto.
- Citação literal: trecho exato da resposta que sustenta um achado.
- Aprovação humana: confirmação de um operador antes de uma chamada de ferramenta.
- Argv: a lista de palavras de um comando. A regra por prefixo compara essas palavras.
- Escopo: conjunto de ativos que podem ser testados.
- Token de uso único: código gerado na inicialização do servidor para a primeira configuração.
- Docker Compose: ferramenta que sobe vários contêineres a partir de um arquivo de configuração.
- Volume: área de armazenamento gerenciada pelo Docker, usada para dados que devem persistir.
- Overlay: arquivo que se soma ao principal e acrescenta ou troca configurações.
- Ollama: programa que roda modelos de linguagem localmente.
- AGPL-3.0: licença de software livre que exige divulgar o código, inclusive para uso pela rede.
- Orçamento de tokens e de turnos: limite de consumo de modelo e de passos de agente por tarefa ou por worker.

## Para onde ir depois

- Leia o guia de instalação no repositório oficial, em https://github.com/BaaRai/ARTEX, antes de rodar o ARTEX em uma máquina real.
- Configure um provedor de modelo em System → LLM e defina os orçamentos de tokens antes de uma tarefa longa.
- Pratique em um alvo seu ou em um laboratório autorizado: crie uma tarefa com escopo pequeno e leia um achado até a resposta HTTP que o sustenta.
- Revise o escopo e as regras de aprovação antes de ligar o modo turbo em qualquer tarefa.

## Além do vídeo

- Rotação de workers entre vários perfis de LLM (multi-LLM worker rotation), com ordem de provedores e failover por tarefa.
- Ghidra como sidecar opcional de análise estática de binários, com ferramentas ghidra_* que decompilam funções e listam strings, sem executar o binário.
- Sincronização de ativos a partir do ScopeSentry, por projeto ou por tarefa, mesclada pelo escopo da empresa.
- Replay de requisições capturadas e loop de reteste de vulnerabilidades, com estados Still reproducible, Fixed e Cannot confirm.
- Perfis de ruído (ARTEX_NOISE_PROFILE=quiet|balanced|aggressive), com limites por host, recuo em 429 e 503 e cache curto de GET.
- Extensão de navegador para capturar sessões autenticadas, incluindo login com captcha e 2FA, e enviar o tráfego ao armazenamento do ARTEX.
- Navegador compartilhado opcional, com visualização ao vivo e assumir o controle para resolver desafios de verificação (-shared-browser).
- Instalação por imagem publicada no GHCR (ghcr.io/baarai/artex) com docker-compose.ghcr.yml, e instalação por binários dos Releases com start.sh.
- Backups com scripts/backup.sh e publicação atrás de um reverse proxy com nginx, incluindo ARTEX_TRUSTED_PROXIES para a limitação de login por IP.
- Armazenamento de arquivos de tarefas em S3 compatível (ARTEX_ARCHIVE_STORAGE=s3).
