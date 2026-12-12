# Seu Claude pode barrar pesquisa legítima de criptografia

_2026-12-12 · noticia_

Esta apostila explica a atualização da política de uso do Claude anunciada pela Anthropic em 8 de dezembro de 2026. Você vai entender o que passou a ser proibido, por que a regra existe e o que continua liberado para quem trabalha com criptografia. Também vai ver onde o bloqueio pode barrar pesquisa legítima e como reportar um caso de erro pelo /feedback no Claude Code. Ao final, você sabe distinguir um pedido permitido de um proibido e agir quando o filtro errar.

## O fato

Em 8 de dezembro de 2026, a Anthropic anunciou a atualização da política de uso do Claude e a ampliação das suas proteções de segurança cibernética, chamadas de safeguards, voltadas à criptoanálise. A empresa diz que a mudança foca em impedir o avanço de métodos para quebrar criptografia amplamente usada em sistemas do mundo real. O motivo citado é a capacidade matemática cada vez maior dos modelos avançados.

A partir daquela data, a política de uso proíbe usar o Claude para desenvolver métodos novos ou melhorados de quebrar criptografia amplamente usada, ou para resolver os problemas matemáticos em que essa segurança se apoia. As proteções já estão ativas nos modelos Claude Opus 5.5, Fable 5.2 e Mythos 5.2.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## Por que isso importa

Criptografia é o conjunto de técnicas que embaralha informação para que só quem tem a chave consiga lê-la. Ela protege mensagens, pagamentos, contas e conexões que você usa todos os dias. Cada técnica dessas se baseia em um algoritmo, que é a receita matemática do embaralhamento. Uma cifra é a aplicação desse algoritmo para transformar uma informação em outra ilegível.

Criptoanálise é a área que estuda como quebrar uma cifra, ou seja, como ler a informação sem ter a chave. Ela existe porque a segurança de um sistema só vale enquanto o ataque não for viável. Quando um algoritmo amplamente usado cai, muita coisa cai junto, porque ele está instalado em milhões de sistemas. Por isso a nova regra se concentra nesse tipo de alvo e não em qualquer criptografia.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## O que a regra proíbe

A proibição tem dois alvos. O primeiro é o desenvolvimento de métodos novos ou melhorados para quebrar criptografia amplamente usada em sistemas reais. O segundo é o uso do Claude para resolver os problemas matemáticos em que essa segurança se apoia. Os dois alvos se completam: um ataque pode vir de uma ideia nova ou de uma solução matemática que enfraquece a base de um algoritmo.

A proteção cobre a pesquisa que busca novas formas de quebrar criptografia. Os exemplos citados são os ataques aos algoritmos padrão de hoje, aos seus substitutos pós-quânticos e ao desenho de protocolos de comunicação seguros. O ponto central é o objetivo da pesquisa: trabalhar para quebrar esses sistemas. O uso comum de criptografia fica fora dessa cobertura.

- Desenvolver métodos novos ou melhorados para quebrar criptografia amplamente usada em sistemas reais.
- Usar o Claude para resolver os problemas matemáticos em que a segurança dessa criptografia se apoia.
- Pesquisar ataques a algoritmos padrão atuais e a seus substitutos pós-quânticos.
- Pesquisar formas novas de quebrar protocolos de comunicação seguros.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## Quem é afetado

A regra não tem exceção por tipo de cliente. Ela vale para todos os clientes, incluindo os que participam do Cyber Verification Program. Estar verificado no programa não libera a pesquisa proibida. Por isso, quem trabalha com segurança não deve supor que a verificação resolve o caso.

Para quem usa o Claude no dia a dia, a mudança tende a passar despercebida. A parte que pode sentir o efeito é a pesquisa de segurança e de criptografia, porque é ali que pedidos legítimos e pedidos proibidos se parecem mais.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## Os números

![A Anthropic estima que as proteções afetem menos de 0,006% das sessões no Opus.](figuras/05-os-numeros.png)

_A Anthropic estima que as proteções afetem menos de 0,006% das sessões no Opus._

A Anthropic estima que as proteções afetem menos de 0,006% das sessões no Opus. Sessão é o conjunto de interações de uma pessoa com o modelo em um período de uso. Esse número é uma estimativa da empresa, e ele mede a fração de sessões afetadas, não a fração de pedidos legítimos barrados. Por isso, ele não permite concluir quantos usuários especificamente vão encontrar erro.

O número também fala só do Opus. A empresa não diz, nesse anúncio, a mesma proporção para os outros modelos citados. Para ler o dado corretamente, lembre que ele vale para o Opus e para a estimativa da própria Anthropic.

- Menos de 0,006%: estimativa da Anthropic sobre a fração de sessões no Opus que devem ser afetadas.
- Sessão: o conjunto de interações de uma pessoa com o modelo, não cada pergunta isolada.
- Modelos com as proteções ativas: Claude Opus 5.5, Fable 5.2 e Mythos 5.2.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## O que continua liberado

A própria Anthropic diz que a mudança não pretende restringir a adição de criptografia a um aplicativo, o desenvolvimento de algoritmos quânticos que não sejam criptográficos, nem a busca de falhas em código de criptografia. Ou seja, quem constrói sistemas e quer protegê-los segue com liberdade para isso.

Também continua permitido corrigir fraquezas conhecidas. A empresa cita cipher suites desatualizadas, que são conjuntos de algoritmos usados para proteger uma conexão, e sementes aleatórias fracas, que são o ponto de partida dos números aleatórios quando ele é previsível. Você pode atualizar o código para seguir as boas práticas atuais. A lógica é simples: quem mantém o sistema pode consertar o que já está quebrado.

- Adicionar criptografia a um aplicativo.
- Desenvolver algoritmos quânticos que não sejam criptográficos.
- Encontrar falhas em código de criptografia.
- Atualizar cipher suites desatualizadas para as práticas atuais.
- Corrigir sementes aleatórias fracas.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## Onde o bloqueio pode errar

A Anthropic admite que as proteções podem barrar trabalho que não viola a regra. O caso citado é o desenho de criptografia nova, que pode se sobrepor à pesquisa proibida na superfície, mesmo sendo permitido. A empresa também cita a pesquisa de matemática vizinha, como a teoria dos números, que estuda propriedades dos números inteiros, e a teoria da complexidade computacional, que estuda quanto esforço um problema exige para ser resolvido.

Além disso, o filtro pode sinalizar por engano um trabalho permitido. Esses casos são chamados de falsos positivos. A Anthropic afirma que vai continuar refinando as proteções para reduzir esses erros. Até lá, se você trabalha nessas áreas, espere atrito e saiba onde ele costuma aparecer.

- Desenho de criptografia nova, que pode ser barrado mesmo sem violar a regra.
- Teoria dos números, que pode se sobrepor ao trabalho proibido.
- Complexidade computacional, pelo mesmo motivo.
- Falsos positivos: trabalho permitido sinalizado por engano.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## Exemplo: o que pode e o que não pode

Exemplo: uma equipe de desenvolvimento quer adicionar criptografia às mensagens de um aplicativo. Esse trabalho continua liberado, porque a regra não restringe a adição de criptografia a um app. Se a mesma equipe pede ao Claude para achar uma forma nova de quebrar o algoritmo padrão que ela usa, o pedido cai no alvo proibido.

Exemplo: um pesquisador percebe que um sistema usa sementes aleatórias fracas. Pedir ajuda para corrigir essa falha está dentro do que a empresa diz que continua permitido. Se o mesmo pesquisador pede para criar um ataque que explore essa fraqueza em outros sistemas reais, o pedido entra na proibição. A diferença está no objetivo: consertar ou atacar.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## O que fazer hoje

![Passos para lidar com um bloqueio: enviar o pedido, reportar com /feedback e conferir a re](figuras/09-o-que-fazer-hoje.png)

_Passos para lidar com um bloqueio: enviar o pedido, reportar com /feedback e conferir a re_

1. Abra o Claude Code e envie o pedido normalmente. Resultado esperado: o pedido é processado ou barrado pelo filtro.
2. Se o filtro bloquear um pedido que você considera legítimo, digite o comando /feedback dentro do Claude Code. Resultado esperado: a tela de feedback se abre para o relato.
3. Descreva o que aconteceu no seu pedido, com o contexto do trabalho e o trecho que foi barrado. Resultado esperado: o caso chega à Anthropic como um exemplo concreto.
4. Use o caso para comparar com a regra: confira se o pedido se encaixa em algum dos casos liberados. Resultado esperado: você sabe se o bloqueio é um erro a reportar ou um limite da política.

```
/feedback
```

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## O que conferir

Antes de confiar no resultado de um pedido de criptografia, confira o objetivo dele. Pedidos para adicionar, corrigir ou atualizar criptografia seguem liberados. Pedidos para criar ataques contra algoritmos padrão ou seus substitutos pós-quânticos estão proibidos, assim como os que buscam quebrar protocolos seguros.

Também confira se o bloqueio é um falso positivo. Se a sua pesquisa é de desenho de criptografia nova, teoria dos números ou complexidade computacional, é comum que o filtro atrapalhe mesmo sem violação. Nesse caso, a revisão humana importa: quem avalia o resultado deve checar se o trabalho é permitido antes de seguir com ele.

- Confira se o objetivo do pedido é corrigir ou atacar.
- Separe o que é fato da política do que é sua hipótese sobre o filtro.
- Em pesquisa de fronteira, faça revisão humana antes de usar qualquer resultado.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## Glossário

- Criptografia: técnica que embaralha informação para que só quem tem a chave consiga lê-la.
- Cifra: método concreto que transforma uma informação em outra ilegível.
- Criptoanálise: estudo de como quebrar uma cifra ou um algoritmo de criptografia.
- Algoritmo: receita matemática com passos definidos para executar uma tarefa.
- Algoritmo pós-quântico: algoritmo pensado para substituir os atuais e resistir a computadores quânticos.
- Cipher suite: conjunto de algoritmos usado para proteger uma conexão.
- Semente aleatória: valor inicial usado para gerar números aleatórios. Se for previsível, a criptografia perde força.
- Teoria dos números: área da matemática que estuda as propriedades dos números inteiros.
- Complexidade computacional: área que mede o esforço necessário para resolver um problema.
- Falso positivo: alerta que marca como problema algo que não é.
- Sessão: conjunto de interações de uma pessoa com o modelo em um período de uso.

## Para onde ir depois

- Leia o anúncio oficial da Anthropic sobre a atualização da política de uso e das proteções de criptoanálise.
- Reveja a lista de casos liberados e proibidos antes de cada pedido de criptografia.
- Se o filtro barrar um trabalho legítimo, reporte o caso com /feedback no Claude Code e guarde o pedido e a resposta para comparar.

Fonte: <https://claude.com/changelog/cyber-safeguards-cryptanalysis>

## Além do vídeo

- Cowork usage tags agora em beta em nuvens de terceiros, para administradores do Claude Desktop.
- Administradores do Claude Code podem travar o nível de esforço para toda a organização, pelas configurações gerenciadas.
- Retenção de dados personalizada passou a cobrir a maioria das execuções de tarefas agendadas do Cowork.
- Planos Enterprise ganharam uma página única de Plugins, com os plugins próprios listados primeiro.
- Claude Tag passou a suportar acesso somente leitura ao GitHub para planos Team e Enterprise.
- O conector antigo do QuickBooks para de funcionar em janeiro de 2027; a troca é pelo novo plugin Intuit QuickBooks.
- O novo visual do Claude Code para VS Code já está ativo por padrão em novas instalações.
- Hooks de inferência passaram a poder verificar arquivos enviados, em beta, para bloquear uploads cobertos antes do armazenamento.
