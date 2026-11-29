# AutoClip: 10 cortes de uma entrevista de 1h43 em 7 minutos e meio

_2026-11-29 · reportagem_

Esta apostila explica o AutoClip, projeto de código aberto que transforma um podcast, uma entrevista ou uma live em cortes verticais prontos para postar. Você vai entender o que a ferramenta faz em cada etapa, como ela escolhe os trechos e como cuida do enquadramento de quem fala, da legenda e da capa. Também vai ver os números divulgados pelo projeto e o que eles significam de fato. Ao final, você saberá começar a testar a ferramenta e o que conferir antes de confiar nos resultados.

## O fato

O AutoClip é um projeto de código aberto publicado no GitHub, em github.com/zhouxiaoka/autoclip. Ele se apresenta como alternativa de código aberto ao OpusClip e serve para transformar vídeos longos em cortes curtos. Você cola o link de um podcast, de uma entrevista ou de uma live, e a ferramenta procura sozinha os melhores momentos e os separa como cortes.

Segundo o site oficial do projeto, uma entrevista de 1 hora e 43 minutos, com legendas já existentes, rendeu 10 cortes em cerca de 7 minutos e meio. Essa é uma demonstração feita pelo próprio projeto. O processamento roda no seu computador, sem fila de espera e sem assinatura.

Fonte: <https://github.com/zhouxiaoka/autoclip>

## Por que isso importa

Cada rede social pede o seu próprio formato. Reels, TikTok e Shorts exigem vídeo vertical, legenda e capa em cada publicação. Para quem parte de uma entrevista longa, isso significa procurar trechos bons, enquadrar quem fala, legendar e montar a capa, muitas vezes para cada rede separadamente.

O conceito por trás da ferramenta é a edição assistida: a máquina faz o trabalho repetitivo de encontrar e preparar os trechos, e a pessoa decide o que publicar. Isso tira da pessoa a escolha inicial do trecho, que antes era só dela, e a transfere para a ferramenta, que a revisão humana ainda confere.

Fonte: <https://github.com/zhouxiaoka/autoclip>

## A entrada e a escolha dos trechos

![A entrada é o link; a ferramenta procura os momentos e você revisa os cortes.](figuras/03-a-entrada-e-a-escolha-dos-trechos.png)

_A entrada é o link; a ferramenta procura os momentos e você revisa os cortes._

A entrada é um passo só: o link do vídeo. O AutoClip aceita podcasts, entrevistas e lives, além de vídeos e transmissões em geral, segundo a descrição do projeto. A partir daí, ele identifica os momentos mais fortes e os separa como cortes independentes, sem que você precise marcar início e fim de cada trecho.

Exemplo: você tem uma entrevista de uma hora e quarenta minutos e quer três ou quatro trechos para o Reels da semana. Em vez de assistir ao vídeo inteiro e anotar os tempos, você cola o link e revisa os cortes que a ferramenta devolveu, descartando os que não funcionam.

Fonte: <https://zhouxiaoka.github.io/autoclip_intro/>

## O acabamento: enquadramento, legenda e capa

Enquadramento é o ajuste da imagem para que o assunto principal continue visível depois da conversão para vertical. Nos cortes do AutoClip, a ferramenta detecta quem está falando e mantém essa pessoa enquadrada no vídeo vertical. Em uma entrevista com duas pessoas, isso evita que o corte mostre só uma parte do quadro ou fique com o falante fora da tela.

Além do enquadramento, cada corte sai com legenda automática, que é o texto da fala gerado a partir do áudio, e com uma capa. O repositório também cita a geração de texto de publicação, que é a legenda ou o título que acompanha o vídeo na rede. Esses itens chegam prontos, mas a revisão continua sendo sua.

Fonte: <https://github.com/zhouxiaoka/autoclip>

## Os números

Os números abaixo vêm da demonstração do próprio projeto e da descrição do repositório. Cada um tem um significado e um limite, e eles não servem para comparar a ferramenta com outras de forma independente.

- 1h43: duração da entrevista usada na demonstração. Vale como tamanho da entrada, e não diz nada sobre o tempo de processamento de outros vídeos com outro tamanho ou outra qualidade de áudio.
- 10 cortes: quantidade de trechos que a ferramenta devolveu para essa entrevista. Quantidade não é qualidade: é preciso avaliar cada corte para saber se ele se sustenta sozinho.
- 7 minutos e meio: tempo informado para gerar os 10 cortes. Essa é a unidade de tempo do processamento na demonstração, no computador em que ela foi feita, e não uma garantia para qualquer máquina.
- Cerca de 7%: proporção entre 7 minutos e meio e a duração de 1h43 do vídeo original. Mostra a ordem de grandeza do ganho de tempo na demonstração, e não um índice de desempenho.
- Mais de 17 mil estrelas no GitHub: sinal de interesse das pessoas pelo projeto. Estrelas medem popularidade, e não a qualidade dos cortes gerados.
- Zero assinaturas: o projeto descreve que não há mensalidade para usar a ferramenta. Não diz nada sobre custos de terceiros que você escolha usar junto.

Fonte: <https://zhouxiaoka.github.io/autoclip_intro/>

## Roda no seu computador

O AutoClip é descrito como local-first, expressão que significa que o trabalho principal acontece na sua máquina e não em um servidor de terceiros. Na prática, o corte e a renderização do vídeo rodam no seu computador, sem fila de espera para enviar o arquivo e sem mensalidade.

A consequência para você é que o custo passa a ser o tempo e a capacidade da sua máquina. Um computador mais fraco vai demorar mais para processar a mesma entrada. Antes de planejar uma produção grande, teste com um vídeo curto para medir quanto tempo leva no seu equipamento.

Fonte: <https://github.com/zhouxiaoka/autoclip>

## Ferramenta de desktop e servidor MCP

O projeto aparece como ferramenta de desktop para podcasts, entrevistas e cursos. Ele também é publicado como servidor MCP. MCP é um protocolo que permite que programas de IA usem ferramentas externas de forma padronizada. Em outras palavras, um assistente de IA pode acionar o AutoClip como uma ferramenta, em vez de você operar a interface manualmente.

Para quem só quer cortar vídeos, o uso como aplicativo basta. A função de servidor MCP importa para quem monta fluxos automatizados com agentes de IA e quer que um agente acione a edição.

Fonte: <https://github.com/zhouxiaoka/autoclip>

## O que muda para você

![Antes: garimpar trechos e montar cada corte. Depois: revisar os cortes gerados e decidir.](figuras/08-o-que-muda-para-voce.png)

_Antes: garimpar trechos e montar cada corte. Depois: revisar os cortes gerados e decidir._

Quem publica em Reels, TikTok e Shorts ganha tempo ao trocar o garimpo de trechos por revisão. O trabalho de montar cada corte, enquadrar, legendar e fazer a capa deixa de ser o gargalo, e o tempo livre pode ir para decidir o que realmente vai ao ar.

Exemplo: uma pessoa publica um corte por dia e leva boa parte da semana só para preparar os vídeos de uma entrevista longa. Com a ferramenta, ela cola o link, revisa os cortes gerados e escolhe os que melhor representam a conversa. A decisão editorial continua dela, e a ferramenta cuida do trabalho repetitivo.

Fonte: <https://zhouxiaoka.github.io/autoclip_intro/>

## O que fazer hoje

1. Abra o repositório oficial em github.com/zhouxiaoka/autoclip. Resultado esperado: você vê a descrição do projeto, a licença MIT e a página de downloads.
2. Abra o site oficial em zhouxiaoka.github.io/autoclip_intro. Resultado esperado: você vê a demonstração de 10 cortes e a página de casos de exemplo.
3. Baixe o aplicativo de desktop pela página de releases do repositório. Resultado esperado: o programa instalado no seu computador.
4. Escolha um podcast, uma entrevista ou uma live que você já conhece e cole o link na ferramenta. Resultado esperado: a ferramenta procura os melhores momentos e separa cada um como um corte.
5. Revise cada corte antes de publicar, conferindo enquadramento, legenda e capa. Resultado esperado: você decide quais cortes vão ao ar.

Fonte: <https://github.com/zhouxiaoka/autoclip>

## O que conferir

- A demonstração de 10 cortes em 7 minutos e meio foi feita pelo próprio projeto. Não é um teste independente, então teste com um vídeo seu antes de tirar conclusões sobre tempo e qualidade.
- A qualidade dos cortes depende do conteúdo. Antes de publicar, assista a cada trecho e confirme que ele faz sentido sem o resto da conversa.
- O enquadramento de quem fala e a legenda automática podem errar. Confira nomes, termos técnicos e falas com sobreposição de vozes.
- O processamento acontece no seu computador. Verifique se a sua máquina tem capacidade para o tamanho do vídeo que você quer processar.
- A descrição de alternativa ao OpusClip é do próprio projeto. Compare as funções que você precisa antes de decidir o que usar.

Fonte: <https://github.com/zhouxiaoka/autoclip>

## Glossário

- Código aberto: software cujo código-fonte é publicado para que outras pessoas possam ler, usar e modificar.
- Local-first: abordagem em que o trabalho principal roda no seu próprio equipamento, e não em um servidor remoto.
- Formato vertical: proporção de tela em pé, usada por Reels, TikTok e Shorts.
- Enquadramento: ajuste da imagem para manter o assunto principal visível depois da conversão de formato.
- Legenda automática: texto da fala gerado a partir do áudio do vídeo.
- Servidor MCP: programa que expõe ferramentas para assistentes de IA usarem por meio do protocolo MCP.
- Protocolo MCP: padrão que permite a programas de IA acionarem ferramentas externas de forma padronizada.
- Alternativa ao OpusClip: ferramenta que, segundo o projeto, faz tarefas parecidas com as do OpusClip, outro serviço de cortes com IA.

## Para onde ir depois

- Leia a descrição completa do repositório oficial em github.com/zhouxiaoka/autoclip para entender as funções e as plataformas citadas.
- Compare um corte gerado pela ferramenta com o trecho que você escolheria à mão, e anote o que muda.
- Teste a ferramenta com um vídeo curto antes de usar em uma produção grande, e meça o tempo no seu computador.
- Pratique a revisão de cada corte: enquadramento, legenda, capa e se o trecho se sustenta sozinho.

Fonte: <https://github.com/zhouxiaoka/autoclip>

## Além do vídeo

- Sessão de replays de lives com seis fontes, incluindo OBS Studio, Twitch, YouTube, Kick, Discord e gravações locais, descrita na versão 1.6 do projeto.
- Galeria com 34 modelos de template visual, sendo 5 integrados e 29 atualizáveis, citada no repositório.
- Interface e documentação em 20 idiomas, com suporte a árabe em layout da direita para a esquerda.
- Uso de modelos locais como Ollama e LM Studio, junto com Whisper ou SenseVoice, para funcionar sem internet, segundo o repositório.
- Adaptação para Douyin, Xiaohongshu e Bilibili, além das redes citadas no vídeo, conforme a descrição do projeto.
- Patrocinadores e parceiros listados na página do repositório, sem relação com o funcionamento da ferramenta.
