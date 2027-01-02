# Quantos sites mostram o seu @? Maigret checa 500 de uma vez

_2027-01-02 · tutorial_

Esta apostila ensina a usar o Maigret, uma ferramenta de linha de comando que procura um nome de usuário em mais de 30.000 sites e reúne as páginas onde ele aparece. Você aprende a instalar pelo pip, a rodar a busca padrão e a fazer a varredura completa. Depois, vê como filtrar por tag e palavra-chave, gerar relatórios HTML e exportar dados para outros programas. A apostila também cobre o resumo com IA, o grafo, a interface web e um teste para identificar falso positivo. Cada passo diz o resultado esperado, para você conferir se deu certo.

## O que você terá no fim

Ao seguir esta apostila, você roda o Maigret no terminal e pesquisa um nome de usuário em centenas de sites com uma linha de comando. Você também aprende a limitar a busca por categoria e por país, a gerar relatórios em HTML e a exportar os dados em formatos que programas leem.

Na parte final, você usa a saída em script, liga uma chave de API para obter o resumo feito por IA, monta um grafo de ligações e sobe a interface web local. Por último, testa se um achado é falso positivo antes de confiar nele.

Fonte: <https://github.com/soxoj/maigret>

## Como isso funciona

![Barras comparando os 500 sites da busca padrão com a base de mais de 30.000 sites.](figuras/02-como-isso-funciona.png)

_Barras comparando os 500 sites da busca padrão com a base de mais de 30.000 sites._

O Maigret recebe um nome de usuário e verifica, site por site, se existe uma conta com esse nome. Ele trabalha com uma base de sites que tem mais de 30.000 endereços. Quando encontra a conta, reúne as informações disponíveis nas páginas de perfil e mostra o endereço de cada página encontrada.

A base não é checada toda de uma vez em toda rodada. A busca padrão cobre os 500 sites de maior tráfego, que é a fatia mais rápida. A varredura completa usa a base inteira, e os filtros por tag reduzem o alcance a categorias ou países específicos.

Cada achado é uma indicação que pede conferência. Um homônimo pode usar o mesmo nome de usuário, e um site pode mostrar uma conta que não existe. Por isso a apostila inclui um teste de falso positivo e uma forma de separar bloqueio de conta inexistente.

Fonte: <https://github.com/soxoj/maigret>

## Antes de começar

Você precisa de Python na versão 3.10 ou mais nova. O próprio README do repositório indica esse mínimo, e a instalação usa o pip, o gerenciador de pacotes do Python. Também precisa de um terminal aberto e de um nome de usuário para testar.

Escolha um nome que você tem direito de pesquisar, como o seu. A ferramenta é para fins educacionais e legais, e quem roda a busca responde pela legislação do seu país.

A instalação tem uma linha. Ela baixa o Maigret pelo pip e libera o comando maigret no terminal, em qualquer pasta.

```
pip install maigret
```

Fonte: <https://github.com/soxoj/maigret>

## Passo 1: rode a busca padrão

1. Abra o terminal e rode o comando abaixo, colocando o nome de usuário no lugar de username. Resultado esperado: o Maigret começa a checar os sites da busca padrão.
2. Aguarde o fim da rodada. A base de sites vem do repositório e é atualizada a cada 24 horas, mas, se o download falhar ou você estiver offline, a base embutida no pacote assume a checagem. Resultado esperado: a busca termina mesmo sem a base nova.
3. Leia a saída. Cada rede onde o perfil apareceu vem com o endereço da página. Resultado esperado: uma lista de redes com um link para cada conta encontrada.

```
maigret username
```

Fonte: <https://github.com/soxoj/maigret>

## Passo 2: use o executável do Windows

Quem não quer instalar Python pode usar a versão empacotada para Windows, que vem como um arquivo único. Ela dispensa a instalação pelo pip.

1. Baixe o arquivo maigret_standalone.exe na página de Releases do repositório. Resultado esperado: o arquivo aparece na pasta de downloads.
2. Dê duplo clique no arquivo. O programa pede o nome de usuário, roda a busca padrão e segura a tela no final. Resultado esperado: a lista de redes e os links ficam visíveis para você copiar antes de a janela fechar.
3. Para usar opções extras, abra o Prompt de Comando ou o PowerShell e entre na pasta de downloads antes de chamar o arquivo. Resultado esperado: o terminal encontra maigret_standalone.exe e roda com o relatório HTML. Se o terminal não achar o arquivo, o caminho está errado, e a correção é entrar na pasta de downloads primeiro.

```
cd %USERPROFILE%\Downloads
maigret_standalone.exe USERNAME --html
```

Fonte: <https://github.com/soxoj/maigret/releases>

## Passo 3: faça a varredura completa

A busca padrão cobre uma fatia pequena da base. Para checar a base inteira, use a bandeira -a. Ela é a forma de cobrir mais de 30.000 sites, e a rodada fica bem mais longa.

1. Digite os nomes separados por espaço na mesma linha, como no exemplo. Resultado esperado: o Maigret checa os nomes um a um na fila de sites.
2. Inclua -a ao final da linha para cobrir todos os sites disponíveis. Resultado esperado: a rodada cobre a base inteira, com mais tempo de espera.
3. Se aparecerem erros 403 ou timeout, consulte o TROUBLESHOOTING.md do repositório. Resultado esperado: você encontra a orientação para esses casos.

```
maigret user1 user2 user3 -a
```

Fonte: <https://github.com/soxoj/maigret>

## Passo 4: filtre por tag e palavra-chave

A lista inteira costuma trazer ruído. Filtros por tag cortam a busca por categoria ou por país. Palavras-chave fazem outra coisa: marcam as páginas que citam os termos que importam para o seu caso, o que ajuda a separar um perfil técnico de um homônimo.

1. Filtre por categoria com --tags, separando as etiquetas por vírgula. No exemplo, photo e dating. Resultado esperado: só as redes marcadas com essas tags entram na busca.
2. Restrinja por país com --tags us. Resultado esperado: a busca roda apenas nos sites marcados com essa tag.
3. Use --keywords com termos específicos do alvo. Resultado esperado: os sites cuja página cita os termos aparecem marcados com [++] em verde.
4. Escolha palavras específicas. Termos genéricos marcam muitas páginas, e a marcação perde o valor para separar um perfil.

```
maigret user --tags photo,dating
maigret user --tags us
maigret user --keywords python rust
```

Fonte: <https://github.com/soxoj/maigret>

## Passo 5: gere relatórios e exporte os dados

Uma rodada na tela serve para você ver o resultado. Para enviar o resultado a outra pessoa, ou para outro programa ler, o arquivo é o que importa. O HTML gera uma página navegável. O PDF, o XMind e o texto puro seguem a mesma lógica, e o JSON, o CSV e o TXT entregam dados.

1. Gere o relatório HTML com --html. Resultado esperado: uma página navegável com as redes encontradas e o link de cada conta, que abre no navegador.
2. Gere PDF ou XMind com --pdf e --xmind. Resultado esperado: o arquivo do formato pedido. O PDF exige a instalação indicada nos cuidados desta apostila.
3. Exporte JSON linha a linha com --json ndjson. Resultado esperado: um registro por linha, pronto para leitura por código.
4. Exporte para planilha com --csv e para texto puro com --txt. Resultado esperado: arquivos que você abre numa planilha ou cola numa nota.

```
maigret user --html
maigret user --pdf
maigret user --xmind
maigret user --json ndjson
maigret user --csv
maigret user --txt
```

Fonte: <https://github.com/soxoj/maigret>

## Passo 6: rode o Maigret dentro de um script

Quando o destino é um script ou um agente, a tela deixa de servir. A linha pensada para programa remove cor, remove a barra de progresso e grava os arquivos em uma pasta fixa. O programa lê o arquivo, e não o texto do terminal. Essa separação deixa o fluxo estável, mesmo quando a saída visual muda.

1. Rode a linha abaixo. Resultado esperado: os arquivos em NDJSON ficam na pasta ./out, sem cor e sem barra de progresso.
2. O nome de usuário entra na posição de user, porque a ferramenta não tem opção --username. Resultado esperado: a linha aceita o nome sem flag própria.
3. Acrescente --print-errors para a tela mostrar os erros de checagem. Resultado esperado: um site que bloqueia a consulta aparece como erro, separado de uma conta inexistente.
4. Guarde os arquivos de rodadas diferentes em pastas separadas. Resultado esperado: você compara o histórico de uma rodada com a seguinte.

```
maigret user -J ndjson -fo ./out --no-color --no-progressbar
```

Fonte: <https://github.com/soxoj/maigret>

## Passo 7: configure a chave da API e peça o resumo com IA

![Fluxo da análise com IA: o relatório é montado, enviado à API e o resumo aparece no termin](figuras/10-passo-7-configure-a-chave-da-api-e-peca-.png)

_Fluxo da análise com IA: o relatório é montado, enviado à API e o resumo aparece no termin_

O modo de análise monta um relatório interno com os achados e o envia a um serviço compatível com a API da OpenAI. A resposta chega como resumo neutro no terminal. Antes de rodar, a chave precisa estar disponível para a ferramenta.

1. Defina a chave como variável de ambiente no terminal com export OPENAI_API_KEY=sk-... Resultado esperado: a variável fica disponível naquele terminal, e a análise consegue autenticar a chamada.
2. Como alternativa, a chave pode ficar no arquivo settings.json, no campo openai_api_key. Resultado esperado: a análise usa a mesma chave sem depender da variável.
3. Rode a análise com --ai. Resultado esperado: um texto curto com nome provável, local, ocupação, interesses, idiomas, nível de confiança e pistas de follow-up. Durante a análise, o progresso site por site some da tela.
4. Troque o modelo com --ai-model gpt-4o-mini. Resultado esperado: a análise roda com o modelo indicado.
5. O endereço padrão da API é https://api.openai.com/v1. O campo openai_api_base_url do settings.json aponta para outro serviço compatível, como Azure OpenAI, OpenRouter ou um servidor local. Resultado esperado: a análise passa a chamar o endereço que você configurou.

```
export OPENAI_API_KEY=sk-...
maigret user --ai
maigret user --ai --ai-model gpt-4o-mini
```

Fonte: <https://github.com/soxoj/maigret>

## Passo 8: monte o grafo das ligações

![Grafo em que cada achado vira um nó ligado ao nome pesquisado e às outras contas do mesmo](figuras/11-passo-8-monte-o-grafo-das-ligacoes.png)

_Grafo em que cada achado vira um nó ligado ao nome pesquisado e às outras contas do mesmo_

O grafo mostra ligações entre contas que a lista em linha esconde. Cada achado vira um nó, e os nós ficam ligados ao nome pesquisado e às outras contas do mesmo dono. Para análise mais pesada, o Maigret gera um script para o Neo4j, um banco de dados de grafo.

1. Gere o grafo interativo com --graph. Resultado esperado: uma página HTML de visualização que abre no navegador.
2. Gere o script do Neo4j com --neo4j. Resultado esperado: um arquivo report_user_neo4j.cypher na pasta de trabalho.
3. Importe o script pelo cypher-shell, trocando <password> pela senha do Neo4j. Resultado esperado: o grafo entra no banco. A reimportação é idempotente, então repetir a importação do mesmo relatório não duplica os dados.

```
maigret user --graph
maigret user --neo4j
cypher-shell -u neo4j -p <password> < report_user_neo4j.cypher
```

Fonte: <https://github.com/soxoj/maigret>

## Passo 9: abra a interface web local

A interface web reúne, numa página só, o campo de nome, o grafo dos resultados e o download dos relatórios em todos os formatos. Ela é útil quando você precisa mostrar o resultado a alguém que não vai usar o terminal.

1. Suba a interface com o comando abaixo. Resultado esperado: a interface fica disponível na porta 5000.
2. Abra http://127.0.0.1:5000 no navegador. Resultado esperado: uma página com campo para digitar o nome, o grafo e os downloads.
3. Se a porta estiver ocupada, troque o número da porta e recarregue a página. Resultado esperado: a interface sobe na porta nova.

```
maigret --web 5000
```

Fonte: <https://github.com/soxoj/maigret>

## Exemplo completo

Exemplo: Você tem um nome de usuário e quer saber em quais redes ele aparece. Comece pela busca padrão, que cobre os 500 sites de maior tráfego. A lista mostra as redes encontradas e o endereço de cada página.

Se a lista ficar grande demais, filtre com --tags photo,dating para ver só as redes de foto e paquera. Quando quiser cobrir a base inteira, use a varredura com -a, sabendo que a rodada demora mais.

Para mostrar o resultado a outra pessoa, gere o relatório com --html. Para alimentar um script, use a linha com NDJSON e a pasta ./out. Antes de confiar em qualquer conta encontrada, rode o teste de falso positivo da seção seguinte.

Fonte: <https://github.com/soxoj/maigret>

## Teste de pronto

Antes de confiar num achado, confira se a ferramenta distingue conta real de conta inventada. O teste usa um nome impossível, uma sequência aleatória de letras e números, num site onde a busca achou o perfil.

- [ ] Troque SiteName pelo nome de um site da sua lista onde a busca encontrou o perfil. Resultado esperado: a checagem roda só nesse site.
- [ ] Se o nome impossível voltar como conta aberta, o achado anterior naquele site é falso positivo. Resultado esperado: a confiança nessa rede cai, e o mesmo cuidado vale para páginas parecidas.
- [ ] Se a saída vier vazia, o resultado do seu alvo continua de pé. Resultado esperado: nenhuma conta aparece para o nome impossível.
- [ ] Repita a busca com o mesmo nome em outra rodada. Resultado esperado: as duas rodadas batem entre si, e uma diferença grande indica instabilidade da página.
- [ ] Rode o teste com --print-errors. Resultado esperado: um site que devolve 403 aparece como erro, separado de uma conta inexistente.

```
maigret qzxvw93kfpl2 --site SiteName
```

Fonte: <https://github.com/soxoj/maigret>

## Erros comuns e cuidados

- Uso: A ferramenta é para fins educacionais e legais. Quem roda a busca responde pela legislação de cada país, como o GDPR e o CCPA.
- Achado é indicação: Um homônimo pode ter o mesmo nome de usuário, e um site pode marcar uma conta inexistente. Confirme com o teste de falso positivo antes de tirar conclusões.
- Bloqueios e timeouts: 403 e timeout aparecem com mais frequência na varredura completa. O TROUBLESHOOTING.md do repositório trata desses casos.
- Nome de usuário: Não existe a opção --username. O nome vai na posição do comando, e a ferramenta não aceita outra forma.
- A geração depende de um pacote extra, instalado com pip install 'maigret[pdf]'. No Linux e no macOS, o PDF também precisa de bibliotecas gráficas do sistema.
- Chave da API: A variável de ambiente vale só no terminal em que foi definida. Em outro terminal, a análise não encontra a chave. Antes de rodar --ai, confira o endereço da API, porque o relatório interno é enviado para esse serviço.
- Neo4j: Sem usuário e senha na linha do cypher-shell, a importação não sobe.
- Tor, I2P e proxy: inicie o daemon antes de rodar o comando, porque o Maigret não gerencia esses gateways.
- Bypass de Cloudflare: O recurso é experimental, e a configuração e o comportamento podem mudar sem garantia de compatibilidade.
- Hospedagem da interface web: Na camada gratuita do Render, o serviço dorme após 15 minutos parado e volta na requisição seguinte. A senha gerada fica em MAIGRET_WEB_PASSWORD, na aba Environment do painel.

```
pip install 'maigret[pdf]'
```

Fonte: <https://github.com/soxoj/maigret>

## Glossário

- Nome de usuário: Identificador que uma pessoa usa numa conta de um site.
- Falso positivo: Achado que aparece como conta, mas a conta não existe naquele site.
- Homônimo: Outra pessoa com o mesmo nome.
- Tag: Etiqueta de categoria ou de país que um site carrega na base.
- Bandeira: Opção passada na linha de comando, como --html ou -a.
- Palavra-chave: Termo que a ferramenta procura dentro da página e marca com [++].
- NDJSON: Formato de JSON com um registro por linha.
- CSV: Tabela em texto, com valores separados por vírgula, que abre em planilha.
- Grafo: Desenho de nós ligados entre si. Aqui, cada achado vira um nó.
- Neo4j: Banco de dados de grafo.
- Cypher: Linguagem de consulta usada pelo Neo4j.
- Variável de ambiente: Valor guardado no terminal que os programas leem ao rodar.
- Endpoint compatível com a API da OpenAI: serviço que aceita o mesmo formato de requisição.
- Timeout: A espera pela resposta do site passou do limite e a checagem não terminou.
- Erro 403: Resposta HTTP que indica acesso negado àquela página.
- Pip: gerenciador de pacotes do Python.

Fonte: <https://github.com/soxoj/maigret>

## Plano de 7 dias

- Dia 1: Faça a instalação e rode a busca padrão.
- Dia 2: Use o executável do Windows, se for o seu caso, e a varredura completa.
- Dia 3: Filtre por tags e por palavras-chave.
- Dia 4: Gere o relatório em HTML e exporte os dados em JSON, CSV e TXT.
- Dia 5: Rode a saída limpa para script e configure a chave da API.
- Dia 6: Peça o resumo com IA e monte o grafo.
- Dia 7: Suba a interface web e faça o teste de falso positivo.

Fonte: <https://github.com/soxoj/maigret>

## Para onde ir depois

- Amanhã, rode a busca padrão no seu próprio nome de usuário e guarde o relatório em HTML.
- Leia a lista completa de opções com maigret --help e a documentação oficial em maigret.readthedocs.io.
- Consulte o TROUBLESHOOTING.md do repositório sempre que aparecer 403 ou timeout.
- Acompanhe a lista de sites suportados no arquivo sites.md do repositório.

Fonte: <https://github.com/soxoj/maigret>

## Além do vídeo

- Uso do Maigret como biblioteca Python, com importação de maigret em projetos próprios.
- Opção --parse URL, que lê uma página de perfil, extrai IDs e nomes de usuário e inicia uma busca recursiva.
- Opção --permute, que gera variações de nome, como johndoe e j.doe a partir de john doe.
- Opção --confidence, que rotula cada conta como alta, média ou baixa conforme a evidência.
- Opção --self-check, que verifica pares de nomes em sites reais, voltada a quem mantém a base.
- Proxy, Tor e I2P pelas opções --proxy, --tor-proxy e --i2p-proxy.
- Bypass de Cloudflare com FlareSolverr, recurso experimental.
- Instalação pelo Snap no Linux, com a observação sobre a conexão do diretório de mídia removível.
- Imagem Docker da interface web e execução em Cloud Shells e Colab.
