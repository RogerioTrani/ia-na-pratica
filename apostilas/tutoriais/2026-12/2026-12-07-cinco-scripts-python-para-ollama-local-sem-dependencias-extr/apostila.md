# Cinco scripts Python para Ollama local, sem dependências extras

_2026-12-07 · tutorial_

Esta apostila ensina a montar um lote de prompts que roda contra um modelo local no Ollama e retoma de onde parou se a execução cair no meio. Você vai checar o digest do modelo, montar a chave de cada item, ler o diário de execuções, rodar um lote curto de propósito e retomar sem refazer o que já deu certo. No fim, você confere o diário linha por linha e sabe se a retomada funcionou. A ideia central é gravar o progresso a cada chamada, para que uma queda custe só o item em andamento.

## O que você terá no fim

Ao final, você terá um script em Python que roda uma lista de prompts contra um modelo local e grava cada resposta em uma linha de um arquivo JSONL, o diário. Se a execução parar no meio, a próxima rodada lê esse diário, pula o que já deu certo e faz só as chamadas que faltam.

Você também aprende a conferir o resultado: contar as linhas do diário e ler o resumo que o script imprime. Com isso, dá para ter certeza de que um lote interrompido foi retomado sem duplicar nem perder itens.

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Como isso funciona

![Cada chamada grava no diário; a rodada seguinte lê o diário antes de chamar o modelo.](figuras/02-como-isso-funciona.png)

_Cada chamada grava no diário; a rodada seguinte lê o diário antes de chamar o modelo._

Imagine que um lote de vinte prompts para no décimo quarto. Sem registro, você roda os vinte de novo e paga o tempo das quatorze chamadas que já tinham saído. O problema não está no modelo, e sim no trabalho em volta dele, que se repete sempre do mesmo jeito.

A solução é um diário: um arquivo JSONL, em que cada linha é um registro independente, gravado logo após cada chamada. Cada registro traz uma chave, o ID do item, o digest do modelo, a versão do prompt, o horário e a resposta ou o erro. Quando o script roda de novo, ele lê o diário antes de chamar o modelo.

A chave é o ponto central. Ela é um código curto calculado a partir do texto do prompt, da versão do prompt, do digest do modelo e das opções de geração. Um item só conta como feito se a chave bater, ou seja, se a configuração for exatamente a mesma. Mudar a temperatura, trocar a versão do prompt ou baixar o modelo de novo com outro digest gera outra chave, e o item é refeito.

O digest é a impressão digital do modelo, uma marca do conteúdo dos pesos. Um nome como qwen3.5:4b pode apontar para pesos diferentes depois de um novo download, por isso o digest entra na chave.

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Antes de começar

Você precisa de três coisas: o Ollama instalado e servindo modelos locais, disponível em ollama.com; Python 3.13 instalado; e espaço livre no disco para guardar o modelo. Os exemplos desta apostila foram rodados com Ollama 0.40.13 e Python 3.13, sem serviço hospedado.

Os scripts usam só a biblioteca padrão do Python. Eles conversam com a API nativa do Ollama em http://127.0.0.1:11434 pelo arquivo de apoio llm_local.py, que deve ficar na mesma pasta de batch_prompts.py. Nada disso exige instalar pacote agora.

Dois ajustes do arquivo de apoio pesam no resultado. O primeiro é o modo de pensamento: com a variável LOCAL_LLM_THINK igual a off, o arquivo envia think: false, o que importa para modelos que fazem um raciocínio antes de responder. Sem isso, o limite de tokens é gasto no pensamento. O segundo é que um endereço localhost não prova que a computação é local, porque o Ollama pode repassar modelos hospedados na nuvem pelo mesmo servidor. Para bloquear isso, defina OLLAMA_NO_CLOUD=1 no ambiente do daemon do Ollama e reinicie o daemon. Definir a variável dentro do processo Python não tem efeito num servidor que já está em execução.

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Passo a passo

1. Passo 1, cheque o digest do modelo: a partir de uma sessão Python na pasta com llm_local.py, chame a função model_digest com o nome do modelo, qwen3.5:4b. Resultado esperado: o digest do modelo instalado aparece impresso. Se o modelo não estiver instalado, o erro indica o comando ollama pull para baixá-lo.
2. Passo 2, monte a chave do item: chame a função job_key com o item, o digest do passo 1 e a versão do prompt, v1. Resultado esperado: uma chave de 16 caracteres. Ela é a mesma para a mesma configuração e muda quando a configuração muda.
3. Passo 3, leia o diário existente: chame a função load_journal com o caminho do arquivo do diário. Resultado esperado: um mapa com os itens concluídos e a contagem de linhas quebradas. Se o diário ainda não existe, o mapa sai vazio.
4. Passo 4, rode um lote curto de propósito: no terminal, na pasta do projeto, rode o comando com --limit 1, que imita a queda no meio. Resultado esperado: o resumo mostra ok 1, e o diário fica com uma linha.
5. Passo 5, retome o lote parado: rode o mesmo comando sem --limit. Resultado esperado: o item já concluído aparece como pulado, só o que faltava é chamado no modelo, e o resumo mostra skipped 1, ok 1, errors 0.

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Comando 1: digest do modelo

A função model_digest consulta a lista de modelos instalados e devolve o digest do nome pedido. Ela tenta o nome como você escreveu e, em seguida, com a tag latest. Quando o modelo não existe, a exceção traz a mensagem com o comando ollama pull, para o erro apontar o próximo passo.

```
def model_digest(model):
    models = list_models()
    for candidate in (model, f"{model}:latest"):
        if candidate in models:
            return models[candidate]
    raise LocalLLMError(f"model {model!r} is not installed; run `ollama pull {model}`")
```

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Comando 2: chave do item

![A chave do item junta prompt, versão, digest, opções e schema, sem o ID do item.](figuras/06-comando-2-chave-do-item.png)

_A chave do item junta prompt, versão, digest, opções e schema, sem o ID do item._

A função job_key monta um texto com o prompt do item, a versão do prompt, o digest do modelo, as opções e a versão do schema, e devolve o hash SHA-256 desse texto cortado nos primeiros 16 caracteres. As opções vêm de OPTIONS, definidas em batch_prompts.py como temperature 0 e num_predict 200. O schema entra como none, porque este lote não usa formato estruturado.

Repare que o ID do item não entra na chave. Por isso a chave identifica o texto do prompt na configuração usada, e não o nome do item.

```
def job_key(item, digest, prompt_version):
    material = json.dumps({"prompt": item["prompt"], "prompt_version": prompt_version, "model_digest": digest, "options": OPTIONS, "schema": "none"}, sort_keys=True)
    return hashlib.sha256(material.encode("utf-8")).hexdigest()[:16]
```

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Comando 3: diário existente

A função load_journal lê o diário linha por linha. Ela ignora linhas vazias e guarda, indexados pela chave, só os registros com status ok. Uma linha que não é JSON conta como ilegível e não interrompe a leitura. Um erro de chamada fica registrado no diário com status error e não entra entre os concluídos, então o item volta para a fila.

```
def load_journal(path):
    done, unreadable = {}, 0
    if path.exists():
        for line in path.read_text(encoding="utf-8").splitlines():
            if not line.strip():
                continue
            try:
                record = json.loads(line)
            except json.JSONDecodeError:
                unreadable += 1  # a partial final line from an interrupted write is counted, not hidden
                continue
            if record.get("status") == "ok":
                done[record["key"]] = record
    return done, unreadable
```

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Comando 4: lote curto

Este comando roda o lote com --limit 1, o que faz uma única chamada ao modelo e para. Ele imita a queda no meio do lote. O diário é gravado depois de cada chamada, uma linha por vez, então o que já saiu fica salvo.

No resumo, espere ok 1, com skipped 0 (already done), errors 0 e unreadable journal lines 0. O diário deve ter uma linha.

```
python batch_prompts.py demo/prompts.jsonl demo/outputs/journal.jsonl --model qwen3.5:4b --limit 1
```

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Comando 5: retomada

Este comando é o mesmo, sem --limit. O script carrega o diário antes de chamar o modelo. Como a chave do item já feito bate com a configuração atual, esse item vira só uma contagem de pulados. As chamadas acontecem apenas nos itens que faltavam.

No resumo, espere skipped 1 (already done), ok 1, errors 0 e unreadable journal lines 0. O custo extra fica só nos itens restantes.

```
python batch_prompts.py demo/prompts.jsonl demo/outputs/journal.jsonl --model qwen3.5:4b
```

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Exemplo completo

![Três execuções do exemplo: uma chamada, a retomada que pula o feito e a versão v2.](figuras/10-exemplo-completo.png)

_Três execuções do exemplo: uma chamada, a retomada que pula o feito e a versão v2._

Exemplo: um lote de dois prompts. Na primeira execução, com --limit 1, o script fez uma chamada e parou: skipped 0 (already done), ok 1, errors 0, unreadable journal lines 0. Na segunda, sem limite, o item já feito foi pulado e só o outro foi chamado: skipped 1 (already done), ok 1, errors 0, unreadable journal lines 0. Ao final, o diário tem duas linhas, uma para cada prompt.

Uma terceira execução trocou a versão do prompt para v2 e usou --limit 0, que não faz nenhuma chamada. O resultado foi skipped 0 (already done), ok 0, errors 0, unreadable journal lines 0. Nenhum item foi reaproveitado, porque a versão do prompt faz parte da chave. Esse é o comportamento certo quando o prompt mudou. O comando dessa execução é este:

```
python batch_prompts.py demo/prompts.jsonl demo/outputs/journal.jsonl --model qwen3.5:4b --prompt-version v2 --limit 0
```

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Os outros quatro scripts do artigo

O artigo traz outros quatro scripts para o mesmo ambiente local. O pack_notes.py junta notas .txt e .md de uma pasta em um único arquivo, com a origem e um trecho do hash de cada bloco, e ignora arquivos ocultos e links simbólicos. Ele não lê PDF: um PDF escaneado precisa virar texto UTF-8 antes. O extract_actions.py pede ao modelo um objeto com dono, tarefa e trecho de evidência, usando um esquema JSON, e só exporta para CSV o que passa nas checagens locais; o restante vai para um arquivo de rejeitados, com o motivo de cada um.

O search_notes.py monta um índice de embeddings local e devolve os trechos mais parecidos com a pergunta, com a origem de cada um. Na demonstração, o trecho certo saiu com pontuação 0,702. Essa pontuação diz só que ele é o mais parecido entre os onze trechos, e não que responde à pergunta. O smoke_models.py roda três casos fixos antes de trocar um modelo ou um prompt e grava um CSV com resultado e tempo. A primeira chamada de cada modelo é aquecimento e não entra na conta.

Em todos eles, a última palavra é de uma pessoa. Um registro com dono “the floor” e tarefa “repairs” passou em todas as checagens do extract_actions.py, mas não era uma tarefa, porque nenhuma checagem julga se a nota tinha uma ação. O aceito é uma fila para revisão, não uma exportação final.

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Teste de pronto

- [ ] Com o lote de dois prompts, o comando mostra duas linhas no diário, uma por prompt. Nem mais, nem menos.
- [ ] Cada linha traz a chave, o ID do item, o digest do modelo, a versão do prompt, o horário e a resposta ou o erro.
- [ ] Na retomada, o resumo mostra skipped 1 para o item já concluído, e esse item não gera nova chamada.
- [ ] Se o número de linhas ficar abaixo do esperado, rode o comando de retomada de novo: ele faz só o que falta.

```
wc -l demo/outputs/journal.jsonl
```

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Erros comuns e cuidados

- Modelo ausente: o erro indica o comando ollama pull com o nome do modelo. Rode esse comando e execute o lote de novo.
- Digest diferente: se você baixar o modelo de novo e o digest mudar, a chave muda e os itens são refeitos. Isso é o esperado, mas convém saber antes de rodar um lote grande.
- Mesmo texto, mesma chave: a chave vem do texto do prompt, não do ID. Dois itens com o mesmo texto e a mesma configuração contam como um só.
- Retomada não é execução única: se o processo cai depois de o modelo responder e antes de a linha ser gravada, aquele item roda de novo na próxima passada.
- Linha quebrada: uma gravação interrompida deixa uma linha incompleta. Ela é contada em unreadable journal lines, não interrompe a leitura e não conta como concluída.
- Localhost não prova que é local: se o lote não pode sair da máquina, confirme OLLAMA_NO_CLOUD=1 no ambiente do daemon e reinicie o daemon.
- Modelos com raciocínio: sem think false, o limite de tokens pode ser gasto no pensamento e sobrar pouco para a resposta.
- Não há paralelismo nem nova tentativa automática: o script roda em sequência, e um erro de chamada fica registrado no diário com status error.

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Glossário

- Digest: impressão digital do conteúdo de um modelo; muda quando os pesos mudam.
- JSONL: arquivo em que cada linha é um registro JSON independente, lido e escrito linha a linha.
- Diário: o arquivo JSONL que registra cada chamada feita pelo lote.
- Chave do item: código curto calculado a partir do prompt, da versão, do digest e das opções; define se um item já está feito.
- Hash: resultado de uma função que transforma um texto em um código de tamanho fixo; textos diferentes quase sempre geram códigos diferentes.
- Ollama: programa que roda e gerencia modelos de linguagem na sua própria máquina.
- Modelo local: modelo que roda no seu computador, sem serviço hospedado.
- Daemon: processo de fundo que fica escutando e atende as requisições; no Ollama, é o servidor local.
- Pull: baixar um modelo para a máquina, com o comando ollama pull.
- Temperatura: ajuste da geração; com valor 0, as respostas tendem a sair mais repetíveis.
- Token: pedaço de texto que o modelo processa; o limite de tokens controla o tamanho da resposta.

## Plano de 7 dias

- Dia 1: rode a função model_digest com o nome do modelo e anote o digest impresso.
- Dia 2: calcule a chave de um item com job_key, usando o digest do dia 1 e a versão v1.
- Dia 3: leia o diário existente com load_journal e confira os itens concluídos e as linhas quebradas.
- Dia 4: rode o lote com --limit 1 e confira que o diário tem uma linha.
- Dia 5: retome o lote sem o limite e confira o skipped 1 no resumo.
- Dia 6: conte as linhas do diário com wc -l e confira que o número bate com os prompts do lote.
- Dia 7: rode o comando com --prompt-version v2 e --limit 0 e confira que nenhum item foi reaproveitado.

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Para onde ir depois

- Refaça o exercício com um lote de prompts seu e confira se o número de linhas do diário bate com o número de prompts.
- Ao trocar a versão de um prompt, rode o lote com --prompt-version e confirme que a chave muda e nenhum item é reaproveitado.
- Leia os outros quatro scripts do artigo e comece pelo que resolve a tarefa repetitiva que você mais faz, conferindo a saída antes de confiar nela.

Fonte: <https://www.kdnuggets.com/5-useful-python-scripts-to-automate-your-local-llm-workflows>

## Além do vídeo

- Regra de segurança do pack_notes.py: arquivo acima de 20 KB, ou que não esteja em UTF-8, interrompe a execução com um erro nomeado, em vez de virar um trecho cortado em silêncio. O total também tem limite, de 60 KB.
- Medição do smoke_models.py: o tempo é tirado com perf_counter em volta da chamada inteira, e não dos tempos que o servidor informa na resposta.
- Índice do search_notes.py: o arquivo guarda o nome e o digest do modelo, e a consulta se recusa a rodar se o digest instalado tiver mudado, porque vetores de modelos diferentes não são comparáveis.
