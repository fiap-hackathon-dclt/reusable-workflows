# cd

Promoção de uma imagem para o cluster: grava a tag nova no values do serviço, no repositório GitOps, e o Argo CD sincroniza.

Arquivo: [`.github/workflows/cd.yml`](../../.github/workflows/cd.yml)
Exemplo: [`example/caller.yml`](example/caller.yml)

É chamado como um job `cd` no mesmo workflow do CI, depois dele ([ADR 0035](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0035-cd-automatico-com-deploy-key-no-ssm.md)).

## Uso

```yaml
jobs:
  ci:
    # ... go-ci ou python-ci, com publish: true

  cd:
    needs: ci
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    uses: fiap-hackathon-dclt/reusable-workflows/.github/workflows/cd.yml@v3.0.0
    with:
      service-name: donation-service
      image-repository: ${{ vars.ECR_REGISTRY }}/solidarytech/donation-service
      image-tag: ${{ github.sha }}
    secrets:
      AWS_ROLE_ARN: ${{ vars.AWS_ROLE_ARN }}
```

## Inputs e secrets

A lista completa, com descrição e padrão, está no bloco `on.workflow_call` de [`cd.yml`](../../.github/workflows/cd.yml). Os que mudam o comportamento:

| | |
|---|---|
| `image-tag` | Só o SHA completo do commit, com 40 caracteres. Outra coisa reprova antes de qualquer commit |
| `deploy-key-parameter` | Parâmetro do SSM com a chave privada. O padrão é o gravado pelo bootstrap do `solidarytech-iac` |
| `AWS_ROLE_ARN` | A role de CI. Precisa de `ssm:GetParameter` no parâmetro e `kms:Decrypt` na chave dele |

## O que o job faz

```
Configure AWS credentials   OIDC → role de CI
Load deploy key             SSM → arquivo 600; chaves do host do GitHub pela API
Clone GitOps repository     git clone por SSH
Validate target values file confere o SHA e o arquivo apps/<serviço>/values-<ambiente>.yaml
Update image tag            troca a primeira linha repository: e a primeira tag:
Validate YAML after update  o arquivo continua com image.repository e image.tag
Commit and push promotion   até 3 tentativas, com pull --rebase entre elas
Remove deploy key           sempre, mesmo se algo falhar
```

## A credencial

Uma **deploy key** do repositório GitOps, com escrita só nele. O par é gerado pelo bootstrap do `solidarytech-iac`: a chave pública fica no GitHub e a privada no SSM. O GitHub não guarda segredo nenhum.

- **A chave vai do SSM direto para um arquivo com permissão 600.** Não passa por output de step, variável de ambiente nem expressão `${{ }}`. Por isso o clone é um `git clone` com `GIT_SSH_COMMAND`, e não o `actions/checkout` com `ssh-key`, que recebe a chave por expressão.
- **Cada linha da chave é mascarada** (`::add-mask::`): se algum erro a imprimir, o log mostra `***`.
- **As chaves do host vêm da API do GitHub** (`gh api meta`), sobre TLS, com `StrictHostKeyChecking=yes`. O `ssh-keyscan` confiaria no que o servidor respondesse na primeira conexão. O `gh` usa o token do próprio job, o que evita o limite das chamadas anônimas, já que os runners compartilham IP.

## Dois CDs ao mesmo tempo

Se dois serviços forem promovidos no mesmo minuto, o segundo push é recusado, porque a `main` andou. O job espera 5 segundos, faz `git pull --rebase` e tenta de novo, até 3 vezes; a segunda espera é de 10 segundos. Cada serviço mexe só no próprio arquivo, então o rebase não conflita.

Testado num repositório local, com o script do próprio passo:

| Cenário | Resultado |
|---|---|
| Outro serviço grava entre o clone e o push | A 1ª tentativa é recusada e a 2ª passa, em 7 s |
| A tag já está no values | `Nada a promover`, sem commit |
| O push é sempre recusado | 3 tentativas, e `push recusado 3 vezes`, em 17 s |

## Armadilhas

- **O job `cd` não pode ter `environment:`.** O environment muda a `sub` do token OIDC, e a trust da role de CI aceita só o push na `main`.
- **O `if:` do caller é obrigatório.** Em pull request, o `github.sha` é o merge efêmero, a imagem não foi publicada e a role não seria assumida.
- **A troca usa a primeira linha `repository:` e a primeira `tag:` do arquivo.** O bloco `image:` precisa vir antes de qualquer outra chave com esses nomes.
- **Rodar de novo o mesmo commit não gera deploy.** A tag já está no values, e o job termina com `Nada a promover`.
- **Conflito no rebase só acontece com edição manual da mesma linha.** Nesse caso, o job falha em vez de forçar.

## O que o workflow espera

| | |
|---|---|
| `apps/<serviço>/values-<ambiente>.yaml` no repositório GitOps | Com o bloco `image:` e as chaves `repository` e `tag` |
| Deploy key com escrita no repositório GitOps e a privada no SSM | Criadas pelo bootstrap do `solidarytech-iac`. A organização precisa permitir deploy keys ([desafio 0020](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/desafios/0020-deploy-keys-desligadas-na-org.md)) |
| Role com leitura do parâmetro | A role de CI da stage `foundation` |
| `id-token: write` no caller | Para pedir o token OIDC |
| Se a `main` do GitOps tiver ruleset | A deploy key precisa estar entre as exceções |
