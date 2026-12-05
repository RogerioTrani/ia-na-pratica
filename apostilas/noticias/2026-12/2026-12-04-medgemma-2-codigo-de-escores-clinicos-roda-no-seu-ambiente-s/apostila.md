# MedGemma 2: código de escores clínicos roda no seu ambiente seguro

_2026-12-04 · noticia_

O MedGemma 2 é o modelo aberto mais avançado do Google para desenvolvedores de IA em saúde, lançado em 3 de dezembro de 2026. Ele permite criar ferramentas clínicas que geram o código de escores clínicos, consultam prontuários pelo padrão FHIR e citam protocolos do hospital, tudo rodando no ambiente da instituição. Nesta apostila você entende o que é o modelo, por que ele foi feito para ambientes locais e como funcionam as duas versões, 26B e E4B. Também vê os casos reais da Tanzânia e da Índia, os números do anúncio e o que conferir antes de usar qualquer resultado com pacientes. Ao final, você sabe por onde começar se quer testar o modelo.

## O fato

Em 3 de dezembro de 2026, o Google lançou o MedGemma 2, descrito no anúncio oficial como o modelo aberto mais avançado para desenvolvedores de IA em saúde. O modelo é voltado a quem constrói ferramentas clínicas, e não ao atendimento direto ao paciente. Segundo o Google, ele foi construído sobre o Gemma 4 e treinado com um conjunto ampliado de conhecimento clínico.

A novidade central é que o MedGemma 2 vai além de responder perguntas médicas. Ele serve de base para ferramentas que ajudam a equipe clínica em fluxos de trabalho reais. Segundo o anúncio, essas ferramentas podem sinalizar informações que faltam, buscar dados em prontuários autorizados, calcular escores clínicos e responder perguntas médicas com base em diretrizes clínicas. Tudo isso acontece com supervisão clínica.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## Por que isso importa

Construir ferramenta de saúde é mais difícil do que parece. Cada sistema de saúde tem as próprias diretrizes clínicas, idiomas locais, limites de hardware e regras rígidas de privacidade do paciente. Uma ferramenta que funciona bem em um hospital universitário pode não servir a uma clínica rural, por exemplo.

Por isso o Google lançou o MedGemma em 2025 como um modelo aberto. Modelo aberto significa que o desenvolvedor pode baixar, adaptar e rodar o modelo na própria infraestrutura. Adaptar, porém, exige equipe técnica, dados locais e validação. O modelo não entrega pronto uma ferramenta que funcione em qualquer lugar. Ele dá a base para que quem conhece o contexto construa a ferramenta certa.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## Escores clínicos calculados no seu ambiente

![O modelo gera o código do cálculo, e esse código roda no ambiente da instituição.](figuras/03-escores-clinicos-calculados-no-seu-ambie.png)

_O modelo gera o código do cálculo, e esse código roda no ambiente da instituição._

Uma das três capacidades citadas pelo Google é calcular fórmulas de diretrizes médicas. Escore clínico é uma conta feita a partir de dados do paciente, como sinais e exames, que resulta em um número usado para estimar risco ou orientar a conduta. Essas contas seguem diretrizes já estabelecidas.

O MedGemma 2 não faz a conta diretamente em cada consulta. Ele gera o código que faz o cálculo. Esse código é executado no ambiente seguro do desenvolvedor, ou seja, na infraestrutura da instituição. Os dados do paciente não precisam sair desse ambiente para o cálculo acontecer.

O resultado segue a diretriz clínica estabelecida que o código implementa. Mas a conta só vale depois que o profissional clínico confere o código. Se a implementação estiver errada, o número estará errado, mesmo com o modelo funcionando bem. Por isso a revisão humana faz parte do fluxo, e não é uma etapa opcional.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## Prontuário, literatura e protocolo do hospital

![As três capacidades do MedGemma 2: escores, prontuários FHIR e citação de fontes.](figuras/04-prontuario-literatura-e-protocolo-do-hos.png)

_As três capacidades do MedGemma 2: escores, prontuários FHIR e citação de fontes._

A segunda capacidade é consultar registros eletrônicos de pacientes. O modelo usa o padrão FHIR, que o anúncio descreve como a linguagem digital universal dos prontuários. Com ele, a ferramenta busca o histórico certo do paciente no momento em que a equipe precisa, em vez de obrigar o profissional a procurar em vários sistemas.

A terceira capacidade é citar fontes. O modelo pode pesquisar literatura médica, como o PubMed, e também os protocolos de cuidado do próprio hospital. Ao responder, ele pode citar o trecho da fonte, para o clínico conferir a origem da informação. Esse ponto é o que separa uma resposta com base verificável de uma resposta que só soa convincente.

- Acesso a prontuários: consulta e raciocínio sobre registros eletrônicos pelo padrão FHIR, para trazer o histórico relevante ao clínico no momento certo.
- Fórmulas de diretrizes: geração de código que o desenvolvedor roda no próprio ambiente seguro para avaliar escores clínicos.
- Diretrizes institucionais: busca na literatura, como o PubMed, ou nos protocolos do hospital, com citação dos trechos de origem.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## Duas versões: 26B para servidor e E4B para o ponto de atendimento

O MedGemma 2 vem em tamanhos diferentes, para lugares diferentes. A escolha começa pelo lugar onde os dados ficam. Se o paciente e os registros estão em um servidor da instituição, a versão grande faz mais sentido. Se a ferramenta precisa rodar no local do atendimento, a versão pequena é a indicada.

A versão MedGemma 2 26B usa a arquitetura MoE, de mixture of experts. Nessa arquitetura, só parte do modelo é ativada a cada consulta. O anúncio diz que, na inferência, são ativados apenas 4B de parâmetros. Por isso, o modelo fica rápido e com custo menor em servidor, local ou hospedado, mantendo capacidade de raciocínio, resumo, imagens e uso de ferramentas.

A versão MedGemma 2 E4B foi otimizada para rodar no próprio dispositivo, como celulares, tablets e notebooks. Segundo o Google, o baixo consumo de memória permite aplicativos que funcionam totalmente offline no ponto de atendimento. Para uma equipe em área sem internet estável, essa é a diferença que decide se a ferramenta funciona ou não.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## Casos reais: Tanzânia e Índia

Na Tanzânia, a Jacaranda Health ajustou o MedGemma para sua plataforma de saúde materna, chamada PROMPTS, com o objetivo de atender falantes de línguas locais. A plataforma usa SMS de duas vias. Pelo celular, as mães relatam sintomas preocupantes e recebem rapidamente orientação aprovada por enfermeiras.

Na Índia, o All India Institute of Medical Sciences (AIIMS), em Nova Délhi, usa o modelo para ajudar a equipe clínica a lidar com alto volume de atendimento local. O instituto adapta o MedGemma e outros modelos abertos do Google para construir e avaliar aplicações de triagem ambulatorial e de rastreio em dermatologia.

Os dois casos têm algo em comum: o modelo foi adaptado a um contexto local para fechar lacunas de atendimento. O anúncio também cita clínicas rurais em Uganda e redes de saúde materna no Quênia como exemplos de organizações que usam o MedGemma para esse fim. Em nenhum desses casos o modelo substitui a equipe. Ele é uma peça de uma ferramenta construída e validada localmente.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## Os números

O anúncio traz três números sobre a família MedGemma. Eles medem a adoção pelos desenvolvedores, e não o uso clínico nem a qualidade dos resultados. Leia cada um com o que ele significa.

- Mais de 10 milhões de downloads em 18 meses: conta quantas vezes o modelo foi baixado por desenvolvedores desde o lançamento em 2025. Não diz quantas ferramentas chegaram a atender pacientes.
- Mais de 1.000 modelos derivados: são versões especializadas criadas a partir do MedGemma, cada uma ajustada a um contexto clínico específico. Mostra que a adaptação local é uma prática comum, mas não mede a precisão de nenhum deles.
- 18 meses: é o tempo entre o lançamento do MedGemma em 2025 e o anúncio do MedGemma 2 em dezembro de 2026. Serve para situar o ritmo de adoção, não um resultado clínico.
- 4B de parâmetros ativados na inferência, na versão 26B: é a quantidade de parâmetros usada a cada consulta, segundo o anúncio. Mostra por que essa versão é mais barata e rápida em servidor. Não diz nada sobre a qualidade das respostas.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## O que muda para você

Se você não trabalha com saúde, a mudança é indireta: mais ferramentas clínicas devem chegar com a lógica de rodar no ambiente da instituição. Isso reduz a exposição dos dados do paciente, que é uma das regras mais rígidas do setor. Se você desenvolve para saúde, a mudança é prática: o modelo pode ser baixado, adaptado e executado por você, sem depender de enviar os dados para fora.

Exemplo: imagine uma equipe que quer um escore de risco para usar em uma unidade de atendimento. Ela pede ao MedGemma 2 o código que implementa a diretriz que a própria instituição segue. O código roda no servidor da unidade, com os dados do paciente que já estão lá. Antes de liberar, um clínico confere se a conta bate com a diretriz, usando casos conhecidos. Só depois a ferramenta entra no fluxo de trabalho.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## O que fazer hoje

1. Abra o anúncio oficial do MedGemma 2 no blog do Google e leia a seção sobre as três capacidades. Resultado esperado: você consegue dizer, com suas palavras, o que é calcular escores, consultar prontuários e citar fontes.
2. Na mesma página, localize a lista de plataformas onde o modelo está disponível: Hugging Face, LiteRT-LM, llama.cpp, Ollama, Unsloth e MLX. Resultado esperado: você identifica em qual delas pretende testar o modelo.
3. Se quiser testar a versão para dispositivo, abra os checkpoints LiteRT-LM do MedGemma 2 E4B no Hugging Face, conforme o anúncio. Resultado esperado: você tem o modelo E4B disponível para experimentar no seu equipamento.
4. Se o seu caso é de servidor, use a versão 26B. Antes de começar, anote quais dados ficariam no ambiente e quais precisam sair dele. Resultado esperado: você sabe se a arquitetura proposta mantém os dados do paciente na instituição.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## O que conferir

O próprio anúncio diz que o MedGemma 2 foi pensado para supervisão clínica. As ferramentas construídas sobre ele podem ajudar o profissional, mas quem decide é o clínico. Um resultado gerado pelo modelo não deve ser usado sem conferência.

Cuidado com o escore calculado. O código gerado implementa uma diretriz, e uma implementação errada gera um número errado com aparência de precisão. Antes de liberar, faça a equipe clínica conferir o resultado contra casos reais, comparando com o cálculo feito à mão.

Cuidado com a citação. O modelo pode citar o trecho da fonte, e isso serve para o clínico verificar a origem. Confira se o trecho citado existe e se diz o que a resposta afirma. Não aceite a citação como prova só porque ela aparece.

Cuidado com a generalização. O anúncio diz que cada sistema de saúde tem diretrizes, idiomas e limites próprios. Um modelo adaptado para um hospital não vale automaticamente para outro. Valide a ferramenta no contexto onde ela será usada.

Cuidado com os números de adoção. Downloads e modelos derivados mostram interesse e atividade, não eficácia clínica. Não use esses números para afirmar que uma ferramenta é segura ou precisa.

Na página oficial da família MedGemma, o Google diz que os modelos não se destinam a orientar diagnóstico, decisões de manejo do paciente ou tratamento sem validação, adaptação e verificação independente. As saídas devem ser tratadas como preliminares.

Fonte: <https://blog.google/innovation-and-ai/technology/health/medgemma-2>

## Glossário

- Escore clínico: número calculado a partir de dados do paciente, segundo uma diretriz, para estimar risco ou apoiar uma decisão.
- FHIR: padrão digital usado para trocar e organizar informações de prontuários eletrônicos entre sistemas.
- Modelo aberto: modelo de IA que o desenvolvedor pode baixar, adaptar e rodar na própria infraestrutura.
- Modelo derivado: versão de um modelo criada a partir de outro, ajustada para uma tarefa ou contexto específico.
- Inferência: o uso do modelo já treinado para gerar uma resposta a partir de uma entrada.
- Parâmetros: os valores internos que o modelo aprende no treinamento. Mais parâmetros costumam exigir mais memória e processamento.
- MoE (mixture of experts): arquitetura em que só parte do modelo é ativada a cada consulta, o que reduz o custo de uso.
- Ajuste fino (fine-tuning): treinar um modelo já existente com dados específicos para adaptá-lo a uma tarefa.
- On-device: rodar o modelo no próprio dispositivo, como celular ou notebook, sem depender de servidor ou internet.
- Diretriz clínica: recomendação oficial sobre como avaliar ou conduzir um caso de saúde, usada como referência pela equipe.
- PubMed: base de dados pública de literatura científica da área biomédica.

## Para onde ir depois

- Leia a página oficial da família MedGemma, no site do Google DeepMind, para entender as versões e as recomendações de uso.
- Escolha uma das plataformas listadas no anúncio e rode o modelo em um caso simples, com dados fictícios, antes de usar dados reais.
- Pratique a conferência: pegue um escore que você já conhece, peça o código ao modelo e compare o resultado com o cálculo manual.
- Acompanhe a publicação técnica citada no anúncio, que o Google indica como o material de referência para os detalhes do lançamento.

Fonte: <https://deepmind.google/models/gemma/medgemma/>

## Além do vídeo

- A pesquisa que deu base ao MedGemma foi publicada recentemente na revista Nature Medicine, segundo o anúncio oficial.
- Os modelos estão disponíveis em Hugging Face, LiteRT-LM, llama.cpp, Ollama, Unsloth, MLX e em muitos ecossistemas de terceiros.
- Clientes do Google Cloud podem implantar o MedGemma 2 pela plataforma Gemini.
- O Google também publicou um post técnico complementar no Google Research Blog com mais detalhes do lançamento.
- O anúncio cita clínicas rurais em Uganda e redes de saúde materna no Quênia como exemplos de uso do MedGemma para fechar lacunas de atendimento local.
- A capacidade de busca em protocolos do hospital inclui pesquisa em literatura, com citação dos trechos de origem para verificação do clínico.
