# python-ci

Esteira de CI dos microsserviços em Python: build, teste, lint, varredura de segurança, relatórios, imagem e publicação no ECR.

Arquivo: [`.github/workflows/python-ci.yml`](../../.github/workflows/python-ci.yml)
Exemplo: [`example/caller.yml`](example/caller.yml)

Consumido pelo `ngo-service` e pelo `volunteer-service`. Para os serviços em Go, ver [`go-ci`](../go-ci/).

## Uso

```yaml
jobs:
  ci:
    uses: fiap-hackathon-dclt/reusable-workflows/.github/workflows/python-ci.yml@v2.1.0
    with:
      working-directory: ngo-service
      ecr-repository: solidarytech/ngo-service
      no-cache-stages: runtime
    secrets:
      AWS_ROLE_ARN: ${{ vars.AWS_ROLE_ARN }}
```

A lista completa de inputs está no bloco `on.workflow_call` de [`python-ci.yml`](../../.github/workflows/python-ci.yml). O `python-version` tem padrão `3.13` ([ADR 0006](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0006-go-1-27-python-3-13.md)), e o `no-cache-stages` está explicado [abaixo](#estágio-sem-cache). Os demais funcionam como no [`go-ci`](../go-ci/#inputs-e-secrets).

## Os quatro jobs

| job | o que faz | reprova a esteira? |
|---|---|---|
| `build-test` | instala as dependências, `compileall` e `pytest` se houver teste | **sim** |
| `lint` | `ruff check` | **não**, tem `continue-on-error` |
| `security` | relatórios de Gitleaks, Bandit e Trivy fs; envio ao S3; gates | **sim**, o Gitleaks e o Trivy |
| `image` | build com cache, relatório e gate do Trivy na imagem; publica só com `publish` e em `push` | **sim** |

A ordem entre os jobs, os relatórios antes dos gates, o motivo do Trivy pela linha de comando, a imagem e a autenticação são iguais aos do [`go-ci`](../go-ci/). Os relatórios são `gitleaks.json`, `bandit.json`, `trivy-fs.json` e `trivy-image.json`.

## Teste opcional, e por quê

Python não tem compilação que pegue erro de digitação, então o job valida a **sintaxe** de todos os arquivos com `python -m compileall`. É a rede mínima para um serviço sem teste: pega o erro que só apareceria em produção, no import.

Depois, havendo `test_*.py` ou `*_test.py`, roda o `pytest`. Não havendo, registra no log e segue. Travar a esteira por falta de teste impediria o serviço de chegar ao ECR por um motivo que não é segurança.

## Bandit

Roda duas vezes: uma gera o `bandit.json` com todas as severidades, para o DefectDojo; a outra, com `-ll`, mostra no log só o que é de severidade média para cima. Nenhuma das duas reprova: SAST em Python acusa muito padrão intencional, como `subprocess`, e travar por isso viraria ruído que se aprende a ignorar.

A pasta `tests/` e o `conftest.py` ficam fora do Bandit. Nos testes, `assert` é o jeito normal de conferir um resultado, e cada um geraria um `B101` (uso de `assert`) falso: no `ngo-service`, eram 16 dos 17 achados do relatório. Os testes não vão para a imagem, e segredos em teste continuam cobertos pelo Gitleaks ([ADR 0023](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0023-testes-fora-do-bandit.md)).

## Estágio sem cache

O cache do build reaproveita uma camada enquanto a camada de baixo e o texto da instrução não mudam. Um `RUN apk upgrade` tem sempre o mesmo texto, então o build seguinte reaproveita a camada do primeiro, e as correções publicadas depois no Alpine não entram.

O input `no-cache-stages` lista os estágios do Dockerfile que o build refaz sempre (`no-cache-filters` do `build-push-action`). Os serviços Python passam `runtime`, o estágio final, que tem o `apk upgrade`. O estágio `build`, com o `pip install`, que é o pesado, continua em cache. O custo medido do `apk upgrade` é de 2 a 3 segundos por build.

O nome precisa existir no Dockerfile (`FROM ... AS runtime`).

## O que o workflow espera do repositório consumidor

| | |
|---|---|
| `requirements.txt` e `Dockerfile` no `working-directory` | dependências, cache do pip e contexto do build |
| Testes nomeados `test_*.py` ou `*_test.py`, se houver | o `pytest` só roda quando encontra esse padrão |
| Secret `AWS_ROLE_ARN` | só com `publish` ou `reports-bucket` |
