# Agents

## Cursor Cloud specific instructions

This repository is the archived **helm/charts** collection of Kubernetes Helm chart definitions (YAML + Go templates). It is not a traditional application—there is no dev server or build step.

### Core dev tools

| Tool | Purpose | Command |
|------|---------|---------|
| `helm` (v3) | Lint individual charts | `helm lint stable/<chart>` or `helm lint incubator/<chart>` |
| `ct` (chart-testing) | CI-style lint of changed charts | `ct lint --config test/ct.yaml --chart-yaml-schema /etc/ct/chart_schema.yaml --lint-conf /etc/ct/lintconf.yaml` |
| `shellcheck` | Lint bash scripts | `shellcheck -x test/build.sh test/e2e.sh test/helm-test-e2e.sh test/repo-sync.sh` |
| `yamllint` | YAML validation (used by `ct`) | `yamllint <file>` |

### Non-obvious caveats

- **`ct lint` requires a `k8s` remote**: The `ct.yaml` config references `remote: k8s` / `target-branch: master`. Before running `ct lint`, add the upstream remote: `git remote add k8s https://github.com/helm/charts.git && git fetch k8s master`. Without this, `ct` cannot determine which charts changed.
- **`ct lint` config files**: `ct` needs `chart_schema.yaml` and `lintconf.yaml`. These are installed at `/etc/ct/`. Always pass `--chart-yaml-schema /etc/ct/chart_schema.yaml --lint-conf /etc/ct/lintconf.yaml` when running `ct`.
- **Incubator repo URL is deprecated**: The `chart-repos` entry in `test/ct.yaml` references `https://kubernetes-charts-incubator.storage.googleapis.com/` which is defunct. When linting charts that depend on incubator charts, `ct` will fail on the repo add step. This is a known issue with this archived repository.
- **`helm lint` errors on legacy charts are expected**: Many charts use deprecated API versions (`extensions/v1beta1`, `apps/v1beta1`) or lack `apiVersion` in `Chart.yaml`. These are pre-existing issues in this archived repo, not bugs in your changes.
- **No Kubernetes cluster needed for linting**: All lint tools work without a cluster. A cluster is only needed for `ct lint-and-install` (e2e tests) or `helm install`.

### CI reference

See `.circleci/config.yml` for the two CI lint jobs: `lint-scripts` (shellcheck) and `lint-charts` (ct lint).
