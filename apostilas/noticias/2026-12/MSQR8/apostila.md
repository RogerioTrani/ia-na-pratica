# Google Research acertou 19 de 20 moléculas de primeira

_2026-12-25 · noticia_

O Google Research publicou em 23 de dezembro de 2026 um método de elucidação de estrutura molecular por RMN que combina regras de química, aprendizado de máquina tridimensional e um time de agentes rodando no Teamwork, do Google Antigravity. Nesta apostila, você aprende o que é o problema inverso do RMN, por que uma fórmula sozinha não resolve, como os cinco pilares do método funcionam e o que cada número do teste significa de verdade. Você vai saber ler um resultado de benchmark agêntico sem confundir conectividade com identidade, similarity com prova e acerto em conjunto curado com validade geral. A apostila também explica como os autores descrevem recriar o ambiente no Antigravity, o que o relatório técnico libera junto e quais conferências continuam sendo sua. No fim, você tem um roteiro prático para aplicar o padrão, medição real, loop de verificação, trilha de evidência e revisão humana, na sua próxima tarefa com agentes.

## O anúncio: conectividade certa em 19 de 20 no primeiro palpite

Em 23 de dezembro de 2026 o blog do Google Research publicou 'Transforming raw NMR spectra into precise molecular structures', assinado por Hadi Tavassol, pesquisador visitante (Visiting Faculty Researcher), e Eric First, engenheiro de software, ambos do Google Research. O post apresenta um sistema de IA guiado por cientista que transforma dados experimentais de ressonância magnética nuclear em estruturas moleculares candidatas, combinando ferramentas de química baseadas em regras, aprendizado de máquina tridimensional e agentes de IA colaborando. O relatório técnico que acompanha o anúncio, 'Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data', traz no elenco também Wujing Xian, Shashir Reddy, Vahab Mirrokni e MohammadHossein Bateni.

A peça que roda os agentes é o Teamwork, o recurso de vários agentes do Google Antigravity, acionado pelo comando /teamwork. A elucidação científica é uma aplicação de pesquisa montada sobre esse recurso, e não um produto comercial validado: o que existe publicado é o método, o benchmark e os guias de reprodução.

O resultado central é preciso e estreito. No conjunto curado de 20 problemas, a conectividade saiu correta em 19 já no primeiro palpite, 95,0% medidos por correspondência exata de SMILES canônico, com Tanimoto = 1,00. Na execução o sistema trabalha sozinho, sem consultar banco externo nenhum, e a estereoquímica aparece como proposta revisável, não como medição concluída.

Fonte: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>

## Por que isso importa: a estrutura decide a propriedade

As propriedades físicas, eletrônicas e biológicas de um composto dependem da estrutura bidimensional exata e da forma tridimensional. Uma única ligação desalinhada ou um estereocentro invertido já chega para transformar um candidato terapêutico em composto inativo e mandar anos de bancada para o lixo. Estereocentro é um ponto da molécula em que os vizinhos podem se organizar em duas versões espelhadas; inverter esse ponto é virar uma luva do avesso: mesmo conjunto de átomos, outro encaixe no mundo.

O relatório técnico cita dois casos de 2026 para dimensionar o erro de um único sítio. Na síntese do rhabdobranin, corrigir um esterocentro invertido revelou atividade antibiótica potente contra bactérias Gram-negativas resistentes, atividade ausente na estrutura nominal. No líder antimalárico Benthol A, fluxos de probabilidade erraram 1 de 35 esterocentros, e foi preciso uma síntese total de vários anos para descobrir.

Formas diferentes compartilham peso e fórmula idênticos, então a fórmula sozinha não resolve. É por isso que a comunidade usa RMN para mapear a estrutura real, e é por isso que síntese rápida, descoberta de fármacos e laboratórios automatizados precisam de conferência estrutural em volume: quanto mais a máquina fabrica, mais a máquina precisa verificar.

Fonte: <https://arxiv.org/html/2612.28288v2>

## O problema inverso: voltar do espectro para a molécula

A ressonância magnética nuclear coloca a amostra num campo magnético forte e mede como os núcleos absorvem e reemitem energia de radiofrequência. Os sinais revelam informações sobre o ambiente químico dos átomos e ajudam a inferir a estrutura. No fluxo de rotina, o conjunto experimental traz a fórmula molecular, o solvente, os multipletos de ¹H em 1D e as listas de picos de ¹³C em 1D, estes últimos com edição de multiplicidade por DEPT, além de espectros 2D quando existem.

Inverter essa informação é o problema inverso do RMN: sair do dado experimental e chegar à conectividade bidimensional, chamada de Level-1, e à configuração tridimensional, chamada de Level-2, descrita por R/S e E/Z nas regras Cahn-Ingold-Prelog. O espaço de candidatos cresce de forma combinatória com o número de átomos pesados e não sobe de maneira monotônica com o IHD, o índice de deficiência de hidrogênio, a soma de anéis e ligações pi: ele costuma explodir na insaturação intermediária, que é justamente a região de muito composto de interesse.

O espectro atrapalha de várias formas ao mesmo tempo. Multipletos de acoplamento homonuclear J se sobrepõem nas regiões alifática e aromática. Prótons lábeis e trocáveis, de OH, NH, SH e CO2H, mudam de posição conforme o solvente que faz pontes de hidrogênio ou desaparecem por troca com deutério. Dinâmica conformacional perturba o blindagem local. No resultado prático, regioisômeros ou diastereômeros que compartilham de 53% a 95% do esqueleto podem ficar a menos de 0,2 ppm de diferença média de deslocamento em ¹H.

Por isso o 2D existe e por isso ele custa caro. O ¹H tem razão giromagnética alta e 99,98% de abundância natural, então o 1D sai em segundos ou minutos com amostra de sub-migrama. O ¹³C tem 1,1% de abundância natural, o que impõe incrementos na dimensão indireta e atrasos de relaxação, e pares vizinhos de ¹³C-¹³C aparecem com probabilidade natural de cerca de 1,2 × 10⁻⁴, o que trava experimentos como 1,1-ADEQUATE e INADEQUATE 2D. Suites 2D completas em intermedirios de baixa massa ou instáveis pedem horas de espectrômetro de alto campo.

Fonte: <https://arxiv.org/html/2612.28288v2>

## Por que o time trabalhou sem banco de dados

Os métodos automáticos de elucidação se dividem em três famílias. A primeira recupera vizinhos mais próximos de bibliotecas espectrais e casa fragmentos, como fazem sistemas baseados em nmrshiftdb2. A segunda aprende a mapear espectro em estrutura com decodificadores de passagem única, transformers, set transformers, difusão e variantes contrastivas acopladas a busca evolutiva. A terceira é a elucidação computadorizada clássica, que enumera isômeros sistematicamente e ranqueia deslocamentos previstos, incluindo pipelines que vão do espectro bruto à estrutura com probabilidade.

O time do Google Research escolheu um quarto caminho: raciocínio químico sem recuperação de biblioteca. O pipeline opera apenas com regras de quimioinformática, equações de química física-orgânica e simulação direta tridimensional, e não consulta bibliotecas espectrais, registros químicos como PubChem, ChemSpider e NIST, nem tabelas de correspondência. Os agentes recebem só fórmula, solvente e listas de picos experimentais, sem gabarito e sem web.

A motivação é dupla. Composto novo de edição de esqueleto, biblioteca de química medicinal e biossíntese projetada simplesmente não está catalogado, e recuperação sofre perda grave de recall fora da distribuição, enquanto decodificadores autoregressivos degradam em massa molecular alta e IHD alto porque não têm verificação física embutida. E banco de dados propaga erro histórico: a literatura e os repositórios comunitários carregam erros constitucionais, estereoquímicos, tautoméricos e de leitura de picos, e o sistema de recuperação trata a entrada guardada como verdade e repete o erro com similaridade alta. Construir hipóteses do zero e auditar cada candidato por simulação direta permite contestar a atribuição errada em vez de copiá-la.

Fonte: <https://arxiv.org/html/2612.28288v2>

## O que o sistema recebe e o que devolve

A entrada é a fórmula química, o solvente e as listas de picos medidos em RMN 1D, de hidrogênio-1 e carbono-13. São listas de picos e multipletos já extraídos do sinal do instrumento, no formato em que o protocolo do benchmark foi montado. Quando os dados de ¹³C faltam, o pipeline troca automaticamente para modo só de ¹H.

A saída é uma lista ranqueada de estruturas candidatas, com primeiro, segundo e terceiro palpites, cada uma acompanhada de estereoquímica proposta e de trilha de evidências auditável. Em cada problema os sistemas entregaram um ranqueamento, e não uma resposta final. O desenho existe para apertar o método.

Os espectros 2D que aparecem na comparação são simulados, e não medidos. Eles calculam correlações diferenciais entre os candidatos no topo, COSY, HSQC editado, HMBC e NOESY, para indicar os picos cruzados esperados que separam isômeros parecidos e sugerir um experimento 2D de confirmação. Este trabalho não confrontou esses 2D simulados com espectros 2D experimentais. A própria página explica por que o passo existe: nos isômeros próximos que sobram, o 1D de rotina não basta para decidir.

Fonte: <https://arxiv.org/html/2612.28288v2>

## Como usar esta lista

A seguir vem a lista dos cinco pilares do método, na ordem em que ele trabalha: regras de química, time de agentes com teste simulado, críticos adversariais, juízes finais com trilha de evidência e a bancada interativa. Todos os pilares fazem a mesma coisa por ângulos diferentes: transformar um palpite único e não verificável em hipóteses testadas contra uma medição do mundo real, com registro do porquê de cada decisão.

A lista serve a dois públicos. Ao químico, porque descreve o que é automatizado, o que continua humano e o que ainda pede experimento. A quem opera agentes de IA em produto, porque o padrão é transferível: defina a medição real, confronte cada candidato com ela, registre a evidência de cada decisão e mantenha um verificador independente no caminho, com revisão humana assinando o fim.

Fonte: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>

## Por onde começar

Os autores descrevem como recriar o ambiente na própria máquina e apresentam o caminho como possível até com pouca experiência de programação. Abaixo está o percurso na ordem, com o que você deve ver em cada etapa para saber que funcionou. A descrição do ambiente não estabelece que todo usuário ou equipamento reproduza os resultados, e a avaliação prática cabe a profissionais qualificados.

1. Reúna a entrada real de cada problema: A fórmula química, o solvente e as listas de picos medidos em RMN 1D de ¹H e de ¹³C. Resultado esperado: um conjunto por composto, sem depender de nenhum espectro 2D para começar.
2. Alimente o relatório técnico no Google Antigravity e acione o Teamwork pelo comando abaixo. Resultado esperado: o harness multiagente montado, com os agentes construtores especializados entrando em cena.
3. Deixe o verificador independente revisar a química e o código antes da primeira análise. Resultado esperado: a configuração declarada utilizável antes de você tocar no primeiro espectro, com o pipeline de teste passando.
4. Rode as rodadas do simulador em camadas sobre dezenas a centenas de candidatos em 2D e 3D. Resultado esperado: a lista de isômeros encolhendo a cada rodada, com a previsão de cada candidato comparada ao dado experimental.
5. Passe o resultado pelo time adversarial e pelos juízes de raciocínio químico. Resultado esperado: ajustes direcionados nas ligações ou na forma tridimensional e um ranqueamento final com trilha de evidências por candidato.
6. Abra a bancada interativa e digite as suas moléculas em SMILES para comparar hipóteses concorrentes lado a lado. Resultado esperado: ver quais traços estruturais e quais picos separam os isômeros quase idênticos e por que um candidato aparece à frente do outro.
7. Use os prompts prontos, o checklist de controle de qualidade e os testes automatizados que vêm na informação suplementar do relatório. Resultado esperado: repetição do fluxo com conferência objetiva em vez de confiança na saída.
8. Para os isômeros que continuarem empatados, planeje o experimento 2D dirigido pelos picos cruzados simulados. Resultado esperado: medição de confirmação pontual, e não varredura por tentativa e erro.

```
/teamwork
```

Fonte: <https://antigravity.google/docs/teamwork/>

## Regras de química o tempo todo

Primeiro pilar, e no original ele se chama 'Strict chemistry rules'. Ferramentas automáticas de programação conferem, o tempo todo, se cada molécula proposta respeita as restrições de estrutura e de geometria tridimensional implementadas no sistema. As regras excluem os candidatos que as violam antes de qualquer ranqueamento, o que já tira do jogo valências impossíveis, geometrias incompatíveis e configurações que a química não sustenta.

Para que serve na prática: É a cerca que mantém o espaço de busca dentro do território quimicamente coerente, em vez de deixar o modelo propor qualquer grafo que pareça plausível num texto. Quando escolher confiar nele: quando você precisa de volume de candidatos sem perder sanidade estrutural.

O limite é a cobertura das próprias regras. Passar nessas verificações não prova viabilidade real, identidade nem correção estereoquímica. Você ganha automação em parte das verificações estruturais, dentro do que as regras implementam e com revisão científica por cima.

- Tecnologia: Ferramentas automáticas de química baseada em regras, aplicadas de forma contínua sobre candidatos 2D e 3D.
- Como começar: Trate o gate de regras como peneira de entrada do seu pipeline de agentes, e não como veredito, o que passa ali ainda precisa de simulação direta e de revisão humana.

Fonte: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>

## Dezenas a centenas de candidatos

Segundo pilar, 'AI teamwork and simulated testing' no anúncio. Um time de agentes roda várias rodadas de teste sobre dezenas a centenas de candidatos em duas e três dimensões. O avaliador é um simulador em camadas: princípios de física, ferramentas de quimioinformática, bibliotecas científicas de código e modelos neurais abertos, caso do NMRNet, construído sobre o Uni-Mol. Em cada rodada, a previsão do candidato é comparada com o dado experimental e a lista de isômeros encolhe.

É o pedaço que mais conversa com quem usa agentes: a equipe não vota numa opinião, ela submete cada hipótese a um programa que devolve um número confrontável com a medição do laboratório. O simulador inicia numa máquina comum, com física embutida, e aceita modelos neurais 3D abertos plugáveis, o que permite trocar o preditor sem desmontar o loop.

Duas ressalvas que sustentam a leitura do resultado. Encolher a lista não garante o acerto: o critério do benchmark é o Level-1, a comparação do bloco inicial de 14 caracteres do InChIKey, sem avaliação de estereoquímica. E os endereços de NMRNet e Uni-Mol constam nos links do anúncio oficial; as páginas de destino dos dois não foram lidas por inteiro nesta apuração, então a relação entre os dois componentes é a que o relatório afirma.

- Tecnologia: Simulador em camadas com física, quimioinformática, bibliotecas científicas e modelos neurais abertos (NMRNet sobre Uni-Mol).
- Começo sugerido: Mantenha o candidato com identificação estável em cada rodada, para que a comparação entre rodadas e a auditoria posterior apontem sempre para a mesma estrutura.

Fonte: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>

## Agentes que atacam a própria proposta

Terceiro pilar, o time de críticos que no anúncio atende por 'Self-correcting AI critics'. Um grupo adversarial de agentes estressa as formas propostas e procura divergências entre a simulação e a medição real. Quando uma inconsistência aparece, o time sinaliza na hora, faz ajustes direcionados nas ligações químicas ou na forma tridimensional e manda o candidato de volta pelo loop de testes.

A lógica é a mesma de um red team de código: quem construiu a hipótese não é quem fecha a conta. Um agente de ataque tem incentivo estrutural para buscar onde o candidato mente, e o loop testa, critica e refina os candidatos em várias rodadas, antes das checagens finais.

A procura é por inconsistências, e não há garantia de que todas sejam detectadas. A equipe científica orientou o desenho, e o Teamwork usa um verificador independente para conferir química e código, o que não é validação experimental externa. O estudo compara configurações e sugere contribuição conjunta da orquestração e da verificação; ele não isola um efeito atribuído só ao grupo adversarial.

- Tecnologia: Revisão adversarial em loop, com ajuste direcionado de ligações e de geometria 3D antes de nova rodada de teste.
- Começo sugerido: Dê ao crítico acesso ao dado medido e à simulação do candidato, e não só à conclusão do agente construtor; sem os dois, a crítica vira opinião.

Fonte: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>

## Checagem final com trilha de evidência

Quarto pilar, 'Final safeguards and evidence'. Antes de fechar, juízes de raciocínio químico revisam simetria molecular, sobreposição de sinais e condições de laboratório, três fontes clássicas de erro que um cálculo de similaridade puro não enxerga: dois candidatos podem ser a mesma molécula escrita duas vezes, picos podem estar se escondendo embaixo de outros e a condição medida no equipamento não é a condição ideal do modelo.

A saída é uma lista ranqueada de estruturas candidatas, cada uma com estereoquímica proposta e trilha de evidências auditável. É essa trilha que permite auditoria depois: o ranqueamento é a proposta revisável do método, apresentada com o apoio de cada decisão.

Para quem monta agentes, o recorte é direto: ranqueamento sem evidência é caixa-preta. A trilha é o que transforma a resposta em algo que um segundo profissional consegue contestar com fundamento.

- Tecnologia: Juízes de raciocínio químico sobre simetria, sobreposição de sinais e condições experimentais, com registro auditável por candidato.
- Começo sugerido: Exija que cada posição do ranqueamento venha com o conjunto de decisões que a produziu, para que a revisão humana comece do ponto mais barato.

Fonte: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>

## Bancada interativa para o químico

Quinto pilar, 'Interactive analysis and structure ranking'. A bancada foi montada com o Gemini 4 Argon, modelo de IA da própria empresa, e coloca o químico dentro do loop: explorar os espectros, testar as próprias estruturas e digitar moléculas em SMILES, a notação que descreve a estrutura em texto, para provar hipóteses concorrentes.

A bancada foca nos traços estruturais e nos picos de RMN que separam isômeros quase idênticos, então fica visível por que um candidato aparece à frente do outro. No exemplo mostrado pela página, a comparação envolve a fórmula C₁₃H₁₂N₂O₄ em CDCl₃, lado a lado.

O valor aqui não é conveniência: É o lugar onde a supervisão humana deixa de ser assinatura no fim e passa a ser intervenção com informação. Você vê o mesmo dado que o agente viu e discorda com argumento.

- Tecnologia: Ambiente interativo construído com o Gemini 4 Argon, entrada e edição de moléculas em SMILES, comparação de candidatos lado a lado.
- Começo sugerido: Entre com dois candidatos seus, e não só com os do sistema, e use a diferença de picos para decidir o que merece medição de confirmação.

Fonte: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>

## Os números

![No primeiro palpite, o time acertou 95,0% das conectividades, 19 de 20.](figuras/13-os-numeros.png)

_No primeiro palpite, o time acertou 95,0% das conectividades, 19 de 20._

Cada número abaixo vem com a unidade e com o que ele não autoriza concluir. No primeiro palpite, o time acertou 95,0% das conectividades, 19 de 20; dentro dos três primeiros candidatos, chegou a 100,0%, ou 20 de 20. Os 100,0% querem dizer que a conectividade certa sempre estava entre as três primeiras da lista, e nada além disso. Não há estatísticas Level-2 de estereoquímica.

A similaridade média de conectividade por Tanimoto no primeiro palpite foi 0,98 nas 20 questões, e o único erro de top-1 registrou 0,66 nesse índice. São similaridades de conectividade por impressão digital molecular: os dois números não estabelecem equivalência funcional, segurança nem identidade química completa, e não querem dizer estereoquímica determinada para as 19 estruturas. Descrever a molécula errada como vizinha da certa seria concluir demais.

- 95,0% (19 de 20): acerto de conectividade Level-1 no primeiro palpite, no conjunto curado de 20 problemas; não é acerto da estrutura tridimensional completa.
- 100,0% (20 de 20): presença da conectividade correta dentro dos três primeiros colocados; mede a utilidade do ranqueamento, não a capacidade de apontar a resposta única.
- 50% a 80%: faixa de top-1 no Level-1 alcançada pelos cinco concorrentes individuais sob a mesma entrada; é um intervalo, não uma nota única.
- 0,98 e 0,66: Tanimoto médio no top-1 e Tanimoto do único erro de top-1; similaridade de fingerprint, não identidade molecular.
- 14 caracteres: tamanho do bloco inicial do InChIKey comparado pelo critério Level-1; é isso que a acurácia mede.
- 18 de 20: casos que também pertencem ao conjunto de teste reservado do NMRGym.
- 0,101 a 0,168 ppm: erro médio absoluto (MAE) da simulação direta para ¹H não lábil, em quatro conjuntos de dados; mede qualidade do preditor espectral, não acerto de estrutura.
- 65,0% e 35,0%: na ablação 2×2 com Gemini 4 Argon, agente único com verificador e time de agentes sem verificador, respectivamente.
- 10,26×: quantas vezes a mais de candidatos próximos o Deeper Search estressa, em média, sem mudar a acurácia de top-1.
- 0,045 a 0,069 ppm em ¹H e 0,15 a 0,28 ppm em ¹³C: diferenças que a análise de paridade localizada separa entre isômeros quase iguais.

Fonte: <https://arxiv.org/html/2612.28288v2>

## Contra quem: seis sistemas, mesma entrada

Todos receberam a mesma fórmula, o mesmo solvente e as mesmas listas de picos de RMN do laboratório. De um lado, o time de agentes Gemini 4 Argon. Do outro, cinco concorrentes individuais: o Gemini 4 Argon em agente único, o GPT-6-Astra, da OpenAI, o Gemini 4 Carbon, o Claude Opus 5.5 e o Gemini 4 Neon. No Level-1, os cinco individuais ficaram entre 50% e 80% de top-1, faixa que o relatório apresenta como sinal da capacidade crescente dos modelos de fronteira em química.

Nesses 20 problemas, o time quase dobrou a linha de base do agente único e superou os modelos de fronteira. A leitura honesta, porém, é de conjunto: o ambiente individual não tinha o mesmo verificador nem as ferramentas especializadas do sistema multiagente, então a comparação mede conjuntos com recursos diferentes. Ela não proclama superioridade geral de um modelo e não isola o efeito de usar vários agentes.

O ganho declarado pela empresa é operacional e os autores o apresentam como potencial: comparar espectros simulados com os dados medidos de RMN 1D de hidrogênio-1 e carbono-13 pode prever, ranquear e resolver muitas estruturas com menos tempo de instrumento e menos esforço de bancada. Com amostra e agenda de equipamento concorridas, o 2D deixa de ser tentativa e erro e vira experimento direcionado para os isômeros que sobrarem, porque os simuladores indicam onde medir. O benchmark mede acerto de conectividade e similaridade, não horas de equipamento nem economia financeira.

Fonte: <https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/>

## A ablação 2x2: orquestração e verificação juntas

![Ablação 2×2 no Gemini 4 Argon: time com verificador 95,0%, agente com verificador 65,0%, t](figuras/15-a-ablacao-2x2-orquestracao-e-verificacao.png)

_Ablação 2×2 no Gemini 4 Argon: time com verificador 95,0%, agente com verificador 65,0%, t_

O relatório técnico roda uma ablação 2×2 no Gemini 4 Argon para separar as duas variáveis que importam: quantos agentes raciocinam e se existe um verificador NMR no caminho. O time de agentes com verificador chega a 95,0% de top-1; o agente único com verificador fica em 65,0%; o time de agentes sem verificador cai para 35,0%.

Isso sugere que o salto observado depende das duas coisas ao mesmo tempo, e não de empilhar agentes nem de só encaixar um verificador. A conclusão vem acompanhada de cautela pelos próprios autores: o desenho é uma ablação que sugere essa contribuição conjunta, e o estudo não isola um efeito exclusivo do grupo adversarial.

Para quem desenha sistemas com agentes, o recorte é o mais transferível do anúncio: uma equipe de agentes sem uma ferramenta executável de verificação pode perder para um agente único que tem essa ferramenta. O ganho vem de confrontar hipótese com medição, não do número de caixas no organograma.

Fonte: <https://arxiv.org/abs/2612.28288>

## Exemplo: o caso C16H23NO2

Imagine que um único caso do estudo, apresentado no relatório como Target 1: fórmula C16H23NO2, solvente CDCl3, massa molecular 261,36 Da e IHD igual a 6. A entrada experimental é 100% de rotina: uma lista de ¹H medida em 600 MHz com 13 multipletos para 23 hidrogênios e uma lista de ¹³C em 150 MHz com 15 linhas únicas para 16 carbonos, desenhadas como espectros de linhas e de traços.

A busca mede a própria largura. No caminho de consenso adaptativo, o Stage-1 avalia um pool de 21 candidatos e 9 sobreviventes passam pelo gate duro, devolvendo o Rank 1 com margem de 14,99 pontos. No stress-test retrospectivo com três configurações, a união de 284 candidatos, com 51 sobreviventes, chega ao mesmo Rank 1, que é o oxima de verbenona bicyclo[3.1.1]hepteno (Z) com a configuração (1S,5S,Z) pelas regras CIP de 2013.

Os concorrentes mostram por que similaridade engana: um isômero constitucional isoxazolil cetona marca Tanimoto 0,22 com Levenshtein normalizado 0,47; um isômero de sistema de anel bicyclo[3.2.1] marca 0,50 e 0,82; e um estereoisômero (1S,5S,E) da oxima tem a mesma conectividade Level-1, caindo numa comparação Level-2 exploratória. Já a resposta do agente único traz 0 de 3 esterocentros atribuídos e Tanimoto 0,18 com Levenshtein normalizado 0,38.

O que o caso ensina: Candidatos estruturalmente distantes são fáceis de descartar, e o trabalho duro acontece onde o fingerprint é alto e a conectividade é idêntica. É aí que entram a análise de paridade localizada e o 2D dirigido, e é aí que um número de similaridade isolado vira pista e não resposta.

Fonte: <https://arxiv.org/html/2612.28288v2>

## O que o relatório libera junto

A documentação técnica está em arXiv:2612.28288 [cs.AI], com a primeira versão submetida em 17 de dezembro de 2026 e a revisão v2 em 18 de dezembro de 2026, sob licença CC BY 4.0 na página do artigo. A DOI emitida pelo arXiv para a versão citada é 10.48550/arXiv.2612.28288, e a versão HTML lida nesta apuração está em https://arxiv.org/html/2612.28288v2.

A informação suplementar traz a especificação de referência, o conjunto de benchmark e os guias de Teamwork para o Antigravity, além de prompts prontos de uso no fluxo, checklist de controle de qualidade e testes automatizados. Na lista de arquivos auxiliares da página do artigo aparecem AgenticNMR_Supplementary_Information.pdf, README.md e benchmark_20_experimental.json.

O conjunto de teste tem origem pública: Os 20 problemas são curados do banco público NMRBank, 18 deles no conjunto de teste reservado do NMRGym, e cada caso foi conferido contra o artigo-fonte no PubMed Central. Metade veio do subconjunto que tinha sido difícil para o agente único e a outra metade foi amostrada aleatoriamente do restante do banco.

Fonte: <https://arxiv.org/abs/2612.28288>

## Cuidados

Fato e hipótese precisam ficar separados aqui. É fato o desempenho medido no conjunto curado de 20 problemas, com as métricas Level-1 e Tanimoto descritas no relatório. É potencial, apresentado pelos autores, a redução de tempo de instrumento e de esforço de bancada. É leitura nossa, e não procedimento validado em produto, a sugestão de definir a medição real, registrar a evidência de cada decisão e manter revisão independente no caminho.

- Escopo do resultado: Os 95,0% valem para esse conjunto curado de 20 problemas, não para uma amostra representativa de compostos, porque metade dos casos foi escolhida por ter sido difícil para o agente único.
- Exposição no treinamento: A ausência de consulta online durante a execução não exclui exposição prévia no treinamento, já que os dados vêm de artigos públicos.
- O que a métrica mede: O critério Level-1 compara os 14 primeiros caracteres do InChIKey e só mede conectividade; não há estatísticas Level-2 de estereoquímica, e o Tanimoto igual a 1 não demonstra identidade molecular completa.
- Estereoquímica e confirmação: A estereoquímica sai como proposta revisável na bancada interativa e a confirmação continua experimental; os isômeros que sobram ainda pedem experimento 2D de follow-up.
- 2D simulado: os espectros 2D usados na comparação são simulados e não foram confrontados com espectros 2D experimentais neste trabalho; eles indicam onde medir, não provam o resultado.
- Regras de química: Passar nas verificações de estrutura e geometria implementadas não prova viabilidade real, identidade nem correção estereoquímica; a cobertura é a das regras implementadas.
- Comparação entre sistemas: O ambiente individual não tinha o mesmo verificador nem as ferramentas especializadas do sistema multiagente, então a comparação mede conjuntos com recursos diferentes e não isola o efeito de usar vários agentes.
- Verificação: O verificador independente é componente separado do fluxo, e a supervisão da equipe científica é revisão do fluxo, e não validação experimental externa.
- Reprodução: O simulador inicia numa máquina comum com física embutida e aceita modelos neurais 3D abertos plugáveis, mas a descrição do ambiente não estabelece que todo usuário ou equipamento reproduza os resultados; a avaliação prática cabe a profissionais qualificados.
- Documentação de referência: Os endereços de NMRBank, NMRGym, NMRNet e Uni-Mol constam nos links do anúncio; as páginas de NMRNet e Uni-Mol não permitiram leitura integral nesta apuração, então confirme nelas a versão e a licença antes de plugar qualquer modelo no seu pipeline.
- Benchmark de terceiros: O relatório cita um concorrente que reporta 20% de Top-1 em benchmark da AstraZeneca, sem avaliação lado a lado neste trabalho, então esse número não é comparável direto aos 95,0%.

Fonte: <https://arxiv.org/html/2612.28288v2>

## Para onde ir depois

A etapa seguinte declarada pelos pesquisadores sai da molécula isolada. Determinar a estrutura dela é o primeiro passo da lista; depois vem entender como a molécula se encaixa, se flexiona e interage com proteínas e outras biomoléculas dentro de um ambiente vivo, o que importa para remédios e materiais. Estender esses fluxos iterativos de agentes a estruturas-alvo promete reduzir erros de interpretação e dar mais confiabilidade a observar moléculas em ação. O obstáculo declarado é um sistema biológico com milhares de sinais sobrepostos, e aí se vê por que experimento físico e computação precisam rodar num loop só.

- Leia o anúncio no blog do Google Research e, na sequência, o relatório técnico arXiv:2612.28288, que é onde o protocolo, as métricas e a ablação estão descritos com precisão.
- Abra a documentação do Teamwork no Google Antigravity e entenda como o comando monta um time de agentes, antes de pensar em qualquer tarefa científica.
- Reproduza o fluxo num problema de RMN que você já tenha resolvido na mão, comparando o ranqueamento do time com a sua conclusão de bancada.
- Monte na sua própria esteira de agentes o trio que o estudo sugere: medição real definida, evidência registrada por decisão e revisor independente separador do construtor.
- Pratique com a planilha: Confira os totais de uma planilha fictícia e compare o resultado do agente com o fechamento manual dessas somas, para sentir na prática o que muda quando existe um dado objetivo para confrontar.
- Deixe por escrito onde a sua revisão entra no processo, antes da próxima tarefa automatizada.

Fonte: <https://antigravity.google/>

## Além do vídeo

- O anúncio do blog usa as etiquetas General Science, Health & Bioscience e Machine Intelligence.
- Os agradecimentos do post listam Shashir Reddy, Wujing Xian, Jane Shapiro, Sarvesh Bhardwaj, Yajit Jain, MohammadHossein Bateni, Vincent Cohen-Addad, Lalit Jain, Ruijie (Kelly) Zhang, Josh Abramson e Vahab Mirrokni.
- O espelho enantiomérico do candidato vencedor no Target 1 é (1R,5R,Z), mesma conectividade Level-1.
- Para moléculas estruturalmente complexas, até químicos experientes costumam precisar de experimentos 2D adicionais e demorados.
- Suites 2D completas podem exigir sondas criogênicas ou amostragem não uniforme (NUS) além de horas de espectrômetro de alto campo.
- As correlações 2D diferenciais do NOESY no pipeline são calculadas dentro de um raio de 4,0 Å.
- O relatório cita trabalho concorrente que enquadra a elucidação por RMN como problema de agente LLM e reporta 20% de Top-1 em benchmark da AstraZeneca, sem comparação lado a lado.
- A biblioteca espectral nmrshiftdb2 é citada como base dos métodos de recuperação por vizinho mais próximo.
- O benchmark público NMRBank tem endereço https://doi.org/10.1039/D4SC08802F e o NMRGym tem https://arxiv.org/abs/2601.15763; a consulta ao NMRBank devolveu bloqueio de acesso nesta apuração.
- As definições de Level-2 usam descritores Cahn-Ingold-Prelog R/S e E/Z conforme as regras IUPAC de 2013.
