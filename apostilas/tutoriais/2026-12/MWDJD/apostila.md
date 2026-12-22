# Claude 3D Builds: faça seu suporte de celular

_2026-12-22 · tutorial_

Aqui você aprende a criar um suporte de celular sob medida com o Claude 3D Builds e a transformá-lo em um molde de papelão, para fazer com tesoura e cola. Depois de ler, você vai saber escrever um pedido com função, medidas, material e limite de peças, e conseguir um modelo em 3D em vez de um desenho parado. Também vai saber procurar defeitos por baixo da peça, testar o equilíbrio com um empurrão de força conhecida e voltar a uma versão anterior quando uma mudança der errado. Os números vêm de uma sessão real, com os tropeços incluídos. O suporte foi testado em simulação e ainda não foi cortado nem montado, por isso há um ensaio em retalho antes da montagem.

## O que você terá no fim

No fim, você terá um arquivo PDF com os moldes de um suporte de celular de mesa, desenhado para o tamanho do seu aparelho. O nosso tem 4 peças: Base, Costas e duas Laterais. Você imprime, cola o papel no papelão, corta, dobra e monta.

Você também terá um modelo em 3D para girar, medir e empurrar na tela. É nele que os erros saem baratos: um suporte que tomba na simulação não gasta papelão nem derruba o celular.

A versão final do nosso suporte tem base de 100 × 104 mm, já dobrada, e segura um celular de 160 × 75 × 9 mm apoiado a 67°. Na simulação, ela fica em pé solta na mesa, mesmo com um empurrão de 3 newtons. Esses resultados valem para esse desenho e esse celular. O seu projeto precisa passar pelos próprios testes.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Como isso funciona

![Os três momentos do Claude 3D Builds: Design it, Try it e Build it.](figuras/02-como-isso-funciona.png)

_Os três momentos do Claude 3D Builds: Design it, Try it e Build it._

O Claude 3D Builds é um tipo de artifact, ou seja, um conteúdo interativo que o Claude cria e abre junto da conversa. Neste caso, o conteúdo é um objeto em três dimensões. Você descreve o que quer, recebe uma primeira versão e vai corrigindo. O lançamento aconteceu em 21 de dezembro de 2026, e não é preciso ter experiência com CAD, o tipo de programa usado em projetos técnicos.

O trabalho tem três momentos. Em Design it, você descreve a peça e pede ajustes. Em `Try it`, o objeto entra em uma cena com física simulada, onde dá para mexer nele. Em `Build it`, ficam as peças, as instruções e os arquivos para fabricar. Vale ir e voltar entre os três: um defeito visto no teste leva a um novo ajuste, e o ajuste pede um novo teste.

O modelo em 3D importa porque um molde plano esconde erros de encaixe. No papel, cada peça parece certa sozinha. Quando elas se juntam na tela, aparecem o vão, a sobra e o cruzamento. Foi assim que o Claude achou um erro no próprio molde: a base estava longe das costas.

A Anthropic credita o recurso a avanços de raciocínio visual e de noção espacial no Claude Opus 5.6 e no Sonnet 5.6. A nossa sessão rodou em outro modelo, o Claude Haiku 5.5. Por isso, o que aconteceu aqui não serve para medir o desempenho do Opus nem do Sonnet.

Fonte: <https://claude.com/resources/articles/claude-3d-builds>

## Por que um suporte tomba

Um objeto fica em pé enquanto o peso dele cai dentro da área de apoio, que aqui é a base. Um empurrão no alto tenta girar o conjunto em torno da borda da base. Quanto mais alto o ponto empurrado e mais curta a base, mais fácil é a queda. Um celular em pé piora a situação, porque coloca peso lá em cima.

Por isso a base foi a medida decisiva. Dobrada, ela tinha 44 mm, e o suporte tombou com 3 newtons. Com 104 mm, ele resistiu ao mesmo empurrão. O preço é o espaço: a peça ocupa mais da mesa.

Newton, abreviado como N, é a unidade de força. Para ter uma ideia, 3 N equivalem a cerca de 300 gramas-força, e 5 N, a cerca de 500. Usar sempre a mesma força permite comparar versões. Se cada teste tiver um empurrão diferente, você não sabe se o desenho melhorou.

Existe também o caso em que o suporte desliza em vez de cair. Isso acontece quando a força vence o atrito com a mesa antes de conseguir girar a peça. Para o celular, deslizar alguns milímetros é bem melhor do que tombar.

## Antes de começar

Assinantes do Pro, do Max e do Ultra já podem usar o recurso, que segue em fase beta. Prefira um computador, seja no navegador ou no Claude Desktop. Se for usar iPhone, iPad ou Safari, atualize antes: versões anteriores à 26.2 ficam de fora. Os botões aparecem em inglês, mas a conversa pode ser em português.

Depois, abra o caminho do bloco abaixo. Procure ali a chave `Cloud code execution and file creation` e deixe-a ligada. Em contas com o layout novo, o rótulo muda para `Create and edit files`. Essa permissão deixa o Claude rodar código na nuvem e criar arquivos. Sem ela, o projeto não é criado.

Reserve uma folga na cota do seu plano, já que conversar normalmente consome menos do que projetar uma peça. Um pedido completo ajuda a evitar rodadas extras. De 21 de dezembro a 3 de janeiro, a Anthropic aumenta os limites de uso em até 2x para clientes de planos pagos elegíveis.

- Régua, para medir o celular e a espessura do papelão.
- Papelão, com uma sobra do mesmo tipo para o ensaio.
- Tesoura e cola.
- Impressora comum, para o PDF dos moldes.

```
Settings > Capabilities
```

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## O que um bom pedido precisa ter

![As quatro informações de um bom pedido: função, tamanho, fabricação e peças.](figuras/05-o-que-um-bom-pedido-precisa-ter.png)

_As quatro informações de um bom pedido: função, tamanho, fabricação e peças._

Um pedido vago obriga o Claude a adivinhar. Quatro informações evitam isso: para que serve a peça, em que tamanho ela precisa caber, como você vai fabricá-la e quantas peças aceita montar.

As medidas do celular são altura, largura e espessura, nessa ordem. A altura pesa no equilíbrio, a largura define o encosto e a espessura diz quanto espaço o apoio precisa ter. Meça o aparelho com a capinha, se você usa uma.

O tipo de papelão ou de outra matéria-prima escolhida muda o desenho inteiro, porque dobras e encaixes dependem da espessura dela. O nosso papelão tinha 3 mm, mas o da sua caixa pode ser diferente, então meça a borda. O limite de peças protege o seu tempo: um desenho bonito na tela pode dar muito trabalho na tesoura.

Você também pode anexar uma foto ou um rascunho. O Claude pode fazer perguntas antes de desenhar, como quais ferramentas você tem. Exemplo: se você tem serra e furadeira, diga isso no pedido, para que o projeto combine com o que dá para fazer na sua casa.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Passo a passo, parte 1: do pedido ao modelo

Esta parte começa com a permissão já ligada e termina com o suporte aberto em 3D na conversa.

1. Meça o celular e a borda do papelão com a régua. Resultado esperado: três medidas do aparelho e uma do papelão, todas em milímetros.
2. Abra um chat e escreva o pedido citando o 3D Builds pelo nome, com a função e as medidas do celular. Resultado esperado: o texto pronto, ainda sem enviar.
3. Na mesma mensagem, acrescente a matéria-prima da peça, as ferramentas e o número máximo de peças, e envie. Resultado esperado: o Claude começa a responder ou faz perguntas sobre o projeto.
4. Veja o que voltou. Resultado esperado: Um projeto que abre na conversa e que você consegue girar. Se vier só um PDF, use o pedido da próxima seção.
5. Clique em `Measure` e confira se as peças que deveriam se tocar estão juntas. Resultado esperado: a base encosta nas costas, sem vão. Se houver vão, diga no chat quais são as duas peças e peça o ajuste.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Se a resposta vier só com um PDF

Isso aconteceu com a gente. O primeiro pedido citava o 3D Builds, mas voltou só com um documento para imprimir. O próprio Haiku avisou que não tinha usado a ferramenta.

O PDF sozinho mostra o desenho parado. Você não consegue empurrar o suporte nem ver como uma peça encosta na outra. A saída é mandar o pedido abaixo no mesmo chat, para aproveitar as medidas que já estão na conversa.

No nosso caso, o modelo ficou pronto em cerca de 5 minutos. Segundo a Anthropic, um primeiro projeto costuma levar alguns minutos, e desenhos complexos demoram mais.

```
monte o modelo dentro do 3D Builds
```

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Passo a passo, parte 2: defeitos e equilíbrio

Agora o objetivo é fazer o suporte falhar na tela. Faça uma mudança por vez e repita o mesmo teste depois de cada uma.

1. Abra o `Try it` e gire a cena até ver a parte de baixo da base. Resultado esperado: um fundo liso, sem nenhuma peça passando para fora.
2. Se houver sobra, clique em `Change`, clique na peça e descreva o conserto. Resultado esperado: uma nova versão do projeto, com o fundo liso.
3. Pergunte no chat se a base está presa na mesa da cena e peça para repetir o teste com ela solta. Resultado esperado: o suporte fica em pé com o celular, sem nada segurando a base.
4. Peça uma cena no `Try it` que empurre as costas do suporte com 3 N, com a base livre. Resultado esperado: você descobre se ele resiste, desliza ou tomba. Anote.
5. Se ele tombar, peça que a base aumente até o suporte ficar em pé sem prender nada. Resultado esperado: uma base maior, com a medida calculada pelo Claude.
6. Repita o empurrão de 3 N na versão nova. Resultado esperado: o suporte solto continua em pé.
7. Se quiser mudar uma medida à mão, abra `Parts`, escolha a peça e digite o valor. Depois, gire o modelo e olhe cada junção. Resultado esperado: as peças vizinhas acompanham a mudança, sem se atravessar.
8. Se a mudança estragar o desenho, clique no número da versão, no topo, escolha a que estava boa e clique em `Restore this version`. Resultado esperado: o modelo volta ao estado anterior.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Qual ferramenta usar em cada ajuste

O chat serve para pedir um resultado, como ficar em pé sem apoio. As ferramentas do projeto servem para apontar um lugar, digitar um valor ou enxergar melhor. Escolher bem evita mal-entendidos: marcar a peça informa o local exato, enquanto uma descrição só em texto pode confundir uma aba com outra.

A edição manual é rápida para um valor isolado. Já a inclinação pode envolver várias peças ao mesmo tempo, e o desenho pode não se ajustar inteiro. Depois de editar à mão, as instruções do `Build it` também podem ficar desatualizadas.

- `Change`: use para clicar ou circular um ponto e dizer o que deve mudar ali.
- `Parts`: use para escolher uma peça e digitar uma medida exata.
- `Edit by hand`: use para desenhar uma forma você mesmo.
- `Measure`: use para conferir uma distância, como o vão entre a base e as costas.
- `Section` e `Explode`: use para enxergar o interior do projeto.
- Número da versão e `Restore this version`: Use para desfazer uma tentativa ruim.
- `Update`: use depois de uma edição manual, para o Claude atualizar os passos de montagem.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Passo a passo, parte 3: do molde à montagem

Só passe para o papel quando a versão na tela já tiver resistido ao empurrão com a base solta. A cola vem antes da tesoura porque o papel preso ao papelão vira o guia do corte.

1. Abra o `Build it` e confira a lista de peças. Resultado esperado: a quantidade respeita o limite que você pediu. A nossa mostrou 4.
2. Clique em `Download templates`. Se o botão não aparecer, peça no chat o molde atualizado. Não use o PDF que já estava na conversa: o nosso continuou com a base antiga, de 53 mm. Resultado esperado: um PDF com todas as peças.
3. Imprima em tamanho real, 100%, sem ajuste à página. Resultado esperado: moldes na medida do projeto.
4. Meça a linha de conferência com a régua. No nosso PDF, ela tem 50 mm. Resultado esperado: 50 mm no papel. Se der outro valor, a impressão saiu fora de escala e precisa ser refeita.
5. Em uma sobra do mesmo papelão, corte só a lingueta e o trecho onde ela entra, e teste com a mão. Resultado esperado: ela fica firme. Se escapar, volte ao `Change`, peça uma lingueta maior e olhe a base por baixo outra vez.
6. Abra `Steps`, no `Build it`, e deixe a animação ao lado. Se os passos não aparecerem, peça as instruções no chat. Resultado esperado: a sequência de imprimir, colar, cortar e dobrar.
7. Cole os moldes no papelão. Depois, corte nas linhas cheias e dobre nas tracejadas azuis, que é o código usado no nosso molde. Resultado esperado: peças separadas, com as dobras no lugar certo.
8. Monte uma peça por vez e empurre o suporte de leve com a mão, ainda sem o celular. Resultado esperado: ele fica em pé, sem balançar.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Se você usa impressora 3D ou outro programa

O papelão é só um dos caminhos. Se a peça for para a impressora 3D, avise já no primeiro pedido. Este desenho foi pensado para papelão, e trocar a matéria-prima muda dobras, encaixes e espessuras.

Para imprimir, selecione o seu equipamento no `Build it` e pegue o arquivo em `Download 3MF`. Caso a mesa de impressão esteja escondida, o caminho é `Parts` e depois `View bed`. O fatiador entra em seguida, e é nele que você revisa os ajustes e decide se a peça pede suportes.

Para levar o projeto a outro programa, clique em `Share` e depois em `Export`. O caminho inverso também existe: arraste um arquivo STEP, STL, 3MF ou OBJ para um projeto aberto. Arquivos STEP podem ter até 400 MB, mas os grandes ficam lentos.

- STL: Abre na maioria dos programas de 3D e leva só a forma.
- 3MF: indicado para impressão 3D, com cores e configurações de impressão.
- STEP: Indicado para outros programas de CAD. Leva as formas, mas não o histórico de edição. Malhas, como digitalizações e figuras esculpidas, não saem nesse formato.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Exemplo completo: o nosso suporte, versão por versão

O pedido foi um suporte para um celular de 160 × 75 × 9 mm, em papelão de 3 mm, com tesoura e cola e no máximo 4 peças. Depois do PDF inicial e do segundo pedido, o modelo abriu em 3D.

Ao comparar as medidas da base, separe a peça aberta da peça dobrada. A base de 53 mm já inclui a aba da frente e, dobrada, tem 44 mm. A versão final mede 113 mm aberta, com a aba, e 104 mm dobrada. A comparação justa é de 44 para 104 mm, porque é a base dobrada que apoia o suporte na mesa.

- Base longe das costas: Ela media 95 mm. Na montagem em 3D, o Claude percebeu o erro e corrigiu para 53 mm no total.
- Lingueta passando por baixo da base: Apareceu no `Try it`. Pelo `Change`, ela foi de 12 para 3 mm, e nasceu a versão 2.
- Teste com a base presa: O resultado era estável porque o suporte estava preso na mesa da cena, e o próprio Claude avisou disso no fim da resposta. Solto, ele ficou em pé, mas tombou com 3 N.
- Base curta: O pedido foi aumentar até o suporte ficar em pé sem prender nada. A base dobrada passou de 44 para 104 mm.
- Inclinação mudada à mão: No `Parts`, ela foi de 70° para 60°. As laterais não acompanharam e atravessaram as costas, então a inclinação voltou para 70°.
- Versão final, a 5: Com 3 N, fica em pé. Com 3,5 N, desliza 12 mm. Com 5 N, tomba.
- Como ler esse resultado: O suporte passa a tombar em algum ponto acima de 3,5 N e até 5 N. Os três testes não revelam o valor exato.

## Prompt pronto

Copie a frase abaixo e complete a mesma mensagem com os dados da lista, trocando os colchetes pelos seus valores. Envie tudo de uma vez, para o Claude já desenhar com as restrições certas.

- Medidas do celular: [altura x largura x espessura, em mm]. As nossas foram 160 x 75 x 9 mm.
- Material: [tipo e espessura]. O nosso foi papelão de 3 mm.
- Ferramentas: [o que você tem em casa]. As nossas foram tesoura e cola.
- Limite: [número máximo de peças]. O nosso foi 4.

```
Use o 3D Builds para criar um suporte de celular para a minha mesa
```

## Teste de pronto

Use esta lista antes de apoiar o celular. Os quatro primeiros itens são na tela, e os outros, com o papel e o papelão na mão.

- [ ] A base encosta nas costas e nenhuma peça atravessa outra.
- [ ] O fundo da base está liso quando visto por baixo.
- [ ] O suporte fica em pé com a base solta e resiste ao empurrão de 3 N.
- [ ] Você testou 3 N, 3,5 N e 5 N e anotou em qual força ele desliza ou tomba. Se nada se mexer em nenhuma delas, verifique se a base está presa na cena.
- [ ] A linha de conferência impressa tem a medida indicada no molde.
- [ ] A lingueta cortada no retalho fica firme.
- [ ] O suporte montado aguenta um empurrão leve com a mão, sem o celular.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Erros comuns e cuidados

A simulação ajuda a eliminar desenhos ruins, mas trabalha com estimativas. Quando a peça sustenta peso ou envolve segurança, a recomendação da Anthropic inclui um ensaio no mundo real. Se uma falha puder machucar alguém, peça a revisão de uma pessoa qualificada.

- Confiar na palavra estável: Pergunte se a base está solta. Presa na mesa, ela não tem como tombar, e o teste não prova nada.
- Confundir os dois testes: O empurrão no `Try it` mostra o equilíbrio. O teste de estresse, que você pede no chat, estima se uma peça entorta ou quebra. Ele avalia uma peça por vez e não considera junções, tombamento nem impactos.
- Esquecer o papelão: A simulação do nosso suporte não mede a resistência dele. A lingueta de 3 mm é o ponto mais arriscado, e o próprio Claude avisou que ela pode ficar curta.
- Mudar várias coisas de uma vez: Se o desenho piorar, você não saberá qual mudança causou o problema.
- Imprimir com ajuste à página: O molde pode encolher, e o celular pode não caber.
- Copiar as nossas medidas: Outro celular ou outro papelão pede outro desenho e novos testes.
- Compartilhar sem pensar: Quem recebe um link público não exporta o projeto direto, mas, se tiver o 3D Builds, pode conseguir duplicá-lo e exportar a cópia.
- Enviar STEP com peça confidencial: O arquivo pode guardar um pouco dos dados de uma peça apagada. Nesse caso, prefira STL ou 3MF.
- Pedir o que o Claude recusa: Ele é projetado para negar armas, inclusive réplicas, e personagens protegidos por direitos autorais.
- Abrir projetos grandes no celular: Eles podem ficar lentos ou nem abrir.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Glossário

- Artifact: Conteúdo interativo que o Claude cria e abre junto da conversa.
- Beta: Fase em que o recurso já pode ser usado, mas ainda está em desenvolvimento.
- CAD: Tipo de programa usado para desenhar peças e projetos técnicos com medidas exatas.
- Newton (N): Unidade de força. 3 N equivalem a cerca de 300 gramas-força.
- Lingueta: Abinha de uma peça que entra em outra para prender as duas.
- Aba: Faixa da peça que se dobra. Na base, fica na frente.
- Molde: Desenho em tamanho real que serve de guia para cortar e dobrar.
- Vincar: Marcar a linha de dobra para o papelão dobrar no lugar certo. Nos passos em inglês, aparece como Score.
- Simulação: Teste feito no computador que imita o comportamento físico do objeto.
- Teste de estresse: Estimativa de onde uma peça pode entortar ou quebrar sob carga.
- Fatiador: Programa que prepara o modelo para a impressora 3D.
- 3MF, STL e STEP: formatos de arquivo para levar o modelo a impressoras 3D e outros programas.

## Plano de 7 dias

O plano reparte os passos anteriores em etapas curtas. Se terminar uma antes, siga para a próxima.

- Dia 1: Ligue a permissão, meça o celular e o papelão e escreva o pedido completo.
- Dia 2: Envie o pedido, consiga o modelo em 3D e confira com `Measure` se a base encosta nas costas.
- Dia 3: Olhe o suporte por baixo no `Try it` e corrija as sobras com o `Change`.
- Dia 4: Solte a base, faça o empurrão de 3 N e peça uma base maior se o suporte tombar.
- Dia 5: Teste 3 N, 3,5 N e 5 N, anote os resultados e escolha a versão final.
- Dia 6: Imprima em tamanho real, confira a linha com a régua e teste a lingueta no retalho.
- Dia 7: Cole, corte, dobre, monte e empurre de leve com a mão antes de apoiar o celular.

## Para onde ir depois

O próximo passo é repetir o método em outro objeto simples. O que vale praticar é a sequência: pedir com medidas, procurar defeitos, soltar a base, empurrar e corrigir.

O bloco abaixo traz um exemplo oficial da Anthropic, em inglês. Ele pede um gancho para fone de ouvido que se prende a uma mesa de 25 mm e será impresso em PLA, um plástico comum em impressoras 3D. Repare que a frase já traz função, medida e forma de fabricar.

- Peça um porta-canetas para a sua mesa, com medidas, material e limite de peças, e teste-o com a base solta.
- Troque só uma informação do pedido do suporte, como o limite de peças, e compare os dois desenhos com o mesmo empurrão.
- Anote a força que derruba cada versão, para ter um histórico do que melhorou.

```
Use 3D Builds to design a headphone hook that clips onto a 25 mm desk. I'll print it in PLA.
```

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Além do vídeo

- Você também pode começar pela barra lateral, na web ou no Claude Desktop: passe o mouse sobre `Your library` ou `Artifacts`, clique em `+` e escolha 3D Builds, que pode estar em `More`.
- No BenchCAD 2.1 com ferramentas, teste de raciocínio visual, o Claude Opus 5.6 fez 91,4%, contra 65,3% do Opus 5.5 e 83,5% do Fable 5.2. O Sonnet 5.6 fez 82,0%, contra 60,9% do Sonnet 5.5.
- O Claude Opus 5.6 tem o mesmo preço do Opus 5.5, e o Sonnet 5.6 mantém o preço por token do Sonnet 5.5. Na API, o Sonnet 5.6 custa metade do preço por token do Opus 5.6.
- O Claude Sonnet 5.6 é o novo modelo padrão do plano Free no claude.ai.
- O Claude Haiku 5.5, modelo usado na nossa sessão, está disponível no Claude.ai para os planos Free, Pro, Max, Ultra, Team e Enterprise.
- Na API, o Haiku 5.5 custa US$ 0,10 por milhão de tokens de entrada e US$ 0,50 por milhão de tokens de saída, em prompts de até 100 mil tokens. Acima disso, custa US$ 0,50 e US$ 2,50.
- No AutomationBench 1.5, teste de fluxos de negócio, o Gemini 4 Neon fez 71,0% e ficou à frente do Opus 5.6, com 63,0%, e do Sonnet 5.6, com 50,0%.
- Entre os exemplos oficiais do 3D Builds estão uma caixa de parede para um painel de LED, feita com o Opus 5.6, e um unicórnio alado com engrenagens, feito com o Fable 5.2.
