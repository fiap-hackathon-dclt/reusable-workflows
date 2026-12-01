# terraform-plan

Esteira de plano para repositórios de IaC: validação de sintaxe, varredura de segurança e um plano por stage, com comentário no pull request.

Arquivo: [`.github/workflows/terraform-plan.yml`](../../.github/workflows/terraform-plan.yml)
Exemplo: [`example/caller.yml`](example/caller.yml)

> A documentação mora aqui, e não ao lado do workflow, porque o GitHub não aceita subdiretórios em `.github/workflows/`.

## Uso

```yaml
jobs:
  iac:
    name: iac
    uses: fiap-hackathon-dclt/reusable-workflows/.github/workflows/terraform-plan.yml@v2.0.0
    with:
      stages: '[{"stage":"foundation","required":true}]'
      state-bucket-prefix: solidarytech-iac-tfstate
      state-kms-key-arn: ${{ vars.TF_STATE_KMS_KEY_ARN }}
    secrets:
      aws-oidc-role-arn: ${{ vars.AWS_IAC_PLAN_ROLE_ARN }}
```

## Inputs e secrets

A lista completa está no bloco `on.workflow_call` de [`terraform-plan.yml`](../../.github/workflows/terraform-plan.yml), com descrição e default de cada entrada — onde ela não tem como ficar desatualizada.

Obrigatórios: os inputs `stages` e `state-bucket-prefix`, e o secret `aws-oidc-role-arn`. Todo o resto tem default.

O `aws-oidc-role-arn` é declarado como secret, mas o ARN de uma role não é segredo: o caller pode passar uma variable do GitHub nele, como no uso acima.

O `state-kms-key-arn` é opcional. Preenchido, o state é gravado com `encrypt=true` e essa chave; vazio, vale a criptografia padrão do bucket.

## Sem resumo por IA

O ToggleMaster resumia o plano com a API da OpenAI, num composite action. Aqui o resumo saiu, junto com o action, e o plano também deixou de ser gravado em arquivo binário (`-out`), que só existia para o resumo ler. O plano completo continua no comentário do PR e no resumo do job ([ADR 0027](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0027-esteira-de-iac-e-stage-foundation.md)).

## Variáveis sensíveis

Na SolidaryTech, os segredos ficam no SSM, e o Terraform os lê por `data source` ([ADR 0025](https://github.com/fiap-hackathon-dclt/.github/blob/main/docs/decisoes/0025-variables-pelo-terraform-segredos-na-aws.md)). O secret `tf-vars` continua disponível para o que não puder vir de lá, recebendo variáveis do Terraform uma por linha:

```
datadog_api_key=xxxxxxxx
outra_variavel=valor
```

Cada linha vira `TF_VAR_<nome>` no ambiente do job, e o valor passa por `::add-mask::` antes — não aparece no log nem se o Terraform o ecoar.

**É o mesmo secret do [`terraform-apply`](../terraform-apply/), e a simetria é o ponto.** Uma variável obrigatória sem valor reprova o `terraform plan` antes de ele produzir qualquer saída: o pull request fica sem plano para revisar. Declarar a variável com `default = ""` manteria o plan verde, mas esconderia da revisão o recurso que depende dela — o oposto do que esta esteira existe para fazer.

O valor vale para **todos os stages da matriz**. Não há problema em um stage receber variável que ele não declara: `TF_VAR_` de variável não declarada é ignorado pelo Terraform, ao contrário de `-var`, que reclama.

## Os stages

O input `stages` é um JSON. Cada entrada precisa de duas chaves:

| chave | efeito |
|---|---|
| `stage` | o diretório a planejar |
| `required` | `false` faz a falha do plano **não** reprovar o job |

`required: false` existe para stages que dependem de outro já aplicado. No ToggleMaster, o `addons` lê do SSM parâmetros que só o apply do `infra` cria — num ambiente ainda não provisionado o plan dele falha, e isso não deve bloquear o pull request.

## Nome dos checks

Um workflow chamado reporta o status check como `<job do caller> / <job do chamado>`. Com o job do caller chamado `iac`, os checks ficam:

```
iac / Validate (infra)
iac / Validate (addons)
iac / Security
iac / Plan (infra)
iac / Plan (addons)
```

Se houver ruleset exigindo status checks, ele precisa listar exatamente esses nomes, prefixo incluído. **Renomear o job do caller trava o merge de todos os pull requests abertos**, esperando checks que ninguém mais reporta.

## O plano é descartado

Não vira artifact, não é gravado em arquivo binário e não é reaplicado no apply. Um arquivo de plano contém todos os valores dos atributos em texto claro, inclusive senhas, e um artifact do Actions é baixável por qualquer pessoa com leitura no repositório.

## O que o workflow espera do repositório consumidor

| | |
|---|---|
| Um diretório por stage | com Terraform e backend S3 parcial |
| `trivy.yaml` na raiz | ou outro caminho via `trivy-config` |
| `.checkov.yaml` na raiz | ou outro caminho via `checkov-config` |
| Role AWS federada por OIDC | com permissão de leitura do state e de plan. Na SolidaryTech, a `solidarytech-iac-plan`, criada pelo bootstrap |
| Bucket de state | nomeado `<state-bucket-prefix>-<ACCOUNT_ID>` |
