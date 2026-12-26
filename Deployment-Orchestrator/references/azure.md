# Azure

| Component | Compute options | Release strategies |
|---|---|---|
| Static site | Static Web Apps, Blob + Front Door | versioned publish, preview environments |
| Web app / API | App Service | slot swap (blue-green), traffic % (canary) |
| Container | Container Apps | revision traffic split (blue-green, canary) |
| Container, needs Kubernetes | AKS | rolling; canary/blue-green with Argo Rollouts |
| Event-driven | Functions | slots, where the plan supports them |
| VM | VM Scale Sets | rolling upgrade |

Registry: ACR. Secrets: Key Vault. CI auth: workload identity federation.
