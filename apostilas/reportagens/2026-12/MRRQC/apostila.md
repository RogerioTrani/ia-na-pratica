# Claude 3D Builds: crie objetos reais sem saber CAD

_2026-12-22 · reportagem_

O Claude 3D Builds transforma uma descrição em português no projeto de um objeto de verdade, para imprimir em 3D ou montar à mão. Esta apostila explica como o recurso funciona, da primeira frase até o arquivo pronto, para quem nunca abriu um programa de desenho técnico. Você vai saber escrever um bom pedido, corrigir medidas, testar a peça na simulação e escolher o formato certo de arquivo. Também vai entender por que uma peça aprovada no teste ainda pode quebrar, quem tem acesso e o que pesa no limite de uso do plano.

## O contexto

Criar um objeto novo costuma travar no desenho. Para fabricar uma peça sob medida, alguém precisa transformar a ideia em um modelo com dimensões exatas, e isso normalmente é feito em CAD, a categoria de programas de desenho técnico usada por engenheiros e projetistas. Quem não domina essa ferramenta fica com a ideia na cabeça ou depende de outra pessoa para desenhar.

Em 21 de dezembro de 2026, a Anthropic, empresa que faz o Claude, lançou uma resposta para esse problema. Com o Claude 3D Builds, a conversa ocupa o lugar do programa técnico: a pessoa explica o objeto em palavras, e a falta de prática em CAD deixa de ser barreira para começar.

No mesmo dia saíram dois modelos de IA, o Claude Opus 5.6 e o Claude Sonnet 5.6. As duas novidades se ligam: a Anthropic atribui parte do que o recurso faz ao avanço desses modelos em entender imagens e espaço. Projetar um objeto exige saber onde cada parte fica, o que encosta em quê e o que precisa girar livre.

Fonte: <https://claude.com/resources/articles/claude-3d-builds>

## O que é o Claude 3D Builds

![O projeto passa por três etapas, nesta ordem: desenhar, testar e construir.](figuras/02-o-que-e-o-claude-3d-builds.png)

_O projeto passa por três etapas, nesta ordem: desenhar, testar e construir._

O 3D Builds é um tipo de artifact. Artifact é o nome que o Claude dá a um conteúdo que ele cria e abre ao lado da conversa, onde você pode ver e mexer. Neste caso, o conteúdo é um modelo 3D: um objeto virtual que você gira, mede, altera e testa.

Isso é diferente de pedir a imagem de um objeto. Uma imagem mostra a aparência. Um modelo 3D guarda a forma e as medidas, e por isso pode virar arquivo de impressão ou molde de recorte.

O caminho tem três etapas, que a Anthropic chama de Design it, Try it e Build it: desenhar, testar e construir. A ordem importa. O teste vem antes da construção para que o erro apareça na tela, enquanto corrigir ainda não custa plástico, madeira nem papelão. Se algo não ficou bom, você volta à conversa e pede outra versão.

- Desenhar: Você descreve o objeto, e o Claude monta a primeira versão do modelo.
- Testar: Você mexe na peça dentro de uma simulação e pode pedir uma estimativa de resistência.
- Construir: Você recebe a relação de peças, a orientação de montagem e os arquivos.

Fonte: <https://claude.com/changelog/design-3d-parts-in-claude>

## Desenhar: como fazer um bom pedido

O ponto de partida pode ser um texto, uma foto, um rascunho no papel ou um arquivo de CAD. Um dos exemplos da Anthropic é uma casinha de passarinho parecida com a casa de quem pede. Nesse caso, uma foto da fachada comunica muito mais do que uma descrição longa.

Três informações sustentam um bom pedido: Para que serve o objeto, que medidas ele precisa respeitar e como você vai fabricar. Cada uma resolve um tipo de dúvida. A função define a forma geral, a medida garante o encaixe e o modo de fabricar limita o que é possível. Uma peça pensada para impressão 3D pode ser bem diferente de outra que será cortada com serra.

O pedido abaixo, em inglês, é o começo de um exemplo oficial: um gancho de fone de ouvido que prende em uma mesa de 25 mm. Repare que a função e a medida já estão na mesma frase. Para completar, diga de que plástico a peça será feita, que no exemplo é PLA, usado em impressão 3D. Você pode escrever tudo em português, porque a conversa aceita outros idiomas.

Depois do pedido, o Claude pode fazer perguntas, como qual é a sua impressora ou que ferramentas você tem. A primeira versão costuma levar vários minutos, e projetos complexos demoram mais. A espera é normal e não indica que algo travou.

- Função: Diga o que o objeto faz e onde ele vai ficar.
- Medidas: Informe o tamanho do espaço ou da peça em que ele precisa encaixar, sempre com a unidade.
- Fabricação: Conte se vai imprimir em 3D, recortar em papelão ou trabalhar com madeira, e quais ferramentas tem.
- Referência: Anexe uma foto ou um rascunho quando a aparência for importante.

```
Use 3D Builds to design a headphone hook that clips onto a 25 mm desk.
```

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Ajustar: corrigir sem recomeçar

A primeira versão é um ponto de partida. Você pode pedir mudanças por escrito ou usar as ferramentas do próprio projeto, cujos botões estão em inglês. Vale saber qual ferramenta resolve cada problema, porque a escolha certa evita rodadas de tentativa.

Quando o problema é de lugar, aponte. Quando é de tamanho, digite. Dizer "deixe um pouco maior" obriga o Claude a adivinhar, enquanto um valor exato elimina a dúvida. Exemplo: se o gancho ficou folgado na mesa, meça a borda de novo e corrija o número da peça que abraça o tampo.

Ver o interior ajuda tanto quanto medir. A Anthropic mostra isso com uma caixa de parede para um painel de LED, projetada com o 3D Builds e o Opus 5.6. Ao separar as partes na tela, dá para entender como elas se encaixam sem desmontar nada na vida real.

- Change: Clique ou circule o ponto que incomoda e descreva a mudança. Use quando for mais fácil mostrar do que explicar.
- Parts: Escolha uma peça e digite o novo valor. Use quando você sabe a medida exata.
- Measure: Confira a distância entre pontos do modelo. Use antes de fabricar qualquer encaixe.
- Edit by hand: Desenhe formas você mesmo. Depois disso, as instruções de montagem podem ficar desatualizadas.
- Explode: Afaste as peças umas das outras para ver como o conjunto se monta.
- Section: Faça um corte no modelo para enxergar o interior.
- Número da versão, no topo (como v3): Escolha uma versão anterior e clique em "Restore this version" para voltar atrás.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Testar: a simulação e o teste de esforço

Existem dois testes, e eles respondem a perguntas diferentes. O primeiro é o Try it, uma área em que você interage com o objeto em uma cena com física simulada. Ele já vem nos projetos novos e responde se o objeto se comporta como você imaginou.

Dois exemplos da Anthropic ajudam a visualizar: um cabide em forma de coelho, que reage quando você puxa o casaco pendurado, e um brinquedo com rodas, que anda com um empurrão. O valor está em perceber cedo que a ideia não funciona, por exemplo porque algo gira para o lado errado.

O segundo é o teste de esforço, que você pede na conversa. Ele estima se uma peça pode entortar ou quebrar sob uma carga. Serve para encontrar um ponto fraco evidente e reforçá-lo antes de fabricar.

Nenhum resultado na tela substitui a prova física quando a peça sustenta peso ou envolve segurança. O teste de esforço olha uma peça por vez e deixa de fora as juntas, o risco de tombar e as pancadas. O preenchimento interno da impressão também pode não entrar por completo na conta. Imagine que uma prateleira passe no teste: a tábua pode aguentar bem, e o conjunto ainda falhar no ponto em que ela se prende à lateral.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Construir com impressora 3D

A área Build it reúne as peças necessárias e pode incluir os arquivos para fabricá-las. Para imprimir, o projeto sai em 3MF, um formato que leva cores e ajustes de impressão junto com a forma.

Esse arquivo não vai direto para a máquina. Antes ele passa pelo fatiador, o programa que prepara o modelo para a impressora. É nele que você faz a última conferência antes de gastar material.

1. Abra Build it no projeto. Você deve ver as peças e a mesa de impressão. Se a mesa não aparecer, clique em Parts e depois em View bed.
2. Se você alterou o desenho à mão, clique em Update. As instruções passam a corresponder à versão atual.
3. Escolha o modelo da sua impressora. O projeto fica associado à máquina que você vai usar.
4. Clique em Download 3MF. O arquivo é baixado para o seu aparelho.
5. Abra o arquivo no fatiador da sua impressora. O modelo deve aparecer com a forma que você aprovou na tela.
6. Confira os ajustes e ligue os suportes, se o projeto precisar deles. Com isso, o modelo está pronto para seguir para a impressão.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Construir sem impressora 3D

Não ter impressora 3D não encerra o projeto. Moldes em papel são uma das saídas, e outros materiais também servem. Você imprime o molde em uma impressora comum, recorta e monta com tesoura e papelão.

O papelão também é uma boa etapa intermediária. Uma versão barata mostra se o tamanho está certo e se o objeto cabe no lugar, antes de você gastar com o plástico, a madeira ou o metal da peça definitiva.

O pedido informa que a pessoa tem serra e furadeira e solicita a lista de compras e os passos da montagem.

Esse exemplo ensina um hábito útil: Diga o que você tem na oficina e o que quer receber no fim. Se os passos de montagem não aparecerem em Build it, peça na conversa.

Fonte: <https://claude.com/resources/articles/claude-3d-builds>

## Arquivos: exportar, importar e compartilhar

O projeto não fica preso ao Claude. Em Share e depois Export, você escolhe entre três formatos, e a escolha depende do próximo passo. Para imprimir, 3MF. Para abrir na maioria dos programas 3D, STL. Para continuar em outro CAD, STEP.

O STEP tem um limite importante para profissionais: ele leva as formas, mas não o histórico de como a peça foi construída. Você abre o modelo no seu programa, mas não encontra a sequência de operações que o gerou. Malhas, como objetos escaneados ou figuras esculpidas, não saem em STEP.

O caminho contrário também existe. Arraste um arquivo STEP, STL, 3MF ou OBJ para um projeto aberto, ou anexe na conversa e peça para abrir no 3D Builds. Pela conversa, DXF e SVG também entram. Tem a peça em outro formato de CAD? Converta para STEP no programa de origem e só então leve ao Claude.

Ao compartilhar, há dois cuidados. O STEP pode guardar um resto de dados de uma peça que você apagou, então prefira STL ou 3MF quando ela for confidencial. E bloquear a exportação para quem só visualiza não é proteção completa: um convidado que também tenha o 3D Builds talvez consiga fazer uma cópia e tirar o arquivo dela.

- STL: Leva só a forma e abre na maioria dos programas 3D.
- 3MF: leva cores e ajustes de impressão, e é o indicado para a impressora 3D.
- STEP: Serve para seguir em outro programa de CAD, sem o histórico de construção.
- Tamanho: Um STEP importado pode ter até 400 MB, mas arquivos grandes ficam lentos.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Os modelos por trás e o que os números dizem

O BenchCAD 2.1 é um teste de raciocínio visual. As notas abaixo foram divulgadas pela Anthropic, em porcentagem, com os modelos autorizados a usar ferramentas. Quanto maior, melhor.

Para quem projeta objetos, a expectativa razoável é uma IA que entende melhor a posição e o encaixe das peças.

Há um limite nessa leitura. As notas medem os modelos em um teste, e não o 3D Builds. Um resultado de 91,4% não significa que 91,4% dos seus projetos vão sair certos, nem que uma peça vai aguentar peso.

No preço por token da API, os dois modelos novos custam o mesmo que os antecessores, e o Sonnet 5.6 sai pela metade do Opus 5.6. Token é o pedaço de texto usado para medir o consumo. Já o 3D Builds desconta do limite de uso da sua assinatura.

- Opus 5.6: 91,4%, a maior nota entre os modelos listados nesse teste.
- Fable 5.2: 83,5%. É o modelo da Anthropic usado no projeto do unicórnio alado.
- Sonnet 5.6: 82,0%, acima do Opus 5.5, embora seja da linha mais barata.
- GPT-6.2 Sol: 73,1%.
- Opus 5.5: 65,3%, a referência para medir o avanço do Opus 5.6.
- Sonnet 5.5: 60,9%, a referência para medir o avanço do Sonnet 5.6.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Quem pode usar e quanto isso gasta

Só assinantes do Pro, do Max e do Ultra entram nesta fase beta. Beta quer dizer que o produto já está aberto ao público, mas ainda em fase de testes. Um detalhe pode confundir: o Sonnet 5.6 é o modelo padrão do plano Free, mas ter o modelo não dá acesso ao 3D Builds.

Prefira o computador, pela web ou pelo aplicativo, e deixe o celular como segunda opção. Donos de iPhone e iPad e usuários do Safari devem checar a versão instalada, já que o mínimo é a 26.2. Projetos muito grandes podem ficar lentos ou nem abrir, principalmente no telefone.

O custo aparece na cota. Criar um objeto pesa mais no limite do plano do que uma conversa comum. Chegar com as medidas anotadas é uma forma de economizar, porque cada correção evitada é uma rodada a menos.

De 21 de dezembro a 3 de janeiro, os limites podem chegar ao dobro para clientes de planos pagos elegíveis. Se for o seu caso, é um bom período para experimentar.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Como funciona na prática

O unicórnio alado da Anthropic mostra as três etapas em um só projeto. É um brinquedo sem motor: a mão empurra, as engrenagens giram, as pernas trotam e as asas batem. Ele foi projetado com o 3D Builds e o modelo Fable 5.2.

Desenhar: O pedido começa com a frase abaixo, em inglês. Ela diz o que é o objeto, o que ele faz e o que aciona o movimento. Complete com três condições: engrenagens à mostra, nenhum motor e peças que uma impressora 3D de casa consiga imprimir. Cada condição elimina um caminho errado, como um brinquedo elétrico ou uma peça impossível de fabricar em casa.

Testar: No Try it, você empurra o modelo e observa se as pernas e as asas respondem. Se algo não se mexer como deveria, use Explode para olhar as engrenagens e peça a correção.

Construir: Em Build it, você vê as peças, escolhe a impressora e baixa o 3MF. A mesma lógica vale para objetos mais simples: diga o que ele faz, o que provoca a ação e como será fabricado.

```
Use 3D Builds to make a winged unicorn that walks and flaps its wings when I push it.
```

Fonte: <https://claude.com/resources/articles/claude-3d-builds>

## Linha do tempo

- 21 de dezembro de 2026: a Anthropic lança o Claude 3D Builds em beta e, no mesmo dia, os modelos Opus 5.6 e Sonnet 5.6.
- 21 de dezembro de 2026: começa o período de limites de uso ampliados em até 2 vezes para clientes de planos pagos elegíveis.

Fonte: <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>

## Quem ganha e quem perde

Ganha mais quem tem um problema pequeno e específico, daqueles que nenhum produto pronto resolve. Um suporte para um canto da mesa ou um organizador sob medida deixa de depender de saber desenhar em CAD.

Quem já projeta ganha um primeiro modelo para levar ao programa de sempre. O ganho é parcial, porque o STEP chega sem o histórico de construção. Se o seu trabalho depende de editar cada operação da peça, conte com retrabalho.

Fica de fora, por enquanto, quem usa o plano gratuito. Também encontra uma barreira quem faz adereços e miniaturas de armas, já que o Claude foi feito para recusar armas e partes delas, inclusive réplicas. Personagens protegidos por direito autoral esbarram na mesma política de uso, embora o Claude possa propor uma ideia original no lugar.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## O que ainda não se sabe

O recurso está no começo, e a própria Anthropic o apresenta como uma amostra inicial. Separe o que a tela mostra do que só a peça física pode provar.

- Se a peça aguenta de verdade: O teste de esforço é uma estimativa. Prove na vida real tudo o que segura peso.
- Se o conjunto montado resiste: Juntas, tombos e impactos ficam fora da conta. Teste o objeto inteiro, e não só cada parte.
- Se a peça impressa equivale à simulada: O preenchimento interno pode não ser considerado por completo. Verifique esse ajuste no fatiador.
- Se há risco para alguém: Quando uma falha puder machucar, peça a revisão de um profissional qualificado antes de usar.
- Se as instruções estão em dia: Depois de editar à mão, clique em Update antes de cortar ou imprimir.
- Se o arquivo revela demais: Para peça confidencial que foi apagada, envie STL ou 3MF em vez de STEP.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## O que você pode fazer

Comece por algo pequeno, que não segure peso e não ofereça risco. Assim, um erro custa só um pedaço de papelão.

1. Abra Settings e depois Capabilities. Ligue "Cloud code execution and file creation", que em algumas contas aparece como "Create and edit files". Com a opção ativa, o Claude consegue criar projetos.
2. Escolha um incômodo da sua mesa, como um cabo solto, e meça o espaço. Você termina com os números anotados e a unidade definida.
3. Peça na conversa que o Claude use o 3D Builds e informe função, medidas e modo de fabricar. O projeto abre dentro da conversa.
4. Se preferir o menu, na web ou no aplicativo de computador, passe o mouse sobre Your library ou Artifacts, clique em "+" e escolha 3D Builds. Se a opção não aparecer, procure em More.
5. Use Measure para conferir as medidas críticas e corrija em Parts. Os valores na tela devem bater com os que você anotou.
6. Abra o Try it e mexa no objeto. Ele deve se comportar como você descreveu; se não, peça outra versão.
7. Peça um molde para montar em papelão e prove no lugar. Se encaixar, a medida está validada.
8. Faça a versão definitiva com a matéria-prima escolhida, por Build it ou com os passos de montagem. O resultado é a peça pronta para ser testada no uso real.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Glossário

- CAD: Categoria de programas de desenho técnico usados para criar peças com medidas exatas.
- Artifact: Conteúdo que o Claude cria e abre junto da conversa, no qual você pode mexer.
- Modelo 3D: Representação virtual de um objeto, com forma e medidas.
- Beta: Fase em que um produto já está aberto ao público, mas ainda em teste.
- PLA: Plástico usado em impressão 3D.
- Fatiador: Programa que prepara o modelo 3D para a impressora.
- Mesa de impressão: Superfície da impressora sobre a qual a peça é construída.
- Suportes: Estruturas temporárias que seguram partes suspensas durante a impressão.
- Preenchimento: O quanto o interior de uma peça impressa é sólido.
- Malha: Superfície 3D formada por muitas faces pequenas, comum em objetos escaneados ou esculpidos.
- STL: Formato de arquivo 3D que guarda só a forma.
- 3MF: formato de impressão 3D que guarda também cores e ajustes.
- STEP: Formato usado para levar um projeto de um programa de CAD a outro.
- Benchmark: Teste padronizado que permite comparar modelos de IA.
- Limite de uso: Cota que o seu plano oferece para usar o Claude.

## Para onde ir depois

Depois da primeira peça, aumente a dificuldade aos poucos. Cada projeto abaixo treina uma habilidade diferente.

- Refaça o mesmo objeto com outra medida em Parts e compare as versões. Isso treina o controle de tamanho.
- Peça um projeto de duas ou mais peças e use Explode e Section para entender os encaixes.
- Experimente um brinquedo com engrenagens, como o unicórnio, e observe o movimento no Try it.
- Importe uma peça que você já tenha em STEP, STL, 3MF ou OBJ e peça uma alteração.
- Leia o guia da Central de Ajuda antes de projetar algo que segure peso, com atenção aos limites dos testes.

Fonte: <https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds>

## Além do vídeo

- No RoboDojo Sim, teste de robótica rodado pela própria Anthropic, o Opus 5.6 marcou 82,2%, contra 39,4% do Opus 5.5 e 75,5% do GPT-6.3 Astra.
- A Anthropic pediu ao Opus 5.6 uma placa de circuito que também funciona como motor elétrico. Ela passou em todas as checagens em 3 de 5 tentativas; as placas são simuladas e não foram construídas.
- Com limite de 10 minutos, o Opus 5.6 criou um computador virtual funcional, embora lento, em 3 de 5 tentativas, rodando em uma aba do navegador.
- O Opus 5.6 montou um quebra-cabeça com mouse e teclado, sem ver a imagem guia, e terminou as 5 execuções em 13 a 17 minutos.
- O Opus 5.6 não é um modelo de imagem ou vídeo: ele chega a esses formatos escrevendo software.
- Nem todo teste favorece os modelos novos: No AutomationBench 1.5, de fluxos de negócio, o Gemini 4 Neon fez 71,0%, contra 63,0% do Opus 5.6.
- No Terminal-Bench 4.1, de programação, o Sonnet 5.6 ficou um pouco abaixo do antecessor: 67,9% contra 68,8% do Sonnet 5.5.
- No Claude Code, em níveis padrão, o Sonnet 5.6 custa cerca de 10% a mais que o Sonnet 5.5, porque leva mais ferramentas para o contexto.
- Os modelos novos têm salvaguardas em biologia, cibersegurança, criptografia e pré-treinamento de modelos de linguagem. Na maioria dos casos, certos pedidos vão para um modelo anterior.
- A Anthropic admite que essas salvaguardas estão conservadoras e podem atrapalhar alguns trabalhos legítimos.
- O Opus 5.6 e o Sonnet 5.6 também estão chegando ao Claude Duet, o agente proativo da Anthropic para o trabalho do dia a dia.
