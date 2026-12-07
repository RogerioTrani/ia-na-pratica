# Strata: modelo grande de IA no seu PC, sem API paga

_2026-12-06 · tutorial_

Esta apostila ensina a instalar o Strata, um programa aberto e gratuito que roda modelos grandes de IA no seu computador, sem conta e sem cobrança por mensagem. Você vai entender o que é o motor de inferência e por que a memória da máquina decide tudo. Depois, instala pelo terminal, lança o app, escolhe um pack que caiba na sua placa e liga uma ferramenta de código ao modelo local. No fim, você sabe conferir se a resposta chega na sua máquina e o que fazer quando a memória não dá conta.

## O que você terá no fim

No fim desta apostila, você terá o Strata instalado no seu computador, com um modelo grande de IA rodando na sua própria máquina. Segundo a página oficial, o projeto é gratuito, aberto, tem licença MIT e não pede cadastro. Você não cria conta em lugar nenhum e não paga por mensagem.

Você também vai saber escolher o pack do modelo que cabe na memória da sua placa de vídeo, ligar uma ferramenta de código ao modelo e conferir se a resposta chega. Cada passo traz a ação, o lugar onde fazer, o resultado esperado e o erro mais comum.

Fonte: <https://github.com/Niko1221/Strata>

## Como isso funciona

![O motor carrega o modelo na memória da máquina e faz as contas que geram cada resposta.](figuras/02-como-isso-funciona.png)

_O motor carrega o modelo na memória da máquina e faz as contas que geram cada resposta._

O Strata tem um motor de inferência. Esse é o programa que carrega o modelo na memória da máquina e faz as contas que geram cada resposta. Sem o motor, o modelo é só um arquivo grande parado no disco. Com o motor instalado no seu computador, o que você digita vai até a sua máquina, e não até um servidor de terceiros.

A memória é o ponto que mais importa. Cada pack é o pacote de um modelo, com tamanho e placa-alvo indicados na lista oficial. O pack precisa caber na memória da sua máquina. Para o Qwen4-35B-A3B, por exemplo, o pack Compact pesa 11,49 GB e é feito para placa de 12 GiB. Errar a escolha gera um modelo que não cabe ou uma resposta arrastada, por isso o pack é a primeira decisão, antes de qualquer outra configuração.

Por último, o Strata fala os formatos de API que muitas ferramentas de código já usam. A documentação cita as APIs compatíveis com OpenAI e com Anthropic. Por isso, uma ferramenta de código pode apontar para o modelo que roda na sua máquina.

Fonte: <https://github.com/Niko1221/Strata>

## Antes de começar

Você precisa de um terminal aberto e de um computador com um dos hardwares suportados. Para os packs do Qwen4-35B-A3B, a documentação diz que todos começam em placa de 6 GiB ou em Mac com 16 GiB, e que rodam mais rápido com mais memória.

No Linux ou no Mac, instale o Strata com o comando abaixo. Ele baixa o script de instalação oficial e o executa. Espere o script terminar. Quando ele devolver o prompt normal, a instalação acabou.

Se preferir uma janela de chat em vez do terminal, há um app para Windows, Linux e Mac, com um instalador por sistema. Os arquivos da versão atual são Strata-0.2.28-windows-x64-setup.exe, Strata-0.2.28-linux-x86_64.AppImage e Strata-0.2.28-macos-arm64.dmg. No primeiro início, o app baixa o motor para a placa da sua máquina.

- NVIDIA GeForce RTX das séries 20, 30, 40 e 50.
- AMD Radeon RX 7700, 7800 e 7900, RX 9060 e 9070, e AI PRO R9700.
- AMD Radeon RX 6800 e 6900, em caráter experimental.
- Intel Arc, no Linux.
- Apple Silicon, a partir do M1.
- AMD Ryzen AI Max, também chamado Strix Halo.
- NVIDIA DGX Spark, no Linux.

```
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

Fonte: <https://github.com/Niko1221/Strata>

## Instalação no Windows

No Windows, o script do Linux e do Mac não serve. Use a linha de PowerShell abaixo. Ela baixa o instalador oficial e o executa, com tempo limite de 120 segundos.

Quando a instalação terminar, abra uma janela nova de terminal. O caminho do sistema só é atualizado nela, e sem isso o comando de lançamento não é reconhecido.

```
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

Fonte: <https://github.com/Niko1221/Strata>

## Passo a passo

1. Lance o app: no terminal, rode o comando de lançamento do Strata, que está no bloco da próxima seção. Resultado esperado: o assistente da primeira execução pergunta qual modelo baixar e mostra o progresso do download.
2. Escolha o pack: na lista oficial, compare o tamanho de cada pack com a memória da sua placa. Resultado esperado: você sabe qual pack baixar, porque cada linha traz o tamanho do arquivo e a placa para a qual ele foi feito.
3. Ligue a ferramenta: rode o comando de conexão do Strata, que também está num bloco próprio, e escolha a ferramenta de código que você já usa. Resultado esperado: a tela mostra as instruções de configuração dessa ferramenta.
4. Acompanhe a execução: com o app aberto no terminal, observe o modelo carregado e o comportamento da máquina enquanto a resposta sai. Resultado esperado: a janela mostra o modelo ativo e o uso da máquina em tempo real.

Fonte: <https://github.com/Niko1221/Strata>

## Lançar o app pelo terminal

Esse comando abre o app no terminal. Ele não baixa o modelo sozinho: ele abre um assistente que pergunta qual modelo baixar e mostra o progresso do download. A escolha feita nessa conversa define o pack que vai para a memória da placa, por isso leia a próxima seção antes de confirmar.

Se o comando não for reconhecido no Windows, abra uma janela nova de terminal e tente de novo.

```
strata launch
```

Fonte: <https://github.com/Niko1221/Strata>

## Escolher o pack pela memória da placa

![Pesos dos três packs do Qwen4-35B-A3B em GB: Compact, Balanced e Ultra.](figuras/07-escolher-o-pack-pela-memoria-da-placa.png)

_Pesos dos três packs do Qwen4-35B-A3B em GB: Compact, Balanced e Ultra._

A lista oficial do Qwen4-35B-A3B tem três packs. O Strata Compact pesa 11,49 GB e é feito para placa de 12 GiB. O Strata Balanced pesa 22,64 GB e é feito para placa de 24 GiB. O Strata Ultra pesa 28,08 GB e é feito para placa de 32 GiB. O tamanho e a placa-alvo ficam na mesma linha, então a comparação é direta: o pack precisa caber na sua placa.

Se o pack não couber na memória, escolha outro da lista, com menos GB. Essa é a correção que a própria lista permite, sem tentativa às cegas.

Atenção ao Tencent Hy4-Flash, porque ali a referência é outra. Nessa série, o número no nome é a RAM que o pack foi feito para usar. SQ-64 é feito para 64 GiB de RAM, SQ-96 para 96 GiB e SQ-128 para 128 GiB. A placa de vídeo aparece em outra coluna, com 8, 12 ou 16 GiB conforme o pack. Não leia o número do nome como memória da placa.

Fonte: <https://github.com/Niko1221/Strata>

## Ligar a ferramenta de código

Esse comando mostra as instruções de configuração da ferramenta que você escolher na tela. A documentação cita Claude Code, Codex CLI, OpenCode, oh-my-pi, pi.dev, Hermes Agent e OpenClaw, e outras ferramentas que usam as APIs compatíveis com OpenAI e Anthropic.

A vantagem é que a ferramenta passa a usar o modelo que roda na sua máquina. O Strata é gratuito, então o modelo local não tem a cobrança de um serviço pago. Siga as instruções que aparecem na tela para a ferramenta que você usa.

```
strata connect
```

Fonte: <https://github.com/Niko1221/Strata>

## Acompanhar modelo e hardware

Com o app aberto no terminal, a tela mostra o modelo ativo, a velocidade, o uso de memória e as requisições recentes. É a forma de ver, durante o uso, se a placa segura o trabalho.

Se a memória estiver no limite, a saída é escolher um pack menor da lista oficial. Não adianta insistir no mesmo pack: a conta de memória continua a mesma.

Fonte: <https://github.com/Niko1221/Strata>

## Exemplo completo

Imagine que a sua máquina tem uma placa de 12 GiB e que você quer usar o Qwen4-35B-A3B. Na lista oficial, o Compact, de 11,49 GB, é o pack feito para essa placa. O Balanced, de 22,64 GB, é feito para 24 GiB, então não é o indicado para ela.

Com esse pack escolhido, você lança o app com o comando de lançamento, confirma o download no assistente e acompanha o progresso. Depois, roda o comando de conexão, escolhe a ferramenta de código que você usa e segue as instruções da tela. Por fim, manda uma tarefa sua de verdade no app de chat.

Se a memória ficar no limite durante o uso, volte à lista e escolha um pack com menos GB. A regra é a mesma em todos os casos: o pack tem de caber na sua placa.

Fonte: <https://github.com/Niko1221/Strata>

## Teste de pronto

- [ ] O comando de lançamento abriu o app, e o assistente pediu o modelo e mostrou o progresso do download.
- [ ] O pack escolhido tem tamanho e placa-alvo compatíveis com a memória da sua máquina, conforme a lista oficial.
- [ ] O comando de conexão mostrou as instruções da ferramenta que você usa, e você as seguiu.
- [ ] Você mandou uma tarefa sua de verdade no app de chat, e a resposta apareceu na mesma janela, junto dos arquivos e da pré-visualização.
- [ ] Durante a resposta, a janela de execução no terminal mostrou o modelo ativo e o uso da máquina.

Fonte: <https://github.com/Niko1221/Strata>

## Erros comuns e cuidados

- Usar o script do Linux ou do Mac no Windows. No Windows, use a linha de PowerShell da seção de instalação.
- Comando não reconhecido no Windows. Abra uma janela nova de terminal, porque o caminho do sistema só é atualizado nela.
- Pack grande demais para a memória. Escolha outro pack da lista oficial, com menos GB.
- Ler o número do Tencent Hy4-Flash como memória da placa. Nessa série, o número do nome é a RAM do sistema.
- Estranhar a espera no primeiro início do app de desktop. Nele, o primeiro início baixa o motor para a placa da sua máquina, então a espera inicial é normal.
- Confundir packs diferentes. Gyro-S e Gyro-M, do Qwen3.8-Flash-Next da agentionai, usam menos memória, mas são mais lentos. Eles não são os packs do Qwen4-35B-A3B.
- Conferir os números antes de confiar. Tamanho e placa-alvo vêm da lista oficial de packs, e a escolha do pack continua sendo sua, conforme a memória da sua máquina.

Fonte: <https://github.com/Niko1221/Strata>

## Glossário

- Motor de inferência: programa que carrega o modelo na memória da máquina e faz as contas que geram cada resposta.
- Pack: pacote de um modelo com tamanho em GB e placa-alvo indicados na lista oficial.
- GiB: unidade de memória. Na lista de packs, indica para qual placa de vídeo o pack foi feito.
- Placa de vídeo: componente que executa o modelo; a memória dela limita o pack que cabe.
- API: forma padronizada de uma ferramenta pedir respostas a um modelo. APIs compatíveis com OpenAI e Anthropic são usadas por muitas ferramentas de código.
- Terminal: janela de texto onde você digita comandos para o sistema.
- PowerShell: terminal do Windows, usado na linha de instalação para esse sistema.
- Licença MIT: licença de software aberto que permite usar e modificar o código, conforme o arquivo LICENSE do projeto.

Fonte: <https://github.com/Niko1221/Strata>

## Plano de 7 dias

- Dia 1: instale o Strata com o comando do seu sistema.
- Dia 2: lance o app com o comando de lançamento e siga o assistente.
- Dia 3: escolha o pack pelo tamanho e pela placa-alvo indicados na lista oficial.
- Dia 4: rode o comando de conexão e configure a ferramenta de código que você usa.
- Dia 5: acompanhe o modelo e o hardware durante uma execução.
- Dia 6: faça o teste com uma tarefa sua de verdade no app de chat.
- Dia 7: refaça o teste com outra tarefa sua.

Fonte: <https://github.com/Niko1221/Strata>

## Para onde ir depois

- Leia o guia de modelos e compatibilidade (docs/MODELS.md) para comparar tamanhos, necessidade de memória e compatibilidade.
- Consulte a solução de problemas (docs/TROUBLESHOOTING.md) quando um comando falhar.
- Veja o guia do terminal (docs/TERMINAL_LAUNCH.md) para o lançamento e a conexão com as ferramentas.
- Use o guia de instalação completo (docs/INSTALL.md) se o app ou o terminal não se comportarem como descrito aqui.

Fonte: <https://github.com/Niko1221/Strata>

## Além do vídeo

- Qwen3.8-Flash-Next, com as opções ISTA-DASLab (recomendada), Unsloth, Gyro da agentionai, Swift 1.5, NVFP4 e OrcaRouter.
- Inkling 2 Mini, com os packs SQ-20 (19,37 GB), SQ-15 (14,35 GB) e SQ-10 (10,47 GB), além de GSQ-RCO e Unsloth. A documentação diz que uma placa de 4 GiB basta para começar.
- Qwen3.6-35B-A3B e Ornith-1.5-35B-A3B, com os packs Unsloth e os packs Ornith AI, sob licença MIT.
- Compilar o Strata a partir do código-fonte, pelo guia SOURCE_INSTALL, e instalar com Docker, pelo guia DOCKER.
- Comparar velocidade em outros hardwares pelo guia de benchmarks da comunidade (COMMUNITY_BENCHMARKS).
- Entender por dentro como o Strata funciona, no guia HOW_IT_WORKS.
- Configurar AMD Radeon RX 6800 e 6900 (experimental), Intel Arc no Linux, AMD Ryzen AI Max (Strix Halo) e NVIDIA DGX Spark no Linux, cada um com guia próprio.
- Usar o modelo com imagens, além de chat e código, conforme a descrição do projeto.
