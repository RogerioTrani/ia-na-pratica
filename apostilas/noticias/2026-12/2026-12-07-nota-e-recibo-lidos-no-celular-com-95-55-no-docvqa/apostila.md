# Nota e recibo lidos no celular, com 95,55% no DocVQA

_2026-12-07 · noticia_

Este material apresenta o VisionPsy2, uma família de modelos de visão e linguagem da Tether AI Research feita para rodar no próprio aparelho, sem enviar a imagem para a nuvem. Você vai entender o que são os modelos de 850M e 490M de parâmetros, o que os testes da empresa mostram em documentos, gráficos e velocidade em celular, e por que isso importa para dados sensíveis. Ao fim, você sabe clonar o repositório oficial, rodar a inferência com Transformers e conferir os limites antes de confiar no resultado.

## O fato

Em 3 de dezembro de 2026, a Tether AI Research anunciou o VisionPsy2, uma família de modelos de visão e linguagem feitos para dispositivos de borda, como celulares e notebooks. Um modelo de visão e linguagem (VLM) recebe uma ou mais imagens junto com um texto e responde em texto. A família tem dois modelos: o VisionPsy2-850M, versão de maior qualidade, com cerca de 850 milhões de parâmetros, e o VisionPsy2-490M, versão ultracompacta, com cerca de 490 milhões.

Segundo a empresa, o modelo processa a imagem no próprio aparelho, sem enviar nenhuma imagem para a nuvem. Os pesos, que são os números internos aprendidos pela rede, estão abertos sob a licença Apache 2.0, liberados para pesquisa e educação. O anúncio foi publicado no blog da QVAC, no Hugging Face.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Por que isso importa

![Na nuvem, a foto sai do celular, é processada num servidor e a resposta volta.](figuras/02-por-que-isso-importa.png)

_Na nuvem, a foto sai do celular, é processada num servidor e a resposta volta._

Hoje, a maior parte dos modelos de visão roda em servidores. A foto sai do celular, chega a uma máquina remota, é processada e a resposta volta. Quando o modelo roda no próprio aparelho, o processamento acontece no chip local. Isso muda três coisas. A privacidade melhora, porque a imagem não sai do aparelho. O tempo de resposta deixa de depender da conexão. E o consumo de bateria e de memória passa a ser o limite, não a fila de um servidor.

Essa mudança pesa em dados sensíveis. A empresa cita câmeras, capturas de tela, documentos e identidades como exemplos de informação que deveria ficar onde ela é gerada. Notas fiscais, recibos e documentos entram nessa lista. Por isso, um modelo capaz de ler esse tipo de imagem sem enviá-la a um servidor é o ponto central do anúncio.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## O problema: modelo grande esquenta o aparelho

Um parâmetro é um número interno da rede. Em geral, quanto mais parâmetros, mais memória e mais cálculo o modelo exige. Segundo a empresa, modelos de 2 a 4 bilhões de parâmetros superaquecem os chips de celulares, drenam a bateria e demoram vários segundos para responder. Modelos pequenos, por outro lado, erram tarefas simples. Até aqui, quem queria ler imagens no aparelho tinha de escolher entre qualidade ruim e desempenho ruim.

A proposta do VisionPsy2 é um modelo menor que mantenha a qualidade e consiga ler imagem sem travar o aparelho. O ponto não é só ter um modelo pequeno, e sim um modelo pequeno que acerte nas tarefas de leitura e que responda rápido o bastante para ser usado no dia a dia.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Visão local: a imagem não sai do aparelho

A ideia central é simples: a visão fica onde a imagem está. Se a foto foi tirada no celular, a leitura acontece no celular. A empresa resume o princípio como a inteligência visual deve viver onde estão as imagens, no dispositivo do próprio usuário.

Na prática, o modelo pode rodar em diferentes ambientes. Segundo a empresa, ele roda sem ajustes no Transformers e no vLLM, que atendem servidores, e no llama.cpp e no QVAC SDK, que rodam no aparelho. As versões GGUF são as usadas para execução local. Quem quer um app que leia documentos sem enviar nada para fora precisa do caminho GGUF com llama.cpp ou QVAC SDK.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Leitura de documento: DocVQA e OCR

![DocVQA: 850M 95,55%; Qwen3.5-2B 95,83%; InternVL3.5-2B 91,94%.](figuras/05-leitura-de-documento-docvqa-e-ocr.png)

_DocVQA: 850M 95,55%; Qwen3.5-2B 95,83%; InternVL3.5-2B 91,94%._

O DocVQA é uma prova de perguntas e respostas sobre imagens de documentos. O modelo recebe o documento e uma pergunta, e a resposta é conferida. O VisionPsy2-850M acertou 95,55% nessa prova, nos testes da empresa. Segundo ela, o resultado fica muito perto do Qwen3.5-2B, que marcou 95,83%, e supera o InternVL3.5-2B, com 91,94%. O detalhe que pesa é o tamanho: o 850M tem menos da metade dos parâmetros do modelo de 2B.

Além do DocVQA, a empresa reporta resultados em outros testes de leitura. No OCRBench, que avalia reconhecimento de texto em imagem, o 850M marcou 87,50%. No OmniDocBench, um teste de extração de layout e tabelas em página inteira, marcou 70,80%, acima dos 66,20% do Qwen3.5-2B segundo a empresa. Na prática, isso sugere que o modelo consegue ler texto em documentos reais, mas o desempenho em páginas complexas é um número para comparar com cuidado, não uma garantia.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Leitura de gráfico: ChartQA e o que ele mede

O ChartQA é um teste de perguntas sobre gráficos. Para responder, o modelo precisa localizar barras, linhas ou rótulos e ler os valores escritos. O VisionPsy2-850M marcou 81,20% nesse teste, segundo a empresa, acima do Qwen3.5-2B, com 79,84%, e de modelos maiores citados no anúncio.

O limite é que o teste mede a leitura do que está escrito e desenhado no gráfico. Ele não mede se a conclusão tirada do gráfico é correta, nem se a análise de negócio está certa. Para conferir um valor de relatório ou de nota, a leitura automática ajuda. Para decidir com base no gráfico, o resultado ainda precisa ser checado por uma pessoa.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Velocidade e memória no celular

Nos testes da empresa, o VisionPsy2-850M respondeu em menos de 4 segundos e usou 1,2 GB de memória em um Galaxy S26+. A medição usou llama.cpp com a versão GGUF quantizada em Q4_0 e uma única imagem de 512x512. O tempo de resposta conta o tempo até o primeiro token, que é o primeiro pedaço da resposta, mais o tempo para gerar 128 tokens. Com a tabela da empresa, o primeiro token sai em 2,08 segundos e a geração roda a 74,9 tokens por segundo, o que soma cerca de 3,8 segundos.

Segundo a empresa, outros modelos de precisão comparável são de 1,8 a 3,9 vezes mais lentos e precisam de 1,5 a 3,9 vezes mais memória. A comparação vale para os modelos citados no teste de precisão média acima de 66, que são o Qwen3.5-2B, o LFM3-VL-2B, o LFM2.5-VL-3B e o MiniCPM-V-4.7-1B.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Escolher entre 850M e 490M

![Média dos 26 benchmarks: 850M 69,30; Qwen3.5-2B 69,25; 490M 60,98; Qwen3.5-0.8B 59,70.](figuras/08-escolher-entre-850m-e-490m.png)

_Média dos 26 benchmarks: 850M 69,30; Qwen3.5-2B 69,25; 490M 60,98; Qwen3.5-0.8B 59,70._

O 850M é a escolha de qualidade. Ele tem a maior média nos 26 benchmarks da empresa, com 69,30, praticamente igual à média do Qwen3.5-2B, que é de 69,25, mas com menos da metade dos parâmetros, segundo o anúncio. O 490M é a escolha de tamanho. Ele mantém cerca de 88% do desempenho do 850M, responde 23% mais rápido, em 2,9 segundos, e usa 36% menos memória, 0,8 GB, nos testes da empresa.

O 490M também foi comparado ao modelo de base dele, o Qwen3.5-0.8B. Segundo a empresa, o 490M ficou com 60,98 contra 59,70 do base, mesmo tendo cerca de metade dos parâmetros, porque foi podado em camadas, em largura das redes internas e em vocabulário. Para escolher, pense no aparelho: se a memória é o limite, o 490M é o caminho. Se a qualidade pesa mais, o 850M.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Peso aberto e onde roda

Os pesos dos dois modelos estão sob a licença Apache 2.0, com pesos abertos em formato safetensors e GGUF, liberados para pesquisa e educação. Peso aberto significa que você pode baixar os arquivos do modelo e rodá-los sem pedir autorização à empresa, dentro da licença. Esse uso declarado é de pesquisa e estudo, então vale ler a licença antes de qualquer uso diferente.

Os arquivos GGUF são feitos para rodar com llama.cpp, um programa que executa modelos no computador e no celular, e com o QVAC SDK, que leva o modelo para aplicativos no aparelho. Cada repositório GGUF traz o modelo de linguagem em várias quantizações. Quantizar significa guardar os pesos com menos bits, o que ocupa menos memória e pode custar um pouco de precisão. Segundo a empresa, a versão q4_k_m-imat é a recomendada e a padrão nos scripts; também há q5_k_m-imat, q8_0 e bf16. Todas acompanham um projetor de visão Q8_0, que é a parte do modelo que transforma a imagem em dados para a rede.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Os números

- DocVQA, 95,55 (850M): acerto em perguntas sobre documentos, em porcentagem. Mede leitura de documento, não compreensão de texto longo.
- ChartQA, 81,20 (850M): acerto em perguntas sobre gráficos. Mede leitura do que está escrito e desenhado no gráfico.
- OCRBench, 87,50 (850M), e OCRBench v2, 49,43 (850M): avaliam reconhecimento de texto em imagens. São pontuações de 0 a 100 e não se somam entre si.
- OmniDocBench, 70,80 (850M): extração de layout e tabelas em página inteira. Quanto maior, melhor a extração.
- Média dos 26 benchmarks: 69,30 (850M), 60,98 (490M) e 59,70 (Qwen3.5-0.8B). É uma média simples de todos os testes, por isso esconde diferenças por área.
- MM-IFEval, 58,35 (850M): quanto o modelo segue instruções de formato, como responder só em JSON ou em duas frases. Quanto maior, mais fiel ao formato pedido.
- POPE (F1), 88,07 (850M): quanto o modelo evita inventar objetos que não estão na imagem. Quanto maior, menos alucinação.
- Tempo de resposta no Galaxy S26+, 850M: menos de 4 segundos, com 1,2 GB de memória, em llama.cpp com Q4_0 e imagem de 512x512.
- Tempo de resposta no Galaxy S26+, 490M: 2,9 segundos e 0,8 GB de memória, segundo a empresa.
- Tempo até o primeiro token no Galaxy S26+: 2,08 segundos no 850M e 1,86 segundo no 490M.
- Velocidade de geração no Galaxy S26+: 74,9 tokens por segundo no 850M e 120,5 no 490M. É a velocidade depois que a resposta começa a aparecer.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## O que muda para você

Exemplo: imagine um app de controle de despesas que quer ler o valor total de um recibo. Com um modelo que roda no aparelho, a foto do recibo fica no celular e a pergunta sobre o total é respondida ali, sem upload. Para o usuário, o ganho é privacidade e resposta sem depender da rede. Para quem desenvolve, o ganho é não pagar por chamadas a um serviço em nuvem para cada recibo.

Essa é a leitura prática que a empresa aponta: extrair totais e campos de recibos e notas, ler placas e rótulos e responder perguntas sobre um gráfico ou uma página escaneada. O mesmo modelo também descreve cenas e compara várias imagens em um mesmo pedido. Antes de confiar em um valor lido, confira o resultado contra o documento original, principalmente quando o valor afeta dinheiro.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## O que fazer hoje

1. no terminal, clone o repositório oficial e entre na pasta. Resultado esperado: a pasta qvac-visionpsy2 aparece com os arquivos do projeto.
2. entre na pasta hf-inference e instale as dependências. Requisitos: Python 3.10 ou superior, transformers 5.9 ou superior, PyTorch 2.4 ou superior e torchvision, que o requirements.txt instala. Resultado esperado: a instalação termina sem erro.
3. rode o script com o modelo padrão, o 850M, e a imagem de demonstração. Resultado esperado: o terminal mostra a resposta do modelo em texto.
4. rode o modelo de 490M com uma imagem sua e uma pergunta sua. O comando usa my.jpg como exemplo, então troque pelo nome do seu arquivo. Resultado esperado: a resposta sai do modelo menor e você pode comparar com a do 850M.

```
git clone https://github.com/tether-ai-research/qvac-visionpsy2.git
cd qvac-visionpsy2
cd hf-inference
pip install -r requirements.txt
python usage_inference.py                       # VisionPsy2-850M
python usage_inference.py --model 490M --image my.jpg --prompt "What does the sign say?"
```

Fonte: <https://github.com/tether-ai-research/qvac-visionpsy2>

## Uso direto com a API do Transformers

Se você prefere escrever o próprio código, a API padrão do Transformers carrega o processador e o modelo. O trecho abaixo carrega o 850M. Para usar o 490M, troque o model_id para qvac/VisionPsy2-490M. Rode o código a partir da pasta hf-inference, porque o caminho da imagem é relativo a ela.

A mensagem envia a imagem e um texto no mesmo pedido. O parâmetro max_new_tokens=256 limita o tamanho da resposta. Com do_sample=False, o modelo responde de forma determinística, ou seja, a mesma pergunta com a mesma imagem tende a gerar a mesma resposta. Resultado esperado: o último print mostra a descrição da imagem em texto.

```
import torch
from transformers import AutoModelForImageTextToText, AutoProcessor

model_id = "qvac/VisionPsy2-850M"  # or qvac/VisionPsy2-490M
processor = AutoProcessor.from_pretrained(model_id)
model = AutoModelForImageTextToText.from_pretrained(model_id, dtype=torch.bfloat16, device_map="auto")

messages = [{"role": "user", "content": [
    {"type": "image", "url": "../assets/demo.jpg"},
    {"type": "text", "text": "Describe this image."},
]}]
inputs = processor.apply_chat_template(
    messages, add_generation_prompt=True, tokenize=True, return_dict=True,
    return_tensors="pt", enable_thinking=False,
).to(model.device)

out = model.generate(**inputs, max_new_tokens=256, do_sample=False)
print(processor.decode(out[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

Fonte: <https://github.com/tether-ai-research/qvac-visionpsy2>

## O que conferir

- Os números são da empresa, medidos no seu próprio ambiente de avaliação. Nos testes de OCR e de documento, a pontuação usa um juiz de IA, o Qwen3.6-27B, e não comparação exata de texto. Trate os resultados como indicação, não como garantia.
- As comparações valem para os modelos e as condições citados em cada teste. Por exemplo, a comparação de velocidade vale para o Galaxy S26+, com llama.cpp, quantização Q4_0 e imagem de 512x512. Outro aparelho, outra quantização ou outra imagem mudam o tempo.
- A leitura de texto e de gráfico não substitui a conferência humana. Confira valores de nota, recibo ou relatório contra o documento original antes de usar em dinheiro, contabilidade ou decisão.
- Segundo a empresa, o modelo não é indicado para diagnóstico médico autônomo nem para automação jurídica de alto risco sem verificação humana.
- Requisitos para o caminho do Transformers: Python 3.10 ou superior, transformers 5.9 ou superior, PyTorch 2.4 ou superior e torchvision. Sem eles, o script não roda.
- O uso declarado dos pesos é pesquisa e educação, sob a licença Apache 2.0. Leia a licença antes de usar os modelos de outra forma.
- Teste com as suas imagens antes de confiar. O que a empresa afirma e o que você observa podem ser diferentes, principalmente em documentos ruins, com baixa luz ou texto torto.

Fonte: <https://huggingface.co/blog/qvac/visionpsy2-blog>

## Glossário

- VLM (modelo de visão e linguagem): modelo que recebe imagem e texto e responde em texto.
- Parâmetro: número interno que a rede aprende. Mais parâmetros costumam pedir mais memória e mais cálculo.
- Dispositivo de borda (edge): aparelho que roda o modelo perto de quem usa, como celular ou notebook.
- On-device: roda no próprio aparelho, sem enviar os dados para um servidor.
- GGUF: formato de arquivo de modelo usado pelo llama.cpp e pelo QVAC SDK.
- Quantização: guardar os pesos com menos bits, para ocupar menos memória, com possível perda de precisão.
- llama.cpp: programa que executa modelos GGUF no computador e no celular.
- QVAC SDK: kit da QVAC para rodar modelos GGUF em aplicativos no aparelho.
- Safetensors: formato de arquivo de pesos usado no Hugging Face Hub.
- DocVQA: teste de perguntas e respostas sobre imagens de documentos.
- ChartQA: teste de perguntas e respostas sobre gráficos.
- OCR: reconhecimento de texto em imagem.
- Tempo até o primeiro token: quanto demora para a resposta começar.
- Tokens por segundo: velocidade com que a resposta é gerada depois que começa.
- Apache 2.0: licença de software que permite uso, estudo e modificação dentro dos termos dela.

## Para onde ir depois

- Leia o artigo de lançamento do VisionPsy2 para ver a metodologia e a tabela completa: https://huggingface.co/blog/qvac/visionpsy2-blog
- Clone e explore o repositório oficial, com scripts para Transformers, vLLM, llama.cpp e QVAC SDK: https://github.com/tether-ai-research/qvac-visionpsy2
- Veja os cartões dos modelos para os resultados por benchmark: https://huggingface.co/qvac/VisionPsy2-850M e https://huggingface.co/qvac/VisionPsy2-490M
- Para rodar no aparelho, use as versões GGUF: https://huggingface.co/qvac/VisionPsy2-850M-GGUF e https://huggingface.co/qvac/VisionPsy2-490M-GGUF
- Pratique: rode o 850M e o 490M com cinco imagens suas, como um recibo, um gráfico, uma placa, uma página escaneada e uma foto comum. Anote onde cada um acerta e onde erra.

## Além do vídeo

- Resultados de tempo até o primeiro token no iPhone 17: 0,22 segundo no 850M e 0,17 segundo no 490M.
- Comparação de memória e velocidade com InternVL3.5-1B, Qwen3.5-2B e Gemma4-E2B-it na tabela de hardware do Galaxy S26+.
- Como o 490M foi feito: poda de camadas de 24 para 16, poda das redes internas (MLP) e troca de vocabulário, de 594 milhões para 490 milhões de parâmetros.
- Pós-treinamento do 850M e do 490M, com destilação, aprendizado por reforço (GRPO), otimização por preferência (DPO) e fusão de modelos.
- Resultado no AlignEval, teste interno de alinhamento com 3.262 itens: 67,7 no 850M, contra 43,0 do Qwen3.5-0.8B.
- Desempenho em múltiplas imagens e em conversas com várias trocas: 490M com 9 pontos a mais e 850M com mais de 17 pontos que o VisionPsy-Nano-460M, segundo a empresa.
- Quantizações GGUF completas (q4_k_m-imat, q5_k_m-imat, q8_0 e bf16) e o projetor de visão Q8_0 (mmproj).
- Uso previsto declarado pela empresa: pesquisa e exploração educacional de sistemas de visão e linguagem na borda.
- Média do 490M e do 850M nas quatro áreas de avaliação: documentos e OCR, percepção visual, raciocínio e conhecimento, e seguimento de instruções.
