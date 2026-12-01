# Um viés de convenção explica 26% das falhas no BabyVision

_2026-12-01 · noticia_

A apostila explica o AutoFA, kit open source da NVIDIA para análise de falhas de modelos de IA. Ela mostra por que uma nota de avaliação diz que o modelo errou, mas não diz o motivo, e como o AutoFA separa causas como dados de treino, recompensa, harness e prova. Com dois exemplos, o leitor entende o viés de convenção de resposta e a regra inventada pelo agente de código. Ao final, sabe ler os números apresentados, conferir um detector antes de confiar nele e começar a usar o AutoFA.

## O fato

A NVIDIA publicou no Hugging Face um post sobre o AutoFA, um toolkit open source de análise de falhas. Ele foi apresentado em 30 de novembro de 2026 e serve para ir além das notas agregadas de avaliação e das taxonomias fixas de erro. A proposta é entender como e por que um modelo falha, e não apenas com que frequência.

O AutoFA combina duas lentes. A primeira classifica cada tentativa falha em uma categoria de uma taxonomia conhecida. A segunda descobre padrões de falha que a taxonomia ainda não nomeia. Os dois resultados são complementares e se conferem entre si, como a apostila mostra adiante.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Por que isso importa

Uma nota de avaliação mostra quantas tarefas um modelo errou, mas não mostra a causa. Uma tarefa reprovada tem o mesmo aspecto na métrica agregada, quer o modelo tenha interpretado mal uma imagem, quer tenha explorado um atalho da avaliação, quer tenha sido punido por uma resposta de referência incorreta.

O problema é que cada causa pede uma correção diferente: mais dado de treino, um sinal de recompensa revisado, uma mudança no harness de avaliação ou a correção da própria prova. Se o time não sabe qual é a causa, corrige o lugar errado e o número não sai do lugar.

Taxonomias de falha ajudam, porque organizam os erros em categorias comuns. Porém, categorias predefinidas costumam esconder mecanismos diferentes que pedem soluções diferentes. Além disso, quando o modelo muda, surgem modos de falha novos que a taxonomia não cobre, e manter a lista atualizada exige supervisão humana contínua.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## O que é um modo de falha

Um modo de falha é um padrão que se repete na forma como um sistema avaliado falha, às vezes em várias tarefas e até em vários benchmarks. Ele descreve um comportamento, um sintoma ou um mecanismo comum. Não é uma resposta ruim isolada nem uma categoria de benchmark.

Essa diferença importa. Uma resposta errada diz pouco sobre o que consertar. Um modo de falha aponta um mecanismo, e por isso sugere a intervenção. O post mostra dois exemplos: um modelo que responde perguntas sobre gráficos e um agente de programação.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Exemplo 1: responder o que o benchmark costuma querer

No CharXiv, o modelo recebe perguntas sobre gráficos de artigos científicos. Nesse caso, ele precisa dizer qual linha fica sempre acima das outras. O modelo lê o gráfico corretamente: a linha azul ultrapassa a amarela, então nenhuma linha fica sempre por cima, e ele afirma isso no próprio raciocínio. Mesmo assim, conclui que perguntas de benchmark costumam esperar uma linha e aponta a amarela. Isso aconteceu nas três tentativas.

O modo de falha é este: quando a evidência não dá uma resposta limpa, o modelo substitui a evidência por um viés assumido de convenção de respostas. Ele supõe que toda pergunta tem uma resposta entre as opções e que a primeira opção costuma ser a certa. O nome técnico usado no post é answer_convention_overrides_evidence.

O ponto central é que o modelo enxerga bem, mas aprendeu que pergunta sobre gráfico sempre tem resposta. Ele não sabe se abster. Essa é a diferença entre falhar na leitura e falhar no hábito de responder.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Exemplo 2: inventar uma regra que a tarefa não disse

No DeepSWE, agentes de código recebem pedidos de novas funções em repositórios reais. Nesse caso, o agente GLM-5.3 deve permitir que uma linguagem de script troque um caractere de uma string. Ler s[-1] retorna o último caractere, então a leitura com posição negativa é válida.

O agente, porém, supõe que posições negativas são proibidas para atribuição e escrita, copiando essa regra de arrays. Com base nessa suposição, apaga o próprio teste e falha exatamente no caso que o teste de referência cobre.

O modo de falha é este: quando a especificação não diz algo, o agente preenche a lacuna com uma regra mais restrita de sua autoria, muitas vezes emprestada de código vizinho ou de outro conhecimento, e a defende mesmo contra evidências, inclusive os próprios testes. O post resume que o agente teve a resposta certa duas vezes, na leitura do comportamento e no próprio teste, e se convenceu do contrário.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Os números

![Parcela das falhas de cada prova explicada pelo viés de convenção de resposta.](figuras/06-os-numeros.png)

_Parcela das falhas de cada prova explicada pelo viés de convenção de resposta._

Os números abaixo vêm do post. Cada um precisa ser lido com a unidade e a comparação que o acompanham.

- 26%: parcela das falhas do BabyVision explicada pelo viés de convenção de resposta. Significa a fração das tentativas falhas daquela prova atribuídas a esse mecanismo. Não diz que o modelo erra 26% das questões.
- 21%: parcela das falhas do CharXiv explicada pelo mesmo viés. Vale para aquela prova, e não para outros modelos.
- 12%: parcela das falhas do ChartQA Pro explicada pelo mesmo viés. Mostra que o mecanismo aparece em três provas diferentes, com pesos diferentes.
- 9 de 35, 10 de 47 e 10 de 48: falhas no DeepSWE atribuídas à regra inventada para GLM-5.3, Kimi K3 e Qwen 3.8, respectivamente. Cada número é uma contagem de tentativas falhas daquele modelo. O post diz que esse mecanismo está entre a primeira e a segunda causa mais comum de falha no DeepSWE para GLM-5.3. Kimi K3 inventou exatamente a mesma regra na mesma tarefa.
- 89%: parcela das falhas do BabyVision que a categoria ampla de erro de observação da taxonomia da Scale AI concentra. Ela mostra que o modelo interpreta mal a informação visual, mas não diz qual mecanismo.
- 55%: média das falhas que começam com uma imagem mal lida, nas quatro provas visuais analisadas pela taxonomia da Scale AI. 8% são defeitos da tarefa ou do avaliador.
- 58% no CharXiv: parcela das falhas de observação que a taxonomia inicial jogou num só balde.
- 43%, 31% e 11% no BabyVision, e 38% de quantidades no CharXiv, segundo a versão 1 da taxonomia do AutoFA. A mesma análise achou que 11% das falhas do CharXiv vêm de respostas de referência incorretas, ou seja, do benchmark e não do modelo.
- 31 modos de falha classificados como bons pelo AutoFA, contra 1 do agente de linha de base de uma só passada. Trata-se da mesma base de 4.110 tentativas falhas do Nemotron 3.5 Super VL.
- 78% a 90% de adesão nas amostras revisadas do AutoFA, contra 60% a 69% da linha de base. Adesão é a fração das detecções em que o comportamento alegado de fato aparece.
- Média geométrica de 0,91 contra 0,61 no BabyVision, e de 0,63 contra 0,59 no ChartQA Pro. No ChartQA Pro, defeitos da tarefa limitam qualquer detector do lado do modelo.
- Juntando as provas, as duas abordagens empatam em 0,75 na média geométrica. A linha de base pega mais falhas, 63% contra 53%, mas o AutoFA tem adesão maior, 0,88 contra 0,75. O empate esconde que cerca de um quarto do que a linha de base aponta não é o que os detectores dela alegam.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Como o AutoFA funciona

![O juiz classifica cada falha, e uma segunda passada confirma, revisa ou retira a classific](figuras/07-como-o-autofa-funciona.png)

_O juiz classifica cada falha, e uma segunda passada confirma, revisa ou retira a classific_

A primeira lente, de cima para baixo, classifica falhas conhecidas. Um juiz agêntico dá a cada tentativa falha uma causa principal de uma taxonomia fixa e indica quem é o responsável: o modelo, o harness ou a tarefa e o avaliador. Cada classificação vem com evidência. O juiz cita eventos do trace e saídas do avaliador, se abstém quando a evidência não basta e sinaliza falhas que estão fora da taxonomia. Uma segunda passada valida cada classificação e pode confirmá-la, revisá-la ou retirá-la.

A taxonomia parte da que a Scale AI publicou em Model or Harness? e foi ampliada com modos de falha descobertos na análise de baixo para cima, em vários modelos e benchmarks.

A segunda lente, de baixo para cima, encontra o que a taxonomia ainda não nomeia. Um laço de pesquisa automática faz com que um agente de código leia os traces, proponha mecanismos de falha recorrentes e os implemente como detectores em Python, muitas vezes apoiados num classificador baseado em LLM. Os detectores são avaliados e as hipóteses são refinadas. Só entram no relatório final os detectores que identificam de forma confiável o modo de falha e explicam uma parcela relevante das falhas observadas.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Duas lentes que se conferem

A taxonomia dá a cada falha exatamente um rótulo, ligado ao primeiro erro do qual o modelo não se recupera. Por isso, as parcelas somam 100% e podem ser comparadas entre modelos e benchmarks. Já os detectores da descoberta de baixo para cima funcionam tanto em tentativas bem-sucedidas quanto nas falhas, e são avaliados por cobertura, precisão e adesão.

Como os detectores são código executável, as mesmas checagens podem ser rodadas de novo em checkpoints posteriores. Isso permite acompanhar um modo de falha ao longo do tempo: ele sumiu ou continua?

Na prática, a taxonomia ampla serve como ponto de partida para comparar. A descoberta fina aponta onde mexer. No BabyVision, a taxonomia inicial coloca 89% das falhas numa categoria só. A descoberta fina separa mecanismos como grades inventadas, quantidades mal estimadas e objetos ou atributos alucinados.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Como medir um detector

Cada detector é avaliado por três medidas, tendo como referência o resultado de aprovação ou reprovação do próprio benchmark. A precisão é a fração das tentativas marcadas que de fato falharam, reescalada para uma taxa de falha de 30%, para que benchmarks com taxas diferentes sejam comparáveis. A cobertura é a fração das tentativas falhas que o detector marca. A adesão é a fração das tentativas marcadas que mostram o comportamento alegado, verificada por um juiz LLM sobre uma amostra.

A adesão importa porque um detector pode pegar as tentativas certas com a explicação errada. Nesse caso, a equipe corre atrás da correção errada ou se confunde quando a descrição não bate com o trace. A precisão ficou parecida entre o AutoFA e a linha de base, entre 0,75 e 0,97.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Uma taxonomia que evolui

A versão 1 da taxonomia do AutoFA acrescenta 13 categorias. Cinco nomeiam o que foi mal lido: estrutura ou layout, objeto ou atributo, quantidade ou relação, texto e associação visual. Seis separam falhas de raciocínio. Duas são falhas do avaliador: referência incorreta e resposta equivalente válida rejeitada.

Um bom modo de falha, segundo o post, explica uma parcela significativa das falhas, tem definição sem ambiguidade, faz revisores concordarem sobre quando ocorreu, não se sobrepõe a outros modos e sugere o que fazer em seguida.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## O que muda para você

Se você treina ou avalia modelos, a primeira mudança é parar de tratar toda falha como um único problema. Antes de gastar treino, pergunte qual mecanismo está por trás do erro. O post mostra que o mesmo número de falhas pode pedir dados, recompensas, harness ou correção da prova.

Exemplo: uma equipe vê que a maior parte das falhas em um benchmark de gráficos vem de o modelo responder mesmo quando não há resposta certa. Pelo post, o caminho sugerido é treinar com exemplos cujas respostas incluam none ou cannot tell, que ensinam a se abster. Mais gráficos do tipo usual não atacam esse hábito.

Se você avalia agentes de código, a lição é semelhante. Quando a especificação não diz algo, um agente pode inventar uma regra mais restrita e defendê-la até contra os próprios testes. O post sugere treinar com tarefas que tenham lacunas deliberadas de especificação e exigir justificativa para apagar um teste que falha.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## O que fazer hoje

![Quatro passos para analisar as execuções com o AutoFA e hospedar os relatórios.](figuras/12-o-que-fazer-hoje.png)

_Quatro passos para analisar as execuções com o AutoFA e hospedar os relatórios._

1. clone o repositório github.com/NVIDIA/AutoFA. Resultado esperado: a pasta do projeto fica disponível no seu computador.
2. abra o projeto no Claude Code ou no Codex. Resultado esperado: a ferramenta abre o repositório como contexto de trabalho.
3. peça ao agente que leia o arquivo AGENTS.md e analise as suas execuções de avaliação. Resultado esperado: o agente segue as instruções do arquivo e começa a análise dos seus runs.
4. se quiser publicar e compartilhar os resultados, use o comando autofa serve para hospedar os relatórios. Resultado esperado: os relatórios ficam acessíveis para a equipe.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Comandos e menus do AutoFA

Para hospedar os relatórios do AutoFA, use o comando abaixo. Com ele, a equipe lê os relatórios e deixa anotações sobre o que deve ser corrigido.

No menu inicial da CLI há a opção Continue from Library, que permite começar uma nova análise a partir de detectores anteriores. Também é possível fazer isso passando o ID de uma execução anterior.

```
autofa serve
```

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## O que conferir

Antes de confiar numa causa, confira a evidência. A classificação do juiz vem com trechos do trace e saídas do avaliador. Quando a evidência não basta, o juiz se abstém, e isso é um resultado válido.

Separe o que é fato do que é hipótese. O post diz que os autores suspeitam que os dados de treino de gráficos raramente tragam none ou cannot tell, e que isso pode explicar a falta de abstenção. Essa ligação é uma suspeita, ainda não é uma conclusão comprovada.

Os percentuais valem para as provas e os modelos analisados no post, com as taxonomias e os juízes usados ali. Não os transfira para outros modelos, outros harnesses ou outros benchmarks sem refazer a análise.

A adesão foi verificada por um juiz LLM sobre uma amostra. Antes de corrigir um modelo com base num detector, leia alguns traces marcados e confirme que o comportamento aparece.

Defeitos da tarefa e do avaliador também aparecem como causa. No CharXiv, 11% das falhas vêm de respostas de referência incorretas. Antes de treinar, verifique se a prova está certa.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Glossário

- Modo de falha: padrão recorrente na forma como um sistema falha, com um mecanismo ou sintoma comum.
- Taxonomia de falhas: lista fixa de categorias de erro usada para classificar cada falha.
- Trace: registro passo a passo das ações e raciocínios de um modelo ou agente durante uma tarefa.
- Harness: o ambiente que executa a avaliação, com as regras, ferramentas e verificações em torno do modelo.
- Detector: código que identifica, nas execuções, as tentativas que mostram um modo de falha.
- Precisão: fração das tentativas marcadas por um detector que de fato falharam.
- Cobertura: fração das tentativas falhas que um detector consegue marcar.
- Adesão: fração das tentativas marcadas em que o comportamento alegado aparece de verdade.
- Média geométrica: média que combina precisão, cobertura e adesão num só número, penalizando um valor muito baixo em qualquer uma delas.
- Juiz LLM: modelo de linguagem usado para avaliar se uma tentativa mostra um comportamento específico.
- Viés de convenção de resposta: suposição do modelo de que toda pergunta de benchmark tem resposta entre as opções e de que a primeira opção costuma ser a certa.
- Abster-se: responder que não há resposta correta, em vez de escolher uma opção.

## Para onde ir depois

- Rode a análise nas suas próprias execuções e liste as falhas por causa, não só por total.
- Quando um modo de falha aparecer, verifique se ele continua no checkpoint seguinte, reaproveitando o mesmo detector.
- Se sua avaliação mostrar um modo de falha que a taxonomia não cobre, descreva-o com exemplos de traces e abra uma issue de proposta de modo de falha no repositório da NVIDIA no GitHub.
- Leia o post oficial da NVIDIA sobre o AutoFA no Hugging Face para conferir os detalhes da avaliação e os exemplos completos.

Fonte: <https://huggingface.co/blog/nvidia/autofa>

## Além do vídeo

- Exemplo 2 completo, sobre o agente de código que inventa a regra de posição negativa no DeepSWE, com o GLM-5.3, o Kimi K3 e o Qwen 3.8.
- A versão 1 da taxonomia do AutoFA, com as 13 categorias acrescentadas e a comparação entre a taxonomia da Scale AI e a versão 1 no mesmo conjunto de falhas.
- Os detalhes da avaliação por precisão, cobertura e adesão, incluindo a reescala para taxa de falha de 30%.
- A comparação com a linha de base de um agente que escreve detectores em uma só passada, com os números por benchmark.
- A descoberta de modos de falha no BabyVision, como hallucinated grids e invented_grid_structure, e overestimates_cube_stack_heights.
- A biblioteca aberta de detectores especializados e o detector para erros de leitura no CharXiv, que captura mais da metade das falhas daquela prova.
- Os recursos de colaboração: relatórios para a equipe, publicação de runs como documentos de trabalho e anotações para colegas.
- O fluxo de contribuição da comunidade para propor novos modos de falha e detectores.
- O agradecimento aos primeiros usuários que testaram o AutoFA.
