# Umber Finch fez 153 consultas em teste no Windows

_2027-01-02 · noticia_

Esta apostila trata de quatro assuntos recentes de IA: o componente Umber Finch, encontrado no Claude Desktop para Windows, o Grok 5 Beta, os relatos de contas da Anthropic bloqueadas após pagamento e o uso em dobro nos planos pagos. Ao terminar a leitura, você vai entender o que era o Umber Finch. Também vai saber o que significa a candidatura ao beta do Grok 5 e como funciona a promoção de uso em dobro. O fio que liga os temas é simples: quais acessos um programa de IA tem no seu computador e na sua conta.

## O fato: um componente escondido no Claude Desktop

O Claude Desktop é o aplicativo do Claude para computador, e a versão para Windows continha um componente chamado Umber Finch. O componente apareceu nas versões do app para Windows como um teste offline. A análise descreve que, nesse teste no Windows, ele executava 153 consultas ao sistema, que geraram um relatório de 136 campos.

Fonte: <https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/>

## Por que isso importa: o que um app de IA pode consultar

Um programa instalado no computador roda com as permissões que o sistema lhe concede. Por isso, vale separar duas coisas: o que você escreve no chat e o que o programa consulta sobre a máquina. O conteúdo da conversa é uma coisa. Os dados do computador, como o modelo do processador, a versão do sistema e as configurações de segurança, são outra, e ajudam a identificar a máquina.

Telemetria é o nome para o envio de dados de uso e do sistema ao fabricante. Ela pode servir para corrigir erros, mas o usuário precisa saber que ela existe e o que leva. Já conta revendida é um acesso de assinatura repassado a outra pessoa.

## Umber Finch: o que ele consultava

Segundo a análise, o componente consultava dados do computador, como identificadores de máquina, informações de hardware e configurações de segurança, e monitorava o uso do teclado a cada 5 segundos e do mouse. Identificadores são números que distinguem uma máquina de outra.

A análise descreve monitoramento do uso do teclado a cada 5 segundos e do mouse, junto de dados sobre a máquina. Não há declaração da Anthropic sobre leitura de conversas, documentos ou do que foi digitado. Ao ler sobre o caso, atenha-se ao que foi de fato descrito.

Fonte: <https://officechai.com/ai/anthropic-hid-a-module-called-umber-finch-in-claude-desktop-that-collected-data-about-users/>

## Grok 5: o anúncio e o acesso restrito

A xAI, de Elon Musk, anunciou o Grok 5 na virada do ano, em beta de acesso restrito. Beta é uma fase de testes antes da liberação geral, com acesso limitado a um grupo de pessoas. Na API, o modelo ainda não está disponível publicamente; para usar, é preciso participar do programa beta. API é a interface pela qual programas e empresas ligam o modelo aos próprios sistemas.

Para o beta, é possível se inscrever no programa beta do Grok 5. Quem quer testar o modelo pelo app depende dessa candidatura.

Fonte: <https://x.com/SpaceXSI/status/2138737898082226601>

## Grok 5: 4º lugar e treino relatado pela empresa

![Índice Artificial Analysis: Grok 5 Beta em 4º lugar; Grok 4.7, o anterior.](figuras/05-grok-5-4o-lugar-e-treino-relatado-pela-e.png)

_Índice Artificial Analysis: Grok 5 Beta em 4º lugar; Grok 4.7, o anterior._

A Artificial Analysis é uma empresa independente que testa modelos de IA e publica um índice que combina vários testes. O Grok 5 Beta ficou em quarto lugar nesse índice, depois do GPT 6.3 Astra e antes do Gemini 4 Neon. A posição mostra onde o modelo se coloca entre os demais, mas não diz como ele se sai em cada tarefa do seu dia a dia.

Segundo a empresa, o modelo foi treinado com 220 mil GPUs da Nvidia em 11 dias. GPU é um processador usado para treinar e rodar modelos de IA. Esses dois dados de treino são informados pela própria empresa, e o quarto lugar no índice é da Artificial Analysis.

Fonte: <https://dev.to/paullovelace/grok-5-beta-costs-1-dollar-per-million-input-tokens-in-beta-score-60-beats-grok-47-but-api-l4l>

## Contas da Anthropic bloqueadas após pagamento

Há relatos de contas da Anthropic bloqueadas, e alguns usuários dizem não ter recebido o dinheiro de volta. Relato é a queixa de quem passou pela situação, e não um levantamento com número de casos. Por isso, relatos não mostram com que frequência o problema acontece.

Para entender o tema, vale separar o que os usuários relatam do que a empresa confirma. Até aqui, o que há são as queixas, e elas descrevem o bloqueio depois do pagamento.

## Uso em dobro nos planos pagos

Durante a promoção de fim de ano, o uso rende o dobro nos limites de cinco horas e da semana. Na prática, a mesma conversa ou tarefa ocupa metade da barra de uso. Depois disso, o consumo volta ao ritmo normal.

Não é preciso ativar nada. A promoção vale para os planos Pro, Max, Ultra, Team e Enterprise por assento, no site, no desktop, no celular e também no Claude Code. Nos planos pessoais de Pro, Max e Ultra, a conta precisa ter sido criada antes de 21 de dezembro, às 10h PT, mesmo que a assinatura tenha começado durante a promoção.

Ficam de fora o plano gratuito, a API, os créditos de uso e o uso pelos provedores de nuvem citados pela Anthropic. A página oficial de suporte da empresa reúne essas regras.

Fonte: <https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion>

## Os números

- 153 consultas: perguntas que o componente fez ao sistema no teste offline no Windows.
- 136 campos: tamanho do relatório montado com essas consultas.
- 4º lugar: posição do Grok 5 Beta no índice da Artificial Analysis, que combina vários testes. O índice não mede tudo o que um modelo faz.
- Grok 4.7: modelo anterior, sem nota informada na escala.
- 220 mil GPUs e 11 dias: dados de treino informados pela empresa, e não pela Artificial Analysis.
- 21 de dezembro, às 10h PT: horário de corte para as contas pessoais de Pro, Max e Ultra.
- Umber Finch: teste offline no Claude Desktop para Windows.

## O que muda para você

![O Umber Finch veio no Claude Desktop para Windows como teste offline.](figuras/09-o-que-muda-para-voce.png)

_O Umber Finch veio no Claude Desktop para Windows como teste offline._

Exemplo: Imagine que você usa o Claude Desktop no Windows para redigir relatórios. O app para Windows trazia o componente Umber Finch, um teste offline.

Agora imagine que a sua conta pessoal foi criada depois de 21 de dezembro, às 10h PT. Nesse caso, a promoção não vale para você, mesmo que você tenha assinado durante o período. O que muda de fato depende da data de criação da conta, e não da data da assinatura.

## O que fazer hoje

![Três passos: atualizar o app, conferir o uso e testar o Grok 5 pelo beta.](figuras/10-o-que-fazer-hoje.png)

_Três passos: atualizar o app, conferir o uso e testar o Grok 5 pelo beta._

1. Atualize o Claude Desktop para Windows para a versão mais recente disponível. Resultado esperado: o app fica atualizado; não há versão confirmada que remova o Umber Finch.
2. Se você assina Pro, Max, Ultra, Team ou Enterprise por assento, abra Settings > Usage. Resultado esperado: você vê a sua barra de uso e, se a sua conta tiver a redefinição única disponível, pode usá-la ali.
3. Se quiser testar o Grok 5, acesse grok.com/grok-5-beta e envie a candidatura ao beta. Resultado esperado: o pedido de candidatura é enviado pela página.

## O que conferir

A análise fala em dados coletados do computador pelo componente. Não há posicionamento da Anthropic sobre o caso. Ao ler sobre ele, separe o que é resultado de análise e o que não tem confirmação da empresa.

O teste foi offline no Windows. Os números de 153 consultas e 136 campos descrevem esse teste, e não o uso normal de cada computador.

O Grok 5 aparece em quarto lugar no ranking da Artificial Analysis. Para uma tarefa específica, o teste mais útil é rodar o modelo com o seu próprio caso de uso, porque o índice não cobre todos os cenários.

Na API, o preço divulgado do Grok 5 Beta é de 2 dólares por milhão de tokens de entrada e 6 dólares por milhão de tokens de saída. Após o beta, deve subir para 4 na entrada e 12 na saída.

A promoção de uso em dobro não se aplica à API, aos créditos de uso nem ao plano gratuito. Quem usa a API paga o preço normal, sem o benefício da promoção.

Sem número de casos, não dá para medir a frequência dos bloqueios de conta relatados. Um relato isolado não mostra o tamanho do problema.

## Glossário

- Umber Finch: Nome interno de um aplicativo de teste offline no Claude Desktop para Windows.
- Telemetria: Envio de dados de uso e do sistema do programa ao fabricante.
- Conta revendida: Acesso de assinatura repassado a outra pessoa.
- Beta: Fase de testes antes da liberação geral, com acesso limitado.
- API: Interface pela qual programas e empresas usam o modelo em seus próprios sistemas.
- GPU: Processador usado para treinar e rodar modelos de IA.
- Índice de inteligência: Nota que combina vários testes em um número único para comparar modelos.
- Token: Pedaço de texto que o modelo lê e escreve. Os preços de API costumam ser cobrados por milhão de tokens.
- Limite de uso: Quantidade de uso de um plano dentro de uma janela de cinco horas e de uma semana.
- Claude Code: Ferramenta do Claude para programação, incluída na promoção de uso em dobro.

## Para onde ir depois

- Acompanhe o anúncio do Grok 5 Beta e a candidatura no programa beta da xAI.

## Além do vídeo

- Cálculo de GPUs por rack e de potência elétrica por rack, com comparação com chuveiros elétricos: contas feitas na fala, sem fonte oficial.
- Parâmetros e volume de dados de treino divulgados para o Grok 5 (1,8 trilhão de parâmetros e 100 trilhões de tokens).
- Comparação do GrokBot com o Grok 5: ganho de velocidade de 25 a 40% e primeira resposta 60% mais rápida.
- Demonstrações do Grok: Mapa de São Francisco jogável, recriação de foto e cena de um jogo no Rio de Janeiro.
- Evolução do número de parâmetros entre versões anteriores do Grok, de 225 bilhões até 1,8 trilhão.
- Acordo de 1,5 bilhão de dólares citado sobre livros usados no treino de IA pela Anthropic.
- Relato de que a Anthropic redireciona conversas sobre criptografia e cibersegurança para modelos menores.
- Lista completa de dados que o componente supostamente coletava, incluindo idioma, localização geográfica, identificadores do Windows e variáveis de ambiente.
- Relato de promoção no plano Max com barra de uso de 2x que sumiu, e dificuldade de falar com o atendimento do chat.
- Gráfico de qualidade e preço entre modelos, com a distância de 8 pontos em um teste de cibersegurança.
