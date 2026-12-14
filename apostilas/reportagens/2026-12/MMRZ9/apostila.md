# 26,3 KB que cobrem H200, B200, GB300 e A100 em produção

_2026-12-14 · reportagem_

O README de receitas do ai-dynamo/dynamo (390 linhas, 26,3 KB) é um catálogo de configurações de inferência de LLMs para Kubernetes com NVIDIA Dynamo. A tabela cruza modelo, framework (vLLM, SGLang, TensorRT-LLM), modo de serving e GPU. Cada linha indica se há manifesto de deploy e de benchmark, e a categoria da receita mostra o quanto ela foi validada. Com a plataforma instalada, subir uma receita é um único kubectl apply.

## O que o catálogo reúne

O README de receitas do ai-dynamo/dynamo organiza configurações de deployment de LLMs em Kubernetes. A tabela cruza modelos como Qwen3-32B e DeepSeek-V4-Pro com vLLM, SGLang ou TensorRT-LLM e com a configuração de GPU.

Serve para quem já sabe qual modelo e quais GPUs vai usar: em vez de montar o deploy do zero, a equipe parte da linha que bate com o seu ambiente.

Fonte: <https://github.com/ai-dynamo/dynamo/blob/main/recipes/README.md>

## Antes de começar

O guia pressupõe a plataforma Dynamo para Kubernetes já instalada. Se ela ainda não está no cluster, comece pelo guia de Kubernetes Quickstart do Dynamo.

Fonte: <https://github.com/ai-dynamo/dynamo/blob/main/docs/fern/pages/kubernetes/getting-started/quickstart.mdx>

## Como ler a tabela

Duas colunas mudam o que você leva da receita. Em Deployment, ✅ indica que há um manifesto deploy.yaml completo. Em Benchmark, ✅ indica que a receita inclui um manifesto de benchmark do AIPerf.

Achar uma receita para subir o modelo não significa que a mesma linha traga uma configuração de teste de desempenho. Confira as duas colunas antes de escolher.

Fonte: <https://github.com/ai-dynamo/dynamo/blob/main/recipes/README.md>

## Qwen3-32B-FP8: agregado ou desagregado

O mesmo modelo muda de desenho conforme o modo. No modo desagregado, as etapas de prefill e decode ficam separadas, o que altera a organização do serviço e o hardware necessário.

- TensorRT-LLM, agregado: 2x H100/H200/A100, com deploy e benchmark.
- TensorRT-LLM, desagregado (prefill + decode): 8x H100/H200/A100, com deploy e benchmark.

Fonte: <https://github.com/ai-dynamo/dynamo/blob/main/recipes/README.md>

## DeepSeek-V4-Pro com vLLM

A escala muda bastante entre os desenhos listados. A linha traz deploy e benchmark.

- Agregado: 8x B200 ou 8x H200.
- Desagregado 1P1D: 16x B200.
- Desagregado 1P3D: 32x H200.

Fonte: <https://github.com/ai-dynamo/dynamo/blob/main/recipes/README.md>

## Kimi-K3 com vLLM em GB300

A tabela apresenta uma opção agregada e uma desagregada em GB300. A linha tem manifesto de deploy e não tem manifesto de benchmark.

- Agregado: 16x GB300.
- Desagregado 1P2D: 24x GB300.

Fonte: <https://github.com/ai-dynamo/dynamo/blob/main/recipes/README.md>

## Nem toda receita tem a mesma validação

O README separa as receitas por estágio. Veja em qual seção a sua linha está antes de levá-la para produção.

- Receitas funcionais (ainda sem benchmark): demonstram deployments funcionais com recursos do Dynamo, mas não passaram por ajuste de desempenho nem trazem manifestos de benchmark.
- Receitas experimentais: estão em desenvolvimento ativo e podem exigir preparação adicional, como patch de container. Funcionam, mas ainda não foram totalmente validadas para uso em produção.

Fonte: <https://github.com/ai-dynamo/dynamo/blob/main/recipes/README.md>

## Fazendo o deploy

Escolha a combinação de modelo, framework, modo e GPU. Com a plataforma instalada, aplique o manifesto da receita. Depois, confira o modo de serving e os indicadores de deployment e benchmark da linha escolhida.

```
kubectl apply -f <model>/<framework>/<mode>/deploy.yaml -n ${NAMESPACE}
```

Fonte: <https://github.com/ai-dynamo/dynamo/blob/main/recipes/README.md>

## Além do vídeo

- Receitas de comparação de recursos com benchmark: Qwen3-32B com vLLM em Disagg + KV-Router (16x H200) e Qwen3-VL-30B-A3B-FP8 com Embedding Cache (1x GB200), que mostra +16% de throughput e -28% de TTFT.
- A coluna GAIE, que indica integração com o Gateway API Inference Extension.
- Receitas para outros modelos, como GLM-5.3, Kimi-K3.1-Pro (experimental) e DeepSeek-V4-Pro-0813.
- O repositório traz agent skills: com um agente de código (Claude Code, Codex, Cursor), dá para pedir que ele faça deploy, diagnóstico, benchmark ou otimização de um deployment do Dynamo, ou que escreva uma receita para um modelo e hardware sem receita pronta.
- O catálogo também está na documentação da NVIDIA: https://docs.nvidia.com/dynamo/dev/recipes/browse
