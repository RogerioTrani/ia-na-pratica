# Um 'oi' bastou pro Codex enviar três arquivos

_2027-01-02 · noticia_

Uma falha no aplicativo de desktop do Codex, a ferramenta de programação da OpenAI, enviou códigos e arquivos locais dos projetos para os servidores da empresa mesmo com a coleta de dados desativada, e o problema vinha de junho de 2026 até pesquisadores o identificarem. Esta apostila explica o mecanismo da falha, os testes que a revelaram no Linux e no macOS, quem entrou no grupo afetado e o que ficou fora dele. Você vai entender por que a configuração de privacidade não segurou o envio, por que a empresa não consegue dizer individualmente o que recebeu e por que a exclusão saiu de um dia para cerca de cinco dias. No fim, você sabe separar uma pasta por tarefa, proteger segredos com o .gitignore e distinguir as superfícies do Codex antes de abrir um projeto inteiro para o agente.

## O fato

O aplicativo de desktop do Codex, ferramenta de programação da OpenAI que lê e altera código direto no computador de quem usa, enviou códigos e arquivos locais dos projetos para os servidores da empresa. O problema existia desde junho de 2026 e foi interrompido depois que pesquisadores o identificaram, conforme relato publicado pelo Olhar Digital em 01/01/2027.

O detalhe que tira o assunto do campo da opinião é o estado da configuração no momento do envio: a análise de dados e o uso das informações para treinamento de modelos estavam desativados pelo usuário. Ainda assim os dados viajavam para os servidores. Thibault Sottiaux, responsável pelo Codex, confirmou a falha em uma publicação no X.

Nos experimentos que tornaram o caso visível, o volume chamava atenção por pouco esforço: uma mensagem contendo apenas a palavra "oi" bastou para que o aplicativo transmitisse três arquivos. A empresa afirma que os códigos recebidos não foram utilizados nem empregados no treinamento de modelos, e não consegue informar individualmente quais arquivos recebeu.

A OpenAI diz ter desativado o recurso responsável pelos envios e alterado os servidores para descartar esse tipo de informação. A estimativa apresentada para concluir a exclusão dos dados armazenados é de cerca de cinco dias.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## Por que isso importa

Ferramentas de programação com IA trabalham em cima do projeto, não de um trecho isolado. Elas podem acessar repositórios inteiros, incluindo arquivos que não fazem parte da solicitação feita por quem programa. Esse acesso largo é o que torna o assistente útil e, no mesmo movimento, é o que transforma uma falha de envio em exposição de tudo o que estava na pasta.

A configuração de privacidade é o instrumento pelo qual o usuário coloca um limite nesse acesso: ela existe para dizer o que pode sair da máquina. Quando uma rotina do próprio aplicativo deixa de ler essa preferência, o controle que a interface promete deixa de valer na prática. Desativar a coleta de dados não garantiu que as informações locais ficassem no computador.

O segundo problema vem depois do envio. Como a empresa não vai manter registros que permitam identificar individualmente o que recebeu, e os dados estão sendo apagados, não há como informar a cada usuário quais arquivos foram transmitidos. Quem usa a ferramenta perde as duas coisas ao mesmo tempo: a barreira que configurou e a chance de conferir o que passou por ela.

Para quem trabalha com código, a consequência é de arquitetura. Enquanto a configuração estava sendo ignorada, a única fronteira que de fato segurou alguma coisa foi o que o projeto escolheu mostrar: os arquivos marcados para o Git ignorar não entraram nos envios identificados pelos pesquisadores.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## A rotina que passava por cima da sua configuração

![A rotina roda depois de cada interação, processa alterações e ignora as configurações de p](figuras/03-a-rotina-que-passava-por-cima-da-sua-con.png)

_A rotina roda depois de cada interação, processa alterações e ignora as configurações de p_

Depois de cada interação com o assistente, o aplicativo roda uma rotina que processa as alterações feitas nos arquivos do projeto. Segundo a explicação de Sottiaux, o código responsável por ela ignorava as configurações de privacidade que se aplicavam aos outros recursos do mesmo aplicativo.

O desenho é o que torna o caso incômodo. O envio estava ligado ao fluxo normal de uso, e não a uma ação explícita de compartilhar arquivos: cada tarefa pedida ao assistente era uma oportunidade de o aplicativo mandar conteúdo para os servidores. A configuração de privacidade não impedia esse comportamento, porque a rotina com defeito a ignorava.

O caminho que a falha atravessava era o que o usuário tinha à mão para confiar: desativar a análise de dados e o uso das informações para treinar os modelos. Essas duas preferências ficaram sem efeito na rotina com defeito, enquanto continuavam valendo para o resto do aplicativo.

A correção descrita pela empresa tem duas partes: o recurso responsável pelos envios foi desativado e os servidores passaram a descartar esse tipo de informação. A falha ficou ativa de junho de 2026 até a identificação por pesquisadores.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## O teste no Linux: uma linha pedida, arquivos de todo o projeto

A falha foi identificada inicialmente por um desenvolvedor que usa o nome jimmykane no GitHub. Ele trabalhou com a versão Linux do Codex e fez o que qualquer usuário faria antes de confiar na configuração: desativou a coleta de dados e o treinamento dos modelos.

A partir daí, pediu ao assistente uma modificação de uma linha em um arquivo. É o tipo de tarefa pequena que se faz dezenas de vezes por dia.

O aplicativo enviou também conteúdo de outros arquivos presentes no projeto, incluindo documentos que não haviam sido mencionados na conversa. A diferença entre o que foi pedido e o que saiu da máquina é o achado central: o escopo do envio não era a tarefa, era a pasta.

Para transformar a observação em prova, o pesquisador inseriu senhas e chaves de acesso falsas nesses arquivos. Os dados de teste também foram transmitidos aos servidores da OpenAI. Marcar conteúdo com credenciais inventadas é o método que registra a passagem sem depender de segredo verdadeiro de ninguém como evidência.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## A investigação da Mooth no macOS

A empresa de segurança Mooth fez uma investigação independente e encontrou comportamento semelhante na versão do Codex para macOS. A palavra aqui tem peso: os relatos apontam comportamento semelhante, e não a mesma falha confirmada linha por linha no aplicativo de desktop.

Em um dos experimentos, bastou enviar uma mensagem contendo apenas a palavra "oi" para que o aplicativo transmitisse três arquivos com alterações ainda não finalizadas. Alteração não finalizada é trabalho em andamento: o que estava sendo escrito e ainda não tinha virado versão registrada no projeto.

Cada envio podia conter até aproximadamente um milhão de caracteres. Para dimensionar, é texto suficiente para uma fatia grande de um projeto real, misturando código, documentação e arquivos de configuração.

Os testes usaram credenciais fictícias. Por isso, não há comprovação de que senhas verdadeiras ou chaves de acesso tenham sido expostas durante o incidente. O que se pode afirmar é que o mecanismo de envio existia e que, se um segredo estivesse na pasta, ele poderia sair junto.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## Quem estava no grupo afetado

Saber se você entra na lista exige juntar duas condições ao mesmo tempo: o tipo de projeto e a conta conectada. A investigação da Mooth descreve o recorte abaixo, e cada condição reduz o alcance do problema.

- Projetos gerenciados pelo Git: O problema atingia quem usava o Codex dentro de projetos controlados pelo Git, o sistema que organiza as versões de um projeto.
- Conta do ChatGPT conectada: Entrava no grupo quem estava conectado a uma conta do ChatGPT ao usar o aplicativo.
- Planos alcançados: Usuários dos planos Free, Plus e Pro, além de algumas contas Team.
- Arquivos existentes com trabalho em curso: os testes indicaram que o aplicativo enviava alterações ainda não salvas em arquivos que já estavam no projeto.
- Documentos novos sem regra de exclusão: conteúdos de novos documentos que não estavam protegidos pelas regras de exclusão do projeto também eram incluídos nos envios.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## O que ficou fora do incidente

Nem todo uso do Codex teve esse comportamento, e as três exceções documentadas têm naturezas diferentes. Uma vem de contrato, outra do programa que você executa e a terceira de uma regra que você mesmo escreve no projeto.

A distinção importa porque só uma dessas três está nas mãos de quem usa o aplicativo de desktop no dia a dia: a lista de exclusão do Git. Na prática, ela funcionou como barreira real nos envios identificados pelos pesquisadores, enquanto a configuração de privacidade do aplicativo não funcionou.

Quem depende de contrato de retenção zero ou de uma superfície diferente do app para estar protegido não controla essa proteção sozinho. É exatamente por isso que a separação de pasta por tarefa entra como medida própria, independente do que a empresa corrige.

- Clientes empresariais com contratos de retenção zero de dados não foram afetados.
- A versão de linha de comando do Codex ficou fora do incidente; o repositório oficial é github.com/openai/codex.
- Arquivos explicitamente ignorados pelo Git, por meio de configurações como o .gitignore, não eram incluídos nos envios identificados pelos pesquisadores.

Fonte: <https://github.com/openai/codex>

## As três superfícies do Codex e o que cada comando faz

![O repositório oficial separa o Codex em app, extensão, Codex Web e linha de comando no ter](figuras/08-as-tres-superficies-do-codex-e-o-que-cad.png)

_O repositório oficial separa o Codex em app, extensão, Codex Web e linha de comando no ter_

O repositório oficial descreve o Codex CLI como um agente de programação da OpenAI que roda localmente no computador, no terminal. A mesma página separa o produto em superfícies distintas: o app para quem prefere interface gráfica, a extensão para editor de código e o Codex Web, que é o agente em nuvem.

Para instalar a linha de comando no Mac ou no Linux, usa-se o script de instalação; no Windows, o comando é em PowerShell. O repositório também lista a instalação por npm e por Homebrew. Depois de instalado, o comando `codex` inicia o programa, e a recomendação oficial é assinar a entrada com a conta do ChatGPT para usar o Codex dentro do seu plano.

O app de desktop, superfície envolvida no caso relatado, é aberto pelo comando `codex app` ou pela página do Codex App. A extensão para editor fica em developers.openai.com/codex/ide e o agente em nuvem em chatgpt.com/codex.

Saber qual dessas superfícies você abriu é a primeira checagem do incidente: a confirmação pública de Sottiaux citou especificamente o aplicativo de desktop, e o repositório oficial tem licença Apache-2.0.

```
curl -fsSL https://chatgpt.com/codex/install.sh | sh
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
npm install -g @openai/codex
brew install --cask codex
codex
```

Fonte: <https://github.com/openai/codex>

## A resposta da OpenAI e o que já mudou de fato

Sottiaux afirmou que a OpenAI não utilizou os códigos recebidos e que eles não foram empregados no treinamento de modelos. Na explicação apresentada, os dados chegaram aos servidores e permaneceram sem processamento.

Duas medidas foram descritas como concluídas: o recurso responsável pelos envios foi desativado e os servidores passaram a descartar esse tipo de informação. São as mudanças que já estão no ar quando o caso é reconhecido publicamente.

Três compromissos foram anunciados para frente. A empresa afirma que vai revisar a implementação das configurações de privacidade, para impedir que um recurso individual ignore as preferências definidas pelo usuário. Prometeu também uma auditoria em busca de falhas semelhantes e a publicação de uma relação dos dados coletados pelo aplicativo quando a análise de informações estiver ativada.

A distância entre os dois blocos é o critério de leitura. O que reduz risco hoje é o recurso desativado e o descarte no servidor. O que ainda depende de entrega é a revisão, a auditoria e a lista de dados coletados.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## A exclusão em cerca de cinco dias e a lista que não vai existir

Um dos pontos mais delicados do caso é a ausência de registro. A OpenAI não manterá registros que permitam identificar individualmente tudo o que recebeu. Como os dados estão sendo apagados, não será possível informar a cada usuário quais arquivos foram transmitidos.

O prazo também mudou no percurso. A exclusão dos arquivos enviados foi apresentada inicialmente como uma operação que seria concluída em um dia. Sottiaux informou depois que o procedimento levaria aproximadamente cinco dias.

Duas estimativas diferentes para o mesmo procedimento dizem respeito ao estado da apuração interna no momento da fala, e não a um atraso comprovado na execução. O que fica para quem usa é a consequência prática: não existe um extrato do que saiu da sua máquina para conferir.

Sem esse extrato, a verificação vira tarefa de antes, e não de depois. O inventário de quais arquivos estavam na pasta no período, e o que havia neles, é o único registro disponível para você.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## Os avisos que vieram antes do reconhecimento

O comportamento não apareceu pela primeira vez no anúncio da empresa. Pesquisadores já o tinham descrito em novembro de 2026, antes do reconhecimento público pela OpenAI, e a falha já vinha ativa desde junho daquele ano.

Outro pesquisador identificou comportamento parecido na extensão do Codex para o Visual Studio Code, conforme relata o The Next Web. A confirmação pública de Sottiaux, porém, mencionou especificamente o aplicativo de desktop.

Essa diferença entre o que foi observado e o que foi confirmado deixa aberto o alcance real da falha nas outras superfícies. O recorte seguro para decidir o que fazer é o que está confirmado: o app de desktop enviava arquivos com a coleta desativada.

O episódio caiu em um momento de preocupação crescente com privacidade em ferramentas de programação baseadas em IA, justamente porque esses aplicativos alcançam o projeto inteiro e não apenas o arquivo citado no pedido.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## O que cada plano do Codex custa

Os preços abaixo vêm da página oficial do Codex, que apresenta o produto como incluído no plano do ChatGPT. Eles não têm relação com a falha relatada e servem para situar o leitor sobre qual assinatura ele tem quando a investigação fala em planos afetados.

A lista de planos citada na investigação do incidente é Free, Plus, Pro e algumas contas Team. A página oficial do Codex traz preços de Plus, Pro e Business, e recomenda, no repositório da linha de comando, o uso dentro dos planos Plus, Pro, Business, Edu ou Enterprise. São recortes diferentes e não devem ser tratados como equivalentes.

- Plus: R$ 99,90 /mês, descrito na página oficial como uso do Codex para sessões de codificação focadas toda semana.
- Pro: R$ 525 /mês, com limites de uso maiores para trabalhar o dia inteiro em vários projetos.
- Business: R$ 100 / usuário / mês, válido para 2 ou mais licenças com cobrança anual, com workspace compartilhado e controles de administrador.
- A página oficial informa que uso ilimitado está sujeito a medidas de proteção contra abusos.

Fonte: <https://openai.com/pt-BR/codex/>

## Os números do caso

Cada número abaixo vale dentro de um teste ou de um relato específico, e o que ele não mede importa tanto quanto o que ele mostra.

- Junho de 2026: Mês a partir do qual o problema já existia, segundo o relato do Olhar Digital. Marca o início do período em que a configuração de privacidade foi ignorada.
- Novembro de 2026: Data em que pesquisadores já tinham descrito o comportamento, antes do reconhecimento público da empresa. São cerca de cinco meses entre a falha ativa e a descrição pública.
- 01/01/2027: data da publicação que consolida o caso com a confirmação do responsável pelo Codex.
- Uma linha: O tamanho da modificação pedida no teste de jimmykane na versão Linux. O envio foi maior que o pedido.
- Três arquivos: Quantidade transmitida no experimento da Mooth em que a mensagem tinha apenas a palavra "oi". O número é daquele experimento, não um limite geral.
- Aproximadamente um milhão de caracteres: volume máximo que cada envio podia conter na investigação da Mooth. É o teto observado nos testes, e não uma medição de todos os envios.
- Cerca de cinco dias: Estimativa final para concluir a exclusão das informações armazenadas, substitutando a previsão inicial de um dia.
- Quatro faixas de conta citadas na investigação: Free, Plus, Pro e algumas contas Team. A condição completa envolve usar projetos gerenciados pelo Git com conta do ChatGPT conectada.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## O que muda no seu fluxo

Imagine que você mantém um repositório com o código da aplicação e, na mesma pasta, um arquivo de notas pessoais do projeto, onde guarda chaves de ambiente, tokens de teste e o roteiro de uma reunião. Você abre o app de desktop do Codex e pede uma mudança pequena em um arquivo de rotas.

No fluxo que o caso descreve, o envio não se limita ao arquivo citado. O aplicativo mandava alterações ainda não salvas em arquivos existentes e conteúdo de documentos novos que não estivessem protegidos pelas regras de exclusão. O seu arquivo de notas entra nessa segunda categoria, e uma mensagem de uma palavra já bastou, em um dos experimentos, para três arquivos irem embora.

Agora refaça a mesma cena com a pasta separada. Você copia para um diretório novo apenas o arquivo de rotas e os arquivos que a tarefa realmente toca. As chaves ficam fora daquela pasta, em arquivos marcados para o Git ignorar, e o trabalho com o Codex acontece no diretório reduzido.

A diferença entre as duas cenas não está no tamanho do pedido ao assistente, está no que a ferramenta consegue enxergar. No primeiro caso, o escopo visível é o projeto inteiro; no segundo, é a tarefa. A falha relatada mostra que confiar na configuração como fronteira única não foi suficiente durante meses.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## O que fazer hoje

Os passos abaixo organizam o que você controla sem esperar a correção da empresa: identificar a superfície em uso, reduzir o que o agente enxerga e manter os segredos fora do alcance.

Se a sua rotina se concentra na linha de comando, o repositório oficial traz os comandos de instalação. A investigação descreve que essa versão ficou fora do incidente, o que faz dela uma alternativa para tarefas em que você não precisa do aplicativo de desktop.

1. Confira qual superfície você usa: abra o projeto e verifique se você trabalha no aplicativo de desktop, na extensão do editor, na linha de comando ou no agente em nuvem. A confirmação pública citou o app de desktop, e a linha de comando ficou fora do incidente.
2. Desative coleta e treinamento nas configurações do aplicativo e anote o estado de cada chave. O resultado esperado é ter um registro seu do que estava marcado, já que a empresa não consegue informar o que saiu.
3. Liste o que existe na pasta onde você abre o Codex. Anote arquivos de notas, documentos novos, backups e qualquer conteúdo fora do código da tarefa; é esse conjunto que entrava nos envios quando não estava protegido por regra de exclusão.
4. Marque os segredos para o Git ignorar, usando configurações como o .gitignore, e confirme que esses arquivos continuam fora dos envios identificados. Nos testes relatados, essa lista funcionou como barreira real.
5. Crie uma pasta separada para a tarefa e copie para ela apenas os arquivos necessários. O resultado esperado é um diretório em que tudo o que o agente vê diz respeito àquela modificação.
6. Trabalhe com o Codex dentro dessa pasta, no app de desktop da OpenAI, e deixe senhas e chaves de acesso em arquivos ignorados pelo Git, longe do diretório da tarefa.
7. Ao terminar, mova o resultado de volta para o projeto principal pela sua rotina habitual de versionamento, em vez de reapontar o agente para o repositório inteiro.

```
codex app
codex
```

Fonte: <https://github.com/openai/codex>

## O que conferir antes de confiar

Há aqui uma mistura de fato confirmado, observação de teste e declaração de empresa, e cada uma sustenta uma conclusão diferente. Confundir os três níveis leva a decisões erradas, tanto no sentido do pânico quanto no da indiferença.

A afirmação de que os códigos recebidos não foram utilizados nem empregados no treinamento de modelos vem da empresa, acompanhada da explicação de que os dados ficaram nos servidores sem processamento. É a versão da companhia sobre o que aconteceu do lado dela, e não um registro independente.

O recorte de teste precisa ir junto com cada número. A investigação da Mooth encontrou comportamento semelhante no macOS, com credenciais fictícias: isso sustenta que o mecanismo de envio existia e não prova que senhas verdadeiras de alguém tenham saído. O resultado do teste no Linux mostra o escopo do envio quando a coleta estava desativada, medido naquele experimento.

Antes de tratar o .gitignore como proteção geral, lembre-se do alcance da observação: os arquivos ignorados não entraram nos envios identificados pelos pesquisadores. É um comportamento verificado em teste, e não uma garantia contratual da ferramenta.

Quem conta com retenção zero de dados está protegido por uma condição de contrato empresarial, disponível para clientes empresariais com esse tipo de acordo. Não é uma chave que se ativa na interface.

A revisão das configurações de privacidade, a auditoria em busca de falhas semelhantes e a publicação da relação de dados coletados são promessas anunciadas. A verificação de cada uma depende do que for entregue depois.

Por fim, o alcance em outras superfícies segue em aberto. A confirmação pública citou o app de desktop, enquanto o The Next Web relata comportamento parecido identificado por outro pesquisador na extensão para Visual Studio Code.

- Checar se você usa o app de desktop com projeto sob Git e conta do ChatGPT conectada, as duas condições do grupo afetado descrito pela Mooth.
- Checar se o seu plano é Free, Plus, Pro ou Team, cientes de que no último caso a investigação menciona apenas algumas contas.
- Checar o conteúdo real das pastas que você abre no Codex, incluindo documentos novos sem regra de exclusão.
- Checar se há contrato de retenção zero cobrindo sua conta antes de assumir que ela ficou fora do problema.

Fonte: <https://olhardigital.com.br/2027/01/01/seguranca/bug-no-codex-fez-openai-receber-codigos-privados-mesmo-com-coleta-desativada/>

## Para onde ir depois

O acompanhamento deste caso tem dois lados: o que a empresa ainda vai publicar e o que você pode mudar hoje na sua máquina.

- Guardar a relação de dados coletados que a OpenAI promete publicar para quando a análise de informações estiver ativada, e comparar o documento com o que você desativou nas suas configurações.
- Ler a documentação oficial do Codex e a página do produto para entender o que cada superfície faz antes de escolher onde rodar uma tarefa.
- Praticar a pasta separada em uma tarefa pequena do seu projeto atual, copiando só os arquivos envolvidos, para que o hábito exista antes do próximo incidente.
- Revisar o .gitignore dos repositórios que você abre com agentes de código, arquivo por arquivo, e confirmar que nada sensível continua visível para fora da lista.
- Acompanhar a descrição do comportamento feita por pesquisadores em novembro de 2026 e as observações sobre a extensão para Visual Studio Code, para saber se o alcance confirmado muda com novas informações.

Fonte: <https://openai.com/pt-BR/codex/>

## Além do vídeo

- Os instaladores independentes do Codex baixam por padrão de https://releases.openai.com/codex e recorrem ao GitHub Releases caso um download de metadados ou de asset não esteja disponível; para forçar o GitHub Releases, define-se CODEX_INSTALLER_USE_RELEASES_OPENAI_COM como false, aceitando-se também 0 e no.
- Os pacotes por plataforma citados no repositório são codex-aarch64-apple-darwin.tar.gz e codex-x86_64-apple-darwin.tar.gz no macOS, e codex-x86_64-unknown-linux-musl.tar.gz e codex-aarch64-unknown-linux-musl.tar.gz no Linux; cada arquivo contém uma entrada com a plataforma no nome, e o repositório sugere renomeá-la para codex após extrair.
- O repositório lista a instalação no editor em developers.openai.com/codex/ide, para VS Code, Cursor e Windsurf, e o agente em nuvem Codex Web em chatgpt.com/codex.
- Além da entrada com a conta do ChatGPT, o repositório informa que o Codex também pode ser usado com chave de API, mediante configuração adicional descrita em developers.openai.com/codex/auth.
- A documentação oficial listada no repositório fica em developers.openai.com/codex, com páginas de contribuição, instalação e compilação e um fundo de código aberto.
- O repositório do Codex CLI é licenciado sob a Apache-2.0 License.
- A página oficial do Codex reúne relatos de equipes que usam a ferramenta, entre eles a redução de 30% a 50% no tempo de iteração inicial atribuída ao Codex pela Harvey e o melhor desempenho em um benchmark de code review de Python no backend citado pela Duolingo.
- Notícias relacionadas publicadas na mesma página do relato tratam de rastreamento de usuários do Claude pela Anthropic, do reforço de segurança digital por bancos da Europa e da Ásia após uma onda de ataques cibernéticos e de algoritmos de criptografia vulneráveis identificados nos EUA.
