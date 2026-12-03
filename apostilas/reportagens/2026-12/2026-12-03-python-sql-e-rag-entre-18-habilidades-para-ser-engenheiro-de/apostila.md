# Python, SQL e RAG entre 18 habilidades para ser engenheiro de IA

_2026-12-03 · reportagem_

Esta apostila explica a lista de 18 habilidades que a publicação de 1º de dezembro de 2026 aponta para quem quer ser engenheiro de IA em 2027. Você vai entender por que a lista começa por Python e o que significa "colocar aplicações de IA em produção". Cada habilidade é explicada com o papel que ela cumpre no produto, da base ao deploy. No fim, você sabe por onde começar e como montar um projeto pequeno para praticar.

## O fato

![Contador mostrando 18, o número de habilidades da lista para engenheiro de IA.](figuras/01-o-fato.png)

_Contador mostrando 18, o número de habilidades da lista para engenheiro de IA._

Em 1º de dezembro de 2026 foi publicada uma lista de 18 habilidades para quem quer ser engenheiro de IA em 2027. A lista é: Python, LLMs, RAG, Machine Learning, AWS, Prompt Engineering, PyTorch, CI/CD, REST APIs, GCP, TypeScript, Azure, Kubernetes, Observability, LangChain, Vector Databases, Docker e SQL.

A publicação diz que não basta aprender IA: é preciso saber construir, publicar e escalar aplicações de IA em produção. Por isso a lista começa por Python, que aparece como a base de todo o resto.

## Por que isso importa

![Pilha com as três camadas da lista: base, ferramentas e infraestrutura.](figuras/02-por-que-isso-importa.png)

_Pilha com as três camadas da lista: base, ferramentas e infraestrutura._

Usar um modelo de IA numa conversa é uma coisa. Entregar um produto que outras pessoas usam todos os dias é outra. Nesse segundo caso entram questões que não aparecem no chat: onde a aplicação roda, como ela recebe dados, como é publicada sem quebrar, quanto custa, o que acontece quando dá erro.

Engenharia de IA é a área que cuida dessa parte. A lista mistura três camadas: a base de programação e dados, as ferramentas que fazem o modelo responder bem e a infraestrutura que mantém a aplicação no ar. Entender essa divisão ajuda a ler qualquer lista de habilidades, porque cada item responde a uma pergunta diferente.

## Parte 1: a base (Python, LLMs, RAG, Machine Learning e AWS)

Python é a linguagem de partida. Ela serve para escrever a lógica da aplicação, conectar o modelo a dados, testar o que foi feito e automatizar tarefas. A publicação resume o motivo: Python sustenta a construção, a publicação e a escala de IA em produção. Sem essa base, as demais habilidades ficam soltas.

LLMs são modelos de linguagem, os sistemas que leem texto e geram texto. Eles são o centro de muitos produtos de IA atuais. Saber o que um LLM faz, e o que ele não faz sozinho, evita expectativas erradas sobre o produto.

RAG (geração aumentada por recuperação) é a técnica de buscar informação antes de pedir a resposta. Em vez de depender só do que o modelo aprendeu, a aplicação procura trechos de dados próprios e os entrega ao modelo junto com a pergunta. Isso permite usar documentos da empresa, por exemplo, sem treinar um modelo novo.

Machine Learning é o conjunto de métodos em que um modelo aprende padrões a partir de dados. Engenheiros de IA precisam entender o básico de treino e de avaliação: como saber se o modelo acertou, em quais casos erra e se a melhora é real.

AWS é uma das nuvens citadas na lista. Ela oferece máquinas e serviços para hospedar e escalar a aplicação, ou seja, colocá-la para atender usuários reais e aumentar a capacidade quando a demanda cresce.

## Parte 2: fazer o modelo funcionar no produto (Prompt Engineering, PyTorch, CI/CD e REST APIs)

Prompt Engineering é o trabalho de escrever instruções com cuidado. Uma instrução clara define o papel do modelo, o formato da resposta e os limites do que ele deve fazer. Quando o produto depende dessa resposta, a forma como o pedido é escrito muda o resultado de forma direta.

PyTorch é um framework de treino de modelos. Ele entra quando o trabalho é treinar ou ajustar um modelo, e não apenas usar um modelo pronto. Para quem só consome modelos via API, ele pode não ser o primeiro passo, mas é uma peça importante para quem treina.

CI/CD são as práticas de integração e entrega contínuas. Na prática, cada mudança no código passa por testes automáticos antes de ser publicada. Isso reduz o risco de colocar no ar uma versão que quebra a aplicação.

REST APIs são a interface pela qual partes de um sistema conversam entre si. No produto de IA, a API costuma ser a ponte entre o modelo e o restante da aplicação, como um site, um aplicativo ou outro serviço. Entender esse contrato facilita integrar o modelo sem reescrever tudo.

## Parte 3: nuvem, interface e orquestração (GCP, TypeScript, Azure e Kubernetes)

GCP e Azure aparecem na lista como outras nuvens. A publicação as trata como caminhos para hospedar a mesma aplicação, sem dizer que uma seja obrigatória. Na prática, conceitos como servidores, armazenamento e escala são parecidos entre elas, e o que muda são nomes e painéis. A escolha entre elas depende do contexto de cada time.

TypeScript é uma versão do JavaScript com tipagem. Tipos dizem, antes de rodar o código, que tipo de dado cada parte espera. Na frente do produto, isso ajuda a evitar erros de interface e a manter o código legível quando o projeto cresce.

Kubernetes é um sistema para organizar contêineres em escala. Quando a aplicação precisa rodar em várias cópias ao mesmo tempo, ele decide onde cada cópia roda, reinicia as que caem e ajusta a quantidade conforme a carga. Ele é mais útil quando a aplicação já ultrapassou o uso de uma única máquina.

## Parte 4: produção no dia a dia (Observability, LangChain, Vector Databases, Docker e SQL)

Observability é a capacidade de acompanhar o que acontece com a aplicação enquanto ela roda. A publicação destaca três pontos: custo, latência (o tempo de resposta) e erro. Sem esse acompanhamento, o problema só aparece quando o usuário reclama.

LangChain é um framework que ajuda a montar o fluxo entre o modelo e o resto da aplicação: receber a pergunta, buscar dados, chamar o modelo e tratar a resposta. Ele organiza essas etapas em peças reutilizáveis.

Vector Databases guardam vetores, que são representações numéricas de textos, imagens ou outros dados. A busca de um sistema RAG consulta esses vetores para achar o trecho mais parecido com a pergunta. É por aí que a busca encontra o conteúdo certo.

Docker empacota a aplicação com tudo o que ela precisa para rodar. Um contêiner criado assim roda do mesmo jeito no computador do desenvolvedor e no servidor, o que reduz o clássico "na minha máquina funciona".

SQL é a linguagem para consultar bancos de dados. Os dados que alimentam o modelo, inclusive os que a busca RAG usa, costumam estar em bancos assim. Por isso a publicação deixa SQL no fim, mas como uma habilidade que continua no centro do trabalho com dados.

## Exemplo: como as peças se ligam

![A pergunta passa por RAG e pelo modelo, e a resposta segue pela API até a tela.](figuras/07-exemplo-como-as-pecas-se-ligam.png)

_A pergunta passa por RAG e pelo modelo, e a resposta segue pela API até a tela._

Imagine que você quer criar um assistente que responda perguntas sobre os manuais internos de uma empresa. O modelo sozinho não conhece esses manuais. Então a aplicação, escrita em Python, recebe a pergunta, usa RAG para buscar os trechos relevantes num banco de vetores e envia esses trechos ao modelo junto com uma instrução bem escrita.

Depois disso, a resposta passa por uma API até a tela do usuário. Os testes de CI/CD rodam antes de cada nova versão ir ao ar, e a observabilidade acompanha tempo de resposta, custo e erros. Cada habilidade da lista aparece em um ponto dessa cadeia, e nenhuma delas resolve o caso sozinha.

## O que fazer hoje

![Três passos para começar: Python, uma habilidade escolhida e um projeto pequeno.](figuras/08-o-que-fazer-hoje.png)

_Três passos para começar: Python, uma habilidade escolhida e um projeto pequeno._

1. comece por Python. Escreva um programa pequeno no seu computador, como um script que lê um arquivo de texto e conta as palavras. Resultado esperado: o programa roda e mostra a contagem correta.
2. escolha uma habilidade da lista que você quer aprofundar, como RAG ou REST APIs. Anote por que ela importa para o produto que você imagina. Resultado esperado: você tem uma habilidade escolhida e uma frase que explica o motivo.
3. monte um projeto pequeno usando essa habilidade junto com Python. Mantenha o escopo curto, para terminar. Resultado esperado: o projeto funciona do começo ao fim, mesmo que de forma simples.

## O que conferir

- A lista é uma recomendação de publicação feita em 1º de dezembro de 2026. Ela não define cargo, exigência de vaga nem padrão oficial de mercado.
- Lista de 18 itens pode parecer grande demais para começar. Não tente aprender tudo ao mesmo tempo: a ordem da publicação serve para organizar a base antes das ferramentas.
- Cada habilidade cobre um assunto amplo. Antes de confiar num projeto, confira se o que ele faz está de acordo com os dados reais que você usa, e teste o resultado com exemplos que você conhece.
- Ferramentas de nuvem e frameworks mudam com o tempo. Confira sempre a documentação atual da ferramenta antes de aplicá-la.

## Glossário

- LLM: modelo de linguagem, um sistema treinado para ler e gerar texto.
- RAG: técnica em que a aplicação busca dados próprios e os envia ao modelo junto com a pergunta.
- Machine Learning: métodos em que um modelo aprende padrões a partir de dados.
- Prompt Engineering: escrita cuidadosa de instruções para obter respostas no formato e com o conteúdo desejados.
- Framework: conjunto de ferramentas e regras que ajuda a construir uma aplicação mais rápido.
- Contêiner: pacote que reúne a aplicação e tudo o que ela precisa para rodar em qualquer lugar.
- CI/CD: práticas em que cada mudança é testada e publicada de forma automática.
- REST API: interface pela qual sistemas trocam informações por meio de requisições.
- Observability: acompanhamento de custo, latência e erros enquanto a aplicação roda.
- Vector Database: banco que guarda vetores, representações numéricas usadas para encontrar conteúdos parecidos.
- Deploy: publicação de uma aplicação para que ela funcione para usuários reais.
- Tipagem: indicação do tipo de dado que cada parte do código espera receber.

## Para onde ir depois

- Pratique Python até conseguir escrever programas pequenos sem consultar tudo.
- Escolha uma habilidade da lista e construa um projeto curto com ela, como indicado no passo a passo.
- Repita o exercício com outra habilidade, sempre ligando o que aprendeu à ideia de colocar a aplicação em produção.

## Além do vídeo

- A publicação divulga um bootcamp de Python de 20 dias em dezembro de 2026, voltado a fundamentos de Python, DSA e OOPS (programação orientada a objetos).
