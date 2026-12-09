# Astryx, da Meta, ajuda o Claude a fugir da cara de site de IA

_2026-12-09 · reportagem_

Esta apostila explica o que a Meta liberou de graça para deixar sites feitos com o Claude com cara menos genérica: o Astryx, um sistema de design (design system) com mais de 150 componentes. Ela também apresenta outros quatro plugins gratuitos que cobrem temas, biblioteca de componentes, animações e revisão do projeto pronto. Ao final da leitura, você saberá por que sites feitos por IA costumam parecer iguais, o que cada plugin faz e em que etapa do trabalho ele entra. Você também saberá como localizar o Astryx e comparar os plugins antes de testá-los no seu projeto.

## O fato

A Meta liberou gratuitamente o sistema de design que roda em mais de 13.000 aplicativos da empresa. Com ele, o Claude passa a desenhar sites com essa base visual. O sistema se chama Astryx.

Além do Astryx, existem outros quatro plugins gratuitos que ampliam o que o Claude consegue entregar em interfaces: Hallmark, 21st MCP, Hairline e Unslop. Juntos, eles cobrem da base visual até a revisão final da tela.

## Por que isso importa

Site feito por IA tem cara de site feito por IA, e a causa tem nome técnico. Sem um padrão visual para seguir, o modelo costuma montar cada tela do zero. O resultado são botões, tabelas e menus parecidos entre si, que quem já viu muitos sites reconhece de longe.

Por isso pedir "deixa mais bonito" no prompt ajuda pouco. Há outro caminho: dar ao Claude peças, regras e uma etapa de revisão já prontas. Cada um dos plugins cobre uma dessas partes.

## Astryx: a base do sistema

Um design system é o conjunto de componentes e regras visuais que mantém todos os aplicativos de uma empresa com a mesma aparência. Componente é cada peça reutilizável da interface, como um botão, uma tabela ou um menu.

O Astryx é o design system da própria Meta, e é gratuito. Ele traz mais de 150 componentes prontos, os mesmos que os engenheiros da Meta usam. Quando o Claude monta uma tela com essas peças, ele deixa de inventar cada elemento e passa a usar blocos já testados. Por isso a tela nasce mais limpa e consistente, no padrão que um app grande exige.

## Hallmark: o visual com personalidade

O Hallmark cuida da aparência, e não da estrutura das peças. Ele dá ao Claude 50 temas premium. Na prática, você começa de um visual já definido, em vez de partir de uma página em branco.

O projeto tem mais de 60.000 estrelas no GitHub. A estrela é a forma como usuários do GitHub marcam um projeto de que gostaram, então o número indica bastante interesse da comunidade. Ele não garante, sozinho, que o resultado servirá para o seu caso.

## 21st MCP: a biblioteca ampliada

![O Astryx traz mais de 150 componentes; a biblioteca do 21st MCP, mais de 10.000.](figuras/05-21st-mcp-a-biblioteca-ampliada.png)

_O Astryx traz mais de 150 componentes; a biblioteca do 21st MCP, mais de 10.000._

MCP é o protocolo que conecta o Claude a ferramentas externas. Pense nele como um canal padronizado: por ele, o Claude consegue buscar recursos fora da conversa.

O 21st MCP abre para o Claude uma biblioteca com mais de 10.000 componentes e modelos de interface. Com isso, você deixa de construir cada botão do zero, e o Claude busca uma base pronta para adaptar ao seu projeto. A diferença para o Astryx é o tamanho do catálogo: o Astryx traz mais de 150 peças, enquanto esta biblioteca traz mais de 10.000.

## Hairline: o movimento da página

Depois do visual vem o movimento, e é nele que o Hairline atua. Ele ensina ao Claude 10 regras por trás das animações de linha que reagem ao cursor, como um traço que acompanha o mouse pela tela.

Esse tipo de detalhe costuma ser feito por um designer cuidadoso. Com as regras aplicadas, a página ganha esse acabamento sem que alguém precise desenhar cada animação manualmente.

## Unslop: a revisão do projeto pronto

O Unslop entra depois que o projeto está pronto. Ele percorre a página procurando cada sinal de design feito por IA e refaz a tela, passo a passo, como faria um designer experiente ao revisar um trabalho.

A vantagem é trocar a caça manual de defeitos por uma revisão automática. Você não precisa identificar sozinho, olhando a tela, onde o visual denuncia a origem por IA.

## Os números

![Quantidade de aplicativos da Meta que rodam o sistema de design Astryx.](figuras/08-os-numeros.png)

_Quantidade de aplicativos da Meta que rodam o sistema de design Astryx._

- 13.000 aplicativos: quantidade de aplicativos da Meta que rodam o sistema de design Astryx. Mostra que o sistema é usado em larga escala dentro da própria empresa.
- 150 componentes: peças prontas do Astryx, as mesmas usadas pelos engenheiros da Meta. Cada componente é uma peça de interface, como um botão ou uma tabela.
- 50 temas premium: visuais prontos do Hallmark para você escolher como ponto de partida.
- 60.000 estrelas no GitHub: marca de aprovação de usuários do GitHub para o Hallmark. Indica interesse da comunidade, não garante qualidade para cada projeto.
- 10.000 componentes e modelos: tamanho da biblioteca que o 21st MCP abre para o Claude. Mede o catálogo disponível, não a qualidade de cada item.
- 10 regras: conjunto de regras de animação do Hairline para as linhas que reagem ao cursor.

## O que muda para você

![Sem base, cada campo nasce do zero; com o Astryx, vêm de componentes testados.](figuras/09-o-que-muda-para-voce.png)

_Sem base, cada campo nasce do zero; com o Astryx, vêm de componentes testados._

Exemplo: você pede ao Claude uma página de cadastro. Sem base, ele monta cada campo, botão e aviso do zero, e o resultado tende ao visual genérico. Com o Astryx como base, os campos e botões vêm de componentes já testados, e a tela sai com consistência.

A mudança principal está no ponto de partida. Você deixa de começar do zero e passa a adaptar peças prontas, escolher um tema e, no fim, revisar o resultado com o Unslop. Cada etapa tem uma função diferente, e pular alguma delas tende a deixar a tela com cara de IA.

## O que fazer hoje

1. Procure por Astryx no GitHub. Resultado esperado: o projeto do design system aparece nos resultados da busca.
2. Leia a descrição de cada um dos cinco plugins e anote em qual etapa ele atua: base, tema, biblioteca, movimento ou revisão. Resultado esperado: você tem uma lista de qual plugin cobre cada etapa do seu projeto.

## O que conferir

Os números desta apostila são os que a fonte informa: 13.000 aplicativos, 150 componentes, 50 temas, 60.000 estrelas, 10.000 componentes e 10 regras. Eles medem tamanho e aprovação, e não garantem que o resultado vai ficar bom no seu caso.

Os 150 componentes do Astryx e os 10.000 da biblioteca do 21st MCP são catálogos diferentes, de origens diferentes. Não some um número ao outro nem compare como se fossem o mesmo tipo de coisa.

As estrelas no GitHub indicam que muita gente marcou o projeto, mas não substituem o seu teste. Antes de confiar em um plugin para um projeto real, rode-o numa tela de teste e veja se o resultado combina com o que você precisa.

A revisão automática do Unslop reduz a chance de sinais de IA na tela, mas o olhar humano continua necessário para decidir se a interface atende ao objetivo do produto.

## Glossário

- Design system: conjunto de componentes e regras visuais que mantém um conjunto de aplicativos com a mesma aparência.
- Componente: peça reutilizável da interface, como botão, tabela ou menu.
- Tema: conjunto de cores, tipografia e estilo visual aplicado à interface.
- MCP: protocolo que conecta o Claude a ferramentas e fontes externas.
- GitHub: plataforma onde desenvolvedores publicam e compartilham código.
- Estrela (no GitHub): marcação que um usuário faz para indicar que gostou de um projeto.
- Animação de linha: efeito visual em que um traço se move ou reage ao movimento do cursor.

## Para onde ir depois

![Ordem das etapas do projeto: base, tema, biblioteca, movimento e revisão.](figuras/13-para-onde-ir-depois.png)

_Ordem das etapas do projeto: base, tema, biblioteca, movimento e revisão._

- Escolha um dos plugins desta apostila e teste-o em um projeto pequeno, como uma página de apresentação.
- Compare o resultado com e sem o plugin, observando o que mudou em botões, espaçamento e movimento.
- Depois, combine as etapas: base, tema, biblioteca, movimento e revisão, na ordem em que cada uma aparece no projeto.
