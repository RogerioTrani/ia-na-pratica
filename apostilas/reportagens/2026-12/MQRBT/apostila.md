# Blood: 0,2 segundo para checar 1 linha em 3,6 milhões

_2026-12-31 · reportagem_

O Blood é uma linguagem de sistemas de código aberto criada pelos desenvolvedores do OpenCode e apresentada ao público com compilador auto-hospedado, ferramentas de verificação e saída para código de máquina nativo ou WebAssembly. Nesta apostila, você vai entender como ele combina segurança de memória sem coletor de lixo, verificação incremental e recursos para provar propriedades de programas. Também vai aprender a interpretar os benchmarks do projeto sem transformá-los em promessas gerais e a reconhecer os limites de um projeto em desenvolvimento inicial. Para aplicar a ideia sem migrar sua base de código, você verá como medir verificações e testes incrementais e como registrar decisões sobre testes pulados.

## O contexto

O Blood é uma linguagem de sistemas de código aberto disponível sob licença MIT, apresentada publicamente pelos desenvolvedores do OpenCode, agente de programação com IA. A estreia reúne três características que costumam aparecer separadas em projetos novos: segurança de memória verificada na compilação, ferramentas de verificação embutidas e compilador já escrito na própria linguagem. O código produzido pode ser código de máquina nativo ou WebAssembly, formato executado diretamente no navegador.

Compilador auto-hospedado significa que o próprio Blood serve de linguagem para escrever o compilador de Blood. O mesmo vale para a biblioteca padrão, que também já está escrita nele. Esse detalhe tem valor prático porque obriga a linguagem a sustentar um projeto grande e estruturalmente exigente: segundo os desenvolvedores, a base de código tem 3,6 milhões de linhas.

A proposta reúne familiaridade com o Rust e diferenças de ergonomia. Assim como no terreno do Rust, a segurança de memória passa por checagem de quem possui cada dado e de como ele pode ser emprestado. No Blood, porém, os desenvolvedores dizem não exigir anotações explícitas de tempo de vida, que são declarações usadas para indicar por quanto tempo uma referência permanece válida.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## Segurança de memória sem coletor de lixo

Linguagens com coletor de lixo podem recuperar automaticamente memória que deixou de ser usada, mas essa varredura executa junto com o programa e consome recursos. O Blood dispensa esse mecanismo e procura prevenir usos inseguros durante a compilação. O compilador acompanha ownership, que indica quem é responsável por um dado, e borrowing, que trata de empréstimos desse dado.

Na prática, a verificação antecipa perguntas sobre o ciclo de vida da memória. Um programa não pode simplesmente tratar toda região de memória como livre para acesso indiscriminado, porque o compilador examina a relação entre donos e empréstimos. A ausência de anotação explícita de tempo de vida reduz a carga de declarações que o desenvolvedor precisa escrever.

Existe uma ressalva diretamente reconhecida pela equipe: neste estágio inicial, o verificador de ownership ainda aceita alguns programas inseguros. Logo, a presença desse mecanismo não autoriza tratar todo programa compilado como comprovadamente seguro. A checagem é parte da proposta da linguagem, enquanto sua completa confiabilidade ainda depende da evolução do verificador.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## Como a verificação incremental produz o tempo de 0,2 segundo

![Tempo aproximado de verificação incremental após alteração de uma linha.](figuras/03-como-a-verificacao-incremental-produz-o-.png)

_Tempo aproximado de verificação incremental após alteração de uma linha._

Verificação incremental é o reaproveitamento de resultados de análises já feitas. Depois de uma alteração, o checador não precisa repetir todo o trabalho anterior: ele verifica novamente apenas aquilo que a mudança pode alcançar. O resultado válido de partes não atingidas continua sendo usado.

A medição apresentada pelos desenvolvedores foi a verificação de uma alteração de uma linha em uma função do compilador. Numa base de 3,6 milhões de linhas, essa checagem levou cerca de 0,2 segundo com verificação incremental. O número descreve verificação, não compilação completa, execução do programa ou ciclo inteiro de desenvolvimento.

O tamanho da base torna o resultado interessante, mas a forma como a mudança se espalha também importa. Uma alteração pequena em conteúdo pode atingir uma região grande de dependências, enquanto outra pode ficar confinada. Por isso, o cerca de 0,2 segundo relatado não funciona como teto garantido para qualquer edição em qualquer projeto.

O mesmo princípio aparece nos testes. A ferramenta pula aqueles cujos resultados não poderiam ser afetados pela mudança de código. O ganho vem de evitar repetição de trabalho cujo resultado já não tem motivo para mudar.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## Model checking e tipos refinados: dois jeitos de procurar erro antes

![Model checking percorre estados e mostra a sequência até a falha.](figuras/04-model-checking-e-tipos-refinados-dois-je.png)

_Model checking percorre estados e mostra a sequência até a falha._

O Blood inclui model checking, ou verificação de estados. A ferramenta examina todos os estados alcançáveis de um modelo finito. Modelo finito aqui significa que o conjunto de situações que o modelo pode assumir é limitado e pode ser percorrido pela ferramenta.

Quando uma condição especificada pelo desenvolvedor não é satisfeita, o checador mostra a sequência mais curta de ações que leva até a falha. Essa sequência funciona como uma reprodução enxuta do problema: em vez de receber apenas o aviso de que algo deu errado, o desenvolvedor vê um caminho que pode seguir para entender e corrigir o caso.

Os tipos refinados atacam outro tipo de falha. Eles permitem restringir os valores que um tipo aceita, incorporando a regra ao próprio tipo. O exemplo apresentado é um mês definido como inteiro sem sinal, limitado a valores entre 1 e 12. Assim, a restrição deixa de depender apenas de uma convenção lembrada por quem programa e passa a fazer parte da declaração dos dados.

Os dois recursos são complementares, mas não equivalem a provar que qualquer programa está livre de defeitos. O model checking trabalha sobre o modelo finito e as condições especificadas; os tipos refinados expressam limites sobre valores. O benefício depende de o modelo representar bem a situação real e de as condições escolhidas corresponderem ao que de fato precisa ser garantido.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## Os números

Os benchmarks divulgados pelo projeto medem implementações e cargas de trabalho específicas escolhidas pelos próprios desenvolvedores. Eles mostram o que aquelas implementações conseguiram naquelas condições, e não uma velocidade universal da linguagem. Para comparar resultados próprios, é preciso repetir a carga, controlar o ambiente e separar verificação incremental de execução inicial.

- 0,2 segundo: tempo aproximado de verificação de uma alteração de uma linha em uma função do compilador, numa base de 3,6 milhões de linhas, usando verificação incremental. Não é o tempo de recompilar e executar toda a base.
- 2,37: fator de velocidade relativa de uma busca com expressão regular escrita em Blood em comparação com o ripgrep, num arquivo de log de 50 MB. Considerando o ripgrep como 1, o Blood aparece como 2,37; o resultado vale para essas duas implementações e para esse arquivo.
- 50 MB: tamanho do arquivo de log usado no benchmark de busca. Ele identifica a carga medida, não um tamanho máximo de arquivo suportado.
- 38%: ganho de desempenho da implementação de compressão em Blood sobre o libdeflate no teste do projeto. É um percentual relativo àquele benchmark, e não uma redução de 38% no tamanho do arquivo.
- 1,1%: redução do tamanho do arquivo produzido nesse mesmo teste de compressão em comparação com o resultado usado na comparação. Velocidade e tamanho foram medidos separadamente.
- 25% a 27%: redução de tamanho de um módulo WebAssembly que cobre seis cargas de trabalho, comparado ao equivalente em Rust depois de compressão gzip. O ganho refere-se ao tamanho compactado, não ao tempo de execução.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## Bibliotecas e interface gráfica já incluídas

O Blood já acompanha bibliotecas para aplicativos gráficos nativos, bancos de dados, requisições HTTP e compressão de dados. HTTP é o protocolo usado para buscar e enviar dados entre cliente e servidor. A presença dessas peças permite experimentar diferentes tipos de programa sem partir apenas da biblioteca padrão.

A biblioteca de interface é acelerada pela GPU, o processador gráfico. A GPU pode assumir parte do trabalho gráfico em vez de concentrar tudo na CPU. Os desenvolvedores mostram o mesmo código de interface atendendo Linux, macOS e navegadores web.

Esse reaproveitamento de código de interface não significa que todos os detalhes de implantação sejam idênticos nos três ambientes. Ele descreve a mesma base de código de interface, enquanto requisitos de execução e comportamento de cada plataforma continuam precisando ser verificados nos testes.

O suporte de saída a WebAssembly amplia o alcance dos programas, porque o navegador consegue executar esse formato sem instalação local de um executável nativo. Isso se soma à compilação para código de máquina nativo, usado quando se quer um programa compilado para a arquitetura da máquina.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## Onde o Blood roda hoje

Nos requisitos publicados para Linux, o Blood atende sistemas x86_64 e ARM64. X86_64 é a arquitetura comum de computadores de 64 bits baseados em Intel e AMD; ARM64 é a variante de 64 bits da arquitetura ARM, presente em diferentes classes de processadores.

O sistema precisa ter glibc 2.27 ou posterior e Clang 16 ou superior. A glibc é a biblioteca C do sistema, usada como base por muitos programas; o Clang é um compilador. Esses números são versões mínimas indicadas nos requisitos, não versões da linguagem Blood.

Os builds padrão para x86_64 miram processadores Intel Haswell ou AMD Zen e mais novos. Para hardware anterior a esses alvos, há uma opção de build genérico. Quem encontrar incompatibilidade em máquina mais antiga deve considerar essa opção antes de concluir que a arquitetura x86_64, por si só, impede o uso.

Para a interface nos três ambientes mencionados, o ponto demonstrado pelo projeto é o mesmo código-fonte de UI. Isso não substitui a checagem dos requisitos de Linux indicados acima quando se prepara uma máquina de teste.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## Como funciona na prática

Imagine que sua equipe mantém uma aplicação com centenas de arquivos e quer saber se a verificação incremental melhora o ciclo depois de pequenas edições. Escolha uma única alteração pequena, anote exatamente qual foi e use a mesma versão da ferramenta e o mesmo hardware em todas as execuções. Rode uma vez com cache frio e outra com cache quente, guardando os tempos em registros separados.

Na execução inicial, anote quanto tempo leva a verificação completa e quais partes ela cobre. Depois da alteração escolhida, registre o tempo da execução incremental e o conjunto de trabalho refeito. Esses dois resultados respondem a perguntas diferentes e devem permanecer separados na tabela da equipe.

De tempos em tempos, ignore a economia e faça uma checagem completa. Compare o resultado dela com o da seleção incremental. Se aparecer divergência, ela indica que nem tudo que era necessário foi reanalisado, e o mapa de dependências ou os critérios de seleção precisam ser revistos antes de continuar confiando nos testes pulados.

## Linha do tempo

![Marcos do Blood da estreia pública ao período anterior à versão 1.0.](figuras/09-linha-do-tempo.png)

_Marcos do Blood da estreia pública ao período anterior à versão 1.0._

- Estreia pública: O Blood é apresentado como linguagem de código aberto sob licença MIT, com compilador e biblioteca padrão escritos em Blood, verificação embutida e saída para código nativo e WebAssembly.
- Na fase atual: A linguagem permanece em desenvolvimento inicial, o verificador de ownership ainda aceita alguns programas inseguros e as implementações de criptografia e TLS ainda não foram auditadas.
- Antes da versão 1.0: Os desenvolvedores não garantem compatibilidade retroativa. Programas escritos agora podem precisar de adaptação quando novas versões mudarem comportamentos ou interfaces.
- A partir da amadurecimento do projeto: o valor das medições divulgadas dependerá de novas execuções controladas e da comparação com as versões então disponíveis, sem assumir que os números atuais permanecerão iguais.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## Quem ganha e quem perde

Quem experimenta linguagens e ferramentas de verificação ganha um projeto que já junta compilador auto-hospedado, checagem incremental, testes seletivos, tipos refinados e model checking. A biblioteca de UI e as bibliotecas de dados e rede reduzem a quantidade de peças externas necessárias para montar experimentos. Quem trabalha com bases grandes também pode aproveitar a ideia de reaproveitar resultados sem migrar para o Blood.

Equipes que precisam de estabilidade de interface e de segurança comprovada em produção têm menos vantagem imediata. Antes da 1.0, não há garantia de compatibilidade retroativa, e o verificador ainda tem a limitação admitida pela equipe. Criptografia e TLS não auditados recebem orientação explícita contra uso em produção.

O benchmark compara uma implementação em Blood com ferramentas e bibliotecas estabelecidas em determinadas cargas. O ripgrep, o libdeflate e os equivalentes em Rust servem de referência nessas comparações específicas. Os resultados não demonstram que essas alternativas sejam mais lentas em toda carga nem que devem ser substituídas.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## O que ainda não se sabe

- Verificador de memória: O projeto reconhece que ele ainda aceita alguns programas inseguros. Não trate uma compilação sem erro como garantia completa de segurança de memória.
- Criptografia e TLS: As implementações não passaram por auditoria, e os desenvolvedores orientam não usá-las em produção. TLS é o protocolo que protege a comunicação entre cliente e servidor.
- Compatibilidade: Antes da versão 1.0, mudanças podem exigir adaptação de código existente. Uma experiência feita hoje pode não compilar sem ajustes depois de uma atualização.
- Alcance dos benchmarks: 2,37 vezes, 38%, 1,1% e 25% a 27% vêm de implementações e cargas específicas. Eles não preveem o resultado do seu programa nem de outras bibliotecas.
- Alcance do model checking: Examinar todos os estados de um modelo finito vale para esse modelo e para a condição especificada. Um modelo incompleto pode não representar a falha que ocorre no sistema real.
- Generalidade do tempo de 0,2 segundo: a alteração de uma linha usada no teste não representa toda alteração. Mudanças que atingem mais partes da base podem demandar mais verificação.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>

## O que você pode fazer

1. Confira o ambiente antes de instalar em Linux: confirme x86_64 ou ARM64, glibc 2.27 ou posterior e Clang 16 ou superior. O resultado esperado é saber se a máquina atende aos requisitos publicados e se o build padrão de processador é adequado.
2. Escolha o build adequado para x86_64: use o padrão em Intel Haswell ou AMD Zen e mais novos; em máquina anterior, considere a opção genérica. O esperado é reduzir problemas causados por alvo de processador incompatível.
3. Consulte o site do projeto e o repositório no GitHub: lá estão o código-fonte, as instruções de instalação e a documentação. O esperado é obter as instruções do próprio projeto antes de montar o ambiente de experimento.
4. Mantenha a experimentação separada do trabalho de produção, sobretudo para criptografia e TLS não auditados. O esperado é impedir que limitações já reconhecidas pelo projeto atinjam dados e serviços reais.
5. Faça sua própria medição incremental com mesma versão da ferramenta e mesmo hardware, aplicando a mesma alteração. Registre separadamente cache frio, cache quente, execução inicial e execução incremental. O esperado é obter números que digam respeito ao seu projeto e à condição em que foram medidos.
6. Compare ocasionalmente a verificação incremental com uma checagem completa. O esperado é detectar divergências entre o trabalho pulado e o trabalho que precisava ser feito.
7. Leve o princípio ao seu fluxo atual sem migrar de linguagem: mantenha um mapa de dependências que registre qual arquivo pesa sobre qual outro, junto do resultado de cada execução. A integração contínua deve guardar esses dados e repetir uma checagem completa periodicamente, deixando registrada e auditável a decisão de pular um teste.

## Glossário

- Ownership: Relação de posse de um dado, usada pelo compilador para acompanhar responsabilidades e segurança de memória.
- Empréstimo (borrowing): Uso temporário de um dado por outra parte, verificado pelo compilador conforme as regras da linguagem.
- Tempo de vida: Duração em que uma referência ou região de memória pode ser considerada válida; anotações explícitas são declarações escritas pelo programador sobre isso.
- Coletor de lixo: Mecanismo em tempo de execução que recupera memória não utilizada e consome recursos para fazer essa varredura.
- Compilador auto-hospedado: Compilador cuja própria implementação é escrita na linguagem que ele compila.
- Verificação incremental: Reaproveitamento de resultados anteriores, refazendo apenas a verificação alcançada pela mudança.
- Cache frio e cache quente: condições de medição em que resultados anteriores ainda não estão disponíveis no cache ou já estão disponíveis para reaproveitamento.
- Model checking: Verificação que percorre os estados alcançáveis de um modelo finito e procura uma falha de uma condição especificada.
- Tipo refinado: Tipo com uma restrição adicional sobre os valores que pode aceitar, como um inteiro sem sinal limitado a 1 a 12.
- WebAssembly: Formato de código executado diretamente no navegador e usado como um dos alvos de compilação do Blood.
- Glibc: biblioteca C do sistema Linux indicada entre os requisitos de execução.
- Clang: Compilador cujas versões são usadas para especificar o requisito mínimo de Clang 16.
- HTTP: Protocolo para buscar e enviar dados na rede entre clientes e servidores.
- TLS: Protocolo de proteção da comunicação entre servidor e cliente.
- Integração contínua: Fluxo em que um servidor executa verificações e testes a cada envio de código.

## Para onde ir depois

Comece consultando o site do projeto e o repositório no GitHub para obter código-fonte, instalação e documentação atualizadas. Faça o primeiro contato numa máquina que atenda aos requisitos de Linux, sem colocar criptografia ou TLS do projeto em produção.

Se o objetivo principal for melhorar o fluxo de testes da equipe, pratique a parte que independe do Blood. Escreva o mapa de dependências, guarde junto a cada execução o resultado e o motivo de um teste ter sido pulado ou executado, e programe checagens completas periódicas na integração contínua.

Repita a medição com diferentes alterações, registrando o alcance de cada uma. Essa prática separa ganhos reais de coincidências de cache e permite avaliar se a seleção incremental continua correta quando a base de código muda.

Fonte: <https://linuxiac.com/opencode-developers-unveil-blood-a-new-systems-programming-language/>
