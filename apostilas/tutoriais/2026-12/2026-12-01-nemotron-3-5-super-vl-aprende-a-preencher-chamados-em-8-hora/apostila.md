# Nemotron 3.5 Super VL: aprende a preencher chamados em 8 horas

_2026-12-01 · tutorial_

Este tutorial mostra como customizar o Nemotron 3.5 Super VL para resolver chamados de suporte em navegador usando NeMo Gym e NeMo RL, gastando cerca de US$ 150 em oito horas em uma instância de 8x H100 no Brev. Você vai montar o ambiente, medir o baseline, treinar um adapter LoRA por 100 passos com GRPO e comparar o resultado em tarefas reservadas. O ganho medido é de 50% para 85% de sucesso em 20 tarefas, com 7 tarefas recuperadas e nenhuma regressão. Ao final, saberá reproduzir o fluxo, inspecionar rollouts e adaptar o método a outro aplicativo.

## O que você terá no fim

Ao terminar este tutorial, você terá um modelo customizado que conclui um fluxo de suporte em navegador: encontra o cliente certo, preenche o formulário com os dados corretos e envia o chamado no lugar certo.

O ponto de partida é o Nemotron 3.5 Super VL, modelo multimodal que lê a instrução da tarefa e as observações visuais da tela para gerar a próxima ação. O resultado final é um artefato de modelo customizado, um ambiente e uma configuração de treino reutilizáveis, e uma comparação contra o modelo original.

O ganho medido: a taxa de sucesso passa de 50% para 85% em 20 tarefas reservadas, com 7 tarefas que o original falhava passando a ser resolvidas e nenhuma regressão.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Como isso funciona

![O ciclo se repete: o modelo age, o verificador dá nota e o treinador ajusta o LoRA.](figuras/02-como-isso-funciona.png)

_O ciclo se repete: o modelo age, o verificador dá nota e o treinador ajusta o LoRA._

O ciclo de aprendizado tem quatro passos. O modelo recebe a instrução e a captura de tela do app de suporte. Ele gera uma ação, que é aplicada no navegador. O ambiente registra o estado e envia para um verificador, que dá uma nota. Essa nota e a trajetória vão para o treinador, que ajusta o adapter LoRA. O ciclo se repete.

O navegador é o Chromium, e a tela que o agente enxerga e clica é a mesma que um usuário veria. A cada tentativa, o app é resetado para o estado inicial, o modelo vê a instrução e a primeira captura, e segue agindo até concluir, usar 24 ações ou passar 180 segundos.

A nota não é só acerto ou erro: existem recompensas parciais. O verificador pode premiar ou penalizar aspectos como número de cliques, preferência por rolagem ou clique, e a ordem das ações. Quem define o que é sucesso é o verificador.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Os três componentes

![Três papéis distintos: o modelo, o ambiente e o treinador.](figuras/03-os-tres-componentes.png)

_Três papéis distintos: o modelo, o ambiente e o treinador._

Modelo, ambiente e treinador têm papéis distintos e não se confundem.

- NVIDIA Nemotron 3.5 Super VL: lê a tarefa e as observações visuais e gera a próxima resposta ou ação. É o modelo de 120B parâmetros totais com 12B ativos (120B-A12B) que serve de base.
- NeMo Gym: conecta a tarefa, o harness do agente, o estado da aplicação, as ferramentas e o verificador, para que uma tentativa seja executada e pontuada.
- NeMo RL: coordena a coleta de rollouts e as atualizações do modelo usando as recompensas devolvidas pelo ambiente, com group relative policy optimization (GRPO).
- Tabela 1. Responsabilidades do modelo, do ambiente e do framework de treino.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## O que é customização para agente de uso de computador

Pós-treinamento muda os parâmetros treináveis do modelo para adaptar seu comportamento. Para um agente de uso de computador, isso pode significar selecionar o elemento de interface correto, preencher um formulário com precisão ou se recuperar depois de uma ação que falhou.

Este tutorial usa aprendizado por reforço com recompensas verificáveis. O modelo tenta a tarefa, o ambiente confere o resultado e o sistema de treino usa a recompensa para atualizar o modelo. A pergunta central é decidir em que treinar, definir o que conta como conclusão bem-sucedida e verificar se o treino deixou o agente melhor.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## O caso: Support Desk Lab

O fluxo de exemplo é um pedido de suporte em um app web de teste chamado Support Desk Lab. Dada uma instrução, o agente deve encontrar o registro do cliente correto, obter a informação pedida e enviar o formulário com os valores certos.

Um exemplo de tarefa do fluxo: encontrar o registro do cliente Example Company e criar um pedido de suporte para o problema de cobrança em aberto. Usar o contato listado na conta, definir a prioridade como Normal e confirmar que o pedido foi salvo.

O código do ambiente está no repositório companheiro e os dados das tarefas no conjunto support-workflow-v1. O resultado do tutorial é o artefato de modelo customizado, um ambiente e configuração de treino reutilizáveis, e a comparação contra o original.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Antes de começar

- Conta no Brev com crédito disponível.
- Instância de 8x H100 no Brev, em modo de máquina virtual com Jupyter instalado.
- Armazenamento suficiente para os checkpoints do modelo.
- Cerca de US$ 150 para as cerca de oito horas de treino.
- Acesso ao checkpoint inicial do modelo, infraestrutura de GPU para treino e inferência, e um app de teste que pode ser resetado entre tentativas.
- O navegador Chromium é instalado pelo próprio container do tutorial; não é preciso instalar à mão.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Passo a passo

1. Lance a instância de 8x H100 no Brev, em modo de máquina virtual com Jupyter, com bastante armazenamento. Resultado esperado: a instância 8x H100 abre com o Jupyter instalado.
2. Copie o tutorial para a máquina e descompacte os arquivos. Resultado esperado: os arquivos do tutorial aparecem na pasta da instância.
3. Inicie o container que já traz Chromium e Jupyter junto do ambiente de treino. Resultado esperado: o container sobe com Chromium e Jupyter prontos.
4. Rode o comando de setup da tela para preparar o modelo e a tarefa de navegador. Resultado esperado: o setup termina e o modelo e a tarefa ficam prontos.
5. Abra o notebook que roda os quatro blocos, do baseline à comparação final. Resultado esperado: o notebook abre com as quatro etapas visíveis.
6. Rode a primeira célula, que mede o modelo original e registra o baseline. Resultado esperado: a tela mostra o baseline do modelo original.
7. Rode a célula de treino do notebook; ela executa o ciclo de GRPO com o adapter LoRA. Resultado esperado: a recompensa sobe ao longo das 100 rodadas.
8. Pegue o passo mais cedo com mais tarefas concluídas na validação, como o passo 80. Resultado esperado: a tela aponta o checkpoint de melhor validação.
9. Rode a comparação final no conjunto reservado, com clientes que o modelo não viu. Resultado esperado: o modelo treinado supera o original em todas as tarefas.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Preparar a instância e o container

Os comandos abaixo podem ser copiados e colados exatamente como estão. A navegação no Brev (escolher a instância 8x H100 da sfcompute, modo VM com Jupyter e armazenamento) é feita pela interface web em brev.nvidia.com.

```
# Build and start the tutorial container on the VM
bash scripts/build_brev.sh
bash scripts/start_brev.sh
docker exec -it -w /workspace/tutorial support-workflow-tutorial bash
```

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Preparar o ambiente e medir o baseline

Primeiro se define o identificador da rodada e o auxiliar flow, depois se roda a verificação de ambiente e a avaliação do modelo original na validação.

```
# Define the stage helper and run preflight + environment checks
export RUN_ID="support-$(date -u +%Y%m%dT%H%M%SZ)"
flow() { python full_flow.py --run-id "$RUN_ID" --stage "$1" ...; }
flow prepare
# Run baseline evaluation on the validation split
flow baseline-validation
cat "artifacts/full-flow/$RUN_ID/baseline-validation-summary.json"
```

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Treinar o adapter

Antes do treino completo, um smoke test de 2 atualizações confirma que o pipeline funciona. Depois lança-se o treino de 100 passos. O monitoramento roda em um segundo shell do container.

```
# Verify the pipeline with a 2-update smoke test, then launch the 50-step training run
flow smoke
flow train

# In a second container shell, monitor progress, checkpoints, and saved rollouts
FLOW="artifacts/full-flow/$RUN_ID"
tail -f "$FLOW/orchestrator.log"
jq '.jobs.train' "$FLOW/state.json"
ls "$FLOW/train/logs/exp_001" "$FLOW/train/checkpoints"
find "$FLOW/train/rollouts" -name result.json | head
```

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Comparar no conjunto reservado

Por fim, avaliam-se os dois modelos no conjunto de teste bloqueado e gera-se a tabela de comparação pareada.

```
# Evaluate both the original and customized models on the locked test manifest
flow baseline-test
flow tuned-test

# Generate paired outcomes and the side-by-side comparison table
flow report
cat "artifacts/full-flow/$RUN_ID/report/comparison.csv"
cat "artifacts/full-flow/$RUN_ID/report/paired-results.csv"
```

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Exemplo completo: o que muda na prática

Na tarefa support-050-1, o modelo original encontra o cliente certo e preenche o contato, o problema e o assunto corretos, mas salva o pedido com prioridade Normal em vez de Urgent. O modelo customizado define a prioridade como Urgent antes de salvar, produzindo o pedido esperado (Access follow-up 050 com prioridade Urgent) e passando no verificador.

Outro caso, na validação: na tarefa support-040-1, o baseline encontra a Example 040 Cedar Company, preenche o problema de acesso, o contato e o assunto corretos, conclui em 11 ações, mas deixa o pedido salvo para C040-1 com prioridade Normal em vez da Urgent exigida. Esse rollout é o comportamento que o treino mira.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Os resultados medidos

![Taxa de sucesso no conjunto reservado: 50% do modelo original e 85% do customizado.](figuras/13-os-resultados-medidos.png)

_Taxa de sucesso no conjunto reservado: 50% do modelo original e 85% do customizado._

Os números abaixo vêm da avaliação no conjunto reservado e da validação.

- Taxa de sucesso: de 50% para 85%, ganho de 35 pontos percentuais em 20 tarefas reservadas.
- 7 tarefas que o modelo original falhava passam a ser resolvidas pelo modelo customizado.
- 0 regressões: nenhuma tarefa que o original acertava piora.
- Treino: 100 passos de GRPO, cerca de 400 tentativas, adapter LoRA.
- Baseline na validação: 10 de 20 tarefas concluídas.
- Custo e tempo: cerca de US$ 150 e cerca de oito horas em 8x H100.
- Limite de execução por tentativa: 24 ações ou 180 segundos, o que vier primeiro.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Teste de pronto

- [ ] O chamado correto é preenchido e enviado no app: cliente certo, contato certo, problema certo, prioridade certa, assunto certo.
- [ ] O verificador retorna sucesso para a tarefa.
- [ ] No teste, deixe o agente operar o app e confira o envio na tela.
- [ ] Se travar, o teste corta em 24 ações ou 180 segundos; esse limite evita gastar crédito à toa.
- [ ] Compare as métricas agregadas e os rollouts individuais entre modelo original e customizado.

Fonte: <https://github.com/NVIDIA-NeMo/Gym>

## Erros comuns e cuidados

- Não há start-stop na instância: ao desligar, tudo é apagado. Salve os checkpoints antes de desligar.
- Um aumento na curva de recompensa pode esconder exploração de um verificador incompleto ou de um subconjunto de tarefas fáceis. Monitore também ações inválidas, contagem de ações, timeouts e conversas truncadas.
- Mapeamento de coordenadas incorreto pode parecer falha do modelo. Se o harness redimensiona imagens, as coordenadas das ações precisam mapear de volta para o navegador corretamente.
- Um verificador incompleto, descrição de ferramenta pobre, limite de ações curto demais ou verificador errado podem impedir o modelo de receber feedback útil.
- Reestabeleça o baseline sempre que mudar o ambiente ou o harness.
- A escolha do checkpoint usa o número de tarefas concluídas na validação, não a loss, como critério.
- Mantenha o conjunto de teste bloqueado até a comparação final; não o use para decisões de desenvolvimento.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Glossário

- Adapter LoRA: ajuste leve aplicado sobre o modelo base, treinado em vez dos pesos completos.
- Baseline: desempenho do modelo original antes do treino, usado como régua de comparação.
- Chromium: navegador usado como a tela que o agente enxerga e clica.
- Computer use: capacidade do modelo de interagir diretamente com o computador, clicando, lendo arquivos e manipulando aplicativos.
- GRPO (group relative policy optimization): método de RL que amostra várias tentativas para uma tarefa e usa suas recompensas relativas para guiar a atualização.
- Held-out: conjunto de tarefas reservadas, não vistas no treino, usado na comparação final.
- NeMo Gym: biblioteca que conecta tarefa, harness do agente, estado da aplicação, ferramentas e verificador.
- NeMo RL: framework que coordena a coleta de rollouts e as atualizações do modelo a partir das recompensas.
- Nemotron 3.5 Super VL: modelo multimodal que lê instruções de tarefa e observações visuais para gerar ações.
- Pós-treinamento: ajuste dos parâmetros treináveis do modelo para adaptar seu comportamento.
- Recompensa verificável: nota dada pelo ambiente com base no resultado verificável da tentativa.
- Rollout: sequência de ações e observações de uma tentativa completa.
- Split: divisão das tarefas em treino, validação e teste.
- Verificador: componente que confere o resultado da tentativa e atribui a nota.

Fonte: <https://developer.nvidia.com/blog/post-train-nvidia-nemotron-3-5-super-vl-for-specialized-computer-use-agents/>

## Plano de 7 dias

- Dia 1: lançar a instância H100 no Brev e copiar o tutorial.
- Dia 2: iniciar o container e rodar o setup do modelo e da tarefa de navegador.
- Dia 3: abrir o notebook e medir o baseline do modelo original.
- Dia 4: rodar o smoke test e iniciar o treino de 100 passos.
- Dia 5: monitorar o treino e escolher o melhor checkpoint.
- Dia 6: comparar no conjunto reservado e gerar a tabela de comparação.
- Dia 7: testar o envio do chamado e revisar cuidados e limites.

## Para onde ir depois

- Reproduzir o tutorial pelo repositório companheiro, estabelecendo o baseline, inspecionando rollouts, treinando e comparando no conjunto reservado.
- Tentar o caminho de aprendizado Agent Customization para uma experiência prática.
- Explorar o repositório NeMo Gym para os componentes de ambiente e o repositório NeMo RL para ferramentas e receitas de treino.
- Adaptar o mesmo processo (baseline, treino, avaliação) a outro fluxo com instrução clara, estado inicial repetível e resultado verificável, como agendamento ou atualização de registro.
- Ler o relatório técnico do Nemotron 3.5 Super VL e os recursos de parceiros como Prime Intellect.

Fonte: <https://github.com/NVIDIA-NeMo/Nemotron/tree/main/use-case-examples/Nemotron-3.5-Super-VL>

## Além do vídeo

- O NeMo Gym é usado em produção por NVIDIA (avaliação e rollouts do Nemotron), Siemens EDA (score de verificação de 55% para 95%, 66% menos turnos do agente) e Salesforce (Koa, 3x menos erros).
- O NeMo Gym oferece centenas de benchmarks, dezenas de harnesses de agente (Claude Code, Codex, Hermes, OpenClaw), avaliação com intervalos de confiança, captura de token IDs para RL, alta concorrência e isolamento por sandbox (Docker, Daytona, OpenSandbox, OpenShell).
- O NeMo Gym combina ambientes de outras bibliotecas: Aviary, Harbor, OpenEnv, Reasoning Gym e Verifiers.
- O NeMo Gym integra frameworks de treino: Miles, NeMo RL, Unsloth e VeRL.
- O NeMo Gym tem quickstart independente (exemplo mcqa) com instalação via uv e avaliação com gym eval run.
- O NeMo RL suporta Nemotron 3.5 Super VL (120B-A12B) com DAPO em texto, GRPO com imagem e treino agêntico com NeMo Gym, no backend Automodel com geração vLLM.
- O NeMo RL suporta também SFT, DPO, PPO, MOPD, LoRA e outros modelos (Qwen3.5, GLM-4.7-Flash, DeepSeek, MiniMax, Gemma 4, entre outros), com versões para amd64 e arm64.
- A divisão das tarefas em treino, validação e teste deve agrupar registros de clientes ou variantes relacionadas, para que quase-duplicatas não apareçam dos dois lados.
- Durante o treino, monitore ações inválidas, contagem de ações, timeouts e conversas truncadas; um aumento de recompensa pode vir de exploração de verificador incompleto.
- Se o desempenho for ruim, inspecione algumas tentativas antes de aumentar o orçamento de treino: mapeamento de coordenadas quebrado, descrição de ferramenta incompleta, limite de ações curto ou verificador incorreto.
- Adapte o fluxo a outro aplicativo: mude os dados da tarefa, as ações disponíveis e as regras de verificação; reestabeleça o baseline a cada mudança.
- Recursos finais: caminho de aprendizado Agent Customization, repositórios NeMo Gym e NeMo RL, modelos abertos no Hugging Face, NIM no build.nvidia.com, Discord do Nemotron.
