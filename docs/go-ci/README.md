# go-ci

Esteira de CI dos microsserviços em Go: build, teste, lint, varredura de segurança, relatórios, imagem e publicação no ECR.

Arquivo: [`.github/workflows/go-ci.yml`](../../.github/workflows/go-ci.yml)
Exemplo: [`example/caller.yml`](example/caller.yml)

Consumido pelo `donation-service` e pelo `analytics-service`. Para os serviços em Python, ver [`python-ci`](../python-ci/).

## Uso

```yaml
jobs:
  ci:
    uses: fiap-hackathon-dclt/reusable-workflows/.github/workflows/go-ci.yml@v1.0.0
    with:
      working-directory: donation-service
      ecr-repository: solidarytech/donation-service
      publish: false
    secrets:
      AWS_ROLE_ARN: ${{ secrets.AWS_OIDC_ROLE_ARN }}
```

## Inputs e secrets

A lista completa, com descrição e padrão, está no bloco `on.workflow_call` de [`go-ci.yml`](../../.github/workflows/go-ci.yml). Os que mudam o comportamento:

| | |
|---|---|
| `working-directory` | Pasta do serviço. Build, testes, SAST, SCA e imagem rodam nela. O Gitleaks é exceção: varre o repositório inteiro |
| `publish` | `false` constrói e escaneia a imagem sem tocar na AWS. Serve até o ECR existir e para quem não tem o papel de CI |
| `reports-bucket` | Bucket que recebe os relatórios. Vazio, nada é enviado |

**A versão do Go não é input.** Ela vem do `go.mod` do serviço (`go-version-file`): o CI testa exatamente a versão que o código declara ([ADR 0006](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0006-go-1-27-python-3-13.md)).

O `ecr-repository` é o caminho **dentro** do registry, sem o host: `solidarytech/donation-service`. O host vem do `amazon-ecr-login` em tempo de execução.

## Os quatro jobs

```
build-test ──┬── lint          (não bloqueia)
             │
             └── security ──── image
```

| job | o que faz | reprova a esteira? |
|---|---|---|
| `build-test` | `go mod download`, `go build ./...`, `go test ./...` | **sim** |
| `lint` | `golangci-lint` | **não**, tem `continue-on-error` |
| `security` | relatórios de Gitleaks, Gosec e Trivy fs; envio ao S3; gates | **sim**, o Gitleaks e o Trivy |
| `image` | build com cache, relatório e gate do Trivy na imagem; publica só com `publish` e em `push` | **sim** |

## Relatórios antes dos gates

O `security` e o `image` rodam cada scanner duas vezes, em ordem:

```
relatórios (JSON, todas as severidades, nunca falham)
  → envio ao S3 (só push na main, com reports-bucket; não bloqueia)
  → gates (texto no log; reprovam em segredo ou CRITICAL)
```

Se o gate viesse antes, um CRITICAL derrubaria o job sem enviar o relatório: justamente o achado que mais precisa chegar ao DefectDojo ([ADR 0022](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0022-relatorios-antes-dos-gates-e-produto-por-servico.md)).

Os arquivos vão para `s3://<bucket>/<repositório>/<serviço>/<commit>/`:

| arquivo | ferramenta |
|---|---|
| `gitleaks.json` | segredo versionado, no repositório inteiro |
| `gosec.json` | SAST do código do serviço |
| `trivy-fs.json` | SCA das dependências do serviço |
| `trivy-image.json` | CVEs da imagem montada |

## O gate de segurança

| ferramenta | frente | reprova? |
|---|---|---|
| `gitleaks` | segredo versionado | **sim** |
| `gosec` | SAST, código-fonte | não, só relatório |
| `trivy fs` | SCA, dependências | **sim**, em `CRITICAL` |
| `trivy image` | imagem montada, incluindo o sistema-base | **sim**, em `CRITICAL` |

O Gitleaks varre o repositório inteiro, não só o serviço: arquivos da raiz, como o `docker-compose.yml`, não pertencem a nenhum serviço e só assim são varridos. Ele roda pelo binário oficial, que é MIT; a action exige licença em conta de organização. O `--redact` impede o segredo de aparecer no log, que em repositório público é visível para qualquer pessoa.

O Gosec não reprova de propósito: SAST tem taxa de falso positivo alta o bastante para travar a esteira por engano. O lugar de triar os achados dele é o DefectDojo.

### Por que o Gosec não é pela action

A `securego/gosec@v2.29.0` roda uma imagem com Go 1.26. Com o `go.mod` pedindo 1.27, ela não carrega o código, **analisa 0 arquivos e sai com sucesso**: SAST aprovado sem ter olhado nada. Aqui ele é instalado com `go install`, usando o Go do próprio serviço ([desafio 0005](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/desafios/0005-gosec-aprova-sem-analisar.md)).

### Por que o Trivy é pela linha de comando

A `trivy-action` guarda a configuração de cada chamada em `trivy_envs.txt` e **não grava o que for igual ao padrão**. Com duas chamadas no mesmo job, o gate (formato `table`, o padrão) herdaria o `json` e o arquivo de saída do relatório, e o resultado sumiria do log. A `setup-trivy` só instala o binário, e cada execução declara tudo o que usa.

## Imagem

O job `image` constrói, escaneia e publica **na mesma execução**, sobre a mesma referência. O push usa `docker push`, e não `build-push-action` com `push: true`, que dispararia uma nova construção: o que fosse publicado não seria o binário que passou pelo scan.

**Cache.** O build usa o cache do GitHub Actions (`type=gha`), com escopo por serviço, para os serviços não sobrescreverem o cache uns dos outros ([ADR 0005](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0005-imagens-minimas-com-cache.md)). O driver padrão do Docker não exporta esse cache; por isso o `setup-buildx-action`.

**Tag.** O SHA completo do commit. Em pull request o `github.sha` é o merge efêmero de `refs/pull/N/merge`, que não existe no histórico; por isso a imagem só é publicada em `push`.

**Sem publicar.** Com `publish: false`, ou num pull request, não há login na AWS: a imagem ganha o nome `local/<ecr-repository>:<sha>`, é escaneada e descartada.

## Autenticação

O papel de CI é assumido por OIDC, sem chave estática. O `AWS_ROLE_ARN` é o ARN da role, não uma credencial, e só é usado quando há algo para publicar ou enviar. O caller precisa conceder `id-token: write`.

## O que o workflow espera do repositório consumidor

| | |
|---|---|
| `go.mod`, `go.sum` e `Dockerfile` no `working-directory` | versão do Go, cache e contexto do build |
| Secret `AWS_ROLE_ARN` | só com `publish` ou `reports-bucket` |
| Repositório ECR e bucket já criados | vêm do Terraform, não do CI |
