# oficina8br/.github

Repositório de configuração da organização **oficina8.** (`oficina8br`) no GitHub.

Ele centraliza o perfil público exibido na página da organização (`profile/README.md`) e os padrões e templates herdados automaticamente pelos repositórios privados da `oficina8br` que não definirem sua própria versão.

> Para que o GitHub exiba `profile/README.md` e aplique os templates herdados nos repositórios privados da organização, este repositório `.github` precisa permanecer com visibilidade **Pública** e não deve armazenar código ou informações internas sensíveis.

## Estrutura do repositório

| Caminho | Função |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Apresentação institucional exibida na aba **Overview** do perfil da organização. |
| [`.github/workflows/`](.github/workflows/) | Workflow reutilizável de CI para Node.js + pnpm (`ci-node-pnpm.yml`). |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Template enxuto para Pull Requests nos repositórios da organização. |
| [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE/) | Formulários enxutos para registro de bugs e demandas (`bug_report.yml`, `feature_request.yml`, `config.yml`). |
| [`SECURITY.md`](SECURITY.md) | Orientações de reporte confidencial de vulnerabilidades. |
| [`.gitignore`](.gitignore) | Arquivos locais e temporários ignorados neste repositório. |

## Como usar o workflow de CI

Qualquer repositório privado da organização `oficina8br` pode reutilizar o CI deste repositório referenciando-o na branch `@main`.

Exemplo de `.github/workflows/ci.yml` em um projeto **Node.js + TypeScript (`pnpm`)**:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  ci:
    uses: oficina8br/.github/.github/workflows/ci-node-pnpm.yml@main
    permissions:
      contents: read
    with:
      node-version: "22"
      run-typecheck: true
```

> **Observação sobre o `pnpm`:** se o `pnpm-version` for omitido (ou vazio), o workflow utiliza automaticamente a versão definida no campo `packageManager` do `package.json`. Caso o projeto não defina `packageManager`, informe `pnpm-version` no bloco `with:`.

---

🌐 [oficina8.com.br](https://www.oficina8.com.br) • ✉️ [contato@oficina8.com.br](mailto:contato@oficina8.com.br)
