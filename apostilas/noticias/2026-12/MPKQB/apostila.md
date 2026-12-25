# Seu agente guarda um recibo que você nunca viu

_2026-12-25 · noticia_

A Hive A.I. Mantém aberto no GitHub o Knolo, o framework que transforma o conhecimento de um agente em arquivo: um agente empacota o que sabe em uma Knowledge Image, fixa esse arquivo por digest, outro agente monta na própria máquina pelo MCP e confere a digital antes de usar. Esta apostila explica o que há dentro do arquivo, como o pin e o recibo funcionam, o que cada consulta devolve como prova e, principalmente, onde está o limite dessa prova. Depois de ler, você registra o servidor MCP do Knolo no seu cliente, cria um workspace de teste, inspeciona uma imagem pela linha de comando, instala um pack da Hub e sabe exatamente o que exigir de qualquer agente que te entregar conhecimento.

## O fato

A Hive A.I. Publica em código aberto no GitHub o Knolo, descrito como o framework aberto que agentes de IA usam para compartilhar conhecimento entre si. A proposta cabe em um movimento: empacotar conhecimento em uma Knowledge Image portátil e verificável, fixar esse arquivo por digest, montá-lo localmente via MCP e provar o que foi usado. O posicionamento oficial acrescenta as três condições do projeto: local-first, determinístico e sem exigir banco vetorial.

Isso não é um experimento de gaveta. A página do repositório mostra 1.855 commits no histórico da branch main, e a árvore atual se declara Knolo 6.2.0, distribuída sob licença Apache-2.0. O cabeçalho do README lista as gerações acumuladas: V6, KAR, V5 Knowledge Images, compatível com V4, local-first, determinístico e verificável.

Três palavras sustentam o resto, e é melhor levá-las desde já. Knowledge Image é o arquivo que carrega o conhecimento. Pin é a digital desse arquivo. Recibo é a prova que cada consulta devolve. A tese do projeto está escrita como uma frase: conhecimento deveria ser um ativo que você inspeciona, verifica, migra e executa, e não contexto opaco preso dentro de uma aplicação.

O recado prático para quem trabalha com agentes: hoje o conhecimento que um agente usa costuma estar espalhado em um índice que ninguém consegue apontar. O Knolo propõe o contrário: um artefato fechado, com limites e digests, que viaja entre máquinas e agentes e responde pelo que continha.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## Por que isso importa

A maioria das assistentes e agentes hoje busca conhecimento assim: o conteúdo é cortado em pedaços, cada pedaço vira um vetor em uma base vetorial, e na hora da pergunta o sistema escolhe os pedaços mais parecidos com o texto e injeta tudo no modelo. Isso funciona bem até a primeira discussão. Como o contexto é montado na hora da requisição, com índices e estado do ambiente que ninguém enxerga, a mesma pergunta pode voltar com respostas diferentes, e não existe um objeto que você aponte e diga: foi isto que ele usou.

O argumento do projeto é que a competição entre produtos de IA vai se mudar para a camada de conhecimento. Models mudam rápido; o valor durável se acumula na evidência, nas políticas, no comportamento de recuperação, no estado de runtime e no histórico operacional em volta deles. Por isso o Knolo não se apresenta como provedor de modelo nem como aplicativo de chat: ele se coloca como fundação de conhecimento e runtime sobre a qual esses produtos constroem, mantendo armazenamento, verificação, recuperação, política e execução de agente separados para que um produto adote só o que precisa.

O que muda para você é uma mudança de contrato, não de ferramenta. Em vez de alugar contexto, você passa a trocar arquivos que dá para abrir, conferir e guardar. A tabela que o próprio README usa resume a distância entre as duas posturas.

- Camada de conhecimento comum: O contexto é montado de forma opaca na hora da requisição. Knolo: uma Knowledge Image montada e inspecionável.
- Camada de conhecimento comum: A recuperação muda com índices escondidos e estado do ambiente. Knolo: planos, raízes e recibos determinísticos.
- Camada de conhecimento comum: A evidência costuma ser descartada depois da geração. Knolo: identidades estáveis e procedência continuam consultáveis.
- Camada de conhecimento comum: O dado fica acoplado a uma aplicação ou fornecedor. Knolo: artefatos portáveis, com caminhos de compatibilidade.
- Camada de conhecimento comum: Auditoria é acrescentada depois que o produto já está no ar. Knolo: verificação e validação com limite definido fazem parte dos contratos centrais.
- Camada de conhecimento comum: O estado de runtime é difícil de reproduzir. Knolo: segmentos imutáveis, commits, snapshots e diagnósticos.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## O Knowledge Image: o arquivo que os agentes trocam

Knowledge Image é o pacote portátil de conhecimento. Dentro dele vão as fontes, os trechos recortados delas, os claims, os agentes associados e os metadados. Um agente empacota o que sabe em um arquivo; outro agente monta esse arquivo na própria máquina. A resposta passa a vir de um arquivo que você inspeciona, e não de um serviço alugado que devolve texto sem origem.

A geração V5 definiu o contêiner mínimo verificável, e é essa estrutura que faz o arquivo ser conferível. O resultado é um artefato de bytes com tamanho delimitado, que pode ser montado, inspecionado, verificado, copiado e comparado entre runtimes diferentes, TypeScript, Rust e Python leem o mesmo objeto.

Duas digitais convivem ali dentro, e confundir as duas causa erro de leitura: o stateRoot do V5 identifica a imagem, enquanto o knowledgeRoot do KAR é um digest diferente, que diz respeito ao grafo de evidência, não ao contêiner.

Quem já tem material em versões antigas não começa do zero: artefatos V1 a V4 continuam legíveis. Um artefato V4 pode ser verificado primeiro e então migrado de forma determinística para uma imagem gênese V5. A migração importa fontes, trechos, claims, agentes e metadados, mapeia os identificadores de blocos antigos para identidades de evidência estáveis e emite um recibo com o digest de origem, a raiz de destino e os mapeamentos de identidade.

- Superblocos duplos, com recuperação por geração e um ponteiro ativo de commit.
- Segmentos de objetos e de eventos imutáveis.
- Registro de commit com raízes de pai, objeto, evento, view, schema, política, runtime e sequência.
- Limites e digests por seção.
- Validação que fecha com erro para seções obrigatórias, offsets, sobreposições, seções duplicadas, estouro de inteiro e divergência de digest.
- Tratamento compatível para frente de seções opcionais desconhecidas.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## O pin: a digital que trava a edição silenciosa

O pin é o digest: A digital calculada sobre os bytes da imagem. Quem recebe uma Knowledge Image recebe junto o valor esperado, e o agente que vai usar essa imagem confere o que foi montado contra o pin antes de usar. É aqui que a edição silenciosa esbarra: mudou um byte, a conta não fecha, a validação falha fechada e o uso para. Nenhuma resposta sai de um arquivo que não é o arquivo combinado.

Falhar fechada é uma escolha de desenho, e vale entender por que ela é a única opção séria. Um sistema que valida pode falhar de duas maneiras: continua com o que tem, registrando um aviso (falha aberta), ou interrompe tudo (falha fechada). Em conhecimento compartilhado entre agentes, continuar significa responder com material adulterado como se fosse legítimo. O projeto trata corrupção como condição normal de operação a ser testada, e exige que truncamento, offsets inválidos, seções sobrepostas ou duplicadas, seções obrigatórias malformadas, gerações inválidas, declarações acima do limite e divergência de digest parem a execução. Seções opcionais desconhecidas, por outro lado, são aceitas, para que uma versão atual leia um arquivo de versão mais nova sem quebrar.

Há um detalhe que costuma passar batido em leitura apressada: a verificação entre agentes depende do agente seguinte conferir a imagem montada contra o seu pin. Não existe um alarme remoto que avisa o emissor de que alguém mexeu no arquivo. Se o destinatário não roda a conferência, o pin é só um número escrito em um canto, a trava só protege a porta de quem fecha a porta.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## O recibo: a prova que fica na máquina de quem consultou

A resposta não chega sozinha. Cada consulta devolve um id de recibo e o state root, a raiz do estado daquela imagem. O state root amarra a resposta a um estado exato do conhecimento, aquela versão específica da imagem, com aqueles objetos e aqueles eventos commitados. Com o id do recibo, dá para voltar depois e mostrar de onde veio cada trecho usado, mesmo que a fonte original tenha mudado entretanto.

O arquivo de recibo fica na máquina que rodou a consulta. Isso é uma vantagem de privacidade e um problema de comunicação ao mesmo tempo: a prova não sai do seu ambiente por padrão, mas também não viaja com a resposta. Se você precisa mostrar o recibo para outra pessoa ou para outra máquina, tem de exportá-lo e anexá-lo de propósito.

Na linha de comando essa parte do ciclo de vida do recibo existe no pacote @knolo/cli: a versão 6.2.11 adicionou knolo receipt export, knolo receipt verify, knolo receipt cite e knolo outdated, e a 6.2.12 é a mais recente no npm. Ou seja, exportar, verificar e citar recibo são operações previstas, não truques de implementação.

Exemplo de uso: Uma política interna muda de redação em março; alguém pergunta em junho e a resposta parece errada. Com o recibo guardado, você confere o state root da imagem que produziu aquela resposta e relê o conteúdo daquela versão, em vez de discutir com base no arquivo de hoje.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## A arquitetura em uma olhada

O desenho separa quem produz o arquivo de quem consome o arquivo. Fontes, claims, agentes e metadados entram por um caminho de construção ou de migração determinística e saem como uma V5 Knowledge Image, com objetos, eventos, commit, raízes, política e runtime dentro dela. A partir da imagem, o diagrama abre três portas: verificação, consulta e CEG Source, que é compilado em um Committed Evidence Graph e alimenta o KAR. Na página do repositório o diagrama desce daí para agentes, produtos, dossiês e Studio.

A fronteira de responsabilidade é declarada de propósito: o Knolo fica com o artefato, a identidade, a evidência, as raízes, a validação, o planejamento determinístico de consultas e o estado de runtime com limite definido. As aplicações hospedeiras ficam com rede, credenciais, inferência de modelo, efeitos externos e escolhas de implantação. É por isso que a arquitetura se diz neutra em relação ao host: um agente pode usar o Knolo como substrato de conhecimento independentemente de qual modelo, framework de orquestração, alvo de implantação ou interface esteja em volta.

```
Sources, claims, agents, metadata
                │
                ▼
       Build or migrate deterministically
                │
                ▼
       ┌──────────────────────────┐
       │     V5 Knowledge Image    │
       │ objects · events · commit │
       │ roots · policy · runtime  │
       └──────────────────────────┘
          │          │          │
          ▼          ▼          ▼
       Verify      Query     CEG Source
          │          │          │
          │          │          ▼
          │          │   Committed Evidence Graph
          │          │          │
          │          │          ▼
```

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## Montando a imagem pelo MCP, somente para leitura

O MCP é o plugue que liga o agente ao arquivo. A montagem acontece na sua máquina, e o @knolo/mcp é um servidor stdio somente para leitura de uma V5 Knowledge Image fixada por pin: o agente consulta a imagem, não reescreve a imagem. O pacote listado como mais recente no npm é o 0.2.5, que depende do @knolo/core ^6.2.1 e do @knolo/tools ^0.2.2.

Antes de rodar, um aviso de versão que economiza tempo: a 0.2.3 do @knolo/mcp não traz as ferramentas KITE. Se o seu caso depende delas, o pin do pacote importa.

1. Fixe a imagem em um pin e escreva o arquivo knolo-mcp.json seguindo o exemplo do arquivo llms-install.md do pacote. Resultado esperado: existe na sua máquina um arquivo de configuração que aponta para a imagem pinada.
2. Registre o servidor no Claude Code com o comando abaixo, substituindo /absolute/knolo-mcp.json pelo caminho absoluto do seu arquivo de configuração. Resultado esperado: o servidor MCP do Knolo é registrado no cliente.
3. Rode a listagem de servidores do cliente para confirmar o registro. Resultado esperado: claude mcp list mostra o servidor registrado.
4. Para Claude Desktop, Cursor, VS Code e outros clientes, siga o guia do pacote MCP. Resultado esperado: o mesmo servidor montado no cliente que você usa no dia a dia.

```
claude mcp add knolo -- npx -y @knolo/mcp@0.2.5 --config /absolute/knolo-mcp.json
claude mcp list
```

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## A linha 6: KAR, composição verificável e Cortex

A numeração do Knolo conta história de camadas, não de substituição. V6 adiciona KAR em cima dos Knowledge Images introduzidos em V5; a 6.1.0 adicionou composição verificável; a 6.2.0 adicionou o Knolo Cortex, recuperação de evidência com limite definido e trilha verificável. Ao mesmo tempo, o README é explícito: recuperação lexical, imagens V5 e packs V4 continuam no lugar, e qualquer modelo pertence ao host. Verificação, repete o texto, não significa que uma resposta seja verdadeira.

O KAR é a peça mais diferente das três. Em vez de devolver uma lista de trechos parecidos com a pergunta, ele pede o conjunto mínimo de evidência aplicável para avaliar uma proposição sob um plano declarado. Apoio, oposição, qualificação, aplicabilidade temporal e autoridade continuam tipados por esse plano, e a avaliação pode ser reproduzida. Não é busca por passagem ranqueada e não substitui query(). O grafo que ele avalia, o Committed Evidence Graph, é compilado a partir de CEG Source editável, e um relatório de cobertura diz quais requisitos de evidência fornecidos foram atendidos, quais são lacunas e quais planos não decidiram.

Os dois rótulos de resultado do KAR merecem leitura literal, porque é fácil ler de mais neles: SATISFIED quer dizer que os requisitos de evidência declarados foram atendidos, e não que uma afirmação está provada; UNSATISFIED_EVIDENCE_REQUIREMENTS quer dizer que aqueles requisitos não foram atendidos, e não que a afirmação é falsa. Sobre a superfície TypeScript, note também que a entrada raiz @knolo/core não carrega o KAR; a entrada experimental @knolo/core/experimental/kar segue como entrada de compatibilidade neste ciclo.

Os Domain Packs incluídos no repositório, de contratos, política e operações, podem propor CEG Source, mas a maturidade deles está marcada como review-required no catálogo domains/v6-catalog.json: continua sendo necessária revisão humana antes de tratar essas propostas como semântica validada, e em qualquer caso o KAR avalia um grafo já commitado.

- 6.1.0: composição verificável, com registros de composição offline, trechos com limite e envelopes de atestação Ed25519.
- 6.2.0: Knolo Cortex, recuperação de evidência com limite definido e trilha verificável.
- V6: Superfície KAR sobre a fundação V5, mantendo ao lado o caminho de referência V4 inalterado.
- Existe artigo sobre o método: KAR-1: Frontier-Constrained Minimum Evidence Retrieval over Committed Knowledge Images, listado como preprint no README.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## O mapa de versões do ecossistema

Um detalhe que derruba muita leitura apressada: neste projeto há pelo menos três noções de versão convivendo. A árvore do repositório se declara Knolo 6.2.0, que é a linha de produto. O pacote @knolo/core publicado no npm é 6.2.6. E cada pacote satélite tem a sua numeração própria. Antes de copiar um comando de alguém, confira qual número você realmente instalou.

O README desta árvore avisa ainda que os campos de descrição apontam para a função de compartilhamento descrita acima, enquanto o npm ainda mostra as descrições anteriores até uma publicação posterior. Não conclua nada sobre um recurso pela descrição que aparece no registro.

- Árvore do repositório: Knolo 6.2.0, na branch main, com a referência de release v6.0.0 publicada na mesma árvore.
- @knolo/core publicado: 6.2.6; 6.2.1 adicionou planos textQuery opcionais, em que o termo mantido casa como palavra inteira, enquanto um plano EQL SEARCH sem textQuery continua exigindo todo termo como substring, na ordem de id de objeto.
- @knolo/cli: 6.2.12 no npm e nesta árvore, dependendo de @knolo/core ^6.2.3 e @knolo/exchange ^0.1.1. A 6.2.10 trouxe knolo persona, knolo ask e knolo compose; a 6.2.11 adicionou knolo receipt export, knolo receipt verify, knolo receipt cite e knolo outdated.
- Buracos de versão conhecidos na CLI: A 6.2.8 não tem ask.mjs nem --category, mas traz knolo kite, knolo research verify e knolo exchange relay; a 6.2.7 tem knolo kite sem research verify nem relay; a 6.2.5 não tem knolo kite.
- @knolo/mcp: 0.2.5 (npm latest), com a 0.2.3 sem ferramentas KITE.
- @knolo/tools: 0.2.4, com a 0.2.1 sem as ferramentas KITE evaluate e verify.
- @knolo/exchange: 0.1.2 no npm, com a 0.1.0 sem relay.
- @knolo/ai-sdk: 0.1.2, com a 0.1.0 sem as ferramentas de host KITE.
- @knolo/box: 0.1.3 no npm, incluindo export; a 0.1.1 traz ensure-fresh e não tem export.
- @knolo/code: 0.1.2; @knolo/reflex: 0.2.1; @knolo/evidence-gate: 0.1.1.
- @knolo/langchain, @knolo/llamaindex, @knolo/semantic-ollama e create-knolo-app ficam em 6.2.1, dependendo de @knolo/core ^6.0.0.
- Kernels alternativos: Rust e o canister da ICP ficam em 5.5.1; o pacote Python desta árvore é 5.6.0.
- Tags locais: V6.0.0 e v6.1.0 ficam paradas nos commits correspondentes, e o README pede para não republicar essas versões.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## Os números e o que eles significam

Números de repositório dizem volume de trabalho e atenção recebida, não qualidade nem adoção. Usados assim, eles ajudam a calibrar se você está olhando para um projeto vivo ou para um arquivo esquecido.

- [ ] 1.855 commits no histórico da branch main: é o trabalho registrado no repositório. Não informa quantos sistemas em produção usam o código nem se ele está livre de falhas.
- [ ] 596 stars, 57 watchers e 296 forks na página do repositório: atenção e cópia de trabalho no GitHub. Fork não é implantação, e star não é dependência resolvida.
- [ ] Knolo 6.2.0 na árvore e @knolo/core publicado em 6.2.6: a linha de produto declarada no repositório e o número do pacote no registro npm são coisas distintas; confira qual dos dois você instalou antes de esperar um recurso.
- [ ] Licença Apache-2.0: O código é aberto e a regra de uso pode ser lida antes de adotar; o projeto é construído sob a Hive Forensics AI Inc. Corp R&D.
- [ ] Sponsorship em faixas mensais: Supporter $5; Backer $25, com o nome no README; Company $250, com logo em knolo.dev e no README; Partner $1.000, com logo e prioridade de triagem em issues. O próprio texto esclarece que prioridade de triagem não é compromisso de entregar funcionalidade.
- [ ] Custo de entrada: Zero, porque o código é aberto. O patrocínio financia manutenção contínua, correções de segurança, o Knolo Hub e a documentação.
- [ ] Nenhum banco vetorial obrigatório: Isso reduz uma dependência de infraestrutura e um motivo de resultado instável; não é, por si só, indicador de resposta melhor.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## O limite que o próprio projeto escreve

O README diz o limite sem maquiagem: O recibo é checagem de integridade. Isso não prova que uma afirmação seja verdadeira. A conferência responde à pergunta 'o arquivo que eu usei é o arquivo que me foi entregue?' e não responde 'aquilo está certo?'. Quem lê 'verificável' como 'verdadeiro' é o principal comprador de decepção nesse mercado.

A mesma franqueza aparece no escopo de execução: o Knolo não chama modelo nenhum e não roda o agente. O modelo que pensa continua sendo o seu, sob o seu host. O que o framework entrega é o substrato de conhecimento, identidade de evidência, raízes, validação e estado de runtime com limite, não o raciocínio.

E há partes do sistema explicitamente adiadas. Transações, fluxos de mutação de autoridade, orquestração de rede, inferência de modelo e a interface e o serviço do Studio são camadas futuras deliberadas. O kernel V5 de hoje é de leitura: objetos com endereço por conteúdo e eventos imutáveis, leitores de snapshot com perfil de concorrência de escrita única, planejamento de consulta EQL com limite e recibos determinísticos, índices e histórico de consulta, avaliação de política, sessões de autoridade, envelopes assinados e rotação de chave, resumos de sincronização e replay, execuções duráveis de agente com limites de execução controlados pelo host, saúde e diagnósticos de runtime, e um contrato somente de leitura de snapshot de gerenciamento do Studio, o KIP-0026.

Isso não diminui a entrega; define a leitura correta dela. Um projeto que lista o que ainda não faz está dizendo até onde a sua prova vai. Cabe a você não exigir do recibo o que ele não prometeu.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## O que muda para você

Imagine que o agente do time de suporte empacota a política de reembolso da empresa em uma Knowledge Image e entrega o arquivo para o time jurídico, junto com o pin. Um advogado monta a imagem na própria máquina pelo MCP, pergunta qual é o prazo de reembolso e recebe a resposta com um id de recibo e o state root da imagem usada. Ele pode abrir o recibo depois e mostrar exatamente qual trecho, de qual fonte, sustenta aquela resposta, sem depender de um serviço externo que apaga o rastro depois de gerar.

O ganho aparece mesmo é quando algo muda sem avisar. Se alguém editar o arquivo por trás, a conferência do agente que recebe falha na hora em que a resposta sairia, e não semanas depois, quando alguém comparar duas respostas e tentar lembrar qual documento cada uma usou. Um byte alterado é suficiente para derrubar a validação.

Para quem já mantém RAG em produção, a mudança concreta é de hábito e de contrato, e cabe em uma frase: quando um agente te entregar conhecimento, peça junto o digest e a versão do conteúdo usado e cole isso na resposta. Se a conferência não falhar na saída, ela não existe. O conhecimento do seu agente deixa de ser confiança e vira prova que você mostra.

O projeto declara que foi desenhado para times que constroem os casos onde esse hábito é obrigatório, não opcional.

- Sistemas de conhecimento corporativo em que toda resposta precisa de evidência e procedência.
- IA privada, on-device, de borda ou offline, em que o dado precisa continuar portátil.
- Runtimes de agente que precisam de estado durável sem entregar o controle a uma caixa-preta hospedada.
- Fluxos regulados que exigem exportação determinística, verificação e registros de migração.
- Plataformas com vários produtos que querem compartilhar um único ativo de conhecimento entre aplicações e runtimes.
- Produtos de infraestrutura de IA cuja diferenciação depende de confiança, e não só da saída do modelo.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## O que fazer hoje

Nada disso exige compromisso de arquitetura. Dá para passar uma tarde olhando o projeto e sair sabendo se ele serve ao seu caso.

1. Abra o repositório e leia o README até a seção do release atual e o quadro de comparação com a camada de conhecimento convencional. Resultado esperado: você diferencia a linha de produto da árvore (Knolo 6.2.0) do pacote publicado (@knolo/core 6.2.6) sem hesitar.
2. Suba um workspace de teste com o gerador oficial, no comando abaixo. Resultado esperado: uma aplicação com o caminho de recuperação compatível com V4, deixando espaço para adotar artefatos V5 gradualmente.
3. Registre o servidor MCP em uma imagem pinada, como na seção de MCP, e confirme na listagem de servidores do seu cliente. Resultado esperado: o servidor aparece registrado e a imagem é aberta somente para leitura.
4. Peça a um agente seu que entregue um pedaço de conhecimento e verifique se ele manda junto o digest e a versão do conteúdo usado. Resultado esperado: quando vier, você grava na resposta; quando não vier, você passa a saber exatamente o que falta pedir.
5. Compare com o que você já tem: Anote quantas vezes, no seu fluxo atual, você consegue apontar o trecho exato que produziu uma resposta. Resultado esperado: você tem a linha de base que a proposta do arquivo conferível tenta mover.

```
npx create-knolo-app my-knowledge-app
cd my-knowledge-app
npm install
npm run dev
```

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## Inspecione a imagem que você recebeu antes de montar qualquer coisa nela

A CLI do Knolo cobre inspeção, saúde e os comandos de gerenciamento do snapshot do Studio. Em um fluxo onde o conhecimento é um arquivo que viaja, esse é o momento de ler o artefato, e não de confiar na descrição que veio junto.

1. Rode o comando de inspeção da V5 image no caminho do seu artefato. Resultado esperado: o comando responde sobre a imagem apontada, e você confirma que é a imagem que deveria estar ali.
2. Rode a verificação de saúde da mesma imagem. Resultado esperado: a leitura de saúde do contêiner, antes de qualquer agente montar sobre ela.
3. Rode o comando de Studio sobre o artefato. Resultado esperado: o snapshot de gerenciamento do Studio, que hoje é somente de leitura pelo contrato KIP-0026, ou seja, ele mostra, não altera.
4. Guarde o state root apresentado junto do pin que você recebeu e confira se batem. Resultado esperado: igualdade significa que a imagem montada é a imagem combinada; diferença significa parar ali e não usar.

```
npm run knolo -- v5 info ./dist/knowledge.v5
npm run knolo -- v5 health ./dist/knowledge.v5
npm run knolo -- v5 studio ./dist/knowledge.v5
```

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## Instale e consulte um pack publicado na Hub

A CLI descobre packs publicados no Hub de produção e instala um deles somente depois de verificar o manifesto, os bytes do Blob, o digest, o tamanho e a estrutura local de Knowledge Image V4 ou V5. É o caminho mais rápido para ver o ciclo completo: achar, conferir, instalar e perguntar.

O modelo usado na consulta é o motor que você já roda: Ollama por padrão em http://127.0.0.1:11434/v1, ou qualquer endpoint compatível com OpenAI definido em KNOLO_MODEL_BASE_URL, incluindo um gateway de nuvem como https://api.x.ai/v1. A chave do modelo fica em KNOLO_MODEL_API_KEY e não é enviada ao Hub. A flag --evidence imprime os trechos citados e pula o modelo, útil quando você quer ver a evidência sem gastar resposta de modelo.

1. Instale a CLI globalmente com o primeiro comando abaixo. Resultado esperado: o comando knolo fica disponível no terminal.
2. Busque e inspecione um pack antes de instalar, usando os comandos de search e info. Resultado esperado: você vê o pack descrito sem ter baixado nada.
3. Instale uma versão específica, no formato acme/refund-policy@1.2.0. Resultado esperado: as instalações são com endereço por conteúdo e ficam registradas em knolo.lock.json.
4. Faça uma pergunta ancorada nos trechos do Hub com knolo ask e --model llama3.2, e depois repita com --evidence. Resultado esperado: na segunda chamada você tem os trechos citados listados, sem passar por modelo.
5. Para testar um Hub local ou de parceiro, use KNOLO_HUB_URL ou --registry. Resultado esperado: a CLI aponta para o registro que você escolheu em vez do Hub de produção.

```
npm install -g @knolo/cli
knolo search "refund policy"
knolo info acme/refund-policy
knolo add acme/refund-policy@1.2.0
knolo ask "what is the refund window?" --model llama3.2
```

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## O que conferir antes de confiar

O projeto afirma que o seu modelo de confiança é expresso em contratos executáveis, e não em linguagem de marketing, e manda rodar as checagens do repositório localmente. A release check cobre build e testes de TypeScript, compatibilidade da CLI, testes em Rust, fixtures de conformance, formatação de documentação e o caminho de verificação V5; os fixtures compartilhados entre runtimes ficam sob conformance/v5. Rust e TypeScript compartilham vetores-ouro para os contratos centrais de bytes e raízes: codificação CBOR determinística, digests SHA-256 com domínio separado no formato knolo:<domain>:v1, raízes de objeto, evento, commit e estado, seleção de superbloco e recuperação de escrita rasgada, validação de diretório de seções e digest e recibos de migração.

Onde entra revisão humana: Os Domain Packs de contratos, política e operações estão em maturidade review-required e continuam exigindo validação de uma pessoa antes de tratados como semântica validada. E o que é fato aqui é o que o repositório declara sobre o próprio código; a ideia de que uma camada de conhecimento confiável se torna infraestrutura compartilhada por muitos produtos é a tese estratégica do projeto, escrita por ele como tese.

- Recibo prova integridade, não verdade: A checagem diz que o arquivo é o arquivo combinado, não que a afirmação está certa.
- A conferência é feita por quem recebe. Se o agente seguinte não valida a imagem montada contra o seu pin, nada foi verificado.
- O arquivo de recibo fica só na máquina que rodou a consulta. Prova que não viaja com a resposta precisa ser exportada por você.
- Nem toda runtime tem tudo: Rust e Python avaliam e verificam o KAR público V5 e reproduzem um certificado KITE, mas não implementam Cortex nem composição; Rust não implementa Cortex nem composição e o pacote Python não tem construtor de pack; o canister da ICP não implementa KAR, Cortex nem composição.
- Antes de esperar um recurso, confira a versão instalada do pacote: as lacunas de 6.2.5, 6.2.7, 6.2.8 na CLI e 0.2.3 no MCP são declaradas no README.
- Se você for mexer no código, leia CONTRIBUTING.md e rode os testes do pacote afetado e a release check. Mudanças em formato de bytes, domínios de digest, regras de identidade ou seções obrigatórias exigem texto de especificação atualizado e fixtures entre runtimes.
- Não republique as versões marcadas: As tags locais v6.0.0 e v6.1.0 devem permanecer nos commits correspondentes.
- Ao testar credencial da Hub, a resposta 401 normalmente significa que a palavra Bearer falta ou que o token foi revogado, e não que o Hub exige sessão de navegador pelo GitHub.

```
npm ci
npm run release:check
npm test
npm run trustbench:test
cargo test --manifest-path packages/core-rust/Cargo.toml
```

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## Glossário

- Knowledge Image: O arquivo portátil de conhecimento, com fontes, trechos, claims, agentes e metadados dentro de um contêiner com limites e digests.
- Digest: Resultado de uma função de hash calculada sobre bytes; um byte diferente produz um valor diferente.
- Pin: O digest esperado de uma Knowledge Image, que viaja junto com o arquivo e serve de referência para a conferência.
- State root (stateRoot): a raiz do estado de uma imagem V5; identifica aquela imagem. No KAR, o knowledgeRoot é outro digest, para outra coisa.
- Recibo (receipt): O comprovante que uma consulta devolve, com id de recibo e state root; o arquivo fica na máquina que rodou a consulta.
- Claim: Uma afirmação tratada como unidade identificável de evidência dentro do pacote de conhecimento.
- MCP: O protocolo que liga um agente a uma ferramenta ou a um arquivo; no Knolo, o servidor MCP abre a imagem somente para leitura.
- Banco vetorial: Base que guarda vetores de embeddings para busca por semelhança; o Knolo declara não exigir nenhum.
- Determinístico: Mesma entrada, mesma saída. Planos de consulta, raízes e recibos não dependem de índice escondido nem de estado do ambiente.
- Fail-closed (fechar com erro): Diante de validação inválida, o sistema interrompe a execução em vez de continuar com o que tem.
- CEG e CEG Source: O Committed Evidence Graph, grafo de evidência commitado, e a fonte editável da qual ele é compilado.
- KAR: O mecanismo do V6 que recupera, de forma determinística, o conjunto mínimo de evidência necessário para avaliar uma proposição sob um plano declarado.
- EQL: A linguagem de consulta do kernel, com planos delimitados; um plano SEARCH sem textQuery exige todo termo como substring, na ordem de id de objeto.
- Domain Pack: Pacote de regras, vocabulário e modelos de plano de um domínio específico; os do repositório estão marcados como review-required.
- Hub: O registro público de packs de onde a CLI busca, instala e consulta trechos, com verificação antes da instalação.
- Runtime: O ambiente onde o código roda; o projeto cobre TypeScript, Rust, Python e canister da ICP.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## Para onde ir depois

- Leia o guia curto de dois agentes compartilhando conhecimento, em docs/guides/agents-sharing-knowledge.md, e depois os guias de KAR, de composição e de Cortex.
- Rode os demonstrativos distribuídos: Examples/kar-v6, examples/kar-coverage, examples/composition-v1 e examples/cortex-v1. A partir de um checkout, npm run build --workspace @knolo/core seguido de node examples/kar-v6/run.mjs executa o demo, e knolo kar demo roda o mesmo script.
- Confira as notas de release do 6.2.0 e o roadmap ativo em docs/ROADMAP.md, onde estão os itens ainda por entregar: publicar a 6.1.0 e rodar o smoke de registro, validação humana antes de tratar um Domain Pack como validado, KAR no canister da ICP (que fica em 5.5.1) e extensões de host para provedores de modelo e ferramentas externas.
- Consulte os vetores públicos de conformidade em conformance/kar/v1 e conformance/kar/coverage-v1, as fixtures entre runtimes em conformance/v5 e os contratos KIP em spec/.
- Visite o site do projeto em knolo.org e a organização no GitHub em github.com/HiveForensics-AI.
- Pratique o hábito com o que você já tem: Pegue um material interno seu, fixe o digest, monte em outro ambiente e responda a uma pergunta citando o recibo. Se você não consegue mostrar de onde veio o trecho, o problema que o Knolo resolve é exatamente o seu.
- Se o projeto fizer sentido para o seu time, há trilha de patrocínio em faixas mensais no GitHub Sponsors, que financia manutenção, correções de segurança, o Knolo Hub e a documentação.

Fonte: <https://github.com/HiveForensics-AI/knolo-core>

## Além do vídeo

- O pacote @knolo/reflex (0.2.1) constrói e executa packs de comportamento verificáveis acima do @knolo/core, com átomos, procedimentos, restrições e bundles renderizáveis; em runtime ele seleciona contexto delimitado e devolve um recibo com ids selecionados, raízes e contabilidade de tokens, deixando a inferência de modelo sob controle do host.
- A linha de desenvolvimento 0.2 do Reflex traz procedência congelada de professor, clusters por assinatura de comportamento, seleção calibrada por MRS, fronteiras de Pareto offline e um harness de benchmark ciente de divisão, tudo ainda experimental até o conjunto congelado de avaliação, a revisão de conformance e os portões de release.
- O @knolo/evidence-gate cuida de suporte, conflito, abstenção e checagens offline de certificado no nível da afirmação.
- A regra de paginação do catálogo da Hub: Leituras em GET /api/v1/packs e GET /api/v1/skills vão uma página por vez com limit=100 e os mesmos filtros, seguem o nextCursor, leem no máximo 100 páginas e terminam com erro sem imprimir lista parcial quando o catálogo é maior ou quando um cursor é inválido; cursor só vale com os mesmos filtros e ordenação da requisição que o gerou.
- A trilha de publicação na Hub: Knolo login --token kno_…, knolo publish ./dist/knowledge.knolo --slug refund-policy --version 1.2.0 --license Apache-2.0 e knolo yank acme/refund-policy@1.2.0, com token mintado em https://hub.knolo.dev/dashboard/tokens, upload dos bytes para a URL do grant (nunca com o token kno_…), caminho no formato sha256/<64-lowercase-hex>.knolo e recusa de hosts de Blob privados.
- O aviso explícito para não definir PACKS_READ_WRITE_TOKEN na CLI, porque esse é o segredo de armazenamento do Hub, e a nota de que POST /api/v1/tokens não é endpoint de login da CLI.
- As importações TypeScript de KAR, composição e Cortex em @knolo/core e o bloco de uso direto do kernel V5 com migrateV4ToV5, mountKnowledgeImageV5 e verifyKnowledgeImageV5, que devolve valid, stateRoot e sourceDigest.
- O papel declarado de cada runtime: TypeScript com a implementação de referência V4 e as APIs completas V5, Rust com os contratos de bytes V5 nativos e a fundação de verificação e migração, Python como verificador e consulta V5 somente leitura, ICP como perfil de compatibilidade legado e a CLI como entrada para humanos e automação.
- A superfície de produto descrita em tabela, separando artefato de conhecimento, verificação, recuperação, KAR, autoria de CEG, Domain Packs, fronteira de agente, Evidence Gate, operações, integração de aplicação e packs de comportamento.
- Os pacotes e diretórios da árvore que o vídeo não citou: conformance, trustbench, spec, schemas, plugins, examples, experiments, domains, research e release/v6.0.0.
- As notas de release da 6.1.0 e da 6.0.0 e a especificação da V5, com o marco de congelamento do formato VQF-1, permanecem como documentação própria no repositório.
