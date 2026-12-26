# Google Cloud

| Component | Compute options | Release strategies |
|---|---|---|
| Static site | Firebase Hosting, Cloud Storage + CDN | versioned publish |
| Container / API | Cloud Run (default) | revision traffic split (blue-green, canary) |
| Container, needs Kubernetes | GKE | rolling; canary/blue-green with Argo Rollouts |
| Event-driven | Cloud Run functions | revision traffic split |
| VM | Compute Engine managed instance groups | rolling, canary |

Registry: Artifact Registry. Secrets: Secret Manager. CI auth: Workload Identity Federation.
