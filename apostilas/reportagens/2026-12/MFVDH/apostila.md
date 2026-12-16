# Qwen3.5-9B direto do UEFI, sem sistema operacional

_2026-12-16 · reportagem_

Esta apostila explica como o projeto open-source llm.asm roda o Qwen3.5-9B, da Alibaba, direto de um pendrive de 16 GB, numa RTX 3090, sem Windows, Linux ou CUDA. Você vai entender por que a IA local passa por tantas camadas, como o boot pelo firmware UEFI substitui o sistema operacional e o que medem os números de 105,4 tokens por segundo e 5,3 GB. Também vai ver os limites do projeto, que ainda é experimental, e por que o teste do pendrive não se mistura com outros testes. No fim, você sabe separar o que o seu ambiente de IA local precisa do que é só camada herdada.

## O fato

O desenvolvedor Alexey Fateev demonstrou o modelo Qwen3.5-9B, da Alibaba, rodando numa RTX 3090 a partir de um pendrive bootável de 16 GB. A velocidade medida foi de 105,4 tokens por segundo, sem Windows, sem Linux e sem a plataforma CUDA da NVIDIA. O vídeo mostra o boot completo num computador físico, sem máquina virtual e sem uma instalação de Linux por baixo.

A base da demonstração é o llm.asm, um projeto open-source escrito em assembly. A reportagem que cobriu o caso é do Wccftech, de 13 de dezembro de 2026.

## Por que isso importa

![Camadas entre o modelo e a placa de vídeo: sistema, driver e CUDA no meio.](figuras/02-por-que-isso-importa.png)

_Camadas entre o modelo e a placa de vídeo: sistema, driver e CUDA no meio._

Rodar um modelo de IA no seu computador parece simples, mas o caminho entre o modelo e a placa de vídeo é longo. No meio existem o sistema operacional, o driver da placa e a plataforma CUDA. CUDA é a plataforma da NVIDIA que permite a programas usarem a placa para cálculo. Driver é o programa que faz o sistema conversar com um componente, neste caso a placa.

Cada camada consome memória e tempo, e cada uma pode dar problema na sua configuração. Por isso o teste importa: ele mostra que um caminho mais curto também funciona, pelo menos nesse caso específico.

## Boot pelo UEFI, sem sistema operacional

O llm.asm é escrito em assembly, uma linguagem de programação muito próxima das instruções que o processador executa. Essa proximidade com o hardware permite controlar a máquina em baixo nível, sem a camada de um sistema completo.

Em vez de carregar um sistema operacional, o computador inicia pelo firmware UEFI da placa-mãe. Firmware é o programa gravado no próprio hardware que inicia a máquina antes de qualquer sistema. A partir dele sobe um executável de 704 KB, bem pequeno para o que faz.

## Modelo carregado e GPU iniciada pelo firmware

![O modelo vai para a memória e a GPU é iniciada pelo firmware R610, sem driver e CUDA.](figuras/04-modelo-carregado-e-gpu-iniciada-pelo-fir.png)

_O modelo vai para a memória e a GPU é iniciada pelo firmware R610, sem driver e CUDA._

O executável carrega uma versão compactada do Qwen3.5-9B, de 5,3 GB, direto para a memória. Depois ele inicia a placa de vídeo usando o firmware de GPU da NVIDIA, chamado R610.

Esse caminho passa por fora do driver gráfico comum e do runtime CUDA. Na prática, a distância entre o modelo e a placa fica menor, porque há menos camadas no meio.

## A prova: 105,4 tokens por segundo

![Velocidade de geração do Qwen3.5-9B numa RTX 3090, com boot pelo pendrive.](figuras/05-a-prova-105-4-tokens-por-segundo.png)

_Velocidade de geração do Qwen3.5-9B numa RTX 3090, com boot pelo pendrive._

O modelo rodou a 105,4 tokens por segundo numa RTX 3090. Token é um pedaço de texto que o modelo gera. Por isso esse número mede a velocidade de geração: quantos pedaços de texto saem por segundo.

O teste foi feito com o computador ligado direto pelo pendrive, sem máquina virtual e sem Linux por baixo. A janela de contexto chegou a 64K tokens, que é a quantidade de texto que o modelo consegue considerar de uma vez.

## Interação pelo teclado e painel de GPU

Dá para usar o modelo com um teclado USB comum. Enquanto o modelo responde, um painel na tela mostra estatísticas da placa em tempo real. Isso permite acompanhar o que a GPU está fazendo durante a geração.

Todo o fluxo fica dentro da própria máquina, do pendrive até a resposta na tela.

## Os números

- 105,4 tokens por segundo: velocidade de geração do Qwen3.5-9B numa RTX 3090, com boot pelo pendrive. Serve para comparar essa configuração com ela mesma, não para prever o desempenho de outro modelo ou de outra placa.
- 16 GB: capacidade do pendrive usado no boot.
- 704 KB: tamanho do executável que sobe o sistema.
- 5,3 GB: tamanho da versão compactada do Qwen3.5-9B carregada na memória.
- 64K tokens: tamanho da janela de contexto no teste.
- Cerca de 150 tokens por segundo: velocidade do Qwen4-35B-A3B numa RTX 3090, em testes anteriores, não no boot por pendrive. Não dá para somar esse número nem compará-lo direto com os 105,4.

## Limites do projeto

O llm.asm ainda é um projeto experimental. Ele não é uma alternativa pronta e plug-and-play ao software de IA convencional.

Segundo a documentação do projeto no GitHub, o llm.asm também roda o Qwen4-35B-A3B a cerca de 150 tokens por segundo numa única RTX 3090. Esse número vem de testes anteriores, não da demonstração de boot por pendrive.

## Código aberto sob licença MIT

O código do llm.asm é livre sob a licença MIT, que permite estudar, testar e adaptar o projeto. Para quem desenvolve, isso significa poder ler como o boot, o carregamento do modelo e a inicialização da GPU são feitos, em vez de depender de uma caixa-preta.

Ler e adaptar é diferente de usar em produção. Como o projeto ainda é experimental, o estudo é o caminho mais seguro por enquanto.

## O que muda para você

Exemplo: imagine que você usa uma RTX 3090 para rodar modelos localmente e sente que o sistema e as camadas de software pesam no resultado. A demonstração mostra que, com o boot do llm.asm, o Qwen3.5-9B chegou a 105,4 tokens por segundo. Isso não diz que o seu computador vai chegar ao mesmo número, porque o seu ambiente é outro.

O ganho prático é separar o que o modelo usa de fato do que roda junto no seu ambiente. Parte disso pode ser camada que você não precisa para a inferência, que é o processo de gerar respostas. Antes de trocar de placa, vale medir o conjunto inteiro.

## O que conferir

- Os 105,4 tokens por segundo são do Qwen3.5-9B com boot pelo pendrive numa RTX 3090. Não valem para outros modelos, outras placas nem para o boot tradicional com sistema operacional.
- Os cerca de 150 tokens por segundo do Qwen4-35B-A3B vêm de testes anteriores, não do boot por USB. Não some esse número ao principal nem os compare direto.
- Os 64K tokens são o que apareceu no teste, não um limite garantido para qualquer uso.
- O llm.asm é experimental. Antes de depender dele, confirme se ele resolve o seu caso.
- Antes de confiar em qualquer número, rode o teste na sua máquina e meça o desempenho com as suas condições.

## Glossário

- Assembly: linguagem de programação de baixo nível, próxima das instruções do processador.
- Bare metal: programa que roda direto no hardware, sem sistema operacional por baixo.
- CUDA: plataforma da NVIDIA que permite a programas usar a placa de vídeo para cálculo.
- Driver: programa que faz o sistema operacional conversar com um componente, como a placa de vídeo.
- Firmware: programa gravado no hardware que inicia ou controla o componente antes ou junto do sistema.
- GPU: processador gráfico da placa de vídeo, usado também para cálculo de IA.
- Inferência: uso de um modelo já treinado para gerar respostas.
- Janela de contexto: quantidade de texto que o modelo considera de uma vez.
- Licença MIT: licença de código aberto que permite estudar, usar e adaptar o código, com poucas condições.
- Máquina virtual: computador simulado dentro de outro computador.
- Pendrive bootável: pendrive preparado para iniciar o computador a partir dele.
- Token: pedaço de texto que o modelo lê ou gera.
- UEFI: firmware da placa-mãe que inicia o computador e pode carregar um programa antes de qualquer sistema operacional.

## Para onde ir depois

- Leia a documentação do llm.asm no GitHub, onde estão os números de testes anteriores e a descrição do projeto.
- Compare o boot pelo pendrive com o seu ambiente atual, medindo tokens por segundo e o uso da GPU durante a resposta.
- Estude o código em assembly para entender como o boot, o carregamento do modelo e a inicialização da placa acontecem, e adapte com cuidado sob a licença MIT.

## Além do vídeo

- Outro caso da mesma reportagem: um pesquisador rodou um modelo de 235 bilhões de parâmetros da Alibaba num PC com 32 GB de RAM, sem aceleração de GPU, usando um SSD comum. Não tem relação com o llm.asm.
- Qwen4 a 710 tokens por segundo numa RTX 5090 e a 77 numa RTX 3060: outro modelo, outras placas e outro teste, não comparável com os 105,4 tokens por segundo do llm.asm.
- Otimizações de software que melhoraram o desempenho da RTX 3090 sem troca de hardware, em outro caso não ligado ao llm.asm.
