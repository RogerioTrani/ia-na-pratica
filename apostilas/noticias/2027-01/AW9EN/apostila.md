# Claude montou estoque do zero em Blood, da Anomaly

_2027-01-01 · noticia_

Esta apostila explica a Blood, linguagem de programação da Anomaly, criadora do OpenCode, feita para ser usada por agentes de IA. Você vai entender como o agente aprende a linguagem pela skill e pelo manual, e como o compilador devolve erros que ele corrige. Também verá os números de desempenho medidos pelo canal, com o recorte de cada teste. Por fim, aprende a instalar a Blood no macOS ou no Linux, criar um projeto e rodar os testes, sabendo que a linguagem ainda está em pré-alfa.

## O fato

A Blood é uma linguagem de programação de uso geral, criada pela Anomaly, empresa por trás do OpenCode, um agente de código aberto. Segundo o repositório oficial no GitHub, ela gera programas nativos e também WebAssembly, formato que roda dentro do navegador.

O código está público no repositório anomalyco/blood, sob licença MIT. O compilador também é escrito em Blood, e o repositório traz um guia da linguagem, exemplos e uma skill para agentes de código.

Fonte: <https://github.com/anomalyco/blood>

## Por que isso importa

Uma linguagem de programação é o conjunto de regras com que se escreve código. Quem programa com IA depende de duas coisas: o que o modelo sabe sobre essa linguagem e o que acontece quando o código sai errado. Linguagens antigas aparecem muito nos dados de treino dos modelos. Uma linguagem nova quase não aparece, então o agente precisa de outra fonte de informação.

A Blood responde a isso com dois recursos. O primeiro é a documentação escrita para o agente, com a skill e o manual. O segundo é o compilador, que confere o código e devolve a falha para quem escreveu. Com os dois, o agente consegue acertar usando o que recebe na hora, sem depender do que já viu antes.

Fonte: <https://github.com/anomalyco/blood>

## Uma linguagem feita para agentes

Agentes de IA são programas que executam tarefas sozinhos: leem arquivos, escrevem código, rodam comandos e analisam o resultado. A Blood foi pensada para esse uso. Ela não depende de um agente já saber programar nela, porque a própria documentação do projeto foi escrita para ser lida por ele.

Na prática, um programa em Blood pode virar um executável nativo para o seu sistema ou rodar no navegador. Essa é a diferença para quem só pensa em páginas web: a mesma linguagem serve para as duas coisas.

Fonte: <https://github.com/anomalyco/blood>

## Skill e manual: o que o agente lê antes de escrever

![O agente lê a skill, consulta o manual e só então escreve o código.](figuras/04-skill-e-manual-o-que-o-agente-le-antes-d.png)

_O agente lê a skill, consulta o manual e só então escreve o código._

A skill é um arquivo de instruções. O repositório o descreve como instruções para agentes de código, e ele fica na pasta skills/blood. Antes de escrever qualquer trecho, o agente lê esse arquivo para entender a linguagem e a forma de trabalhar com ela.

Depois da skill, o agente consulta o manual. O guia da linguagem fica em docs/guide, no repositório, e o manual acompanha o compilador, que é a ferramenta que roda o código. Com os dois, o agente sabe onde procurar cada parte do que precisa montar, sem adivinhar a sintaxe.

Fonte: <https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md>

## O compilador como verificador

![Ciclo em que o compilador confere o código e o agente corrige os erros até passar.](figuras/05-o-compilador-como-verificador.png)

_Ciclo em que o compilador confere o código e o agente corrige os erros até passar._

Quando o agente escreve o código, o compilador confere o que foi feito. Se houver erro, ele aponta o problema, e o agente lê a mensagem e corrige. Esse ciclo se repete até o código passar na verificação.

O ganho está no tempo do erro. A falha aparece antes de o programa rodar, e a correção segue no mesmo fluxo em que o agente está trabalhando. Passar na verificação não prova que o programa faz o que você queria. Prova apenas que o código atende às regras que o compilador confere.

```
blood check
```

Fonte: <https://github.com/anomalyco/blood>

## Um sistema de estoque feito do zero

Na demonstração, o pedido ao agente foi simples e pouco importava o tema: um sistema de controle de estoque, sem código base. A ideia era acompanhar o processo. O agente começou lendo a skill e verificou se o compilador estava disponível, que é um pré-requisito no Windows usado na gravação.

Enquanto o trabalho andava, começaram a aparecer arquivos com a extensão nova da linguagem. Ao final, existia um controle de estoque montado do zero pelo Claude, com o manual e o compilador participando do começo ao fim. O exemplo mostra o processo de trabalho. Não mede a qualidade do sistema gerado.

## Efeitos declarados na função

Em Blood, uma função declara os serviços que usa, como o sistema de arquivos ou o relógio. A declaração aparece na própria linha da função, antes do corpo. Assim, quem lê o código, humano ou agente, vê logo o que aquele trecho pode acessar fora da memória do programa.

O compilador também exige essa declaração. Nos testes, é possível trocar o serviço real por uma versão em memória, e o código da função continua o mesmo. Essa troca acontece na compilação, não depois que o programa já está rodando.

```
fn page_size() -> u64 needs { std.sys.Fs } {
```

Fonte: <https://github.com/anomalyco/blood>

## Os números

![Busca por nome em um milhão de entregas: 10 vezes mais rápida que em JavaScript.](figuras/08-os-numeros.png)

_Busca por nome em um milhão de entregas: 10 vezes mais rápida que em JavaScript._

- Busca por nome em uma central com um milhão de entregas: a busca foi 10 vezes mais rápida que em JavaScript. Os testes do canal usaram o método filter no lado JavaScript. Em outros cenários da mesma comparação, a vantagem foi menor.
- Em alguns casos, a diferença chegou a 90 vezes. Esse valor é um caso específico do teste, e não uma média geral. Ele não diz quanto o seu projeto vai ganhar.
- Simulador de batalha de naves feito em Blood, rodando no navegador: 50 mil naves a 140 quadros por segundo. Quadros por segundo mede quantas imagens o programa desenha a cada segundo; quanto maior o número, mais fluida a animação. O teste não mostra o comportamento em outros computadores.
- Verificação incremental no repositório: Em 3,6 milhões de linhas de código do próprio compilador, checar uma alteração de uma linha numa função levou cerca de 0,2 segundo. A medida é do tempo de checagem, não do tempo de execução do programa final.

Fonte: <https://github.com/anomalyco/blood>

## Maturidade: a linguagem está em pré-alfa

O README oficial diz que a Blood é early pre-alpha e que vai mudar bastante até a versão 1.0. Até lá, não há compatibilidade com versões anteriores, então um projeto pode deixar de funcionar ao atualizar.

O verificador de posse de memória, que confere em compilação como cada dado é usado e liberado, tem lacunas conhecidas. Partes da criptografia e do TLS ainda não foram auditadas, e o README pede que elas não sejam usadas em produção. Para estudo e protótipos, a linguagem serve. Antes de usar em projeto real, teste.

Fonte: <https://github.com/anomalyco/blood>

## O que muda para você

O caminho que a Blood mostra serve para qualquer linguagem usada com agente: dê ao agente a documentação e um verificador automático, como o compilador ou um teste. Em um projeto, passe ao agente o manual ou a skill antes de pedir o código.

Exemplo: Você pede a um agente um programa que lê arquivos. Antes do pedido, entrega a skill e o manual. Quando o código sair, confere se a função declara o serviço de arquivos que usa. Se o compilador apontar um erro, o agente lê a mensagem e corrige, e você roda o teste para ver o resultado.

Fonte: <https://github.com/anomalyco/blood>

## O que fazer hoje

1. Abra um terminal no macOS ou no Linux e rode o instalador com a primeira linha. Resultado esperado: o instalador termina e o programa blood fica na pasta .blood da sua pasta pessoal.
2. Coloque a pasta de programas do Blood no PATH com a segunda linha. Resultado esperado: digitar blood no terminal faz o programa responder, e não aparece a mensagem de comando inexistente.
3. Crie o projeto hello e entre nele com a terceira linha. Resultado esperado: existe uma pasta hello e o terminal está dentro dela.
4. Rode os testes do projeto com a quarta linha. Resultado esperado: o terminal mostra o resultado dos testes do projeto hello.
5. Rode o projeto com a quinta linha. Resultado esperado: o programa executa e o terminal mostra a saída.

```
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

blood new hello && cd hello
blood test
blood run
```

Fonte: <https://github.com/anomalyco/blood>

## Prompt para o agente de código

Se você prefere que o agente faça a instalação, cole este prompt no seu agente de código. Ele pede que o agente configure a Blood a partir do repositório e leia a skill antes de trabalhar.

```
Set up Blood from https://github.com/anomalyco/blood and read its skill.
```

Fonte: <https://github.com/anomalyco/blood>

## O que conferir

- Requisitos no macOS: MacOS 15 ou mais novo em Apple Silicon, com as Xcode Command Line Tools instaladas.
- Requisitos no Linux x86-64: Glibc 2.27 ou mais novo, Clang 16 ou mais novo, e CPU Intel Haswell ou AMD Zen ou mais nova.
- Requisitos no Linux arm64: Glibc 2.27 ou mais novo, Clang 16 ou mais novo, e CPU AWS Graviton2 ou Raspberry Pi 5 ou mais nova. Na página oficial do repositório, esse é o valor de Clang indicado.
- CPU mais antiga: Antes de compilar, defina a variável BLOOD_CPU com o valor generic, como mostra a linha ao lado.
- Windows 10 e 11 de 64 bits: a instalação é experimental e segue um guia próprio, docs/windows-bootstrap.md. Nesse sistema, para atualizar, rode o instalador de novo.
- Antes de executar qualquer instalador baixado da internet, leia o script e use o endereço indicado no repositório oficial.
- Cache: Desde a v0.0.23, o cache fica em ~/.cache/blood, fora do projeto. No Windows, ele fica em %LOCALAPPDATA%\blood\cache.
- Pré-alfa: Não use a criptografia e o TLS da Blood em produção, e trate a versão como experimento.

```
BLOOD_CPU=generic
```

Fonte: <https://github.com/anomalyco/blood>

## Glossário

- Agente de IA: Programa que executa tarefas sozinho, como ler arquivos, escrever código e rodar comandos.
- Skill: Arquivo de instruções que um agente lê antes de trabalhar com uma linguagem ou ferramenta.
- Compilador: Programa que transforma o código escrito em algo executável e aponta os erros encontrados.
- Código nativo: Programa que roda direto no sistema operacional, sem passar por um navegador.
- WebAssembly: Formato de programa que roda dentro do navegador.
- Efeito declarado: Serviço, como arquivos ou relógio, que uma função declara usar na própria assinatura.
- Verificação de posse de memória: checagem feita pelo compilador sobre como cada dado da memória é usado e liberado.
- Coletor de lixo: Parte do sistema que libera memória não usada enquanto o programa roda. A Blood não tem um.
- Pré-alfa: Fase inicial de um projeto, em que ele ainda muda bastante e não mantém compatibilidade com versões anteriores.
- Quadros por segundo: Quantas imagens um programa desenha a cada segundo.

## Para onde ir depois

- Leia a skill do repositório para ver o que o agente recebe antes de escrever código.
- Leia o guia da linguagem em docs/guide, no repositório, e os exemplos da pasta examples.
- Para atualizar uma instalação no macOS ou no Linux, rode o comando de atualização do próprio Blood.
- Pratique: Crie um projeto novo, escreva uma função que declare o serviço que usa e rode os testes para ver se o compilador aceita o trecho.

```
blood update
```

Fonte: <https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md>

## Além do vídeo

- Oferta de hospedagem de VPS do patrocinador, com a recomendação de planos e a indicação de sistema operacional Ubuntu.
- Oferta do ebook gratuito Fábrica de Sistemas, com o processo de desenvolvimento com IA do canal.
- Opinião do canal sobre a premissa de uma linguagem otimizada para agentes e sobre a expectativa de migrar projetos no futuro.
- Plano de acompanhar os próximos capítulos do projeto até a recomendação de uso em produção.
