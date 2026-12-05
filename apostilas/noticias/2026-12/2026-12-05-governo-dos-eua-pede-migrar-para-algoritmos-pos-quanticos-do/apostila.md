# Governo dos EUA pede migrar para algoritmos pós-quânticos do NIST

_2026-12-05 · noticia_

Esta apostila explica o comunicado conjunto em que nove empresas de tecnologia apoiam a orientação do governo dos EUA para migrar a criptografia para os algoritmos pós-quânticos padronizados pelo NIST. Você vai entender o que é criptografia pós-quântica, por que a migração virou urgência e o que cada parte do comunicado pede. Também vai saber avaliar, na prática, o que essa troca muda para quem administra sistemas. No fim, há um glossário e os links oficiais para ler o comunicado completo.

## O fato

![Linha do tempo: o comunicado de 2 de dezembro e a notícia da Reuters em 3 de dezembro de 2](figuras/01-o-fato.png)

_Linha do tempo: o comunicado de 2 de dezembro e a notícia da Reuters em 3 de dezembro de 2_

Em 2 de dezembro de 2026, nove empresas de tecnologia publicaram um comunicado conjunto sobre a transição para a criptografia pós-quântica. Assinam o texto Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI e Oracle.

O comunicado diz que as empresas apoiam fortemente a orientação emitida pelo governo dos EUA. Essa orientação pede que as organizações passem para os algoritmos padronizados pelo Instituto Nacional de Padrões e Tecnologia (NIST) e que acelerem a migração o quanto antes.

No dia 3 de dezembro de 2026, a agência Reuters noticiou o apoio das empresas à orientação do governo dos EUA.

Fonte: <https://anthropic.com/news/joint-statement-post-quantum-cryptography>

## Por que isso importa

A criptografia é o que protege conexões e dados na internet, como o acesso a um site seguro, as mensagens trocadas entre serviços e os arquivos armazenados. Ela funciona com base em problemas matemáticos que são muito difíceis de resolver para computadores comuns.

Um computador quântico é um tipo de máquina que calcula de outra forma. Segundo a notícia que acompanha o comunicado, máquinas quânticas conseguem quebrar a proteção dos algoritmos de criptografia usados hoje. Por isso, a criptografia atual foi pensada para um mundo sem essa tecnologia.

A preocupação central tem nome: 'colher agora, decifrar depois'. Alguém pode capturar dados protegidos hoje e guardá-los até que um computador quântico capaz esteja disponível. Quando isso acontecer, os dados antigos poderiam ser decifrados. Por isso, a troca não espera a máquina ficar pronta.

Fonte: <https://anthropic.com/news/joint-statement-post-quantum-cryptography>

## O apoio à orientação do governo

A primeira parte do comunicado é o apoio. As empresas dizem apoiar fortemente a orientação emitida pelo governo dos EUA, que pede às organizações a migração para os algoritmos do NIST.

Esse apoio importa porque as empresas citadas operam grande parte da infraestrutura da internet, de serviços de nuvem a navegadores e redes de distribuição. Quando elas se alinham sobre o mesmo caminho, a mudança tende a chegar a quem depende desses serviços.

Fonte: <https://anthropic.com/news/joint-statement-post-quantum-cryptography>

## Os algoritmos pós-quânticos do NIST

![A criptografia está presente em conexões, autenticação e armazenamento de uma aplicação.](figuras/04-os-algoritmos-pos-quanticos-do-nist.png)

_A criptografia está presente em conexões, autenticação e armazenamento de uma aplicação._

O NIST, o instituto de padrões dos EUA, publicou padrões de criptografia pós-quântica (PQC, na sigla em inglês). O comunicado pede que as organizações migrem para os algoritmos desses padrões.

Trocar de algoritmo é trocar a base de segurança de um sistema. Ele não é um ajuste pequeno, porque a criptografia está presente em muitas partes de uma aplicação: conexões, autenticação e armazenamento. Por isso, a migração exige planejamento para cada ponto onde a criptografia atual é usada.

Fonte: <https://anthropic.com/news/joint-statement-post-quantum-cryptography>

## O pedido de acelerar

A terceira parte do comunicado é o pedido de pressa. As empresas pedem que a migração aconteça o quanto antes, e não em um prazo distante.

A pressa tem uma lógica simples. Migrar com calma, em condições normais, custa menos do que migrar de forma emergencial, quando a ameaça já está ativa. Quem começa agora ganha tempo para testar as mudanças sem interromper a operação.

Fonte: <https://anthropic.com/news/joint-statement-post-quantum-cryptography>

## O compromisso das empresas

A última parte do comunicado é o compromisso. As empresas dizem que estão trabalhando para apoiar organizações e governos na implementação dessa mudança em toda a internet.

Esse trecho não descreve um produto, um prazo ou uma ferramenta específica. Ele é uma declaração de intenção de apoio à migração. Para quem usa esses serviços, o efeito concreto dependerá de como cada empresa implementar a troca nos seus próprios produtos.

Fonte: <https://anthropic.com/news/joint-statement-post-quantum-cryptography>

## O que muda para você

Imagine uma pequena empresa que mantém um sistema de vendas online. Esse sistema usa criptografia para proteger os dados dos clientes e a comunicação entre o servidor e o navegador.

Com o comunicado, a empresa percebe que precisa saber onde a criptografia atual está em uso e quais partes precisarão ser trocadas. Ela não precisa trocar tudo amanhã, mas ganha uma razão clara para começar a mapear o sistema e planejar a migração antes de a pressão aumentar.

Fonte: <https://anthropic.com/news/joint-statement-post-quantum-cryptography>

## O que conferir

- O comunicado é uma declaração de apoio e de intenção. Ele pede a migração e diz que as empresas trabalham para apoiar organizações e governos, mas não fixa uma data única para todos.
- A urgência vem da orientação do governo dos EUA e da leitura das empresas sobre o risco. Trate o prazo como pressão para agir, não como data oficial de corte.
- A notícia da Reuters resume o apoio das empresas à orientação de novos padrões de criptografia do NIST. Para o texto exato, leia o comunicado publicado pelas próprias empresas.
- Antes de trocar qualquer algoritmo em produção, teste a mudança em ambiente de homologação e confira a documentação de cada fornecedor.

Fonte: <https://anthropic.com/news/joint-statement-post-quantum-cryptography>

## Glossário

- Criptografia pós-quântica (PQC): conjunto de algoritmos de criptografia desenhados para resistir a ataques feitos por computadores quânticos.
- NIST: Instituto Nacional de Padrões e Tecnologia dos EUA, que publica padrões técnicos, inclusive os de criptografia.
- Computador quântico: máquina que calcula com princípios da física quântica e pode resolver certos problemas de forma diferente dos computadores comuns.
- Algoritmo de criptografia: conjunto de regras matemáticas que transforma dados legíveis em dados protegidos e permite voltar a eles com a chave certa.
- Colher agora, decifrar depois: estratégia de capturar dados criptografados hoje para tentar decifrá-los no futuro, quando houver computadores quânticos capazes.

## Para onde ir depois

![Três passos para começar: acompanhar o NIST, fazer o inventário e checar os fornecedores.](figuras/10-para-onde-ir-depois.png)

_Três passos para começar: acompanhar o NIST, fazer o inventário e checar os fornecedores._

- Leia o comunicado completo na página da Anthropic: https://anthropic.com/news/joint-statement-post-quantum-cryptography
- Leia a versão publicada pela OpenAI: https://openai.com/index/joint-statement-post-quantum-cryptography/
- Acompanhe os padrões de criptografia pós-quântica publicados pelo NIST e veja quais deles se aplicam aos sistemas que você usa.
- Faça um inventário simples: liste onde seus sistemas usam criptografia e quais fornecedores precisarão atualizar seus produtos.

## Além do vídeo

- As duas versões publicadas do comunicado, na Anthropic e na OpenAI, com os respectivos links oficiais.
- A publicação da OpenAI está na categoria Cybersecurity e tem data de 2 de dezembro de 2026.
- A notícia da Reuters descreve o apoio das empresas como resposta à orientação do governo dos EUA para adotar os novos padrões de criptografia do NIST.
