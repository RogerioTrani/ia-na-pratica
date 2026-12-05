# Credenciais na nuvem são o primeiro alvo, mostra a Perplexity

_2026-12-05 · noticia_

Esta apostila explica o ataque que a Perplexity relatou em seu relatório pós-incidente, publicado em 2 de dezembro de 2026, sobre uma campanha de início de novembro. Você vai entender por que o atacante coletou credenciais antes de invadir, o papel do servidor de comando exposto e o que a ferramenta Cairn tem em comum com a Artex. Também vai ver por que a automação muda a escala do ataque. Ao final, você terá um passo a passo para revisar chaves guardadas na nuvem e as permissões de cada conta.

## O fato

Em 2 de dezembro de 2026, uma quarta-feira, a Perplexity publicou um relatório pós-incidente detalhado sobre um ataque cibernético que sofreu na primeira semana de novembro. Segundo a reportagem da TechCrunch, assinada por Russell Brandom, o atacante passou alguns dias coletando credenciais de forma discreta. Depois disso, começou a bombardear os servidores da Perplexity com tentativas de escalar privilégios. O objetivo era obter acesso suficiente para sequestrar a conta da empresa na Amazon Bedrock.

A Perplexity conseguiu barrar o ataque. O relatório, porém, mostra o caminho que o invasor seguiu antes de ser detectado.

Fonte: <https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens>

## Por que isso importa

Credencial é o dado que prova quem você é para um sistema. Em serviços na nuvem, ela pode ser uma senha, uma chave de API ou um token de acesso. Quem tem essa credencial costuma usar o serviço como se fosse o dono da conta, sem precisar invadir nada. Por isso, credenciais são o alvo mais direto de um atacante.

Escalar privilégios é tentar ganhar permissões maiores do que as que a conta tem. Um invasor que entra com uma conta comum quer chegar a uma conta com mais poder, capaz de mexer em recursos importantes. A reportagem descreve esse movimento como a etapa que veio depois da coleta de credenciais.

Fonte: <https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens>

## A fase silenciosa vem antes do alarme

![A coleta silenciosa de credenciais vem antes do ataque em massa e só depois do alarme.](figuras/03-a-fase-silenciosa-vem-antes-do-alarme.png)

_A coleta silenciosa de credenciais vem antes do ataque em massa e só depois do alarme._

O ataque não começou com barulho. Nos primeiros dias, o atacante agiu em silêncio, juntando credenciais sem chamar atenção. Só depois passou a fazer tentativas em massa contra os servidores. Quando o alarme tocou, a parte mais difícil para o invasor, que era obter as credenciais, já estava feita.

O custo escondido está nesses dias de silêncio. Como não há alerta nessa fase, a organização pode não perceber que suas chaves já estão em mãos erradas. Por isso, a coleta silenciosa merece tanta atenção quanto o ataque visível.

Fonte: <https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens>

## O servidor de comando exposto

Um servidor de comando, ou command-and-control, é a máquina que dirige um ataque. É por ela que o invasor envia instruções e recebe resultados das etapas. Na campanha contra a Perplexity, esse servidor estava exposto na internet, sem a proteção que deveria ter.

Essa exposição foi a vantagem da empresa. Ao localizar o servidor, a Perplexity conseguiu ver a campanha de forma muito mais completa do que apenas pelos ataques recebidos. Para quem investiga, cada peça encontrada ajuda a montar o quadro do que o atacante fez. Para quem administra sistemas, a lição é que um servidor deixado aberto pode ajudar a defesa, mas também pode ser usado por quem ataca.

Fonte: <https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens>

## O Cairn e a comparação com a Artex

O ataque foi conduzido com o Cairn, uma ferramenta de código aberto. Código aberto significa que o programa pode ser lido, copiado e modificado por qualquer pessoa. A reportagem diz que o Cairn é semelhante à Artex, uma ferramenta de invasão que, segundo a TechCrunch, vem causando muitos problemas nas últimas semanas.

O ponto central é a automação. Antes, cada etapa de um ataque podia exigir um invasor humano decidindo e executando o passo seguinte. Ferramentas desse tipo executam essas etapas sozinhas. Isso muda a escala: o atacante consegue tentar muito mais coisas, em mais alvos, sem aumentar o trabalho humano na mesma proporção. Na prática, a defesa precisa acompanhar um ataque que roda sozinho.

Fonte: <https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens>

## O que muda para você

![Com a chave limitada à tarefa, um vazamento causa dano bem menor.](figuras/06-o-que-muda-para-voce.png)

_Com a chave limitada à tarefa, um vazamento causa dano bem menor._

Imagine que sua equipe guarda uma chave de acesso à nuvem dentro de um arquivo de configuração que foi publicado por engano. Ninguém percebe, porque o sistema continua funcionando normalmente. Um atacante que encontra essa chave pode entrar como se fosse a própria equipe, sem precisar de nenhuma falha técnica.

Agora imagine que essa chave tem permissão para acessar modelos de fronteira e mexer em toda a conta. O estrago tende a ser grande. Se a mesma chave tivesse só a permissão necessária para uma tarefa específica, o dano de um vazamento seria bem menor. Por isso, a pergunta sobre onde as chaves estão vem antes de qualquer outra medida.

## O que fazer hoje

![Três passos: localizar as chaves, identificar as contas com mais poder e restringir o aces](figuras/07-o-que-fazer-hoje.png)

_Três passos: localizar as chaves, identificar as contas com mais poder e restringir o aces_

1. localize todas as chaves e credenciais guardadas na nuvem, em arquivos, repositórios, variáveis e ferramentas da equipe. Resultado esperado: você tem uma lista de onde cada credencial está.
2. identifique quais contas podem acessar modelos de fronteira. Resultado esperado: você sabe quais credenciais têm o maior poder dentro da conta.
3. restrinja cada permissão ao necessário para a tarefa de cada conta. Resultado esperado: se uma chave vazar, o atacante só consegue fazer o que a tarefa exige, e não o que a conta inteira permite.

## O que conferir

- O relato sobre o ataque vem do relatório pós-incidente publicado pela própria Perplexity e foi reportado pela TechCrunch. Confira a versão original antes de citar detalhes técnicos.
- A reportagem diz que a Perplexity conseguiu barrar o ataque. Isso não significa que todas as organizações estejam protegidas da mesma forma. A defesa depende do que cada uma tem configurado.
- A comparação entre o Cairn e a Artex foi feita pela reportagem. Ela indica semelhança, e não que as duas ferramentas são idênticas.
- Revisão humana é necessária antes de mudar permissões em produção, porque uma restrição mal feita pode interromper serviços que dependem dessas credenciais.

## Glossário

- Credencial: dado que comprova a identidade de quem acessa um sistema, como senha, chave de API ou token.
- Token: código temporário ou permanente que libera o acesso a um serviço sem nova autenticação.
- Escalar privilégios: tentar obter permissões maiores do que as que uma conta já tem.
- Servidor de comando: máquina que envia instruções e recebe resultados durante um ataque.
- Código aberto: programa cujo código-fonte pode ser lido, copiado e modificado por qualquer pessoa.
- Amazon Bedrock: serviço da Amazon que dá acesso a modelos de IA pela nuvem.
- Modelos de fronteira: os modelos de IA mais avançados e recentes de cada época.
- Ferramenta de invasão automatizada: programa que executa etapas de um ataque sem precisar de um operador humano em cada passo.

## Para onde ir depois

- Leia a reportagem da TechCrunch citada nesta apostila e compare com o que sua equipe tem configurado.
- Repita os três passos da seção O que fazer hoje em um ambiente de teste antes de aplicar em produção.
- Revise periodicamente as credenciais e permissões, e não só depois de um incidente.

## Além do vídeo

- Duas outras empresas, identificadas só como Company A e Company B, também foram alvo de ataques parecidos, com o mesmo objetivo de comprometer contas com acesso a modelos de fronteira. A reportagem não as identifica.
- A reportagem comenta que o ataque é um exemplo de como uma campanha com IA pode ser difícil de acompanhar, e que os responsáveis por segurança têm lidado com muita confusão nos últimos dois meses.
