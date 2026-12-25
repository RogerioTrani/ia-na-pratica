# Humanizer em português do Brasil: tire a cara de IA do texto

_2026-12-25 · tutorial_

Este material mostra, do zero, como instalar a skill aberta humanizer-pt-br no Claude e usá-la para tirar o carimbo de máquina de um texto em português brasileiro. Você aprende os dois comandos de terminal, entende por que a skill só aparece depois de reiniciar a sessão e descobre o que são os 25 padrões de escrita de IA listados no arquivo de definição. Depois, pratica o pedido exato, os nove gatilhos curtos e as passadas específicas em travessão, negrito, conclusão genérica e gerúndio no fim da frase. Por fim, monta uma rotina fechada em que a humanização é etapa obrigatória entre a revisão de conteúdo e a publicação, com checagem de sentido no original. No final da leitura, você instala a skill em qualquer máquina, testa no seu próprio rascunho e sabe explicar o que mudou no texto e por que mudou.

## O que você terá no fim

Ao terminar, você terá uma skill instalada na pasta que o Claude lê, pronta para reescrever roteiro, post, artigo e texto falado em português brasileiro sem aquele jeito que entrega a máquina na primeira linha. O repositório humanizer-pt-br existe exatamente para isso: detectar padrões comuns de texto gerado por IA e reescrever os trechos artificiais com linguagem mais natural, preservando o sentido original. A instalação é feita com dois comandos no terminal, a partir de um repositório público, sem chave e sem cadastro.

Você também terá um método, não só um atalho. A diferença entre um texto limpo e um texto humano aparece quando você sabe pedir uma mudança por rodada, comparar as duas versões lado a lado e conferir se número, nome e ressalva sobreviveram à reescrita. Isso importa porque revisão humana cansa e a sua lista mental muda de um dia para o outro; com o padrão escrito uma vez no arquivo de definição, a mesma régua se aplica a todo texto.

O que você sai sabendo fazer: Instalar a skill no caminho certo, descobrir por que ela não aparecia, chamar a reescrita pela frase completa ou por um gatilho curto, cortar travessão, negrito e conclusão otimista com alvo nomeado e transformar tudo isso em etapa fixa antes de publicar. O vídeo tem quatorze passos; aqui cada um vem com o resultado esperado e com a armadilha que costuma aparecer no meio.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Como isso funciona

![O SKILL.md e o README.md ficam dentro de ~/.claude/skills, o caminho que o agente lê.](figuras/02-como-isso-funciona.png)

_O SKILL.md e o README.md ficam dentro de ~/.claude/skills, o caminho que o agente lê._

Uma skill é uma pasta com arquivos de texto dentro de um caminho que o agente foi configurado para ler. No caso do Claude, esse caminho é ~/.claude/skills. O arquivo que carrega as regras é o SKILL.md, a definição que o agente consulta; o README.md é a apresentação do projeto para gente. Não há binário, serviço ou chave envolvida: a skill é instruções escritas, e o trabalho de aplica-las é do modelo.

O detalhe que quase todo tutorial pula é o momento da descoberta. O agente monta a lista de skills disponíveis quando a sessão começa. Se você copia os arquivos no meio de uma conversa, o disco mudou mas a lista do agente não. Por isso o repositório manda, na própria documentação de instalação: reinicie o agente ou a sessão para que a skill seja descoberta. É por isso também que o arquivo está lá, você vê com os próprios olhos, e a resposta continua a mesma.

Esse comportamento explica a ordem dos passos. Primeiro a pasta, depois o download, sempre um dentro do outro, porque o clone não abre caminho sozinho e para antes de começar se a pasta-mãe não existir. Depois vem o reinício, e só então a conferência dos arquivos. Quem inverte essa sequência passa a tarde seguinte desconfiando do modelo, quando o problema era grafia de caminho.

O efeito prático é transformar um julgamento subjetivo em lista verificável. Em vez de reler parágrafo por parágrafo caçando travessão, regra de três e aquela frase de revelação que não revela nada, você aponta o padrão pelo nome. Citar o nome ancora a resposta na regra certa, e o texto deixa de depender de humor para sair bom.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## O que a skill faz com o seu texto

A documentação do repositório descreve o trabalho em seis frentes. Elas valem como contrato do que pedir e como limite do que esperar: nada ali promete inventar conteúdo, mudar o seu argumento ou escrever por você. A promessa é de superfície controlada, com o sentido central intacto.

Isso muda a sua postura diante do resultado. Se a reescrita apenas troca pontuação, a skill trabalhou só uma das frentes. Se ela elimina uma ressalva que você pôs de propósito, o problema é de sentido, e a saída é apontar a frase e pedir a devolução.

- Detecta padrões comuns de texto gerado por IA.
- Reescreve trechos artificiais com linguagem mais natural.
- Remove excesso de conectivos, frases de preenchimento e conclusões genéricas.
- Reduz tom promocional, bajulador ou mecânico.
- Mantém o significado central do texto.
- Ajusta ritmo, voz e personalidade quando o texto está limpo, mas sem pulso humano.
- O ajuste de tom está descrito para roteiros, artigos, posts, textos falados e materiais editoriais.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## O que o repositório publica

Antes de instalar, vale saber o tamanho do que você está baixando e o que os números da página significam. Estrela e fork medem atenção da comunidade, não qualidade nem garantia de manutenção: 100 estrelas dizem que gente se identificou com o incômodo, não que exista equipe ou SLA por trás. Para uma skill que só contém instruções em texto, esse é o tipo de leitura que importa.

A estrutura publicada é curta e é ela que você vai conferir depois do clone. Ver os dois arquivos de definição no lugar certo é o que separa um clone completo de um clone interrompido, e pasta incompleta está por trás de boa parte dos erros de skill.

- O repositório é público e está na branch main, com 2 commits no histórico.
- A página mostra 100 estrelas e 19 forks: Sinal de adoção, não de garantia de suporte.
- Constam 2 observadores (watchers), pessoas que recebem novidades do repositório.
- A raiz traz LICENSE, README.md e SKILL.md; a licença publicada é MIT.
- Não há pacote pago, chave de acesso nem cadastro para fazer o clone.

```
humanizer-pt-br/
├── README.md
└── SKILL.md
```

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Antes de começar

Três coisas já precisam estar na mesa, e nada aqui instala sistema, editor ou linguagem nova. Com esses três prontos, o tutorial inteiro cabe numa única conversa. O quarto item abaixo é uma decisão de arquitetura doméstica, e é o que evita a maior parte da dor de cabeça na primeira atualização.

Guarde desde já a informação de onde o agente procura: o caminho e a grafia importam mais do que o conteúdo do clone. O agente só descobre skill dentro do caminho certo, escrito exatamente como na documentação.

- O seu Claude no ar, no ambiente onde você escreve: o produto fica em https://claude.ai.
- Um terminal com Git instalado; o Git é a ferramenta que faz o clone, disponível em https://git-scm.com.
- Um rascunho real, seu, aberto para humanizar: com o seu assunto, o seu cliente e o seu prazo. Texto de amostra engana porque já chega limpo demais.
- Uma decisão tomada antes do primeiro comando: a skill vai viver em ~/.claude/skills ou em ~/.agents/skills, nunca nos dois. Uma cópia, um caminho, uma verdade.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Passo a passo: instalar e confirmar

Os comandos estão na seção de código abaixo, copiados como publicados. Rode na ordem: o primeiro abre o caminho, o segundo baixa o projeto para dentro dele.

1. Abra o terminal na sua pasta de casa, onde o Claude guarda o que ele enxerga sozinho, e rode o comando que cria a pasta de skills. Resultado esperado: a pasta ~/.claude/skills existe, mesmo se antes não houvesse nada.
2. Rode o git clone do repositório público para dentro dela. Resultado esperado: aparece ~/.claude/skills/humanizer-pt-br com os arquivos do projeto.
3. Se o seu agente usa a pasta de agentes, refaça os dois comandos apontando para ~/.agents/skills. Resultado esperado: a skill instalada na pasta de skills do agente local, nesse ambiente e só nele.
4. Reinicie o agente ou a sessão: Pode fechar o terminal e abrir de novo, ou começar a conversa do zero. Resultado esperado: sessão nova no ar e a skill incluída na descoberta do agente.
5. Abra a pasta humanizer-pt-br e confira os dois arquivos de definição. Resultado esperado: README.md e SKILL.md visíveis, a estrutura publicada inteira. Você não edita nada aqui, só confirma que veio completo.
6. Anote o caminho exato onde a skill foi instalada. Resultado esperado: na primeira atualização você entra direto na pasta certa, em vez de procurar qual cópia o agente leu.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Código: instalar na pasta do Claude

Este é o bloco publicado no README para o ambiente do Claude. Copie inteiro, sem trocar nome de pasta nem caminho; a ordem das duas linhas é parte do comando.

```
mkdir -p ~/.claude/skills
git clone https://github.com/mackswendhell/humanizer-pt-br.git ~/.claude/skills/humanizer-pt-br
```

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Código: instalar na pasta de agente local

Se você usa um ambiente local de agentes com pasta ~/.agents/skills, a instalação é a mesma com destino trocado. A lógica não muda: primeiro a pasta, depois o download, sempre um dentro do outro. Escolha um dos dois caminhos e trate isso como decisão de casa.

```
mkdir -p ~/.agents/skills
git clone https://github.com/mackswendhell/humanizer-pt-br.git ~/.agents/skills/humanizer-pt-br
```

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Os 25 padrões que ela detecta

![O SKILL.md traz 25 padrões de texto de máquina, para usar como checklist na revisão.](figuras/09-os-25-padroes-que-ela-detecta.png)

_O SKILL.md traz 25 padrões de texto de máquina, para usar como checklist na revisão._

A lista de padrões mora no arquivo de definição, o SKILL.md, e é ela que carrega as regras aplicadas ao seu texto. São 25 itens, cada um apontando um vício específico do texto de máquina. Ler essa lista uma vez não basta: 25 itens são mais do que a sua leitura segura depois de um dia longo revisando texto dos outros.

O jeito produtivo de usar a lista é como checklist na sua nota de revisão, citando o padrão pelo nome quando você pede uma passada. Nomear o alvo faz diferença porque separa correção de pontuação de mudança de voz: pedir humanizar em bloco devolve texto limpo; pedir uso excessivo de travessão devolve texto seu. Nos passos seguintes a lista volta várias vezes, sempre por nome.

Guarde o endereço da definição: Ela é a referência quando você quiser entender por que uma frase foi reescrita de determinada maneira, e é o que consulta na primeira atualização da skill.

- 1. Exagero de significado, legado e tendências mais amplas
- 2. Ênfase indevida em notabilidade e cobertura midiática
- 3. Linguagem promocional e publicitária
- 4. Análise rasa com gerúndio no final
- 5. Atribuição vaga e linguagem imprecisa
- 6. Seções formulaicas de "desafios e perspectivas futuras"
- 7. Intervalos falsos
- 8. Vocabulário excessivo de IA em português
- 9. Evasão do verbo "ser"
- 10. Paralelismo negativo
- 11. Regra dos três usada em excesso
- 12. Rotação forçada de sinônimos
- 13. Uso excessivo de travessão
- 14. Uso excessivo de negrito
- 15. Listas com subtítulos em negrito
- 16. Emojis decorativos
- 17. Title Case em títulos e headings
- 18. Aspas tipográficas em vez de aspas retas
- 19. Ganchos dramáticos e frases de revelação artificial
- 20. Rastros de conversa com chatbot
- 21. Linguagem bajuladora
- 22. Isenções de responsabilidade sobre data de corte
- 23. Conclusões genéricas e otimistas
- 24. Frases de preenchimento comuns em português
- 25. Qualificação excessiva

Fonte: <https://github.com/mackswendhell/humanizer-pt-br/blob/main/SKILL.md>

## Os nove gatilhos curtos

O README traz nove gatilhos naturais, escritos em linguagem corrente. Escreva um deles na frente do trecho e o agente entende a tarefa sem a frase inteira. Não muda o resultado, muda o atrito de pedir, e atrito é o que faz você pular a etapa quando a semana aperta.

A regra prática que funciona no dia a dia: Gatilho curto para três versões rápidas do mesmo parágrafo, frase completa para material longo, dessas dez páginas que chegam por mensagem. Teste duas expressões no mesmo parágrafo e veja qual entra no seu atalho.

- humanizar texto
- remover IA
- texto artificial
- soar natural
- roteiro humano
- reescrever texto
- tirar traços de IA
- texto robótico
- parece IA

```
humanizar texto
```

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Passo a passo: usar, comparar e fixar

Ambiente pronto e sessão reiniciada, agora é conversa. Cada item abaixo diz a ação e o que você deve ver na tela para saber que deu certo.

1. Peça com a frase exata da documentação e cole o texto logo em seguida, ou anexe o arquivo. Resultado esperado: o agente devolve o trecho reescrito, mantendo o sentido original.
2. Deixe claro que a tarefa é humanizar, e não resumir nem traduzir, pedindo uma mudança por rodada: ritmo, travessão, conclusão. Resultado esperado: você consegue dizer qual regra fez qual diferença no parágrafo.
3. Rode no rascunho que está aberto na sua frente, com o gatilho curto. Resultado esperado: duas versões do mesmo parágrafo, a original e a reescrita.
4. Abra as duas versões ao mesmo tempo, uma ao lado da outra. Resultado esperado: diferenças de travessão, negrito e conclusão aparecem de imediato, sem depender da sua memória.
5. Peça uma passada só em uso excessivo de travessão, uso excessivo de negrito e listas com subtítulos em negrito, sem tocar no conteúdo. Resultado esperado: parágrafo sem travessão de enfeite e sem negrito em cada frase.
6. Peça a passada em conclusões genéricas e otimistas, análise rasa com gerúndio no final e frases de revelação artificial. Resultado esperado: fechamento com um fato do seu texto no lugar da frase de efeito.
7. Compare o sentido, não só o som: Confira número, nome e ressalva do original contra a versão humanizada. Resultado esperado: os três presentes e com o mesmo valor que você escreveu.
8. Diga em que formato o texto vai viver e peça ajuste de ritmo, voz e personalidade. Resultado esperado: o parágrafo ganha o ritmo do formato escolhido, sem perder conteúdo.
9. Fixe a passada como etapa obrigatória entre a revisão e a publicação, nesta ordem: rascunho seu, conferência de conteúdo, passada na skill, checagem de sentido, publicar. Resultado esperado: uma rotina fechada, sempre na mesma ordem.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Prompt pronto

Esta é a frase publicada no repositório para chamar a skill: ela nomeia o projeto e diz o que fazer, sem margem para interpretação. Cole o texto depois dela, no mesmo turno, ou anexe o arquivo.

Quando você quiser dirigir a passada, mantenha a estrutura e troque apenas o alvo, usando o nome do padrão que está na lista de definição.

- Frase base: Use a skill humanizer-pt-br para humanizar este texto.
- Versão com alvo único: Use a mesma frase e acrescente o nome exato do padrão, por exemplo uso excessivo de travessão.
- Versão com formato: Informe onde o texto vai viver, entre roteiro, artigo, post, texto falado e material editorial, porque cada um pede um ritmo diferente.
- Versão de correção: Aponte o trecho e peça a devolução do que sumiu, marcando que era escolha sua.

```
Use a skill humanizer-pt-br para humanizar este texto.
```

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Exemplo completo

Imagine que você tem um roteiro de vídeo aberto no editor e sabe que ele saiu com cara de relatório: travessão em quase toda linha e um fecho otimista que dava para prever desde a primeira frase. Sem sair da conversa, você reinicia a sessão, cola o parágrafo e escreve apenas humanizar texto. A resposta chega com o trecho reescrito; você guarda essa primeira versão ao lado do original, porque ela é a base da comparação.

Na comparação lado a lado aparece o diagnóstico. Se o que mudou foi só a pontuação, você pediu texto limpo, não texto humano: peça então ritmo e voz, informando que o texto que você tem em mãos foi feito para a fala, que pede respiração e palavra que a boca aguenta dizer em voz alta. Se o travessão sobreviveu em grupo no mesmo parágrafo, aponte o trecho e cite o padrão pelo nome, porque isso ancora a resposta na regra certa. A primeira passada costuma deixar travessão, e isso é esperado, não é defeito.

Depois vem a parte que ninguém vê e todo mundo sente: conclusão genérica, gerúndio no fim da frase e frase de revelação artificial. Esses três pontos prometem um encerramento que o conteúdo não sustentou. O movimento é trocar a frase de fechamento universal por uma que diz o que muda para quem lê, apontando um fato do seu próprio texto para fechar.

Por último, a conferência de sentido. Você lê a versão humanizada atrás de três coisas: o número do original, o nome citado e a ressalva que você colocou de propósito. Reescrita automática suaviza limite real e transforma hipótese em afirmação. Se algo sumiu, aponte a frase e mande devolver. Texto melhor e errado não serve para publicar, e é aí que a revisão humana continua sendo sua.

Exemplo: No dia seguinte, o mesmo fluxo rodado num post precisa de outro pedido. Post pede frase curta e uma ideia por bloco, e o ajuste de tom muda de alvo. O repositório é o mesmo, o checklist é o mesmo; o que muda é o formato declarado no pedido.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Teste de pronto

O teste fecha a promessa do começo: Sem reiniciar, a skill não aparece. Faça isso de frente, agora, no rascunho real, e trate cada item abaixo como verificável por você mesmo, sem depender de opinião.

- [ ] Reinicie a sessão, abra o rascunho e escreva humanizar texto. Passou se a resposta vier reescrita, com um travessão a menos e a sua conclusão no lugar.
- [ ] Coloque o parágrafo original e o reescrito lado a lado. Passou se a diferença incluir frases de preenchimento que sumiram e conectivos empilhados que viraram ponto final, e não só pontuação trocada.
- [ ] Liste o conteúdo da pasta onde você clonou. Passou se README.md e SKILL.md aparecem dentro de humanizer-pt-br, sem subpasta extra no caminho.
- [ ] Leia a versão humanizada procurando o número, o nome e a ressalva do original. Passou se os três continuam lá, com o mesmo valor.
- [ ] Faça uma passada nomeando um padrão específico, por exemplo uso excessivo de travessão. Passou se o parágrafo devolvido responde àquele ponto, e não ao texto inteiro de uma vez.
- [ ] Se a resposta vier igual ao original, o suspeito é o caminho: a pasta onde você clonou não é a que aquele agente lê. Liste o conteúdo antes de reclonar e refaça o clone no caminho certo, reiniciando em seguida.

```
humanizar texto
```

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Erros comuns e cuidados

Quase todo fracasso de skill é ambiente, e não modelo. Antes de reclonar, antes de duvidar da grafia e antes de culpar o agente, reinicie uma vez: custa poucos segundos e economiza a tarde inteira.

O segundo grupo de problemas é de pedido. Pedir tudo numa rodada só transforma a skill em caixa-preta, e texto de amostra esconde o comportamento real. O terceiro é de confiança: a reescrita ajusta superfície, e superfície é justamente onde número, nome e ressalva correm risco. Fato é o que a definição lista e o que você confere no seu texto; hipótese é qualquer expectativa de que a máquina cuidou do sentido sozinha.

- O clone para antes de começar se a pasta de skills ainda não existe: rode primeiro o comando que a cria.
- A skill instalada fica invisível até o reinício da sessão. Reinicie antes de reclonar ou de trocar de pasta.
- O agente só descobre skill dentro do caminho certo, na grafia exata. Um caractere trocado muda o destino do arquivo.
- Instalar nos dois caminhos e esquecer qual responde faz você passar a tarde caçando qual deles o agente leu. Escolha um lugar só.
- Pasta incompleta causa boa parte dos erros de skill: clone interrompido, nome trocado, uma subpasta a mais no caminho. Confira README.md e SKILL.md antes de pedir reescrita.
- Num pedido gigante você perde a noção de qual regra fez qual diferença. Peça uma mudança por rodada.
- Texto de amostra já chega limpo demais; é o rascunho bagunçado que mostra o que a skill faz. Rode no seu material.
- Ler uma versão depois da outra esconde a diferença, porque memória é um juiz ruim. Mantenha as duas à vista.
- A primeira passada costuma deixar travessão: aponte o parágrafo e repita o pedido citando o padrão pelo nome.
- Sem apontar o fato que fecha, o agente devolve outra conclusão genérica. Sem dizer o formato, o texto volta limpo mas continua sem pulso.
- Reescrita automática suaviza limite real e transforma hipótese em afirmação. A checagem de sentido é etapa obrigatória antes de qualquer botão de publicar.
- Sem a etapa fixa na rotina, o travessão volta no terceiro texto da semana.
- Negrito em toda frase faz o leitor achar que tudo é destaque, então nada é; subtítulo em negrito empurra o texto para perto de apresentação de vendas.
- A isenção sobre data de corte é um rastro que nenhum leitor humano escreveria: revise esse tipo de frase com atenção redobrada.
- A skill é descrita para português brasileiro e para os formatos listados na documentação: roteiro, artigo, post, texto falado e material editorial. Fora disso, teste antes de confiar.
- Regra de três em excesso e paralelismo negativo estão na lista de definição: são vícios que passam batido na leitura rápida e entregam a máquina.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br/blob/main/SKILL.md>

## Glossário

- Skill: Pasta com arquivos de definição colocada num caminho que o agente lê, contendo as regras que ele aplica ao texto.
- SKILL.md: O arquivo de definição da skill, aquele que carrega a lista de padrões e as instruções que o agente consulta.
- README.md: O arquivo de apresentação do repositório, escrito para quem lê o projeto e não para o agente.
- Descoberta: O momento em que o agente monta a lista de skills que ele vê, ao iniciar a sessão. É por isso que o reinício é obrigatório.
- Sessão: A conversa ou execução do agente, iniciada do zero quando você fecha e reabre.
- Terminal: A janela de linha de comando onde você digita mkdir e git.
- Git: O ferramenta de versionamento que faz a cópia local de um repositório remoto, o clone.
- Clone: A cópia de um repositório para a sua máquina, feita com git clone.
- Branch: A linha de história do repositório; a documentação da skill usa a branch main.
- Fork: Cópia do repositório de outra pessoa na conta dela; aqui, indica quantos replicaram o projeto.
- Estrela (star): Marcação de apoio e acompanhamento numa página de repositório.
- Licença MIT: Tipo de licença aberta, permissiva, publicada no arquivo LICENSE do repositório.
- Gatilho: Expressão curta que aciona a skill sem a frase completa do pedido.
- Travessão: O traço longo usado como pausa dentro da frase; em excesso, é assinatura típica de parágrafo de máquina.
- Gerúndio no fim da frase: Forma verbal em -ndo usada para fechar uma análise rasa, um dos 25 padrões listados.
- Paralelismo negativo: Construções desse tipo, que negam uma coisa para afirmar outra, estão listadas como padrão de escrita de IA.
- Title Case: Escrever cada palavra do título com maiúscula inicial, listado como padrão de escrita de IA.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Plano de 7 dias

A sequência abaixo não acrescenta nada ao tutorial: ela só reparte em dias os passos que já existem, para a humanização virar rotina em vez de favor guardado na primeira hora de empolgação.

- Dia 1: Decida um caminho só, rode os dois comandos de instalação e reinicie a sessão. Confira README.md e SKILL.md na pasta.
- Dia 2: Abra o SKILL.md, percorra os 25 padrões e salve a lista na sua nota de revisão como checklist.
- Dia 3: Pegue o rascunho aberto agora e rode com a frase exata. Guarde a primeira versão reescrita ao lado do texto original.
- Dia 4: Faça a comparação lado a lado e uma passada só em travessão, negrito e lista com subtítulo em negrito.
- Dia 5: Rode a passada em conclusão genérica e otimista, gerúndio no fim e frase de revelação artificial, apontando o fato que fecha.
- Dia 6: Confira número, nome e ressalva do original e peça o ajuste de ritmo, voz e personalidade no formato certo para o seu texto.
- Dia 7: Fixe a ordem rascunho, conferência de conteúdo, passada na skill, checagem de sentido, publicar, e anote os dois comandos de instalação em lugar de acesso fácil.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Para onde ir depois

Depois de uma semana, a etapa fixa já virou só publicar. O ganho real é parar de caçar travessão antes de cada post, e sobrar atenção para o que só você sabe fazer.

Para consolidar, aplique amanhã no texto mais importante da sua semana: uma proposta, um roteiro que você precisa escrever ou aquele post que você vem adiando. A prova aparece na segunda frase de qualquer parágrafo seu.

- Abra a definição e monte o seu checklist com os 25 padrões na sua nota de revisão: o que a skill não pega, você pega.
- Guarde original e reescrita com o nome do projeto e não apague a primeira versão: ela é a sua régua nos próximos textos.
- Teste duas expressões no mesmo parágrafo, a frase completa e um gatilho curto, e escolha a que vira o seu atalho.
- Salve os dois comandos de instalação em lugar de acesso fácil, porque na segunda máquina você vai querer copiar e colar, não reconstruir de memória.
- Consulte a página do projeto e a definição quando quiser conferir a lista ou refazer a instalação: https://github.com/mackswendhell/humanizer-pt-br e https://github.com/mackswendhell/humanizer-pt-br/blob/main/SKILL.md.
- Confira o Claude em https://claude.ai e o Git, ferramenta usada no clone, em https://git-scm.com.

Fonte: <https://github.com/mackswendhell/humanizer-pt-br>

## Além do vídeo

- Os gatilhos remover IA, reescrever texto e texto robótico aparecem na documentação; o vídeo citou só seis dos nove.
- A raiz do repositório traz também o arquivo LICENSE, além de README.md e SKILL.md.
- A licença publicada no repositório é MIT.
- A página do repositório mostra 2 observadores (watchers).
- O histórico da branch main tem 2 commits.
- O endereço direto da definição, usado como fonte da lista de padrões: https://github.com/mackswendhell/humanizer-pt-br/blob/main/SKILL.md
- Os padrões Emojis decorativos e Aspas tipográficas em vez de aspas retas não aparecem citados nas falas do vídeo.
- A frente de trabalho reduzir tom promocional, bajulador ou mecânico está descrita na documentação como item separado.
