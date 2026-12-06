# Imagens Docker agora moram na mesma organização dos seus modelos

_2026-12-06 · tutorial_

Esta apostila ensina a publicar imagens Docker no Container Repos, o repositório de containers do Hugging Face Hub que fica na mesma organização dos seus modelos, datasets e Spaces. Você vai instalar o cliente hf containers, entrar com seu token, criar o repositório, empacotar a imagem e publicá-la em cr.hf.co. Depois aprende a copiar imagens de outros registros, rodar a imagem, remover tags antigas e usar a imagem no Kubernetes e no GitHub Actions. No fim, você confere a publicação na página do Hub e sabe o que conta no armazenamento e no tráfego da organização.

## O que você terá no fim

No fim desta apostila, você terá uma imagem Docker publicada num repositório de containers do Hugging Face Hub, visível na página da sua organização. Também saberá baixar essa imagem de volta, rodá-la e apagar as tags que não usa mais.

Você verá ainda como usar a mesma imagem num cluster Kubernetes e num pipeline do GitHub Actions, sem guardar senhas no código. Por fim, entenderá o que conta no armazenamento e no tráfego da organização, para não ser pego de surpresa pela conta.

Fonte: <https://huggingface.co/docs/hub/containers>

## Como isso funciona

![O Container Repos fica dentro da organização, ao lado de modelos, datasets e Spaces.](figuras/02-como-isso-funciona.png)

_O Container Repos fica dentro da organização, ao lado de modelos, datasets e Spaces._

Um registry de containers é o lugar onde as imagens Docker ficam guardadas para que outras máquinas as baixem. O Container Repos é um tipo de repositório do Hugging Face Hub para imagens Docker e outras imagens OCI, servidas pelo registry cr.hf.co. Ele vive dentro da sua organização, ao lado dos modelos, datasets e Spaces, e usa os mesmos membros, papéis, visibilidade e User Access Tokens dos seus outros repositórios. Por isso não existe uma conta separada de registry para administrar.

O cliente recomendado é o hf containers, uma extensão da CLI hf. Ele guarda as camadas sem compressão no Xet, o armazenamento do Hugging Face, e por isso um push envia só as partes de cada camada que mudaram desde a versão anterior. Esse ganho tem um custo: as imagens enviadas pelo hf containers recebem digests diferentes das enviadas pelo docker push e ocupam mais espaço.

Digest é a identificação de uma imagem baseada no seu conteúdo: ele muda quando o conteúdo muda. Se você assina imagens ou fixa deployments por digest, esse detalhe importa desde o começo, e a seção de cuidados mostra o que fazer.

Fonte: <https://huggingface.co/docs/hub/containers>

## Antes de começar

Você precisa do Docker com o containerd image store, que é o padrão nas instalações novas do Docker 29. Funciona em Linux, rootful ou rootless, e em macOS dentro de uma VM. O Windows e o graphdriver clássico não têm suporte. Para o build, o Docker precisa do driver docker ou de um builder docker-container.

Você também precisa de um token do Hugging Face com acesso ao repositório e da CLI hf instalada. Instale a extensão com o comando abaixo, no terminal onde o Docker já está disponível.

```
hf extensions install hf-containers
```

Fonte: <https://github.com/huggingface/hf-containers>

## Passo 1: instale o cliente

1. Rode o comando de instalação no terminal onde o Docker já está disponível. Resultado esperado: o comando termina sem erro e a extensão fica disponível para uso.

```
hf extensions install hf-containers
```

Fonte: <https://github.com/huggingface/hf-containers>

## Passo 2: faça login com seu token

1. Rode o comando de login para entrar com seu User Access Token do Hugging Face. Resultado esperado: aparece uma mensagem de sucesso, e os comandos seguintes passam a usar seu token.
2. Se preferir, defina a variável de ambiente HF_TOKEN com o seu token em vez de fazer login. O token precisa de leitura para puxar imagens e de escrita para publicar.

```
hf auth login
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Passo 3: crie o repositório

1. Troque my-org e my-app pelo nome da sua organização e do seu repositório, e rode o comando. Resultado esperado: o novo repositório aparece listado na sua organização, ainda sem imagens.
2. Com a opção --private, o repositório fica privado. O nome escolhido aparece no endereço cr.hf.co.
3. Crie o repositório antes do primeiro push. Um push para um repositório que não existe falha com NAME_UNKNOWN.

```
hf containers create my-org/my-app --private
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Passo 4: empacote a imagem com seu Dockerfile

1. Entre no diretório que tem o seu Dockerfile e rode o comando. Resultado esperado: a construção termina e a imagem fica com a tag que você definiu com a opção -t.
2. O build usa o buildx que você já tem e aplica a tag que você define no comando. As camadas saem sem compressão, por isso a imagem recebe um digest próprio.
3. Se o build falhar por falta de builder, use o driver docker ou um builder docker-container. Sem um deles, o comando não termina.

```
hf containers build -t cr.hf.co/my-org/my-app:v2 .
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Passo 5: publique a imagem no Hub

![O push compara com a versão anterior e sobe apenas as partes novas da imagem.](figuras/08-passo-5-publique-a-imagem-no-hub.png)

_O push compara com a versão anterior e sobe apenas as partes novas da imagem._

O push pega a imagem que já está no seu Docker e a envia ao Xet, o storage do Hugging Face, só com as partes novas. Em vez de reenviar tudo, ele compara com a versão anterior e sobe apenas o que mudou.

1. Rode o comando com o endereço da sua imagem. Resultado esperado: a imagem aparece listada com as tags na página do repositório.
2. A página fica em huggingface.co/containers/<org>/<nome>. Troque <org> e <nome> pelos seus.
3. Se o push falhar por permissão, confira se o token tem escrita nesse repositório e se a visibilidade, pública ou privada, é a que você quer.

```
hf containers push cr.hf.co/my-org/my-app:v2
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Passo 6: copie imagens de outros registros

O comando copy traz uma imagem de outro registry, como Docker Hub, ghcr.io, quay.io ou registry.k8s.io, direto para o seu repositório de containers. Você não precisa baixá-la antes no Docker. Assim a imagem passa a usar o mesmo acesso de membros e papéis que já vale para os seus modelos.

1. Rode o comando. Resultado esperado: a imagem aparece no seu repositório de containers, pronta para rodar.
2. Sem host de registry no nome da origem, a imagem vem do Docker Hub, como no docker pull.
3. Se a origem for privada, faça docker login nela antes de copiar.
4. O repositório de destino precisa existir antes. Se o destino não tiver tag, a cópia usa a tag da origem.

```
hf containers copy vllm/vllm-openai:v0.11.0 cr.hf.co/my-org/vllm-openai
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Passo 7: rode a imagem

A imagem fica em cr.hf.co e roda como qualquer outra imagem OCI. Se ela não estiver no seu Docker, o cliente a puxa antes e depois executa tudo normalmente.

1. Rode o comando. Resultado esperado: o container inicia e executa o seu aplicativo normalmente.

```
hf containers run --rm cr.hf.co/my-org/my-app:v2
```

Fonte: <https://github.com/huggingface/hf-containers>

## Passo 8: remova tags e imagens antigas

Manter o repositório organizado também faz parte do fluxo. Você pode remover uma tag, a tag e a imagem junta, ou a imagem inteira pelo digest.

1. Para tirar só a tag, rode a primeira linha. Resultado esperado: a tag sai da lista. A imagem continua acessível pelo digest, e o garbage collection a apaga algumas horas depois, se nenhuma tag apontar para ela.
2. Para remover a tag e a imagem junto, rode a segunda linha. Se outra tag ainda apontar para a imagem, a remoção é recusada e a saída mostra o que remover antes.
3. Para apagar a imagem pelo digest, rode a terceira linha, trocando <digest> pelo digest real. Essa remoção é imediata.

```
hf containers remove cr.hf.co/my-org/my-app:v1
hf containers remove cr.hf.co/my-org/my-app:v1 --image
hf containers remove cr.hf.co/my-org/my-app@sha256:<digest>
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Passo 9: use a imagem no Kubernetes

Em Kubernetes, o cluster puxa as imagens com um pull secret criado a partir do seu token. Assim os pods baixam as imagens sem que a senha fique no código. Imagens públicas não precisam de pull secret; quando você usa um, os pulls contam na sua conta e não no IP do cluster.

1. Primeiro, faça login no registry com o comando de docker login, usando seu usuário e o token em HF_TOKEN.
2. Depois, crie o pull secret hf-registry com o comando do kubectl. Resultado esperado: o secret é criado no namespace e fica disponível para os pods.
3. Se o deploy falhar, confira se o pull secret existe e se o token tem permissão de leitura.

```
echo $HF_TOKEN | docker login cr.hf.co -u <username> --password-stdin
kubectl create secret docker-registry hf-registry \
  --docker-server=cr.hf.co \
  --docker-username=<username> \
  --docker-password=$HF_TOKEN
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Pod que usa o pull secret

Exemplo: o pod abaixo puxa a imagem cr.hf.co/my-org/my-app:v1 usando o pull secret hf-registry criado no passo anterior. O campo imagePullSecrets é o que liga o pod ao secret.

```
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
  - name: my-app
    image: cr.hf.co/my-org/my-app:v1
  imagePullSecrets:
  - name: hf-registry
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Publique pelo GitHub Actions

Se o seu CI roda no GitHub Actions, dá para publicar sem guardar token no repositório. Adicione um trusted publisher para o seu repositório do GitHub em Settings → Trusted Publishers, dentro do repositório de containers. O job troca o token OIDC por um token que só envia e puxa imagens desse repositório, e esse token expira em 60 minutos. O job precisa da permissão id-token: write para pedir o token OIDC.

Defina HF_OIDC_RESOURCE com o nome do repositório e rode o build no workflow. Sem trusted publisher, o job não consegue trocar o token OIDC; nesse caso, guarde um token de escrita como segredo do repositório e defina HF_TOKEN com ele.

```
permissions:
  id-token: write
steps:
  - name: Build and push
    env:
      HF_OIDC_RESOURCE: containers/my-org/my-app
    run: hf containers build -t cr.hf.co/my-org/my-app:${{ github.sha }} .
```

Fonte: <https://github.com/huggingface/hub-docs/blob/main/docs/hub/container-repos.md>

## Usando outros clientes OCI

O registry funciona com qualquer cliente OCI. Docker e Podman funcionam normalmente em cr.hf.co, assim como crane e skopeo. Você pode manter as ferramentas que já usa e trocar apenas o endereço do registry.

Para entrar, use seu nome de usuário do Hugging Face e um User Access Token como senha: read para puxar e write para publicar. Imagens públicas podem ser puxadas sem login.

```
echo $HF_TOKEN | docker login cr.hf.co -u <username> --password-stdin
docker tag my-app cr.hf.co/my-org/my-app:v1
docker push cr.hf.co/my-org/my-app:v1
docker pull cr.hf.co/my-org/my-app:v1
```

Fonte: <https://huggingface.co/docs/hub/containers>

## Custos e limites

Antes de subir muitas versões, entenda o que conta. As regras abaixo vêm da documentação oficial.

- Armazenamento: as imagens contam no storage da organização, público ou privado, junto com modelos, datasets e Spaces. A organização gratuita tem 100 GB de armazenamento privado. Team e Enterprise têm 1 TB por assento e, acima disso, pagam $18 por TB por mês, com descontos por volume. Organização gratuita precisa fazer upgrade para ir além do limite.
- Tráfego: as puxadas consomem o limite de saída (egress) incluído no seu plano, que aparece no Download Analytics.
- Requisições: as puxadas contam nos limites de taxa do Hub. Logado, elas contam para a sua conta, e não para o seu IP.
- Compressão: o hf containers guarda as camadas sem compressão. Ele envia só as partes que mudaram, mas a imagem ocupa mais espaço do que com docker push.
- Tamanho: cada camada pode ter até 100 GB, e cada manifest até 4 MiB.
- Limpeza: imagens que nenhuma tag aponta mais são apagadas automaticamente pelo garbage collection, algumas horas depois.

Fonte: <https://huggingface.co/docs/hub/containers>

## Exemplo completo

![Doze releases vLLM ocupam 110 GB com docker push e 250 GB com hf containers.](figuras/17-exemplo-completo.png)

_Doze releases vLLM ocupam 110 GB com docker push e 250 GB com hf containers._

Exemplo: uma organização gratuita publica 20 versões com tag de uma imagem de 5 GB, e todas compartilham as mesmas camadas base de 4 GB. Essas versões ocupam 4 + 20 × 1 = 24 GB, o que cabe nos 100 GB de armazenamento privado da organização gratuita.

Exemplo: 12 releases de uma imagem vLLM, de cerca de 9 GB comprimidas e 21 GB sem compressão, ocupam 110 GB com docker push e 250 GB com hf containers. A diferença vem da compressão.

Exemplo: uma camada de 2 GB foi refeita depois de mudar 100 MB de dependências. Com hf containers push, o Xet reconhece os trechos que não mudaram e o upload fica perto de 100 MB, mas a camada refeita conta como 2 GB no armazenamento da organização.

Fonte: <https://huggingface.co/docs/hub/containers>

## Teste de pronto

- [ ] Abra huggingface.co/containers/<org>/<nome> e confira se a página lista o repositório e as tags que você publicou.
- [ ] Se a tag nova não aparecer, espere alguns segundos e recarregue a página, porque a lista pode levar alguns segundos para mostrar uma tag nova.
- [ ] Rode a imagem como no passo de execução e confirme que o container inicia e executa o aplicativo.
- [ ] Confira se o repositório aparece na página de containers da sua organização e se as permissões dos membros seguem os papéis que você definiu.

Fonte: <https://huggingface.co/docs/hub/containers>

## Erros comuns e cuidados

- NAME_UNKNOWN no push: o repositório não existe. Crie-o antes de empacotar e publicar.
- Build sem builder: o build precisa do driver docker ou de um builder docker-container.
- Push sem permissão: confira se o token tem escrita no repositório e se a visibilidade do repositório é a que você quer.
- Pull com falha: verifique a conexão com a internet. Se a origem for privada, faça docker login nela antes de copiar.
- Digest diferente: imagens do hf containers não têm o mesmo digest das imagens do docker push. Se você fixa deployments ou assinaturas por digest, esse caminho muda o digest e precisa de atenção.
- Remoção por digest: ela apaga a imagem na hora. Remover só a tag deixa a limpeza para o garbage collection. Antes de apagar por digest, confirme que nenhum deploy depende dessa imagem.
- Pull secret: se o deploy falhar, confira se o pull secret existe e se o token tem permissão de leitura.
- Ambiente: o Windows e o graphdriver clássico não têm suporte. Verifique o containerd image store antes de começar.

Fonte: <https://huggingface.co/docs/hub/containers>

## Glossário

- Container Repos: tipo de repositório do Hugging Face Hub para imagens Docker e outras imagens OCI.
- cr.hf.co: o registry de containers do Hugging Face, de onde as imagens são servidas.
- OCI: padrão aberto de imagens e registries de containers, seguido pelo Docker e por outras ferramentas.
- Digest: identificação de uma imagem baseada no conteúdo; muda quando o conteúdo muda.
- Tag: nome legível de uma versão, como v1 ou v2, que aponta para uma imagem.
- Camada: parte de uma imagem, empilhada sobre outras para formar o sistema de arquivos do container.
- Xet: armazenamento do Hugging Face que reaproveita partes iguais entre versões.
- Containerd image store: armazenamento de imagens do Docker exigido pelo hf containers.
- Pull secret: credencial guardada no Kubernetes para o cluster puxar imagens de um registry privado.
- OIDC: protocolo de identidade que o job do CI usa para provar quem é, sem segredo guardado.
- Trusted Publisher: configuração que permite ao GitHub Actions trocar um token OIDC por um token temporário de publicação.
- Garbage collection: limpeza automática que apaga imagens que nenhuma tag aponta mais.
- Egress: tráfego de saída, como as puxadas de imagens, que consome o limite do plano.
- Multi-arch: imagem com versões para mais de uma arquitetura de processador.

## Plano de 7 dias

- Dia 1: instale o cliente hf containers e confirme que o Docker usa o containerd image store.
- Dia 2: faça login com seu token e confirme a mensagem de sucesso.
- Dia 3: crie o repositório privado e empacote a imagem com o seu Dockerfile.
- Dia 4: publique a imagem e confira a página do repositório no Hub.
- Dia 5: copie uma imagem de outro registry para o seu repositório e rode a imagem.
- Dia 6: remova uma tag antiga e monte o pull secret e o pod de teste no Kubernetes.
- Dia 7: publique pelo GitHub Actions ou por outro cliente OCI e faça o teste de pronto.

## Para onde ir depois

- Leia a documentação oficial de Container Repos em huggingface.co/docs/hub/containers para as regras de acesso e de limite.
- Leia o repositório oficial hf-containers em github.com/huggingface/hf-containers para ver a lista completa de comandos e variáveis de configuração.
- Leia o guia de extensões da CLI hf em huggingface.co/docs/huggingface_hub/guides/cli-extensions para entender como o hf containers se integra à CLI.
- Pratique: publique uma imagem sua num repositório privado e depois copie uma imagem pública para o mesmo repositório.

## Além do vídeo

- Flag --preserve-digests do hf containers push e do copy: mantém os digests do docker push, útil para assinaturas e deployments fixados por digest, ao custo de subir camadas inteiras.
- Criação de repositório pela API, com um POST em api/containers do Hub e o token no cabeçalho Authorization.
- Opções do hf containers create: --description, --exist-ok e --resource-group-id.
- Comando hf containers tag, para dar nome a uma imagem local antes de publicar.
- Comando hf containers delete, que apaga o repositório inteiro com todas as imagens, pedindo confirmação a menos que se use --yes.
- Helm: helm push com oci://cr.hf.co/<org>, em que o nome do chart vira o repositório, que precisa existir antes.
- Trusted Publisher somente leitura, que consegue apenas puxar imagens.
- Workflow com docker/build-push-action para publicar com Docker em vez do hf containers.
- Instalação do cliente dentro do GitHub Actions com o script oficial do hf.
- Variáveis de configuração do hf containers, como HF_CONTAINER_CONCURRENCY e HF_CONTAINER_CHUNK_CACHE_BYTES.
- Limpeza de tags com o crane delete.
