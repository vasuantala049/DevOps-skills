# CI/CD

| Tool | Output | Lint |
|---|---|---|
| GitHub Actions | `.github/workflows/` | `actionlint` |
| GitLab CI | `.gitlab-ci.yml` | GitLab CI Lint |
| Jenkins | `Jenkinsfile` | declarative linter |
| Azure Pipelines | `azure-pipelines.yml` | pipeline validation |
| Argo CD / Flux (delivery only) | `deploy/gitops/` | manifest dry run; still needs a CI tool to build |

Every pipeline: test, scan, build once, promote the same artifact across environments, approval before production, rollback path. Prefer short-lived identity over stored keys.
