# DeepSeek condiciona pesos abertos a teste de risco

_2026-12-04 · noticia_

Esta apostila explica o anúncio da DeepSeek de que pode deixar de liberar todos os seus modelos abertos, o motivo citado (segurança, incluindo ataques cibernéticos) e a condição para liberar um modelo no nível de fronteira. Você vai entender o que são pesos abertos e por que eles atraem hackers. Também vai saber como checar se um modelo que você usa continua disponível para baixar antes de planejar a próxima troca.

## O fato

A DeepSeek, startup chinesa sediada em Hangzhou, disse que pode não liberar mais todos os seus modelos como código aberto. O motivo citado é segurança, incluindo o risco de ataques cibernéticos. A informação foi reportada pela Bloomberg em 3 de dezembro de 2026, a partir de um relatório que a própria empresa publicou em seu site naquele mês.

No relatório, a DeepSeek afirma que a liberação de pesos abertos de um modelo que esteja no nível de fronteira de capacidade em algum domínio de risco pode não prosseguir, a menos que a análise das linhas vermelhas termine com uma margem de segurança documentada internamente.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues>

## Por que isso importa

Para entender a notícia, é preciso saber o que são pesos abertos. Um modelo de IA é, na prática, um conjunto de arquivos com números que definem como ele responde. Quando esses arquivos são liberados, qualquer pessoa pode baixá-los e rodar o modelo no próprio computador, ajustando as configurações. Essa liberdade é o que chamamos de pesos abertos.

Modelos de fronteira são os que estão no topo da capacidade atual em determinada área. Quando a empresa diz que um modelo está "no nível de fronteira em um domínio de risco", ela quer dizer que ele chegou perto do limite do que é possível fazer naquela área, boa ou má. Por isso a decisão de liberar ou não o arquivo passa a depender de uma avaliação de risco, e não só da vontade de compartilhar.

## A condição: a margem de segurança documentada

![A liberação depende do modelo pronto, da análise concluída e da margem registrada.](figuras/03-a-condicao-a-margem-de-seguranca-documen.png)

_A liberação depende do modelo pronto, da análise concluída e da margem registrada._

A regra central do relatório é que a análise das linhas vermelhas precisa terminar com uma margem de segurança documentada internamente. Linhas vermelhas são os limites que a empresa considera inaceitáveis, cuja ultrapassagem seria perigosa. A margem de segurança é a folga entre o modelo e esses limites, registrada pela própria empresa antes de liberar os arquivos.

Isso significa que a liberação não depende apenas de o modelo estar pronto. Depende de a empresa concluir a análise e registrar internamente que existe essa folga. Quem acompanha a notícia deve notar que essa avaliação é feita pela própria DeepSeek, e não por um órgão externo, segundo o que foi reportado.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues>

## As quatro categorias de risco sistêmico

O relatório identifica quatro categorias de riscos sistêmicos que podem surgir com o uso dos modelos da empresa. Riscos sistêmicos são os que podem afetar muita gente ao mesmo tempo, e não apenas um usuário isolado.

A primeira categoria é a ofensiva cibernética, citada como um dos motivos da decisão. As outras três são riscos químicos ou biológicos, manipulação nociva e perda de controle humano. Segundo a empresa, as linhas vermelhas se apoiam principalmente em julgamento de especialistas em segurança de fronteira e em discussões internacionais emergentes. Ou seja, não há uma lista fechada e mecânica de limites: parte da definição depende de avaliação humana.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues>

## Alibaba e Tencent foram antes

A decisão da DeepSeek não aconteceu isolada. Segundo a reportagem, alguns dos principais desenvolvedores de IA da China, entre eles a Alibaba e a Tencent, lançaram modelos avançados com capacidade ofensiva de cibersegurança reduzida. Na prática, esses modelos têm menos capacidade de ajudar em ataques online.

Essa comparação mostra um padrão: empresas chinesas estão tratando a capacidade ofensiva como critério de lançamento. A reportagem não diz que essa conta vale para qualquer modelo. Ela se aplica aos que chegam ao nível de fronteira em algum domínio de risco.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues>

## Por que pesos abertos atraem hackers

O risco é concreto e vem de uma combinação. Um modelo de pesos abertos pode rodar localmente, na máquina de quem o baixou. Quem fica com os arquivos também consegue alterar as configurações. Essa mistura é o que torna os pesos abertos atraentes para hackers, segundo a reportagem.

Para quem usa, isso tem um lado prático. Quando o modelo roda no seu computador, boa parte da responsabilidade pela segurança do uso passa para você. Não há um servidor de terceiros filtrando ou controlando o que acontece com o modelo.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues>

## Por que o anúncio pesa: a popularidade da DeepSeek

Os modelos da DeepSeek são bastante populares entre quem usa pesos abertos. Isso faz a decisão atingir um público grande. Quando uma família muito baixada deixa de ter todos os seus modelos liberados, quem depende deles precisa reavaliar seus planos.

A reportagem também cita a Qwen, série da Alibaba, entre as famílias de modelos abertos mais baixadas do mundo. Ou seja, o tema não é restrito a uma empresa: a discussão sobre liberar ou não pesos já envolve algumas das famílias mais usadas. O alcance da regra da DeepSeek, porém, depende da avaliação interna feita pela própria empresa, e isso ainda não está definido publicamente.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues>

## O que muda para você

![Antes de trocar de versão, confira se os pesos seguem liberados e tenha alternativa.](figuras/08-o-que-muda-para-voce.png)

_Antes de trocar de versão, confira se os pesos seguem liberados e tenha alternativa._

Se você roda modelos no próprio computador, a mudança afeta o seu planejamento. Um modelo que hoje está disponível para baixar pode ter sua liberação limitada no futuro, e a decisão depende de avaliação de risco interna da empresa que o criou.

Exemplo: imagine que você montou um fluxo de trabalho com um modelo aberto da DeepSeek e pretende trocar de versão no próximo mês. Antes de trocar, vale verificar se os pesos dessa versão ainda estão liberados. Se a liberação foi limitada, o plano de troca precisa de uma alternativa, e não apenas de uma nova versão que talvez não esteja disponível para baixar.

## O que fazer hoje

![Confirme se os pesos foram liberados e se o modelo está entre os liberados como pesos aber](figuras/09-o-que-fazer-hoje.png)

_Confirme se os pesos foram liberados e se o modelo está entre os liberados como pesos aber_

1. 1. Antes de planejar a próxima troca de modelo, confira se os pesos do modelo que você pretende usar já foram liberados. Resultado esperado: você sabe se o arquivo continua disponível para baixar.
2. 2. Antes de apostar em um modelo novo, verifique se ele está entre os que a empresa liberou como pesos abertos. Resultado esperado: você não planeja um fluxo em cima de um modelo que pode não ser liberado para baixar.

## O que conferir

- Fato: a DeepSeek disse que pode não liberar mais todos os seus modelos abertos, citando segurança, incluindo ataques cibernéticos.
- Fato: a liberação de um modelo no nível de fronteira em algum domínio de risco depende de a análise das linhas vermelhas terminar com uma margem de segurança documentada internamente.
- Hipótese: o alcance real da regra ainda não está definido publicamente. Ele depende da avaliação interna da própria empresa, que não é auditada por terceiros na reportagem.
- Antes de confiar em um modelo para um projeto, confira na fonte oficial se os pesos continuam disponíveis para baixar, porque a condição pode mudar.

## Glossário

- Pesos abertos: arquivos de um modelo de IA que qualquer pessoa pode baixar e rodar localmente, ajustando as configurações.
- Modelo de fronteira: modelo que está no topo da capacidade atual em determinada área.
- Linhas vermelhas: limites que a empresa considera inaceitáveis e que o modelo não deve ultrapassar.
- Margem de segurança: folga entre o modelo e as linhas vermelhas, registrada pela empresa antes de liberar os arquivos.
- Risco sistêmico: risco que pode afetar muitas pessoas ao mesmo tempo, e não apenas um usuário isolado.
- Ofensiva cibernética: capacidade de apoiar ataques em sistemas e redes conectados à internet.

## Para onde ir depois

- Leia a reportagem completa da Bloomberg sobre a DeepSeek para ver o texto original da notícia.
- Acompanhe se a DeepSeek publica novas versões de modelos e se os pesos dessas versões ficam disponíveis para baixar.
- Antes de escolher um modelo para o seu trabalho, compare as condições de liberação das empresas que o desenvolvem.

Fonte: <https://www.bloomberg.com/news/articles/2026-12-03/deepseek-may-limit-open-source-releases-citing-safety-issues>

## Além do vídeo

- As quatro categorias de risco em inglês, como aparecem no relatório: cyber-offense, chemical or biological risks, harmful manipulation e loss of human control.
- A data da reportagem da Bloomberg, 3 de dezembro de 2026, e a informação de que o relatório foi publicado no mesmo mês.
