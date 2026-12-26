# Opus 5.6: sua retenção zero não se estende sozinha

_2026-12-26 · noticia_

O Claude Opus 5.6 passou em 21/12 a integrar a lista de Modelos Abrangidos da Anthropic, a categoria que carrega guarda obrigatória de prompts e respostas por pelo menos 30 dias para monitoramento de segurança, e essa política já valia desde 9/6/2026. Esta apostila percorre, superfície por superfície, onde a regra chega: Claude Console, Claude Enterprise, Amazon Bedrock, Google Cloud gerenciado pelo Google, Microsoft Foundry, GitHub Copilot Business e Enterprise e a chamada direta à API, além da rota compatível com retenção zero, o Enterprise Frontier Safeguards. Depois de ler, você sabe dizer qual workspace, conta, região ou assinatura precisa de ajuste, qual erro a sua integração vai devolver se você não mexer em nada, e o que conferir antes de tocar em produção. O texto também explica os números publicados no lançamento, o preço dos dois modelos novos e as janelas mais longas de guarda que entram em cena quando um chat é sinalizado ou quando há dado de saúde no meio.

## O que mudou no Claude Opus 5.6

![Linha do tempo: a política vale desde 9/6/2026 e o Opus 5.6 entrou na lista em 21/12.](figuras/01-o-que-mudou-no-claude-opus-5-6.png)

_Linha do tempo: a política vale desde 9/6/2026 e o Opus 5.6 entrou na lista em 21/12._

O Claude Opus 5.6 entrou em 21/12 na lista de Modelos Abrangidos da Anthropic. A política não é nova: ela vale desde 9/6/2026. O que mudou foi o alcance. A partir dessa data, contas de empresa, espaços de trabalho na Claude Console e as nuvens de terceiros que servem o modelo passam a guardar prompts e respostas por pelo menos 30 dias para monitoramento de segurança, inclusive em ambientes onde nada era retido antes.

Organizações elegíveis continuam podendo operar com retenção zero de dados, mas em condições específicas, definidas por programa e por produto aprovado. A isenção não vem sozinha: é preciso confirmar elegibilidade, aceitar os termos exigidos e, em várias superfícies, alterar uma configuração antes que a chamada funcione. A linha foi desenhada por modelo e por tipo de conta, não por produto inteiro, é isso que explica o mesmo modelo se comportar de um jeito no Claude Code e de outro no Chat Enterprise.

O registro de alterações da plataforma publicado em 21/12 trata da retenção de 30 dias no Opus 5.6, registra a exceção para organizações com ZDR elegível e remete ao guia de migração para os detalhes. A exigência padrão descrita ali é a mesma desde a publicação: o texto oficial descreve a regra, e não uma retirada geral da opção de não reter dados.

Para quem mantém integração em produção, a consequência é direta. Uma requisição que antes passava pode ser rejeitada, e um espaço de trabalho que antes não registrava nada passa a registrar todos os modelos acionados ali. O resto desta apostila trata de cada superfície, do caminho do ajuste e do que verificar antes.

Fonte: <https://support.claude.com/en/articles/15425695-covered-models>

## Como usar esta lista

Cada item a seguir é uma superfície onde a mesma regra da Anthropic aterrissa com um mecanismo diferente: um console, um contrato de Enterprise, uma nuvem gerenciada pelo provedor, um plano de ferramenta ou a chamada direta à API. O que é comum a todos é a lógica, Modelo Abrangido tem guarda obrigatória por padrão, e a retenção zero só vale onde a elegibilidade foi confirmada e os termos foram aceitos. O que muda é onde você configura, qual erro aparece quando nada é feito e se o ajuste é por organização, por espaço de trabalho, por conta, por região, por assinatura ou por aprovação.

A lista serve para quem administra contas de empresa no Claude, para quem mantém integrações e agentes rodando em nuvem e para o time de privacidade que precisa saber onde o dado fica e por quanto tempo. Não serve para o uso pessoal: nos planos de consumidor Free, Pro, Max e Ultra a Anthropic já retém entradas e saídas, de modo que a mudança de política não altera o que já acontecia ali.

Trate cada item em três movimentos. Primeiro, identifique se a sua conta já está na condição padrão ou se depende de isenção. Depois, faça o ajuste no lugar certo, no nível certo, organização, workspace, conta, região ou assinatura. Por fim, confirme o efeito: a mudança alcança novas requisições, não é retroativa, e pode não ser reversível em alguns cenários.

## Por onde começar

1. Antes de mexer em produção, monte hoje a lista dos seus fluxos com Claude. Anote os dados de clientes, os contratos de retenção, os ambientes e os recursos que persistem informação, linha por linha, indicando a superfície usada em cada caso. Resultado esperado: uma planilha que mostra onde a regra de 30 dias encontra trabalho pronto e onde encontra contrato assinado.
2. Confira a lista de Modelos Abrangidos e marque quais modelos suas integrações chamam. Resultado esperado: você separa o que muda agora do que segue os termos vigentes de cada cliente, é o caso do Opus 5.5 e dos modelos fora da lista, com a retenção zero quando contratada e aplicável.
3. Para cada fluxo que precisa de retenção zero, escolha a rota: retenção padrão de 30 dias, Legacy ZDR ou Enterprise Frontier Safeguards. Resultado esperado: três caminhos com dono, condição de elegibilidade e prazo de decisão, em vez de uma isenção presumida.
4. Confirmar elegibilidade com quem opera a plataforma antes de processar dado que exige ZDR, com a AWS no Bedrock, com o provedor no Google Cloud. Resultado esperado: nenhuma equipe descobre a restrição depois que o dado já entrou.
5. Valide a mudança com o responsável por privacidade e com o provedor, e mantenha dados fictícios no piloto. Resultado esperado: o teste de migração não vira incidente de conformidade.

Fonte: <https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models>

## Por que a guarda é uma janela de 30 dias

![Os 30 dias são a largura mínima da janela usada pelo monitoramento automatizado.](figuras/04-por-que-a-guarda-e-uma-janela-de-30-dias.png)

_Os 30 dias são a largura mínima da janela usada pelo monitoramento automatizado._

A guarda não mira um prompt isolado. A explicação da Anthropic é que ataques sofisticados chegam espalhados em muitas solicitações aparentemente inofensivas, e é o conjunto que revela o padrão. Uma janela de 30 dias permite ao monitoramento automatizado ler a sequência de pedidos de uma organização em vez de avaliar cada requisição no isolamento. O prazo é a largura mínima da janela que o sistema de segurança usa, e não uma medida de tamanho de conversa.

Vale separar dois registros que costumam ser confundidos. A guarda temporária de 30 dias é o armazenamento para monitoramento de segurança. O histórico de conversas é outra coisa: fica no produto, para o usuário consultar. São camadas diferentes, com propósitos diferentes, e aceitar uma não significa aceitar a outra em outro escopo.

Terceira leitura importante: 30 dias é o piso da guarda, não a data de apagamento. A exclusão automática no fim do prazo tem exceções para investigações de segurança e obrigações legais. E retenção não implica leitura humana, o monitoramento é automatizado, e a empresa diz não usar dados comerciais para treinamento sem permissão.

Por fim, a política não foi derivada de um único número. As avaliações publicadas no lançamento ajudam a entender por que o modelo entrou numa categoria de risco mais alto, mas a Anthropic não apresenta cada pontuação isolada como determinante da política de retenção.

Fonte: <https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models>

## Quem fica fora da lista de Modelos Abrangidos

Os planos de consumidor Free, Pro, Max e Ultra não foram alcançados por essa mudança, e o motivo é anterior a ela: nessas superfícies a Anthropic já retém entradas e saídas. Isso não equivale a retenção zero de dados, quem usava esses planos como se fossem ZDR estava lendo errado o contrato, não diante de uma isenção.

O Opus 5.5 e os modelos fora da lista seguem os termos de retenção vigentes de cada cliente, o que inclui a retenção zero quando contratada e aplicável. Em outras palavras: nada no seu acordo anterior é cancelado pela chegada do Opus 5.6; o que muda é que o Opus 5.6 não herda automaticamente esse acordo.

O Sonnet 5.6 não aparece na lista de Modelos Abrangidos. Para times que precisam manter retenção zero e podem abrir mão de parte da capacidade, ele é a alternativa de mesma família que não carrega a guarda obrigatória, com preço por token menor e comportamento próprio em cada tarefa, que você mede antes de decidir.

A consequência prática é que a decisão de migração deixa de ser apenas de capacidade e passa a ser de arquitetura: trocar de modelo é trocar de política de dados. Manter o 5.5 em alguns fluxos e levar o 5.6 para outros, com isolamento por workspace, é uma configuração possível, e o item da Claude Console mostra por quê.

Fonte: <https://support.claude.com/en/articles/15425695-covered-models>

## Claude Console

A Claude Console é a área onde a empresa administra contas, espaços de trabalho e chaves de acesso. Ali o padrão de retenção é gerenciado no nível da organização, e nos demais espaços de trabalho um Admin, Owner ou Primary Owner pode configurar por conta própria. O ajuste é feito na central de controles de retenção: selecionar o workspace, escolher a opção Standard data retention (30-day retention), salvar e aceitar os termos.

O ponto que mais pega nas migrações é o alcance do ajuste. A ativação vale para novas requisições de todos os modelos daquele espaço de trabalho. Ela não é retroativa e não altera os outros workspaces. Se você coloca o Opus 5.6 num espaço compartilhado com outros modelos, está registrando o tráfego inteiro daquele espaço, não apenas o do modelo novo. A separação prática é por workspace, e o ponto de decisão é onde mora o dado sensível.

Antes de alterar, confira três coisas: Os requisitos de privacidade que se aplicam ao seu setor, os serviços que têm armazenamento próprio e se a configuração é reversível. A reversibilidade é o detalhe que vira armadilha: com chaves de criptografia gerenciadas pelo cliente, a retenção não pode ser desligada depois.

- Onde fazer: A central de controles de retenção da Claude Console, cujo endereço está no bloco abaixo.
- Quem pode fazer: Admin, Owner ou Primary Owner, nos workspaces que não herdam o padrão da organização.
- Resultado esperado: Novas requisições de todos os modelos daquele workspace passam a ser retidas por 30 dias; requisições anteriores não são afetadas.
- Ponto de atenção: Com chaves de criptografia gerenciadas pelo cliente, não há como desligar a retenção depois de ativada.

```
https://platform.claude.com/data-controls/retention
```

Fonte: <https://support.claude.com/en/articles/16824617-turn-on-data-retention-for-a-workspace-in-a-zero-data-retention-organization>

## Claude Enterprise

No Claude Enterprise, a primeira tarefa é separar cada superfície, porque o contrato não é um bloco único. O Claude Code pode rodar com retenção zero de dados enquanto Chat e Cowork Enterprise já funcionam com a retenção padrão. Duas ferramentas da mesma empresa, sob o mesmo guarda-chuva de contrato, com regimes de armazenamento distintos, é por isso que uma política de empresa escrita no singular não sobrevive ao mapa real.

Para o Opus 5.6, o Legacy ZDR continua possível em empresas elegíveis, depois de confirmar e aceitar os termos exigidos. Esse caminho cobre uso interno e produtos nos quais o usuário final não envia prompt direto ao Claude. Um chatbot voltado a clientes que repassa prompts ao modelo está fora dessa descrição; uma ferramenta interna de engenharia está dentro.

Existem condições específicas por programa e por produto aprovado, então a isenção não é automática nem é a única rota. Trate o Legacy ZDR como um acordo com escopo, não como um interruptor. Antes de contar com ele, confirme por escrito quais superfícies e quais produtos cobertos estão incluídos na sua condição.

- Mapeie por superfície: Claude Code, Chat, Cowork e API recebem tratamentos diferentes dentro do mesmo Enterprise.
- Verifique se sua organização é elegível para Legacy ZDR e quais termos precisam ser confirmados e aceitos.
- Teste o enquadramento do seu caso: Uso interno e produtos sem prompt direto do usuário final estão descritos no caminho Legacy ZDR.

Fonte: <https://support.claude.com/en/articles/15425695-covered-models>

## Amazon Bedrock

A Amazon Bedrock é a plataforma da Amazon para chamar modelos de várias empresas dentro da sua nuvem. A regra de 30 dias chega lá com granularidade própria: vale por conta e por região. Se a conta já tem a retenção ativada para outro modelo abrangido, essa configuração pode valer também para o Opus 5.6. Não conte com extensão automática de uma região para outra, nem de uma conta para outra.

Quando a retenção está desligada e a conta não tem ZDR confirmado para o modelo, o pedido é rejeitado: a requisição simplesmente não roda. Outro detalhe de contrato é a localização da guarda, os dados retidos nessa modalidade ficam na AWS, não na Anthropic, o que muda quem você precisa acionar numa auditoria.

Não confunda as modalidades: Claude Platform on AWS é outra configuração, gerenciada pela Anthropic no nível do workspace. O EFS está em beta para contas elegíveis, não para toda conta automaticamente. No Bedrock, o Opus 5.6 pode qualificar-se para ZDR sem bucket, o que dispensa a infraestrutura que muita equipe montaria por garantia. Antes de processar dado que exige ZDR, confirme a elegibilidade com a AWS.

- Cheque a configuração de retenção por conta e por região, não pela organização inteira.
- Se hoje você tem retenção ligada para outro modelo abrangido, confirme se ela alcança o Opus 5.6 na mesma conta e região.
- Para dado que exige ZDR, obtenha a confirmação de elegibilidade com a AWS antes do primeiro processamento.
- Lembre que os dados retidos nessa modalidade ficam na AWS.

Fonte: <https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy#data-retention>

## Google Cloud gerenciado pelo Google

No Google Cloud gerenciado pelo Google, o bloqueio aparece como erro 403, o código de acesso proibido. Ele ocorre quando o compartilhamento de dados está desligado e o projeto não tem ZDR aprovado para esse modelo, duas condições simultâneas, e é por isso que times que só olham uma delas não entendem o erro. Na prática, é o mecanismo de bloqueio que essa modalidade escolheu para a mesma regra da Anthropic.

Quem aceita a retenção tem um caminho descrito no guia oficial: revisar o Advanced AI Safety Addendum e habilitar o modelo na página dele no Model Garden. Ali você também ajusta a configuração de compartilhamento por localidade. O efeito do compartilhamento é o ponto de decisão: ao compartilhar, a Anthropic passa a ter acesso aos prompts e às respostas.

Quem precisa de ZDR mantém o compartilhamento desligado e confirma a elegibilidade com o provedor. E atenção à nomeação: essa modalidade gerenciada pelo Google não se confunde com a modalidade gerenciada pela Anthropic, que tem outro conjunto de controles. Errar o nome da sua modalidade é errar o documento que você deveria estar lendo.

- Se a chamada falha com erro 403, verifique compartilhamento de dados e aprovação de ZDR do projeto para o modelo.
- Para aceitar a retenção: Revisar o Advanced AI Safety Addendum e habilitar o modelo na página dele no Model Garden.
- Ajuste o compartilhamento por localidade e registre o que ficou ligado, compartilhar dá à Anthropic acesso aos prompts e às respostas.
- Confirme com o provedor a elegibilidade para ZDR em vez de inferir pelo comportamento de outro projeto.

Fonte: <https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed#data-sharing>

## Microsoft Foundry

A Microsoft Foundry é o catálogo de modelos da Microsoft para uso em projetos de empresa. Ali a configuração de retenção é feita por assinatura Azure, e não por organização. É uma granularidade que pega times com uma assinatura única para tudo: uma organização com ZDR pode precisar de outra assinatura para os modelos que exigem retenção, mantendo a assinatura atual livre de guarda obrigatória.

Outro ponto que muda o contrato é a hospedagem. No Foundry, o Opus 5.6 é hospedado pela Anthropic, não pela Azure. Isso significa que a discussão de onde o dado fica e quem tem acesso a ele não se resolve olhando apenas para os termos da plataforma Microsoft.

O suporte ao Enterprise Frontier Safeguards está previsto, e o guia não traz data garantida. Quem depende do EFS como rota de conformidade não deve planejar a migração com base em uma janela que o documento não promete. Como em cada nuvem, o mecanismo de bloqueio é próprio: vale ler o guia da Foundry em vez de transferir a experiência do Bedrock ou do Google Cloud.

- Identifique por assinatura Azure onde a retenção está configurada, e não apenas pela organização.
- Planeje uma assinatura separada para os modelos que exigem retenção, se sua organização opera com ZDR.
- Trate o suporte a EFS como previsto, sem data garantida no guia, e o Opus 5.6 no Foundry como hospedado pela Anthropic.

Fonte: <https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry>

## GitHub Copilot Business e GitHub Copilot Enterprise

GitHub Copilot Business e GitHub Copilot Enterprise, os planos do Copilot para times, também entram nessa regra. O GitHub confirma que a Anthropic retém por padrão os prompts e as saídas do Opus 5.6 e de certos modelos Fable. Quem usa o Copilot como camada de produtividade sobre código sensível precisa tratar essa retenção como parte do processo de revisão, não como detalhe de rodapé.

Clientes elegíveis podem receber uma aprovação de ZDR específica, restrita a operações internas, como desenvolvimento e avaliação de produtos, sem expor endpoint nem respostas para fora. A redação importa: é uma aprovação com escopo, atrelada a um tipo de uso, e não uma isenção geral da conta.

Com o ZDR aprovado, o Opus 5.6 segue as configurações padrão de modelos do Copilot. Nos demais casos, um administrador precisa habilitar o modelo. São etapas distintas, e confundi-las é a fonte clássica de ticket: a equipe pede o modelo habilitado quando o que falta é aprovação de ZDR, ou espera que a aprovação sozinha faça o modelo aparecer na lista.

- Separe duas etapas: Aprovação de ZDR e habilitação do modelo pelo administrador.
- Se a organização é elegível, peça a aprovação de ZDR específica e registre o escopo interno que ela cobre.
- Com o ZDR aprovado, confira se o Opus 5.6 passou a seguir as configurações padrão de modelos do Copilot.

Fonte: <https://docs.github.com/en/copilot/reference/ai-models/model-hosting>

## Chamadas diretas à API do Claude

Quem chama o Claude Opus 5.6 direto pela API usa o caminho que liga o modelo ao próprio sistema, sem camada de nuvem no meio. Nessa rota, a chamada pode devolver erro 400 se faltar retenção exigida; ignorar a configuração de retenção dá horas perdidas.

Com a retenção padrão ativada, não há mudança dessa configuração para fazer: o caminho já está válido. Se a organização precisa continuar sem retenção padrão, as rotas que permitem isso são EFS ou Legacy ZDR elegível. As duas dependem de confirmação de elegibilidade, e nenhuma é acionada por hipótese.

Um cuidado adicional: A migração da API pode trazer outros requisitos e exigir mudanças de código, independentemente de ZDR. Resolver a retenção não significa que a migração acabou. Teste o comportamento da integração depois de resolvida a guarda, porque versão de parâmetros, respostas do modelo e limites podem mudar por outro motivo.

- Ao receber erro 400, verifique primeiro o requisito de retenção do modelo na solicitação.
- Com retenção padrão ativada, não há ajuste dessa configuração a fazer.
- Para operar sem retenção padrão, confirme elegibilidade em EFS ou Legacy ZDR antes de escrever a dependência no código.
- Rode a migração completa: Outros requisitos da API podem exigir mudanças de código independentemente de ZDR.

Fonte: <https://platform.claude.com/docs/en/models/opus-5-6/migration-guide#data-retention>

## Enterprise Frontier Safeguards (EFS)

O Enterprise Frontier Safeguards, o EFS, é a rota compatível com ZDR para clientes elegíveis. A lógica é inverter o lugar da verificação: prompts, respostas e raciocínio ficam selados como dados de segurança no armazenamento controlado pelo cliente, normalmente por 30 dias, e a checagem é automatizada. O time do cliente analisa os casos sinalizados e não lê diretamente os dados selados do bucket. A revisão humana pela Anthropic fica desativada.

Isso não se confunde com os Enterprise Data Controls em armazenamento gerenciado pela Anthropic, que não são EFS nem ZDR, mesmo com a revisão humana desligada, o armazenamento continua sendo o ponto da distinção. Também não se confunde com o Legacy ZDR: o EFS é uma configuração com escopo próprio, definida sobre a Messages API, e a escolha, no caso do Opus 5.6, continua sendo da empresa.

O EFS está em beta na Claude Platform, na Amazon Bedrock e no Google Cloud gerenciado pelo Google. Nessas duas últimas, controles e retenção podem mudar durante o beta, e o Opus 5.6 pode não gravar no bucket. É uma rota em ajuste, o que significa revisar a configuração a cada atualização do provedor, e não deixar como solução estabilizada sem revalidar.

Duas limitações precisam estar no documento de conformidade: o EFS não cobre automaticamente os dados persistentes de todos os recursos e não é elegível para HIPAA. No custo, a Anthropic não cobra pelo serviço, mas o provedor de nuvem cobra armazenamento e operações, a conta do bucket aparece na fatura da nuvem, não na fatura do modelo.

- Onde está em beta: Claude Platform, Amazon Bedrock e Google Cloud gerenciado pelo Google.
- O que fica selado: Prompts, respostas e raciocínio, como dados de segurança, no armazenamento controlado pelo cliente, normalmente por 30 dias.
- O que não é: Enterprise Data Controls em armazenamento gerenciado pela Anthropic, serviço elegível para HIPAA ou cobertor automático para todos os recursos persistentes.
- O que muda na conta: Sem tarifa da Anthropic pelo serviço, com custo de armazenamento e operações do provedor.
- O que revalidar no beta: Controles e retenção podem mudar, e no Bedrock e no Google gerenciado pelo Google o Opus 5.6 pode não gravar no bucket.

Fonte: <https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview>

## Os números da Anthropic e a leitura da Vals

A origem da exigência aparece nas medições que a Anthropic publicou, com uma ressalva que precisa vir junto: são avaliações internas, e a empresa não apresenta nenhuma pontuação isolada como o que determinou a política de retenção. Os números servem para mostrar o salto de capacidade em áreas de risco, não para prever taxa de sucesso na sua produção.

Na demonstração que mais interessa a quem trabalha com agentes, o pedido era montar um computador virtual com Linux numa aba do navegador em 10 minutos. O Opus 5.6 concluiu a tarefa em 3 de 5 tentativas, com resultado funcional e lento. O Opus 5.5 não concluiu no prazo. É um retrato honesto do estado do modelo: capacidade nova, sem confiabilidade garantida em tentativa única.

Fora da Anthropic, a Vals mede modelos de várias fornecedoras na sua própria lista. A avaliação do Opus 5.6 no Vals Index foi feita em esforço High, e ele ficou em terceiro lugar, com 70,03%, atrás do GPT-6.3 Astra, com 71,74%, e do Claude Fable 5.2, com 70,35%. Essa posição é da consulta publicada, e a própria página diverge no total de modelos e no custo por teste, o que recomenda tratar ranking de terceiros como referência de contexto, não como veredito.

- CVE Rediscovery: 91,2% no Opus 5.6 contra 81,2% no Opus 5.5. É teste interno de redescoberta de vulnerabilidades, rodado com as salvaguardas cibernéticas e biológicas desligadas, condição de laboratório, não o comportamento do modelo com as barreiras ligadas.
- Ciência de materiais computacional: 56,6 contra 46,3 do antecessor, em benchmark interno, sem leitura direta de tarefa real.
- Terminal-Bench-Science 0.1: 79,3% contra 58,7% do Opus 5.5, avaliação de pesquisa científica agentic da tabela da Anthropic.
- AutomationBench 1.5, que mede tarefas de automação de fluxo de trabalho: Gemini 4 Neon lidera com 71,0%, Opus 5.6 marca 63,0%, Gemini Helium 52,0% e Sonnet 5.6 50,0%. O resultado vale para esse benchmark, não para automação em geral.
- FrontierCode 2.0: A Anthropic mostra curvas de pontuação contra custo por execução em níveis de esforço diferentes, nas quais os dois modelos aparecem acima dos concorrentes. As curvas não significam que eles lideram todas as tarefas nem que custam menos em todos os casos.
- Vals RSI Index: A nota publicada de 43,42% incorpora o Opus 5.5 nas duas tarefas que o 5.6 recusou; contando essas duas como zero, o resultado fica em 18,5%. São duas formas de contabilizar a mesma avaliação, não duas precisões do modelo.
- Auditoria de 540 páginas, teste externo com o Sonnet 5.6: 94% dos erros inseridos encontrados, contra 65% do Sonnet 5.5.
- Slide deck com 1.048 edições corretas: Teste interno da Anthropic com o Sonnet 5.6; o Sonnet 5.5 errou 44.
- Falsos positivos: O relato de mais falsos positivos no Opus 5.6 vem de um testador, numa avaliação específica, e não de toda a base de uso.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Preço, limites e salvaguardas no uso diário

![Na API, o Opus 5.6 custa US$ 4,00 por milhão de tokens de entrada e US$ 20,00 de saída.](figuras/15-preco-limites-e-salvaguardas-no-uso-diar.png)

_Na API, o Opus 5.6 custa US$ 4,00 por milhão de tokens de entrada e US$ 20,00 de saída._

No custo, o Opus 5.6 entrou pelo mesmo preço do Opus 5.5: US$ 4,00 por milhão de tokens de entrada e US$ 20,00 de saída na API. Metade no preço unitário não significa metade do custo de cada tarefa: o consumo de tokens e o esforço escolhido mandam no valor final.

O Sonnet 5.6 virou o modelo padrão do plano Free na claude.ai. De 21 de dezembro a 3 de janeiro, os limites de uso sobem até 2x em planos pagos elegíveis, promoção temporária, que não é alteração estrutural de plano. Os dois modelos estão em disponibilização gradual no Claude Duet, o agente proativo da Anthropic, e alimentam o Claude 3D Builds, o artefato que cria modelos 3D por instrução. A geração visual ali acontece escrevendo software: não é um gerador nativo de imagem ou vídeo.

No uso diário existe outro fator de variabilidade: as salvaguardas cobrem biologia, cibersegurança, criptografia e uma fatia estreita de pesquisa em IA. É o pré-treinamento de LLM, a etapa que constrói a base do modelo, não o coding e o ML do dia a dia. A Anthropic adiou a disponibilização mais ampla do Opus 5.6 para reforçar essas barreiras, e certas requisições podem ser redirecionadas para um modelo anterior, a resposta vem dele.

A empresa escreve que o desenho conservador pode impedir trabalho valioso e que prefere começar rígida demais. Num fluxo automatizado, isso aparece como variação de comportamento entre chamadas: a mesma tarefa pode ter desempenho diferente conforme a requisição seja atendida pelo modelo pedido ou por um anterior. Em testes de regressão, registre qual modelo respondeu.

- Opus 5.6 na API: US$ 4,00 por milhão de tokens de entrada e US$ 20,00 de saída, mesmo preço do Opus 5.5.
- Plano Free na claude.ai: Sonnet 5.6 como modelo padrão.
- Limites de uso: Até 2x de 21 de dezembro a 3 de janeiro, temporário, só em planos pagos elegíveis.
- Claude Duet e Claude 3D Builds: Disponibilização gradual dos dois modelos, com geração visual feita por software.
- Endereço do anúncio: Anthropic.com/claude-opus-5-6-and-sonnet-5-6.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Cuidados: dados sinalizados, dado de saúde e o que conferir

Os 30 dias não são o único prazo. As janelas maiores entram quando um chat é sinalizado por violação da política de uso: a Central de Privacidade informa que entradas e saídas sinalizadas podem ficar armazenadas por até 2 anos, e as pontuações de classificação de segurança podem chegar a 7 anos. Não são prazos de todas as conversas nem consequência automática de aceitar os 30 dias. A revisão humana fica restrita a revisores autorizados, com acesso controlado e registrado em log inviolável. Para um time de compliance, é outro documento a revisar.

Em dado de saúde, o guia de BAA da Anthropic trata do acordo exigido pela HIPAA nos Estados Unidos, e a leitura correta é mais estreita do que parece. A HIPAA não exige de forma genérica que todo cliente use retenção zero, e a Anthropic admite configurações específicas sob BAA: a API pode ser HIPAA-ready com retenção padrão, o Chat Enterprise também tem versão HIPAA-ready, e Claude Code e Cowork locais funcionam com a configuração HIPAA aplicada. Se o BAA depende do Legacy ZDR, mantenha os dados protegidos nessa organização. O PHI não vai para o EFS, que não é serviço coberto pelo acordo. Bedrock e Google Cloud ficam fora do BAA da Anthropic, e ali valem os termos do provedor. O acesso aos modelos no Enterprise pode ser gradual.

- Fato versus hipótese: É fato que Modelos Abrangidos têm guarda padrão de 30 dias e que organizações elegíveis podem usar ZDR em condições específicas; é hipótese sua que o contrato atual se estende ao Opus 5.6, confirme.
- A ativação de retenção num workspace alcança todos os modelos acionados ali, vale para novas requisições e não é retroativa. Isole o Opus 5.6 se o resto do tráfego não pode ser registrado.
- Com chaves de criptografia gerenciadas pelo cliente, a retenção não pode ser desligada depois. Reversibilidade vem antes do clique, não depois.
- Os prazos de 2 e 7 anos valem apenas para chat sinalizado por violação da política de uso, não para todas as conversas.
- O 400 da API aparece só quando a solicitação não atende ao requisito de retenção; o 403 no Google gerenciado pelo Google aparece quando o compartilhamento está desligado e o projeto não tem ZDR aprovado para o modelo. São sinais de configurações diferentes.
- No beta do EFS em Bedrock e Google gerenciado pelo Google, controles e retenção podem mudar, e o Opus 5.6 pode não gravar no bucket. Revalide a cada atualização.
- EFS não autoriza tratamento de PHI, não cobre automaticamente dados persistentes de todos os recursos e não é elegível para HIPAA.
- O Opus 5.6 não oferece automaticamente todas as garantias anteriores, enquanto o Opus 5.5 mantém o acordo e as configurações vigentes quando aplicáveis.
- Mantenha dados fictícios no piloto e valide a mudança com o responsável por privacidade e com o provedor antes de alterar produção.

Fonte: <https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data>

## Glossário

- Modelo Abrangido: Categoria de modelos da Anthropic que carrega guarda obrigatória de dados por padrão para monitoramento de segurança.
- ZDR (retenção zero de dados): Política em que a provedora não armazena o conteúdo da conversa depois da resposta; depende de contrato, elegibilidade e configuração.
- Legacy ZDR: Rota de retenção zero ainda possível no Opus 5.6 para empresas elegíveis, com alcance limitado a uso interno e a produtos em que o usuário final não envia prompt direto ao Claude.
- EFS (Enterprise Frontier Safeguards): Rota compatível com ZDR em que prompts, respostas e raciocínio ficam selados no armazenamento controlado pelo cliente, com checagem automatizada.
- Workspace (espaço de trabalho): Unidade de organização e cobrança na Claude Console; a retenção ativada ali alcança todos os modelos daquele espaço.
- Janela de retenção: Período de 30 dias de requisições que o monitoramento lê em conjunto, em vez de avaliar um prompt isolado.
- Erro 400: Código de solicitação inválida devolvido pela API do Claude quando a chamada não atende ao requisito de retenção do modelo.
- Erro 403: Código de acesso proibido devolvido no Google Cloud gerenciado pelo Google quando o compartilhamento está desligado e não há ZDR aprovado para o modelo.
- PHI: Informação de saúde protegida pelo regime da HIPAA nos Estados Unidos.
- BAA: Acordo exigido pela HIPAA para tratamento de dados de saúde; tem escopo próprio e não cobre toda superfície.
- Advanced AI Safety Addendum: Aditivo que o cliente revisa ao aceitar a retenção na modalidade gerenciada pelo Google.
- Model Garden: Catálogo de modelos do Google Cloud, onde o modelo é habilitado após a aceitação da retenção.
- Enterprise Data Controls: Controles em armazenamento gerenciado pela Anthropic, que não são EFS nem ZDR.
- CVE Rediscovery: Avaliação interna de redescoberta de vulnerabilidades, rodada com as salvaguardas cibernéticas e biológicas desligadas.
- Pré-treinamento de LLM: Etapa que constrói a base do modelo, área coberta pelas salvaguardas, distinta do coding e do ML do dia a dia.
- Log inviolável: Trilha de auditoria que registra o acesso dos revisores autorizados sem possibilidade de adulteração.

## Para onde ir depois

A decisão de migrar para o Opus 5.6 deixou de ser só de capacidade: ela arrasta configuração de retenção, contrato e localização do dado. Feche primeiro o inventário, depois escolha a rota por superfície, e só então mova tráfego real.

Com a planilha pronta, a escolha do modelo deixa de ser suposição: o Opus 5.6 entrega mais capacidade em código e em ciência, o Opus 5.5 segue com o acordo vigente e o Sonnet 5.6 custa metade por token.

- Entregue hoje o inventário de fluxos com Claude: dados de clientes, contratos, ambientes e recursos que persistem informação.
- Abra a lista de Modelos Abrangidos e marque, modelo por modelo, o que tem guarda obrigatória e o que segue os termos vigentes.
- Faça um teste de chamada em ambiente isolado em cada superfície que você usa e registre qual erro aparece, com a configuração do momento.
- Para dado sensível, avalie o EFS apenas dentro do escopo definido da Messages API, sabendo que ele não autoriza tratamento de PHI.
- Rode um piloto com dados fictícios comparando Opus 5.6, Opus 5.5 e Sonnet 5.6 na sua tarefa, e meça custo total por tarefa, não preço por token.
- Agende com o responsável por privacidade a revisão da Central de Privacidade e do guia de BAA antes de qualquer mudança em produção.
- Reveja a configuração das nuvens em beta a cada atualização de provedor, porque controles e retenção podem mudar.
- Nos testes de regressão, registre qual modelo respondeu a cada requisição, já que certas chamadas podem ser redirecionadas a um modelo anterior.

Fonte: <https://platform.claude.com/docs/en/release-notes/overview>

## Além do vídeo

- FrontierCode 2.0 (Main): 57,6% no esforço Xhigh para o Opus 5.6, contra 47,3% do Opus 5.5; 52,1% para o Sonnet 5.6, contra 42,2% do Sonnet 5.5.
- Terminal-Bench 4.1: 73,0% do Opus 5.6 contra 69,2% do Opus 5.5; o Sonnet 5.6 ficou atrás do Sonnet 5.5, com 67,9% contra 68,8%.
- Harvey LAB 2.0 (Elo): 2219 no Opus 5.6 e 2109 no Sonnet 5.6, contra 1996 do GPT-6.3 Astra.
- AA Intelligence Index v5.1: 65 no Opus 5.6 e 59 no Sonnet 5.6; no esforço High, o Opus 5.6 empata com a melhor nota do GPT-6.3 Astra (61) por cerca de um terço do custo.
- HealthBench Professional (AA, raw): 76,7% no Opus 5.6 e 76,1% no Sonnet 5.6. BenchCAD 2.1 (with tools): 91,4% e 82,0%. RoboDojo Sim: 82,2% e 59,6%, com a Anthropic dizendo que todas as notas de RoboDojo Sim vêm de rodadas próprias.
- No teste com limite de 12 horas para o computador virtual, os dois modelos concluíram a tarefa; o ambiente do Opus 5.6 subiu em 35 segundos, contra dois minutos do Opus 5.5.
- Na demonstração da placa de circuito que também funciona como motor, o Opus 5.6 passou em todas as checagens em 3 de 5 tentativas; a Anthropic avisa que as placas foram simuladas, que as mensagens depois da primeira foram escritas para o vídeo e que as revisões de design foram automatizadas.
- No Cyber Verification Program, clientes acharam o Opus 5.6 em pé de igualdade ou mais forte que o Claude Mythos 5.2 ao encontrar vulnerabilidades de software, e em alguns casos achou bugs novos em código que o Mythos 5.2 já tinha revisado.
- Nos gráficos de pontuação contra custo, a Anthropic informa que os valores do Opus 5.6 e do Sonnet 5.6 são estimativas suas a partir da contagem de tokens do Artificial Analysis; na FrontierCode 2.0 em Medium effort, o Sonnet 5.6 marca 47% por US$ 0,59 contra 15% do Sonnet 5.5 por US$ 0,37, e em Low effort marca 42% por US$ 0,48.
- No Claude Code, o Sonnet 5.6 puxa mais ferramentas para o contexto para ser mais minucioso em código e custa cerca de 10% mais nos níveis padrão.
- A listagem da Vals traz contexto de 1M de tokens, até 128k tokens de saída, latência de 28 min 40 s no Vals Index, taxa de fallback de 1,74% e taxa de recusa de 0,14%, além do primeiro lugar entre 71 modelos no ProgramBench com 22,00% e entre 9 no CUA-bench Work com 45,00%.
- No anúncio, a Anthropic informa que atualizou a constituição do Claude, documento que descreve sua visão para o comportamento dos modelos, e que na auditoria comportamental automatizada o Opus 5.6 e o Sonnet 5.6 igualaram ou melhoraram seus modelos recentes na maioria das medidas de comportamento desalinhado.
