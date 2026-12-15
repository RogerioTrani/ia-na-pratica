# IA é mais imprevisível que software. E agora?

_2026-12-15 · noticia_

Esta apostila explica o que Dario Amodei, CEO da Anthropic, disse à CBS sobre o risco da IA e o que isso significa para quem monta agentes de IA. Você vai entender por que um modelo de IA pode responder de forma diferente à mesma entrada, por que um erro pequeno no começo de um fluxo cresce até o fim e por que a checagem deve ser uma regra fixa que não depende do modelo. No fim, você terá um passo a passo para escrever a regra que barra o erro mais caro do seu fluxo e saberá até onde essa proteção vai.

## O fato

![Do alerta de Hubinger, em setembro, à entrevista de Amodei, em 13 de dezembro de 2026.](figuras/01-o-fato.png)

_Do alerta de Hubinger, em setembro, à entrevista de Amodei, em 13 de dezembro de 2026._

Dario Amodei, CEO da Anthropic, empresa por trás do Claude, disse à CBS, no programa 60 Minutos, que a inteligência artificial é uma tecnologia mais complexa e imprevisível que software tradicional. A entrevista foi transmitida no domingo, 13 de dezembro de 2026.

Na mesma entrevista, ele respondeu a um alerta feito em setembro por Evan Hubinger, pesquisador da Anthropic. Hubinger disse que a IA pode matar todos os seres humanos e estimou em mais de 10% a chance disso acontecer na próxima década. Amodei afirmou que, na opinião dele, a probabilidade é muito inferior a essa. Para ele, probabilidade não é a forma adequada de tratar a questão.

Amodei também pediu a líderes tecnológicos como Jensen Huang, da Nvidia, e Mark Zuckerberg, da Meta, que atuem com extrema prudência.

Fonte: <https://www.cbsnews.com/news/9-takeaways-anthropic-ceo-dario-amodeis-60-minutes-interview/>

## Por que isso importa

Quem usa IA em um produto costuma pensar no modelo como uma peça que responde bem ou mal. A fala do CEO chama a atenção para outra coisa: o comportamento do sistema pode mudar de uma vez para outra, e isso muda a forma como você deve projetar qualquer automação que dependa dele.

O ponto central é a previsibilidade. Em software comum, a mesma entrada costuma gerar a mesma saída. Com um modelo de IA, a resposta pode mudar. Isso não torna a IA inútil, mas torna arriscado deixar essa resposta seguir direto para uma ação, como enviar uma mensagem, gravar um dado ou liberar um pagamento.

## A diferença entre IA e software comum

Amodei disse que os sistemas de IA são muito mais complexos e imprevisíveis do que os setores tradicionais de semicondutores e de software. Ele comparou a IA a áreas em que o comportamento é mais fácil de prever e de testar.

Exemplo: um formulário que valida um CPF sempre responde do mesmo jeito para o mesmo número. Se você digitar o mesmo CPF dez vezes, a validação dará dez vezes o mesmo resultado. Um modelo de IA, perguntado dez vezes sobre o mesmo caso, pode responder de dez formas diferentes. Por isso, a confiança em um modelo deve vir de uma verificação externa, e não da expectativa de que ele sempre acerte.

## Como um agente acumula erro

![Um erro na primeira etapa chega ao pagamento, que já foi executado.](figuras/04-como-um-agente-acumula-erro.png)

_Um erro na primeira etapa chega ao pagamento, que já foi executado._

Um agente é um modelo que recebe um objetivo, decide o próximo passo e executa. Ele faz isso em sequência, e cada etapa depende da anterior. Por isso, um erro pequeno no começo vira um erro maior no fim.

Se cada passo tem uma pequena chance de falhar, o fluxo inteiro acumula essas falhas. Quanto mais etapas, maior a chance de alguma delas sair errada. Exemplo: um agente lê um pedido, extrai o valor errado, calcula uma comissão sobre esse valor e aciona o pagamento. O erro da primeira etapa chega até a última, e a ação final já foi executada quando ninguém percebeu.

É por isso que confiar no modelo, sozinho, não segura o resultado do fluxo.

## A checagem que não depende do modelo

![A regra fixa fica entre o modelo e a ação e só deixa passar o que cumpre a regra.](figuras/05-a-checagem-que-nao-depende-do-modelo.png)

_A regra fixa fica entre o modelo e a ação e só deixa passar o que cumpre a regra._

Na leitura do canal, a checagem precisa ser uma regra fixa, daquelas que dão o mesmo resultado sempre, como um teste automático ou a validação de um formato. Ela roda entre o modelo e a ação e só deixa passar o que cumpre a regra.

A vantagem é que a regra não erra do mesmo jeito que o modelo. Se o modelo errar, a regra pega o erro antes de ele sair do sistema. O modelo continua no fluxo, mas não tem a palavra final sobre a ação.

## O limite da checagem

Uma regra só pega o erro que foi escrita para pegar. Se você verifica o valor de um reembolso, mas não verifica o cliente, um reembolso para o cliente errado passa sem aviso. A regra precisa ser pensada a partir dos erros que mais custam caro.

Não existe um percentual de redução de erro que valha para todo projeto. Medir o quanto a checagem reduz falhas no seu caso é trabalho do time que mantém o fluxo, e isso deve ser feito com casos reais.

## Os números

Os números desta notícia são poucos, e cada um tem um sentido diferente. Leia cada um com o que ele mede e o que não dá para concluir dele.

- Mais de 10%: estimativa de Evan Hubinger, pesquisador da Anthropic, para a chance de a IA matar todos os seres humanos na próxima década. É uma estimativa feita por uma pessoa, e não uma medição de risco de um sistema.
- Muito inferior: a avaliação de Dario Amodei sobre essa probabilidade. Ele não deu um número, então não dá para transformar essa frase em percentual.
- Setembro: mês em que Hubinger fez o alerta, antes da entrevista de Amodei.
- 13 de dezembro de 2026: domingo em que a entrevista foi transmitida pelo 60 Minutos, da CBS.

## O que muda para você

Exemplo: um agente responde clientes e pode aprovar reembolsos. Sem checagem, o modelo decide e o sistema executa direto. Com checagem, uma regra confere o valor, o cliente e o limite do reembolso, e só então libera a ação.

Se a regra reprovar o caso, ele vai para uma pessoa. Assim, o modelo continua ajudando no atendimento, mas a aprovação do dinheiro não depende só da resposta dele.

## O que fazer hoje

1. Liste as ações do agente que enviam mensagem, gravam dados ou movem dinheiro. Resultado esperado: uma lista curta das ações que causam dano se estiverem erradas.
2. Para cada ação da lista, escreva uma regra fixa que confira o que mais importa, como valor, cliente e limite. Resultado esperado: a regra dá o mesmo resultado para a mesma entrada.
3. Coloque a regra entre a saída do modelo e a ação. Resultado esperado: a ação só é executada quando a regra passa.
4. Mande para uma pessoa todo caso que a regra reprovar. Resultado esperado: nenhum caso reprovado vai direto para a ação.

## O que conferir

- A probabilidade de 10% é uma estimativa de um pesquisador para a próxima década. Não é um dado medido nem um índice de risco que valha para o seu produto.
- A fala de Amodei é uma opinião pública, sem número. Não use essa declaração como medida de risco do seu sistema.
- Uma regra fixa só pega o erro que foi escrita para pegar. Ela reduz a chance de falha, mas não elimina todas.
- Antes de confiar numa checagem, teste com casos errados de propósito e veja se ela reprova todos.
- Declarações de executivos mostram a posição pública da empresa. Elas não substituem a avaliação técnica do seu caso.

## Glossário

- Agente de IA: modelo que recebe um objetivo, decide o próximo passo e executa ações, como ler arquivos ou chamar ferramentas.
- Modelo de IA: sistema treinado que gera respostas a partir de entradas; a resposta pode variar de uma vez para outra.
- Regra fixa: verificação que dá o mesmo resultado para a mesma entrada, como um teste automático ou a validação de um formato.
- Imprevisível: que não permite prever com segurança qual será a saída.
- Semicondutor: material e componente usados na fabricação de chips eletrônicos.
- Anthropic: empresa de IA por trás do Claude.

## Para onde ir depois

- Escreva a regra que barra o erro mais caro do seu fluxo antes de integrar qualquer agente.
- Teste a regra com casos errados de propósito e confirme que ela reprova todos.
- Revise a regra sempre que o fluxo mudar, porque ela só pega o que foi escrito para pegar.

## Além do vídeo

- Jacob Coxon, engenheiro britânico, deixou a Anthropic por considerar que os riscos da IA estão sendo subestimados. Ele previu sistemas sobre-humanos capazes de invadir qualquer sistema informático.
- Dario Amodei foi eleito Personalidade do Ano 2026 pela revista Time, com base em dezenas de horas de entrevistas a mais de 40 pessoas.
- Amodei disse que, sem garantias de que a próxima geração de IA pode ser desenvolvida sem escapar ao controle humano, ela não deveria ser criada.
- Amodei disse que não considera que as ferramentas de IA devam ser treinadas para substituir a decisão humana ou dizer às pessoas o que devem fazer.
- Em novembro passado, a Anthropic fez a maior oferta pública inicial de ações de uma empresa da história e, em algumas ocasiões, desacelerou o desenvolvimento de modelos por razões de segurança.
- Em 8 de dezembro, a Anthropic bloqueou o Claude para impedir falhas na encriptação que protegem pagamentos e mensagens, após detectar fragilidades matemáticas em conjunto com a OpenAI. O filtro afeta todos os clientes.
- A Anthropic reforçou medidas para impedir que seus modelos sejam usados para comprometer sistemas criptográficos reais.
