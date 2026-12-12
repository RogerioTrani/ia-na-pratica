# Sua foto já existe. Por que refazer tudo do zero?

_2026-12-12 · noticia_

Esta apostila explica o ForceEdit, um modelo de imagem para imagem publicado no Hugging Face que parte de uma foto que você já tem e devolve uma versão nova dela. Você vai entender o problema que ele tenta resolver, que é o desgaste visual de edições feitas uma após a outra, e como esse problema aparece nos números medidos pelos autores. Também vai saber como abrir a página oficial, baixar os arquivos ou executar o modelo ali mesmo, e o que conferir antes de confiar no resultado. No fim, você tem um exemplo de edições em sequência e um plano para testar com a sua própria imagem.

## O fato

O ForceEdit é um modelo de imagem para imagem publicado no Hugging Face, a plataforma que hospeda modelos de IA. Ele está na página oficial ming0531/ForceEdit, que se descreve como um modelo de imagem para imagem: você entrega uma imagem e o modelo trabalha a partir dela.

A página oferece duas formas de uso. A primeira é baixar os arquivos do modelo e explorá-los por conta própria. A segunda é executar o modelo diretamente no Hugging Face, por um Space ao vivo que roda com ZeroGPU, sem instalar nada na sua máquina.

A página também traz a informação de que o ForceEdit foi feito para edições em muitas etapas seguidas sobre a mesma imagem. Os autores afirmam que ele evita o desvio de cor acumulado e o colapso visual que aparecem quando uma imagem é editada várias vezes. Essa afirmação vem da própria página, com os testes descritos mais abaixo.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Por que isso importa

Existem dois jeitos comuns de gerar uma imagem com IA. No primeiro, você descreve o que quer em texto e o modelo cria a imagem do zero. No segundo, você parte de uma imagem existente e pede uma mudança nela. Esse segundo caso é o de imagem para imagem. Ele faz sentido quando a imagem já existe, como uma foto de produto ou uma capa, e refazer tudo do zero seria mais trabalho do que compensa.

O problema aparece quando você faz uma edição, usa o resultado como base para a próxima e repete isso muitas vezes. Cada passagem introduz um pequeno erro. Com o tempo, esses erros se somam: as cores se deslocam, as formas perdem nitidez e a imagem pode se degradar a ponto de não parecer mais a original. Os autores chamam esse efeito de desvio de cor que se acumula e de colapso visual.

Por isso o ForceEdit é apresentado como um modelo para edição em sequência, e não só para uma troca isolada. A pergunta que ele responde é: depois de muitas edições seguidas, a imagem ainda parece a mesma e ainda tem a mudança pedida?

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Edição em sequência: 1.000 edições seguidas

O resultado mais forte da página é um teste de 1.000 edições consecutivas ativas. O modelo testado foi o FLUX.2-klein-9B, com cada etapa reencodificada em pixels na resolução de 768×768. Ou seja, a imagem é salva como pixels a cada etapa, do mesmo jeito que aconteceria se você exportasse e reimportasse o arquivo entre uma edição e outra.

No mesmo teste, a página compara o ForceEdit com outros oito métodos: o modelo original sem ajuste (Vanilla), Emu Edit, VAE-LFA, FreqEdit, SpotEdit, Revelio, uma versão sem ajuste de treino chamada PAB e o ForceEdit completo. Segundo a descrição, os métodos sem o ForceEdit queimam, entram em artefatos com cara de neon ou perdem a geometria do ambiente. A versão com PAB sem treino estabiliza a estrutura, mas com uma leve mudança de tom. O ForceEdit completo mantém os detalhes, como o painel da parede, o assoalho de madeira, a geometria do chapéu e o traço nítido, até a edição 1.000.

O ponto para o leitor é este: o teste não mede uma edição só. Ele mede o que acontece quando a mesma imagem passa por centenas de edições. É isso que diferencia o ForceEdit de um modelo que funciona bem na primeira tentativa.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## O treino: um LoRA por modelo base

![O ForceEdit publica LoRAs para 11 modelos de edição de imagem de peso aberto.](figuras/04-o-treino-um-lora-por-modelo-base.png)

_O ForceEdit publica LoRAs para 11 modelos de edição de imagem de peso aberto._

Um LoRA é um conjunto pequeno de pesos que se acopla a um modelo grande sem refazer o modelo inteiro. No ForceEdit, cada LoRA é do tipo Debiased Self-Forcing, abreviado como DSF, com rank 16. Os autores publicam esses LoRAs para 11 modelos de edição de imagem de peso aberto, distribuídos em quatro famílias de arquitetura: DiT latente ou MMDiT, DiT com dois codificadores, MoT sem VAE e híbrido AR com DiT.

Cada LoRA é treinado sem pares de edição, ou seja, sem exemplos de imagem antes e depois da mesma edição. Segundo a página, o treino leva menos de 1,5 hora de GPU. Onde o modelo base permite, o LoRA é incorporado aos pesos sem custo extra de execução.

Além do LoRA, a página descreve um plug-in chamado Blended-Flow Progressive Anchor Blending, abreviado como PAB, que não adiciona tokens extras e combina com o LoRA. O LoRA trata a deriva que se acumula entre as edições. O PAB estabiliza a estrutura da imagem ao longo da cadeia.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Os números

Os números abaixo vêm da tabela de 200 turnos da página. Cada linha compara o modelo base sem o ForceEdit com o ForceEdit aplicado sobre ele. Os testes usam imagens de 512×512 com seeds compartilhadas por turno e GPU exclusiva para cada medição. Leia cada número junto com a métrica e a configuração, porque eles não servem para comparar modelos diferentes entre si.

Três métricas importam. O LPIPS mede a diferença perceptual em relação à imagem de referência, e quanto menor, mais parecida ela é. O CLIP-I mede a semelhança semântica com a imagem original, e quanto maior, melhor. O DINO mede a semelhança estrutural, e quanto menor, melhor. A página também dá uma nota de qualidade e de preservação de 1 a 5, dada por um modelo de linguagem de visão local, o Qwen3-VL-8B-Instruct.

- FLUX.2-klein-9B, após 200 turnos: LPIPS caiu de 0,4958 (sem o ForceEdit) para 0,0004 (com o ForceEdit). Quanto menor, mais parecida com a original.
- FLUX.2-klein-9B, após 200 turnos: CLIP-I subiu de 0,4270 para 0,9985. Quanto maior, mais a semântica da imagem original se mantém.
- FLUX.2-klein-9B, após 200 turnos: DINO caiu de 0,9042 para 0,2155. Quanto menor, mais a estrutura se mantém.
- FLUX.2-klein-9B, nota de qualidade e preservação com o ForceEdit: 5,00 de 5,00. A nota é de 1 a 5 e vem da avaliação do modelo de linguagem de visão, não de uma medição de pixel.
- FLUX.2-klein-9B, latência com o ForceEdit: 935 ms por turno, com 32,9 GiB de memória de GPU. Esse valor vale para a configuração testada, em GPU exclusiva.
- FLUX.1-Kontext-dev, após 200 turnos com o ForceEdit: LPIPS de 0,3415, CLIP-I de 0,8676 e nota de qualidade de 4,00. Esse modelo mostra ganho menor que o FLUX.2-klein-9B, e vale ler os números dele separadamente.
- A página também mede PSNR como referência de pixel estrito. Ela avisa que o PSNR penaliza demais deslocamentos de 1 a 2 pixels em 200 turnos, por isso as métricas perceptuais têm prioridade.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Acelerar com Revelio

A página mostra uma combinação do ForceEdit com o Revelio, um método de execução esparsa de tokens. A ideia é reduzir o tempo de cada passo de difusão, mantendo a qualidade. O LoRA DSF do FLUX.2-klein-9B se funde linearmente aos pesos base antes de o Revelio ser anexado, e isso é o que permite a combinação, segundo a página.

A tabela abaixo compara configurações no FLUX.2-klein-9B com 4 passos e reencodificação em pixels. O ForceEdit de referência ocupa a linha de base de 1,00×. As linhas seguintes mostram o ganho de velocidade e as métricas de cada versão. Os valores de velocidade são medidos em 1024 px, e a página também reporta ganhos de 512 px em outro trecho.

- ForceEdit (referência, denso): 2.139 ms (1,00×), 100,0% de tokens ativos, 34,2 GiB de VRAM, A&P PSNR@10 de 32,21.
- Revelio oficial (pixel): 496 ms (4,31×), 2,3% de tokens ativos, 35,3 GiB, A&P PSNR@10 de 20,17.
- Revelio + PAB (sem treino): 484 ms (4,42×), 1,5% de tokens ativos, 35,3 GiB, A&P PSNR@10 de 32,90.
- ForceEdit + Revelio: 482 ms (4,44×), 1,5% de tokens ativos, 35,3 GiB, A&P PSNR@10 de 32,90 e LPIPS@10 de 0,0140.
- Sobre o ForceEdit + Revelio, a página diz que ele mantém o ganho de velocidade do Revelio e corrige o colapso de reencodificação em pixels do Revelio puro, com +12,73 dB de A&P PSNR e LPIPS 22 vezes menor.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Pixel ou latente: qual modo escolher

O pacote forceedit aceita dois modos de passagem entre turnos. O modo pixel é o padrão. Ele serve para APIs web sem estado, interfaces com uma pessoa no controle, fluxos entre ferramentas diferentes e os 11 modelos suportados. Seu benefício é aceitar edições externas ou máscaras entre um turno e outro, e manter o reset de cor CIE Lab de forma confiável em 100 a 1.000 turnos ou mais. O custo é uma leve perda de textura pela VAE em uma passagem; a página cita 41,8 dB de PSNR de preservação no modo pixel contra 59,9 dB no modo latente.

O modo latente, chamado ForceEdit*, serve para cadeias automáticas ou agênticas com um único modelo base em DiTs latentes, como FLUX.2-klein-4B e 9B, Fibo-2.0 e FLUX.1-Kontext. Nele, não há perda de VAE entre turnos. A página informa 59,94 dB de PSNR de preservação e LPIPS de 0,0000. Ele exige manter os latentes ativos em um único VAE e modelo. Os autores também avisam que, em cadeias longas, o DSF continua necessário para que o viés de cor do primeiro plano não se acumule.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Passo a passo: abrir e testar na página

![Três passos para abrir a página do ForceEdit e testar a edição no navegador.](figuras/08-passo-a-passo-abrir-e-testar-na-pagina.png)

_Três passos para abrir a página do ForceEdit e testar a edição no navegador._

1. Abra a página oficial do modelo em huggingface.co/ming0531/ForceEdit. Resultado esperado: você vê a descrição do modelo e a lista de arquivos disponíveis para download.
2. Veja a lista de arquivos e encontre as subpastas por modelo base, como flux2_klein_4b, flux2_klein_9b e fibo_20_edit_turbo. Resultado esperado: você identifica qual subpasta corresponde ao modelo que pretende usar.
3. Para testar sem instalar nada, abra o Space ao vivo com ZeroGPU linkado na própria página. Resultado esperado: a interface carrega e você consegue enviar uma imagem e rodar a edição ali mesmo.
4. Envie uma foto sua e faça uma primeira edição simples, como trocar um objeto. Resultado esperado: você obtém uma imagem nova derivada da sua, mantendo o enquadramento da original.
5. Repita a edição sobre o resultado, em sequência, e compare com a imagem original a cada etapa. Resultado esperado: se a cor e a geometria se mantêm, o modelo cumpre o que se propõe no seu caso.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Exemplo: três edições seguidas

Imagine que você tem a foto de capa de um vídeo e quer testar três variações dela, uma depois da outra. Na primeira, adiciona um guarda-sol vermelho encostado no banco de madeira. Na segunda, você pede que a imagem fique como está, para checar se a cena se manteve. Na terceira, remove a xícara de café da mesa.

Esse é o tipo de cadeia que o pacote forceedit suporta. Cada frase vira um turno, e o modelo usa o resultado anterior como base. O modo pixel, que é o padrão, permite exportar a imagem entre os turnos e conferir cada etapa. Você avalia o resultado olhando se o guarda-sol aparece com a forma certa, se o banco e o assoalho não mudaram e se a xícara sumiu sem deixar sinal no fundo.

```
from PIL import Image
from forceedit import ForceEditRevelioSession, PABConfig

# 1) Fuses ming0531/ForceEdit (flux2_klein_9b) into FLUX.2-klein-9B
# 2) Attaches official chih-hao-lin/revelio-klein-9b on top
# 3) Replaces Revelio's noisy untouched-token copy source with PAB's clean progressive anchor
session = ForceEditRevelioSession.from_pretrained(
    source_pil=Image.open("source.png").convert("RGB"),
    forceedit_lora="ming0531/ForceEdit",
    forceedit_subfolder="flux2_klein_9b",
    revelio_weights="chih-hao-lin/revelio-klein-9b",
    pab_config=PABConfig(lambda_anchor=0.90, passing="pixel"),  # or passing="latent"
)
frames = session.run_chain([
    "Add a red umbrella leaning against the wooden bench.",
    "Keep the image as is.",
    "Remove the coffee cup from the table.",
])
```

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Instalar no ComfyUI

Quem usa o ComfyUI pode instalar o ForceEdit como nós nativos. A página informa que há nós do Multi-Turn Sampler e nós de PAB por turno, além de LoRAs no formato do ComfyUI para 10 dos 11 modelos base. Essa versão para ComfyUI é mantida por terceiros, nos repositórios drphero/ComfyUI-ForceEdit e theunlikely/ForceEdit-ComfyUI.

1. Instale pelo terminal com o comando abaixo. Resultado esperado: o ComfyUI passa a listar os nós do ForceEdit após reiniciar.
2. Alternativa: instale pelo ComfyUI-Manager, procurando por ForceEdit. Resultado esperado: o mesmo pacote de nós aparece instalado.

```
comfy node install comfyui-forceedit
```

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Cuidados: o que conferir antes de confiar

Os números desta apostila são medições feitas pelos autores na própria página, em configurações específicas. Não há aqui um teste independente. Antes de usar o resultado em trabalho publicado, faça a sua comparação com a sua imagem e os seus critérios.

Cada número vale só para o modelo base e a configuração em que foi medido. O resultado de 1.000 edições é do FLUX.2-klein-9B com reencodificação em 768×768. Os números de 200 turnos são de 512×512. A aceleração com Revelio é de 4 passos no FLUX.2-klein-9B. Não transfira esses ganhos para outro modelo sem medir.

Os requisitos de memória mudam muito entre os modelos. Na tabela da página, a memória de GPU vai de 15,8 GiB no FLUX.2-klein-4B até 55,4 GiB no Qwen-Image-Edit-2511, e a latência por turno vai de 529 ms até 55.605 ms no GLM-Image. Antes de rodar localmente, confira se a sua GPU tem essa memória.

O pesos do Revelio de terceiros não são redistribuídos pela página. Eles são baixados diretamente do repositório oficial chih-hao-lin/revelio-klein-9b. Confira a origem antes de usar.

- Confirme sempre o modelo base e a subpasta antes de baixar. O LoRA é específico para cada base.
- Confira o modo de passagem. No modo pixel há uma pequena perda de textura; no modo latente, a cadeia precisa ficar em um único modelo.
- Compare o resultado final com a imagem original, sobretudo cor, geometria e bordas, em vez de confiar só na primeira etapa.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Glossário

- Imagem para imagem: modelo que recebe uma imagem e devolve uma versão nova dela, em vez de criar uma imagem do nada a partir de texto.
- Hugging Face: plataforma que hospeda modelos de IA, com páginas, arquivos e espaços para rodar modelos no navegador.
- LoRA: conjunto pequeno de pesos que se acopla a um modelo grande para mudar o comportamento dele, sem treinar o modelo inteiro.
- Rank 16: tamanho do LoRA. Um rank maior tem mais capacidade e mais pesos.
- DiT: arquitetura de transformador usada para gerar imagens, com componentes como o MMDiT.
- Turno: uma edição dentro de uma cadeia. Em 1.000 turnos, a imagem passa por 1.000 edições seguidas.
- LPIPS: métrica que mede a diferença perceptual entre duas imagens. Quanto menor, mais parecidas.
- CLIP-I: métrica que mede a semelhança de sentido entre duas imagens. Quanto maior, melhor.
- DINO: métrica que mede a semelhança estrutural entre imagens. Quanto menor, melhor nesta página.
- PSNR: medida de fidelidade de pixel. Quanto maior, mais fiel ao original em pixels.
- Reencodificação em pixels: salvar a imagem como pixels a cada etapa, como acontece ao exportar e reimportar um arquivo.
- VRAM: memória da placa de vídeo usada para rodar o modelo.
- Revelio: método de execução com poucos tokens ativos, que acelera cada passo de difusão.
- ComfyUI: interface visual para montar fluxos de geração de imagem com nós.

## Para onde ir depois

- Abra a página oficial e teste uma edição simples com uma foto sua, em huggingface.co/ming0531/ForceEdit.
- Faça uma cadeia de três a cinco edições seguidas e compare a imagem final com a original.
- Escolha a subpasta do modelo base que você tem em mãos e confira a memória de GPU da tabela antes de rodar localmente.
- Se usa o ComfyUI, instale os nós e teste o modo pixel antes de tentar o modo latente.
- Repita o teste com a sua própria imagem e anote, para cada etapa, o que mudou na cor e na geometria.

Fonte: <https://huggingface.co/ming0531/ForceEdit>

## Além do vídeo

- Modelo de vídeo ForceEdit-Video-3D-PAB com o LTX-2.5 22B EditAnything v2, com 73 quadros, aceleração de 1,78× a 1,83× no DiT, PSNR T100 de 8,40 para 27,63 dB e Flicker de 31,71 para 2,39; a página diz que também transfere sem treino para o Wan2.2-5B.
- Variante ForceEdit-FLUX1-Kontext-dev com o revelio-kontext-dev, usando 28 passos e a sessão ForceEditRevelioKontextSession.
- Lista das 11 variantes e famílias de arquitetura: Latent MMDiT, Dual-Encoder DiT, VAE-Free MoT e Hybrid AR + DiT, com a tabela de 200 turnos para cada modelo base.
