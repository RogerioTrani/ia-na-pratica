# Sem digitação manual, total e data de áudio vêm do d1.3-ultra

_2026-12-05 · noticia_

A Liquid AI lançou o d1.3-ultra, nova versão do seu modelo de decisão, e a principal novidade é a extração de números e datas direto de fotos e áudios. Esta apostila explica o que foi anunciado, o que significa a nota de 76,4 no Artificial Analysis Decision Index v2.1 e o que muda para quem lê recibos ou ouve gravações. Ao terminar, você sabe o que é um modelo de decisão, quais melhorias foram anunciadas, como testar a extração no console e quais pontos conferir antes de confiar no resultado.

## O fato

Em 27 de novembro de 2026, a Liquid AI anunciou no X o d1.3-ultra, que a empresa chama de seu modelo de decisão mais poderoso. Segundo o anúncio, ele foi aprimorado de forma recursiva (recursively improved) a partir do d1-ultra.

No Artificial Analysis Decision Index v2.1, o modelo aparece em primeiro lugar, com 76,4 pontos. O lançamento está disponível hoje no console da Liquid AI, em console.liquid.ai. Na OpenRouter e na Vercel, o anúncio diz apenas que o modelo chegará em breve.

## Por que isso importa

Um modelo de decisão é, em termos gerais, um modelo de IA usado para escolher, classificar ou responder de acordo com regras, e não só para gerar um texto bem escrito. Esse tipo de tarefa aparece quando a resposta precisa seguir uma política interna, um guia ou um contrato.

Quem usa IA no trabalho sabe que uma resposta pode soar convincente e, ainda assim, desobedecer à regra. Por isso o anúncio destaca decisões dentro de regras e a recusa em responder quando o modelo não tem certeza. Esses dois pontos mostram o foco da versão nova: acertar a decisão, e não apenas parecer correta.

## Melhorias gerais em relação ao d1.2-ultra

O anúncio diz que o d1.3-ultra decide melhor, no geral, do que o d1.2-ultra, com melhorias medidas em um conjunto interno de mais de 100 benchmarks. Benchmark é um teste padronizado usado para medir e comparar modelos.

Os testes são internos da própria Liquid AI. Isso significa que a melhora vale como medida da empresa e não como comparação feita por um terceiro independente.

## Decisões que seguem política, guia ou contrato

Uma das melhorias citadas é em decisões que seguem uma política, um guia ou um contrato. Exemplo: um assistente precisa dizer se uma despesa cabe na política de reembolso de uma empresa. Nesse caso, o que importa é obedecer ao texto da regra, e não apenas dar uma resposta que pareça razoável.

O anúncio cita essa capacidade como melhoria, sem números próprios para ela. Ao usar o modelo nesse tipo de tarefa, compare a resposta com o texto da regra antes de agir.

## Recusa quando não tem certeza

Outra melhoria está em perguntas de conhecimento e em perguntas difíceis: o modelo passou a recusar responder quando não tem certeza. Para quem usa a resposta sem checar, isso evita um erro apresentado com confiança.

A contrapartida é que você deve estar preparado para respostas de recusa, que indicam dúvida e pedem verificação, e não para uma resposta pronta em todos os casos.

## Treino com entradas mais amplas

O anúncio diz que o modelo foi treinado com uma faixa bem maior de entradas: documentos escaneados reais, recibos, tabelas, relatórios longos, datas em formatos locais, mais idiomas e instruções plantadas na entrada, tratadas como dados.

Instrução plantada é um texto escondido dentro de um documento que tenta dar ordens ao modelo. Ao tratá-la como dado, e não como comando, o modelo deixa de obedecer a esse texto. Datas em formatos locais são datas escritas do jeito de cada região, como dia antes do mês no Brasil, e isso muda a leitura correta do número.

## Rankings: ordenar opções ou devolver as top k

Uma das novidades é o ranking. O modelo pode ordenar um conjunto de opções ou devolver as top k, ou seja, as k primeiras da ordem, sendo k o número que você escolhe.

Exemplo: você tem cinco fornecedores e quer as três melhores opções segundo um critério. Você pede ao modelo as top 3 do conjunto. O anúncio não detalha limites de quantidade nem o formato da saída.

## Extração de números e datas em imagens e áudios

A extração foi ampliada para números e datas lidos direto de imagens e de áudios. O anúncio dá dois exemplos: o total de um recibo numa foto e uma data ouvida num clipe.

Na prática, a foto do recibo entra e o modelo devolve o valor. No áudio, a data que aparece na gravação é lida pelo modelo. Como qualquer leitura automática, ela pode errar, e por isso o valor e a data devem ser comparados com o documento ou com o áudio original.

## Spans: trechos marcados no tempo do áudio

Spans são trechos de uma mídia marcados por posição. Nesta versão, o recurso passou a valer para áudio: o modelo indica em que parte do clipe algo é dito, com horário de início e horário de fim.

Exemplo: numa gravação longa, você quer achar o trecho em que um prazo é citado. Com os horários marcados, você volta direto àquele ponto, em vez de ouvir tudo de novo.

## Os números

- 76,4 pontos: nota do d1.3-ultra no Artificial Analysis Decision Index v2.1, onde o anúncio informa o primeiro lugar. Vale para comparar modelos naquele índice. Não garante que o modelo acerte cada recibo ou cada data.
- Mais de 100 benchmarks internos: conjunto de testes da própria Liquid AI em que o anúncio diz que o modelo melhorou em relação ao d1.2-ultra. São testes internos, não um teste independente.
- 27 de novembro de 2026: data do anúncio no X. A disponibilidade no console é de hoje; OpenRouter e Vercel estão marcados como em breve.

## O que muda para você

Imagine que você recebe notas fiscais toda semana e precisa conferir os totais no fim do mês. Sem leitura automática, cada valor precisa ser digitado à mão, e cada digitação é uma chance de erro. Com a extração de imagens, o total pode vir da própria foto, sem digitação.

Ainda assim, o valor precisa ser conferido contra o documento antes de fechar as contas. No áudio, a mesma lógica vale para a data de uma gravação: ela pode ser lida pelo modelo, e a leitura deve ser checada no áudio original.

## O que fazer hoje

1. Acesse o console da Liquid AI em console.liquid.ai. Resultado esperado: o console abre e o d1.3-ultra está disponível para uso, como informa o anúncio.
2. Teste a extração com a foto de um recibo. Resultado esperado: o modelo devolve o total do recibo, que você compara com o documento original.
3. Teste com um clipe de áudio que contenha uma data. Resultado esperado: a data ouvida no clipe aparece na resposta, e você a confere no áudio.

## O que conferir

Antes de confiar no resultado, separe o que é fato do que é apenas indicação. O fato é o anúncio: o lançamento, a nota de 76,4 no índice indicado e a lista de melhorias. A indicação de desempenho geral precisa de teste seu, com os seus documentos.

- As melhorias de 100+ benchmarks são internas da Liquid AI. Não são um teste independente.
- A nota de 76,4 é do Artificial Analysis Decision Index v2.1 e serve para comparar modelos nesse índice. Ela não garante acerto em cada recibo ou data.
- Valores e datas extraídos devem ser conferidos com o documento ou o áudio original antes de qualquer decisão ou fechamento.
- Segundo o anúncio, instruções plantadas no documento são tratadas como dado. Isso não dispensa revisão humana.
- OpenRouter e Vercel estão marcados como em breve no anúncio. Não conte com eles hoje.

## Glossário

- Modelo de decisão: modelo de IA voltado a escolher, classificar ou responder seguindo regras.
- Benchmark: teste padronizado usado para medir e comparar modelos.
- Índice de decisão: pontuação que compara modelos em decisões. Aqui, o Artificial Analysis Decision Index v2.1.
- Extração: leitura de um dado específico, como um total ou uma data, a partir de imagem ou áudio.
- Span: trecho marcado por posição em um texto ou mídia. No áudio, é o horário de início e de fim de uma fala.
- Top k: as k primeiras opções de uma lista ordenada, em que k é um número escolhido por você.
- Instrução plantada: texto escondido num documento que tenta dar ordens ao modelo.
- Recursively improved: aprimorado em etapas sucessivas a partir de uma versão anterior.

## Para onde ir depois

- Pratique a extração com três ou quatro recibos diferentes e compare cada total com o documento original.
- Teste um clipe com data e confira o valor lido com o trecho do áudio.
- Quando OpenRouter e Vercel liberarem o modelo, compare o acesso por lá com o console da Liquid AI.
