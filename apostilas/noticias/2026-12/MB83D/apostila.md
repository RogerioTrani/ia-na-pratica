# Policy Compass testa política como se fosse código antes do deploy

_2026-12-11 · noticia_

Esta apostila explica o Policy Compass, um assistente de pesquisa em fase inicial que o Google Research desenvolve com a Presidência da África do Sul e a Stellenbosch University. Você vai entender como a ferramenta permite testar uma minuta de política contra dados públicos reais e estimar seu impacto econômico antes de o texto chegar a quem decide. Também vai ver por que o projeto aposta em fontes rastreáveis e na decisão humana, e quais cuidados tomar ao avaliar uma ferramenta desse tipo. Ao final, você saberá onde ler o anúncio oficial e que perguntas fazer a qualquer ferramenta de IA usada para analisar políticas.

## O fato

Em 9 de dezembro de 2026, o Google Research anunciou que está desenvolvendo, em conjunto com a Presidência da África do Sul e com o Policy Innovation Lab da Stellenbosch University, o Policy Compass. Trata-se de um assistente de pesquisa com IA voltado a formuladores de políticas, ainda em fase inicial.

A parceria é uma pesquisa de 2 anos. Ela foi lançada em Pretoria, com um living lab, e nele as equipes trabalham ao lado de funcionários da Presidência em casos reais de política. A proposta é explorar como esses formuladores podem testar minutas de política contra dados públicos do mundo real e avaliar o impacto econômico potencial delas antes que cheguem aos tomadores de decisão.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## Por que isso importa

![Uma política é escrita, aprovada e só depois medida, quando o efeito já atinge pessoas.](figuras/02-por-que-isso-importa.png)

_Uma política é escrita, aprovada e só depois medida, quando o efeito já atinge pessoas._

Uma política costuma ser escrita, aprovada e só então medida. Quando o efeito aparece, ele já atinge pessoas, empresas e contas públicas. Testar o texto ainda na fase de minuta reduz esse risco, porque permite ver as consequências prováveis enquanto ainda é possível mudar a redação.

A lógica é parecida com a de testes automatizados antes de um deploy: a mudança passa por verificações antes de chegar ao usuário final. A diferença é que, no caso de uma política, a verificação precisa de dados da economia real, e não só de código. O Policy Compass tenta fazer essa verificação com dados públicos e com estimativas de impacto econômico.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## O que é o Policy Compass

O Policy Compass é um assistente de pesquisa, e não um sistema que decide nada sozinho. A ideia é que a ferramenta leia a minuta e volte com evidências, e não com opinião. O próprio anúncio resume essa função com a frase: a IA serve como bússola, e não como capitão.

Na prática, o formulador apresenta um rascunho de política e a ferramenta o confronta com dados públicos. O resultado esperado é uma leitura do possível impacto econômico, com fontes para as conclusões. Como a ferramenta está em fase inicial, esse uso acontece em casos reais de teste, e não como produto final.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## O living lab em Pretoria

Um living lab é um laboratório vivo: a pesquisa acontece dentro do contexto real em que a tecnologia será usada, e não só em um ambiente controlado. No caso do Policy Compass, o living lab fica em Pretoria, e as equipes do Google Research trabalham junto com funcionários da Presidência sul-africana.

Essa proximidade importa porque os problemas testados são de política de verdade, com prazos, interesses e restrições reais. Trabalhar ao lado de quem formula as políticas ajuda a entender como o assistente pode se encaixar no processo de decisão, em vez de ser só uma demonstração de tecnologia.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## Dados públicos e impacto econômico

![A minuta é cruzada com dados públicos para estimar o impacto econômico provável.](figuras/05-dados-publicos-e-impacto-economico.png)

_A minuta é cruzada com dados públicos para estimar o impacto econômico provável._

O núcleo da proposta é cruzar uma minuta de política com dados públicos e avaliar o impacto econômico que ela poderia ter. Dados públicos são informações disponíveis abertamente, que qualquer pessoa pode consultar e verificar. Ao usar esse tipo de dado, a análise pode ser conferida por quem quiser refazer o caminho.

Esse cruzamento responde a uma pergunta prática: se esta regra for aplicada, qual é o efeito provável sobre a economia? A resposta é uma estimativa. Ela aponta uma direção para a decisão, mas não substitui o julgamento de quem analisa o caso.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## Economia informal e modelos geoespaciais

Dados oficiais costumam ter lacunas, sobretudo onde a atividade não é registrada. A economia informal é o exemplo típico: comércios e serviços que existem na prática, mas não aparecem nas estatísticas do governo. Se a análise depende só desses números, ela enxerga menos do que a realidade.

Por isso o anúncio menciona os modelos geoespaciais do Google Earth AI. Eles trabalham com informação associada a localização geográfica, e a proposta é verificar se conseguem captar atividades que os dados tradicionais do governo podem deixar de fora. O anúncio diz que a equipe está explorando essa possibilidade, o que mostra que ela ainda está em avaliação.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## As três garantias desde o início

![As três garantias: dados públicos, fontes rastreáveis e decisão sempre com pessoas.](figuras/07-as-tres-garantias-desde-o-inicio.png)

_As três garantias: dados públicos, fontes rastreáveis e decisão sempre com pessoas._

O anúncio afirma que as garantias foram incorporadas ao projeto desde o primeiro dia. São três: a ferramenta usa apenas dados públicos, cada achado tem fonte rastreável e toda decisão continua com pessoas. Essas regras definem o que a ferramenta pode fazer e onde o trabalho humano começa.

Na prática, a rastreabilidade é o que permite auditar a análise. Se uma conclusão aparece, é possível verificar de onde ela veio. E como a decisão fica com pessoas, a responsabilidade pela política continua sendo de quem a assina, e não da ferramenta.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## Os números

O anúncio traz poucos números, e cada um precisa ser lido com o que ele significa.

- 2 anos: duração da parceria de pesquisa entre Google Research, Presidência da África do Sul e Policy Innovation Lab. Indica um projeto de longo prazo, e não um lançamento pronto para uso.
- Pretoria: cidade onde foi lançado o living lab, onde as equipes trabalham com funcionários da Presidência em casos reais.
- 9 de dezembro de 2026: data do anúncio oficial.
- 3 garantias: dados públicos apenas, fontes rastreáveis para cada achado e decisão sempre com pessoas. São regras de desenho do projeto, e não resultados medidos.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## O que muda para você

Mesmo sem usar a ferramenta, o caso mostra um modelo de uso de IA que pode ser aplicado em outras áreas. A máquina faz a parte de cruzar informações e apontar evidências, e a pessoa mantém a decisão e a responsabilidade pelo resultado.

Exemplo: imagine que alguém escreve uma minuta de regra sobre taxas para pequenos negócios. Em um fluxo parecido com o do Policy Compass, a análise cruzaria essa minuta com dados públicos e estimaria o impacto econômico provável. Quem decide leria a estimativa junto com as fontes de cada conclusão e ainda faria o julgamento final.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## O que conferir

- É fase inicial: o Policy Compass é um assistente em desenvolvimento, testado em casos reais, e não um produto final disponível para qualquer pessoa.
- Impacto econômico estimado é uma projeção, não um resultado garantido. Trate a estimativa como ponto de partida para a análise.
- Confira a fonte de cada conclusão antes de usá-la. A garantia de fonte rastreável só serve se a conclusão for de fato verificada.
- A decisão continua com pessoas. Nenhuma estimativa dispensa a revisão humana e a responsabilidade de quem assina a política.
- Os modelos geoespaciais para captar a economia informal estão em exploração, segundo o anúncio. Não trate esse uso como capacidade já comprovada.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## Glossário

- Minuta: texto preliminar de uma norma ou política, ainda não aprovado e sujeito a mudanças.
- Living lab: laboratório vivo, em que a pesquisa acontece dentro do contexto real de uso.
- Dados públicos: informações disponíveis abertamente, que qualquer pessoa pode consultar.
- Economia informal: atividade econômica que existe na prática, mas não é registrada oficialmente.
- Modelo geoespacial: modelo de IA que trabalha com informação associada a localização geográfica.
- Fonte rastreável: fonte que permite identificar e verificar de onde veio cada conclusão.
- Codesenvolvimento (co-design): desenvolvimento feito em conjunto com quem vai usar a solução.
- Fase inicial (early-stage): etapa em que a ferramenta ainda está em desenvolvimento e testes, antes de qualquer lançamento amplo.

## Para onde ir depois

- Leia o anúncio oficial do Google Research sobre o Policy Compass, que traz a descrição completa da parceria, do living lab e das garantias.
- Ao encontrar outra ferramenta de IA que analisa políticas ou dados públicos, pergunte de onde vêm os dados, se cada conclusão tem fonte verificável e quem assume a decisão final.

Fonte: <https://blog.google/innovation-and-ai/models-and-research/google-research/policy-compass-south-africa-ai-research/>

## Além do vídeo

- O anúncio cita que o Google Research também analisa outras iniciativas de IA na África do Sul, sem detalhá-las.
- A frase do anúncio sobre o papel da IA ('AI serves as a compass, not the captain') não aparece no vídeo; a apostila a explica como ideia de bússola, e não de capitão.
