# Sua IA mente que o código está pronto? Criei uma skill grátis que resolve isso

_2026-11-30 · tutorial_

O Trident é uma skill gratuita e open-source para CLIs de agentes de codificação que força revisão cruzada entre provedores diferentes: você escreve o plano, outro provedor o audita com evidência, um builder implementa e uma sessão limpa de outro provedor inspeciona o diff final. Ela roda nos logins que você já tem, sem chave de API, e registra quem fez cada etapa. Esta apostila ensina a instalar, rodar o primeiro ciclo, conferir o log e evitar os erros mais comuns. Ao final você terá um fluxo repetível para endurecer planos antes de escrever código.

## O que você terá no fim

Ao terminar esta apostila você saberá instalar o Trident em pelo menos um CLI de agente de codificação, rodar um ciclo completo de plano, revisão, construção e inspeção, e ler o log auditável que prova que a revisão cruzada aconteceu.

O resultado prático é um plano aprovado e travado no hash SHA-256 do arquivo, um diff inspecionado por um provedor diferente do que construiu, e uma trilha registrando quem planejou, revisou, construiu e inspecionou.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Como o Trident funciona

![Fluxo: o host planeja, outro provedor revisa, o host arbitra e o builder implementa.](figuras/02-como-o-trident-funciona.png)

_Fluxo: o host planeja, outro provedor revisa, o host arbitra e o builder implementa._

O Trident é uma skill para CLIs de agentes de codificação. Você escreve um plano com o agente que já está usando. Um provedor diferente revisa esse plano e precisa respaldar cada achado com evidência real do repositório. Um builder que você escolhe implementa o plano. Por fim, uma sessão limpa de outro provedor inspeciona o diff final antes da aceitação.

O fluxo completo é: o host mapeia código e contexto, decide as questões materiais, escreve o plano com verificações de aceite, outro provedor revisa, o host arbitra e atualiza, a revisão é aprovada, o builder implementa, o host roda os checks de prova, outro provedor inspeciona o código final e o diff com os achados restantes é apresentado.

Cada execução registra quem planejou, revisou, construiu e inspecionou, qual modelo foi pedido e qual realmente respondeu, além da evidência por trás de cada achado. Isso torna o processo rastreável e reproduzível.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Por que a revisão precisa vir de outro provedor

Cada família de modelo tem seus próprios pontos cegos. Uma revisão só conta quando o revisor não poderia ter escrito o plano original, por isso o revisor sempre vem de outro provedor.

Um mesmo modelo não enxerga seus próprios erros. Ao forçar a troca de provedor em cada papel, o Trident impede que o agente aprove o próprio plano cheio de ponto cego e que o construtor aprove o próprio diff.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Origem do projeto

O Trident foi adaptado do projeto claudex-loop, sob licença MIT, que roda o mesmo loop de plano, revisão, construção e inspeção com dois provedores: Claude e Codex. O Trident mantém esse loop e adiciona um registro de provedores com um limite de permissões por CLI, permitindo que Kimi Code, DeepSeek Harness, qwen-code, OpenCode, Qoder e Antigravity também planejem, revisem, construam ou inspecionem.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Antes de começar

Garanta que você tem Node.js e Python 3.10 ou superior instalados. Tenha pelo menos dois CLIs autenticados na máquina, como Claude Code e Codex. O Trident nunca chama API hospedada: cada etapa roda direto nas contas que você já tem logadas, sem gastar chave de API.

Você também precisa de um repositório git para testar. O Trident exige um projeto real para mapear contexto e rodar os checks de aceite. Como o construtor edita arquivos, use um repositório que você possa resetar e mantenha credenciais de produção fora do ambiente.

- Node.js instalado
- Python 3.10 ou superior instalado
- Pelo menos dois CLIs autenticados, por exemplo Claude Code e Codex
- Um repositório git de teste que possa ser resetado

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Passo a passo

1. Instale a skill globalmente com a rota do seu CLI. Resultado esperado: skill listada nos diretórios globais dos agentes detectados.
2. Entre na pasta do repositório git, abra o Claude Code e digite o comando de início. Resultado esperado: plano completo com verificações de aceite gerado antes de qualquer código.
3. Confirme quem assume cada papel, revisor, construtor e inspetor, ou aceite o padrão. Resultado esperado: papéis definidos para cada função.
4. Deixe o revisor, outro provedor, auditar o plano em modo somente leitura, com evidência para cada apontamento. Resultado esperado: veredito estruturado com achados, cobertura e limitações, além do hash SHA-256 do plano.
5. Com o plano aprovado, deixe o construtor implementar e uma sessão limpa de outro provedor inspecionar o diff. Resultado esperado: diff completo inspecionado com achados restantes listados.
6. Abra o arquivo PLAN-REVIEW-LOG.md na pasta do projeto. Resultado esperado: trilha completa com cada etapa e o modelo que respondeu.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Comando: instalar a skill globalmente

A rota mais rápida é a CLI skills, que detecta os agentes instalados e coloca a skill no diretório global de cada um. Isso importa porque o Trident precisa estar disponível em todos os CLIs que você usa, não só em um, para que a revisão cruzada funcione entre provedores diferentes.

```
npx skills add RogerioTrani/trident-loop -g
```

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Comando: instalar no Claude Code via marketplace

Se preferir, adicione direto pelo marketplace de plugins do Claude Code. O Trident também pode ser instalado por essa rota.

```
/plugin marketplace add RogerioTrani/trident-loop
/plugin install trident-loop@trident-loop
```

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Comando: instalar no Codex

Clone o repositório e copie a skill com o instalador Python. A cópia vai para o diretório de skills do Codex.

```
git clone https://github.com/RogerioTrani/trident-loop.git
python trident-loop/install.py --host codex
```

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Comando: instalar no qwen-code

Carregue o repositório como extensão, já que o qwen-code herda suporte a gemini-extension.json do Gemini CLI, ou copie o diretório da skill você mesmo.

```
python install.py --host qwen --dir ~/.qwen/skills
```

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Comando: instalar no OpenCode

Instale a skill em um diretório que o OpenCode pesquise, como .opencode/skills, ~/.config/opencode/skills ou os diretórios compatíveis com Claude e agentes.

```
python install.py --host opencode
```

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Comando: instalar no Qoder e Antigravity

Copie a skill com o instalador, escolhendo o host correspondente ao CLI que você usa.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Comando: instalar em qualquer host manualmente

Para qualquer host suportado, use o instalador manual. Os diretórios padrão de claude e codex são verificados; os de kimi, qwen, opencode, qoder e antigravity são palpites, então para esses prefira a rota de plugin ou extensão, ou passe --dir.

```
python install.py --host claude|codex|kimi|qwen|opencode|qoder|antigravity [--dir PATH] [--link]
```

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Comando: iniciar o Trident no repositório

Entre na pasta do repositório git, abra o Claude Code e digite o comando de início. O agente principal começa mapeando o código do projeto e escreve o plano completo com verificações de aceite. Isso importa porque o Trident precisa do contexto real do repositório para montar um plano que outro provedor consiga auditar com evidência.

Se você já tiver um plano pronto em arquivo, use o argumento de revisão e o Trident pula direto para a revisão. Ao rodar, confira o plano completo gerado com as verificações de aceite listadas antes de qualquer código ser escrito.

```
trident this feature
```

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Confirmando os papéis

O Trident para e pergunta quem assume cada papel antes de avançar. A regra criada é simples: revisão só conta quando vem de outro provedor. Isso importa porque um mesmo modelo não enxerga seus próprios pontos cegos, então o Trident força a troca de provedor em cada papel.

Você pode aceitar o padrão da fila ou escolher outro CLI em cada rodada, inclusive trocando o revisor entre rodadas. Ao confirmar, confira os papéis definidos para cada função, com a opção de manter o padrão ou trocar cada um. A escolha de provedor diferente é o coração do Trident.

- Revisor: provedor diferente do host que audita o plano
- Construtor: provedor que implementa o plano, por padrão o host
- Inspetor: provedor diferente do construtor que inspeciona o diff final

Fonte: <https://github.com/RogerioTrani/trident-loop>

## O revisor audita o plano

O revisor entra em modo somente leitura para auditar o plano antes de qualquer código ser escrito. Cada falha apontada precisa vir respaldada por evidência real do repositório. O Trident trata a revisão como prova, e o agente principal arbitra os apontamentos e atualiza o plano até conquistar a aprovação final.

A aprovação fica travada no hash SHA-256 do arquivo, então qualquer edição posterior ao plano anula a aprovação. Ao concluir, confira o veredito estruturado com achados, cobertura e limitações, além do hash do plano aprovado. Cada apontamento precisa de evidência real do repositório, e o veredito estruturado evita opinião solta.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Construção e inspeção do diff

![O builder implementa e roda os checks; outro provedor inspeciona o diff antes do aceite.](figuras/17-construcao-e-inspecao-do-diff.png)

_O builder implementa e roda os checks; outro provedor inspeciona o diff antes do aceite._

Com o plano aprovado, o construtor implementa as alterações e roda os checks de aceite. Em seguida, uma sessão limpa de outro provedor entra em modo somente leitura para inspecionar o diff inteiro antes da aceitação. O Trident separa quem escreve de quem inspeciona, evitando que o construtor aprove o próprio diff.

Como o construtor edita arquivos, rode sempre em um repositório que você possa resetar. Ao final, confira o diff completo inspecionado com os achados restantes listados antes da aceitação. Se a inspeção falhar, revise os achados antes de aceitar o código. A sessão limpa não tem acesso ao histórico do construtor.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## O log auditável

No log gerado na pasta do projeto fica a trilha completa da execução. Fica registrado qual modelo foi pedido e qual realmente respondeu em cada papel, além de todas as decisões tomadas. O Trident mantém auditoria de cada etapa, tornando o processo rastreável e reproduzível.

Hoje o Trident já funciona com oito CLIs: Claude Code, Codex, Kimi, DeepSeek, Qwen, OpenCode, Qoder e Antigravity. Ao abrir o log, confira a trilha completa com cada etapa, o modelo solicitado e o modelo que respondeu. O log é a prova de que a revisão cruzada aconteceu.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Provedores suportados

A tabela abaixo resume os oito provedores, o CLI correspondente, os papéis que podem assumir, o limite de permissões e o status de teste real.

- Claude (claude): host, review, inspect e build; boundary safe mode Read/Glob/Grep; live-tested no upstream baseline.
- Codex (codex): host, review, inspect e build; boundary read-only ou workspace-write sandbox; live-tested no upstream baseline.
- Kimi (kimi): host, review, inspect e build; boundary agent-file allowlist mais audited stream e path scope; CLI verificado, review não live-tested.
- DeepSeek (dsh): host best-effort, review, inspect e build; boundary DSH_PERMISSION_MODE=read-only; não live-tested. Sem diretório de skill nativo.
- Qwen (qwen): host, review, inspect e build; boundary --safe-mode mais --exclude-tools e audited stream; não live-tested.
- OpenCode (opencode): host, review, inspect e build; boundary plan agent mais audited stream; runs recusados pela auditoria de tool calls, nenhuma review completou.
- Qoder (qoder): host, review, inspect e build; boundary read-only tool list mais audited stream; um review e resume live no Windows.
- Antigravity (antigravity): host, review, inspect e build; boundary plan mode mais sandbox e audited stream; um review e resume live no Windows.
- OpenCode paste-only (opencode-paste): apenas review e inspect; prompt-only com cwd vazio e resposta JSON; um review live no Windows.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Argumentos de uso

O Trident aceita argumentos para ajustar o fluxo. Os padrões cobrem o caso comum, e extensões do usuário são honradas e registradas.

- mode: full (padrão) ou review, que começa de um plano existente.
- plan e log: caminhos do plano e do log, padrão PLAN.md e PLAN-REVIEW-LOG.md.
- builder: provedor que implementa, padrão o host.
- reviewer: provedor que revisa, padrão o primeiro da pipeline; pode trocar entre rodadas.
- providers ou PROVIDER_ORDER: pipeline para resolver papéis padrão, padrão claude,codex,kimi,deepseek,qwen,opencode,qoder,antigravity.
- rounds ou MAX_ROUNDS: orçamento de rodadas, padrão 5.
- inspect: on (padrão) ou off, opt-out explícito e logado da inspeção final.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Diálogo de papéis

O host para e pergunta em cada decisão de papel: o primeiro revisor, uma troca de revisor entre rodadas, o construtor e o inspetor. Recomenda o padrão da pipeline a menos que você já tenha dado uma instrução permanente, como revisões fiscais para o qwen.

Você pode desviar a qualquer momento, e o log registra cada desvio com seu motivo. Um desvio nunca vira o novo padrão sozinho. Trocar o revisor inicia uma sessão nova que carrega todos os achados anteriores e como foram tratados, e a contagem de rodadas continua. A aprovação final é o veredito do último revisor sobre o plano final, ligado ao hash desse plano.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## O que uma aprovação significa

O runner aceita uma revisão apenas quando o turno do CLI completou e a saída parseia como review estruturado, com veredito, achados respaldados por evidência, cobertura e limitações. Arquivo vazio ou evento de início de sessão não contam.

A aprovação armazena o SHA-256 do plano, então qualquer edição posterior anula a aprovação. Veredito BLOCKED, processo falho ou orçamento de rodadas esgotado são reportados e nunca viram aprovação. Um review com zero achados é válido, mas não prova que o plano está correto.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Segurança e build mode

Review e inspeção são somente leitura. Em build mode o builder pode editar arquivos e rodar comandos sem pedir a cada ação, dentro do limite que cada CLI oferece. Codex roda com approval_policy never, Qwen com --approval-mode yolo e OpenCode com --auto. O Trident não adiciona isolamento próprio além do limite de cada CLI.

Por isso, construa em um repositório que você possa resetar e mantenha credenciais de produção fora do ambiente. Detalhes do modelo de confiança e de como reportar vulnerabilidade estão em SECURITY.md no repositório.

- Build mode edita arquivos e roda comandos sem confirmação a cada passo.
- Qwen não tem sandbox de filesystem.
- Build apenas em repositório que pode ser resetado.
- Sem credenciais de produção no ambiente durante o build.
- Leia references/runtime.md antes de delegar trabalho a um provedor.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Exemplo completo

Imagine que você está no Claude Code e pede trident this feature para adicionar validação de e-mail em um formulário. O Trident mapeia o repositório e escreve o plano com checks de aceite. O Codex, primeiro provedor diferente na pipeline, revisa em modo somente leitura e aponta, por exemplo, que falta tratar e-mail com sinal de mais ou domínio internacional, com evidência do código. O Claude arbitra, atualiza o plano e obtém aprovação travada no hash. Depois implementa e o Codex, ou outro provedor que não seja o construtor, inspeciona o diff final. O log registra tudo.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Teste de pronto

- [ ] A skill aparece listada nos diretórios globais dos agentes detectados após a instalação.
- [ ] O plano gerado contém verificações de aceite antes de qualquer código.
- [ ] O veredito do revisor é estruturado, com achados respaldados por evidência do repositório.
- [ ] O log PLAN-REVIEW-LOG.md registra quem planejou, revisou, construiu e inspecionou, e qual modelo foi pedido versus o que respondeu.
- [ ] Qualquer edição posterior ao plano anula a aprovação, por causa do hash SHA-256.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Erros comuns e cuidados

Estes são os pontos em que vale ter cuidado antes de confiar no resultado.

- Rodar o builder em repositório que não pode ser resetado: o construtor edita arquivos e roda comandos sem pedir a cada ação.
- Qwen não tem sandbox de filesystem: use apenas em repositório descartável e sem credenciais de produção.
- OpenCode sob o agente plan teve runs recusados pela auditoria, por chamadas de bash e leitura de arquivos; nenhuma review completou nesse caminho. Use o perfil paste-only se quiser OpenCode.
- DeepSeek Harness não tem diretório de skill nativo: para hospedar o loop, aponte um AGENTS.md para a skill; caso contrário use DeepSeek só como revisor, builder ou inspetor.
- Aprovação com zero achados é válida, mas não prova que o plano está correto.
- Veredito BLOCKED, processo falho ou orçamento de rodadas esgotado nunca viram aprovação.
- Provedor desconhecido falha antes de qualquer coisa ser lançada: confira o nome na lista suportada.
- Link oficial do projeto: github.com/RogerioTrani/trident-loop.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Glossário

- Skill: pacote de instruções e scripts que um agente de codificação carrega para ganhar uma capacidade nova.
- Host: o CLI em que você conversa e que orquestra o loop.
- Revisor: provedor diferente do host que audita o plano em modo somente leitura.
- Construtor: provedor que implementa o plano, podendo editar arquivos.
- Inspetor: provedor diferente do construtor que inspeciona o diff final.
- Hash SHA-256 do plano: impressão digital do arquivo de plano; qualquer edição posterior anula a aprovação.
- Veredito BLOCKED: resposta do revisor indicando que o plano não pode seguir.
- Boundary: conjunto de permissões e sandbox que cada CLI oferece.
- Pipeline: ordem padrão claude, codex, kimi, deepseek, qwen, opencode, qoder, antigravity usada para resolver papéis padrão.
- Checks de aceite: verificações que provam que o plano foi implementado corretamente.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Plano de 7 dias

- Dia 1: instalar a skill e confirmar que aparece nos diretórios globais.
- Dia 2: rodar trident this feature em um repositório pequeno e ler o plano gerado.
- Dia 3: observar o diálogo de papéis e aceitar o padrão.
- Dia 4: acompanhar a revisão cruzada e o veredito estruturado.
- Dia 5: acompanhar a construção e a inspeção do diff.
- Dia 6: abrir o PLAN-REVIEW-LOG.md e conferir a trilha.
- Dia 7: repetir em outro repositório e testar troca de revisor.

Fonte: <https://github.com/RogerioTrani/trident-loop>

## Além do vídeo

- Instalação via CLI skills com opções de versão, seleção de agentes, cópia em vez de symlink, atualização e remoção.
- Desligamento da telemetria anônima da CLI skills com DISABLE_TELEMETRY=1.
- Instalação no Kimi Code pela interface de plugins a partir de URL do GitHub.
- Instalação do DeepSeek Harness via AGENTS.md para hospedar o loop.
- Argumentos de uso detalhados, como mode, plan, log, builder, reviewer, providers, rounds e inspect.
- Diálogo de papéis e registro de desvios com motivo.
- Significado de uma aprovação, incluindo hash SHA-256, veredito BLOCKED e review com zero achados.
- Tabela completa de provedores com boundaries e status de teste real.
- Segurança do build mode, incluindo comandos por CLI e modelo de confiança.
- Diferença em relação ao claudex-loop e histórico do projeto.
- Perguntas frequentes sobre quantos CLIs são necessários, uso de chaves de API e planos já escritos.
- Testes automatizados do runner com CLIs falsos e CI em Windows, macOS e Linux.
