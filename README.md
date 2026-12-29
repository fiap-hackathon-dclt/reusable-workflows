# reusable-workflows

CI/CD compartilhado da **SolidaryTech**: workflows reutilizáveis chamados pelas esteiras dos microsserviços e do repositório de infraestrutura.

Os serviços executam o mesmo pipeline (build, testes, lint, análise de segurança, imagem e promoção), mudando apenas a linguagem. A definição vive aqui uma vez; cada esteira chamadora tem um arquivo de poucas linhas.

## Origem

Este repositório nasceu como cópia do [`reusable-workflows` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/reusable-workflows) na tag `v2.4.0`, construído e validado ao longo das Fases 3 e 4. A numeração recomeça em `v1.0.0`, a primeira tag adaptada à SolidaryTech.

## Na `main`, ainda sem tag

| Mudança | Por quê |
|---|---|
| **`go-ci` e `python-ci`: sai o envio de relatórios ao S3**, com a entrada do bucket | O destino deles deixou de existir ([ADR 0116](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0116-defectdojo-aposentado.md)) |
| **Cada scanner roda uma vez só** | O relatório à parte, em JSON, só servia ao envio. Os gates não mudam, e o Gosec e o Bandit continuam no log |
| **O job `security` não assume mais a role da AWS** | Ela só servia ao envio |

Remover uma entrada quebra quem a passa: vale com uma versão principal nova e a troca dela em cada serviço.

## O que mudou na v3.0.0

| Mudança | Por quê |
|---|---|
| **`cd`: sai o secret `GITOPS_TOKEN`, entra o `AWS_ROLE_ARN`** | A credencial do CD passa a ser uma deploy key do repositório GitOps, guardada no SSM e lida depois do OIDC. O GitHub não guarda segredo nenhum ([ADR 0035](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0035-cd-automatico-com-deploy-key-no-ssm.md)) |
| **`cd`: push por SSH, com até 3 tentativas** | Dois serviços promovidos no mesmo minuto: o segundo push é recusado, e o `pull --rebase` resolve, porque cada serviço mexe só no próprio arquivo |
| **`cd`: `image-tag` só aceita o SHA completo** | Uma tag mutável, como `latest`, quebra a rastreabilidade e esconde a versão nova do Argo CD |
| **`cd`: o commit no GitOps leva o link do commit de origem e da execução** | Do estado do cluster até o build em um clique |

É versão principal porque o `cd` deixa de aceitar o `GITOPS_TOKEN` e passa a exigir o `AWS_ROLE_ARN`. O `go-ci`, o `python-ci` e os workflows de Terraform não mudaram.

## O que mudou na v2.1.0

| Mudança | Por quê |
|---|---|
| **`python-ci`: input `no-cache-stages`**, vazio por padrão | O cache do build reaproveitava a camada do `apk upgrade`, e as correções publicadas depois no Alpine não entravam na imagem ([ADR 0028](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0028-alpine-atualizado-a-cada-build.md)). Os estágios listados são refeitos a cada build |

Compatível com a v2.0.0: quem não passa o input continua com tudo em cache.

## O que mudou na v2.0.0

| Mudança | Por quê |
|---|---|
| **Sem resumo do plano por IA**: saem as entradas `summary-stage`, `openai-model` e `openai-api-key`, e o composite action `terraform-plan-summary` | Decisão do projeto ([ADR 0027](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0027-esteira-de-iac-e-stage-foundation.md)). O plano completo continua no comentário do PR e no resumo do job |
| **Terraform 1.17.2 por padrão** no plan, no apply e no destroy | As stages da SolidaryTech exigem `~> 1.17` |
| **`state-kms-key-arn`**, opcional, nos três | Grava o state com a chave KMS criada pelo bootstrap ([ADR 0024](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0024-bootstrap-em-bash.md)) |
| **Trivy do plan pela linha de comando, na `v0.76.2`** (`setup-trivy`) | A action instalava a 0.70.0, que pula sem reprovar as regras que exigem versão mais nova ([desafio 0011](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/desafios/0011-trivy-do-plan-pula-regras-novas.md)). Fica o mesmo jeito do `go-ci` e do `python-ci` |

É versão principal porque remover entradas quebra quem as passa. O `go-ci` e o `python-ci` não mudaram: os microsserviços podem continuar na `v1.1.0`.

## O que mudou na v1.1.0

| Mudança | Por quê |
|---|---|
| **`python-ci`: `tests/` e `conftest.py` fora do Bandit** | Os `assert` dos testes geravam `B101` falsos, mais de 90% do relatório ([ADR 0023](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0023-testes-fora-do-bandit.md)) |

## O que mudou na v1.0.0

| Mudança | Por quê |
|---|---|
| **`go-ci` e `python-ci` num subdiretório** (`working-directory`) | Os serviços moram juntos em [`solidarytech-microservices`](https://github.com/fiap-hackathon-dclt/solidarytech-microservices) ([ADR 0001](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0001-servicos-juntos-plataforma-separada.md)). Build, testes, SAST, SCA, linter e contexto do Docker passam a rodar na pasta do serviço |
| **Versão do Go lida do `go.mod`**; Python com padrão `3.13` | Uma fonte só da versão ([ADR 0006](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0006-go-1-27-python-3-13.md)). O input `go-version` foi removido |
| **Gosec por `go install`, na v2.30.0** | A action roda Go 1.26 e aprova sem analisar código Go 1.27 ([desafio 0005](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/desafios/0005-gosec-aprova-sem-analisar.md)) |
| **Trivy pela linha de comando** (`setup-trivy`) | A action carrega configuração de uma chamada para a outra no mesmo job |
| **Relatórios JSON antes dos gates, enviados ao S3** | Decisão superada, que sai na próxima versão ([ADRs 0019](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0019-relatorios-no-s3-importados-pelo-keda.md) e [0022](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0022-relatorios-antes-dos-gates-e-produto-por-servico.md)) |
| **`publish`** | Constrói e escaneia sem tocar na AWS até o ECR existir |
| **Cache do build no GitHub Actions**, por serviço | [ADR 0005](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0005-imagens-minimas-com-cache.md) |
| **Default do `cd`**: [`solidarytech-gitops`](https://github.com/fiap-hackathon-dclt/solidarytech-gitops) | Antes apontava para o repositório GitOps do ToggleMaster |

O raciocínio completo está na [ADR 0021](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0021-workflows-reutilizaveis-v1.md). Os workflows de Terraform ainda são os do ToggleMaster e serão adaptados na frente de IaC.

## Workflow ou action?

As duas formas existem aqui porque resolvem problemas diferentes, e a escolha nem sempre é de gosto:

| | Reusable workflow | Composite action |
|---|---|---|
| Unidade | um ou mais **jobs** | um ou mais **steps** |
| Runner | próprio, isolado do chamador | o **mesmo** do job que o chama |
| Enxerga arquivos do chamador | não | sim |
| Chamado com | `uses:` no nível do job | `uses:` no nível do step |

A regra prática: se a peça precisa de arquivos produzidos por steps vizinhos, **tem** de ser action. Hoje o repositório só tem workflows: o único action, o `terraform-plan-summary`, lia o plano binário do step anterior e saiu na v2.0.0, junto com o resumo por IA.

Faz parte de um conjunto de quatro repositórios de plataforma:

| Repositório | Papel |
|---|---|
| [`terraform-aws-modules`](https://github.com/fiap-hackathon-dclt/terraform-aws-modules) | Biblioteca de módulos Terraform reutilizáveis |
| [`solidarytech-iac`](https://github.com/fiap-hackathon-dclt/solidarytech-iac) | Provisiona a infraestrutura AWS |
| [`solidarytech-gitops`](https://github.com/fiap-hackathon-dclt/solidarytech-gitops) | Manifests consumidos pelo Argo CD |
| **`reusable-workflows`** | **Workflows de CI/CD compartilhados (este repo)** |

## O que existe

| peça | tipo | documentação |
|---|---|---|
| `go-ci` | reusable workflow | [docs/go-ci/](docs/go-ci/) |
| `python-ci` | reusable workflow | [docs/python-ci/](docs/python-ci/) |
| `cd` | reusable workflow | [docs/cd/](docs/cd/) |
| `terraform-plan` | reusable workflow | [docs/terraform-plan/](docs/terraform-plan/) |
| `terraform-apply` | reusable workflow | [docs/terraform-apply/](docs/terraform-apply/) |
| `terraform-destroy` | reusable workflow | [docs/terraform-destroy/](docs/terraform-destroy/) |

| serviço | esteira |
|---|---|
| `donation-service`, `analytics-service` | [`go-ci`](docs/go-ci/) |
| `ngo-service`, `volunteer-service` | [`python-ci`](docs/python-ci/) |

O `plan` roda os stages em **matriz** — a ordem é irrelevante e paralelo é vantagem. O `apply` e o `destroy` aplicam **um stage por chamada**, e a ordem fica no caller com `needs:`, porque matriz não encadeia dependência.

## Estrutura

```
.github/workflows/        ← plano; o GitHub não aceita subdiretórios aqui
├── go-ci.yml
├── python-ci.yml
├── cd.yml
├── terraform-plan.yml
├── terraform-apply.yml
└── terraform-destroy.yml

docs/                     ← documentação dos workflows, que não cabe junto deles
├── go-ci/
├── python-ci/
├── cd/
├── terraform-plan/
├── terraform-apply/
└── terraform-destroy/
```

A pasta paralela não é escolha: um reusable workflow é obrigado a morar plano em `.github/workflows/`, então a documentação dele vai para `docs/`. Um action novo pode morar em qualquer lugar e ficaria com tudo junto, em `actions/<nome>/`, como os módulos do [`terraform-aws-modules`](https://github.com/fiap-hackathon-dclt/terraform-aws-modules).

## Como acrescentar um workflow ou action

Não há ferramenta para rodar nem passo de build. A documentação de referência é o próprio YAML:

1. **Escreva `description:` em todo input e secret.** Junto com `required` e `default`, isso já é a tabela de contrato — e é a única cópia, então não tem como divergir de nada.
2. **Crie a pasta de documentação.** Workflow: `docs/<nome>/`. Action: dentro da própria pasta do action.
3. **Escreva o `README.md`** com o que o YAML não diz: para que serve, o que o repositório consumidor precisa ter, as armadilhas.
4. **Escreva um `example/caller.yml` completo** — arquivo inteiro, copiável, não trecho.
5. **Acrescente a peça na tabela** [O que existe](#o-que-existe).

O que **não** fazer: repetir a lista de inputs em tabela no README. Ela nasce correta e envelhece errada, e não há nada que avise.

O `example/` de um módulo Terraform é executável — `terraform validate` roda lá dentro. Um caller de workflow não roda isolado, porque precisa dos secrets, da conta AWS e do evento certo. Aqui o exemplo é referência para copiar, não verificação.

## Como consumir

Sempre por **tag**, nunca por `main`: um commit aqui não deve alterar o comportamento das esteiras chamadoras sem uma mudança explícita em cada uma.

```yaml
jobs:
  ci:
    uses: fiap-hackathon-dclt/reusable-workflows/.github/workflows/go-ci.yml@v1.0.0
    with:
      working-directory: donation-service
      ecr-repository: solidarytech/donation-service
    secrets:
      AWS_ROLE_ARN: ${{ vars.AWS_ROLE_ARN }}
```

O `AWS_ROLE_ARN` é um ARN, não uma credencial: o caller passa a variable que a stage `foundation` grava ([ADR 0025](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0025-variables-pelo-terraform-segredos-na-aws.md)). O caller completo, com filtro de caminho e concorrência, está em [`docs/go-ci/example/caller.yml`](docs/go-ci/example/caller.yml); com o CD junto, em [`docs/cd/example/caller.yml`](docs/cd/example/caller.yml).

> **Atenção ao nome dos checks.** Um workflow chamado reporta como `<job do caller> / <job do chamado>` — com o job acima chamado `ci`, os checks viram `ci / Build and Unit Test` e assim por diante. Se houver ruleset exigindo status checks, ele precisa listar exatamente esses nomes, prefixo incluído. Renomear o job do caller quebra o merge de todos os PRs abertos.

> **Vários serviços no mesmo repositório.** Duas armadilhas que não existiam com um repositório por serviço:
>
> - **Concorrência:** o grupo precisa incluir `${{ github.workflow }}`. Com um grupo só por branch, o CI de um serviço cancela o dos outros.
> - **Checks obrigatórios com filtro de caminho:** um PR que não toca um serviço não roda o CI dele, e um ruleset que exija aquele check deixa o PR esperando para sempre.

## Esteira de IaC

O [`terraform-plan.yml`](.github/workflows/terraform-plan.yml) roda validação de sintaxe, varredura de segurança (Trivy + Checkov) e um plano por stage, com resumo e comentário no PR.

O plano é **descartado** ao fim do run: não vira artifact e não é reaplicado. O arquivo de plano contém todos os valores dos atributos em texto claro, inclusive senhas, e um artifact do Actions é baixável por qualquer pessoa com leitura no repositório. O apply replaneja no próprio run.

## Estágios do CI

| Estágio | Go | Python |
|---|---|---|
| **Build & test** | `go build`, `go test` | `compileall`, `pytest` se houver teste |
| **Lint** | `golangci-lint` | `ruff` |
| **Segurança** | `gitleaks`, `gosec`, `trivy fs` | `gitleaks`, `bandit`, `trivy fs` |
| **Imagem** | build com cache, `trivy image` e `docker push`, num job só | idem |

O `gosec` e o `bandit` rodam antes dos gates: os achados deles ficam no log mesmo quando um gate reprova.

O `python-ci` **pula** os testes quando não encontra nenhum `test_*.py`, e só registra "Nenhum teste unitário encontrado". Os serviços da SolidaryTech chegaram sem testes; até que existam, a etapa de testes passa sem testar nada.

### O gate de segurança

Vulnerabilidade de severidade **CRITICAL** falha o pipeline imediatamente. Não há aprovação manual que contorne — o build não produz imagem.

| ferramenta | procura | reprova? |
|---|---|---|
| `gitleaks` | **segredo versionado** — chave commitada por engano | sim |
| `gosec` / `bandit` | SAST — padrão inseguro no código | não, só relatório |
| `trivy fs` | SCA — CVE nas dependências declaradas | sim, em `CRITICAL` |
| `trivy image` | CVE na imagem montada, incluindo o sistema-base | sim, em `CRITICAL` |

O SAST não reprova de propósito: a taxa de falso positivo é alta o bastante para travar a esteira por engano, e uma ferramenta que se aprende a ignorar não protege ninguém. Ele reporta, você lê.

O `gitleaks` roda pelo binário oficial, que é MIT. A action `gitleaks/gitleaks-action` mudou de licença na v2 e exige `GITLEAKS_LICENSE` em conta de organização; o binário evita esse secret. O `--redact` impede o valor encontrado de aparecer no log — em repositório público, o log é visível para qualquer pessoa.

### Tag da imagem

O SHA completo do commit — `${{ github.sha }}`, quarenta caracteres. Uma imagem é sempre rastreável até o commit exato que a originou, sem tabela de correspondência no meio.

Os repositórios ECR são criados com `IMMUTABLE`: uma tag publicada não pode ser reapontada. Somado ao SHA como tag, isso fecha a rastreabilidade — a imagem auditada na esteira é exatamente a que roda no cluster.

O build também é único: o job `image` constrói, escaneia e publica na mesma execução, com `docker push` em vez de uma segunda construção. O binário auditado é o binário publicado.

## A divisão entre CI e CD

A fronteira está em **publicar a imagem** versus **apontar o cluster para ela**.

| | CI (`go-ci`, `python-ci`) | CD (`cd`) |
|---|---|---|
| Roda em | pull request **e** push para `main` | apenas push para `main`, como job `cd` do mesmo workflow, depois do `ci` |
| Faz | build, teste, lint, scans e imagem — **publica no ECR só no push** | atualiza a tag da imagem no repositório GitOps |
| Efeito no cluster | nenhum | o Argo CD detecta o commit e sincroniza |

**Em pull request a imagem é construída e escaneada, mas não publicada.** Num evento `pull_request`, o `github.sha` **não** é o commit da branch: é o merge efêmero que o GitHub cria em `refs/pull/N/merge`, que não existe no histórico e desaparece quando o PR fecha. Uma imagem publicada ali carregaria uma tag que não se resolve em nenhum `git log`.

Quem decide o que roda é o CD, e só ele — a promoção acontece quando a tag muda no repositório GitOps, nunca por um push no ECR.

## Segredos necessários

| Segredo | Uso |
|---|---|
| `AWS_ROLE_ARN` | Role assumida via OIDC. No CI, publica no ECR, e só é necessária com `publish`. No CD, lê a deploy key do repositório GitOps no SSM. É um ARN, não uma credencial |

O CD não usa secret do GitHub para escrever no repositório GitOps: a credencial é uma deploy key, cuja chave privada fica no SSM e é lida depois do OIDC ([`docs/cd/`](docs/cd/)).
