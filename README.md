# reusable-workflows

CI/CD compartilhado da **SolidaryTech**: workflows reutilizáveis chamados pelas esteiras dos microsserviços e do repositório de infraestrutura, mais os composite actions que essas esteiras usam por dentro.

Os três serviços executam o mesmo pipeline — build, testes, lint, análise de segurança, imagem e promoção —, mudando apenas a linguagem. A definição vive aqui uma vez; cada esteira chamadora tem um arquivo de poucas linhas.

## Origem

Este repositório é a cópia do [`reusable-workflows` do ToggleMaster](https://github.com/fiap-tech-challenge-devops/reusable-workflows) na tag `v2.4.0`, onde ele foi construído e validado ao longo das Fases 3 e 4. Os workflows chegaram aqui **sem alteração**; as adaptações para a SolidaryTech entram como tags novas.

A documentação em `docs/` e os exemplos em `example/` ainda descrevem o ToggleMaster: nomes de serviço, repositório GitOps e versões. Eles são atualizados junto com cada workflow que for adaptado.

## O que precisa mudar

| Mudança | Por quê |
|---|---|
| **`go-ci` e `python-ci` rodando num subdiretório** | No ToggleMaster cada serviço tinha o próprio repositório, e os workflows rodam na raiz. Aqui os três serviços moram juntos em [`solidarytech-microservices`](https://github.com/fiap-hackathon-dclt/solidarytech-microservices). Não basta um `working-directory`: o contexto do build Docker, o alvo do Trivy e o diretório do linter também mudam |
| **Default do `cd`** | O input `gitops-repository` tem como padrão `fiap-tech-challenge-devops/togglemaster-gitops`. Passa a ser o [`solidarytech-gitops`](https://github.com/fiap-hackathon-dclt/solidarytech-gitops) |

## Workflow ou action?

As duas formas existem aqui porque resolvem problemas diferentes, e a escolha nem sempre é de gosto:

| | Reusable workflow | Composite action |
|---|---|---|
| Unidade | um ou mais **jobs** | um ou mais **steps** |
| Runner | próprio, isolado do chamador | o **mesmo** do job que o chama |
| Enxerga arquivos do chamador | não | sim |
| Chamado com | `uses:` no nível do job | `uses:` no nível do step |

A regra prática: se a peça precisa de arquivos produzidos por steps vizinhos, **tem** de ser action. Foi o que definiu o [`terraform-plan-summary`](actions/terraform-plan-summary/) — ele lê o plano binário deixado pelo step anterior, e esse arquivo não pode virar artifact porque contém valores sensíveis em texto claro.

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
| `cd` | reusable workflow | — |
| `terraform-plan` | reusable workflow | [docs/terraform-plan/](docs/terraform-plan/) |
| `terraform-apply` | reusable workflow | [docs/terraform-apply/](docs/terraform-apply/) |
| `terraform-destroy` | reusable workflow | [docs/terraform-destroy/](docs/terraform-destroy/) |
| `terraform-plan-summary` | composite action | [actions/terraform-plan-summary/](actions/terraform-plan-summary/) |

| serviço | esteira |
|---|---|
| `donation-service` | [`go-ci`](docs/go-ci/) |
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

actions/                  ← livre; documentação e exemplo colocados
└── terraform-plan-summary/
    ├── action.yml            contrato
    ├── summarize.sh
    ├── README.md             uso e comportamento
    └── example/caller.yml

docs/                     ← documentação dos workflows, que não cabe junto deles
├── go-ci/
├── python-ci/
├── terraform-plan/
├── terraform-apply/
└── terraform-destroy/
```

A assimetria entre `actions/` e `docs/` não é escolha: um reusable workflow é obrigado a morar plano em `.github/workflows/`, então a documentação dele vai para uma pasta paralela. Actions podem morar em qualquer lugar e ficam com tudo junto, como os módulos do [`terraform-aws-modules`](https://github.com/fiap-hackathon-dclt/terraform-aws-modules).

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
    uses: fiap-hackathon-dclt/reusable-workflows/.github/workflows/go-ci.yml@vX.Y.Z
    with:
      ecr-repository: solidarytech/donation-service
    secrets:
      AWS_ROLE_ARN: ${{ secrets.AWS_OIDC_ROLE_ARN }}
```

> **Atenção ao nome dos checks.** Um workflow chamado reporta como `<job do caller> / <job do chamado>` — com o job acima chamado `ci`, os checks viram `ci / Build and Unit Test` e assim por diante. Se houver ruleset exigindo status checks, ele precisa listar exatamente esses nomes, prefixo incluído. Renomear o job do caller quebra o merge de todos os PRs abertos.

## Esteira de IaC

O [`terraform-plan.yml`](.github/workflows/terraform-plan.yml) roda validação de sintaxe, varredura de segurança (Trivy + Checkov) e um plano por stage, com resumo e comentário no PR.

O plano é **descartado** ao fim do run: não vira artifact e não é reaplicado. O arquivo de plano contém todos os valores dos atributos em texto claro, inclusive senhas, e um artifact do Actions é baixável por qualquer pessoa com leitura no repositório. O apply replaneja no próprio run.

## Estágios do CI

| Estágio | Go | Python |
|---|---|---|
| **Build & test** | `go build`, `go test` | `compileall`, `pytest` se houver teste |
| **Lint** | `golangci-lint` | `ruff` |
| **Segurança** | `gitleaks`, `gosec`, `trivy fs` | `gitleaks`, `bandit`, `trivy fs` |
| **Imagem** | build, `trivy image` e `docker push`, num job só | idem |

O `python-ci` **pula** os testes quando não encontra nenhum `test_*.py`, e só registra "Nenhum teste unitário encontrado". Os serviços da SolidaryTech chegaram sem testes; até que existam, a etapa de testes passa sem testar nada.

### O gate de segurança

Vulnerabilidade de severidade **CRITICAL** falha o pipeline imediatamente. Não há aprovação manual que contorne — o build não produz imagem.

| ferramenta | procura | reprova? |
|---|---|---|
| `gitleaks` | **segredo versionado** — chave commitada por engano | sim |
| `gosec` / `bandit` | SAST — padrão inseguro no código | não, só reporta |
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
| Roda em | pull request **e** push para `main` | apenas push para `main` |
| Faz | build, teste, lint, scans e imagem — **publica no ECR só no push** | atualiza a tag da imagem no repositório GitOps |
| Efeito no cluster | nenhum | o Argo CD detecta o commit e sincroniza |

**Em pull request a imagem é construída e escaneada, mas não publicada.** Num evento `pull_request`, o `github.sha` **não** é o commit da branch: é o merge efêmero que o GitHub cria em `refs/pull/N/merge`, que não existe no histórico e desaparece quando o PR fecha. Uma imagem publicada ali carregaria uma tag que não se resolve em nenhum `git log`.

Quem decide o que roda é o CD, e só ele — a promoção acontece quando a tag muda no repositório GitOps, nunca por um push no ECR.

## Segredos necessários

| Segredo | Uso |
|---|---|
| `AWS_ROLE_ARN` | Role assumida via OIDC para login no ECR. É um ARN, não uma credencial |
| `GITOPS_TOKEN` | Escrita no repositório GitOps — o `GITHUB_TOKEN` padrão não alcança outro repositório |
