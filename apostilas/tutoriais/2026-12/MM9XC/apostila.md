# Troque a linha do tempo de edição por um parágrafo seu

_2026-12-27 · tutorial_

O Cinetic v3 é uma skill de motion design que coloca o seu agente de código para dirigir filmes de lançamento: você escreve um brief em texto e ele roteiriza, anima a arte, corta na música e confere o exporte. Nesta apostila você instala a skill, ou ativa o plugin no Claude Code e no Codex CLI —, prepara as bibliotecas de apoio, escreve o pedido com duração e formato fechados e roda os utilitários locais de prévia, ritmo, trilha e revisão. No fim, sabe transformar um parágrafo em um clipe de 20 segundos em 1080p60 e revisar o arquivo antes de entregar. Cada comando está pronto para copiar, com o que ele devolve e o que conferir quando algo não sai como esperado.

## O que você terá no fim

Ao terminar este material, você terá três coisas montadas: a skill Cinetic Studio disponível no seu agente de código (ou o plugin que a traz junto com o kit Remotion Cinetic 2), as bibliotecas de apoio dos utilitários locais instaladas no ambiente Python do projeto do filme, e um caminho claro para transformar um parágrafo de texto em vídeo.

Você também terá o método: Como escrever o brief com promessa, duração, público, formato, som e restrições; como pedir direção antes da animação; como travar o lettering para o texto não pular de altura entre planos; e como medir ritmo, comparar trilhas e revisar o arquivo exportado antes de qualquer entrega.

O ponto que muda o jogo é este: O filme sai junto com o código que o produz. Mexer na cor, na palavra ou no corte custa uma edição de texto, não uma sessão numa linha do tempo de edição. Mas mexer não é publicar de primeira: a revisão do arquivo final continua sendo sua, e o código não garante uma rodada única.

## O que é o Cinetic v3

Cinetic v3 é uma skill de motion design para agentes de código, publicada no repositório github.com/Leonxlnx/cinetic, apresentado como filmes de lançamento cinemáticos e motion design a partir de código, dirigidos pelo seu agente. A proposta é simples de enunciar: você dá ao agente um brief para um lançamento, uma demonstração de função, uma atualização de produto ou um explicador, e o Cinetic Studio ajuda a escrever o roteiro, animar a arte, cortar na música e conferir o exporte.

A vitrine do projeto é a prova do resultado: 60 segundos em 1080p60, feitos com o Studio. As legendas em inglês e os créditos acompanham o vídeo em arquivos separados, ao lado do MP4, eles não estão embutidos no arquivo em todo projeto.

Serve para quem lança produto, mostra uma função ou explica uma ideia sem abrir uma linha do tempo de edição. E o pacote vem com o código e com exemplos prontos para estudar por dentro: dá para abrir o projeto e ver como cada plano foi montado, em vez de só assistir ao resultado.

Fonte: <https://github.com/Leonxlnx/cinetic>

## Como funciona: o Studio dirige, o renderizador executa

Cinetic Studio não é um motor de renderização obrigatório. Ele dirige o processo, escreve o roteiro, anima a arte, corta na música e confere o exporte, e trabalha com o renderizador que você já usa. As instruções de direção funcionam com o renderizador que você já tem; o que o Studio entrega é o método escrito, com as etapas na ordem, e não um programa novo para aprender.

Os dois plugins, o do Codex CLI e o do Claude Code, incluem o Studio e o kit Remotion Cinetic 2. A orientação do repositório é direta: para filmes novos, peça ao agente que use o Cinetic Studio; projetos existentes podem continuar usando `cinetic`. Isso quer dizer que um acervo antigo não precisa ser reescrito cena por cena para você aproveitar o Studio nos próximos filmes.

Essa é uma decisão de arquitetura para combinar no primeiro pedido: filme novo, Studio; acervo antigo, o kit que já funciona. Combinada antes de a primeira cena ser desenhada, a escolha evita que o agente hesite no meio do caminho e evita que você refaça trabalho.

A skill também orienta salvar o vídeo e a fonte editável num projeto separado da pasta da skill. Antes de começar, confirme que o agente está apontado para essa pasta do filme: é ali que cada arquivo de saída vai cair.

Fonte: <https://github.com/Leonxlnx/cinetic/blob/main/docs/studio.md>

## As cinco decisões criativas que o Studio cobre

O repositório organiza o que o Studio entrega em torno de cinco decisões criativas. Ler essa lista antes de digitar qualquer comando ajuda você a pedir a coisa certa na hora certa, em vez de descobrir falta de ritmo ou de trilha depois de renderizado.

- O que deve se mexer primeiro: Direção de lançamento e um ensaio cronometrado do roteiro, para saber quando cada palavra entra antes de animar.
- O que fica parado através do corte: Lettering e movimento com linhas de base, contornos e espaçamento medidos.
- Como um plano vira outro: Oito efeitos de composição, cada um com exemplo executável, máscara e tempo.
- Qual trilha combina com a imagem: Uma sala de audição local para casar níveis, trocar faixas e conferir efeitos isolados.
- Onde o corte desacelera: Revisão de ritmo, reprodução lado a lado e checagem da exportação.

Fonte: <https://github.com/Leonxlnx/cinetic>

## Antes de começar

O trabalho pressupõe um ambiente já funcionando: agente de código instalado, terminal aberto no projeto e FFmpeg disponível no sistema. Como as instruções de direção funcionam com o renderizador que você já usa, não é preciso trocar de ferramenta para começar.

Os utilitários locais que vêm no pacote, os scripts de prévia, ritmo, audição e revisão, pedem Python na versão 3.10 ou mais nova e FFmpeg com libx264 e ffprobe. O conjunto completo depende também de cinco pacotes Python instalados no ambiente do projeto do filme, nunca no ambiente solto da máquina.

O trabalho começa com um brief; a renderização depende do motor, das dependências, dos materiais e das revisões exigidos pelo projeto. Ter o ambiente pronto é condição para os utilitários locais, não garantia de que o filme saia de primeira.

- Agente de código instalado e capaz de reconhecer skills ou plugins no projeto.
- Terminal aberto na pasta onde o filme vai ser produzido.
- FFmpeg disponível no sistema, com libx264 e ffprobe, que é o que os utilitários locais pedem.
- Python 3.10 ou mais novo no ambiente do projeto do filme.
- Uma pasta de projeto separada da pasta da skill, para receber o vídeo e a fonte editável.

Fonte: <https://github.com/Leonxlnx/cinetic/blob/main/docs/studio.md>

## Passo a passo

1. Escolha uma instalação: Rode a skill avulsa no terminal ou ative o plugin no agente onde o seu projeto mora. Resultado esperado: a pasta da skill, ou o plugin com Studio e kit Remotion Cinetic 2, disponível no agente.
2. Confirme que o agente reconhece a skill antes de escrever qualquer pedido. Resultado esperado: um pedido em linguagem natural encontra o método certo.
3. Diga no primeiro pedido quem dirige cada filme: Studio nos filmes novos, `cinetic` nos projetos existentes. Resultado esperado: o agente não hesita no meio do caminho.
4. Instale as bibliotecas de apoio dentro do ambiente Python do projeto do filme. Resultado esperado: os pacotes de apoio entram no ambiente e a prévia de efeitos passa a rodar.
5. Escreva o brief com promessa, duração, público, formato, som e restrições. Resultado esperado: o agente devolve o roteiro cronometrado e a primeira direção visual do filme.
6. Feche formato e duração no próprio brief, em vez de deixar implícito. Resultado esperado: o filme sai no quadro e no tempo que você pediu.
7. Peça direção de lançamento e ensaio cronometrado do roteiro antes de animar. Resultado esperado: você recebe a direção do lançamento e o roteiro com os tempos marcados.
8. Peça lettering com linhas de base, contornos e espaçamento medidos. Resultado esperado: o texto mantém altura, contorno e espaçamento iguais de um plano para outro.
9. Escolha um dos oito efeitos de composição descrevendo o comportamento da imagem. Resultado esperado: um plano se transforma em outro com máscara e tempo definidos.
10. Renderize a prévia muda e a folha de contatos a partir do checkout do projeto, com as dependências opcionais instaladas. Resultado esperado: uma imagem com todas as amostras e um clipe mudo na pasta de saída.
11. Rode o script de ritmo sobre o rough cut e reproduza as passagens marcadas. Resultado esperado: o relatório indica as janelas mais calmas e as mais movimentadas do corte.
12. Compare trilhas na sala de audição local e confira a licença de cada gravação. Resultado esperado: as trilhas são ouvidas sobre o mesmo corte e os efeitos ficam isolados para escolha.
13. Teste a paleta renderizando um frame único antes de deixar o clipe inteiro rodar. Resultado esperado: o frame mostra a nova cor sem gastar o render completo.
14. Estude o corte no mapa de edição: Ensaie o texto, inspecione a passagem quadro a quadro e teste o loop de quatro segundos. Resultado esperado: você entende a decisão de cada plano, não só o efeito.
15. Revise o arquivo exportado com o script de revisão antes de entregar. Resultado esperado: o relatório abre em página local, com o JSON e as imagens decodificadas para inspeção.

## Instalar a skill avulsa no seu agente

É o caminho mais curto e o que serve para qualquer agente de código. A skill é o pacote onde moram as instruções do método: sem ela, o agente até escreve um roteiro bonito, mas não sabe como materializar o filme.

Rode a linha abaixo no terminal e o instalador traz a pasta para o diretório de skills do seu agente. Prefere copiar? Dá para copiar a pasta `skills/cinetic-studio` direto para o diretório de skills do agente.

O download da versão 3 entrega a mesma pasta em dois formatos: um arquivo ZIP e um arquivo de extensão `.skill`. Escolha um só e não mexa no nome da pasta nem no conteúdo, com a estrutura alterada, o agente perde o caminho. Depois disso, confira que a pasta apareceu no diretório de skills: apareceu, e o pedido em linguagem natural já encontra o método certo.

```
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

Fonte: <https://github.com/Leonxlnx/cinetic>

## Ativar o plugin no Claude Code

Dentro do Claude Code, rode os dois comandos abaixo um de cada vez. O primeiro registra o repositório no marketplace; espere a confirmação do registro antes de rodar o segundo, que instala o pacote.

Quando termina, aparecem juntos o Studio e o kit Remotion Cinetic 2. Isso importa porque o agente para de adivinhar e passa a seguir um método escrito, com as etapas na ordem.

Se o segundo comando responder antes da confirmação do registro, rode de novo depois que o marketplace confirmar.

```
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

Fonte: <https://github.com/Leonxlnx/cinetic>

## Ativar o plugin no Codex CLI

Quem trabalha no terminal tem o mesmo caminho no Codex CLI: o marketplace vem primeiro e o add depois, sempre em sequência.

O pacote entregue inclui o Studio e o kit de motion, assim como no Claude Code. É uma alternativa, não uma segunda instalação obrigatória: escolha o agente onde o seu projeto mora, e não conte que instalar num agente leva embora os projetos do outro.

```
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

Fonte: <https://github.com/Leonxlnx/cinetic>

## Instalar as bibliotecas de apoio do filme

As bibliotecas não são condição para toda renderização: elas pertencem aos utilitários opcionais que vêm no pacote. Sem elas você fica com a direção e o renderizador que já tem; com o conjunto completo, as prévias de efeito passam a rodar.

Rode a linha abaixo dentro do ambiente Python do projeto do filme, nunca no ambiente solto da máquina. Os pacotes são numpy, scipy, skia-python, uharfbuzz e opencv-python-headless, e o ambiente precisa de Python 3.10 ou mais novo, com FFmpeg tendo libx264 e ffprobe.

O guia descreve dependências diferentes conforme a operação, então confira qual delas a tarefa que você vai rodar usa antes de instalar o conjunto inteiro.

```
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```

Fonte: <https://github.com/Leonxlnx/cinetic>

## Como escrever o pedido do filme

O pedido escrito é a parte que decide o filme inteiro, e ele não é um formato obrigatório de quatro linhas. A documentação pede, conforme o caso, a promessa do produto, a duração desejada, o público, o formato, o som e as restrições. Escreva com nome, número e limite explícitos, e o agente devolve o roteiro cronometrado.

Chamar a skill no começo do pedido é o que coloca o método em ação: o texto começa com `Use $cinetic-studio` e em seguida declara a duração, escolhe a cena que mostra a ideia funcionando e lista o que o filme entrega junto. No exemplo do repositório, são 20 segundos para um tradutor, com música, efeitos sonoros, créditos e fonte editável na entrega.

A escolha de formato é uma decisão de narrativa. O padrão sugerido é o quadro 1920 × 1080 a 60 quadros por segundo, que resolve a maior parte dos lançamentos de produto. Se o seu filme vive no feed vertical, peça outro tamanho e outra duração dentro do mesmo pedido.

O arquivo de instruções recomenda, em geral, de 16 a 22 segundos para uma função e de 22 a 32 segundos para um lançamento sem duração definida. Peça retrato e outra duração sem problema, mas não conte que qualquer especificação passe pelo renderizador. Quem deixa formato e duração implícitos recebe um lançamento bonito que não encaixa no lugar onde vai ser visto. O Studio pode começar sem referência; se você tiver uma, diga ao agente qual momento estudar, porque ele compara o tempo e o movimento em arquivos locais enquanto constrói arte original.

Fonte: <https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/SKILL.md>

## Prompt pronto

Este é o pedido de exemplo do repositório, copiado como está. Troque o produto, a duração e a cena que precisa ficar visível; mantenha a duração e a lista de entrega escritas no texto.

```
Use $cinetic-studio to make a 20-second feature film for our translator. Show how the same invitation changes when you write to a friend instead of a new client. Deliver the movie with music, sound effects, credits and editable source.
```

Fonte: <https://github.com/Leonxlnx/cinetic>

## Exemplo completo: o filme de 20 segundos do tradutor

O pedido de exemplo do repositório é um filme de recurso de 20 segundos para um produto de tradução. A cena mostra como o mesmo convite muda quando você escreve para um amigo em vez de um cliente novo.

O corte que faz a ideia ficar visível num relance mantém uma parte da frase alemã parada e troca o tratamento formal pelo familiar: "Haben Sie" vira "Hast du", e "Zeit?" fica parado. O espectador vê o alemão formal se tornar familiar num único olhar, e o produto só precisa ficar aberto o suficiente para mostrar como o tom muda.

O pedido já traz música e efeitos sonoros na lista de entrega. Mesmo com áudio, a mudança precisa ser compreensível também sem som: essa é a prova de que o corte funciona por conta própria.

- Chamada da skill no início do pedido, com `Use $cinetic-studio`.
- Duração declarada no texto: 20 segundos.
- Cena escolhida: O mesmo convite mudando de tratamento conforme o destinatário.
- Entrega listada: Música, efeitos sonoros, créditos e fonte editável.

Fonte: <https://github.com/Leonxlnx/cinetic>

## Direção, lettering e composição: as travas antes de animar

A pergunta que quase ninguém faz é o que se mexe primeiro. O Studio devolve direção de lançamento e um ensaio cronometrado do roteiro antes de animar. Esse ensaio importa porque filme de lançamento morre quando tudo se mexe ao mesmo tempo: você ganha o mapa de quando cada palavra entra, e o agente ganha uma régua para montar os cortes no ritmo da música.

Não é saída automática sem revisão. O guia manda renderizar pequenos trechos de prova, comparar tratamentos e avaliar a legibilidade antes de travar o filme. Peça o ensaio antes de desenhar as cenas e você economiza decisões pelo caminho.

O que entrega cara de profissional é o que fica parado na virada. Peça lettering e movimento com linhas de base, contornos e espaçamento medidos: sem régua, a mesma frase aparece em alturas diferentes e o espectador percebe antes de entender o porquê. Com régua, o corte vira continuidade, porque o olho encontra o texto no mesmo ponto. Descrição solta de tamanho e espaçamento gera variação a cada render, então vale reescrever o pedido uma vez com a régua escrita e comparar os dois resultados.

Para transformar um plano em outro sem parecer salto, peça um dos oito efeitos de composição, cada um com exemplo executável numa placa de teste, com máscara e tempo. Máscara e tempo são o par que faz a troca parecer intencional; efeito sem tempo vira piscada. Descreva o comportamento, dizendo o que a imagem faz, e o agente devolve o exemplo certo. Trocar de efeito pode pedir reconstruir a cena, então teste cada escolha no seu corte.

Fonte: <https://github.com/Leonxlnx/cinetic/blob/main/docs/studio.md>

## Renderize a prévia muda e a folha de contatos

Aqui você para de descrever e começa a ver. A partir do checkout do projeto, com as dependências opcionais instaladas, rode a linha abaixo: os arquivos gravam em `out/` no diretório atual.

O resultado é uma folha de contatos com todas as amostras lado a lado e um teste mudo. É ali que você flagra o efeito quebrado antes de perder a tarde. O clipe sem som existe para uma coisa só: movimento tem que funcionar sozinho. Comece pela prévia muda e só depois ligue a música; a ordem economiza rodadas.

Se a prévia não sair, confira também as versões, os arquivos de entrada e a configuração, além dos pacotes de apoio do ambiente do projeto.

```
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
```

Fonte: <https://github.com/Leonxlnx/cinetic>

## Meça o ritmo do corte

Ritmo é o que a maioria entrega para a sorte; aqui vira medição. O script analisa mudanças de imagem e marca as janelas mais calmas e as mais movimentadas. Ele não mede respiração sonora nem musicalidade, mesmo quando recebe um arquivo com áudio.

Rode o comando sobre o seu rough cut. O resultado é um relatório que marca as mudanças de imagem e grava o arquivo na pasta de saída; depois, reproduza e ouça as passagens identificadas.

Coloque o trecho mais calmo contra o mais cheio e decida se o espectador precisa daquela pausa antes de aparar. O relatório fica no projeto e serve de referência para o próximo filme; a revisão de ritmo vem com reprodução lado a lado e checagem da exportação.

```
python skills/cinetic-studio/scripts/tempo.py rough.mp4 --out pace.json --tail 1
```

Fonte: <https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/scripts/tempo.py>

## Compare duas trilhas no mesmo corte

Trilha errada derruba um filme que visualmente está ótimo. O Studio trata isso com uma sala de audição local, e o comando abaixo compara duas trilhas completas alinhadas ao mesmo corte, abrindo uma página local para a escolha.

O stem precisa ter a mesma duração e o mesmo processamento do mix. A equalização de volume vale só para a audição: os originais ficam intactos e as cópias são privadas.

A sala pede NumPy e FFmpeg com o filtro de medição de loudness ebur128.

```
python skills/cinetic-studio/scripts/listen.py mixes/piano.wav mixes/strings.wav --compare --picture cut.mp4 --out work/choices
```

Fonte: <https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/references/tools.md#listen-against-one-picture>

## Ouça os efeitos isolados

O comando abaixo isola os efeitos do mix para você ouvir cada um sozinho antes de decidir. Abra `work/foley/index.html` e alterne entre mix completo e efeitos com a tecla S.

As mesmas condições da sala valem aqui: O stem precisa ter a mesma duração e o mesmo processamento do mix, e o ambiente pede NumPy e FFmpeg com o filtro ebur128.

```
python skills/cinetic-studio/scripts/listen.py master.mp4 --effects effects.wav --out work/foley
```

Fonte: <https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/references/tools.md#listen-against-one-picture>

## Teste a paleta com um frame único

Mexer no filme é mexer em código, e isso é libertador. No exemplo Jump do repositório, a troca de cor é uma linha: você muda a tinta de `Cobalt` para `Coral` e renderiza um frame só. O frame único é o jeito barato de checar a paleta antes de gastar o render inteiro.

O exemplo isolado rende 5 segundos e 300 quadros mudos em 1080p60. Depois do frame, você assiste à palavra saltando e espalhando tinta pela página para ver se a escolha segura.

Cuidado com a medida: A troca de palavra aos 46 segundos é do filme de lançamento do repositório, não uma marca que vale para o seu projeto. Quem muda o texto e sai renderizando tudo descobre a cor errada tarde. Mudou a cor, cheque o frame; só então deixe o clipe inteiro rodar.

```
ink = "Coral"
```

Fonte: <https://github.com/Leonxlnx/cinetic/tree/main/examples/jump>

## Estude o corte no mapa de edição

![O mapa do filme de lançamento conta 67 mudanças, 27 janelas de leitura e 64 eventos.](figuras/20-estude-o-corte-no-mapa-de-edicao.png)

_O mapa do filme de lançamento conta 67 mudanças, 27 janelas de leitura e 64 eventos._

Antes de exportar, vale fazer o caminho inverso: estudar o corte em vez de só abrir o arquivo. O mapa do filme de lançamento documenta 67 mudanças na imagem, 27 janelas de leitura e 64 eventos visuais associados a sons.

Com o mapa em mãos, você ensaia o texto, inspeciona uma passagem quadro a quadro e ouve o instante em que o desenho encosta no papel. Essa leitura ensina mais do que qualquer receita pronta, porque mostra a decisão, não o efeito.

Os números não validam automaticamente o corte de outro filme; o que você leva é o método de leitura. Para animação contínua, há um exemplo de loop de quatro segundos que fecha o ciclo sem emenda.

Fonte: <https://github.com/Leonxlnx/cinetic/tree/main/examples/launch>

## Reveja o arquivo exportado

Nenhum arquivo entregue sem revisão. O seu filme passa por uma revisão do MP4 exportado, a partir do checkout do projeto. O comando pede a duração, a resolução e os quadros por segundo da entrega, com cadência estrita, mapa de corte e relatório em página local. Adapte esses três números ao que você vai publicar.

O relatório abre em `work/review/index.html`, com o `report.json` e as imagens decodificadas para inspeção. Abra o relatório, examine o JSON e as imagens.

A opção `--web` entra só se você quiser validar o preset correspondente. O mapa do corte, no arquivo `edit.json`, marca as batidas em frames inteiros crescentes a partir de zero, com quadro, tipo, rótulo e campos opcionais.

```
python skills/cinetic-studio/scripts/review.py filme.mp4 --seconds 20 --size 1920x1080 --fps 60 --strict-cadence --web --edit edit.json --launch --html --out work/review
```

Fonte: <https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/scripts/review.py>

## Teste de pronto

- [ ] O arquivo exportado tem a duração, a resolução e os quadros por segundo que você pediu no brief; confira os três números antes de considerar o filme pronto.
- [ ] O relatório da revisão abre em `work/review/index.html`, com o `report.json` e as imagens decodificadas, e você abriu os três para inspeção.
- [ ] O teste de cadência não acusou padrão sustentado de quadros repetidos durante o movimento.
- [ ] Você reproduziu o trecho mais calmo contra o mais cheio marcado pelo relatório de ritmo e decidiu se a pausa fica.
- [ ] Cada gravação usada na trilha tem licença conferida, e os créditos exigidos acompanham o filme.
- [ ] O lettering mantém linha de base, contorno e espaçamento iguais entre os planos que você inspecionou quadro a quadro.
- [ ] A mudança mostrada no corte é compreensível também sem áudio.

## Erros comuns e cuidados

A licença MIT cobre o software. Os créditos oficiais destacam que imagens, gravações, fontes e marcas mantêm termos próprios: confira a licença de cada gravação e procure autorização para sincronização musical, alterações e distribuição do vídeo. Não basta permissão para ouvir ou baixar, e os créditos exigidos vêm junto do filme. O filme de lançamento e os materiais de terceiros ficam separados do pacote da skill.

- Escolher os dois formatos do download da versão 3 em vez de um só: pegue o ZIP ou o arquivo `.skill` e mantenha nome da pasta e conteúdo intactos, senão a estrutura quebra e o agente perde o caminho.
- Rodar o comando de instalação do plugin antes da confirmação do registro no marketplace: rode um, espere a resposta e só então rode o outro.
- Instalar as bibliotecas no ambiente solto da máquina em vez do ambiente Python do projeto do filme.
- Deixar formato e duração implícitos no pedido: o padrão horizontal vem e você refaz o render para o formato certo.
- Escrever um pedido solto, sem dizer o que muda na cena: o corte perde o ponto.
- Descrever tamanho e espaçamento do lettering de forma solta: fica sem medida definida.
- Renderizar o clipe inteiro para conferir uma troca de cor: o frame único é a checagem barata da paleta.
- Aparar a pausa do corte antes de ouvir o trecho mais calmo contra o mais cheio.
- Tratar a cadência limpa como aprovação do filme: ela só pega padrões sustentados de quadros repetidos em movimento e não garante ausência de todo problema.
- Contar com a suíte de contribuição como aprovação do seu filme: `python evals/studio.py` testa uma cópia isolada da própria skill, na seção de contribuição do repositório; ela não recebe nem aprova o seu arquivo. O que aprova a entrega é a inspeção da exportação.
- Achar que sugestão artística saía revisada sozinha: o guia destaca que sugestões artísticas exigem revisão humana.

Fonte: <https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.credits.md>

## Glossário

- Skill: Pacote de instruções que ensina um agente de código a executar um método, com etapas na ordem, em vez de adivinhar.
- Plugin: Forma de instalar a skill e o kit de motion dentro do Claude Code ou do Codex CLI.
- Cinetic Studio: A skill que dirige o processo, roteiro, animação, corte na música e checagem do exporte.
- Kit Remotion Cinetic 2: O conjunto de motion que vem junto com os plugins e que os projetos existentes podem continuar usando.
- Brief: O pedido escrito do filme, com promessa, duração, público, formato, som e restrições.
- Rough cut: O primeiro corte do filme, ainda bruto, sobre o qual se mede o ritmo.
- Lettering: O desenho do texto em movimento, com linha de base, contorno e espaçamento medidos.
- Linha de base: A linha imaginária sobre a qual o texto se assenta; medi-la mantém a altura igual entre planos.
- Efeito de composição: Transição que transforma um plano em outro, com máscara e tempo definidos.
- Máscara: A região da imagem que o efeito afeta.
- Stem: Faixa de áudio separada do mix, como os efeitos sonoros.
- Loudness: Medição de intensidade sonora; a sala de audição usa o filtro ebur128 do FFmpeg.
- Folha de contatos: Imagem com todas as amostras de efeito lado a lado para comparação rápida.
- Cadência: Sequência de quadros; o teste de cadência procura padrões sustentados de quadros repetidos durante o movimento.
- 1080p60: quadro de 1920 × 1080 pixels a 60 quadros por segundo.
- Ebur128: filtro do FFmpeg usado para medir loudness.

## Plano de 7 dias

- Dia 1: Escolha a instalação e confirme que a pasta da skill apareceu no diretório de skills do seu agente.
- Dia 2: Instale as bibliotecas de apoio no ambiente Python do projeto do filme e crie a pasta de projeto separada da pasta da skill.
- Dia 3: Escreva o brief com promessa, duração, público, formato, som e restrições, e feche formato e duração no texto.
- Dia 4: Peça direção de lançamento e ensaio cronometrado do roteiro antes de animar, e peça lettering com linhas de base, contornos e espaçamento medidos.
- Dia 5: Escolha um dos oito efeitos de composição e renderize a prévia muda com a folha de contatos.
- Dia 6: Meça o ritmo do corte, ouça o trecho mais calmo contra o mais cheio e compare trilhas na sala de audição local conferindo a licença de cada gravação.
- Dia 7: Teste a paleta com um frame único, estude o corte no mapa de edição e revise o arquivo exportado antes de entregar.

## Para onde ir depois

Aplique no seu próximo release. Pegue um parágrafo do changelog, escreva o brief com duração e formato fechados e peça um trecho curto do filme. Confira a composição, os direitos dos materiais e a exportação, e itere antes de subir o arquivo.

A barreira deixa de ser a linha do tempo e passa a ser a clareza do seu pedido, o que abre espaço para quem nunca editou um vídeo lançar alguma coisa. Mas o código facilita a alteração; ele não garante uma rodada única nem dispensa revisão. Comece pela prévia muda, meça o ritmo e só então entregue o arquivo depois da revisão da exportação.

## Além do vídeo

- O repositório descreve o Cinetic v3 como skill para quatro tipos de pedido: lançamento, demonstração de função, atualização de produto e explicador.
- O repositório traz 1.207 commits na branch main.
- Outros dois exemplos de brief no repositório: um explica por que não vemos eclipse solar todo mês, mostrando o que a sombra da Lua faz e pedindo que a resposta fique clara sem som; o outro faz um filme de lançamento para um editor de página, usando o rio do folheto para mostrar como o novo ajuste de texto funciona.
- O exemplo de loop de quatro segundos, que fecha o ciclo de animação sem emenda, aparece no repositório como estudo à parte.
- A suíte de contribuição `python evals/studio.py` testa uma cópia isolada do Studio, incluindo compositor, lettering, comparações de áudio, codificação e revisão de exportação; com `--pack cinetic-studio.zip`, ela salva a pasta testada em um novo caminho.
- O CI do repositório também verifica o kit Remotion existente.
- O repositório traz um guia de campo com exemplos trabalhados e notas de desenvolvimento cobrindo as sete prévias.
- A licença do código é MIT © 2026 Leonxlnx.
