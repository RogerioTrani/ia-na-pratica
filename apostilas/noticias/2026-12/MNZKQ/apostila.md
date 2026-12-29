# Seu agente para quando ouve um não

_2026-12-29 · noticia_

O tutorial técnico que a NVIDIA publicou em 17 de dezembro de 2026 mostra um agente de simulação que continua o trabalho depois de a máquina cair, do sandbox ser apagado, do modelo responder errado ou do humano demorar um dia para dar o sim. A apostila explica como OpenShell, NeMo Relay, Temporal e Isaac Sim dividem as responsabilidades de conter, observar, executar e validar, e por que sandbox sozinha não basta quando o agente mexe em algo físico. Você vai entender como uma aprovação humana vira dado durável, como o log NET:OPEN DENIED se transforma em allow depois do grant, e como os quatro registros de um run são amarrados pelo mesmo Run ID. No fim, sai com os comandos prontos para copiar, o passo a passo da companion sample que roda em laptop sem GPU e a lista de armadilhas antes de soltar um agente longo.

## O fato

A NVIDIA publicou em 17 de dezembro de 2026, no NVIDIA Developer Blog, o tutorial técnico «Controlling and Tracing Durable Simulation Agents with OpenShell and NVIDIA NeMo Relay», classificado como intermediate technical e marcado como tutorial. O cenário mostrado é um agente de IA que monta a layout de um galpão simulado e precisa terminar o serviço mesmo quando a infraestrutura falha no meio do caminho.

Quatro eventos entram no desenho como queda: um processo de worker morto no meio de uma chamada de modelo, um sandbox deletado ou perdido, um endpoint de modelo fora do ar e uma pausa de um dia inteiro para revisão humana. A proposta não é deixar o agente mais esperto, e sim fazer o job longo sobreviver a esses quatro eventos sem perder o que já foi decidido e sem perder o rastro do que aconteceu.

Quatro peças dividem o trabalho: OpenShell contém o código escrito pelo modelo, NeMo Relay observa e grava cada chamada, Temporal mantém o workflow vivo entre uma queda e outra e Isaac Sim valida o resultado da cena. A pergunta que o tutorial responde é onde fica a decisão quando o processo que a guardava morre.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Por que isso importa

Sandbox sozinha não resolve o problema. Ela declara o que o agente pode tocar, mas não é capaz de dizer se a ação foi realmente o que o usuário pediu. O tutorial usa o exemplo do prompt «Clean out my inbox»: o agente responde com um delete em massa, a política permite, e na prática aquilo provavelmente não deveria acontecer.

A premissa declarada é dura: Agente se comporta mal e pega caminhos corretos, porém ineficientes. Quando o que o agente controla é algo físico, uma célula de robô, uma linha de produção ou uma máquina, não basta que o resultado funcione. É preciso explicar por que o agente fez o que fez, e isso exige coletar traços e trajetórias ao lado do processo, não dentro dele.

Daí saem as três exigências que o tutorial repete para quem desenvolve agentes de longa duração: controle, observabilidade e durabilidade. Controle é a política que limita arquivo, rede, credencial e modelo. Observabilidade é o registro de tudo que foi tentado e respondido. Durabilidade é o workflow continuar de onde parou depois de uma pausa, de um crash ou de uma migração para outra máquina. Quem tem só as duas primeiras perde horas de trabalho a cada reinício.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Quem faz o quê no stack

O OpenShell contém. Ele roda o código escrito pelo modelo com acesso a filesystem restrito por política, injeta a chave real da NIM API no egress e aplica as políticas de saída aprovadas por operador ou admin. Na prática é um runtime de sandbox: cada agente roda isolado, e toda conexão de rede passa por uma checagem de política antes de sair do sandbox. O desenvolvedor escreve um conjunto determinístico de regras de arquivo e de rede, chamado de policy, que continua valendo mesmo se o agente for comprometido.

O Temporal deixa o workflow durável. O loop do agente roda como um Temporal Workflow, e cada chamada de modelo, operação de sandbox, render e simulação é uma Activity com retries e heartbeats. As decisões humanas entram como Workflow Updates registrados no Event History. Se um worker cai ou é desligado, outro worker retoma o workflow a partir do Event History com o estado intacto.

O Isaac Sim julga, e o agente nunca dá nota para si mesmo. Cada passo de edição da cena gera um OpenUSD sublayer, que é lintado e checado antes de a cena abrir no simulador. A placa RTX é o olho do agente: a checagem final computa restrições físicas como a folga estática a partir da geometria real e dirige um robô NVIDIA Nova Carter pela cena em NVIDIA PhysX, com o planner que vem na própria sample.

Nemotron pensa e o NeMo Relay observa. O Nemotron 3 Super escreve o código através do NVIDIA NIM, e o Relay registra cada chamada de modelo e de ferramenta, inclusive qual modelo respondeu quando uma chamada cai no fallback. A regra que impede os dois sistemas de brigarem é declarada no tutorial: Relay records and Temporal executes. O corpo da Activity roda sempre no worker do Temporal, com o Relay observando por fora, nunca dentro do pipeline do próprio Relay.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## A cena do galpão

O caso concreto do tutorial é um agente construindo uma célula de embalagem de um galpão simulado. Imagine que você pediu a um agente para montar o layout de um espaço de trabalho: ele tem que posicionar equipamentos, checar se cabe e mostrar o resultado renderizado, sem que ninguém fique olhando a tela.

No video publicado junto do post, a cena tem duas estações de embalagem, um transportador e a área de pallet, onde a carga espera. Quem posicionou tudo foi um agente Nemotron escrevendo OpenUSD, o formato que descreve o mundo 3D, dentro de um sandbox OpenShell. Todo o render saiu de uma única placa de vídeo, uma NVIDIA RTX PRO 6000.

A cena é o ponto onde o problema aparece: Depois de arrumar o equipamento, o agente tenta consultar um catálogo de assets que a política do sandbox não permite. A conexão é negada, e o agente precisa esperar aprovação humana. Um revisor pode levar horas para responder, e se o sandbox for destruído e recriado nesse intervalo, o agente tem que retomar com aquela decisão intacta. É exatamente esse intervalo que a arquitetura foi desenhada para aguentar.

- Duas estações de embalagem, um transportador e área de pallet: o layout que o agente escreve, não uma maquete pronta.
- OpenUSD: A linguagem em que o agente descreve a cena, o que permite versionar cada passo como camada.
- Uma NVIDIA RTX PRO 6000: O render é o que o agente «vê» antes de a cena virar decisão.
- Pedido de rede negado: O evento que força a aprovação humana e testa a durabilidade.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## As duas quedas do run gravado

Na primeira queda, gravada no run que a NVIDIA publicou, o operador deletou o exec sandbox no meio do trabalho. O workflow reconstruiu o ambiente isolado em cerca de 17 segundos, reaplicou o grant de rede e restaurou a cena com o mesmo layer-stack hash. Esse hash é a parte que importa: ele é a prova de que voltou a cena antiga, byte por byte, e não uma cena parecida que o agente refizeram por conta própria.

Na segunda queda o corte foi mais fino: Um processo de worker morreu durante uma chamada de modelo, com o pedido de resposta no ar. O Temporal reexecutou apenas aquela model call, cerca de 20 segundos depois, e deixou o resto do run em paz. O preço de cair deixou de ser o preço de horas de trabalho e passou a ser o preço de uma tarefa.

Isso só funciona porque o grant vive no Event History, e não dentro do sandbox. Com a decisão guardada no workflow, o sandbox se torna descartável: o workflow pode apagá-lo enquanto um revisor leva um dia para responder e depois reconstruí-lo com exatamente os grants registrados. Antes de cada exclusão, o workflow exporta o log do gateway do OpenShell para o artifact store, para que o registro do que o sandbox tentou alcançar sobreviva ao sandbox.

Uma ressalva de origem: Os dois tempos vêm do run gravado dentro do tutorial da própria NVIDIA, sem teste independente por fora. Eles servem como referência de projeto, não como promessa de desempenho.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Os números

![No run gravado: 17 s para reconstruir o exec sandbox e 20 s para reexecutar a chamada.](figuras/06-os-numeros.png)

_No run gravado: 17 s para reconstruir o exec sandbox e 20 s para reexecutar a chamada._

Cada número abaixo vem do tutorial ou da página da companion sample, e diz respeito ao setup descrito, não a uma média de produção. A unidade é tempo de parede, medido no run gravado, comparado ao trabalho que se perderia num desenho sem workflow durável.

- 17 segundos: tempo para reconstruir o exec sandbox apagado no run gravado, já com o grant de rede reaplicado e a cena restaurada com o mesmo layer-stack hash. Não é um tempo garantido de reconstrução em qualquer infraestrutura: é o que aquele run mostrou.
- 20 segundos: custo aproximado de reexecutar uma única chamada de modelo depois que o processo do worker morreu no meio dela. Significa recuperação no nível da tarefa, e não no nível do run inteiro.
- 17 de dezembro de 2026: data de publicação do tutorial no NVIDIA Developer Blog, no nível intermediate technical.
- 2 sandboxes: o exec sandbox, que roda o código escrito pelo modelo, e o agent sandbox, que roda as ferramentas do agente. As duas têm políticas diferentes, e a do exec sandbox é conferida pelo prover do OpenShell.
- 4 registros: Temporal Event History, logs do OpenShell, trajectories do NeMo Relay e camadas do OpenUSD descrevem o mesmo run, cada um respondendo a uma pergunta diferente.
- 3 lugares: a implantação se divide entre máquina do operador, máquina de GPU e artifact store durável, o que separa quem decide, quem executa o pesado e quem guarda.
- 1 placa NVIDIA RTX PRO 6000: o render de toda a cena do galpão saiu de uma única GPU, citada no tutorial como exemplo de hardware da máquina separada.
- Horas e um dia: O tutorial assume que um revisor pode levar horas para aprovar o acesso e desenha o workflow para sobreviver a uma pausa de review de um dia.
- 5 beats do operador: a página da companion sample traz os comandos de instalação e os cinco beats do operador no fluxo de aprovação.
- 2 pares de modelos: no run gravado o par é Nemotron 3 Super falhando e Nemotron 3.5 Lightning respondendo; na sample pública o par é invertido, com Nemotron 3.5 Lightning como padrão e Nemotron 3.5 Super VL como fallback.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## O sim durável: a resposta do humano vira dado

A aprovação humana não é tratada como lembrete nem como variável em memória: ela é um Workflow Update. Antes de ser escrito no Event History, um validator confere cada update. Depois disso a decisão pertence ao workflow, e não a qualquer sandbox, o que significa que a máquina pode reiniciar que a resposta continua lá, esperando a vez.

O fluxo prático tem duas ações. Quem libera o acesso abre a tela de revisão ou roda o comando que marca aquele run como aprovado, usando o oda, que é a CLI da demo. Depois entra a Activity de aplicar o grant, que atualiza a política do OpenShell com o endpoint aprovado enquanto o sandbox continua rodando, e espera o efeito antes de o workflow seguir em frente.

A consequência direta é que o sandbox vira descartável sem custo. Todo sandbox que o workflow constrói a partir daquele ponto recebe o grant registrado, e foi por isso que o sandbox reconstruído no run gravado voltou com exatamente o mesmo acesso. Sem essa peça, a liberação de rede morre junto com o processo que a guardou.

```
oda grant <run> approved
openshell policy update --add-endpoint ... --wait
```

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Rede negada, depois liberada

A parte que mais ensina é o comportamento da rede. A ferramenta de busca do agente chama o catálogo de assets SimReady a partir do agent sandbox, cuja política não tem nenhuma regra para aquele host. O OpenShell nega a conexão e registra NET:OPEN DENIED no log do gateway.

A escolha que faz diferença está no detalhe: a ferramenta devolve denied em vez de lançar um erro. Com isso o loop do agente mantém o controle da situação, o run continua de pé e o Relay registra a chamada negada na trajectory. Negar não é travar. Numa implementação que estoura exceção, a negação de política vira falha de execução e o trabalho longo vai junto.

O workflow então pergunta a uma pessoa: Publica um grant request e fica esperando numa condição durável. Quando o operador aprova, a política do OpenShell é atualizada com o sandbox rodando e a busca reexecutada é liberada. No mesmo log aparece primeiro o deny e depois o allow, e o Relay grava a chamada reexecutada ao lado da primeira. As requisições seguintes recordam aquele grant e passam.

Para quem opera agente, a leitura é direta: negação bem desenhada é dado, não acidente. Antes de confiar num sistema de permissão, confira o que a ferramenta devolve quando o acesso não existe, porque é isso que decide se o seu run sobrevive a um «não».

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Dois sandboxes, duas políticas e uma chave fora

A arquitetura usa dois sandboxes com políticas diferentes. A do exec sandbox é conferida pelo prover do OpenShell. O exec sandbox roda o código escrito pelo modelo e tem uma política sem nenhuma regra de rede. O agent sandbox roda as ferramentas do agente, como busca e crítica, e só alcança a rede por grants que um operador ou admin aprovou.

As credenciais ficam fora dos dois. O OpenShell guarda a NIM API key real e a injeta no egress, o ponto de saída controlado, e o sandbox só vê um placeholder, um vale-no-lugar que não serve para nada sozinho. Render e simulação também rodam fora do sandbox, no GPU Worker, de forma que o código escrito pelo modelo nunca toca o renderizador nem as credenciais dele.

O repositório do projeto descreve como isso é imposto: cada agente roda num sandbox isolado, com controles de kernel confinando quais arquivos ele pode acessar e quais system calls pode fazer, e toda conexão de rede passando por uma checagem de política antes de sair. Antes de aprovar uma mudança de política, o OpenShell usa verificação formal para sinalizar acesso arriscado novo que ela concederia, como alcançar um host novo carregando credenciais ou chamar um método de API novo, e esses casos ficam esperando revisão humana.

Montando assim, o sandbox nunca é o lugar onde mora o segredo. Se ele for comprometido, o pior cenário é o agente conseguir fazer o que a política dele permite, e a política continua valendo mesmo com o agente fora do controle.

```
network_policies: {}  # nenhuma regra de rede
```

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Os quatro registros do run

Quatro registros explicam cada run, e cada um responde a uma pergunta diferente. Juntos, eles permitem sair de uma mudança na cena e chegar até a chamada de modelo que a produziu, atravessando quedas e reinícios.

O Run ID e o sandbox name amarram os quatro. Eles aparecem no Event History, nos logs, nas trajectories e no customLayerData de cada camada do OpenUSD, onde o arquivo nomeia o workflow, a activity, a tentativa, o modelo e o sandbox que produziram aquilo. Um registro sem essas chaves não prova nada depois do fato.

Uma única CLI da demo junta tudo num pacote de auditoria que você abre depois do run, o que transforma a explicação em algo consultável em vez de reconstrução artesanal.

- Temporal Event History: O que o agente decidiu, quando, com quais entradas e quais resultados. É replayable em CI.
- OpenShell logs: O que o código tentou alcançar e o que foi permitido, para cada geração do sandbox.
- NeMo Relay trajectories: O que o modelo viu e respondeu, qual modelo respondeu e quantos tokens usou.
- OpenUSD layers: O que mudou na cena, passo a passo, com o run ID e o sandbox name dentro de cada camada.
- Oda bundle <run-id>: comando que reúne os quatro registros no bundle do run.

```
oda bundle <run-id>
```

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Artefatos no bucket, payload só com endereço

A decisão que torna tudo durável é tirar o resultado de dentro do processo que decide. Os artefatos ficam num artifact store durável, qualquer bucket compatível com S3: as camadas do OpenUSD, os renders, as trajectories do Relay, os logs do OpenShell e os manifests, cada arquivo endereçado por uma key e pelo hash SHA-256 do conteúdo.

Por causa disso, os payloads do workflow carregam apenas keys e hashes, nunca os dados por baixo. Um workflow que transporta o resultado grande fica pesado, lento e preso às limitações de tamanho do motor de orquestração, e uma queda no transporte custaria o trabalho inteiro. Com endereço e impressão digital, o que viaja é pequeno e o que importa está guardado longe.

O hash é o que fecha a conta na reconstrução: quando o sandbox volta e a cena reaparece com o mesmo layer-stack hash, você tem prova de conteúdo igual, não a impressão visual de uma cena parecida. Na prática, o resultado grande mora longe da máquina que decide, e a decisão continua leve.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Plano B: retries e troca de modelo

O NeMo Relay roda dentro dos Temporal Workers com um scope por run por worker. Esse scope é semeado a partir de um propagation context guardado junto com o run, então quando o worker reinicia o traço continua de onde parou em vez de começar um novo. O Relay põe um tool span em cada Activity body e um LLM span em cada chamada de modelo, e adiciona marks para retries e fallbacks.

No run gravado, a trajectory mostra duas dessas marks: temporal_retry no ponto em que a chamada morta foi reexecutada, e model_fallback mostrando que o Nemotron 3 Super falhou e o Nemotron 3.5 Lightning respondeu àquela chamada. Ao fechar o run, o Relay exporta trajectories e eventos ATIF para o store do run, e os snapshots vão spoolando para disco para sobreviver a um crash.

Quem rodar a companion sample pública vai ver o par invertido: lá o modelo padrão é o Nemotron 3.5 Lightning, com fallback para o Nemotron 3.5 Super VL. Trata-se de um recorte. O par do run gravado no post pertence àquele run; o par da sample pública pertence ao teste que você roda na sua máquina.

A lição prática é separar registro de garantia. A trajectory prova qual modelo respondeu e quantas tentativas houveram, mas não prova que o fallback ia funcionar no seu volume. O valor arquitetural está em ter onde olhar: sem a mark de fallback, uma troca de modelo no meio do run é invisível e vira diferença de comportamento sem explicação.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Quem valida a cena

Nada do resultado é nota dada pelo próprio agente, e é a parte que mais protege você. Cada passo escrito vira um OpenUSD sublayer, lintado e checado antes de a cena abrir. A checagem de sintaxe e de estrutura acontece fora do modelo, entre a escrita e a abertura.

A abertura é no Isaac Sim, o framework de simulação de robótica da NVIDIA montado sobre as bibliotecas Omniverse. Ali a folga estática é calculada a partir da geometria real e um robô NVIDIA Nova Carter atravessa a cena em NVIDIA PhysX, usando o planner que vem na própria sample. É o teste que um layout aprovado só pela descrição do modelo nunca passaria.

O motivo pelo qual isso importa: Um agente pode escrever uma cena perfeitamente coerente no texto e fisicamente impossível na geometria, e não tem como perceber isso sozinho. A validação externa corta esse caminho, e como cada camada carrega o run ID, o sandbox name e o nome da activity, uma falha apontada pelo simulador volta direto para a chamada de modelo que a criou.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Onde roda e o que instalar

A implantação ocupa três lugares, e a divisão é a resposta para a pergunta de arquitetura que fica: quem decide, quem executa o pesado e quem guarda. Separar essas três funções é o que permite trocar de máquina sem perder o run.

O OpenShell é o projeto de código aberto do lote, licenciado sob Apache License 2.0, hoje parte da CNCF e com desenvolvimento em ai-openshell/openshell. Para instalar, ele pede Linux, macOS em Apple Silicon ou Windows com WSL 2 (experimental), além de Docker, Podman ou virtualização de host. O instalador configura a CLI e um gateway local, e a imagem padrão do sandbox é um Ubuntu mínimo, sem agente instalado.

- Máquina do operador, um laptop ou VM: Roda o gateway do OpenShell, os sandboxes, o Temporal Worker da agent Task Queue, o runtime do NeMo Relay dentro desse worker e a review UI e CLI.
- Máquina de GPU separada: Roda o Temporal Worker da GPU Task Queue e o serviço de render do Isaac Sim, usando, por exemplo, uma NVIDIA RTX PRO 6000.
- Artifact store durável: Qualquer bucket compatível com S3 guarda as camadas do OpenUSD, os renders, as trajectories do Relay, os logs do OpenShell e os manifests.
- Render e simulação fora do sandbox: O código escrito pelo modelo não toca o renderizador nem as credenciais dele.

```
curl -LsSf https://raw.githubusercontent.com/ai-openshell/openshell/main/install.sh | sh
openshell sandbox create --name demo
```

Fonte: <https://github.com/NVIDIA/OpenShell>

## O que fazer hoje

Existe uma companion sample no AI Cookbook da Temporal que reproduce o fluxo: ela gera o layout do galpão e dispara um pedido de rede negado. A página traz os comandos de instalação e os cinco beats do operador. Dá para rodar num laptop sem GPU, porque a sample usa substitutos de CPU e um backend fake de sandbox, sem isolamento. Isaac Sim e sandbox real são opcionais e pedem host Linux com GPU RTX e chave de API da NVIDIA.

1. Abra a página da companion sample no AI Cookbook da Temporal e rode os comandos de instalação listados lá: o resultado esperado é a sample gerando o layout do galpão no seu laptop, sem precisar de GPU.
2. Dispare o pedido de rede negado: Você deve ver a conexão recusada e o registro NET:OPEN DENIED no log do gateway, com a ferramenta devolvendo denied em vez de erro.
3. Aprove o acesso pela review UI ou pela CLI de grant do run: o resultado esperado é a política do OpenShell atualizada com o endpoint aprovado e a requisição reexecutada aparecendo como allow no mesmo log.
4. Abra os logs do OpenShell e a trajectory do NeMo Relay: você deve encontrar a chamada negada registrada ao lado da chamada reexecutada, amarradas pelo mesmo Run ID.
5. Cole o bundle do run para ter os quatro registros num pacote só, e abra a cena no Isaac Sim: o resultado esperado é a folga estática calculada com a geometria real e o robô Nova Carter atravessando o cenário.
6. Escolha uma mudança na cena e siga o rastro de volta até a chamada de modelo pelo run ID e pelo sandbox name gravados na camada: isso fecha o ciclo de auditoria.
7. Antes de soltar um agente seu, escreva duas listas: o que ele faz sem perguntar e o que só anda com o seu sim. Depois guarde essa resposta num lugar que sobreviva a reinício, porque pausa de espera não pode virar recomeço do zero.

```
oda grant <run> approved
oda bundle <run-id>
```

Fonte: <https://docs.temporal.io/ai/cookbook/durable-simulation-agent-nvidia-python>

## O que conferir

Este é o bloco de armadilhas: Onde o desenho ainda depende de você, o que é fato medido e o que é referência de projeto. A política de sandbox e o registro de trajetória resolvem partes diferentes do problema, e nenhuma delas substitui julgamento sobre a intenção.

O ponto mais fácil de esquecer é que a política não lê a sua intenção. Um delete em massa pode estar inteiramente dentro da regra e ainda assim ser a ação errada. Fechar essa lacuna exige checagem de intenção e histórico consultável, papel que fica com o NeMo Relay, observando ao lado do agente, e revisão humana continua sendo a peça que decide o que o agente não pode deduzir.

- Os 17 e os 20 segundos vêm do run gravado publicado pela própria NVIDIA no tutorial de 17 de dezembro de 2026, sem teste independente por fora: trate como referência de projeto, não como meta de desempenho.
- A política não lê intenção: No exemplo «Clean out my inbox», um delete em massa pode ser permitido pela regra e ainda assim não deveria acontecer. A checagem de intenção fica com o NeMo Relay.
- O resumo no topo do post é gerado por IA e o próprio blog avisa que conteúdo gerado por IA pode resumir informação de forma incompleta, com instrução de verificar a informação importante.
- O par de modelos muda conforme o ambiente: Nemotron 3 Super com fallback para o Nemotron 3.5 Lightning no run gravado, e o inverso na sample pública, com Nemotron 3.5 Lightning e fallback para o Nemotron 3.5 Super VL. Sempre confira em qual teste o número foi produzido.
- A sample roda com backend fake de sandbox, sem isolamento: rodar a demo no laptop não equivale a ter um sandbox real controlando arquivos, rede e credenciais.
- Os dois sandboxes têm políticas diferentes e cabe ao provedor do OpenShell conferir cada uma: o exec sandbox não tem nenhuma regra de rede, e o agent sandbox só sai por grant aprovado. Valide essa assimetria antes de assumir que os dois ambientes se comportam igual.
- A validação física depende do Isaac Sim: Sem essa peça, o que você tem é a opinião do modelo sobre o próprio trabalho, já que o desenho original não deixa o agente dar nota para si mesma.
- Render e simulação rodam fora do sandbox, no GPU Worker: se o seu projeto devolver ao sandbox o acesso ao renderizador, você reabriu justamente a porta que a arquitetura fecha.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Glossário

- OpenUSD: Formato de descrição de mundo 3D, usado pelo agente para escrever a cena em camadas.
- Sandbox: Ambiente isolado onde o agente roda código, com acesso a arquivos, rede e credenciais limitado por política.
- Policy: O conjunto determinístico de regras de filesystem e de rede que define o que o agente pode tocar.
- Grant: A liberação de acesso a um endpoint de rede, dada por um operador ou admin e registrada no workflow.
- Egress: O ponto de saída controlado do tráfego, onde o OpenShell injeta a credencial real.
- NIM API key: A chave de acesso ao serviço de modelos da NVIDIA; ela fica fora do sandbox.
- Placeholder: O valor falso de credencial que o sandbox vê, inútil sozinho.
- Temporal Workflow: O motor que roda o loop do agente como processo durável, capaz de retomar depois de falha.
- Activity: Cada passo executável do workflow, como uma chamada de modelo, uma operação de sandbox ou um render, com retries e heartbeats.
- Heartbeat: O sinal periódico de que uma Activity ainda está viva, que permite retomar sem repetir trabalho.
- Event History: O registro de tudo que o workflow decidiu e recebeu, de onde outro worker retoma a execução.
- Workflow Update: A forma como a decisão humana entra no workflow, conferida por um validator antes de ser gravada.
- Layer-stack hash: O resumo criptográfico da pilha de camadas da cena, que prova que a cena restaurada é a mesma.
- SHA-256: Função de hash que produz a impressão digital do conteúdo de um arquivo.
- Bucket compatível com S3: Armazenamento de objetos de mercado, usado como artifact store durável.
- Trajectory: O registro completo do que o modelo viu e respondeu ao longo do run.
- Span: O trecho de tempo que o Relay marca em volta de uma Activity ou de uma chamada de modelo.
- Mark: Anotação pontual na trajectory, como temporal_retry ou model_fallback.
- ATIF: Formato pelo qual o NeMo Relay exporta as trajectories e eventos ao fechar o run.
- Fallback de modelo: A troca automática para outro modelo quando a chamada no modelo padrão falha.
- Prover: O componente do OpenShell que verifica formalmente a política antes de ela valer.
- Lint: Checagem automática de forma e de erros conhecidos num arquivo, feita antes de a cena abrir.
- Sublayer: Camada do OpenUSD que corresponde a um passo de edição da cena.
- Task Queue: A fila de tarefas de um Temporal Worker, separada no exemplo entre fila de agente e fila de GPU.
- Isaac Sim: O framework de simulação de robótica da NVIDIA, montado sobre as bibliotecas Omniverse.
- PhysX: O motor de física em que o movimento da cena é simulado.
- Nova Carter: O robô da NVIDIA usado para atravessar a cena e testar o layout.
- Folga estática: O espaço livre calculado a partir da geometria real entre o robô e os obstáculos.
- Planner: O componente que calcula a trajetória do robô pela cena.
- Oda: a CLI da demo, usada para aprovar grant e montar o bundle do run.
- CNCF: A fundação que hoje hospeda o desenvolvimento do OpenShell.

## Para onde ir depois

O caminho documentado passa pela companion sample, pelas docs do OpenShell e do NeMo Relay, pelo repositório no GitHub, pelo Isaac Sim, pelo Temporal e pelo AI Cookbook, e o tutorial completo está na developer.nvidia.com.

- Rode a companion sample no AI Cookbook da Temporal, que gera o layout do galpão e dispara um pedido de rede negado: docs.temporal.io/ai/cookbook/durable-simulation-agent-nvidia-python.
- Leia o tutorial completo no NVIDIA Developer Blog, que traz a arquitetura de referência e a tabela dos quatro registros.
- Reve as docs do OpenShell para configurar políticas de sandbox e grants de rede, incluindo o guia de upgrade da versão 0.1.0.
- Siga o repositório do OpenShell no GitHub, em github.com/NVIDIA/OpenShell, que hoje atende por ai-openshell/openshell dentro da CNCF.
- Estude a página de políticas do OpenShell e as seções de sandboxes, provedores de credencial e gateway, que explicam onde cada regra é imposta.
- Para entender durabilidade sem depender da demo, reve o conceito de Activity com retries e o replay do Event History na documentação do Temporal.
- Pratique hoje: Suba um sandbox local, escreva uma política que nega rede por padrão e confira no log do gateway o deny antes do allow.
- Exercício de projeto: Pegue um agente seu que roda longo, escreva as duas listas de autorização e mova a aprovação humana para um registro que sobreviva a reinício.

Fonte: <https://developer.nvidia.com/blog/controlling-and-tracing-durable-simulation-agents-with-nvidia-openshell-and-nvidia-nemo-relay/>

## Além do vídeo

- Os SDKs do OpenShell em quatro linguagens, com uv add openshell, npm install @ai-openshell/sdk, go get github.com/ai-openshell/sdk-go@vX.Y.Z e cargo add openshell-sdk --git https://github.com/ai-openshell/openshell --tag <release-tag>.
- As skills públicas do OpenShell para o seu agente de código, instaladas com npx skills add ai-openshell/openshell, que ensinam a driverar a CLI, escrever políticas de sandbox e depurar gateway e roteamento de inferência.
- Deploy do gateway do OpenShell em Kubernetes com Helm, exigindo que o CNI aplique NetworkPolicy.
- O OpenShell coleta telemetria anônima limitada a categorias e contagens operacionais, sem coletar nomes de sandbox, hostnames, caminhos de arquivo, prompts, credenciais ou conteúdo do usuário; desativa-se com OPENSHELL_TELEMETRY_ENABLED=false no gateway ou server.telemetryEnabled=false no Helm, e dá para compilar sem telemetria.
- Suporte nativo a Windows pelo Microsoft MXC, com guia próprio de instalação e limitações atuais no arquivo WINDOWS.md do repositório.
- O OpenShell está publicado no PyPI como openshell, sob Apache License 2.0.
- Na versão 0.1.x o OpenShell traz cadência estável de release, novas primitivas de isolamento, superfície de extensão ampliada e APIs novas.
- O tutorial «Run Your First Agent» roda OpenCode contra um modelo gratuito do OpenRouter e mostra a aprovação de novo acesso conforme o agente precisa.
- Experimentar na nuvem pelo Brev Launchable, link direto para subir o ambiente sem instalar nada localmente.
- O roadmap e o quadro de RFCs do OpenShell ficam em projetos do GitHub da organização NVIDIA.
- Vulnerabilidades de segurança do OpenShell seguem o SECURITY.md do repositório, com a orientação de não abrir issue pública.
- A seção de comentários do post do NVIDIA Developer Blog está fechada, marcada como Discuss (0).
