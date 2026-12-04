# Modelo de 35B com 3B ativos roda em uma GPU após quantizar

_2026-12-04 · noticia_

Esta apostila explica o Qwen4-35B-A3B, modelo da Qwen com pesos abertos sob licença Apache 2.0, anunciado em 4 de dezembro de 2026. Você vai entender o que significam os 35 bilhões de parâmetros totais e os 3 bilhões ativos, por que a quantização aparece como condição para rodar o modelo em uma GPU e o que as comparações divulgadas querem dizer. Ao final, saberá onde acessar o modelo e como testar a versão quantizada no seu equipamento antes de qualquer decisão de compra ou implantação.

## O fato

Em 4 de dezembro de 2026, a conta oficial da Qwen (@Alibaba_Qwen) anunciou no X o Qwen4-35B-A3B. Segundo a publicação, o modelo tem pesos abertos (open-weight), sob licença Apache 2.0, e é descrito como um modelo multimodal nativo com arquitetura MoE, de 35 bilhões de parâmetros no total e 3 bilhões ativados, com contexto nativo de 1 milhão de tokens.

A mesma publicação diz que o modelo supera o Qwen3.8-27B denso, que iguala o Qwen3.8-Flash-Next com cerca de um terço do tamanho e que tem capacidades de agente aprimoradas para tarefas profissionais. Também afirma que o modelo roda em uma única GPU quando quantizado. Em uma publicação seguinte, a Qwen informou que a API do modelo já estava disponível na Qwen Cloud.

## Por que isso importa

Um modelo de linguagem é, na prática, um conjunto muito grande de pesos numéricos, chamados parâmetros. Quanto mais parâmetros, maior a memória necessária para carregar o modelo e maior o custo para servi-lo. Por isso, o tamanho em parâmetros é o primeiro dado que quem planeja infraestrutura olha.

Pesos abertos significam que você pode baixar o modelo e executá-lo na sua própria máquina ou servidor, em vez de depender só de uma API externa. Isso muda a decisão: além de avaliar a qualidade, você passa a avaliar memória, GPU e a forma de distribuição. Um modelo grande só é útil para sua equipe se couber no equipamento disponível.

## Arquitetura MoE: 35 bilhões no total, 3 bilhões ativos

![Os 35 bilhões de parâmetros do total contra os 3 bilhões ativados por vez.](figuras/03-arquitetura-moe-35-bilhoes-no-total-3-bi.png)

_Os 35 bilhões de parâmetros do total contra os 3 bilhões ativados por vez._

MoE significa mixture of experts, ou mistura de especialistas. Em vez de usar a rede inteira para cada token de entrada, o modelo ativa apenas uma parte dela. No Qwen4-35B-A3B, são 35 bilhões de parâmetros no total, mas 3 bilhões ativados por vez. O nome do modelo, A3B, reflete essa separação entre total e ativo.

A separação ajuda no custo de cálculo por passo, mas não reduz a memória necessária para guardar o modelo. Os 35 bilhões de parâmetros precisam estar disponíveis para o modelo funcionar, mesmo que só uma parte seja usada de cada vez. Essa é a armadilha mais comum: ler '3B ativos' como se o modelo coubesse no equipamento de um modelo de 3 bilhões.

## Multimodal e contexto de 1 milhão de tokens

Multimodal nativo significa que o modelo foi concebido para trabalhar com mais de um tipo de dado, e não que recebeu essa capacidade depois, como um complemento. O anúncio apresenta o Qwen4-35B-A3B dessa forma, sem detalhar aqui tarefas específicas além das que aparecem nas outras seções.

Um token é uma unidade de texto usada pelo modelo, que pode ser uma palavra inteira, parte de uma palavra ou um sinal de pontuação. O contexto de 1 milhão de tokens é o limite de entrada anunciado: cabe, em uma única conversa ou consulta, um volume grande de texto, como documentos longos. Esse número indica o limite, não a qualidade das respostas com textos desse tamanho. Para saber se o modelo responde bem no seu caso, é preciso testar com os seus documentos.

## Quantização: a condição para rodar em uma GPU

Quantização é a redução da precisão numérica dos pesos do modelo, por exemplo, guardando cada número com menos bits. O resultado ocupa menos memória e pode caber em um equipamento que não suportaria a versão original. Em troca, pode haver alguma perda de qualidade, que precisa ser verificada no seu uso.

A publicação da Qwen associa a execução em uma única GPU à versão quantizada do modelo. Ou seja, a condição de GPU única está ligada à quantização, e não aos pesos originais. Para quem vai implantar, isso muda a ordem do planejamento: primeiro se escolhe a variante quantizada que será de fato usada e só depois se avalia o hardware para ela.

## Licença Apache 2.0 e pesos abertos

O anúncio informa que o Qwen4-35B-A3B é open-weight sob Apache 2.0. Apache 2.0 é uma licença de software permissiva, que em geral permite uso, modificação e distribuição, com regras de atribuição e de aviso que estão no texto da própria licença. Quem avalia adoção ou redistribuição deve ler o texto completo, e não apenas o nome da licença.

A licença trata de direitos de uso e distribuição. Ela não muda a exigência de memória nem a condição de execução em GPU única, que continuam ligadas à versão quantizada. Licença aberta e equipamento adequado são duas decisões separadas.

## Capacidades de agentes e casos de uso

![Cenários citados para agentes: documentos longos, bases corporativas e borda (edge).](figuras/07-capacidades-de-agentes-e-casos-de-uso.png)

_Cenários citados para agentes: documentos longos, bases corporativas e borda (edge)._

Um agente é um sistema que recebe uma tarefa, decide etapas e usa ferramentas ou informações para executá-la. A publicação diz que o Qwen4-35B-A3B tem capacidades de agente aprimoradas para tarefas profissionais, e cita como cenários práticos a análise de documentos longos, as bases de conhecimento corporativas e a implantação na borda (edge).

Implantação na borda significa rodar o modelo perto de onde os dados são gerados, em um equipamento local ou de filial, e não em um grande data center. Esses cenários são o foco declarado pelo fabricante. Eles indicam para que o modelo foi pensado, mas não são resultados medidos nessas situações. Para saber se ele serve à sua tarefa, teste com um caso real.

## Comparações divulgadas

O anúncio compara o Qwen4-35B-A3B a dois modelos da própria Qwen. Ele diz que supera o Qwen3.8-27B denso, ou seja, um modelo em que todos os parâmetros são usados em cada passo. Também diz que iguala o Qwen3.8-Flash-Next com cerca de um terço do tamanho.

São alegações do fabricante, e servem para mostrar o posicionamento divulgado. Não substituem um teste no seu fluxo de trabalho. Quando você comparar modelos, use as suas próprias tarefas, com a versão que pretende operar, e registre a qualidade das respostas e o tempo de execução.

## Os números

Os números abaixo são os que o anúncio traz. Cada um deve ser lido com o que mede e com o que não permite concluir sozinho.

- 35 bilhões de parâmetros no total: tamanho da rede inteira. Define a memória necessária para guardar o modelo, e não a quantidade de cálculo usada a cada passo.
- 3 bilhões de parâmetros ativados: parte da rede usada por vez, segundo a arquitetura MoE. Ajuda a entender o custo de cálculo, mas não substitui a conta de memória.
- 1 milhão de tokens de contexto nativo: limite de entrada anunciado. Não garante qualidade em todos os textos desse tamanho.
- Cerca de um terço do tamanho: referência de comparação com o Qwen3.8-Flash-Next, citada pelo fabricante. Vale como posicionamento divulgado, não como medida de desempenho no seu caso.
- Quantizado para uma GPU: a publicação associa a execução em GPU única à versão quantizada. Sem quantização, a condição não se aplica.

## O que muda para você

Se você administra inferência local ou avalia implantação, a mudança prática é começar pela versão que vai rodar. Exemplo: Imagine que você administra um servidor interno e quer um assistente para ler contratos longos. Antes de cotar uma máquina, escolha a versão quantizada que pretende usar, teste essa versão no servidor atual e só então decida se precisa de mais hardware.

Se você só quer usar o modelo, a API já estava no ar na Qwen Cloud segundo a publicação. Nesse caso, a conta de memória e de GPU fica com o fornecedor, e a decisão passa a ser de custo, latência e qualidade para a sua tarefa.

## Onde acessar o modelo

A publicação indica a página do modelo no Hugging Face e no ModelScope, duas plataformas onde os pesos ficam disponíveis. Para execução local, a Unsloth publicou versões GGUF do modelo, no repositório unsloth/Qwen4-35B-A3B-GGUF, no Hugging Face, para quem quer rodar o Qwen4 35B no próprio computador.

A API do modelo, segundo a Qwen, está disponível na Qwen Cloud, em qwencloud.com, na seção de modelos do Qwen4. Escolha a forma de acesso antes de começar: API para testar sem infraestrutura, ou pesos locais para controlar o equipamento e os dados.

## O que fazer hoje

1. Escolha a versão quantizada que vai testar. Onde: o repositório unsloth/Qwen4-35B-A3B-GGUF no Hugging Face. Resultado esperado: você tem o nome exato do arquivo GGUF que pretende carregar.
2. Confira o equipamento para essa versão. Onde: no seu computador ou servidor, verifique a memória da GPU disponível. Resultado esperado: você sabe se o arquivo escolhido cabe no equipamento antes de baixar o modelo inteiro.
3. Teste com a sua tarefa real. Onde: no ambiente que você vai usar em produção. Resultado esperado: você registra se as respostas atendem ao seu caso e quanto tempo levam.
4. Só depois de testar, compare com a alternativa. Onde: na sua planilha de decisão, com custo de hardware e de API. Resultado esperado: a decisão de implantar ou usar API se baseia nos seus números, e não só nos do anúncio.

## O que conferir

As comparações e os números são alegações do fabricante. Confirme com o seu teste antes de tomar uma decisão.

A condição de execução em uma única GPU vale para a versão quantizada. Não presuma que a versão original tem o mesmo encaixe no seu equipamento.

O contexto de 1 milhão de tokens é um limite de entrada. Ele não garante que o modelo responda bem em todo o volume. Em documentos jurídicos, financeiros ou de saúde, a revisão humana continua necessária.

Leia a licença Apache 2.0 no texto completo antes de distribuir o modelo ou um derivado dele.

Separe fato de hipótese. Fatos do anúncio: 35 bilhões de parâmetros no total, 3 bilhões ativados, contexto de 1 milhão de tokens, licença Apache 2.0 e a condição de GPU única com quantização. Hipótese: que o seu caso de uso terá a mesma qualidade. Esta só se confirma com teste.

- As comparações e os números são alegações do fabricante. Confirme com o seu teste antes de tomar uma decisão.
- A condição de execução em uma única GPU vale para a versão quantizada. Não presuma que a versão original tem o mesmo encaixe no seu equipamento.
- O contexto de 1 milhão de tokens é um limite de entrada. Ele não garante que o modelo responda bem em todo o volume. Em documentos jurídicos, financeiros ou de saúde, a revisão humana continua necessária.
- Leia a licença Apache 2.0 no texto completo antes de distribuir o modelo ou um derivado dele.
- Separe fato de hipótese. Fatos do anúncio: 35 bilhões de parâmetros no total, 3 bilhões ativados, contexto de 1 milhão de tokens, licença Apache 2.0 e a condição de GPU única com quantização. Hipótese: que o seu caso de uso terá a mesma qualidade. Esta só se confirma com teste.

## Glossário

- Parâmetro: cada número ajustado durante o treinamento de um modelo. O total de parâmetros dá uma ideia do tamanho da rede.
- MoE (mixture of experts): arquitetura em que a rede é dividida em especialistas e apenas parte deles é ativada a cada token.
- Parâmetros ativados: a parte da rede usada em cada passo de cálculo, no caso do Qwen4-35B-A3B, 3 bilhões.
- Quantização: redução da precisão numérica dos pesos para ocupar menos memória, com possível perda de qualidade.
- Token: unidade de texto que o modelo processa, que pode ser uma palavra, parte de palavra ou pontuação.
- Contexto: quantidade de texto que o modelo consegue considerar em uma única consulta.
- Multimodal: capacidade de trabalhar com mais de um tipo de dado na mesma arquitetura.
- Pesos abertos (open-weight): modelo cujos pesos podem ser baixados e executados por quem tem acesso a eles, sob os termos da licença.
- Apache 2.0: licença de software permissiva, com regras de uso, distribuição e atribuição que estão no texto completo.
- GGUF: formato de arquivo usado para executar modelos localmente, em especial com ferramentas de inferência de código aberto.
- GPU: placa de processamento gráfico, muito usada para executar modelos de IA.
- Agente: sistema que executa uma tarefa em etapas, decidindo ações e usando ferramentas ou informações.
- Denso: modelo em que todos os parâmetros são usados em cada passo, em oposição ao MoE.

## Para onde ir depois

- Baixe a versão quantizada escolhida e teste-a no equipamento de destino com a sua tarefa real.
- Compare os resultados com a API da Qwen Cloud, se o seu caso aceitar uso externo.
- Leia o texto completo da licença Apache 2.0 antes de distribuir o modelo ou derivados.
- Registre tempo de resposta, memória usada e qualidade das respostas, para decidir com dados seus.
