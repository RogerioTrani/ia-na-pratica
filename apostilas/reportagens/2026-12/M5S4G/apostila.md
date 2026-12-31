# RAGFlow 1.1.0: seu acervo responde apontando o trecho usado

_2026-12-31 · reportagem_

Esta apostila desmonta o RAGFlow 1.1.0, o motor de RAG aberto da Infiniflow lançado em 7 de dezembro de 2026, peça por peça: a porta de entrada de documentos, o corte do texto, a busca em várias rodadas, os artefatos compilados e as rotas de execução. Você entende o que quer dizer banco de dados nativa de agente e por que essa mudança de foco aparece nos canais de acesso ao acervo. A parte prática traz os requisitos de máquina, as versões mínimas de Docker e Docker Compose, o ajuste de vm.max_map_count para Elasticsearch e a sequência de comandos para subir a tag v1.1.0 e confirmar que o serviço respondeu. Quem preferir o caminho do código-fonte encontra o toolchain exigido, o script de dependências e as portas do servidor local. Depois de ler, você consegue instalar a plataforma, registrar os três modelos de que ela precisa e rodar um teste real com planilha, PDF e página escaneada, decidindo com critério onde o acervo compensa.

## Como usar esta lista

O RAGFlow 1.1.0 é um motor de RAG de código aberto: ele reúne os documentos da empresa e devolve a resposta abrindo o trecho que pesou na resposta. A lista abaixo percorre o projeto pela peça que ele entrega, na ordem em que o conteúdo trafega, e fecha com as rotas de execução, os comandos de subida e o teste que você roda hoje.

Serve para quem cuida de um acervo real, com contrato em PDF, tabela de preços em planilha e comprovante digitalizado, e quer resposta com referência em vez de paráfrase solta. Quem vai instalar encontra requisitos e comandos prontos para copiar. Quem está avaliando encontra o serviço em nuvem antes de qualquer instalação.

Os itens de lista seguem o mesmo esquema: o que a peça faz, para que serve, quando escolher e como começar, com o endereço da documentação oficial de onde o fato veio. As seções de execução vêm depois porque a rota escolhida muda os comandos que você vai rodar.

Fonte: <https://github.com/infiniflow/ragflow>

## Por onde começar

Cinco decisões antes do primeiro comando. Elas economizam reinstall e evitam a situação mais comum: acervo carregado, interface aberta e nenhuma resposta saindo porque faltou modelo registrado.

1. Defina a rota de execução. Experimentar sem instalar nada pede o serviço em nuvem em cloud.ragflow.io; avaliação rápida, teste de integração e produção pedem Docker; desenvolvimento e depuração do projeto pedem o código-fonte. Resultado esperado: você sabe quais requisitos precisa conferir.
2. Compare a máquina com o ponto de partida recomendado para Docker: 4 núcleos de CPU, 16 GB de RAM e 50 GB livres em disco. Resultado esperado: fica claro se o plano de usar modelo local ou componente opcional exige recurso adicional.
3. Confira as versões das ferramentas: Docker ≥ 24.0.0 e Docker Compose ≥ v2.26.1. Sem Docker instalado, a documentação do projeto remete ao guia Install Docker Engine. Resultado esperado: a subida não falha por ferramenta desatualizada.
4. Reúna as credenciais dos três modelos que a interface exige: LLM, embedding e reranker, cada um com nome do modelo, endereço do serviço e chave de API. Resultado esperado: o acervo não fica parado depois do login.
5. Separe um conjunto de teste com pelo menos uma planilha, um PDF e uma página escaneada. Resultado esperado: a primeira pergunta pode cruzar os três formatos e mostrar as referências de cada um.

Fonte: <https://github.com/infiniflow/ragflow>

## Motor de RAG e infraestrutura de contexto para modelos de IA

![Caminho do RAG: o sistema procura, entrega os trechos e a resposta sai apoiada neles](figuras/03-motor-de-rag-e-infraestrutura-de-context.png)

_Caminho do RAG: o sistema procura, entrega os trechos e a resposta sai apoiada neles_

RAG, sigla de Retrieval-Augmented Generation, descreve um caminho: antes de responder, o sistema procura nos seus documentos e entrega os trechos encontrados ao modelo de linguagem. A resposta sai apoiada nesses trechos, e cada um deles pode ser aberto. O ganho aparece justamente onde a memória do modelo não alcança, como o preço combinado num contrato, a política interna revisada na semana passada ou o número que mudou numa planilha.

O RAGFlow faz esse trabalho com compreensão profunda de documento: o motor de extração lê layout, tabela e cópia escaneada em vez de tratar o arquivo como texto corrido. A promessa do projeto está no lema quality in, quality out, que cobre extração de conhecimento em dados não estruturados de formatos complicados e busca pela agulha no palheiro de um volume ilimitado de tokens.

A descrição oficial chama o RAGFlow de banco de dados nativa de agente: um motor de RAG que cresceu até virar infraestrutura de contexto para modelos de IA. A mudança está no destinatário do conteúdo organizado. Ele atende o agente e as automações que precisam de contexto, e não apenas uma janela de chat. O que você carrega no RAGFlow vira memória consultável, e o acervo deixa de caber dentro de um prompt para se tornar base que vários fluxos compartilham.

Os canais de acesso mostram essa virada na prática: a API, o servidor MCP local e o plug-in de agente descritos adiante atendem o mesmo acervo compilado, cada um do seu lado. Para o time, isso quer dizer que a manutenção do conteúdo é feita uma vez e aproveita ao chat, ao robô de atendimento e ao script de relatório. O repositório é aberto, sob licença Apache-2.0, o que permite estudar, ajustar e usar.

- 97,1 mil estrelas e 11,9 mil forks no conteúdo coletado: sinal de interesse e de uso pela comunidade, sem dizer nada sobre desempenho no seu volume de dados.
- 365 pessoas acompanhando o repositório e 12.326 commits na história do projeto: medida de atividade de quem acompanha e de histórico de desenvolvimento, não de qualidade do resultado na sua fila de documentos.
- README traduzido para dez idiomas além do inglês, com português do Brasil na lista: o material de entrada do projeto alcança time que não trabalha em inglês.

Fonte: <https://github.com/infiniflow/ragflow>

## Linha do tempo de 2026

As datas publicadas na página oficial mostram um projeto em ritmo alto no segundo semestre de 2026. Três marcos de versão saem em pouco mais de dois meses, e as peças de maior impacto entram antes deles, o que explica por que a 1.1.0 muda o desenho do trabalho e não só o resultado da busca.

Vale ler a sequência como uma inversão de prioridade. A primeira fase do projeto era organizar documentos para a busca responder bem. A partir de agosto de 2026, o esforço se concentra na organização do conteúdo que sustenta a resposta, com artefatos compilados e portas de entrada automáticas.

- 2 de julho de 2026: entra a ingestão de dados do Google BigQuery com sincronização incremental.
- 19 de agosto de 2026: aparecem o Knowledge Compilation e o Agentic RAG, com os modos de raciocínio Low, Medium, High e Ultra.
- 10 de setembro de 2026: o conteúdo do site entra no acervo por sitemap.
- 29 de setembro de 2026: sai o candidato 1.0.0-rc1.
- 6 de novembro de 2026: sai a versão 1.0.0, linha em que o DeepDoc faz análise de layout, OCR e reconhecimento de tabelas com inferência em CPU.
- 7 de dezembro de 2026: sai a 1.1.0, a tag usada nos comandos de subida desta apostila.
- As notas de release completas ficam em https://ragflow.io/docs/dev/release_notes.

Fonte: <https://github.com/infiniflow/ragflow>

## Compatibility with heterogeneous data sources

Todo esse material chega pela mesma porta. Documento do Word, apresentação do PowerPoint, planilha do Excel, arquivo de texto, imagem, PDF, cópia escaneada, dado estruturado e página web entram juntos no mesmo acervo, e a extração se apoia na compreensão profunda de documento.

Isso muda a rotina de quem mantém o conteúdo. Um time que responde perguntas sobre fornecedores costuma ter o contrato em PDF, a tabela de preços em planilha e o comprovante digitalizado como imagem. Sem leitura de layout, a tabela vira linha solta de texto e a resposta perde justamente a coluna que interessava. No RAGFlow, a foto do comprovante e a planilha revisada respondem na mesma pergunta, cada uma mostrando o trecho que pesou.

Quando escolher essa porta única em vez de um acervo por tipo de arquivo: a pergunta do usuário atravessa formatos. Ninguém formula "nosso prazo de entrega piorou?" separando planilha de contrato, então separar os acervos cria trabalho de junção para quem só queria uma resposta.

- Formatos listados na compatibilidade oficial: Word, PowerPoint, Excel, TXT, imagem, PDF, escaneado, dado estruturado e página web.
- As entradas automáticas por Google BigQuery e por sitemap ampliam essa mesma porta, sem troca de ferramenta.
- Na linha 1.0 aberta, o DeepDoc executa análise de layout, OCR e reconhecimento de tabela em CPU, item que entra na conta de dimensionamento quando o volume de digitalização é alto.

Fonte: <https://github.com/infiniflow/ragflow>

## Template-based chunking e grounded citations

Chunking é o corte do texto em pedaços que a busca devolve. No RAGFlow esse corte vem por template, com várias opções, e o projeto descreve o resultado como inteligente e explicável. A escolha do template define onde o texto se parte, e corte errado gera resposta errada: uma cláusula fatiada no meio perde a condição que a limitava.

A visualização do corte existe para permitir intervenção humana, e é aí que mora o trabalho de acervo. A inspeção acontece antes de a base se formar. Uma pessoa abre o chunk, confere se a tabela veio inteira e corrige o que ficou torto. Depois, a resposta chega com as referências principais em visão rápida e citação rastreável, o que dá ao leitor o caminho de volta até o trecho.

Para quem administra documentação, a consequência é de processo. A qualidade da resposta depende do corte, e o corte é revisável. Numa fila de documentos novos, a inspeção entra como etapa de trabalho e não como reclamação do usuário final no dia seguinte.

- O recurso aparece na página oficial como template-based chunking, com muitas opções de template disponíveis.
- A visualização do corte permite intervenção humana; a revisão de trecho acontece antes de a base ser usada.
- A citação ancorada abre as referências principais e mantém o caminho de volta ao trecho que sustentou a resposta.
- Para começar: Escolha o template que combina com o formato do documento e confira o resultado na tela antes de seguir para a pergunta.

Fonte: <https://github.com/infiniflow/ragflow>

## Agentic Retrieval: rodadas de busca e modos de raciocínio

A busca padrão devolve os trechos mais parecidos com a pergunta. A recuperação agentic faz um trabalho de analista: o modelo examina a pergunta, quebra o que for composto, busca conhecimento em partes e verifica a evidência antes de responder. O README descreve essa coleta de contexto mais completo em várias rodadas de busca e raciocínio, para apoiar respostas bem fundamentadas.

A busca usa recall múltiplo com re-ranking fundido, isto é, várias estratégias de recuperação cujos candidatos são reunidos e reordenados em conjunto. O reranker entra nessa etapa para subir ao topo os trechos mais promissores. Em pergunta simples, o caminho curto já resolve.

Quatro modos de raciocínio controlam a profundidade dessa operação: baixo, médio, alto e ultra. A escolha acompanha a complexidade da pergunta. Cruzar política de preço de três períodos é trabalho para modo fundo. Conferir um telefone cadastrado é modo leve. A economia vem daí: cada rodada extra custa tempo e token, então o modo alto reservado para a pergunta que exige cruzar fontes é o que paga a conta.

- Multi-step retrieval: O modelo analisa a pergunta e, quando necessário, a decompõe, recupera conhecimento e verifica evidência.
- Múltiplas rodadas de recuperação e raciocínio reúnem contexto mais completo para a resposta.
- Modos de raciocínio disponíveis: Baixo, médio, alto e ultra, anunciados em 19 de agosto de 2026.
- Recall múltiplo com re-ranking fundido integra as estratégias de recuperação.
- Na prática: Comece pelo modo baixo e suba apenas quando a resposta vier sem o trecho que comprova a afirmação.

Fonte: <https://github.com/infiniflow/ragflow>

## Knowledge Compilation

![Artefatos gerados pela compilação do acervo, entre eles wiki, grafo, árvore e skills](figuras/08-knowledge-compilation.png)

_Artefatos gerados pela compilação do acervo, entre eles wiki, grafo, árvore e skills_

A peça que mais mudou o desenho do projeto chegou em 19 de agosto de 2026. Em vez de só indexar o texto, o sistema compila o acervo em artefatos de conhecimento estruturados, prontos para reaproveitamento: wiki, grafo, árvore, índice de página, mapa mental, linha do tempo e skills. A compilação funciona nos dois níveis possíveis de trabalho, o documento individual e o conjunto de documentos.

Você escolhe o modelo de compilação e a regra de processamento e, depois, vê, atualiza e gera de novo. Essa repetibilidade importa: material de referência muda, e refazer um artefato custa menos que reescrever uma página. Um conjunto de atas de reunião pode virar linha do tempo de decisões e wiki de responsáveis.

O efeito para o time é de memória institucional que não depende de conversa com o modelo. Outra pessoa abre o artefato e usa, sem precisar saber que prompt escrever. Numa equipe que treina gente nova, é a diferença entre enviar dez documentos brutos e enviar o mapa mental do produto.

- Artefatos gerados: Wiki, grafo, árvore, índice de página, mapa mental, linha do tempo e skills.
- Níveis de compilação: Documento e conjunto de documentos.
- Configuração disponível: Modelo de compilação e regra de processamento, com visualização, atualização e regeneração do artefato.
- Os templates de compilação atendem necessidades diferentes de organização e reaproveitamento do conhecimento.

Fonte: <https://github.com/infiniflow/ragflow>

## Entradas automáticas: Google BigQuery e sitemap

As portas de entrada também abriram, e cada uma resolve um trabalho manual que time de acervo costuma fazer às escondidas. Em 2 de julho de 2026 entrou a ingestão do Google BigQuery com sincronização incremental, de modo que a tabela que muda toda noite chega sozinha ao acervo. Não há exportação para planilha nem reenvio de arquivo: a fonte continua sendo a tabela.

Em 10 de setembro de 2026 veio a entrada por sitemap, que puxa as páginas publicadas do site sem copiar uma por uma. Página de produto, tabela de preço pública e política de devolução entram no mesmo acervo dos documentos internos, então a pergunta sobre produto, preço e política pode sair de uma única consulta.

O ponto de atenção é de governança. Sincronização incremental significa que a resposta muda quando a origem muda, sem aviso. Se o seu time precisa de versão congelada de um documento para responder, ele deve estar no acervo como arquivo, e não apenas como página viva do site.

- Google BigQuery: Ingestão de fonte de dados com sincronização incremental, desde 2 de julho de 2026.
- Sitemap: Entrada de conteúdo de site a partir das páginas publicadas, desde 10 de setembro de 2026.
- As duas rotas alimentam o mesmo acervo dos arquivos carregados manualmente.

Fonte: <https://github.com/infiniflow/ragflow>

## Onde rodar: nuvem, Docker ou código-fonte

São três rotas com públicos diferentes, e a escolha vem antes dos comandos. O serviço em nuvem fica em cloud.ragflow.io e serve para experimentar sem instalar nada. O Docker atende avaliação rápida, teste de integração e produção, e dispensa compilador de Go. A inicialização pelo código-fonte atende quem desenvolve e depura o projeto.

As rotas têm requisitos diferentes. O caminho pelo código exige toolchain de compilação, porque os serviços em Go dependem de CGO e bibliotecas nativas estáticas, além de um script de dependências que baixa bibliotecas e recursos de runtime. No Docker, o conjunto de serviços chega pronto e a configuração fica nos arquivos do diretório docker.

O servidor roda local nas duas rotas de instalação. Os modelos entram por configuração: LLM, embedding e reranker informados com nome do modelo, endereço do serviço e chave de API.

- Nuvem: Https://cloud.ragflow.io, sem instalação, para experimentar.
- Docker: Indicado para avaliação rápida, teste de integração e produção; não exige compilador de Go.
- Código-fonte: Indicado para desenvolvimento e depuração do RAGFlow; exige o toolchain descrito na seção de build.
- Configuração do deployment em Docker usa docker/.env e docker/docker-compose.yml, onde se ajustam imagem, portas, senhas, motor de documentos e origem da imagem de modelo.
- O site do projeto é https://ragflow.io, com documentação em https://ragflow.io/docs/dev/.

Fonte: <https://github.com/infiniflow/ragflow>

## Subindo no Docker: da tag 1.1.0 ao navegador

Antes de tudo, o host precisa das versões mínimas: Docker ≥ 24.0.0 e Docker Compose ≥ v2.26.1. Com Elasticsearch no meio, o parâmetro vm.max_map_count do host Docker deve estar em pelo menos 262144; quem usa o motor Infinity normalmente pula essa etapa. O valor ajustado com sysctl é resetado depois de reiniciar a máquina, então para manter a alteração entre reinícios o ajuste entra no arquivo de configuração do sistema, /etc/sysctl.conf, com a linha vm.max_map_count=262144.

A subida em si é curta: clonar, entrar na pasta do Docker, marcar a tag e subir os serviços com o Docker Compose. Na configuração padrão do MySQL, a imagem aplica as migrações de banco no entrypoint antes de iniciar Admin, Syncer, Ingestor, API e os demais serviços.

1. Consulte o valor atual do parâmetro e, se ele estiver abaixo de 262144 com Elasticsearch em uso, reajuste. Resultado esperado: o host aceita o índice do Elasticsearch na subida.
2. Clone o repositório com git clone https://github.com/infiniflow/ragflow.git. Resultado esperado: a pasta ragflow aparece no diretório atual.
3. Entre no diretório de deployment com cd ragflow/docker. Resultado esperado: os arquivos do Compose ficam visíveis.
4. Marque a versão com git checkout v1.1.0. Resultado esperado: o checkout sai do ramo main e fixa a release descrita nesta apostila.
5. Suba os serviços e as dependências com docker compose -f docker-compose.yml up -d. Resultado esperado: os containers ficam de pé em segundo plano.
6. Abra o endereço da máquina no navegador, no formato http://IP_OF_YOUR_MACHINE, sem número de porta. Resultado esperado: a tela de login aparece, porque a porta HTTP padrão 80 pode ser omitida na configuração padrão.

```
sysctl vm.max_map_count
sudo sysctl -w vm.max_map_count=262144
git clone https://github.com/infiniflow/ragflow.git
cd ragflow/docker
git checkout v1.1.0
docker compose -f docker-compose.yml up -d
```

Fonte: <https://github.com/infiniflow/ragflow>

## Confirmação e primeiro login

A confirmação merece atenção porque o container do RAGFlow não define verificação de saúde no Compose. Quem espera um status healthy do próprio container conclui errado. A sequência correta olha primeiro as dependências e depois pergunta ao serviço pelo endereço de saúde.

Depois de entrar, o trabalho continua na página do provedor de modelos. Sem essa etapa, o acervo fica parado, esperando os modelos registrados.

- [ ] Docker ps mostra os serviços de dependência. Resultado esperado: as dependências aparecem healthy e o container do RAGFlow segue de pé.
- [ ] A verificação de saúde em http://localhost/api/v1/system/healthz responde HTTP 200. Resultado esperado: o serviço está pronto e a interface abre.
- [ ] Se você alterou a porta do serviço na configuração, troque a porta do endereço de teste pelo número novo; a variável que controla essa porta é SVR_WEB_HTTP_PORT. Resultado esperado: a checagem continua respondendo 200 no endereço correto.
- [ ] Dando erro na subida, os últimos 50 registros do container de CPU mostram onde parou. Resultado esperado: você identifica o serviço que falhou em vez de reiniciar às cegas.
- [ ] Na página do provedor de modelos, registre três modelos: LLM, embedding e reranker, cada um com nome do modelo, endereço do serviço e chave de API. Resultado esperado: o LLM escreve a resposta, o embedding transforma texto em número para a comparação funcionar e o reranker reordena os candidatos mais promissores.
- [ ] Com os três modelos registrados, faça a primeira pergunta ao acervo. Resultado esperado: a resposta chega com as referências principais abertas.

```
docker ps
curl -f http://localhost/api/v1/system/healthz
docker logs --tail 50 ragflow-cpu
```

Fonte: <https://github.com/infiniflow/ragflow>

## Rodando pelo código-fonte

O caminho do código-fonte serve a quem desenvolve e depura, e o custo aparece antes do primeiro serviço subir. São exigidos Go 1.27, Clang 20, LLD 20 e CMake 4.0 ou superior, além dos arquivos de desenvolvimento do PCRE2, porque os serviços em Go dependem de CGO e bibliotecas nativas estáticas. O Docker dispensa essa toolchain inteira.

Um único script de dependências resolve o resto. Ele baixa pdfium, pdf_oxide, office_oxide e onnxruntime, além do vocabulário cl100k, dos pesos do DeepDoc e dos arquivos do tokenizador. O que já existe no lugar é pulado, então repetir o comando não baixa outra vez. O build dos serviços vem no comando seguinte.

As dependências locais sobem juntas: Elasticsearch, MySQL, MinIO, NATS e KVRocks, com os hosts e portas de conf/service_conf.yaml apontando para endereços acessíveis do host. O servidor roda tudo em um processo só, aplica as migrações pendentes e sobe Admin, superusuário, API, Ingestor, Syncer e Chatter. O Admin escuta no 9381 e a API no 9380 por padrão, e parar o processo derruba todos os serviços. Só o desenvolvimento do frontend pede Node.js e npm.

1. Claro o repositório e entre nele com git clone https://github.com/infiniflow/ragflow.git e cd ragflow. Resultado esperado: os scripts de dependência e de build ficam acessíveis.
2. Instale a toolchain acima, incluindo a versão de Go indicada em go.mod. Resultado esperado: a compilação não falha por compilador ausente.
3. Rode o script de dependências uma vez. Resultado esperado: bibliotecas nativas e recursos de runtime preparados, com o que já existe pulado.
4. Gere os serviços com ./build.sh --all. Resultado esperado: os binários ficam disponíveis em bin.
5. Com Elasticsearch, ajuste vm.max_map_count para pelo menos 262144 e suba as dependências com o Compose base. Resultado esperado: es01, mysql, minio, nats e kvrocks ficam prontos.
6. Inicie o servidor com ./bin/ragflow_server. Resultado esperado: migrações aplicadas e serviços subidos, Admin no 9381 e API no 9380.
7. Confirme a prontidão no endereço de saúde da API. Resultado esperado: HTTP 200 responde e o serviço está de pé.

```
git clone https://github.com/infiniflow/ragflow.git
cd ragflow
uv run tools/scripts/download_dev_deps.py
./build.sh --all
sudo sysctl -w vm.max_map_count=262144
docker compose --env-file docker/.env -f docker/docker-compose-base.yml up -d --wait es01 mysql minio nats kvrocks
./bin/ragflow_server
curl -f http://127.0.0.1:9380/api/v1/system/healthz
```

Fonte: <https://github.com/infiniflow/ragflow>

## Agent Skills: o agente consulta o acervo

O marketplace de plugins do diretório de agentes cadastra o plug-in ragflow. Ele traz skills para implantar o serviço, usar as ferramentas de recuperação via MCP e escrever scripts com o SDK de Python. O pacote de trabalho que antes ficava disperso em tutorial e tentativa aparece como capability instalável pelo agente.

A configuração do plug-in conecta o agente ao servidor MCP local, na porta 9380, no endereço http://127.0.0.1:9380/api/v1/mcp, e a chave de API vem da variável de ambiente RAGFLOW_API_KEY. O arquivo que faz essa ligação é o .mcp.json do plug-in, registrado em plugins/ragflow.

Esse é o caminho para o agente consultar o acervo por ferramentas de recuperação via MCP, sem depender de uma janela de conversa. A manutenção do conteúdo continua sendo feita uma vez, no acervo.

- Plug-in cadastrado: Plugins/ragflow.
- Arquivo de ligação do agente: .mcp.json.
- Endpoint do servidor MCP local: http://127.0.0.1:9380/api/v1/mcp.
- Variável de ambiente da chave: RAGFLOW_API_KEY.
- Skills entregues: Implantar o serviço, usar as ferramentas de recuperação via MCP e escrever scripts com o SDK de Python.

```
http://127.0.0.1:9380/api/v1/mcp
```

Fonte: <https://github.com/infiniflow/ragflow>

## Um teste para fazer hoje

![Faça o teste: carregue os três tipos de documento e pergunte o que só cruza os três](figuras/15-um-teste-para-fazer-hoje.png)

_Faça o teste: carregue os três tipos de documento e pergunte o que só cruza os três_

O exercício serve para decidir com número em vez de impressão. Escolha um conjunto real de documentos da sua equipe com pelo menos uma planilha, um PDF e uma página escaneada, carregue no acervo e faça nele a pergunta que só responde cruzando os três.

Deixe o raciocínio no modo alto nessa rodada. Abra as referências e confira se cada afirmação tem trecho atrás de si. Compare a resposta com a busca curta que já é usada no chat, sobre a mesma pergunta.

Se a busca curta continuar resolvendo o grosso da fila, o acervo compilado fica reservado para as perguntas que exigem citar trecho, e a fila de manutenção de documento entra na rotina do time. A medição que sustenta a decisão é simples: contar quantas perguntas da sua fila precisam de acervo e quantas se resolvem na busca curta.

Imagine que a pergunta seja sobre prazo de entrega de um fornecedor. A planilha traz a série de atrasos, o contrato define a multa e a página escaneada do e-mail combina a exceção do último mês. Resposta que só cita a planilha é resposta incompleta, e as referências abertas mostram isso em segundos.

- Requisito do conjunto: Pelo menos uma planilha, um PDF e uma página escaneada.
- Pergunta escolhida: Aquela que só responde cruzando os três.
- Configuração da rodada: Modo de raciocínio alto.
- Critério de aprovação: As referências abrem o trecho que sustentou cada afirmação.
- Comparação obrigatória: Mesma pergunta na busca curta usada no chat.

Fonte: <https://github.com/infiniflow/ragflow>

## Cuidados

Alguns pontos deste projeto só aparecem depois que algo falha, e todos têm fonte na página oficial. Eles valem tanto para a rota Docker quanto para a de código-fonte.

- Licença: O repositório é Apache-2.0, aberta para estudar, ajustar e usar. Os três modelos entram por configuração externa, com nome, endereço e chave de API própria.
- Plataforma: A plataforma do Docker no projeto não suporta macOS neste momento.
- Prontidão: O container do RAGFlow não define healthcheck no Compose. A confirmação vem das dependências saudáveis e do HTTP 200 no endereço de saúde, e não do status do próprio container.
- Persistência do ajuste: O vm.max_map_count alterado com sysctl volta ao padrão depois de reiniciar. Com Elasticsearch, sem a linha em /etc/sysctl.conf a subida pode falhar.
- Requisitos: 4 núcleos de CPU, 16 GB de RAM e 50 GB de disco são o ponto de partida recomendado. O que o conjunto precisa depende do motor de documentos, do volume de dados, das tarefas de análise e da concorrência, e modelo local ou componente opcional pede recurso adicional.
- Custo de CPU: Na release 1.0 aberta, o DeepDoc usa inferência em CPU para análise de layout, OCR e reconhecimento de tabelas. Acervo com muita digitalização consome esse recurso antes de qualquer resposta.
- Ferramenta de build: Docker dispensa compilador de Go; o código-fonte exige Go 1.27, Clang 20, LLD 20, CMake 4.0 ou superior e os arquivos de desenvolvimento do PCRE2. O que é fato aqui é a exigência declarada; o tempo de compilação na sua máquina é hipótese até medir.
- Ciclo de vida do servidor local: parar o processo derruba todos os serviços, inclusive os que rodam no mesmo processo.
- Revisão humana: O corte do texto pode ser visualizado, o que permite a correção por pessoa. Sem essa conferência, a tabela que veio quebrada sustenta a resposta errada com aparência de citação.
- Números de repositório: Estrelas, forks, watchers e commits medem interesse e histórico na data da coleta, nada sobre a taxa de acerto no seu material.

Fonte: <https://github.com/infiniflow/ragflow>

## Glossário

- RAG: Retrieval-Augmented Generation, o caminho de procurar nos seus documentos antes de gerar a resposta, entregando os trechos ao modelo de linguagem.
- LLM: O modelo de linguagem, que escreve a resposta.
- Embedding: O modelo que transforma texto em número para a comparação entre trechos funcionar.
- Reranker: O modelo que reordena os candidatos mais promissores da busca.
- Chunking: O corte do texto em pedaços recuperáveis; no RAGFlow ele vem por template.
- Grounded citation: A citação que abre o trecho usado como apoio da resposta, com caminho rastreável até a origem.
- DeepDoc: O componente de compreensão profunda de documento, responsável por análise de layout, OCR e reconhecimento de tabelas.
- OCR: Reconhecimento de texto em imagem, usado na cópia escaneada.
- Knowledge Compilation: A compilação do acervo em artefatos reaproveitáveis, por documento ou por conjunto de documentos.
- PageIndex: Um dos artefatos gerados pela Knowledge Compilation, o índice de página.
- Agentic Retrieval: A recuperação em várias rodadas, que decompõe a pergunta, busca e verifica evidência antes de responder.
- MCP: A interface pela qual o agente usa as ferramentas de recuperação do RAGFlow, no servidor local da porta 9380.
- Elasticsearch: Um dos motores usados nas dependências, o que exige vm.max_map_count em pelo menos 262144 no host.
- Infinity: O outro motor de documentos citado; com ele, a etapa do vm.max_map_count normalmente não é necessária.
- MySQL, MinIO, NATS e KVRocks: serviços de dependência que acompanham a busca e o estado do acervo nas rotas locais.
- Admin e API: Os dois serviços com porta própria no servidor local, 9381 e 9380 por padrão.
- Healthcheck: o teste de prontidão; o container do RAGFlow não define um no Compose, então a verificação é o endereço de saúde respondendo HTTP 200.
- SDK de Python: O pacote com o qual se escrevem os scripts que consultam o acervo.
- Sitemap: O arquivo do site que permite puxar as páginas publicadas sem copiar uma por uma.
- BigQuery: A fonte de dados do Google que entra no acervo com sincronização incremental.
- Apache-2.0: A licença do repositório, que permite estudar, ajustar e usar o código.

Fonte: <https://github.com/infiniflow/ragflow>

## Para onde ir depois

Amanhã você tem dois trabalhos paralelos: instalar e medir. A instalação é o caminho já descrito nos comandos; a medição é o que transforma a plataforma em decisão de equipe, porque ela responde a pergunta que ninguém respondeu ainda, que é quanto da sua fila precisa de acervo.

- Abra o serviço em nuvem em https://cloud.ragflow.io e repita o teste com o seu conjunto de três documentos antes de instalar qualquer coisa.
- Suba a tag v1.1.0 no seu servidor com os comandos da seção de Docker e confirme o HTTP 200 no endereço de saúde.
- Registre LLM, embedding e reranker na página do provedor de modelos e salve o teste de pergunta com referência aberta.
- Leia as notas de release em https://ragflow.io/docs/dev/release_notes para ver o que entrou entre a 1.0.0 e a 1.1.0 no seu caso de uso.
- Consulte a documentação de deploy em https://ragflow.io/docs/dev/ antes de mudar motor de documentos, portas ou imagem de modelo.
- Meça quantas perguntas da fila da sua equipe precisam de acervo e quantas a busca curta resolve; a partir dessa contagem fica claro onde o raciocínio em modo alto compensa.
- Defina quem revisa o corte dos documentos novos na semana e em que fila esse trabalho entra.

Fonte: <https://github.com/infiniflow/ragflow>

## Além do vídeo

- A contraparte deps/download_deps.py baixa os mesmos recursos de runtime e pula os arquivos nativos .a; ela serve à build da imagem de dependência ou ao CI, e não ao desenvolvimento local.
- Iniciado a partir da raiz do repositório, o serviço em Go encontra internal/rag/res/deepdoc sozinho; de outro diretório, define-se DEEPDOC_MODEL_DIR com o caminho absoluto.
- ./bin/ragflow_server --help lista as opções disponíveis do servidor local.
- As configurações de serviço nessa rota ficam em conf/service_conf.yaml ou em variáveis de ambiente.
- O script de dependências unpack pdfium, pdf_oxide, office_oxide e onnxruntime em ~/ragflow-native-libs e grava vocabulário cl100k, modelos do DeepDoc e arquivos do tokenizador de embedding em deps/.
- Por ser um script Python executado com uv run, as dependências declaradas requests e huggingface-hub são instaladas automaticamente.
- O marketplace de plugins é agent-agnostic e fica em .agents/plugins/marketplace.json.
- O servidor local inicia, além de Admin e API, o superusuário, Ingestor, Syncer e Chatter.
