# OpenCode: dez modelos gratuitos para programar sem cartão

_2026-12-06 · tutorial_

Esta apostila ensina a programar com IA no terminal usando o OpenCode e seus modelos gratuitos, sem cadastrar cartão. Você vai abrir o agente dentro da pasta de um projeto, escolher um modelo gratuito, trocar entre os agentes build e plan com a tecla Tab, pedir uma alteração em um arquivo e chamar o subagente de busca com @general. No fim, você confere a mudança no editor e garante que a conversa e o arquivo mostram o mesmo trecho.

## O que você terá no fim

Ao terminar esta apostila, você abre o OpenCode dentro da pasta de um projeto, escolhe um modelo de IA gratuito do catálogo do OpenCode, troca de agente com a tecla Tab, pede uma alteração em um arquivo e confere o resultado no editor. Tudo acontece no terminal.

Você não precisa de conta nem de cartão para seguir o caminho. Os modelos gratuitos estão no catálogo oficial e a lista muda com o tempo. Por isso, o que vale é saber escolher um modelo, e não decorar um nome.

## Como isso funciona

![A sessão reúne o diretório, o modelo que escreve o código e o agente.](figuras/02-como-isso-funciona.png)

_A sessão reúne o diretório, o modelo que escreve o código e o agente._

O OpenCode é um agente de código que roda no terminal. O agente lê os arquivos da pasta em que foi aberto e propõe alterações no código a partir do que você pede em linguagem natural. Ele não enxerga o disco inteiro: a sessão nasce ligada ao diretório onde você rodou o comando.

Há duas escolhas diferentes. O modelo é quem escreve o código. O agente define o que pode ser feito. Modelos diferentes erram de formas diferentes, então trocar de modelo pode resolver um erro de raciocínio sem mexer no projeto. Já trocar de agente muda a permissão. Os dois agentes embutidos são o build, com acesso completo para desenvolvimento, e o plan, somente de leitura: ele nega edição de arquivo por padrão e pede permissão antes de rodar comando bash. O plan serve para explorar código que você não conhece, porque evita alteração acidental.

Existe também um subagente, o general, para buscas complexas e tarefas em várias etapas. Você o chama com @general na mensagem. Isso separa localizar de alterar: primeiro você encontra os trechos, depois pede a mudança.

## Antes de começar

Você precisa de três coisas: um terminal, um projeto Git aberto e o OpenCode instalado. Os passos seguintes partem desse ambiente pronto. A instalação abaixo é só para quem ainda não tem o OpenCode.

Pelo npm, o comando a seguir instala o pacote globalmente, e o comando opencode fica disponível em qualquer pasta. Depois da instalação, siga para o primeiro passo com o terminal aberto na pasta do seu projeto.

```
npm i -g @opencode/cli@latest
```

Fonte: <https://github.com/anomalyco/opencode>

## Passo a passo

![Os passos para abrir o OpenCode, escolher um modelo e pedir uma alteração.](figuras/04-passo-a-passo.png)

_Os passos para abrir o OpenCode, escolher um modelo e pedir uma alteração._

1. Abra o agente no projeto: entre na pasta do projeto no terminal e rode o comando opencode. Resultado esperado: a interface do OpenCode abre no terminal, dentro do diretório do projeto.
2. Escolha um modelo gratuito: na sessão aberta, digite /models para ver a lista e escolha um dos modelos gratuitos. Resultado esperado: o nome do modelo escolhido aparece na interface como modelo ativo da sessão.
3. Troque de agente com Tab: pressione a tecla Tab para alternar entre build e plan. Resultado esperado: o rótulo do agente ativo muda na interface, indicando o modo de leitura ou de edição.
4. Peça a alteração do arquivo: descreva a tarefa em linguagem natural, citando o arquivo e o comportamento esperado, e envie a mensagem. Resultado esperado: o agente responde com a alteração proposta e o trecho de código afetado na conversa.
5. Chame o subagente de busca: em tarefa espalhada por muitos arquivos, mencione @general na mensagem. Resultado esperado: o subagente responde na conversa com os arquivos e trechos que encontrou.
6. Confira no editor: compare o trecho mostrado pelo agente com o arquivo aberto no editor. Resultado esperado: o trecho alterado aparece igual na conversa e no arquivo.

Fonte: <https://github.com/anomalyco/opencode>

## Comando do passo 1: abrir o agente

Entre na pasta do projeto e rode o comando. Ele sobe a interface do agente dentro desse diretório, não na sua pasta pessoal. Isso importa porque o agente lê os arquivos abertos ali e ignora o resto do disco. Se a interface abrir na pasta errada, feche a sessão e rode o comando de novo dentro do diretório do projeto.

```
opencode
```

Fonte: <https://opencode.ai/docs/cli/>

## Comando do passo 2: listar os modelos

Dentro da sessão aberta, digite o comando abaixo para ver a lista ativa de modelos. A lista muda com o tempo, então o nome que aparece na sua tela é o que vale. Os modelos gratuitos são oferecidos sem pedir conta nem cartão. Exemplos documentados no catálogo: Big Pickle e GPT-5 Nano.

Escolher um modelo define quem escreve o código naquela sessão. A escolha vale para a sessão inteira. Se a lista não aparecer, volte ao passo 1 e confirme o diretório do projeto.

```
/models
```

Fonte: <https://opencode.ai/docs/console/models/>

## Comando do passo 5: chamar o subagente de busca

Use a menção na mensagem, não no terminal. Ela pede ao subagente que faça a varredura em várias etapas dos arquivos do projeto. Use o termo de busca em uma ou duas palavras, citando o que procura. O subagente responde na própria conversa, e depois você pede a alteração no passo 4, com o arquivo já identificado.

```
@general
```

Fonte: <https://github.com/anomalyco/opencode>

## Exemplo completo

Imagine que você herdou um projeto e precisa mudar um texto de mensagem em um dos arquivos. Você entra na pasta do projeto e roda opencode. Antes de mexer, troca para o agente plan com Tab e pede a leitura do arquivo, para entender onde o texto aparece e o que ele controla.

Depois volta ao build com Tab, pede a alteração citando o nome do arquivo e o texto que deve mudar, e envia a mensagem. Se o texto estiver espalhado por vários arquivos e a busca não achar, você chama @general com um termo curto. Ao final, abre o arquivo no editor e confere se o trecho alterado é o mesmo que o agente mostrou na conversa.

## Teste de pronto

- [ ] A interface do OpenCode abre dentro da pasta do projeto.
- [ ] O nome do modelo escolhido aparece como modelo ativo da sessão.
- [ ] O rótulo do agente muda na interface quando você pressiona Tab.
- [ ] A resposta do agente traz a alteração proposta e o trecho de código afetado.
- [ ] O subagente, chamado com @general, responde na conversa com os arquivos e trechos que encontrou.
- [ ] O trecho alterado aparece igual na conversa e no arquivo aberto no editor.
- [ ] Ao rodar o projeto no seu terminal, fora do agente, a mudança funciona.

## Erros comuns e cuidados

- Pasta errada: se a interface abrir no diretório errado, feche a sessão e rode o comando de novo dentro do diretório do projeto.
- Lista de modelos vazia: se nenhum modelo aparecer, feche a sessão e abra o agente de novo no diretório do projeto.
- Modelo gratuito com limite: os modelos gratuitos têm limite diário de requisições e disponibilidade por tempo limitado. Quando a cota acaba, espere a renovação ou troque de modelo. Planos e cotas estão em https://opencode.ai/docs/console/go/.
- Edição negada: no modo plan, a edição de arquivo é negada por padrão. Antes de pedir uma alteração, volte ao build com Tab e confirme o rótulo na interface.
- Tab sem resposta: se a tecla não trocar o agente, confira o foco da janela e pressione Tab de novo.
- Resposta genérica: se a resposta vier vaga, reenvie a mensagem citando o nome do arquivo e o comportamento esperado. Pedido vago gera alteração vaga, e revisar isso custa mais que escrever bem.
- Busca vazia: se a varredura voltar sem resultado, reescreva o termo em uma palavra só e envie outra vez.
- Conversa e arquivo diferentes: se os dois mostrarem coisas distintas, peça de novo a alteração citando o trecho exato na mensagem. Não aceite a mudança pela metade.
- Versões antigas: remova versões anteriores a 0.1.x antes de instalar o OpenCode.
- Conversa não basta: a alteração só vale quando aparece no arquivo do projeto e o projeto roda no seu terminal.

## Glossário

- Terminal: janela de texto onde você digita comandos para o computador.
- Projeto Git: pasta de código controlada pelo Git, sistema que registra as mudanças feitas nos arquivos.
- Diretório: pasta do computador. O agente lê os arquivos que estão dentro do diretório em que foi aberto.
- Agente de código: programa que lê o projeto e propõe alterações a partir de um pedido seu.
- Modelo: a IA que escreve o código dentro de uma sessão.
- Sessão: conversa aberta com o agente, que mantém o contexto e o modelo escolhido.
- Subagente: agente auxiliar, chamado para buscas complexas e tarefas em várias etapas.
- Diff: diferença entre o texto antigo e o texto novo de um arquivo.
- Bash: linguagem de comandos do terminal. No modo plan, o agente pede permissão antes de rodar esse tipo de comando.
- Tab: tecla que alterna entre os agentes build e plan.

## Plano de 7 dias

- Dia 1: instale o OpenCode, se ainda não tiver, e confira que o terminal abre na pasta do projeto.
- Dia 2: abra o agente no projeto com o comando opencode.
- Dia 3: escolha um modelo gratuito com /models e confirme o nome na interface.
- Dia 4: troque entre build e plan com Tab e observe o rótulo do agente.
- Dia 5: peça uma alteração pequena em um arquivo, citando o nome do arquivo.
- Dia 6: chame @general para uma busca em vários arquivos.
- Dia 7: confira a alteração no editor e rode o projeto no seu terminal.

## Para onde ir depois

- Leia a documentação de agentes em https://opencode.ai/docs/agents para entender as permissões de cada agente.
- Leia a documentação da CLI em https://opencode.ai/docs/cli/ e use o comando opencode em outros projetos.
- Compare o mesmo pedido em dois modelos gratuitos da lista e observe onde cada um acerta e erra.
- Repita a sequência inteira em um projeto seu, sem olhar a apostila, e anote em que passo você travou.
- Consulte a documentação completa de configuração em https://opencode.ai/docs.

Fonte: <https://opencode.ai/docs>

## Além do vídeo

- Outras formas de instalar o OpenCode: script de instalação, Homebrew, Arch Linux, mise e Nix, todas descritas no repositório oficial.
- Aplicativo de desktop em versão beta para macOS, Windows e Linux, disponível em opencode.ai/download.
- O script de instalação coloca o OpenCode no diretório $HOME/.opencode/bin.
- Documentação completa de configuração do OpenCode, em opencode.ai/docs.
- Comunidade do OpenCode: servidor no Discord e perfil no X.com.
- README do projeto traduzido em vários idiomas, incluindo português do Brasil.
- Regra para projetos de terceiros que usam o nome opencode no título: devem avisar no README que não são feitos pela equipe do OpenCode.
- Guia de contribuição para quem quer enviar código ao projeto.
