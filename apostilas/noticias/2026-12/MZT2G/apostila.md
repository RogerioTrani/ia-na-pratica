# A China marcou 2027 para ensaiar o pouso e a decolagem na Lua

_2026-12-28 · noticia_

A apostila explica como o Lanyue e o Mengzhou se dividem, o que significa a lista de oito missões anunciada pela agência chinesa de voos tripulados e por que testar primeiro a parte mais difícil é uma técnica útil em qualquer projeto de tecnologia. Depois entram os outros assuntos da semana: os apagões de Microsoft, Cloudflare, Google e AWS em 2026 e a dependência estrutural por trás deles, as travas que o Google começou a implementar no Gemini contra pedidos de quebra de criptografia, os ataques cibernéticos de Natal em seis países, a disputa de chips entre EUA e China, o primeiro mergulho do submarino Almirante Karam, a observação do Hubble sobre o exoplaneta DS Tucanae A b e os números de calor e de síndrome respiratória grave no Brasil. No fim você sabe separar fato de hipótese em cada anúncio, auditar dependências compartilhadas na sua infraestrutura e montar um teste único para o ponto que hoje trava o seu projeto.

## O fato: a China deu um ano ao ensaio de pousar e decolar da Lua

![Anúncio em 25/12/2026, voo de teste do Lanyue-1 em 2027 e a meta de 2030 com tripulação.](figuras/01-o-fato-a-china-deu-um-ano-ao-ensaio-de-p.png)

_Anúncio em 25/12/2026, voo de teste do Lanyue-1 em 2027 e a meta de 2030 com tripulação._

A China marcou 2027 para o teste mais delicado do seu programa lunar. O ensaio faz parte da preparação para levar os primeiros astronautas chineses à Lua até 2030.

O anúncio foi divulgado em 25 de dezembro de 2026 pela agência de notícias oficial Xinhua e reproduzido no portal do governo chinês. Junto com o módulo aparecem as outras peças que precisam de prova em voo antes de qualquer tripulação: a nave de nova geração Mengzhou, o foguete Long March-10 e a cargueira leve Qingzhou-1.

O que dá valor à notícia é a ordem escolhida. Em vez de acumular testes do mais fácil ao mais complexo, a CMSA deu data à manobra que não admite erro: descer até o solo e subir de novo. Para quem trabalha com tecnologia, o raciocínio é transferível, e ele volta no fim desta apostila como método de trabalho.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## Por que isso importa

Pousar e decolar são duas operações que não têm segunda chance no mesmo voo. O módulo precisa executar a descida, parar no solo, acender os motores e voltar a subir sozinho, longe de qualquer equipe que possa intervir no meio do processo. Nenhuma dessas duas partes admite erro, e um defeito descoberto com tripulação a bordo não é um atraso de cronograma: é uma emergência sem aeroporto de socorro por perto.

O plano chinês resolve isso quebrando o problema em peças testáveis. Em vez de um único veículo gigante que faz tudo, são dois sistemas com funções separadas: a nave que viaja até a órbita lunar e o módulo que desce. Entre uma coisa e outra existe um encontro no espaço, o acoplamento em órbita, e cada acoplamento é a forma de validar um encontro entre naves antes que ele precise acontecer de verdade.

A consequência prática é de cronograma e de risco. Enquanto o conjunto de foguete, nave e módulo não for aprovado nos testes, a missão com gente continua sendo intenção. Quando o ensaio do pouso e da decolagem funciona, a meta deixa de ser promessa e passa a ter caminho: o risco maior foi comprado primeiro, com máquina e não com tripulação.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## Lanyue e Mengzhou: cada um cuida de um trecho

![O Lanyue e suas peças: módulo de pouso, propulsão, rover lunar e cargas científicas.](figuras/03-lanyue-e-mengzhou-cada-um-cuida-de-um-tr.png)

_O Lanyue e suas peças: módulo de pouso, propulsão, rover lunar e cargas científicas._

O Lanyue é a peça que faz o vaivém entre a órbita lunar e o solo. São dois blocos: o módulo de pouso, que desce, e o módulo de propulsão, que devolve a nave à órbita. O nome significa algo como "abraçar a lua". A descrição oficial é clara sobre a capacidade: transportar dois astronautas entre a órbita lunar e a superfície, levando também um rover lunar e cargas científicas. Na prática, isso significa que o veículo já nasce com espaço reservado para experimentos, e não só para gente.

O voo de teste Lanyue-1 será lançado por um foguete Long March-10 e tem dois objetivos declarados: examinar a capacidade de pouso e decolagem na superfície lunar e verificar o estado de funcionamento do sistema completo, do lançador ao módulo de pouso. Repare que o teste não valida só o veículo que desce: ele também prova o foguete que o levou. Um único voo serve a duas aprovações.

Quem leva a tripulação até a órbita lunar é a Mengzhou, a espaçonave tripulada de nova geração, com capacidade para até três pessoas nas missões à Lua. O primeiro voo de teste dela atende por Mengzhou-1. Nesta primeira vez não há astronautas a bordo: é a prova de sistemas da nave antes de embarcar gente.

A divisão de papéis é o ponto que costuma se perder na leitura rápida da notícia: a Mengzhou viaja, o Lanyue pousa. São duas funções diferentes, duas cadeias de falha diferentes e, por isso, duas agendas de teste diferentes. Juntas, elas formam o conjunto que precisa de aprovação antes da missão com gente, e é essa aprovação que separa um programa anunciado de um programa pronto.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## As oito missões de 2027, uma por uma

![Na lista da CMSA de 2027: oito missões, das quais quatro são voos de teste.](figuras/04-as-oito-missoes-de-2027-uma-por-uma.png)

_Na lista da CMSA de 2027: oito missões, das quais quatro são voos de teste._

A lista da CMSA tem oito missões para 2027, e ela é útil exatamente porque permite ver a estrutura do plano: metade do esforço do ano não é resultado visível, é prova de sistema. Quatro são voos de teste, todos ligados ao que um dia vai transportar pessoas.

Leia a lista separando o que é ensaio do que é operação. Ensaiar em 2027 significa que a missão tripulada à Lua ainda está na frente, e que a data de 2030 depende do resultado desses quatro voos.

- Voo de teste da nave Mengzhou-1, a espaçonave tripulada chinesa de nova geração: prova a nave que vai levar a tripulação.
- Voo de teste da Qingzhou-1, um tipo de cargueira leve: prova o reabastecimento e o transporte de cargas sem tripulação.
- Voo de verificação tecnológica do foguete Long March-10, o lançador chinês de nova geração projetado para o pouso lunar tripulado: avalia funções e desempenho, coleta dados de voo, tenta o retorno e a recuperação do primeiro estágio e coloca uma combinação de cargas em órbita.
- Voo de teste do módulo lunar Lanyue-1: Examina a capacidade de pouso e decolagem na superfície e o funcionamento integrado do lançador com o módulo.
- Chang'e-7, missão de exploração lunar lançada por um foguete Long March-5: busca avanços em levantamento de precisão da superfície, pouso em ponto escolhido, detecção por saltos em áreas de sombra permanente e um robô inteligente capaz de operar no ambiente extremo do polo sul lunar, combinando órbita, pouso, deslocamento sobre rodas e saltos.
- Duas missões tripuladas à estação espacial: mantêm a operação com gente em órbita terrestre enquanto o programa lunar é ensaiado.
- Três das oito missões (Chang'e-7, Long March-10 e Lanyue-1) servem diretamente ao esforço de exploração lunar: o ano de 2027 é, oficialmente, um ano de provas, não de chegada.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## Os apagões de 2026: o que quebrou e por que o risco continua

Tentar acessar um serviço, pagar uma conta ou trabalhar pela internet e encontrar tudo fora do ar foi experiência comum em 2026. Ao longo do ano, falhas em gigantes como Microsoft, Cloudflare, Google e Amazon Web Services (AWS) interromperam atividades de empresas, bancos e órgãos públicos em diferentes países. As origens foram variadas: erros de software, falhas em sistemas automatizados, interrupções de energia e até problemas de refrigeração em data centers.

O problema estrutural exposto pelos episódios é a dependência de poucas empresas para manter boa parte da infraestrutura digital funcionando. Mesmo quando uma organização contrata fornecedores diferentes, os serviços podem compartilhar sistemas essenciais, e uma única falha produz efeito dominó. Especialistas explicam que ter várias nuvens não garante, por si só, uma alternativa em caso de pane: redundância só existe se as cadeias de dependência também forem independentes.

Além do impacto operacional, os apagões levantaram questões de responsabilidade, contrato e ressarcimento de prejuízos. Para quem contrata serviço de nuvem, isso significa ler o que o contrato diz sobre indisponibilidade antes da próxima pane, e não depois dela.

- Fevereiro: Uma falha interna na Cloudflare afetou rotas de internet de clientes, mostrando que um provedor de rede pode ser o ponto único de falha de serviços que nunca aparecem no seu contrato.
- Maio: Um incidente térmico e elétrico em uma instalação da AWS provocou horas de interrupção, lembrando que refrigeração e energia são parte do sistema, não infraestrutura de fundo.
- Outubro: Uma falha de energia atingiu uma zona do Google Cloud no Reino Unido e afetou serviços bancários, um caso de pane de energia na nuvem com impacto bancário.
- Novembro: Uma pane no Microsoft 365 afetou ferramentas como Outlook, Teams e Copilot em mais de 70 países, com reflexos também no Judiciário brasileiro, o episódio que melhor mede o alcance de um só fornecedor.
- A leitura em conjunto: Os quatro episódios têm causas diferentes e o mesmo efeito, porque convergem para poucos provedores. Contar fornecedores no contrato não é contar caminhos independentes.

Fonte: <https://olhardigital.com.br/2026-12-28/pro/resumo-do-od-google-reforca-seguranca-do-gemini-china-mira-a-lua-e-mais/>

## Gemini ganha travas contra pedidos para quebrar criptografia

O Google começou a implementar novas proteções nos modelos Gemini Carbon e Gemini Neon para impedir que a inteligência artificial seja usada em tentativas de quebrar sistemas de criptografia. A empresa também vai atualizar sua Política de Uso Proibido de IA Generativa para deixar explícito que esse tipo de aplicação não é permitido. É o movimento típico de plataforma madura: o comportamento passa a ser bloqueado no produto e será explicitado na política.

As restrições miram solicitações que tentem enfraquecer mecanismos criptográficos, e a empresa afirma que isso não prejudica atividades legítimas de segurança digital, educação e pesquisa acadêmica. Continuam permitidas auditorias, desenvolvimento de proteções contra ataques e estudos sobre criptografia, além do apoio à migração para sistemas resistentes a ameaças de computadores quânticos.

Para quem usa IA em trabalho de segurança, a consequência é prática: o limite deixa de ser só a política da sua empresa e passa a ser também o comportamento do modelo. Teste seus fluxos de auditoria e pesquisa contra a versão atual do modelo antes de depender deles numa janela de trabalho, e guarde a versão e a data do teste, porque a política e o filtro mudam juntos.

## Ataques cibernéticos de Natal atingem seis países

Uma sequência de ataques cibernéticos atingiu empresas e instituições de seis países entre 25 e 27 de dezembro: Canadá, Austrália, Coreia do Sul, Itália, Estados Unidos e China. Os casos envolveram exposição de dados pessoais, informações de cartões e invasões a sistemas financeiros.

Os episódios incluem um possível ataque com IA na China e suspeitas de uso da tecnologia na Coreia do Sul. Repare no estatuto dessas frases: é investigação em curso, não conclusão confirmada. O que se pode afirmar hoje é o alcance e o tipo de dado envolvido; a autoria e o papel da IA permanecem hipótese em apuração.

Especialistas alertam que agentes de inteligência artificial podem executar diferentes etapas de uma invasão com pouco envolvimento humano, o que aumenta a velocidade e a escala dos ataques. A implicação defensiva é direta: se cada etapa deixa de depender de uma pessoa, o tempo entre a primeira tentativa e o estrago encurta, e a detecção precisa ser automatizada no mesmo ritmo, com alerta e resposta que não esperem o turno humano.

Fonte: <https://olhardigital.com.br/2026-12-28/pro/resumo-do-od-google-reforca-seguranca-do-gemini-china-mira-a-lua-e-mais/>

## Chips: a disputa entre EUA e China que pode apertar em 2027

A tensão entre Estados Unidos e China pode aumentar em 2027 por causa das restrições à exportação de semicondutores avançados. Pequim ameaçou adotar contramedidas caso o presidente Donald Trump sancione um projeto aprovado pelo Congresso americano que amplia os controles sobre o comércio de chips. É uma cadeia condicionada em dois degraus: primeiro a sanção, depois a resposta.

A disputa também envolve Taiwan e a pressão de parlamentares democratas sobre o governo Trump. A trégua tarifária entre os dois países foi prorrogada por seis meses, mas novas regras para semicondutores e decisões sobre o fornecimento de armas à ilha podem voltar a elevar as tensões.

Para quem planeja infraestrutura de IA, o recorte importa: prorrogação de seis meses é alívio de calendário, não mudança de política. Quem depende de hardware avançado deve tratar a janela como prazo de decisão sobre capacidade, fornecedores alternativos e cronograma de treinamento, e não como garantia de que o preço de amanhã é o de hoje.

Fonte: <https://olhardigital.com.br/2026-12-28/pro/resumo-do-od-google-reforca-seguranca-do-gemini-china-mira-a-lua-e-mais/>

## Submarino Almirante Karam faz seu primeiro mergulho de teste

O submarino Almirante Karam concluiu sua primeira navegação submersa no litoral do Rio de Janeiro. A embarcação percorreu cerca de 93 quilômetros debaixo d'água durante o teste, que avaliou sistemas de segurança, controle de profundidade e funcionamento dos equipamentos de bordo. É o tipo de prova que não simula nada: o mar valida o que o projeto prometia no papel.

O Karam é o quarto submarino convencional da Classe Riachuelo, tem 71 metros de comprimento e capacidade para 41 tripulantes. A embarcação ainda passará por novos testes antes de ser entregue à Marinha, em 2027. O número de tripulantes e o comprimento são a dimensão humana e física do programa: não se trata de um veículo remoto, mas de um sistema fechado onde cada falha de controle de profundidade atinge pessoas.

O Karam integra o programa que prepara a indústria brasileira para desenvolver um submarino de propulsão nuclear. A leitura correta é de degrau: a série convencional serve para acumular competência de construção, integração de sistemas e teste antes do salto tecnológico seguinte. Igual à lógica chinesa do módulo lunar, o programa brasileiro entrega conhecimento a cada voo, digo, a cada mergulho.

Fonte: <https://olhardigital.com.br/2026-12-28/pro/resumo-do-od-google-reforca-seguranca-do-gemini-china-mira-a-lua-e-mais/>

## Hubble flagra a estrela puxando gases de um exoplaneta

Observações do telescópio Hubble revelaram um fenômeno incomum a cerca de 140 anos-luz da Terra: parte dos gases que escapam da atmosfera de um exoplaneta parece ser atraída diretamente para sua estrela. O planeta, DS Tucanae A b, é semelhante a Netuno e perde material por causa da intensa radiação e do vento estelar.

Os pesquisadores acreditam que a interação entre os campos magnéticos dos dois corpos provoca esse movimento, num processo chamado sifonagem magnética. A palavra descreve bem o mecanismo: a atmosfera escapa do planeta e, em vez de se dispersar no espaço, é canalizada em direção à estrela. A descoberta teve participação do astrônomo brasileiro Leonardo dos Santos.

O valor científico está na escala do efeito. Se a estrela consegue remover massa suficiente de um planeta próximo, ela também altera composição e evolução desse planeta ao longo do tempo. A hipótese de trabalho é que esse tipo de interação ajuda a explicar por que planetas em órbitas apertadas chegam a estados que a nossa vizinhança não mostra. É inferência a partir de um caso observado, e não lei geral ainda comprovada.

Fonte: <https://olhardigital.com.br/2026-12-28/pro/resumo-do-od-google-reforca-seguranca-do-gemini-china-mira-a-lua-e-mais/>

## O custo do calor no trabalho

O aumento das temperaturas no Brasil tem ampliado os riscos para quem trabalha exposto ao sol e provocado perdas econômicas. Um estudo da Fundacentro aponta que, em condições extremas, trabalhadores podem precisar de pausas de quatro a sete horas para se recuperar do calor. Não é desconforto: é tempo de trabalho que deixa de existir porque o corpo não rende.

Em 2024, a redução da capacidade de trabalho gerou uma perda potencial de US$ 17,7 bilhões para o país. O termo "perda potencial" é parte do número, não enfeite: é estimativa do que deixou de ser produzido, e não um valor contabilizado como prejuízo de caixa. Os impactos são maiores em atividades como construção civil, agricultura e entregas por aplicativo, exatamente as que não podem migrar para ambiente climatizado.

As recomendações de especialistas vão na direção de mudanças nos horários de trabalho, áreas de descanso e acesso à água. São medidas de organização e infraestrutura mínima, para reduzir riscos à saúde e à renda. Quem planeja obra, safra ou operação de entrega pode tratar a janela de calor como restrição de cronograma, da mesma forma que trata chuva ou falta de energia.

Fonte: <https://olhardigital.com.br/2026-12-28/pro/resumo-do-od-google-reforca-seguranca-do-gemini-china-mira-a-lua-e-mais/>

## Síndrome respiratória grave em alta em seis estados

Seis estados brasileiros apresentam tendência de alta nos casos de Síndrome Respiratória Aguda Grave, o SRAG, segundo boletim da Fiocruz. A expressão técnica importa: a SRAG é a forma grave do quadro respiratório, a que leva à internação, e por isso é usada como indicador de pressão sobre leitos, não como contagem de casos leves.

O avanço está associado principalmente à covid-19 em parte das regiões, enquanto a influenza A também contribui para o aumento dos registros em alguns locais. O recorte regional é o que permite agir: não é um país inteiro na mesma situação, e a combinação de vírus muda de um estado para outro.

O alerta se estende a oito capitais, entre elas Belo Horizonte, Rio de Janeiro e Florianópolis. A Fiocruz também identificou a expansão da variante PJ.2.1 do coronavírus, já encontrada em 17 unidades da Federação. Para o leitor, o dado aciona duas checagens simples: calendário de vacinação em dia e máscara ou adiamento de visita quando houver sintoma respiratório em casa, especialmente com idosos.

Fonte: <https://olhardigital.com.br/2026-12-28/pro/resumo-do-od-google-reforca-seguranca-do-gemini-china-mira-a-lua-e-mais/>

## Os números da semana e o que cada um significa

Número solto engana. Abaixo, cada valor vem com unidade, comparação e o limite do que ele permite concluir.

- 2027: ano em que a China planeja testar um módulo de pouso e decolagem na superfície lunar.
- 2030: meta declarada do programa para levar os primeiros astronautas chineses à Lua.
- 8 missões e 4 voos de teste na agenda de 2027 da CMSA: metade do ano é validação de sistema, o que mede o tamanho da prudência do plano.
- 2 astronautas é a capacidade do Lanyue entre a órbita lunar e a superfície, com rover e cargas científicas. Não é a lotação da nave de viagem.
- Até 3 pessoas é a capacidade da Mengzhou em missões à Lua. É limite de projeto, informado antes do voo de teste Mengzhou-1.
- Mais de 70 países foram atingidos pela pane do Microsoft 365 em novembro de 2026, em ferramentas como Outlook, Teams e Copilot. O número mede alcance do incidente, não duração nem prejuízo.
- 6 países e 3 dias: os ataques de 25 a 27 de dezembro envolveram exposição de dados pessoais, informações de cartões e invasões a sistemas financeiros. A autoria com IA segue como suspeita, não como confirmação.
- 6 estados com tendência de alta de SRAG, 8 capitais em alerta e a variante PJ.2.1 encontrada em 17 unidades da Federação.
- 4 a 7 horas de pausa para recuperação do calor em condições extremas, segundo a Fundacentro: é tempo de trabalho perdido por exposição, e não folga prevista.
- US$ 17,7 bilhões é a perda potencial de 2024 ligada à redução da capacidade de trabalho pelo calor. Estimativa de produção não realizada, não prejuízo financeiro registrado.
- Cerca de 93 quilômetros percorridos em navegação submersa no primeiro teste do Almirante Karam, submarino de 71 metros com 41 tripulantes e entrega à Marinha prevista para 2027.
- Cerca de 140 anos-luz é a distância de DS Tucanae A b, onde parte dos gases atmosféricos parece atraída para a estrela, diz o Hubble.
- 6 meses é a prorrogação da trégua tarifária entre EUA e China, prazo que não resolve a questão dos semicondutores avançados.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## O que muda para você

Imagine que você tem um projeto de automação e sabe, sem hesitar, qual é a parte que ainda faz você adiar tudo: aquela em que ninguém garantiu que funciona, e que só aparece na frente de clientes ou de usuários reais. Agora olhe o que a CMSA fez: escolheu a manobra que não admite erro, deu a ela um ano e deixou o resto da agenda de 2027 como suporte dessa prova. Não é coragem de cronograma, é cálculo de risco.

Exemplo: Monte um teste só para essa parte mais difícil, sem tripulação a bordo no sentido prático da expressão, ou seja, sem expor ninguém. Uma função isolada, um lote pequeno, um ambiente que possa quebrar sem consequência externa, com um resultado objetivo que você consiga ler no fim: passou ou não passou. O ensaio do Lanyue-1 serve a dois propósitos de uma vez, validar o módulo e validar o foguete; seu teste também pode, desde que você escreva antes quais são as duas coisas que ele precisa provar.

A segunda mudança é de leitura de risco. Os apagões de 2026 mostram que contratar mais de um fornecedor não é o mesmo que ter alternativa, se os serviços compartilham sistemas essenciais. E as travas anunciadas no Gemini mostram que o comportamento do modelo que você usa pode mudar por decisão de plataforma, com atualização de política junto. Nos dois casos, a defesa é a mesma: saber onde está a dependência antes de ela virar incidente.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## O que fazer hoje

Cinco ações curtas, na ordem, tiradas da lógica do anúncio chinês e das lições de infraestrutura e de IA da semana. Cada uma diz onde fazer e como você sabe que deu certo.

1. Escreva em uma frase qual é a manobra mais difícil do seu projeto, aquela em que o erro não admite retrato: onde o sistema tem de fazer algo sozinho, sem você para corrigir no meio. Resultado esperado: uma frase com sujeito, ação e o que falha se der errado.
2. Monte um teste exclusivo para essa parte, em ambiente onde a falha não atinge ninguém. Resultado esperado: um único resultado objetivo, do tipo passou ou não passou, sem depender de opinião.
3. Dê uma data ao teste, com ano, mês e dia, e trate a data como compromisso de agenda, não como intenção. Resultado esperado: teste marcado no calendário com hora e responsável definidos.
4. Liste as dependências compartilhadas dos seus serviços críticos, indo além do nome do fornecedor até o que é comum por baixo: rede, energia, identidade, região, orquestração de dados. Resultado esperado: uma lista que mostra onde duas contratadas diferentes caem juntas, como nos incidentes de 2026.
5. Grave a versão e a data do comportamento de IA que você usa hoje, inclusive filtros e política de uso, e teste seus fluxos legítimos de auditoria e pesquisa contra essa versão. Resultado esperado: um registro que permita comparar o comportamento antes e depois de qualquer atualização anunciada pela plataforma.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## O que conferir antes de confiar

Nem todo anúncio tem a mesma solidez, e a diferença está no tipo de documento e no que ele fixa. Antes de repetir qualquer número desta apostila numa decisão, confira os pontos abaixo.

- A lista de missões da CMSA veio a público no aviso que convida o público a propor os logotipos das missões de 2027, com os detalhes das missões. É anúncio de agenda: confirme se a janela de lançamento foi depois confirmada, porque o documento não fixa mês de cada voo.
- Separe ensaio de operação: o anunciado é um teste de pouso e decolagem. Não existe, no anúncio, voo com gente à Lua em 2027.
- Trate 2030 como meta declarada do programa, e não como data contratada.
- Nos bloqueios do Gemini, a atualização da Política de Uso Proibido de IA Generativa foi anunciada como próxima. Confira a versão publicada e a data da última modificação antes de afirmar o que está ou não permitido, e registre que os modelos citados são o Gemini Carbon e o Gemini Neon.
- Nos ataques de Natal, a participação de IA é apontada como possível na China e suspeita na Coreia do Sul. Reproduza o grau de confirmação, nunca como fato concluído.
- Na disputa de chips, a contramedida chinesa está condicionada à sanção de um projeto aprovado pelo Congresso americano. Condicionais não são medidas em vigor.
- No caso do Almirante Karam, a distância percorrida é aproximada, cerca de 93 quilômetros, e a entrega à Marinha em 2027 ainda depende de novos testes.
- No estudo da Fundacentro, as pausas de quatro a sete horas valem para condições extremas e a cifra de US$ 17,7 bilhões é perda potencial de 2024. Não generalize para todo dia útil nem para perda contabilizada.
- No boletim da Fiocruz, "tendência de alta" é leitura epidemiológica por região: confira o estado e a capital que você precisa, porque a combinação de vírus difere entre eles.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## Glossário

- Módulo de pouso: A parte do Lanyue que desce da órbita lunar até a superfície.
- Módulo de propulsão: A parte do Lanyue que empurra o conjunto de volta à órbita depois do pouso.
- Acoplamento em órbita: Manobra de unir duas naves já em órbita, usada para validar cada encontro entre elas antes de depender dele com tripulação.
- Veículo lançador: O foguete que coloca a carga em órbita. Aqui, o Long March-10, projetado para o pouso lunar tripulado, e o Long March-5, usado no Chang'e-7.
- Sifonagem magnética: Processo em que a interação entre campos magnéticos de uma estrela e de um planeta canaliza gases que escapam da atmosfera planetária em direção à estrela.
- Vento estelar: Fluxo de partículas emitidas por uma estrela, que junto da radiação arranca material da atmosfera de planetas próximos.
- Criptografia: Conjunto de técnicas que torna legível só para quem tem a chave certa. Enfraquecer um mecanismo criptográfico é reduzir essa garantia.
- Sistemas resistentes a ameaças de computadores quânticos: algoritmos criptográficos pensados para continuar seguros mesmo diante de ataques com computação quântica.
- Agente de IA: Programa que executa etapas sucessivas de uma tarefa com pouco envolvimento humano, o que pode acelerar também uma invasão.
- SRAG: Síndrome Respiratória Aguda Grave, a forma séria de infecção respiratória, usada como indicador de pressão sobre leitos e internações.
- Ponto único de falha: Componente compartilhado por serviços que aparentam ser independentes e cuja pane derruba todos de uma vez.

## Para onde ir depois

Há três caminhos naturais depois desta leitura: acompanhar o calendário oficial das missões, ler o texto da política que muda o comportamento da IA que você usa e refazer a sua própria lista de dependências.

- Acompanhe o anúncio da CMSA nas páginas oficiais do governo chinês, onde a lista das oito missões de 2027 foi publicada, e depois as confirmações de cada voo de teste.
- Leia a Política de Uso Proibido de IA Generativa e as diretrizes de uso dos aplicativos Gemini para comparar o texto publicado com a mudança anunciada pelo Google.
- Pratique o método escolhido pela CMSA no seu projeto: o teste único da manobra mais difícil, com data marcada, e repita o ciclo a cada bloqueio que você vem adiando.
- Aprofunde a auditoria de dependências compartilhadas nos seus serviços críticos, usando os incidentes de 2026 como checklist de causas: software, automação, energia e refrigeração.
- Siga os desdobramentos das investigações sobre os ataques de 25 a 27 de dezembro antes de assumir que houve uso de IA nas invasões.

Fonte: <https://english.www.gov.cn/news/202612/25/content_WS6b2dbf5ac6d00ca5f9a0f187.html>

## Além do vídeo

- A série de retrospectivas de 2026 a que o balanço dos apagões pertence não caberia no vídeo: ela reúne os incidentes do ano e explica como as falhas se espalham.
- Notícia relacionada: A China concluiu investigações comerciais contra os Estados Unidos sem revelar os resultados.
- Notícia relacionada: A crise da Volkswagen diante do avanço das montadoras chinesas e dos carros elétricos.
- Notícia relacionada: A Apple superou rivais em um ano turbulento mantendo gastos mínimos em IA.
