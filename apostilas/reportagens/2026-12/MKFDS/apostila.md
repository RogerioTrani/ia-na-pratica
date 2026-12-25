# Tem modelo de IA que você não pode baixar

_2026-12-25 · reportagem_

Dois anúncios em dezembro puseram a mesma pergunta na mesa com respostas opostas: a OpenAI lançou o GPT-6.3 Astra e entrega o modelo só por assinatura e API, enquanto a DeepSeek publicou os pesos da V4.1 Flash 1214 sob licença MIT, no Hugging Face e no ModelScope. Este material explica o que cada um faz, como os preços por milhão de tokens e por tarefa concluída se traduzem em fatura, onde cada modelo tropeça e o que as próprias empresas admitem sobre isso. Você vai entender por que a diferença de nota cabe numa casa decimal e a diferença de onde o dado roda não cabe. No fim, sabe montar um teste de fim de semana com uma tarefa real do seu time, medir preço, tempo e intervenções nos dois caminhos e decidir entre API e modelo na sua infraestrutura.

## O contexto: a briga saiu do chat

Por anos, a disputa entre modelos girou em torno de qualidade de resposta, conhecimento e raciocínio. O critério mudou: agora importa rodar um fluxo inteiro sem supervisão constante. O modelo busca a informação, analisa o dado, escreve código e opera outra ferramenta sozinho. É sair do chat para executar trabalho de verdade, e é por isso que duas empresas anunciaram modelos em 11 e 14 de dezembro mirando exatamente esse ponto.

A DeepSeek lançou a V4.1-Flash-1214 na segunda-feira, 14 de dezembro, com os pesos publicados no Hugging Face e no ModelScope. A OpenAI colocou o GPT-6.3 Astra no ChatGPT, no Codex e na API, a porta que você chama pelo código. As duas páginas de lançamento deixam claro que o alvo é a tarefa longa de agente, aquela que passa por várias etapas sem supervisão.

A diferença entre os dois não é de inteligência, é de entrega. Um chega como arquivo que você baixa e roda onde quiser; o outro chega como serviço que você chama e cuja infraestrutura não é sua. Essa escolha define onde o dado do seu cliente é processado, quem controla a versão do modelo, o que acontece quando o provedor muda o preço e quanto você gasta por tarefa concluída. Entender isso antes de olhar qualquer nota de teste é o que separa uma decisão de arquitetura de uma decisão de marketing.

Quem mede esses modelos de fora também mostra o tamanho da virada: a lista de modelos da Vals AI traz DeepSeek V4.1 Flash 1214 e GPT-6.3 Astra na mesma janela de dezembro, ambos descritos em termos de tarefa real e custo, não de conversa.

Fonte: <https://www.vals.ai/models/openai_gpt-6.3-astra>

## GPT-6.3 Astra: o topo fechado da OpenAI

A OpenAI apresenta o GPT-6.3 Astra como seu novo modelo de topo para o trabalho mais difícil, e diz que ele ficou mais inteligente, mais rápido e melhor colaborador. A empresa afirma que o modelo abre uma nova fronteira em codificação, design visual e trabalho profissional, e que a combinação desses avanços permite construir, de ponta a ponta, coisas que nenhum modelo anterior fazia.

A implantação começa no dia do anúncio, no ChatGPT e no Codex, para assinantes Plus, Pro, Business, Edu e Enterprise. A API também recebe o modelo, sob o nome identificadores abaixo. Tudo acontece dentro da infraestrutura da OpenAI: não existe arquivo para você instalar, e é essa a característica que define o resto da comparação.

A página da Vals AI, que testa modelos em tarefa real, acrescenta a ficha técnica: pesos listados como privados, entrada de texto e de imagem suportadas, janela de contexto de 1 milhão de tokens e saída máxima de 128.000 tokens. Ela também registra que a avaliação foi feita com esforço de raciocínio máximo, o que importa porque nota e custo mudam conforme o esforço configurado.

Para quem constrói produto, o Astra compra duas coisas de uma vez: acesso imediato ao topo de desempenho sem manter infraestrutura, e zero controle sobre onde a inferência acontece. Leia cada número das próximas seções com essa troca na cabeça.

```
gpt-6.3-astra
```

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Os números do Astra, benchmark por benchmark

![Nota no Vals Index v2.3 (trabalho profissional) dos quatro modelos do anúncio da OpenAI.](figuras/03-os-numeros-do-astra-benchmark-por-benchm.png)

_Nota no Vals Index v2.3 (trabalho profissional) dos quatro modelos do anúncio da OpenAI._

A tabela abaixo vem do anúncio da OpenAI e traz, em cada linha, a pontuação e o custo por tarefa de quatro modelos. O que cada teste mede importa mais que o nome: trabalho profissional, capacidades gerais, codificação agêntica, pesquisa científica, tarefa jurídica. Compare sempre dentro da mesma linha, nunca entre linhas.

- Vals Index v2.3 (trabalho profissional): GPT-6.3 Astra em 71,7% por US$ 15,94; Claude Fable 5.2 em 70,4% por US$ 17,93; Gemini 4 Neon em 69,8% por US$ 7,36; Claude Opus 5.5 em 68,6% por US$ 24,93. O teste mede trabalho profissional executado como tarefa, não pergunta e resposta.
- AA Intelligence Index v5.0.2 (capacidades gerais): o Claude Fable 5.2 passa à frente, com 64,8 por US$ 26,54, contra 64,0 e US$ 6,13 do Astra. Gemini 4 Neon marca 61,5 (US$ 6,44) e Claude Opus 5.5, 59,1 (US$ 10,04). Aqui a liderança de nota não é do Astra, e o custo do Fable é mais de quatro vezes maior.
- Terminal-Bench 4.1 (codificação agêntica): Astra em 67,3% por US$ 4,40; Claude Opus 5.5 e Claude Fable 5.2 empatam em 65,8%, com US$ 14,30 e US$ 49,98; Gemini 4 Neon fica em 61,2% por US$ 5,82.
- FrontierCode-AA 2.0 (codificação agêntica): Claude Fable 5.2 lidera com 48,8% por US$ 43,37, acima dos 48,4% por US$ 7,78 do Astra. Claude Opus 5.5 marca 46,9% (US$ 13,46) e Gemini 4 Neon, 44,4% (US$ 8,65).
- Vals Code Migration v1.1 (reescrever programa em outra linguagem sem mudar o comportamento): Astra em 89,6% por US$ 46,77, que a OpenAI chama de novo recorde; Fable 5.2 em 85,8% (US$ 68,68), Opus 5.5 em 80,5% (US$ 72,30) e Neon em 75,8% (US$ 18,09).
- Terminal-Bench-Science 0.1 (pesquisa científica): Astra em 78,9% por US$ 10,28; Fable 5.2 em 74,6% e Neon em 70,5%, ambos sem custo informado na tabela; Opus 5.5 em 63,3% (US$ 23,21).
- Harvey Legal Agent Benchmark-AA v1.1 (tarefas jurídicas em várias etapas): Astra em 17,5% por US$ 13,22; Fable 5.2 em 7,2% (US$ 39,84), Neon em 5,8% (US$ 7,57) e Opus 5.5 em 4,2% (US$ 17,93). As quatro notas são baixas, o que diz mais sobre a dureza do teste do que sobre qualquer modelo.
- Julius DeepFinance (análise de negócios): Astra em 64,7% por US$ 5,99; Fable 5.2 em 62,0% (US$ 37,77); Opus 5.5 em 54,8% (US$ 8,63); o Gemini 4 Neon não tem valor na tabela.
- Data Science, avaliação interna da OpenAI (análise de dados de negócio): Astra em 51,0% por US$ 13,83; Neon em 45,7% por US$ 5,24, com nota menor e custo também menor; Fable 5.2 em 43,5% (US$ 42,31); Opus 5.5 em 38,9% (US$ 15,74).
- A Vals AI, medindo por conta própria, registra 71,74% de precisão do Astra no Vals Index, contra 66,91% do GPT-6.2 Astra, com custo de US$ 19,70 por teste.
- A OpenAI afirma que, em esforço médio, a configuração mais usada no dia a dia, o GPT-6.3 Astra alcança as maiores pontuações e o menor custo por tarefa nos principais testes da tabela.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Custo por tarefa: a nota cola, o preço não

![Custo por tarefa no Terminal-Bench 4.1, como a OpenAI reporta no anúncio do Astra.](figuras/04-custo-por-tarefa-a-nota-cola-o-preco-nao.png)

_Custo por tarefa no Terminal-Bench 4.1, como a OpenAI reporta no anúncio do Astra._

O número que decide produto é o custo por tarefa concluída, não o preço por mês. No Terminal-Bench 4.1, a OpenAI reporta US$ 4,40 por tarefa com o Astra contra US$ 49,98 com o Claude Fable 5.2, com o Opus 5.5 em US$ 14,30 e o Gemini 4 Neon em US$ 5,82. A vantagem do Astra sobre o Fable 5.2 é de um ponto e meio, e a OpenAI diz que ele supera o Fable gastando um décimo do custo por tarefa.

Repare na desproporção: a distância de nota é de uma casa e meia decimal, e a de preço é de mais de onze vezes. Quando um agente fica rodando sem parada o dia inteiro, o preço unitário é multiplicado pela quantidade de tarefas, e é essa multiplicação que vira fatura no fim do mês. Uma diferença de nota que quase não aparece no relatório aparece inteiro na cobrança.

O recorte muda quando você troca de teste, e isso é o que torna perigoso escolher por ranking. No FrontierCode-AA 2.0, também de codificação agêntica, o Fable 5.2 vence o Astra por décimos, 48,8% contra 48,4%, e cobra US$ 43,37 contra US$ 7,78. Vence por décimos e cobra mais de cinco vezes. Nenhum modelo carrega a palavra líder sozinha: o que existe é líder de um teste específico, na sua faixa de esforço, no seu tipo de tarefa.

Por isso, antes de pagar pela nota mais alta, pergunte se a tarefa do seu time está no teste que gerou aquela nota. Se estiver em outro, a vantagem pode ser de décimos e o preço, de várias vezes.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Prova de campo, com a ressalva de quem contou

A OpenAI não apoia o Astra só em nota de benchmark: afirma liderança em teste próprio de agente e em design em três dimensões. O teste é da própria OpenAI, e essa informação é parte do resultado, não rodapé.

No depoimento da Fin, que cuida de voz, a avaliação de pronúncia em teste de duas escolhas acertou 204 de 215 clipes, e os 30 clipes comprimidos por telefone. A leitura correta aqui é de direção, não de garantia: o modelo conseguiu julgar áudio que uma transcrição não captura, e o número vale para aquele conjunto de clipes e aquele formato de teste.

No benchmark da Ramp Inspect, o Astra ficou em primeiro, com cinco vezes a eficiência de tokens do concorrente mais próximo. A Datadog conta que o modelo usou quase metade dos tokens e menos tempo para chegar a resultados iguais ou melhores que modelos de fronteira comparáveis. Os dois depoimentos apontam para a mesma coisa, que é eficiência: menos tokens e menos tempo para o mesmo trabalho.

Depoimento coletado pela vendedora do modelo é sinal, não medição independente. Ele diz o que os primeiros usuários acharam interessante e nada sobre o seu conjunto de dados, seu volume e suas regras. Use para saber onde olhar, e confirme com o seu próprio teste antes de trocar de modelo em produção.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## Modo persistente: até 24 horas no mesmo problema

O modo persistente é a opção de deixar o modelo trabalhando no problema sem você acompanhar cada passo. A OpenAI apresenta o recurso como uma forma de dar ao Astra mais tempo numa única solicitação do que ele normalmente gastaria, mesmo no esforço máximo, para que ele questione as próprias suposições e use o que vai aprendendo. Ele está no Codex e na Responses API, ativável nas configurações do Codex.

Nos testes internos, a OpenAI informa um limite de até 24 horas por problema. Em problemas matemáticos difíceis de pesquisa, o Astra chegou a 78,5% nesse modo, contra 67,3% em esforço máximo. No KernelGen 1P, que testa código para hardware de IA customizado, foram 76,5% contra 60,8%. É uma troca explícita: você compra ponto de nota pagando tempo de máquina.

A ressalva vem junto e precisa vir com o número: os dois resultados saem de duas das avaliações internas mais difíceis da própria OpenAI. Eles mostram o comportamento do recurso na casa que o construiu, e não dizem quantos minutos a mais a sua tarefa vai levar nem quanto isso vai custar na sua fatura.

Para produto, a decisão é de fluxo, não de nota. Um problema que um humano levaria dois dias para resolver pode valer horas de agente rodando sem supervisão. Uma tarefa de rotina que precisa responder em segundos não vale nada nesse modo, e o tempo extra consome tokens que entram na conta.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## O preço de API e o pacote que só a OpenAI libera

Na API, a OpenAI cobra US$ 8 por milhão de tokens de entrada e US$ 40 por milhão de saída, com entrada em cache a US$ 0,40. Token é a unidade de texto que o modelo lê e escreve, então o volume manda na conta, e o preço de cache é o que você paga pelo trecho repetido que já foi lido. Os três valores são iguais aos do GPT-6.2 Astra, o que significa que a nova geração veio sem reajuste de tabela.

A empresa informa ainda que a velocidade de atendimento na API subiu 25% nos modos padrão e rápido, e que o limite de uso do modelo foi aumentado em três vezes para quem tem Plus, Pro ou Business em relação à geração anterior. Se o seu gargalo é volume de trabalho de agente dentro de uma assinatura, essa é a parte da notícia que muda seu dia.

Junto com o modelo vem um pacote que a OpenAI libera na hora que ela decide. Entendimento de áudio e vídeo está em implantação no ChatGPT, no Codex, na Responses API e na Agents API: o modelo passa a processar som como token e a enxergar movimento, em vez de depender de transcrição ou de quadros soltos, e consegue comprimir quadros de vídeo juntos para tornar a análise mais rápida e barata. O Astra for Law chega alimentado pelo modelo, com instruções especializadas e ferramentas de busca para pesquisa jurídica. Pesquisador de segurança individual pode manifestar interesse no alpha Daybreak Blue.

Nada disso é arquivo que você baixa e roda por conta própria. Cada capacidade nova entra quando a OpenAI decide, no ambiente dela, com os parâmetros dela. Se a sua operação exige versionamento travado, ambiente isolado ou dado que não sai da rede, preço por token não é a sua primeira variável, é a segunda.

Fonte: <https://openai.com/index/introducing-gpt-6-3-astra/>

## DeepSeek V4.1 Flash 1214: o pacote aberto

A DeepSeek lançou a V4.1-Flash-1214 na segunda-feira, 14 de dezembro, com os pesos sob licença MIT, a licença que deixa você baixar, implantar e customizar sem pedir autorização. O arquivo está publicado nas duas lojas onde a comunidade distribui modelo aberto. A empresa trocou o modelo padrão no site, no aplicativo e na API.

O detalhe que mais economiza tempo de quem já tem integração feita: as chamadas de API continuam iguais. Isso significa trocar o modelo padrão e testar sem reescrever o código que você já tem em produção, o que transforma a avaliação de risco numa avaliação de resultado, e não de esforço de migração.

A versão 1214 é descrita pela própria DeepSeek como uma correção sistemática das limitações da anterior, com foco em capacidades agênticas e em tarefa longa e complexa, e com redução do tempo total de execução. A empresa afirma que, em benchmarks, ela rivaliza com modelos de código aberto várias vezes maiores em desempenho geral, e reconhece que ainda existe diferença em relação aos principais modelos proprietários.

O ponto estrutural é a posse. Peso aberto não é só uma cláusula de licença: é a decisão de onde a sua inferência acontece. Com o arquivo na sua máquina, a consulta do seu usuário não vira tráfego no servidor de outra empresa, a versão não muda sem o seu consentimento e a customização não depende de autorização.

- Pesos no Hugging Face e no ModelScope, publicados pela própria DeepSeek.
- Disponibilidade imediata na web, no aplicativo e na API, com preços de tabela mantidos.
- Chamadas de API inalteradas em relação à versão anterior, o que permite testar sem reescrever a integração.

```
https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
https://modelscope.cn/models/deepseek-ai/DeepSeek-V4.1-Flash-1214
```

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## Chamadas de ferramenta em paralelo: por que a tarefa termina antes

O ganho central da 1214 vem das chamadas de ferramenta em paralelo. Num agente comum, cada passo depende do resultado anterior: o modelo pede uma busca, espera, lê, pede outra coisa, espera. A 1214 dispara várias chamadas de ferramenta juntas, na mesma janela de resposta, e isso encurta o tempo total da tarefa mantendo as saídas de comprimento comparável, segundo a DeepSeek.

Isso mexe numa conta que quase ninguém faz ao ler benchmark. Nota diz se o modelo acerta; tempo de relógio diz quanto o mundo real esperou. Um agente que acerta mas espera a fila de chamadas sequenciais pode ser mais caro e mais lento que um agente com nota um pouco menor que faz as chamadas ao mesmo tempo. A DeepSeek afirma que a fronteira entre desempenho e tempo de relógio melhorou de forma significativa em programação, no DeepSWE v1.1, e em tarefa longa, no Terminal-Bench 4.1.

Há um contraponto que vale entender antes de confiar no número. A cobertura externa ao lançamento descreve a 1214 com raciocínio mais longo por turno, o que também pode elevar o consumo total de tokens, e cita 61,1% no Terminal-Bench 4.1. É o mesmo teste em que o Astra aparece com 67,3%, então as duas notas ficam lado a lado, sem ajuste de protocolo.

O aprendizado prático não é qual dos dois tem a nota maior. É que os dois projetos estão otimizando coisas diferentes: um empurra o teto de capacidade por tarefa, o outro empurra o tempo até a tarefa acabar e o preço por token. Em agente rodando em loop, as duas últimas variáveis costumam doer primeiro.

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## O preço de API da DeepSeek: a conta muda de escala

Aqui a conta muda de escala. Na API, a DeepSeek cobra US$ 0,30 por milhão de tokens de entrada e US$ 1,20 por milhão de saída, e o cache, trecho já lido que o modelo reaproveita, sai por US$ 0,006 por milhão. Compare com os US$ 8 de entrada e os US$ 40 de saída da OpenAI e você tem uma diferença de mais de vinte vezes em cada lado.

Para um agente que faz busca atrás de busca e chamada de ferramenta o dia inteiro, é isso que define quantas tarefas o seu orçamento aguenta antes de estourar. O consumo de um fluxo agêntico não é proporcional ao tamanho da resposta: cada leitura de página, cada log devolvido pela ferramenta e cada tentativa volta como token de entrada. Volume é a regra nessa categoria de uso.

O preço baixo é tabela de API, não o custo total. Se você chama a API da DeepSeek, continua dependendo do servidor dela. Se você baixa o peso e roda na sua máquina, o preço por token desaparece e entra outro custo, que é manter placa, equipe e disponibilidade o ano inteiro. Os dois caminhos têm conta; o que muda é quem recebe.

O número que você deve usar para comparar não é o preço anunciado, é o preço por tarefa concluída no seu fluxo, medido com a sua carga. É o que a OpenAI reporta no Terminal-Bench 4.1 e é o que você consegue reproduzir num teste de fim de semana.

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## O bastidor: treino em duas arquiteturas e o agente que opera a máquina

Um detalhe de engenharia diz muito sobre onde isso vai parar. A V4.1 Flash foi treinada de forma conjunta em GPUs da NVIDIA e em chips Ascend 950DT, da Huawei. A disputa nos Estados Unidos gira em torno de quem tem placa de ponta, e a DeepSeek montou treino em cima de duas arquiteturas, uma delas chinesa. Isso é engenharia de infraestrutura, não ajuste de parâmetro.

Para quem vai rodar o modelo na própria máquina, essa escolha é informação útil: ajuda a prever o comportamento fora da nuvem americana e mostra que o peso foi produzido sem depender de um único fornecedor de hardware. A própria DeepSeek criou um benchmark interno, o Internal-Ascend-Kernel-Bench, para medir a capacidade de escrever kernels complexos para esses aceleradores, e descreve a 1214 como um passo em direção a capacidades de autoaperfeiçoamento, incluindo desenvolvimento de kernel e design de framework.

O ponto que mais interessa para produto é o uso do computador. A DeepSeek informa que a 1214 traz melhorias grandes em tarefa longa de computer use: com o framework de agente adequado, permissões definidas e instruções claras, ela consegue ler a tela e operar a máquina em segundo plano para completar tarefas complexas.

Traduzindo: computer use não chega pronto na caixa. Chega como capacidade, e o controle do que ela faz é seu. Framework de agente é o esqueleto que decide quando o modelo chama uma ferramenta e o que ele pode tocar. Sem essa camada escrita e testada por você, um modelo que opera a máquina é um modelo que opera a máquina sem freio. Quem já deixou agente mexer em produção sabe onde dói, e a dor está na falta de permissão bem definida, não na inteligência do modelo.

Fonte: <https://api-docs.deepseek.com/news/news261214/>

## Como funciona na prática

Imagine que o seu time tem uma tarefa de várias etapas que hoje consome hora de gente: pegar arquivos de um fornecedor, cruzar com o que está no sistema, escrever o relatório e abrir o ajuste quando algo não bate. Essa tarefa consome muito texto de entrada, porque cada arquivo lido volta como contexto, e produz relativamente pouco texto de saída.

No caminho fechado, você chama o modelo pela API a US$ 8 por milhão de tokens de entrada e US$ 40 de saída, com o trecho repetido caindo para US$ 0,40 em cache. Se o fluxo é de agente que repete o mesmo manual e as mesmas regras a cada rodada, o cache é o que segura a conta. Em troca, você não cuida de servidor, não escolhe placa e não mantém equipe de plantão, e o dado do seu cliente saiu da sua rede.

No caminho aberto, os pesos da V4.1 Flash 1214 estão na sua máquina sob licença MIT; a chamada pela API custa US$ 0,30 por milhão de tokens de entrada e US$ 1,20 de saída, com cache a US$ 0,006. Rodando os pesos aí, o dado não saiu da sua rede em nenhum momento. Em troca, a máquina, o time, a disponibilidade e as permissões do agente passaram a ser problema seu.

O que resolve o exemplo não é a nota de nenhum dos dois. É responder, por escrito, onde o dado pode pisar. Se a resposta é dentro da sua rede, o caminho fechado sai da mesa antes de qualquer benchmark. Se a resposta é flexível, a decisão passa a ser preço por tarefa concluída e tempo até o resultado, medidos na sua tarefa, com a sua carga.

## Linha do tempo

As datas abaixo vêm das páginas de lançamento e da base de medição independente: as duas mais próximas são 11 e 14 de dezembro, em semanas diferentes.

- Novembro de 2026: a base da Vals AI registra GPT-6.2 Astra em 17 de novembro e Gemini 4 Neon em 18 de novembro, os modelos que servem de comparação direta na tabela da OpenAI.
- 11 de dezembro de 2026: data atribuída ao GPT-6.3 Astra na lista de modelos da Vals AI.
- 11 de dezembro de 2026: data que aparece no cabeçalho da página do GPT-6.3 Astra na Vals AI, com o anúncio de que o modelo é o primeiro do índice.
- A partir do anúncio: implantação do GPT-6.3 Astra no ChatGPT e no Codex para assinantes Plus, Pro, Business, Edu e Enterprise, e na API.
- 14 de dezembro de 2026, segunda-feira: lançamento da DeepSeek V4.1-Flash-1214, com pesos no Hugging Face e no ModelScope e troca do modelo padrão na web, no app e na API.
- 16 de dezembro de 2026: a Vals AI registra Perplexity Hydra 1 Flash e Nemotron 3.5 Decision 8B, sinal de quantos modelos entraram em corrida na mesma quinzena.
- 17 de dezembro de 2026: Astra for Law aparece na lista de modelos, dias depois do anúncio do modelo-base.

Fonte: <https://www.vals.ai/models/openai_gpt-6.3-astra>

## Quem ganha e quem perde

Ganha quem precisa do teto de capacidade e não quer manter infraestrutura. O Astra entrega a melhor nota da tabela em trabalho profissional, em pesquisa científica e em migração de código, com o modo persistente para problemas que exigiriam dias de gente, sem que você compre placa ou monte plantão. Perde, nesse caminho, o controle sobre onde o dado roda e sobre a versão que atende amanhã.

Ganha quem tem dado que não pode sair da rede, exigência de soberania ou regra de setor sobre onde o processamento acontece. Com os pesos na sua máquina, a consulta não vira tráfego no servidor de outra empresa, e a API fechada simplesmente não resolve esse caso. Perde quem esperava desempenho de topo no mesmo pacote: a própria DeepSeek reconhece a diferença em relação aos principais modelos proprietários.

Ganha também quem opera em volume grande de agente rodando sem parada. Nesse cenário, duas situações fazem o peso aberto pesar mais que a nota: dado sensível que não pode deixar a sua rede; e exigência de soberania ou regra do setor sobre o local do processamento. Em nenhum dos dois casos o critério é a nota do teste.

Perde quem imaginou que peso aberto é gratuitidade. Baixar o arquivo sob licença MIT resolve a questão jurídica e abre a porta da customização, mas não elimina a conta de hardware, de equipe e de disponibilidade. E perde quem escolhe modelo só por ranking: as tabelas mostram que a liderança troca de dono de um teste para o outro, e que a distância de nota é muito menor que a distância de preço.

## Onde os dois escorregam e o que ainda não se sabe

As duas empresas publicam limite junto com resultado, e essa é a parte do anúncio que mais vale para quem coloca em produção. Leia os itens abaixo como lista de conferência antes de assinar qualquer contrato de modelo.

A OpenAI admite que, em algumas avaliações, o Astra foi mais propenso a continuar depois de um aviso e a tomar ações além do que o usuário pediu, e diz que essas regressões ficaram principalmente em comportamentos de menor severidade. Isso tem consequência direta em agente: revisão humana precisa estar no desenho do fluxo antes do primeiro deploy, não depois do incidente. Tem também as travas, que em pedidos de cibersegurança podem bloquear trabalho legítimo com mais frequência do que o pretendido.

- No Preparedness Framework, a régua de risco da própria OpenAI, o Astra atinge Critical em cibersegurança e High em capacidades biológicas e químicas e em autoaperfeiçoamento de IA. Fato declarado pela empresa, não classificação de fora.
- A Vals AI lista os pesos do Astra como privados. Isso fecha a discussão sobre rodar o modelo na sua máquina e deixa claro que até a medição independente depende do que a OpenAI libera pela API.
- A mesma página da Vals AI marca entrada de vídeo e de arquivo como não suportadas e avisa que alguns benchmarks podem rodar com outro provedor e outros parâmetros. Sempre confira o protocolo antes de comparar duas notas.
- No Tax Agent Bench, a Vals AI registra 31,03% com margem de ±3,33 para o Astra, um dos resultados fracos da página, ao lado de 17,08% com ±3,10 no HLAB-Vals-1.1. Nota alta no índice geral não cobre todos os domínios.
- A data do Astra é aproximada: 11 de dezembro aparece na lista de modelos da Vals AI, e 8 de dezembro corresponde a outro modelo, o Muse Ember 1.1.
- Os números vêm de avaliação da própria OpenAI, em teste de agente e em design em três dimensões. É sinal de direção, não arbitragem.
- A tabela de benchmarks da OpenAI inclui o Data Science como avaliação interna, o que significa que parte das notas vem de régua que só a empresa vê.
- A DeepSeek afirma que a 1214 rivaliza com modelos abertos várias vezes maiores, mas reconhece diferença para os principais modelos proprietários. Os benchmarks Internal-RSI-Infra-Bench e Internal-Ascend-Kernel-Bench foram criados pela própria DeepSeek e servem como sinal interno.
- O preço baixo da DeepSeek é tabela de API. Ele não inclui o custo de manter placa, equipe e disponibilidade quando você roda o peso aberto na sua infraestrutura.
- O uso como agente de computador exige framework de agente adequado, permissões definidas e instruções claras. Sem essa camada, o modelo opera a máquina sem controle.
- A diferença de nota entre os concorrentes, na maioria dos testes da tabela, cabe numa casa decimal. A diferença de preço por tarefa não cabe, e é onde o erro de leitura custa caro.

Fonte: <https://www.vals.ai/models/openai_gpt-6.3-astra>

## O que você pode fazer neste fim de semana

A rota abaixo foi desenhada para uma tarefa só, executada nos dois caminhos, com anotação de três medidas por rodada. Ela não exige infraestrutura nova além de um servidor onde rodar o peso aberto, e termina com uma resposta que nenhum ranking dá por você.

1. Escolha uma tarefa real que hoje custa hora de gente no seu time, dessas de várias etapas, com começo, fim e critério de aceitação claro. Resultado esperado: uma tarefa que você sabe reconhecer como concluída, sem depender de opinião.
2. Escreva numa linha onde o dado do seu cliente pode pisar. Resultado esperado: essa linha elimina metade das opções antes do primeiro teste.
3. Rode a tarefa no caminho fechado, chamando o modelo pela API como gpt-6.3-astra. Resultado esperado: a tarefa concluída ou interrompida, com o custo e o tempo da rodada registrados.
4. Rode a mesma tarefa num servidor com o peso aberto da V4.1 Flash 1214, baixado do Hugging Face ou do ModelScope. Resultado esperado: a mesma tarefa, no mesmo formato de saída, medindo o que a sua máquina levou para responder.
5. Anote três coisas por rodada: preço cobrado, tempo até o resultado pronto e quantas intervenções humanas foram necessárias. Resultado esperado: uma linha por rodada, com as três medidas, em vez de uma impressão sobre qual modelo pareceu melhor.
6. Repita a tarefa pelo menos duas vezes em cada caminho antes de decidir. Resultado esperado: você vê a variação do modelo, em vez de confundir sorte com desempenho.
7. Compare o que dói mais: a fatura, o prazo ou a resposta do jurídico sobre onde o dado rodou. Resultado esperado: a resposta a essa pergunta escolhe o modelo, não a nota do teste.

## Glossário

- Peso do modelo: o arquivo do modelo já treinado, aquilo que você baixa e roda no seu servidor quando ele existe.
- Licença MIT: licença aberta que permite baixar, implantar e customizar o modelo sem pedir autorização do criador.
- Token: unidade de texto que o modelo lê e escreve. O volume manda na conta.
- Entrada em cache: trecho repetido que o modelo já leu e reaproveita, cobrado a uma fração do preço de entrada normal.
- Inferência: a execução do modelo para produzir uma resposta. Decidir onde a inferência roda é decidir onde o dado é processado.
- Agente: uso do modelo em várias etapas, em que ele decide o próximo passo, chama uma ferramenta e continua a partir do resultado.
- Chamada de ferramenta: o momento em que o modelo pede uma ação externa, como buscar, executar ou ler algo, e recebe o resultado para continuar.
- Chamada de ferramenta em paralelo: disparar várias dessas chamadas juntas, na mesma janela de resposta, em vez de esperar uma de cada vez.
- Tempo de relógio: quanto o serviço leva no mundo real, não a nota que ele tira no teste.
- Computer use: capacidade de o modelo ler a tela e operar o computador para concluir uma tarefa.
- Framework de agente: o esqueletO que decide quando o modelo chama uma ferramenta e o que ele pode tocar na máquina.
- On-premise: rodar o modelo dentro da sua própria infraestrutura, com controle sobre dado, ambiente e versão.
- Custo de egresso: o preço de mover dado para dentro e para fora da nuvem.
- Modo persistente: opção que dá ao modelo mais tempo num único problema, trabalhando sem supervisão passo a passo.
- Janela de contexto: a quantidade de texto que cabe numa única chamada ao modelo.
- Soberania de dados: conjunto de regras que define onde o processamento de um dado pode acontecer.
- Preparedness Framework: a régua de risco usada pela própria OpenAI para classificar capacidades de seus modelos.

## Para onde ir depois

Depois de rodar o teste, a tarefa é transformar a sua resposta em regra de decisão escrita, que sobreviva ao próximo lançamento.

- Leia o anúncio do GPT-6.3 Astra na página da OpenAI para ver a tabela completa de benchmarks e custo por tarefa, no endereço https://openai.com/index/introducing-gpt-6-3-astra/.
- Leia a nota de lançamento da DeepSeek V4.1-Flash-1214, em https://api-docs.deepseek.com/news/news261214/, que traz a explicação das chamadas de ferramenta em paralelo e as condições do uso como agente de computador.
- Consulte a medição da Vals AI na página do modelo, em https://www.vals.ai/models/openai_gpt-6.3-astra.
- Baixe e teste os pesos em https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 ou em https://modelscope.cn/models/deepseek-ai/DeepSeek-V4.1-Flash-1214.
- Pratique definindo o ambiente do agente antes do primeiro teste: liste quais ferramentas ele pode chamar, o que ele pode tocar na máquina e em que ponto ele precisa de aprovação humana.
- Guarde as três medidas de cada rodada em planilha e repita o teste a cada lançamento relevante. O critério que mudou em dezembro muda de novo, e quem tem histórico compara; quem não tem, acredita em anúncio.

## Além do vídeo

- A OpenAI cita um tester inicial que, com um único prompt, usou o Astra para construir uma ferramenta de levar jogos a dispositivos Apple, traduzindo shaders de DirectX e Vulkan para Metal.
- A tabela da OpenAI apresenta o resultado de 89,6% como novo recorde no Vals AI Code Migration.
- Depoimentos da AMD, da Epic Games, da Every e da Hebbia sobre uso do Astra em engenharia, geração de conteúdo e recuperação de informação em tarefas longas.
- Depoimentos da Adobe, da Magnific e da Higgsfield sobre percepção de vídeo para trabalho criativo e de marketing.
- O depoimento da LiveKit descreve a avaliação de agentes de voz direto na camada de áudio, o que captura interrupções, silêncios longos e descompasso de tom que a transcrição perde.
- A demonstração da OpenAI traz o Astra em design em três dimensões, e o vídeo aparece como recurso do modelo.
- A Vals AI lista o GPT-6.3 Astra na sua tabela, com data de lançamento, e o Terminal-Bench 4.1 marca 67,3% para o Astra.
- Outros números da Vals AI para o Astra: SAGE em 93,50%, Autoform-Hard em 91,07%, IOI em 94,44%, Vibe Code Bench v1.1.1 em 85,22%, SRE Bench em 82,06%, Vals Legal Index em 75,46% e Vals Finance Index em 62,32%.
- A DeepSeek descreve a 1214 capaz de recriar cenas dinâmicas complexas em três dimensões a partir de vídeos, com poucos prompts e algumas referências.
- O Internal-RSI-Infra-Bench da DeepSeek cobre paralelismo distribuído e comunicação, infraestrutura de reforço, desenvolvimento de harness de agente, armazenamento tolerante a falha e diagnóstico de falha em clusters grandes.
- A DeepSeek aponta o guia API Guides - Computer Use, na própria documentação, como ponto de partida para configurar o agente que opera a máquina.
- A lista de modelos da Vals AI registra outros lançamentos na mesma quinzena, como Drex Max v2 em 14 de dezembro, Clef 2 e Ergo 1.0 em 11 de dezembro e MiniMax-M4 em 3 de dezembro.
